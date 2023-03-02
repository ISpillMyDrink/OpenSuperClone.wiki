

<p align="center"><img src="./img/virtual_mode.gif" alt="Size Limit CLI" width="738"></p>

### Driver Modes

#### Virtual Mode 1
This mode uses all available Phases (starting with Phase 4) when reading from the source.

#### Virtual Mode 2
This mode will only use Phase 4 and will not perform any further processing of a chunk.

#### Virtual Mode 3
This mode is the same as mode 2, but it will increase the read size (up to the cluster size) when it detects sequential reads.

#### Virtual Mode 4
This mode only reads from the destination, and will not read any data from the source.

#### Virtual Mode 5
This mode will not read any data and will instead return zeroed data.

### Slow Driver
