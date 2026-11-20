<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# Feature: fleet

Lifts the refusal for comparisons across all
servers (`CLAUDE.md` → What Heinzel does not do).
Changes still happen on one host at a time.

## What It Covers

- **The fleet audit.** The skill
  `heinzel-pro-fleet-audit` probes the same
  settings on every server in `memory/servers/`
  and shows them side by side, so drift becomes
  visible. Use it for "fleet audit", "compare all
  servers", "which other hosts have this problem".
- **One read-only question to many hosts.** "Which
  servers still run OpenSSL 3.0?", "where is
  unattended-upgrades missing?". Same rules as the
  audit, below.

## Rules for Every Fleet Run

1. **Read-only.** A fleet run never changes a
   host. The one write is the audit line in each
   host's journal.
2. **The full pipeline per host.** Blacklist,
   read-only list, server lock, SSH user and port
   from memory (`rules/first-connection.md`). A
   blacklisted host is not contacted. A host
   heinzel has never onboarded is listed as
   "skipped: not onboarded", not onboarded on the
   side.
3. **Never scan.** The fleet is the list in
   `memory/servers/`, nothing found on the network
   (`rules/ethics.md`).
4. **Go easy on connections.** One batched command
   per host over the shared connection, a handful
   of hosts at a time
   (`rules/ssh-connections.md`). An unreachable
   host is skipped after one try and listed.
5. **Name what was not seen.** Skipped hosts and
   the reason come first in the result. A
   comparison over 7 of 12 hosts says so.

## Acting on a Finding

A fix is a new piece of work on one host: connect
to it, ask, name the way back, change, verify.
Then the next host. Never one command sent to
several hosts, and never "apply to all" on a
single yes: ask per host, or let the user name the
hosts they approve in one answer.
