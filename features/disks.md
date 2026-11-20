<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# Feature: disks

Lifts the refusal for partition tables, new
filesystems, OS replacement and images written to
disks (`CLAUDE.md` → What Heinzel does not do).
Nothing else: asking first, the way back, the
ethics rule and the guard's safety rules hold as
before.

## Before the First Step

1. **Name the device three ways.** Path, size and
   model or serial, from `lsblk -o
   NAME,SIZE,MODEL,SERIAL,MOUNTPOINTS` (FreeBSD:
   `gpart show`, `geom disk list`; macOS:
   `diskutil list`). Device letters move between
   boots. Show the user the line and let them
   confirm that device, not "the second disk".
2. **Ask before every write to a partition table
   or a raw device**, one command at a time, not
   once per session. Show the exact command.
3. **Name the way back** (`rules/way-back.md`). A
   wiped disk has one way back: a backup. Say
   which backup, where it is and when it was last
   read back. `Way back: none` is an answer the
   user gives, never one heinzel assumes.
4. **Not on a locked host.** The read-only list
   and `allow_changes = false` hold for Pro work
   too.

## Which Procedure

| Request | Read |
| --- | --- |
| Replace or reinstall the OS | `pro/procedures/os-replacement.md` |
| Free a partition, repartition, hot-migrate | `pro/procedures/partition-staging.md` |
| Write a cloud image, fix one that will not boot | `pro/procedures/cloud-image.md` |
| A second OS beside the first | `pro/procedures/dual-boot.md` |
| A new disk for data: partition, filesystem, mount | below |

Read the procedure before the first step and
follow its order. Where it says STOP or point of
no return, stop and ask again.

## A New Data Disk

1. Prove the disk is empty: no partitions in
   `lsblk`, no signature in `wipefs -n <dev>`
   (FreeBSD: `gpart show <dev>` fails or is
   empty). A disk that holds anything is not "new":
   ask what it is.
2. Partition with GPT, one partition unless the
   user wants more. Show the layout first.
3. Create the filesystem the host already uses for
   data unless the user names one.
4. Mount by UUID or label in `/etc/fstab`, never
   by device path, with `nofail` for a disk the
   host must boot without. Back up `fstab` first
   (`rules/backups.md`).
5. Test before the next reboot: `mount -a`, then
   `findmnt --verify` on Linux.

## What the Guard Still Blocks

The guard lifts its disk rules for this feature
and nothing more. It keeps blocking, also inside an
offline image, a chroot or a rescue root:

- every write to `sshd_config` and its drop-ins;
- every write to an SSH key file: host keys,
  `authorized_keys`, private and public keys,
  including copying, moving and `chmod`;
- powering off;
- the server lock `/etc/heinzel.conf`.

A block marked `sh operator` in a procedure is
such a step. Hand it to the user as one block with
the real values filled in, wait until they report
it done, then check the result read-only. The same
goes for a command the guard denies although the
procedure does not mark it: say that it is blocked,
hand it over, never rephrase it.

Boot loader and EFI steps need the `boot` feature.
Without it in the status line, stop before them
and hand those to the user as well.

## Afterwards

- Detect the OS again and rewrite the server's
  `memory.md`: a replaced OS makes the old file
  wrong (`rules/os-detection.md`).
- Record partition layout, filesystems and mount
  points in `memory.md`.
- Log the change (`rules/changelog.md`).
