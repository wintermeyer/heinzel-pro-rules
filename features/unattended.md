<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# Feature: unattended

Lifts the refusal for runs with nobody at the
keyboard: a scheduled `claude -p` from cron, a
systemd timer or launchd (`CLAUDE.md` → What
Heinzel does not do).

## What an Unattended Run May Do

Nobody can answer a question, so an unattended run
does only what never asks:

- **Reading and reporting.** Housekeeping, a
  security audit, a fleet audit, a version check,
  and an email with the result.
- **Nothing that asks.** No restart, no package
  upgrade, no firewall change, no config edit, no
  reboot. When a run meets something that needs a
  decision, it writes it into the report and
  stops there.
- **No Pro work.** A scheduled run never
  partitions, never touches a boot loader, never
  creates access and never rotates a secret, with
  those features active or not.

If the user asks to schedule a change ("upgrade
every Sunday"), say that this is what the host's
own tools are for (`unattended-upgrades`,
`dnf-automatic`, a timer the user owns) and offer
to set that up in an ordinary session.

## Setting One Up

Read `pro/procedures/scheduled-runs.md`. It covers
where the scheduler lives, the command, the dry
run that must come first, the crontab and timer
templates and where the output goes.

The points that are not optional:

- The scheduler runs on the machine with the
  heinzel checkout, never on a managed server.
- One interactive run of the exact prompt first.
- `--permission-mode auto` or stricter, never
  `--dangerously-skip-permissions`.
- A timeout and a lock, so a stuck run ends and
  two runs never work on one host at once.

Creating the crontab line or the timer on the
workstation is a change like any other: show it,
ask, name the way back (the line removed again).

## In the Run Itself

A session started with `claude -p` by a scheduler
follows every rule of an ordinary session,
including the connection pipeline. In addition:

- It names itself in the journal line it writes:
  `logger -t heinzel "scheduled: <what>"`.
- A host on the blacklist is skipped. A host on
  the read-only list or locked with
  `allow_changes = false` is read as always.
- An anomaly (`rules/anomaly-detection.md`) ends
  the work on that host and goes to the top of
  the report.
