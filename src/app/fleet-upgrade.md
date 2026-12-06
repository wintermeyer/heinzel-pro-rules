<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# OS Upgrades Across a Fleet

Part of the fleet capability of Heinzel Pro. An
upgrade of the distribution release, or of every
package, on many servers runs as a rollout: the
task on one server first, the canary, with every
approval it needs; a person looks at what it did
and says go; then the same on the others, a few at
a time. The rules of the open set for the host's
family (`debian`, `rhel`, `suse`, `freebsd`) say
how one host is upgraded; this file says how many
are.

## Before the rollout

- The canary is the least important host of the
  group that is like the others: same release, same
  services. Say which and why.
- Every host: free space on `/` and `/boot`, a
  pending reboot already waiting, the backup of the
  night before present (`backups`), and
  `apt-get --dry-run dist-upgrade` or its
  equivalent read for what is removed.
- Hosts that differ from the group (another
  release, a held package, a pinned version) are
  named and left out of the rollout; they get a
  session of their own.

## On each host

1. The upgrade runs as a job on the host
   (`ssh-connections`, section 4), never inside the
   call: a dropped connection must not leave it half
   done.
2. After the job: `verify-before-reporting` on the
   services the host runs, `needrestart -b` for what
   runs old libraries, and the reload or restart of
   those services (`service-reload`).
3. The reboot is its own step, the last one, after
   the result was read and a person said so. It is
   never on the same line as the upgrade.
4. A host that fails stops the wave. Nothing runs on
   the next host until a person has read the failure
   and said go again.

## After

`add_journal_entry` on every host with the release
or the package set before and after;
`update_server_memory` with the new release. A
finding for every host that was left out, so that
it is not forgotten (`report_findings`).
