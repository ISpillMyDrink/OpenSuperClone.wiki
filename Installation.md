# Installation

OpenSuperClone is easiest installed through the `DEB` or `RPM` packages from the [release page](https://github.com/ispillmydrink/opensuperclone/releases).

## Package Installation

Install the package that matches the host distribution and architecture. Review the package contents and installation output, especially if kernel modules or DKMS are involved.

Note that OpenSuperClone requires a kernel module to be installed for Virtual Disk Mode. Whether the module is built automatically depends on the package and distribution. If the installation output does not show a successful DKMS build, install the module manually as described in [[Compiling from Source#oscdriver]], then verify that it is loaded before using Virtual Disk Mode.

## Arch Linux

OpenSuperClone can also be installed via the AUR as [opensuperclone-git](https://aur.archlinux.org/packages/opensuperclone-git). Confirm that the package's build and driver behavior match the intended recovery host.

## Verify the Installation

Before selecting a valuable source disk:

- Confirm that the intended OpenSuperClone build launches.
- Confirm that `oscviewer` launches if map inspection will be needed.
- Confirm that the source and destination can be accessed by the selected mode.
- Confirm that OSCDriver is installed if Virtual Disk Mode will be used.
- Test the workflow with an image, disposable device, or other non-destructive setup.

If the driver or device access fails, stop and resolve the installation or compatibility problem before starting a recovery.

Again refer to [[Compiling from Source]] for instructions on how to build from the latest source.
