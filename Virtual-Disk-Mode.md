# Virtual Disk Mode

Virtual Disk Mode requires the OSCDriver kernel module and is intended for controlled access to data while OpenSuperClone manages reads from the source and destination.

In Virtual Disk Mode, OpenSuperClone will present the device under recovery as a virtual block device to the operating system.

```mermaid
flowchart LR
	App[Recovery software] --> VDisk[Virtual disk: /dev/sdv]
	VDisk --> OSC[OpenSuperClone virtual drive]
	OSC -->|first read or unresolved area| Source[Source disk]
	Source -->|data returned| OSC
	OSC -->|copy recovered data| Dest[Destination]
	OSC -->|serve requested data| App
	Dest -->|later read of recovered area| OSC
```

In Virtual Modes 1 through 3, a read of missing data is copied from the source to the destination, and later reads of that range come from the destination. Mode 4 reads only the destination. Mode 5 returns without reading either device; the configured missing-data policy determines the response.

This changes the recovery pattern from a purely sequential clone to demand-driven recovery. It is useful when:
- the source is a solid state drive (SSDs compared to HDDs are not sensitive to non-sequential data access)
- only selected directories, or files are necessary (a full clone would be heavy compared to the size of target data)
- ... any time a normal recovery workflow should be buffered and saved through OpenSuperClone

Third party recovery software that complements OpenSuperClone includes [DMDE](https://dmde.com/), [R-Studio](https://www.r-studio.com/), and [UFS Explorer](https://www.ufsexplorer.com/).

<p align="center"><img src="./img/virtual_mode.gif" alt="Animated example of OpenSuperClone Virtual Disk Mode" width="738"></p>

The Virtual Disk Mode relies on a kernel driver that needs to be installed beforehand. See [[Compiling from Source#oscdriver]] for more information.

### Why buffer recovery through the virtual disk

For a failing source, it is generally preferable to let OpenSuperClone sit between the third-party tool and the physical device:

```mermaid
flowchart LR
	Tool[DMDE, R-Studio, or UFS Explorer] --> VDisk[Read-only virtual disk]
	VDisk --> OSC[OpenSuperClone recovery control]
	OSC --> Map[Project log and recovery state]
	OSC -->|only missing or requested data| Source[Source disk]
	OSC -->|save recovered sectors| Image[Destination]
	Image -->|serve recovered data again| OSC
	OSC --> Tool
```

Buffering this way is generally useful because it:

- prevents the third-party tool from repeatedly addressing the physical source for sectors already recovered
- lets OpenSuperClone apply its recovery phases, timeouts, resets, power-cycle policy, and fault handling
- preserves a project log and destination state that can be resumed independently of the filesystem tool
- allows targeted filesystem scans without first giving the application unrestricted access to the source device
- makes it easier to stop the filesystem tool while retaining recovered data already written to the destination.

It is not automatically better for every task. A complete sequential clone may be simpler and faster when the source is stable. A third-party tool can still request large or sequential ranges, causing new reads from the failing source. Buffering reduces unnecessary repeat reads; it does not make source reads harmless or guarantee that a tool will behave read-only.

### Driver Modes

#### Virtual Mode 1
This mode uses all available Phases (starting with Phase 4) when reading from the source.

#### Virtual Mode 2
This mode will only use Phase 4 and will not perform any further processing of a chunk.

#### Virtual Mode 3
This mode is the same as mode 2, but it will increase the read size (up to the cluster size) when it detects sequential reads.

#### Virtual Mode 4
This mode only reads from the destination and will not read any data from the source.

#### Virtual Mode 5
This mode reads neither device. It returns a fast no-data response, bypassing the normal missing-data return policy. Do not treat the returned contents as recovered data.

### Missing Data

In Virtual Modes 1 through 4, sectors that remain unresolved follow the advanced return policy: a standard I/O error, zero-filled data, or the fill marker. This policy affects what the reading application receives, not the map status or whether the sector was recovered.

### Slow Driver

Slow Driver is intended to help when the operating system hangs while waiting for Virtual Disk Mode reads. It sets `CTRL_NO_DRIVER_SLEEP`, which removes the kernel driver's poll sleep while it waits for the user-space loop. This lowers response latency at the cost of CPU time; leave it disabled unless the normal behavior causes a reproducible hang.

## Safe Shutdown

1. Stop the filesystem or recovery tool using the virtual device.
2. Unmount or detach the virtual device.
3. Stop OpenSuperClone and wait for the operation to finish.
4. Save the project log and leave the destination unchanged.

Never mount the physical source directly. A filesystem or recovery tool may request writes even when the intended workflow is read-only, so confirm the tool's behavior before attaching the virtual device.
