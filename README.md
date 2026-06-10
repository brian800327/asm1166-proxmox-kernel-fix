# Proxmox VE ASM1166 SATA Controller Passthrough Fix

> Build a custom Proxmox VE kernel that adds the missing ASMedia ASM1166 PCI reset quirk, so an ASM1166 SATA controller can be passed through to a NAS/DSM VM without triggering problematic PCI bus resets.

## Background

This note documents a real troubleshooting and recovery workflow for an ASMedia ASM1166 SATA controller used with PCI passthrough on Proxmox VE.

The controller was already bound to `vfio-pci` and assigned to a NAS/DSM virtual machine, but the guest could not reliably see the disks. Host logs showed that passthrough/start attempts were still triggering PCI reset behavior against the controller.

The related upstream/proxmox quirk already existed for ASM1164, but not ASM1166. The fix was to add ASM1166's PCI ID to the same `quirk_no_bus_reset` path and build a co-installable custom Proxmox kernel.

## Tested Environment

- Proxmox VE 9.x / Debian Trixie based host
- Kernel source package family: `proxmox-kernel-7.0`
- Stock kernel observed: `7.0.6-2-pve`
- Custom kernel built: `7.0.6-2-asm1166-pve`
- PCI device: ASMedia ASM1166 SATA Controller
- PCI ID: `1b21:1166`
- Device role: PCI passthrough to a NAS/DSM VM

Internal IPs, passwords, hostnames, and environment-specific identifiers are intentionally omitted.

## Symptoms

The ASM1166 controller appeared on the host and was bound to `vfio-pci`:

```text
SATA controller [0106]: ASMedia Technology Inc. ASM1166 Serial ATA Controller [1b21:1166]
Kernel driver in use: vfio-pci
Kernel modules: ahci
```

The live reset methods still included bus reset:

```bash
cat /sys/bus/pci/devices/0000:06:00.0/reset_method
```

Example problematic output:

```text
pm bus
```

`dmesg` showed secondary bus reset activity during passthrough/start attempts:

```text
vfio-pci 0000:06:00.0: resetting
pcieport ... unlocked secondary bus reset via: pci_reset_bus_function+...
vfio-pci 0000:06:00.0: vfio_bar_restore: reset recovery - restoring BARs
```

## Root Cause

In the inspected Proxmox kernel source, `drivers/pci/quirks.c` already contained a no-bus-reset quirk for ASMedia ASM1164:

```c
DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ASMEDIA, 0x1164, quirk_no_bus_reset);
```

But there was no equivalent entry for ASM1166 (`1b21:1166`).

Because ASM1166 was not covered by the existing ASM1164 quirk, the kernel still allowed bus reset behavior that caused passthrough instability.

## Fix

Add ASM1166 to the same quirk table.

File:

```text
submodules/ubuntu-kernel/drivers/pci/quirks.c
```

Patch:

```diff
 DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ASMEDIA, 0x1164, quirk_no_bus_reset);
+DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ASMEDIA, 0x1166, quirk_no_bus_reset);
```

## Safety Strategy

Do **not** overwrite or remove the stock Proxmox kernel.

Instead, build a co-installable custom kernel ABI, for example:

```text
7.0.6-2-asm1166-pve
```

This keeps the official kernel available in GRUB for rollback.

In the Proxmox `pve-kernel.git` Makefile, use:

```make
KREL_EXTRA=-asm1166
PKG_REV_EXTRA=
```

Avoid using only `PKG_REV_EXTRA=+asm1166` unless you fully verify all generated package targets. In this workflow, that caused the aggregate build target to expect a non-existent package target such as:

```text
linux-tools-7.0-dbgsym_7.0.6-2+asm1166_amd64.deb
```

## Build Workflow

### 1. Install build dependencies

On the tested Proxmox VE 9 / Trixie system, dependencies included:

```bash
apt-get update
apt-get install -y \
  build-essential devscripts libncurses-dev flex bison bc \
  libelf-dev libssl-dev git dwarves pahole cpio rsync kmod python3 \
  dh-python dh-sequence-sphinxdoc python3-sphinx \
  asciidoc-base bindgen gawk libdw-dev libiberty-dev libnuma-dev \
  libslang2-dev lz4 python3-dev rustc rust-src rustfmt rust-clippy xmlto
```

If the Proxmox enterprise repository is enabled without a subscription, `apt-get update` may fail with `401 Unauthorized`. Temporarily disable the enterprise source or configure valid credentials before installing build dependencies.

### 2. Clone Proxmox kernel source

```bash
mkdir -p /root/kernel-build
cd /root/kernel-build

git clone --depth 1 https://git.proxmox.com/git/pve-kernel.git
cd pve-kernel

git submodule update --init --recursive
```

