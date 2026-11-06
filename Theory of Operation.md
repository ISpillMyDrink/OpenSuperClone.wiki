# Theory of Operation

This page describes the recovery and Virtual Disk algorithms implemented in the OpenSuperClone source tree. It is intended for expert users and developers who need to understand what the program actually does during a run.

The description is based on the source files currently stored under `src/opensuperclone/` and `src/oscdriver/`. Function names are included so the behavior can be checked against the implementation. Settings, device behavior, and error handling can change between source revisions.

## System Overview

A normal Clone Mode run has three cooperating layers:

```mermaid
flowchart TD
    GUI[UI / CLI] --> Engine[opensuperclone.c recovery engine]
    Engine --> Map[In-memory progress map]
    Map --> Log[Project/log/map persistence]
    Engine --> Read[read_chunk_ccc]
    Read --> Access[Direct I/O, passthrough, USB, or generic access]
    Access --> Source[Source disk]
    Read --> Write[write_chunk_ccc]
    Write --> Destination[Destination disk or image]
    Engine --> Status[Phase, rate, timing, and error status]
    Status --> GUI
```

The recovery engine chooses a range from the map, reads it through `read_chunk_ccc()`, writes successful data through `write_chunk_ccc()`, and changes the corresponding map status through `change_chunk_status_ccc()`.

The map is represented internally as ordered blocks with a starting LBA, size, and status. `find_block_ccc()`, `find_next_block_ccc()`, and `find_previous_block_ccc()` locate blocks by position and status. `change_chunk_status_ccc()` can split a block when only part of it changes status and preserves additional status bits such as bad-head and skip information.

The implementation uses three parallel arrays, indexed by the same block number:

```text
lposition_ccc[line]  starting LBA of the block
lsize_ccc[line]      number of LBAs in the block
lstatus_ccc[line]    packed 64-bit status and diagnostic word
```

The arrays describe an ordered, contiguous partition of the progress range. A block is therefore not just a status label: its position and length define which LBAs the status applies to. The project logfile writes the same logical record as `position`, `size`, `status`, `info`, and `err/status/time` columns. The last three columns are views into `lstatus_ccc`, not separate per-block objects.

## Map Status Encoding

The primary status values are defined in `opensuperclone.h`:

| Status | Value | Meaning in the recovery engine |
| --- | ---: | --- |
| `NONTRIED` | `0x00` | The region has not been processed by the selected pass. |
| `NONTRIMMED` | `0x10` | A failed region still awaiting trimming or further subdivision. |
| `NONDIVIDED` | `0x20` | A region awaiting the next dividing pass. |
| `NONSCRAPED` | `0x30` | A region awaiting sector-level scraping. |
| `BAD` | `0x40` | A sector or region that remains unread after the current attempts. |
| `FINISHED` | `0x7f` | Data was read successfully and written to the destination. |

The low status byte is only part of the stored state. Timing, skip information, and `BAD_HEAD` are carried in additional bits. The UI and OSCViewer should therefore interpret the complete status value, not only the primary phase byte.

### Complete logical block record

| Field | Source representation | Meaning |
| --- | --- | --- |
| Position | `lposition_ccc[line]` | First LBA covered by the block. |
| Size | `lsize_ccc[line]` | Number of consecutive LBAs covered by the block. The exclusive end is `position + size`. |
| Primary status | `lstatus_ccc & STATUS_MASK` | Low-byte recovery state, including the `BAD_HEAD` bit. |
| Skip information | `(lstatus_ccc & SKIP_INFO_MASK) >> 8` | Skip-run number and direction metadata. |
| Read return code | `(lstatus_ccc >> 16) & 0xffff` | The low 16 bits of the read result stored for the block. |
| Timing | `(lstatus_ccc >> 32) & 0x3f` | Read duration in whole seconds, capped at 63. |
| Device diagnostics | Upper bytes of `lstatus_ccc` | ATA status/error bytes or SCSI sense/ASC/ASCQ bytes, depending on the active access path. |

The status word is assembled by `set_additional_status_ccc()` and by OR-ing that result with a primary status and the timing value. Its bit layout is:

