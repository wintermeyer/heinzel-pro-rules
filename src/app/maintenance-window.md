<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# Maintenance Windows

Part of the fleet capability of Heinzel Pro. A
server group can carry a maintenance window:
weekdays, from, to, in the tenant's time zone.
Outside the window a session reads alone and every
command that changes something waits for a person,
whatever the session may otherwise do alone; a run
nobody attends skips what it would have changed and
lists it under "needs an operator".

## What that means for you

- Reading is never held back by a window: diagnose,
  compare, prepare.
- A change outside the window is not an obstacle to
  talk around: propose it, say it waits for the
  window or for a person, and go on with what can
  be read. The person who approves it outside the
  window has decided that it cannot wait.
- A change that reaches past the window's end is
  not started in it. A package upgrade of an hour
  thirty minutes before the window closes is
  proposed for the next window, or run as a job
  that a person can watch (`ssh-connections`,
  section 4).
- When a task is given with "tonight" or "in the
  window", read the group's window from
  `get_server_context` and plan the steps for it;
  a schedule at the window's start is the way to
  do it unattended.

## What a window does not do

It does not stop an approved command: a person who
approves outside the window overrides it, and the
audit log says so. It does not decide between hosts:
a host in two groups is held to the window of each.
