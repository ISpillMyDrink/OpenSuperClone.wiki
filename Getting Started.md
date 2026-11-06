# Getting Started

This page is the entry point for a first recovery with OpenSuperClone. It covers preparation, source and destination selection, starting a basic recovery, stopping safely, and resuming it later.

## Before You Begin

OpenSuperClone can write large amounts of data to the selected destination and can issue low-level commands to the selected source. Treat the source disk as irreplaceable.

> **Safety warning:** Treat the source as read-only. Verify both devices independently and never select the source as the destination.

Before opening OpenSuperClone, make sure that:

- You know which physical device contains the data to recover.
- You know whether the destination will be an image file or a separate physical disk.
- The destination has enough capacity for the selected source.
- The project log, domain file, and destination will be stored somewhere with sufficient space and reliable backup.

## Choose a Recovery Path

Use this page for a normal sector-by-sector recovery to a disk or image. Choose a different path when the goal or hardware requires it:

- **Normal clone or image:** Continue with the procedure below and use [[Clone Mode]].
- **Filesystem-aware or targeted extraction:** Read [[Virtual Disk Mode]] before attaching the recovered data to another tool.
- **Unusual source connection or low-level access:** Review [[Modes]] and [[Direct Modes]] before choosing a connectivity mode.
- **Power cycling or unstable hardware:** Read [[Relay Operation]] and establish a safe hardware procedure first.

## 1. Verify the Installation

Install OpenSuperClone using [[Installation]], or build it using [[Compiling from Source]]. Confirm that:

- The intended OpenSuperClone build is the one you are launching.
- The OSCDriver kernel module is installed if Virtual Disk Mode will be used. See [[Compiling from Source#oscdriver]].
- The recovery host has enough space for project files, logs, and the destination image if an image file will be used.

## 2. Identify the Source and Destination

Identify both devices before opening the recovery project.

1. Record the source disk's model, serial number when available, capacity, connection type, and intended port.
2. Record the destination's model or image path and capacity.
3. Confirm that the destination is at least as large as the source.
4. Disconnect or disable automatic mounting and other software that may write to the source.

Do not rely on the current `/dev/sdX` letter alone. Device names can change when devices are disconnected, power-cycled, or enumerated in a different order.

## 3. Create and Store the Project

1. Open OpenSuperClone.
2. Select **File -> New Project**.
3. Save the project in a secure location with enough space for the project state and logs.
4. Keep the project log, domain file, destination, and related notes together or document their separate locations.

The project and map state are essential for resuming work. Do not rename, move, or overwrite them casually between recovery sessions.

## 4. Select the Source and Destination

1. Choose a connectivity mode appropriate to the source and hardware. [[Modes]] describes the available choices; [[Direct Modes]] covers hardware-specific paths.
2. Select **Drives -> Choose Source Drive**.
3. Match the selected source against the model, serial number, capacity, and connection notes recorded earlier.
4. Select **Drives -> Choose Destination**.
5. Choose either the intended image file or the intended destination drive.
6. Recheck the source and destination together before continuing.

The destination selection is destructive. If there is any uncertainty about the selected device or image path, disconnect or cancel and identify the devices again.

## 5. Connect and Inspect

1. Select **Connect**.
2. Confirm that the source shown in the interface is the expected device.
3. Review the project, domain, source, and destination fields.
4. Request **SMART** data when it is available and record the result.
5. Use **Analyze** or **Extended Analyze** only when appropriate.
6. Stop and reassess if the source is missing, the wrong device is displayed, the destination is unavailable, or the device repeatedly resets.

The interface and status fields are described in [[Basics of Operation]]. SMART and analyze results are observations, not a guarantee that a source is healthy or that all files will be recoverable.

## 6. Start a Basic Recovery

For a normal sequential recovery:

1. Confirm that **Clone Mode** is selected.
2. Confirm the source, destination, project, and domain one more time.
3. Select **Start**.
4. Monitor the current status, current position, remaining LBAs, current rate, recent rate, and error or retry behavior.
5. Let the recovery proceed only while the source, destination, and host remain stable.

Read [[Clone Mode]] and [[Recovery Phases]] for the meaning of phases and map states. A high percentage or transfer rate does not by itself prove that the important files are recoverable.

## 7. Stop and Resume Safely

Stop the recovery when the source becomes unstable, the destination is not behaving as expected, the host requires attention, or the current strategy needs reassessment.

1. Select **Stop** and wait for the operation to finish stopping.
2. Select **File -> Save Project**.
3. Preserve the project log, domain file, and destination state.
4. Record the reason for stopping and any observed errors, resets, or hardware changes.
5. Disconnect or power down devices only after the operation has stopped and any required writes have completed.

To resume:

1. Reconnect the same source and destination hardware, or select the same image paths.
2. Confirm device identity and capacity again.
3. Open the saved project with **File -> Open Project**.
4. Re-select the source and destination.
5. Select **Connect**, review the status, and start only after the configuration is confirmed.

Do not reset the map or create a new project merely because the recovery was interrupted. First determine whether the existing project can be resumed.

## 8. Preserve and Validate the Result

When the recovery reaches a useful stopping point:

1. Stop the operation cleanly.
2. Preserve the project log, domain file, and destination state.
3. Record the final map state and any unread or skipped regions.
4. Validate the destination using a copy or read-only workflow where possible.
5. Do not treat a completed clone as proof that every file is intact.
6. For filesystem-aware recovery or selected-file extraction, work from the destination or Virtual Disk workflow rather than exposing the source to ordinary filesystem tools.

Use [[OSCViewer]] to inspect map patterns and [[Virtual Disk Mode]] when the next step requires controlled access to recovered data.

## Stop Conditions

Stop the operation and reassess when:

- The source or destination identity is uncertain.
- The source is being mounted or written by another process.
- The destination is smaller than the selected source or domain.
- The source repeatedly disconnects, resets, or becomes inaccessible.
- The host, controller, relay, or destination is unstable.
- The project or map state cannot be located or does not match the selected devices.
- The operation is producing unexpected writes or behavior.

Do not continue by guessing at a mode, device, timeout, firmware setting, or kernel parameter. Record the observations and consult [[Compatibility]], [[Modes]], or [[Direct Modes]] as appropriate.