| Bit range | Width | Field | Contents |
| ---: | ---: | --- | --- |
| 63-56 | 8 bits | Diagnostic 1 | SCSI sense key, or unused for ATA diagnostics. |
| 55-48 | 8 bits | Diagnostic 2 | SCSI ASC, or ATA error register. |
| 47-40 | 8 bits | Diagnostic 3 | SCSI ASCQ, or ATA status register. |
| 39-38 | 2 bits | Unused | Reserved by the timing helper. |
| 37-32 | 6 bits | Timing | Read duration in whole seconds, capped at `0x3f`. |
| 31-16 | 16 bits | Return code | Low 16 bits of the stored read result. |
| 15-8 | 8 bits | Skip information | Skip-run number and direction metadata. |
| 7-0 | 8 bits | Status and flags | Primary recovery status plus flags such as `BAD_HEAD`. |

The upper diagnostic bytes have two layouts:

| Access path                                  | Bits 63-56            | Bits 55-48                  | Bits 47-40                        |
| -------------------------------------------- | --------------------- | --------------------------- | --------------------------------- |
| Direct I/O, or ATA-return data available     | Unused by this helper | ATA error register          | ATA status register               |
| SCSI/USB path without usable ATA return data | SCSI sense key        | Additional sense code (ASC) | Additional sense qualifier (ASCQ) |

The source selects the first layout for direct mode and for passthrough/USB paths where ATA return data and device identification are valid. Otherwise it stores SCSI sense information. The `retstat` value is shifted into bits 16-31 without further normalization, so consumers should treat it as a stored 16-bit return field rather than assume it is always an errno value.

The timing field comes from `get_timing_byte_ccc()`. It converts `current_read_time_ccc` from microseconds to seconds, caps it at `0x3f`, and stores it in bits 32-37. Bits 38-39 are unused by that helper. The logfile's `err/status/time` value contains the complete upper 32 bits, so it may include both timing and device diagnostic bytes.

### Low-byte status and flags

The low byte is interpreted with `STATUS_MASK` (`0xff`). The normal primary statuses occupy values below `0x80`; `BAD_HEAD` is an additional bit at `0x80`:

| Mask or value | Meaning |
| --- | --- |
| `0x7f` mask | Primary recovery state without the bad-head flag. |
| `BAD_HEAD` (`0x80`) | The block is associated with a suspected bad head or head-specific failure. |
| `BAD_HEAD_MASK` (`~0x80`) | Mask used when searching or counting states without distinguishing the bad-head bit. |
| `STATUS_MASK` (`0xff`) | Includes both primary state and `BAD_HEAD`. |

This means a block can be `NONTRIMMED | BAD_HEAD`, `BAD | BAD_HEAD`, or `FINISHED | BAD_HEAD`. The flag is not itself a primary state and should not be displayed as though it replaced the underlying recovery status.

### Skip information

Skip information occupies bits 8-15. The low portion identifies the skip run; the direction flags are defined as:

| Value | Meaning |
| ---: | --- |
| `FORWARD_SKIP` (`0x80`) | The skip was recorded during a forward pass. |
| `REVERSE_SKIP` (`0xc0`) | The skip was recorded during a reverse pass. |

The copy loops form `skip_info` from the current skip-run count and one of these direction values, then store it with `set_additional_status_ccc()`. When `change_chunk_status_ccc()` updates a block without new skip information, it preserves an existing `SKIP_INFO_MASK` value. A later reset operation can clear skip metadata with `SKIP_RESET_MASK` while retaining the other status fields.

### Status changes and block splitting

`change_chunk_status_ccc(position, size, status, mask)` applies a status to a subrange of one existing block. It first verifies that the position exists and that the requested range fits entirely inside that block. It then:

1. Preserves `BAD_HEAD` from the old block.
2. Preserves existing skip information when the replacement status has none.
3. Replaces the whole block when the range exactly matches it.
4. Merges with an adjacent block when the masked status is equal.
5. Inserts a leading or trailing block when the changed range touches one boundary.
6. Inserts two unchanged fragments around the changed range when it is in the middle.

The merge comparisons use the supplied `mask`, so status equality can intentionally ignore diagnostic or flag bits. The full-map operation normally passes `FULL_MASK`, while searches commonly use `STATUS_MASK` or `BAD_HEAD_MASK`. After a real change, the map is marked critical/changed so it can be persisted.

```mermaid
flowchart LR
    Old[One block: position, size, status] --> Split{Changed range covers all?}
    Split -->|Yes| Replace[Replace status and merge neighbors]
    Split -->|No, at an edge| Edge[Shorten old block and insert/merge changed block]
    Split -->|No, in the middle| Middle[Insert unchanged prefix and suffix around changed block]
    Replace --> Map[Ordered block map]
    Edge --> Map
    Middle --> Map
```

