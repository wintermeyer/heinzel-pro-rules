<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# FreeBSD Boot Loader and Console

<!-- cli -->
Read with `rules/efi-boot.md` before
changing a FreeBSD loader, its console setting or
`vfs.root.mountfrom`, and before sharing a disk
between FreeBSD and Linux.
<!-- app -->
Part of the OS replacement capability of Heinzel Pro.
The open rule set (`freebsd`) reads the loader and
its config; this file is for changing them during an
OS replacement or a dual-boot setup, where every
writing command waits for a person unless the
session changes alone (rwx).
<!-- end -->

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
not active" in UTM: the EFI framebuffer console is
not initialized by x86_64 QEMU firmware.

**ARM64 UTM:** No VGA text mode exists on ARM64.
`vidconsole` fails. The `efi` console uses the EFI
framebuffer, the one that shows the boot menu on the
VM display. **Use `console="efi"` only for ARM64
UTM/QEMU EFI VMs.**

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

## `vfs.root.mountfrom`

Always set `vfs.root.mountfrom` explicitly in
`/boot/loader.conf` (e.g.
`vfs.root.mountfrom="ufs:/dev/ada0p3"`):
auto-detection can fail after a cross-OS replacement
<!-- cli -->
or when EFI boot entries change. Back up the file
first (`rules/backups.md`), and name the device
the way the real hardware does, not the way QEMU
did (`rules/os-replacement.md` §"QEMU Device Name
Mapping").
<!-- app -->
or when EFI boot entries change. Back up the file
first (`backups`), and name the device the way the
real hardware does, not the way QEMU did
(`os-replacement`, "QEMU Device Name Mapping").
<!-- end -->

## Boot a Change Once

A new kernel or a loader variable is tried once
<!-- cli -->
with `nextboot` before it becomes permanent
(`rules/efi-boot.md` §"The Way Back at Boot"):
<!-- app -->
with `nextboot` before it becomes permanent
(`efi-boot`, "The Way Back at Boot"):
<!-- end -->

- `nextboot -k <kernel>` boots `/boot/<kernel>/`
  once; the next boot takes the default again.
- `nextboot -e <var>=<value>` sets a loader
  variable once, so a `vfs.root.mountfrom` or
  console guess is tested before it goes into
  `loader.conf`.

Read `man nextboot` on the host first: on ZFS root
it works through the pool's boot environment
rather than `/boot/nextboot.conf`. Write
`loader.conf` only after a login into the tried
state worked.

## QEMU/UTM Emulated x86_64 Workarounds

**OpenSSL SIGSEGV on emulated Skylake CPU:**
FreeBSD's base `sshd` (and `openssh-portable`)
crash with signal 11 when OpenSSL's hardware-
accelerated crypto (AES-NI, AVX assembly) runs on
QEMU's emulated Skylake CPU. The crash occurs
during RSA key loading.

**Fix:** disable OpenSSL hardware acceleration with
<!-- cli -->
`OPENSSL_ia32cap=0`. Replacing `/usr/sbin/sshd` with
a wrapper touches an SSH binary: show the user the
block and ask first, as for every write here.
<!-- app -->
`OPENSSL_ia32cap=0`. Replacing `/usr/sbin/sshd` with
a wrapper touches an SSH binary: it waits for a
person, as every write here does.
<!-- end -->

```
# For base sshd (only with user confirmation):
mv /usr/sbin/sshd /usr/sbin/sshd.real
cat > /usr/sbin/sshd << 'EOF'
#!/bin/sh
export OPENSSL_ia32cap=0
exec /usr/sbin/sshd.real "$@"
EOF
chmod +x /usr/sbin/sshd
```

Base-system updates restore the real binary;
re-check the wrapper after every
`freebsd-update install`.

This affects ANY program using OpenSSL crypto on
emulated x86_64 QEMU. If other services crash with
SIGSEGV in libcrypto, apply the same workaround.

**Does not affect:** native ARM64 UTM VMs (Apple
Silicon with HVF), physical servers, or QEMU VMs
with KVM hardware virtualization.
