

### OSCDriver
From the original HDDSuperClone documentation:
>The virtual driver seems to work well with Linux kernel 3.13 (Ubuntu 14.04) [...]. Kernel 4.18 (Ubuntu 18.04.2) seems to be unusable with the virtual driver, and just locks up no matter what. So somewhere between 3.13 and 4.18 some changes were made that do not work well with the virtual driver. The good news is that starting with kernel 5.0 (Ubuntu 18.04.3), and also 5.3 (Ubuntu 18.04.4), the virtual driver seems to work very well, even better than back at 3.13.

OpenSuperClone 2.4 adds support for kernel 5.15 to 5.19.11, version 2.5 extends this support to kernel 5.19.12 to 6.1.12.
Most testing is done on kernel 5.15.