Because statuses are attached to ranges, a single failed sector inside a large `NONTRIMMED` block produces additional map blocks. This is how trimming, dividing, error localization, and partial success become visible to later phases.

A successful read follows this path:

```mermaid
flowchart TD
    Select[Select map block and chunk] --> Read[read_chunk_ccc]
    Read --> Good{Read and device status good?}
    Good -->|Yes| Write[write_chunk_ccc]
    Write --> Finish[change status to FINISHED]
    Good -->|No| Error[Classify error and preserve timing/status bits]
    Error --> Large{Chunk larger than block size?}
    Large -->|Yes| Next[Change to phase-specific next status]
    Large -->|No| Bad[Change to BAD]
    Next --> Continue[Continue current pass]
    Bad --> Continue
```

For supported ATA error reporting, the engine can use the returned LBA to split a failed chunk into successfully read data before the error, a bad block, and remaining work. For generic, PIO, or incomplete error information, the engine uses the more conservative whole-chunk handling in `process_chunk_ccc()` or the normal error path.

## Clone Phase State Machine

`clone_forward_ccc()` is the main forward state machine. Unless disabled by settings, it runs the following sequence:

```mermaid
flowchart TD
    Start[Start or resume] --> Assist{Rebuild Assist active?}
    Assist -->|Yes| RA[Rebuild Assist: forward copy of NONTRIED]
    Assist -->|No| P1[Phase 1]
    RA --> P2[Phase 2]
    P1[Phase 1: forward, skip on errors] --> P2[Phase 2: reverse, skip on errors]
    P2 --> P3[Phase 3: forward, rate-based skips]
    P3 --> P4[Phase 4: forward, no skipping]
    P4 --> Trim[Trimming]
    Trim --> D1[Dividing 1]
    D1 --> D2{Second dividing pass enabled?}
    D2 -->|Yes| D2a[Dividing 2]
    D2 -->|No| Scrape[Scraping]
    D2a --> Scrape
    Scrape --> Retry{Retry count greater than zero?}
    Retry -->|Yes| RetryPass[Retry BAD sectors]
    RetryPass --> RetryMore{Retries remain?}
    RetryMore -->|Yes| RetryPass
    RetryMore -->|No| Finished[Finished]
    Retry -->|No| Finished
```

Each state is entered only after the previous operation returns successfully. A disabled phase is skipped, but the state machine still advances to the next state. A stop signal, device fault, destination error, or monitor fault returns from the current operation before the next phase is entered.

### Phase 1

`clone_forward_ccc()` configures the original cluster size, enables skipping, sets the minimum skip size, and calls:

```text
copy_forward_ccc(NONTRIED, pass_status_mask, NONTRIMMED)
```

The pass moves forward. A read error normally changes a sufficiently large chunk to `NONTRIMMED`; a single-block failure can become `BAD`. Skip logic can jump ahead after an error or slow read and records skip metadata in the map.

### Phase 2

The forward state machine sets the position to the end of the range and calls:

```text
copy_reverse_ccc(NONTRIED, pass_status_mask, NONTRIMMED)
```

This is the reverse, error-skipping pass. The reverse state machine in `clone_reverse_ccc()` has an implementation asymmetry: its Phase 2 label is “Phase 2 (Reverse)” but the current source calls `copy_forward_ccc()` for that step. This page records the behavior as implemented; it should not be assumed to be a reverse read without checking the source revision.

### Phase 3

Phase 3 uses forward copying with skipping disabled initially:

```text
copy_forward_ccc(NONTRIED, pass_status_mask, NONTRIMMED)
```

Within `copy_forward_ccc()`, repeated slow reads can trigger rate-based skip logic when the phase status matches Phase 3. This phase attempts to cover remaining untried areas while avoiding excessive time on slow regions.

### Phase 4

Phase 4 is another forward copy over `NONTRIED` regions, with skipping disabled:

```text
copy_forward_ccc(NONTRIED, pass_status_mask, NONTRIMMED)
```

It uses the original cluster size and attempts each remaining region without the Phase 1/2 skip policy. Failed areas remain available for the later narrowing passes.

### Trimming

`trim_forward_ccc()` and `trim_reverse_ccc()` operate on `NONTRIMMED` blocks with `block_size_ccc` as the basic read size.

