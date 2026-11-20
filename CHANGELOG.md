<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# Changelog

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
