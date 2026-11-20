<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# FreeBSD Boot and Cross-OS Notes

Read with `pro/procedures/efi-boot.md` before
changing a FreeBSD loader, its console setting or
`vfs.root.mountfrom`, and before sharing a disk
between FreeBSD and Linux.

## Cross-OS Compatibility

- **ext2fs driver:** FreeBSD can mount ext2/ext3
  partitions (`mount -t ext2fs /dev/daXpY /mnt`).
  However, the driver cannot handle modern ext4
  features (`metadata_csum_seed`, `orphan_file`).
  Use plain ext2 for partitions shared between
  FreeBSD and Linux.
- **Swap:** FreeBSD and Linux swap formats are
  incompatible. Each OS needs its own swap partition
  or skip swap on one OS.
- **ZFS:** Linux (OpenZFS) and FreeBSD ZFS are
  compatible at the pool level, but mixing is not
  recommended for root pools.

## Console Configuration

The correct `console` setting in `/boot/loader.conf`
depends on the platform and architecture:

| Platform                    | Console setting   |
|-----------------------------|-------------------|
| Physical server (VGA)       | `vidconsole`      |
| Physical server (serial)    | `comconsole`      |
| UTM / QEMU **x86_64** (EFI)| `vidconsole`      |
| UTM / QEMU **ARM64** (EFI) | `efi`             |
| QEMU with `-nographic`      | `comconsole`      |

**x86_64 QEMU/UTM:** QEMU emulates a VGA text-mode
adapter on x86_64, so `vidconsole` works. Using
`console="efi"` on x86_64 causes "Display output is
not active" in UTM — the EFI framebuffer console is
not initialized by x86_64 QEMU firmware.

**ARM64 UTM:** No VGA text mode exists on ARM64.
`vidconsole` fails. The `efi` console uses the EFI
framebuffer — this is the one that shows the boot
menu on the VM display. **Use `console="efi"` only
for ARM64 UTM/QEMU EFI VMs.**

If the wrong console is set, the loader prints
"console ... is unavailable" and "no valid
consoles!" and falls back to `spinconsole` (which
discards all output). The kernel may boot but
produce no visible output and potentially fail
silently. SSH may still work if the kernel fully
boots.

**Quick fix from the loader prompt:**
```
set console="vidconsole"   # x86_64
set console="efi"          # ARM64
boot
```

## Boot Loader (Lua-based, 14.x+)

Starting with FreeBSD 14.x, the boot loader uses
Lua scripts in `/boot/lua/`. The entry point is
`/boot/lua/loader.lua`.

- **If `/boot/lua/loader.lua` is missing,** the
  loader drops to an `OK` prompt instead of booting
  the kernel. This looks like a boot failure but the
  kernel and root filesystem may be intact.
- **Quick fix from the `OK` prompt:**
  ```
  load kernel
  load -t rootfs ufs:/dev/ada0p2
  boot
  ```
  (Replace `ada0p2` with the actual root partition.)
- **Permanent fix:** re-extract `base.txz` which
  contains `/boot/lua/`.
- **When extracting `base.txz` manually** (e.g.
  during SSH-only OS replacement), always verify
  `/boot/lua/loader.lua` exists after extraction.
  A tar truncation error can silently skip files.
