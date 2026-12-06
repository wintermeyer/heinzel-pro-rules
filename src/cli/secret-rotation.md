<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# Secret Rotation

How to replace a credential that something already
uses: a database password, an API token, a key in
an `.env` file. Read `rules/secrets.md` first; its
rules on printing and passing secrets apply to
every step here.

## 1. Map the Consumers

Every consumer still using the old value breaks
the moment it changes. Find them before touching
anything:

- app configs and `.env` files, connection strings;
- unit files and their drop-ins
  (`systemctl cat <unit>`, then the `Environment=`
  and `EnvironmentFile=` lines);
- crontabs, backup and monitoring scripts;
- other services on the host, and clients on other
  hosts.

Search by where the secret is *named*, never by
its value: the value on a command line lands in
the process list and the shell history.

```
grep -rIl -e 'DB_PASSWORD' -e 'DATABASE_URL' \
  /etc /opt /srv 2>/dev/null
```

List consumers on other hosts from what the user
and `memory/network.md` say. A consumer nobody
knows about is the usual cause of an outage after
a rotation: say plainly which places were not
searched.

## 2. The Plan

Show the user, before asking:

- the secret, by name and location;
- every consumer and the file that holds its copy;
- which services need a reload and which a restart
  (`rules/service-reload.md`);
- the order of the steps;
- the way back (next section);
- the risk in plain language: what stops working,
  for how long, if a consumer was missed.

Proceed only on a yes.

## 3. The Way Back

- Back up every file that will change
  (`rules/backups.md`). The backups contain the old
  secret: mode `0600`, and they are deleted in
  step 6.
- Where the system allows two valid values at
  once, use that: a second API token, a second
  database role, a second key. Create the new one,
  move the consumers, then remove the old one. The
  way back is then simply the old value, which
  still works.
- Where it does not, the way back is setting the
  old value again from the backup. Say that this
  works only as long as the old value is not
  compromised.

## 4. Change It

- Generate the new value on the host that stores
  it, straight into the file or the tool's prompt:

  ```
  umask 077
  openssl rand -base64 32 > /root/.new-secret
  ```

- Set it through a channel that does not leak
  (`rules/secrets.md` → Never Pass Secrets on the
  Command Line): a prompt, a credentials file, an
  environment variable. For PostgreSQL, `\password
  <role>` inside `psql` instead of an `ALTER ROLE`
  line that ends up in the server log.
- Write the new value into every consumer by
  editing the file in place from the secret file,
  never by putting the value into a command.
- Reload or restart in the planned order.

## 5. Verify

For each consumer, prove it authenticates with the
new value: the service is active, its log shows a
successful connection after the change and no
authentication error, and a request through it
works. Test a credential without printing it
(`rules/secrets.md` → Testing a Credential Must
Not Print It).

A consumer on another host is verified there, with
its own connection pipeline
(`rules/first-connection.md`).

## 6. Retire the Old Value

Only after every consumer is verified:

- remove the old token, role or key where two were
  valid;
- delete the temporary secret file and the backups
  that hold the old value;
- when the rotation followed a leak, say where the
  old value still stands (journal, shell history)
  and that it is now worthless there.

## 7. Record

In the server's `memory.md`: what was rotated,
when, where it lives and its mode. In the
changelog: the same. Never the value, never a
part of it, never its hash.
