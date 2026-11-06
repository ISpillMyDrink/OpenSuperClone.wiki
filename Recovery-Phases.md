# Recovery Phases

Clone Mode normally moves through the configured phases to improve the destination without repeatedly reading every area in the same way. The exact behavior and available settings depend on recovery configuration. The directions below describe a forward clone; **Reverse** inverts each pass, as described in [[Clone Mode#Clone Direction]].

Map states describe what still needs attention. Names and transitions should be interpreted together with the current status and map display; they are not a guarantee that a sector is usable by a filesystem.

#### Phase 1
Forward copy with error-based skipping. Failed chunks larger than the block size become non-trimmed; a failure at block size can become bad immediately.

#### Phase 2
Reverse copy with error-based skipping. A reverse clone runs this step forward, so "Phase 2" does not always mean a backward read. See [[Clone Mode#Clone Direction]].

#### Phase 3
Forward copy over untried regions. Slow reads can trigger rate-based skips. Error-based skipping is off.

#### Phase 4
Forward copy without skipping. Failed regions remain for trimming or dividing.

#### Trimming
Trimming reads each non-trimmed region forward in block-size chunks until an error, then backward from the end of the region until an error. Successful chunks are finished. Failed chunks and the gap between the two error points remain non-scraped or bad.

#### Dividing
Dividing copies non-trimmed regions in smaller chunks: cluster size / 8, or / 4 and then / 16 when Divide 2 is enabled. Trimming normally converts non-trimmed regions first, so Divide usually has nothing to do when Trim is enabled. "Trim (overrides dividing)" describes this precedence; the Divide pass itself is not skipped.

#### Scraping
Scraping reads non-scraped regions in block-size chunks (one sector by default). Failures become bad.

#### Retrying
Retrying repeats the bad-region pass up to the configured retry count. Each completed pass decrements the count.

## Block Size

**Block size (LBA)** is the minimum read granularity for trimming, dividing, scraping, and retrying, not only an alignment value. It defaults to one logical sector; when the source is identified, it is set to the number of logical sectors per physical sector and can be overridden in Clone Settings.

Increasing block size makes the narrowing passes coarser. A failure can then mark a whole physical sector as bad instead of individual logical sectors.

## Reading the Progress

- **Non-tried:** Not yet attempted by any pass.
- **Non-trimmed:** Failed region awaiting trimming or dividing.
- **Non-divided:** Divided region awaiting Divide 2 and scraping. Used only when Divide 2 is enabled.
- **Non-scraped:** Failed region awaiting block-size scraping.
- **Bad:** Failed after the current read attempts.
- **Finished (Recovered):** Read successfully and written to the destination.
- **Skipped or unresolved:** Left for a later pass or not recovered.

The current phase, remaining LBA count, read time, retries, resets, and map pattern should be considered together. A high completion percentage does not prove that important files are complete.

## When to Stop

Stop and reassess when the source repeatedly resets, becomes inaccessible, produces unexpected device behavior, or the destination is not behaving as expected. Save the project and preserve the map before changing settings or hardware.

Do not manually change phases or retry settings simply to make the progress indicator move. Change one setting at a time and record the result. See [[Clone Mode]], [[Basics of Operation]], and [[OSCViewer]].