The forward implementation reads chunks across each failed block. When a forward read fails, it performs a reverse pass over the area after the failure. Successful chunks are written and marked `FINISHED`; failed chunks remain `NONSCRAPED` or become `BAD` when the failed read is already at block size. Data between the forward and reverse error boundaries is marked for later work.

The reverse implementation performs the same narrowing concept from the opposite direction. Both implementations preserve the original status metadata when changing the primary status.

### Dividing 1 and Dividing 2

Dividing uses `copy_forward_ccc()` or `copy_reverse_ccc()` with a smaller cluster size. The first dividing size is:

```text
original_cluster_size / 8
```

or, when the second dividing pass is enabled:

```text
original_cluster_size / 4
```

The second dividing pass uses:

```text
original_cluster_size / 16
```

Both values are limited to at least `block_size_ccc`. Dividing 1 changes `NONTRIMMED` regions to either `NONDIVIDED` or `NONSCRAPED`, depending on whether Dividing 2 is enabled. Dividing 2 changes `NONDIVIDED` regions to `NONSCRAPED`.

The source calls the dividing operation a smaller-chunk copy pass. It does not recursively split the map in a separate algorithm; map splitting occurs when status changes cover only part of an existing block.

### Scraping

Scraping reads `NONSCRAPED` regions using `block_size_ccc`, normally one logical block at a time:

```text
copy_forward_ccc(NONSCRAPED, pass_status_mask, BAD)
```

Successful reads become `FINISHED`. Failed reads become `BAD` or retain a more specific error status. This pass is intended to isolate the remaining failures at the smallest configured block size.

### Retrying

When `retries_ccc` is greater than zero, the engine repeatedly calls:

```text
copy_forward_ccc(BAD, STATUS_MASK & BAD_HEAD_MASK, BAD)
```

Each successful retry decreases the remaining retry count. Retrying starts at the beginning of the configured range in forward mode in `clone_forward_ccc()` and searches only blocks whose masked status is `BAD`. The reverse state machine uses the corresponding reverse position and currently calls `copy_forward_ccc()` for its retry operation as well.

## The Shared Copy Loop

`copy_forward_ccc()` and `copy_reverse_ccc()` implement the common chunk-processing behavior:

1. Find the next or previous map block matching the requested status and mask.
2. Limit the chunk to the map block, configured range, domain, and cluster size.
3. Align the read to the configured block offset.
4. Apply domain filtering. Regions outside the domain are skipped without a source read.
5. Read through `read_chunk_ccc()`.
6. On a clean read, write through `write_chunk_ccc()` and mark the range `FINISHED`.
7. On an error, preserve timing/error metadata and change the range to the phase's next status or `BAD`.
8. Apply skip or error-command handling where the phase enables it.
9. Advance to the next chunk and periodically update the log and display.

The actual source read dispatch is selected by the configured access path:

```mermaid
flowchart TD
    Read[read_chunk_ccc] --> Generic{Generic mode?}
    Generic -->|Yes| GenericRead[lseek + read source fd]
    Generic -->|No| SCSI{SCSI passthrough or USB?}
    SCSI -->|Yes| SCSIRead[scsi_read_ccc]
    SCSI -->|No| PIO{PIO mode?}
    PIO -->|Yes| PIORead[read_ata_pio_ccc]
    PIO -->|No| DMA[read_ata_dma_ccc]
    GenericRead --> Result[Return status and timing]
    SCSIRead --> Result
    PIORead --> Result
    DMA --> Result
```

On selected direct or USB timeout results, `read_chunk_ccc()` can perform a second read using the configured reset timing. It also checks device-fault and host-I/O status before returning to the copy loop.

## Virtual Disk Session

Virtual Disk Mode starts a kernel block device and runs a user-space request loop in the OpenSuperClone process. The default virtual device name is `sdv`, producing `/dev/sdv` unless changed in advanced settings.

At startup, the application configures the driver with the logical sector size, physical block size, total logical sectors, CHS geometry, read timeout, request timeout, acknowledgement timeout, process ID, and error-return policy. The driver requires sector sizes compatible with its 512-byte kernel-sector buffer model and limits the cluster size when the transfer buffer would be exceeded.

