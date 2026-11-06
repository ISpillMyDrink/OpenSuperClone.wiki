# OpenSuperClone

OpenSuperClone is an advanced disk cloning and data recovery utility based on <a href="https://www.hddsuperclone.com/">Scott Dwyer's HDDSuperClone</a>. It creates sector-by-sector clones or images, records recovery state, and supports multi-phase recovery of damaged or unstable media. It also provides Virtual Disk Mode for controlled, targeted access to recovered data.

> **Warning:** Data recovery is always dangerous and any attempt can result in permanent data loss. OpenSuperClone is not a replacement for a professional data recovery laboratory. If the data is valuable, the source is physically damaged, or you are unsure how to proceed, consult a qualified professional data recovery service.
> 
> Confirm the source disk and destination independently before connecting or starting a recovery. Never select the source as the destination. Do not mount the source for normal filesystem use or allow another program to write to it during recovery.

## Choose a Path

### First-time operator

Start with [[Getting Started]] for preparation, device identification, project creation, a basic recovery, safe stopping, resuming, and validation.

Before proceeding, also read [[Installation]] and keep the source disconnected from ordinary filesystem tools.

### Experienced technician

- [[Modes]] - compare source connectivity paths.
- [[Direct Modes]] - choose hardware-specific low-level access.
- [[Clone Mode]] - understand sequential recovery.
- [[Recovery Phases]] - interpret the recovery process.
- [[Theory of Operation]] - inspect the implementation-level recovery and virtual-drive algorithms.
- [[Virtual Disk Mode]] - perform controlled targeted extraction.
- [[Relay Operation]] - work with external power-control hardware.

## Reference

- [[Basics of Operation]] - interface controls, fields, menus, and status values.
- [[OSCViewer]] - inspect recovery maps and patterns.
- [[Command Line Interface]] - use the command-line interface.
- [[Script Reference]] - automate supported operations.
- [[Theory of Operation]] - inspect the implementation-level recovery and virtual-drive algorithms.
- [[Compatibility]] - review known compatibility information and limitations.
- [[Compiling from Source]] - build from source.

## Glossary

- **Source disk:** The original disk or device from which data is being recovered.
- **Destination:** The disk or image receiving recovered sectors.
- **Project:** The saved recovery configuration and associated state, commonly stored in the project/log file.
- **Mapfile:** The recovery map within the project/log file, recording recovered, unread, skipped, or otherwise processed regions. A ddrescue mapfile can also be imported or exported.
- **Domain:** A separate region definition that limits or focuses an operation; it is not the recovery map.
- **Connectivity mode:** The mechanism used to reach the source, such as direct I/O, passthrough, or generic device mode.
- **Clone Mode:** The sequential recovery workflow that copies the source to a destination.
- **Virtual Disk Mode:** The workflow that exposes recovered or requested data through a virtual block device.

## Contributing

- [[Development]]
- [[Translation]]
