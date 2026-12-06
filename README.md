<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# Heinzel Pro rule pack

The rules that let [Heinzel](https://github.com/wintermeyer/heinzel)
do the work it otherwise answers with "This is a
Heinzel Pro feature".

> **Open to read, licensed to Heinzel Pro customers
> only.** This is not open source and not MIT. You
> may install and use it only while you have a paid
> [Heinzel Pro](https://heinzel-pro.de) contract.
> Everybody else may read it here and nothing more:
> no installing, no copying, no passing it on. The
> terms are in [`LICENSE`](LICENSE).

## Who may use it

| You have | You may |
| --- | --- |
| a paid Heinzel Pro tariff, hosted or on your own servers | install the pack in your Heinzel checkouts, read it, change it for your own operations |
| the free tariff, a trial, or no contract | read it on this page |

The repository is public so that a customer needs no
GitHub account and no invitation: Heinzel clones it
over HTTPS from any machine. That is a convenience
for customers, not a grant to anybody else. The
right ends with the contract; then run
`bin/heinzel-extension remove pro`.

Every file carries `SPDX-License-Identifier:
LicenseRef-Heinzel-Pro`. Do not copy files or text
from here into a fork of Heinzel, an issue, a pull
request or an extension of your own.

## Install

Ask Heinzel, version 3.9.0 or newer, for such work.
It asks whether you have a Heinzel Pro subscription
and installs the pack on your yes. Or run it
yourself in your Heinzel checkout:

    $ bin/heinzel-extension pro-confirm
    Installed heinzel-pro 1.1.1 in pro/ (license: LicenseRef-Heinzel-Pro).
    Features: disks boot access secrets unattended fleet
    Heinzel Pro is not MIT: read pro/LICENSE.
    heinzel-extension: linked skill heinzel-pro-fleet-audit
    Recorded: you have a Heinzel Pro subscription. Features: disks boot access secrets unattended fleet
    Heinzel Pro's features may be used only with a current Heinzel Pro subscription.
    Thank you for being a customer: https://heinzel-pro.de

Nobody checks a contract: your yes is your word,
and without it the pack lifts nothing. Every piece
of Pro work then opens with a short notice that it
is a Heinzel Pro feature, for subscribers only. The
status line shows what is active:

    heinzel 3.9.0 extensions:
      heinzel-pro 1.1.1 (pro/): active, features: disks boot access secrets unattended fleet
        for Heinzel Pro subscribers only, confirmed 2026-12-06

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
    src/                where the rule texts are edited
    bin/                build and checks

Heinzel reads `features/`, `procedures/` and
`skills/`. It never opens `src/`.

## One source, two readers

The same procedures serve two products: this pack
in a Heinzel checkout, and the
[Heinzel Pro](https://heinzel-pro.de) application,
which ships them in `priv/rules_pro`. They are
edited once, under `src/`:

| Directory | Goes to |
| --- | --- |
| `src/shared/` | `procedures/` and the application |
| `src/cli/` | `procedures/` only |
| `src/app/` | the application only |

Where a shared text has to differ, both versions
stand between marker lines, each alone on its
line. Either half may be missing:

    <!-- cli -->
    4. **The `disks` feature is active.**
    <!-- app -->
    4. **The capability is on.**
    <!-- end -->

A source names another rule as `rules/<name>.md`,
the way the application reads it. For the pack
`bin/build` turns that into
`pro/procedures/<name>.md`, and stops when a pack
text names a rule only the application has.

    $ sh bin/build              # writes procedures/
    $ sh bin/build app DIR      # writes DIR/<name>.md for the application
    $ sh bin/build --check      # fails when procedures/ is stale

`procedures/` is committed, because customers
install with `git clone`. Never edit it by hand.

## Working on it

    $ sh bin/build --check
    build: procedures/ is current
    $ sh ../heinzel/bin/heinzel-extension lint "$PWD"
    ok   heinzel-pro 1.1.1
    $ sh bin/check-width
    check-width: ok
    $ python3 bin/check-guard ../heinzel
    check-guard: 107 blocks, 5 operator blocks denied as expected, 0 unmarked

`check-guard` needs a Heinzel checkout that has
this pack installed in `pro/`.

- A new file starts with the SPDX line, or `lint`
  fails. `bin/build` leaves the line out of the
  application's copy.
- Shipping `features/<name>.md` lifts that refusal
  for every customer. Add one only with a
  procedure that says what to ask, what the way
  back is and what the guard still blocks.
- A command block the guard blocks for everybody
  is marked `sh operator`: the user types it.
  `check-guard` finds the ones that are not. A
  block marked `ini` is the content of a file and
  is not fed to the guard.
- Rule files wrap at 80 characters.
- `heinzel = 3` in `extension.conf` binds this
  pack to Heinzel 3.x. A new Heinzel major needs a
  new release here; until then Heinzel reports the
  pack as inactive and refuses as before.

## Releasing

A rule change is three steps, in this order:

1. A pull request here: edit `src/`, run
   `bin/build`, raise `version` in
   `extension.conf`, add a `CHANGELOG.md` entry.
2. A release here:
   `gh release create v<version>`. Customers get
   it with Heinzel's next update.
3. A pull request in `heinzel-pro`:
   `mix heinzel.pro_rules.sync <version>` reads
   the tag and rewrites `priv/rules_pro`. Nobody
   edits that directory by hand.

A file added to or removed from `src/app/` or
`src/shared/` also needs its capability in the
application's `lib/heinzel_pro/rules/manifest.exs`.
