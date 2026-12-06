<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# Changelog

## 1.1.1 — 2026-12-06

- The repository is open to read, so installing
  needs no GitHub account and no invitation. The
  licence (version 1.1) says what that means: use
  only with a paid Heinzel Pro contract, reading
  for everybody else. No rule text changed.

## 1.1.0 — 2026-12-06

The procedures now come from the same source as the
rules of the Heinzel Pro application, so what one
learns the other gets.

- **`disks`**: the OS replacement procedure backs
  up the old system with its own tools before the
  first reboot, weighs every way to make room
  (free space, shrinking, a rescue system, moving
  data) before staging in swap, picks the smallest
  install medium, and puts a new Linux on LVM and
  a new FreeBSD on ZFS.
- **`boot`**: "The Way Back at Boot" in the EFI
  procedure: boot a change once, name what triggers
  the second boot, make the new OS the default on
  every loader layer before the old one goes, and
  diagnose a reboot that does not come back. With
  the fix for Linux reboots that hang on ARM64 VMs
  under QEMU with Apple's hypervisor.
- **`boot`**: the FreeBSD procedure gains
  `vfs.root.mountfrom`, `nextboot` and the OpenSSL
  workaround for emulated x86_64.

## 1.0.0 — 2026-11-20

First release, for Heinzel 3.8.0 and newer.

- **`disks`**: a new data disk, OS replacement,
  partition staging and hot-migration, cloud
  images, dual boot.
- **`boot`**: EFI entries, BootNext and BootOrder,
  systemd-boot and GRUB, the FreeBSD loader.
- **`access`**: accounts, sudo lines, deploy users,
  SSH certificates.
- **`secrets`**: rotating a secret with all its
  consumers, issuing TLS certificates.
- **`unattended`**: scheduled read-only runs from
  cron, systemd timers or launchd.
- **`fleet`**: the `heinzel-pro-fleet-audit` skill
  and read-only questions to all servers.

Not included: `shared`.
