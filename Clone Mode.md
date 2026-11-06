# Clone Mode

Clone Mode performs a sequential recovery from the source disk to a destination disk or image file. It is the normal workflow for creating a sector-by-sector clone or image and can be stopped and resumed using the saved project and map state.

> **Safety warning:** Verify the source and destination independently. Never select the source as the destination or expose it to writes.

## Before You Start

- Complete [[Getting Started]] and identify the source and destination by stable device properties.
- Confirm that the destination has enough capacity for the selected source or domain.
- Create or open a project in a secure location.
- Choose a connectivity mode appropriate to the source and hardware. See [[Modes]] and [[Direct Modes]].
- Disconnect automatic filesystem access to the source.

## Start a Clone

1. Select **Clone Mode**.
2. Select **Drives -> Choose Source Drive** and verify the model, serial number, capacity, and connection.
3. Select **Drives -> Choose Destination** and verify the destination device or image path.
4. Confirm the project, domain, source, and destination fields together.
5. Select **Connect** and inspect the displayed source.
6. Select **Start**.

Monitor the current phase, current position, remaining LBAs, transfer rates, retries, resets, and device stability. See [[Recovery Phases]] for the purpose of each phase and [[Basics of Operation]] for the interface fields.

## Clone Direction

Enable **Reverse** in the clone settings to run the same phase sequence from the end of the range. The reverse state machine inverts each pass: Phases 1, 3, and 4 read backward, while Phase 2 reads forward. Phase labels do not change, so read them together with the current position and pass direction.

Clone direction is independent of the connectivity mode. Choosing Reverse does not change map states or skip policy; it only changes the order in which the range is processed.

## Stop and Resume

Stop the clone when the source becomes unstable, the destination is unavailable, the host requires attention, or the recovery strategy needs reassessment.

1. Select **Stop** and wait for the operation to finish stopping.
2. Select **File -> Save Project**.
3. Preserve the project log, domain file, and destination state.
4. Record the reason for stopping and any errors, resets, or hardware changes.

To resume, reconnect the same hardware or image paths, open the saved project, re-select and verify the source and destination, confirm the loaded map and domain, then select **Connect** and **Start**.

Do not create a new project or reset the map merely because the clone was interrupted. First determine whether the existing project can be resumed.

## Validate the Result

When the clone reaches a useful stopping point:

1. Stop the operation cleanly.
2. Preserve the project log, domain file, and destination state.
3. Record unread, skipped, or otherwise unresolved regions.
4. Inspect the destination using a read-only workflow where possible.
5. Do not treat a completed clone or a high completion percentage as proof that every file is intact.

Use [[OSCViewer]] to inspect map patterns. Use [[Virtual Disk Mode]] when selected data must be exposed to a filesystem or recovery tool; do not expose the physical source to ordinary filesystem tools.

## Stop Conditions

Stop and reassess when:

- The source or destination identity is uncertain.
- The source repeatedly disconnects or resets.
- The destination is smaller than the selected source or domain.
- The host, controller, relay, or destination is unstable.
- The project or map state does not match the selected devices.
- The operation produces unexpected writes or behavior.

Do not continue by guessing at a mode, timeout, firmware setting, or kernel parameter. Record the observations and consult [[Compatibility]] or the relevant mode documentation.

## Animation

The animation below illustrates a Clone Mode session. It is supplementary; follow the written procedure above for the recovery workflow.

<p align="center"><img src="./img/cloning.gif" alt="Animated example of an OpenSuperClone Clone Mode recovery" width="738"></p>
