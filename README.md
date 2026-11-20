<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# Heinzel Pro rule pack

The rules that let [Heinzel](https://github.com/wintermeyer/heinzel)
do the work it otherwise answers with "This is a
Heinzel Pro feature". For Heinzel Pro customers.

**Not MIT.** This repository is commercial and
private. The terms are in `LICENSE`; every file
carries `SPDX-License-Identifier:
LicenseRef-Heinzel-Pro`. Do not copy files or text
from here into a fork of Heinzel, an issue, a pull
request or an extension of your own.

## Install

In your Heinzel checkout, version 3.8.0 or newer:

    $ bin/heinzel-extension add --pro git@github.com:wintermeyer/heinzel-pro-rules.git
    Installed heinzel-pro 1.0.0 in pro/ (license: LicenseRef-Heinzel-Pro).
    Features: disks boot access secrets unattended fleet
    heinzel-extension: linked skill heinzel-pro-fleet-audit
    Heinzel Pro is not MIT: read pro/LICENSE.

Start a new session. Its first lines show what is
active:

    heinzel 3.8.0 extensions:
      heinzel-pro 1.0.0 (pro/): active, features: disks boot access secrets unattended fleet

Updates come with Heinzel's own: at session start
in Claude Code, and with `bin/heinzel-update`. To
leave: `bin/heinzel-extension remove pro`.

## What it lifts

| Feature | Heinzel can now | Example request |
| --- | --- | --- |
| `disks` | partition, create filesystems, replace an OS, write images | "Partition the new 2 TB disk and mount it on /srv/data" |
| `boot` | change boot loaders and EFI entries | "Boot the new kernel once with BootNext" |
| `access` | create accounts, sudo lines, deploy users, SSH certificates | "Set up a deploy user for the shop on web1" |
| `secrets` | rotate secrets, issue certificates | "Rotate the database password of the shop" |
| `unattended` | set up runs with nobody at the keyboard | "Email me a housekeeping report every morning" |
| `fleet` | compare all servers | "Run a fleet audit" |

`shared` (one checkout for several people) is not
in this version. Heinzel keeps refusing it.

## What stays as it is

Pro lifts refusals and nothing else.

- Heinzel asks before every change and names the
  way back.
- The guard's safety rules hold for everybody: no
  halt or poweroff, no write to `sshd_config`, no
  write to an SSH key file, no change to the
  server lock. Where a procedure needs such a
  step, Heinzel hands you the command and checks
  the result afterwards.
- An unattended run reads and reports. It never
  changes a server.
- A fleet run compares. Fixes happen host by host.

## Layout

    extension.conf      manifest: name, version, the Heinzel version it fits
    LICENSE             the terms
    features/           one file per feature; its presence lifts the refusal
    procedures/         the long procedures the feature files point to
    skills/             skills, linked into .claude/skills/ on install

## Working on it

    $ sh ../heinzel/bin/heinzel-extension lint "$PWD"
    ok   heinzel-pro 1.0.0
    $ sh bin/check-width
    check-width: ok
    $ python3 bin/check-guard ../heinzel
    check-guard: 102 blocks, 5 operator blocks denied as expected, 0 unmarked

`check-guard` needs a Heinzel checkout that has
this pack installed in `pro/`.

- A new file starts with the SPDX line, or `lint`
  fails.
- Shipping `features/<name>.md` lifts that refusal
  for every customer. Add one only with a
  procedure that says what to ask, what the way
  back is and what the guard still blocks.
- A command block the guard blocks for everybody
  is marked `sh operator`: the user types it.
  `check-guard` finds the ones that are not.
- Rule files wrap at 80 characters.
- `heinzel = 3` in `extension.conf` binds this
  pack to Heinzel 3.x. A new Heinzel major needs a
  new release here; until then Heinzel reports the
  pack as inactive and refuses as before.
- Bump `version` and add a `CHANGELOG.md` entry
  with every change customers receive.
