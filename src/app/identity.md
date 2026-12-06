<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# Accounts, Keys and Sudo Rights

Part of the identity capability of Heinzel Pro. The
open rule set reads an account, a key or a sudo line
and reports it (`deployment`); here they are
created and changed. Every such command is of the
class identity: a person reads it at every level,
two where the tenant asks that of destructive
commands, and none runs unattended. Deleting an
account, locking it or changing its password is
destructive.

## Why this is one piece of work

An account outlives the session. A key in
`authorized_keys` opens the host to whoever holds
the private half, a sudo line widens what a login
may do, and nobody is told when either goes too far.
So the change is made as a whole, with its way back
written down before it is made.

## The order

1. **Inventory.** What exists: `getent passwd
   <name>`, `id <name>`, `getent group`, the
   `authorized_keys` of the account (`cut -d' ' -f1`
   for the key types and `ssh-keygen -lf` for the
   fingerprints, never the key itself), `cat
   /etc/sudoers.d/*` and `visudo -c`. On macOS
   `dscl . -read /Users/<name>` and
   `sysadminctl -secureTokenStatus <name>`. Say in
   one line what is there.
2. **The plan, as one change.** The account (system
   or login, its shell, its home), the key (which,
   with which options), the sudo line (one command,
   full path, `NOPASSWD` only where a pipeline
   needs it), and the way back: `userdel` without
   `-r` keeps the home, the key line is removed by
   its comment, the sudoers file is deleted. Use
   `propose_plan` when it is three commands or more.
3. **The change.** `useradd` (`pw useradd` on
   FreeBSD, `sysadminctl -addUser` on macOS); the
   key appended, never a file written over; the
   sudo line into its own file under
   `/etc/sudoers.d/`, written through `visudo -f`,
   checked with `visudo -c -f`. A password is set
   through `passwd` or `chpasswd` from standard
   input, never on the command line
   (`secrets`).
4. **The login test.** A fresh connection, not the
   shared one: `ssh -o ControlMaster=no -o
   ControlPath=none <name>@<host> id` from where the
   key lives, or `su - <name> -c id` on the host.
   A sudo line is tested with `sudo -l -U <name>`.
5. **The record.** `add_journal_entry` with the
   account, what it may do, and the way back;
   `update_server_memory` with the account under
   the server's accounts. Never a key, never a
   password.

## What stays with the operator

Changing `sshd_config` to let the account in, a
certificate authority's trust (`ssh-certificates`),
and a change to `root`'s own keys: write it out,
with `sshd -t` and a second open session as the
safety net, and stop there.

## Removing

Deleting an account is destructive and waits for
two where the tenant asks. Before it: who else uses
the key (`grep -rl "<comment>" /home/*/.ssh/
authorized_keys` reads only the comments), which
cron jobs and units run as the account, which files
it owns outside its home (`find / -xdev -user
<name> -maxdepth 3`). The sudoers file goes first,
the key second, the account last.
