### NVMe SSDs
NVMe SSDs will not show up in the default passthrough mode. <a href="https://github.com/ISpillMyDrink/OpenSuperClone/wiki/Basics-of-Operation#generic-source-device">Generic Source Device Mode</a> must be used.

### Passthrough ATA Mode in Kernel >4.4
On kernel >4.4 there is no longer any ATA return data in ATA-passthrough mode. This does not have a major effect on program operation, although certain optimizations will not happen. But this can effect how some of the scripts work in CLI mode.

### OSCDriver
From the original HDDSuperClone documentation:
>The virtual driver seems to work well with Linux kernel 3.13 (Ubuntu 14.04) [...]. Kernel 4.18 (Ubuntu 18.04.2) seems to be unusable with the virtual driver, and just locks up no matter what. So somewhere between 3.13 and 4.18 some changes were made that do not work well with the virtual driver. The good news is that starting with kernel 5.0 (Ubuntu 18.04.3), and also 5.3 (Ubuntu 18.04.4), the virtual driver seems to work very well, even better than back at 3.13.

OpenSuperClone 2.4 adds support for kernel 5.15 to 5.19.11, version 2.5 extends this support to kernel 5.19.12 to 6.1.12. There are no known issues with those versions at this time.