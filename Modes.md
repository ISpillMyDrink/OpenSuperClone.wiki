# Modes

OpenSuperClone has separate choices for how the source is reached. Select a source/connectivity mode based on the physical interface and the behavior required from the source. Use [[Direct Modes]] for the low-level access details, and [[Getting Started]] for the complete recovery procedure.

```mermaid
flowchart TD
	Start[Identify source disk and goal] --> Interface{What physical interface reaches the source?}
	Interface -->|Native SATA in AHCI mode| AHCI[Direct AHCI<br/>hide source port from OS]
	Interface -->|Native PATA or SATA in IDE mode| IDE[Direct IDE<br/>hide source device from OS]
	Interface -->|USB mass-storage| DUSB[Direct USB]
	Interface -->|USB ATA bridge or conventional ATA drive| DUSBATA[Direct USB ATA<br/>not for flash media]
	Interface -->|OS-visible block device| AUTO[Passthrough Auto-Detect]
	Interface -->|No usable direct or passthrough path| GDevice[Generic Source Device]
```

The diagram is a selection aid, not a guarantee that every path is supported on every controller or device. Confirm the selected source and destination before connecting or starting a recovery.

#### Generic Source File
The recovery source will be a file, when choosing the source a file dialog will open. Note that the selected file's size must be a multiple of the sector size set in the Clone Settings.

#### Generic Source Device
The recovery source will be a block device, when choosing the source a list of all available block devices will open. This mode should be used when neither Direct Modes nor Passthrough Modes are available for the recovery source.

#### Passthrough Auto-Detect
Automatically chooses ATA passthrough if capable, otherwise uses SCSI passthrough.

#### Passthrough SCSI
Use SCSI passthrough mode. This mode will work with USB attached drives.

#### Passthrough ATA
Use ATA passthrough mode. This can have the benefit of bypassing some of the kernel driver retries that may be performed in SCSI mode. While this may list USB attached drives, they cannot be cloned in this mode.

#### [[Direct Modes#Direct IDE|Direct IDE]]
Use Direct IDE mode. The drive must be hidden from the OS to use this mode. The drive must be either a PATA connected drive, or the SATA controller must be configured for IDE emulation mode.

#### [[Direct Modes#Direct AHCI|Direct AHCI]]
Use Direct AHCI mode. The drive must be hidden from the OS to use this mode. The drive must be SATA attached.

#### [[Direct Modes#Direct USB|Direct USB]]
Use Direct USB mode. This has the benefit of bypassing the OS drivers for USB attached mass storage devices, and gives the ability to reset USB devices per timeout settings. Use this mode for devices such as flash drives.

#### [[Direct Modes#Direct USB ATA|Direct USB ATA]]
Use Direct USB ATA mode. This is the same as the regular Direct USB mode, except it performs some commands that are meant for conventional ATA drives. This mode should not be used for flash drives, as it can lock up the device, causing an error when trying to connect.

#### Fill Zero
In this mode all non-finished areas of the destination will be zero-filled. This mode will ignore any domain file. Treat it as a destructive destination operation, not as a normal recovery mode.

#### Fill Mark
In this mode all non-finished areas of the destination will be filled with a marking pattern. This mode will ignore any domain file. Use it only when the destination and consequences are understood.

#### Erase Destination
In this mode the entire destination will be zero-filled. Existing destination data will be destroyed.

#### Virtual Disk Only
In this mode no data is read from the source, only from the destination. This mode is intended for use with [[Virtual Disk Mode]] after data has already been recovered.