<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# SSH Certificates and SSH CAs

Some hosts take part in an SSH certificate authority: sshd trusts a user CA
for logins, or presents a host certificate signed by a host CA. Heinzel only
reads this setup. It never signs a certificate, never touches a CA private
key, and never writes sshd directives; `sshd_config` and its drop-ins stay
off limits.

## Detecting it

```sh
sshd -T | grep -Ei '^(trustedusercakeys|authorizedprincipalsfile|authorizedprincipalscommand|revokedkeys|hostcertificate|authorizedkeysfile) '
```

`sshd -T` needs root. A value of `none` means the directive is not set. The
connection test in Heinzel Pro stores the answer in the server facts under
`ssh_ca`; use it instead of asking again.

## What to check

- **Host certificate**: `TZ=UTC ssh-keygen -L -f <path>` shows validity,
  principals and the signing CA. Report one that expires within 14 days, one
  that has expired, and one whose principals do not include the name people
  connect with. An expired host certificate does not lock anybody out, but
  every client falls back to the "unknown host key" prompt.
- **User CA**: `ssh-keygen -l -f <TrustedUserCAKeys file>` gives the
  fingerprints. Report more than one CA key and say which is which. Across
  several servers the fingerprints should match; a host trusting a different
  CA is a finding.
- **Principals**: with `AuthorizedPrincipalsFile`, list who may log in as
  which account, `root` first. A principal that every certificate carries
  (the organisation's name, `users`) on a root account is a finding.
- **Revocation**: no `RevokedKeys` means a leaked or wrongly issued
  certificate works until it expires. Report it together with the longest
  validity you can see. A `RevokedKeys` path that does not exist locks out
  every key login, so report that as urgent.
- **Plain keys beside the CA**: `AuthorizedKeysFile none` makes the host
  certificate-only. Otherwise list the `authorized_keys` entries that bypass
  the CA; Heinzel Pro's own key is one of them and belongs there.

## A login fails with a certificate

Read the sshd log (`journalctl -u ssh -u sshd -n 50`). The usual causes, in
order: the certificate has expired, no principal matches the account, the
serial or key is on the revocation list, the CA is not the one this host
trusts.

## What the operator does, not Heinzel

Connecting a host to a CA needs `TrustedUserCAKeys`, `AuthorizedPrincipalsFile`,
`RevokedKeys` or `HostCertificate` in the sshd configuration. Write the lines
out for the operator, with `sshd -t` and a second open session as the safety
net, and stop there. Never run a CA tool's host setup command; it edits
`sshd_config`.