### 3. Apply the ASM1166 quirk

Edit:

```text
submodules/ubuntu-kernel/drivers/pci/quirks.c
```

Add:

```c
DECLARE_PCI_FIXUP_HEADER(PCI_VENDOR_ID_ASMEDIA, 0x1166, quirk_no_bus_reset);
```

next to the existing ASM1164 line.

### 4. Set a custom kernel ABI suffix

In the repository Makefile, set:

```make
KREL_EXTRA=-asm1166
PKG_REV_EXTRA=
```

Expected package names become similar to:

```text
proxmox-kernel-7.0.6-2-asm1166-pve_7.0.6-2_amd64.deb
proxmox-headers-7.0.6-2-asm1166-pve_7.0.6-2_amd64.deb
```

### 5. Build only the needed kernel and header packages

If the aggregate `make deb` target fails because of generated `linux-tools-*-dbgsym` package target issues, directly build the kernel and headers package targets:

```bash
make -j4 \
  proxmox-kernel-7.0.6-2-asm1166-pve_7.0.6-2_amd64.deb \
  proxmox-headers-7.0.6-2-asm1166-pve_7.0.6-2_amd64.deb
```

Adjust the version numbers to match your checked-out Proxmox kernel source.

## Installation

Install the custom headers and kernel together:

```bash
dpkg -i \
  proxmox-headers-7.0.6-2-asm1166-pve_7.0.6-2_amd64.deb \
  proxmox-kernel-7.0.6-2-asm1166-pve_7.0.6-2_amd64.deb
```

Verify package state:

```bash
dpkg --audit
dpkg -l | grep '7.0.6-2-asm1166-pve'
ls -l /boot/vmlinuz-7.0.6-2-asm1166-pve /boot/initrd.img-7.0.6-2-asm1166-pve
```

## DKMS Pitfall

Kernel post-install hooks can be blocked by stale manually-added DKMS modules.

In this workflow, a manually registered `i915-sriov-dkms/6.2` DKMS module failed to build against the new 7.0 headers. It was not an installed dpkg package; it was only DKMS-registered.

Check DKMS state:

```bash
dkms status
```

If a stale DKMS registration blocks the kernel/header post-install step, remove only that DKMS registration:

```bash
dkms remove i915-sriov-dkms/6.2 --all
dpkg --configure -a
dpkg --audit
```

Do not delete source trees or unrelated packages unless you have verified they are safe to remove.

## Booting Safely

Before rebooting, confirm the custom kernel exists in GRUB:

```bash
grep -n "asm1166-pve" /boot/grub/grub.cfg
```

Prefer a one-shot boot into the custom kernel first, while keeping the stock kernel as the default rollback path.

After the one-shot boot, verify the running kernel:

```bash
uname -r
```

Expected:

```text
7.0.6-2-asm1166-pve
```

If the custom kernel is not made the permanent default, the next normal reboot should return to the stock Proxmox kernel. This is useful during validation.

## Verification After Reboot

Check the running kernel:

```bash
uname -a
```

Check the ASM1166 reset methods:

```bash
cat /sys/bus/pci/devices/0000:06:00.0/reset_method 2>/dev/null || true
```

Check PCI binding:

```bash
lspci -nnk -s 06:00.0
```

Check logs:

```bash
dmesg | egrep -i '06:00.0|1b21:1166|bus reset|vfio|quirk' | tail -120
```

Check VM status and passthrough configuration:

```bash
qm status <VMID>
qm config <VMID> | egrep -i '^name:|^machine:|^hostpci|^sata|^scsi|^boot|^ostype'
```

Success criteria:

- Running kernel is the custom `*-asm1166-pve` ABI.
- ASM1166 remains bound to `vfio-pci`.
- `reset_method` no longer exposes/uses the problematic `bus` reset path for ASM1166.
- `dmesg` no longer shows secondary bus reset activity for the ASM1166 device when starting the VM.
- The NAS/DSM guest can see the disks behind the ASM1166 controller.
- Other VMs/containers and important host services continue to run normally.

## Rollback

If the custom kernel causes problems:

1. Reboot.
2. Select the stock Proxmox kernel from GRUB Advanced Options.
3. Confirm:

```bash
uname -r
```

4. Keep or remove the custom packages only after the host is stable.

Because the custom kernel was built with a separate ABI suffix, rollback does not require deleting the official Proxmox kernel.

## Notes

- This is a local workaround until ASM1166 receives an equivalent upstream/backported quirk in the Proxmox kernel.
- A custom kernel must be rebuilt when moving to a newer Proxmox kernel version unless the quirk has been accepted upstream/backported.
- Keep build logs and package versions for reproducibility.

## License

MIT