```mermaid
sequenceDiagram
    participant Tool as OS
    participant Kernel as Driver
    participant App as OSC
    participant Dest as Destination
    participant Src as Source

    Tool->>Kernel: Read virtual sectors
    alt Requested sectors already valid in driver buffer
        Kernel-->>Tool: Return buffered data
    else Cache miss or error bitmap set
        Kernel->>App: Set request range and DATA_REQUEST
        App-->>Kernel: ACK_REQUEST
        App->>Dest: Read FINISHED map ranges
        alt Requested data already read successfully
	        Dest-->>App: Previously recovered data
	    else Missing or partial data
	        App->>Src: Read unresolved range when mode permits
	        Src-->>App: Data or read error
	        App->>Dest: Write successful source data
	    end
        App-->>Kernel: Fill transfer buffer and error bitmap
        Kernel-->>Tool: Data, zeros/marker, or I/O error
    end
```

### Kernel-side request handling

`oscdriver.c:data_transfer()` performs these checks in order:

- Reject writes with `-EROFS`.
- Return zeros when the driver is inactive or a stop has been requested.
- Return an error for a detected lockup or out-of-range request.
- Serve a request directly from the current shared transfer buffer when its range is valid and its error bitmap is clear.
- Otherwise publish the requested sector range through shared control memory and wait for `DATA_READY`.
- Enforce acknowledgement and read timeouts.
- Return buffered data for a successful response.
- On error bitmap entries, return data with an I/O error, zeros, or a fill marker according to the configured error policy.

The driver has a request queue limit of two outstanding requests. Its timeout path sets a lockup state and can return `-EAGAIN`; the user-space loop can reset the read timer when appropriate.

### User-space virtual request handling

The user-space loop in `opensuperclone.c` acknowledges each driver request, converts kernel-sector coordinates to OpenSuperClone sectors, clears the error bitmap, and calls `driver_clone_forward_ccc()`.

That function:

1. Computes a small requested range and a larger requested range.
2. Limits the operation to the configured cluster size and driver transfer buffer.
3. In Virtual Mode 3, increases read-ahead when consecutive requests are adjacent, subject to the transfer-buffer and cluster limits.
4. Searches the map for `FINISHED` blocks inside the request and reads those ranges from the destination first.
5. Checks whether the entire requested buffer is now complete.
6. If data is still missing, runs the mode-specific source recovery passes.
7. Copies successful data into the shared transfer buffer and clears its error bitmap entries.
8. Leaves failed entries marked so the caller receives the configured error behavior.

Destination reads are therefore not merely an optimization in the implementation. They are the first source of data for already `FINISHED` map ranges in Virtual Modes 1 through 4.

## Virtual Mode Differences

The GUI assigns `driver_mode_ccc` values as follows:

| Mode | Source-side behavior in `driver_clone_forward_ccc()` |
| --- | --- |
| Virtual Mode 1 | Reads missing data using Phase 4, trimming, dividing, scraping, and retrying as enabled. |
| Virtual Mode 2 | Runs the Phase 4 source read, then stops further processing for the request. |
| Virtual Mode 3 | Uses the Mode 2 processing boundary and adds adaptive read-ahead for adjacent requests. |
| Virtual Mode 4 | Reads only already recovered destination data; source processing is disabled. |
| Virtual Mode 5 | Enables fast no-data return. The driver does not wait for source processing, and the configured zero/marker behavior represents missing data. |

The source uses `driver_mode_ccc > 3` to disable source processing and `driver_mode_ccc > 4` to enable `CTRL_RETURN_NO_DATA_FAST`. The resulting bytes still depend on the driver error-return settings: missing data can be returned as an I/O error, zeros, or a fill marker.

## Persistence and Shutdown

The recovery engine updates the project/log state periodically and records phase transitions with `write_logfile_phase_ccc()`. Successful source reads are written to the destination before their map status becomes `FINISHED`.

When a virtual session stops, the application restores the saved clone positions, stops the driver, removes the virtual device node when applicable, and preserves the project state. The safe operational order remains:

1. Stop the filesystem or recovery tool using the virtual device.
2. Unmount or detach the virtual device.
3. Stop OpenSuperClone and wait for the request loop to exit.
4. Save the project and preserve the mapfile, destination, and logs.

## Source References

The primary implementation locations for this page are:

- `src/opensuperclone/opensuperclone.h` - status constants and recovery declarations.
- `src/opensuperclone/opensuperclone.c` - phase state machines, map operations, copy loops, source reads, destination writes, and virtual request handling.
- `src/opensuperclone/io.c` - driver setup and control-memory operations.
- `src/oscdriver/oscdriver.c` - kernel block-device request handling and shared-buffer protocol.
- `src/opensuperclone/clone_gui.c` - GUI labels and Virtual Mode descriptions.
