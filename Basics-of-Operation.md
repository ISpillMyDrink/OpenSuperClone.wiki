# Basics of Operation

OpenSuperClone features two main operating modes: [[Clone Mode]] and [[Virtual Disk Mode]]. In Clone Mode OpenSuperClone will act similar to ddrescue in that it will attempt to copy the source to the destination in a multi-phase process to achieve the best possible results on damaged or unstable drives. By default OpenSuperClone starts in Clone Mode. The correct operating mode, and choosing one of the correct [[Modes]] for drive connectivity highly depends on the recovery scenario.

### Getting Started

Follow [[Getting Started]] for the complete first-recovery procedure. This page provides the interface and menu reference for that workflow.

### Interface

<p align="center"><img src="./img/interface_buttons.png" alt="OpenSuperClone main control buttons" width="738"></p>

The left panel contains the main interface buttons for the program.
- **Connect/Disconnect** - Connect or disconnect from the source drive. The drive must be connected for any operations to be performed.
- **Start/Stop** - Start or stop the clone/virtual drive.
- **SMART** - Request the SMART data from the source drive. The SMART values can subsequently be viewed in **Tools->Display SMART Results**.
- **Analyze** - Analyzes the source drive by reading over the drive in distinct zones to assess whether there is likely a weak/bad head or other common issues. The results can subsequently be viewed in **Tools->Display Analyze Results**.
- **Extended Analyze** - Same as **Analyze** but with more zones.
- **Clone Mode** - Switch to Clone Mode. This is the default mode.
- **Slow Driver** - Intended to help when the operating system hangs in Virtual Disk Mode. It removes the kernel driver's poll sleep while waiting for the user-space loop, trading CPU time for lower response latency. Leave it disabled unless the hang is reproducible.
- **Virtual Mode 1** - Switch to Virtual Disk Mode 1. This mode will use all available Phases (starting with Phase 4) when reading from the source.
- **Virtual Mode 2** - Switch to Virtual Disk Mode 2. This mode will only use Phase 4 and will not perform any further processing of a chunk.
- **Virtual Mode 3** - Switch to Virtual Disk Mode 3. This mode is the same as mode 2, but it will increase the read size (up to the cluster size) when it detects sequential reads.
- **Virtual Mode 4** - Switch to Virtual Disk Mode 4. This mode only reads from the destination, and will not read any data from the source.
- **Virtual Mode 5** - Switch to Virtual Disk Mode 5. This mode reads neither source nor destination and returns immediately for missing data. The configured return policy determines whether the application receives an I/O error, zero-filled data, or the fill marker; none of these responses represents newly recovered data.
- **Soft Reset** - Perform a soft reset of the source drive.
- **Hard Reset** - Perform a hard reset of the source drive.
- **Power On** - Power on the source drive if a relay board is connected.
- **Power Off** - Power off the source drive if a relay board is connected.

<p align="center"><img src="./img/interface_locations.png" alt="OpenSuperClone project, source, and destination fields" width="738"></p>

The first 4 entries on the right panel contain information about the current log file, domain file, source drive, and destination drive.
- **Project** - The current OpenSuperClone project/log file. It stores the recovery map and project state.
- **Domain** - The current domain file.
- **Destination** - The destination drive or image file to write to.
- **Source** - The source drive to read from.

<p align="center"><img src="./img/interface_status.png" alt="OpenSuperClone recovery status fields" width="738"></p>

The 4 rows below that contain information about the current status of the clone.
- **Total LBA** - The total number of LBAs on the source drive.
- **LBA to Read** - The amount of LBAs left to read.
- **Domain Size** - The amount of LBAs in the domain.
- **Current Position** - The current LBA being read.
- **Current Status** - The current phase of the clone.
- **Clone/Driver Mode** - The current mode of operation.
- **Run Time** - The amount of time the clone has been running.
- **Remaining Time** - The estimated time remaining for the clone to complete.
- **Current/Recent/Longest** - The current, recent, and longest time taken to read a chunk.
- **Current Rate** - The current read rate.
- **Recent Rate** - The read rate over the last 5 minutes.
- **Total Rate** - The average read rate over the entire clone.

### Menu Options
- **File->Open Project** - Open an OpenSuperClone log file.
- **File->New Project** - Create a new OpenSuperClone log file.
- **File->Import ddrescue Log (Map) File** - Import a ddrescue log file.
- **File->Save Project** - Save the current state of the log file.
- **File->Save Project As** - Save the current state of the log file in a new location.
- **File->Export ddrescue Log (Map) File** - Export the current state of the log file to a ddrescue log file.
- **File->Add to Domain from DMDE bytes file** - Add a DMDE chunklist or filelist (in bytes) to the currently loaded domain.
- **File->Load Domain File** - Load a domain file.
- **File->New Domain File** - Create a new domain file.
- **File->Clear Domain** - Clear the current domain.
- **File->Save Domain File** - Save the current state of the domain file.
- **File->Save Domain File As** - Save the current state of the domain file in a new location.
- **File->Quit** - Quit the program.

### Identify View

<p align="center"><img src="./img/identify_view.png" alt="OpenSuperClone drive identity window"></p>

The Identify view displays the device information returned by an identify command, such as the model, serial number, capacity, supported features, and reported sector sizes. Use these details to compare the connected source with the device identity recorded before recovery.

### SMART View

<p align="center"><img src="./img/smart_view.png" alt="OpenSuperClone SMART data window"></p>

The SMART view displays the health and device statistics returned by the source drive. Use it to record the drive's reported condition and supporting attributes before or during recovery. SMART data is informational and does not prove that a drive is safe to read or that all data is recoverable.

### Analysis View

<p align="center"><img src="./img/analysis_view.png" alt="OpenSuperClone analysis result window"></p>

The Analysis view displays the results of the Analyze or Extended Analyze operation. It helps show how read performance varies across source-drive zones and can provide clues about weak or unstable heads. Treat the results as diagnostic observations rather than a definitive physical diagnosis.

### Clone Speed Graph View

<p align="center"><img src="./img/speed_graph.png" alt="OpenSuperClone analysis result window"></p>

The Clone Speed Graph view shows transfer speed over the course of a recovery. Changes in speed can be compared with the current phase, position, read times, retries, and device resets to help identify slow or unstable areas. A high transfer rate alone does not indicate that the important data has been recovered.
