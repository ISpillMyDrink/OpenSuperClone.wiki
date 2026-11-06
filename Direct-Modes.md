# Direct Modes

OpenSuperClone has the ability to circumvent the OS by directly communicating via AHCI, IDE, or USB. Use direct modes when the hardware and controller are supported and the device can be safely hidden from normal operating-system access.

> **Warning:** Hiding a device from the operating system and using low-level controller access can affect the wrong disk if the port or device is misidentified. Never use these procedures on the active system disk, and confirm the source identity before starting.

### Direct AHCI
Allows OpenSuperClone to directly interface with SATA drives. Drives must be hidden from the operating system for this to work and ATA
controller must be set to AHCI mode. This is the preferred mode for SATA connected drives.

### Direct IDE
Allows OpenSuperClone to directly interface with PATA drives. Drives must be hidden from the operating system for this to work and ATA
controller must be set to IDE mode. This is the preferred mode for IDE connected drives.

### Direct USB
Allows OpenSuperClone to directly interface with USB attached devices. Drive will be hidden from the OS automatically once selected.

### Direct USB ATA
Allows OpenSuperClone to directly interface with USB-attached conventional ATA devices through a USB ATA bridge. This mode is intended for ATA hard disks and similar devices, not USB flash media.

Direct USB ATA can issue ATA-oriented operations that are not appropriate for every USB device. If the device is not a conventional ATA device, use Direct USB or another mode supported by the hardware.

## Stop Conditions

Stop and reassess if:

- The selected port or device identity is not what you expected.
- The operating system still has the source mounted or available for writes.
- The controller resets, the host becomes unresponsive, or the source disappears.
- You cannot restore normal operating-system access safely after the operation.

See [[Modes]], [[Compatibility]], and [[Getting Started]] before changing controller or kernel settings.
