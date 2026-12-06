<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# Rotating a Secret

Part of the secret rotation capability of Heinzel
Pro. The open rule set keeps secrets out of sight
and, when one has leaked, maps the blast radius and
recommends rotating (`secrets`); here the rotation
is done, as one approved piece of work with the
audit trail. Nothing here runs unattended.

## Why a plan first

Every consumer still using the old value breaks the
moment it changes: app configs and `.env` files,
connection strings, other services, cron jobs,
backup and monitoring scripts, and clients on other
hosts. A rotation without the list is an outage
with a delay.

## The order

1. **The leak or the reason.** Where the value is
   seen (a journal line, a shell history, a process
   list), or why it is due. Never repeat the value.
2. **The consumers.** On this host: `grep -rIl`
   over `/etc`, `/opt`, `/srv`, `/var/www`, the
   unit files (`systemctl cat`), the crontabs, the
   environment files of the units, for the
   variable's name or the file that holds the
   value; never for the value itself. On other
   hosts of the session's set: the same. A consumer
   that cannot be found is written down as unknown
   and the person decides.
3. **The plan**, through `propose_plan`: the new
   value made where the secret lives (a tenant
   secret of Heinzel Pro, a vault, the service's own
   tool), every consumer updated, the reloads and
   restarts in the order the dependencies need
   (`service-reload`), the check for each, and the
   way back: the old value stays valid until the
   last consumer is through, where the system
   allows two values at once (database users,
   API keys with a grace period).
4. **The change**, one consumer at a time, verified
   after each. A value goes into a file created with
   its mode first (`install -m 600 /dev/null
   <file>`), through standard input, never as an
   argument. A tenant secret of Heinzel Pro is
   written as its variable name and set by the
   runtime.
5. **The old value.** Revoked where it was issued,
   deleted where it was stored, after the last
   consumer is through. A leaked value is treated as
   compromised until then.
6. **The record.** `add_journal_entry` with what
   was rotated, where it lives, and which consumers
   changed; the value never. `report_findings`
   closes the finding the leak opened.

## What stays with the operator

A value Heinzel Pro cannot write without seeing it
(a password typed into a vendor's console) is
rotated by the operator; the plan is still made
here, and the consumers are still updated here.
