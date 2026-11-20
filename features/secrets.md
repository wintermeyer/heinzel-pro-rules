<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# Feature: secrets

Lifts the refusal for rotating secrets and issuing
certificates (`CLAUDE.md` → What Heinzel does not
do). Everything else in `rules/secrets.md` holds
unchanged: no secret is printed, passed on a
command line, or written under the heinzel
checkout.

## Rotating a Secret

Read `pro/procedures/secret-rotation.md`. The
short form:

1. Map every consumer of the old value.
2. Show the plan and the way back, and ask.
3. Change the secret and all consumers in one go.
4. Prove each consumer authenticates with the new
   value.
5. Only then retire the old value.

Never rotate without a yes. The one exception
stays the one from `rules/secrets.md`: a
credential heinzel created in this session that
nothing consumes yet.

## Issuing a Certificate

- **TLS from an ACME CA** (certbot, acme.sh,
  lego): use the client the host already has.
  Dry-run first where the client offers it
  (`certbot certonly --dry-run`), because a CA
  rate-limits failed and repeated orders. Check
  the flags with `--help`.
- **Before the order,** confirm that the name
  resolves to this host and that the challenge
  path is reachable: port 80 for HTTP-01, the DNS
  API credentials for DNS-01. Opening a port is a
  firewall change and asks
  (`CLAUDE.md` → Firewall Awareness).
- **The private key** is generated on the host
  that uses it, mode `0600`, owned by the service
  that reads it. It is never copied into memory,
  a report or an email.
- **Renewal** belongs to the client's own timer or
  cron job. Check that it exists and that its
  deploy hook reloads the service
  (`rules/service-reload.md`).
- **After issuing,** compare key and certificate
  by the hash of their public parts
  (`rules/secrets.md`), and read the dates with
  `openssl x509 -noout -dates -in <cert>`.
- **From an internal CA:** create the key and the
  signing request on the host, hand the request to
  the user, install what comes back. The CA key
  is not heinzel's to touch.

SSH certificates are access, not secrets: they
need the `access` feature.

## Afterwards

- Record in the server's `memory.md` what was
  rotated or issued, where it lives, its mode and
  its end date. Never the value.
- Log the change (`rules/changelog.md`), again
  without the value.
