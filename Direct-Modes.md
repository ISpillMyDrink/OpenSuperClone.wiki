OpenSuperClone has the ability to circumvent the OS by directly communicating via AHCI, IDE, or USB. Direct modes should always be the preferred method of connection when possible.

### Direct AHCI
Allows OpenSuperClone to directly interface with SATA drives. Drives must be hidden from the operating system for this to work and ATA
controller must be set to AHCI mode. This is the preferred mode for SATA connected drives.

### Direct IDE
Allows OpenSuperClone to directly interface with PATA drives. Drives must be hidden from the operating system for this to work and ATA
controller must be set to IDE mode. This is the preferred mode for IDE connected drives.

### Direct USB
Allows OpenSuperClone to directly interface with USB attached devices. Drive will be hidden from the OS automatically once selected.

### Direct USB ATA