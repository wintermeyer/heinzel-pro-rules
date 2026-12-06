<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# Certificates

Part of the secret rotation capability of Heinzel
Pro. The open rule set reads a certificate's
subject, dates and fingerprint and reports an
expiry; here certificates are watched across the
fleet and renewed. A renewal that writes a private
key or a certificate is destructive: a person reads
it, two where the tenant asks.

## Watching

In a scheduled run over a server group, for each
host and each certificate a service presents:

```bash
for f in /etc/letsencrypt/live/*/cert.pem /etc/ssl/certs/*.crt \
  /usr/local/etc/ssl/*.crt /etc/nginx/ssl/*.crt; do
  [ -f "$f" ] || continue
  printf '%s ' "$f"; openssl x509 -noout -enddate -subject -in "$f" 2>/dev/null
done
```

A host certificate of sshd (`ssh-certificates`) is
read with `ssh-keygen -L`. Report with
`report_findings`, keyed by host and file
(`cert-expiry-/etc/letsencrypt/live/x/cert.pem`):
expired, within 14 days, and a certificate whose
subject does not name the host people connect with.
A certificate that was renewed and the service not
reloaded (the file is newer than the process) is a
finding too: compare `stat -c %Y` with the start
of the process.

## Renewing

Where ACME is in place: `certbot renew --dry-run`
first, then `certbot renew`, then the reload the
hook did not do (`service-reload`). Where a
certificate is issued elsewhere: the request
(`openssl req`) with the key made on the host and
never leaving it, the certificate placed with its
chain, the key file at mode 600, the service
reloaded, and the old pair kept until the reload
is seen to serve the new one:

```bash
echo | openssl s_client -connect <host>:443 -servername <name> 2>/dev/null \
  | openssl x509 -noout -enddate -fingerprint
```

Across a fleet the renewal runs as a rollout: one
host first, its service checked from outside, then
the rest.

## The record

`add_journal_entry` with the certificate, its new
expiry and the service reloaded; the key never.
Close the finding with `report_findings`.
