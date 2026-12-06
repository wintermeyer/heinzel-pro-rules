<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# Version Matrix

Part of the fleet capability of Heinzel Pro. The
open rule set checks the versions of one host
(`version-check`); here the same question is asked
of every server of a schedule's group at once, so
that the host that is behind, and the release that
is past its end of life, stand out.

## The run

1. From every host, the installed versions of the
   tier-1 software of `version-check`: the OS
   release, the runtimes mise manages, the services
   installed outside the package manager. One
   read-only command per host, the answers kept
   per host.
2. One web lookup per software, not one per host:
   the current stable release and the end of life of
   the installed major versions. Cite the source.
3. The matrix: software as rows, hosts as columns,
   the installed version in each cell, marked
   `UPDATE`, `UPGRADE` or `EOL` as `version-check`
   classifies it; `!` on a row whose hosts differ.
4. `report_findings`, one per software and host
   that is `EOL` or more than one major version
   behind, keyed `version-<software>-<host>`, so the
   next run recognises it or closes it. An `UPDATE`
   is listed in the report and is no finding.

## Nudges, not changes

The run changes nothing. An upgrade of a release is
a rollout of its own (`fleet-upgrade`); a runtime is
upgraded on the host that needs it, in a session.
A `version-pin` line in a host's memory keeps the
row in the matrix and out of the findings.
