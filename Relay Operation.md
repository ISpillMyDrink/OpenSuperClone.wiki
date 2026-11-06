# Relay Operation

OpenSuperClone can be used with generic USB-attached HID relay boards and the YEPKIT YKUSH series of switchable USB hubs to power-cycle drives.

> **Warning:** Relay operation switches power to storage hardware. Incorrect wiring, polarity, voltage, current, or timing can damage the drive, relay, host, or surrounding equipment. Use hardware with known ratings and test with a disposable device before connecting valuable media.

To use the relay functionality, a primary relay board must be selected and relay activation must be chosen as an action in the Advanced Settings and/or Timer Settings.

Supported hardware and available settings depend on the OpenSuperClone build. Confirm that the relay board is recognized, that its control interface has the required permissions, and that the selected relay outputs match the wiring before enabling automatic actions. Test manual activation and deactivation with storage power disconnected first.

### Relay Preflight

1. Identify the relay board, its control interface, voltage/current rating, and the relay output assigned to each power rail.
2. Select the primary relay board in OpenSuperClone and configure the intended Advanced Settings or Timer Settings action.
3. With the drive disconnected from power, activate each relay and verify the expected output and polarity with suitable test equipment.
4. Connect a disposable device, confirm that power-on and power-off behave as expected, and verify that the operating system does not mount it unexpectedly.
5. Only then connect valuable media, and keep the source unmounted and inactive before testing a power cycle.

### Power-Cycling SATA Drives

Power for SATA attached drives is provided by a 5V and a 12V power rail. When power cycling those drives two relays are necessary to switch both rails.

<p align="center"><img src="./img/sata_relay.jpg" alt="Example SATA relay power wiring" width="738"></p>

Use separate switching for the 5V and 12V rails only when the relay hardware and power supply are rated for the drive's startup current. Verify the wiring and relay state with power disconnected before testing. Do not power-cycle a mounted or actively written device.


### Power-Cycling USB-Attached Drives

Power for USB attached drives is provided by a single 5V power rail. It is possible to cut open an USB extension cord, and connect the single wire for power through the USB relay. When doing so it is important to leave as much of the isolation of the cable intact otherwise the signal integrity will decrease resulting in lower transfer speeds and instability.

For USB devices, do not cut or modify a cable unless the wiring, isolation, and electrical limits are understood. A damaged cable or poorly isolated power connection can cause signal errors or unsafe current paths.

<p align="center"><img src="./img/usb_relay.jpg" alt="Example USB relay power wiring" width="738"></p>

A more elegant approach is to use the YKUSH series of switchable USB hubs.
