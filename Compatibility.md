### NVMe SSDs
NVMe SSDs will not show up in the default passthrough mode. <a href="https://github.com/ISpillMyDrink/OpenSuperClone/wiki/Basics-of-Operation#generic-source-device">Generic Source Device Mode</a> must be used.

### Passthrough ATA Mode in Kernel >4.4
On kernel >4.4 there is no longer any ATA return data in ATA-passthrough mode. This does not have a major effect on program operation, although certain optimizations will not happen. But this can effect how some of the scripts work in CLI mode.

### OSCDriver
The virtual driver seems to work well with Linux kernel 3.13. Kernel 4.18 seems to be unusable with the virtual driver, and just locks up no matter what. So somewhere between 3.13 and 4.18 some changes were made that do not work well with the virtual driver. Starting with kernel 5.0, and also 5.3, the virtual driver seems to work very well, even better than back at 3.13.

### Host Setup
Use the following as a deliberate compatibility baseline for an older direct-I/O recovery board. These settings reduce hardware mediation between OpenSuperClone, the SATA controller, the kernel, and DMA, but they are not a universal recipe. Change one setting at a time and verify the result on the exact board, kernel, and OpenSuperClone build.

Firmware setting | Why it can be sensible | Caution
-- | -- | --
Secure Boot disabled | The recovery driver or DKMS module may be unsigned. Disabling Secure Boot allows the tested module to load without signing it. | Prefer signing modules when the deployment can support it; document the security tradeoff.
CPU virtualization disabled | Removes a virtualization layer that is not useful on a bare-metal recovery host and reduces the number of firmware paths involved in PCI access. | Usually not a direct requirement for native SATA; leave enabled if other bench tooling needs it and testing is clean.
Intel VT-d or AMD IOMMU disabled | Prevents DMA remapping from changing how a low-level driver reaches controller memory and device buffers. | Not universally required. A tested driver may work with IOMMU enabled; disabling it reduces isolation, so record the reason.
SATA controller in AHCI mode | Required for the Direct AHCI path and the controller/register model OpenSuperClone expects. | Changing IDE/AHCI can change port numbering and may affect the installed OS. Prepare the OS before changing it.
SATA hot swap/hot plug enabled on used ports | Makes link removal/reappearance and controlled power cycling more predictable on boards that gate hot-plug behavior in firmware. | It does not make live cable insertion safe and is not needed for every controller. Follow the board manual.
Above 4G decoding disabled | Can avoid PCI MMIO address-placement or legacy direct-access problems on older boards and software that expects controller resources below 4 GB. | Modern PCIe devices may need it; disabling it can prevent devices from enumerating. Treat this as a compatibility test, not a general performance setting.


<p><code>iomem=relaxed</code> and <code>iommu=off</code> are kernel boot parameters, not BIOS settings. They belong in the Linux boot configuration only after the hardware has been tested with the default kernel policy.</p>
<ul>
<li><code>iomem=relaxed</code> relaxes Linux's strict handling of some I/O memory resource access. A low-level storage tool or driver may need this to map or inspect controller MMIO registers directly. It weakens protection against unsafe userspace/kernel access, so use it only on a dedicated recovery host and verify the driver actually requires it.</li>
<li><code>iommu=off</code> disables the kernel IOMMU. This can prevent DMA mapping or remapping from interfering with a direct-I/O driver, especially on older hardware or an untested driver stack. It also removes DMA isolation, so it should not be used as a casual optimization.</li>
</ul>