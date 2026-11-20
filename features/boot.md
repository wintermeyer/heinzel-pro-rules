<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# Feature: boot

Lifts the refusal for boot loaders and EFI entries
(`CLAUDE.md` → What Heinzel does not do). A kernel
module or a tunable in a loader config was ordinary
work before and still is.

## Before the First Step

1. **Read the state and keep it.** Save the output
   of `efibootmgr -v` (or `bootctl status`,
   `bless --info`) into the server's `memory.md`
   before changing anything. It is the way back.
2. **Know how the host is reached when it does not
   come up.** Console, IPMI, provider rescue, a
   hypervisor window. Ask the user and say it in
   the question. With SSH as the only way in, a
   failed boot is final: say that too.
3. **Ask before every change**, with the way back
   in the same message (`rules/way-back.md`).

## The Rules That Prevent a Dead Host

- **New root first, boot loader second.** Never
  point a loader at a filesystem that is not
  written and verified.
- **First boot through BootNext.** A one-shot entry
  falls back to the old loader when the new one
  fails. Change BootOrder only after the new entry
  has booted once.
- **Keep the old entry and the fallback path**
  (`EFI/BOOT/BOOTX64.EFI`, `BOOTAA64.EFI`) until
  the new system has booted and been reached over
  SSH.
- **A reboot asks**, like every reboot.

## Which Procedure

| Request | Read |
| --- | --- |
| EFI entries, BootNext, BootOrder, systemd-boot, GRUB | `pro/procedures/efi-boot.md` |
| FreeBSD loader, console, `vfs.root.mountfrom` | `pro/procedures/freebsd-boot.md` |
| Boot setup for a second OS | `pro/procedures/dual-boot.md` |
| Boot loader step of an OS replacement | `pro/procedures/os-replacement.md` |

Partitioning or formatting the EFI system partition
is disk work and needs the `disks` feature.

## Afterwards

- Read the state again and compare it with what
  was planned.
- After the reboot, log in with a fresh connection
  (`CLAUDE.md` → SSH Options) and confirm the
  running kernel and root device.
- Record loader, entries and the fallback in
  `memory.md`; log the change
  (`rules/changelog.md`).
