<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# Feature: access

Lifts the refusal for creating or widening access:
new accounts, SSH keys, sudoers lines, deploy
users, SSH certificates (`CLAUDE.md` → What Heinzel
does not do). The ethics rule decides first: access
is created for a person or pipeline the operator
names, on a machine the operator is responsible
for, and never to get into a system.

## Before the First Step

1. **Who is it for?** A named person or a named
   pipeline. One account per person, no shared
   accounts, no second key "just in case".
2. **Ask before every account, key and sudo line**,
   with the exact line that will be written and
   the way back (`rules/way-back.md`): the command
   that removes it again.
3. **The smallest right that does the job.** A
   system account without a login shell for a
   pipeline. Sudo for the named commands with full
   paths, never `ALL` unless the user writes that
   word themselves.

## Accounts

- Linux: `useradd`; FreeBSD: `pw useradd`; macOS:
  `sysadminctl`. Check `--help` on the host first.
- A person gets a login shell and no password
  unless the user asks for one. A pipeline gets
  `nologin`.
- Verify with `id <name>` and `getent passwd
  <name>`.
- Removing an account asks first and names what
  goes with it: home directory, crontab, running
  processes, files owned elsewhere
  (`find / -xdev -user <name>` before, not after).
  Way back: an archive of the home directory.

## SSH Keys

The guard keeps blocking every write to a key
file, with this feature too: `authorized_keys`,
`chmod` and `chown` on `.ssh`, private keys. So:

- **Generating a key pair** for a pipeline happens
  on the workstation, never on the server. The
  private key goes where the user says and never
  under the heinzel checkout (`rules/secrets.md`).
- **Installing a public key** for an account that
  can already log in: `ssh-copy-id -i <key>.pub
  <user>@<host>`, which this feature lifts.
- **Installing one for an account that cannot log
  in yet** is the user's step: hand over the
  `sh operator` block from
  `pro/procedures/deploy-user.md`, then verify
  owner, modes and the last line read-only.
- An existing key copied to another host or
  account widens access like a new one: ask the
  same way.

## Sudo

- One file per subject in `sudoers.d` (FreeBSD:
  `/usr/local/etc/sudoers.d`). Never edit the main
  `sudoers` file.
- `visudo -f` opens an editor and heinzel has no
  terminal for it. Write the lines to a temporary
  file, check that file, install it, check the
  whole configuration:

  ```
  visudo -c -f /root/deploy.sudoers
  install -m 0440 -o root -g root \
    /root/deploy.sudoers /etc/sudoers.d/deploy
  visudo -c
  ```

  On FreeBSD the group is `wheel`. A file that
  fails the first check is never installed.
- Back up first (`rules/backups.md`). A broken
  sudoers file locks sudo for everybody: keep the
  root session open until `sudo -n true` has
  worked in a second, fresh login.
- On OpenBSD the file is `/etc/doas.conf`; check
  with `doas -C /etc/doas.conf`.

## Deploy Users

Read `pro/procedures/deploy-user.md`. It replaces
the report heinzel hands over in
`rules/deployment.md`: with this feature heinzel
creates the account, the directory and the sudo
line itself.

## SSH Certificates

- Sign on the workstation or the CA host, never on
  the managed server. The CA private key does not
  leave where the user keeps it and is never read.
- Always with an identity, principals and an end
  date: `ssh-keygen -s <ca> -I <identity> -n
  <principal> -V +<period> <key>.pub`. Check the
  flags with `ssh-keygen --help` first. Ask for
  the period; propose days or weeks, not years.
- Show the result with `ssh-keygen -L -f
  <key>-cert.pub`.
- Making a server trust a CA (`TrustedUserCAKeys`)
  is a change to `sshd_config`. The guard blocks
  it for everybody: hand the line to the user.

## Afterwards

- Record every account, key and sudo line in the
  server's `memory.md`: who, for what, since when.
  Fingerprints, never key material.
- Log the change (`rules/changelog.md`).
