OpenSuperClone features two main operating modes: [[Clone Mode]] and the [[Virtual Disk Mode]]. In Clone Mode OpenSuperClone will act similarly to ddrescue in that it will attempt to copy the source to the destination in a multi-phase process to achieve the best possible results on damaged or unstable drives. By default OpenSuperClone starts in Clone mode.

### Getting Started
To begin any recovery a new project file (logfile) needs to be created. To do so select the _File_ menu and _New Project_ and store the project file in a secure location. To begin a simple clone in <a href="https://github.com/ISpillMyDrink/OpenSuperClone/wiki/Modes#passthrough-auto-detect">Passthrough Mode</a> (selected by default) select _Drives_ and _Choose Source Drive_ and select the drive you want to recover data from. Now select _Drives_ and _Choose Destination_ to select the image file or drive you want to clone to making sure to select the appropriate drive.

### Menu Options
- **File->Open Project** - Open an OpenSuperClone log file.
- **File->New Project** - Create a new OpenSuperClone log file.
- **File->Import ddrescue Log (Map) File** - Import a ddrescue log file.
- **File->Save Project** - Save the current state of the log file.
- **File->Save Project As** - Save the current state of the log file in a new location.
- **File->Export ddrescue Log (Map) File** - Export the current state of the log file to a ddrescue log file.
- **File->Add to Domain from DMDE bytes file** - Add a DMDE chunklist or filelist (in bytes) to the currently loaded domain.