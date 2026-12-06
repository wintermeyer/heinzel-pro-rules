<!-- SPDX-License-Identifier: LicenseRef-Heinzel-Pro -->
# Fleet Audit

Compare the same settings across several servers, so
that silent drift becomes visible: one host that
still allows password login, one whose kernel waits
for a reboot since weeks, one without a firewall.
Heinzel knows every host on its own; this is the
view that holds them against each other.

In Heinzel Pro the audit runs over the servers of
the session (a session is opened on a set of them)
or as a rollout over a server group, and every probe
is read-only: `run_command` with the probes below,
host by host. The only write is one handover note
per host (`add_journal_entry`: "fleet audit,
read-only"). Acting on a finding is a separate task.

## Workflow

1. **The hosts.** Those of the session or the
   rollout; name any you skip and why (unreachable,
   no right to run commands there).
2. **Probe.** For each host, run the probes below.
   Batch them into one command per host where the
   host allows it (`sh -s` with the probes on
   stdin); keep the markers so the output splits.
3. **Compare.** One table per category: hosts are
   columns, settings are rows. Mark a row whose
   cells differ with a leading `!`.
4. **Drift.** After the tables, a numbered list:
   which hosts disagree, what the setting means,
   the suggested fix. Change nothing.
5. **Findings.** In an unattended run, call
   `report_findings` with one finding per drift,
   keyed by the setting (`sshd-passwordauthentication`,
   `firewall-tool`), so the next run recognises it
   or closes it.

## Privilege handling

The sshd and firewall probes need root. Without root
or passwordless sudo they print
`unknown(needs-root)`; render such a cell as
`needs root` and leave it out of drift detection: an
unreadable value is not a disagreement. Never let a
permission error read as "no firewall".

## 1. Unattended-upgrades (Debian/Ubuntu)

```bash
apt-config dump 2>/dev/null | grep \
  -e '^APT::Periodic::Update-Package-Lists ' \
  -e '^APT::Periodic::Unattended-Upgrade ' \
  -e '^Unattended-Upgrade::Origins-Pattern::' \
  -e '^Unattended-Upgrade::Mail ' \
  -e '^Unattended-Upgrade::MailReport ' \
  -e '^Unattended-Upgrade::Automatic-Reboot ' \
  -e '^Unattended-Upgrade::Automatic-Reboot-WithUsers ' \
  -e '^Unattended-Upgrade::Automatic-Reboot-Time ' \
  -e '^Unattended-Upgrade::Remove-Unused-Kernel-Packages ' \
  -e '^Unattended-Upgrade::Remove-Unused-Dependencies '
```

Rows: `Update-Package-Lists`, `Unattended-Upgrade`,
the number of `Origins-Pattern` entries and whether
one covers `${distro_codename}-security`, `Mail`,
`MailReport`, `Automatic-Reboot`,
`Automatic-Reboot-WithUsers`,
`Automatic-Reboot-Time` (absent is the preferred
policy), `Remove-Unused-Kernel-Packages`. On the RHEL
family read `/etc/dnf/automatic.conf` and the timer
instead; on SUSE the security-patch timer.

## 2. sshd effective config

```bash
if [ "$(id -u)" = "0" ]; then SSHD="sshd"
elif sudo -n true 2>/dev/null; then SSHD="sudo -n sshd"
else SSHD=""; fi
if [ -z "$SSHD" ]; then echo "unknown(needs-root)"; else
  $SSHD -T 2>/dev/null | grep -i \
    -e '^permitrootlogin ' -e '^passwordauthentication ' \
    -e '^pubkeyauthentication ' -e '^kbdinteractiveauthentication ' \
    -e '^x11forwarding ' -e '^allowtcpforwarding ' \
    -e '^maxauthtries ' -e '^logingracetime ' -e '^usepam ' -e '^port '
fi
```

Compare the keys without regard to case (OpenSSH
10.4 prints them mixed). Drift: `passwordauthentication
yes` on one host, `permitrootlogin yes` on one host,
different ports.

## 3. Firewall posture

```bash
if [ "$(id -u)" = "0" ]; then SUDO=""
elif sudo -n true 2>/dev/null; then SUDO="sudo -n"
else SUDO="-"; fi
TOOLS=""
for t in ufw firewall-cmd nft; do
  command -v "$t" >/dev/null 2>&1 && TOOLS="$TOOLS $t"
done
echo "tools=${TOOLS:- none}"
echo "nftables.service=$(systemctl is-active nftables 2>/dev/null)"
echo "nftables.enabled=$(systemctl is-enabled nftables 2>/dev/null)"
if [ -n "$TOOLS" ] && [ "$SUDO" = "-" ]; then
  echo "state=unknown(needs-root)"
elif [ -n "$TOOLS" ]; then
  for t in $TOOLS; do
    echo "--$t"
    case $t in
      ufw) $SUDO ufw status verbose ;;
      firewall-cmd) $SUDO firewall-cmd --state; $SUDO firewall-cmd --list-all ;;
      nft) $SUDO nft list chains | grep -B1 -e ^table -e "hook input" ;;
    esac 2>&1
  done
fi
```

The tool in use is the first that is active: ufw
(`Status: active`), firewalld (`running`), nftables
(`nftables.service` active or an input chain that
drops by default), else `none`; the `nft` binary
alone is no firewall. Rows: tool, state, default
policy, open ports, whether every sshd port is open,
`nftables.enabled=enabled` beside an active ufw or
firewalld (its unit flushes their rules). Drift: a
different tool, a different default policy, an admin
port (5432, 3306, 27017, 9100) open to the world on
one host.

## 4. MTA

```bash
for pkg in postfix sendmail msmtp-mta nullmailer dma opensmtpd exim4; do
  dpkg -l "$pkg" 2>/dev/null | awk -v p=$pkg "/^ii  /{print \"pkg=\" p; exit}"
done
ls -l /usr/sbin/sendmail 2>/dev/null | awk "{print \"sendmail=\" \$NF}"
for unit in postfix opensmtpd exim4; do
  state=$(systemctl is-active "$unit" 2>/dev/null)
  [ "$state" = "active" ] && echo "active=$unit"
done
hostname -f
```

Rows: package, the sendmail symlink's target, the
active unit, the FQDN. Drift: one host without an
MTA while the others have one, different MTAs without
a reason in the host's memory.

## 5. Time sync

```bash
timedatectl show --property=NTPSynchronized --property=NTP \
  --property=TimeUSec --property=Timezone 2>/dev/null
systemctl is-active systemd-timesyncd chronyd ntp ntpd openntpd 2>&1 | head -5
```

Rows: `NTPSynchronized` (yes required), the active
daemon, the time zone. Drift: `no` on any host,
different daemons, different zones.

## 6. Pending reboot

```bash
test -f /var/run/reboot-required && echo "pending=yes" || echo "pending=no"
uptime -s
```

Drift or warning: `pending=yes` with an uptime over
seven days (the automatic reboot never fired), an
uptime over ninety days anywhere.

## Output

```
## Fleet Audit

Hosts: host1, host2, host3
Skipped: host4 (unreachable)

### sshd

| Setting                  | host1             | host2      | host3 |
|--------------------------|-------------------|------------|-------|
| ! PasswordAuthentication | no                | yes        | no    |
| PermitRootLogin          | prohibit-password | needs root | ...   |

### Drift detected

1. **PasswordAuthentication**: host2 says yes, host1
   and host3 no. Suggested fix: confirm the intent
   on host2; without a reason, set it to no.
```

With nothing to report: "None: the fleet agrees in
every audited category." Mention hosts whose cells
read `needs root` once under the table, so a reader
knows the coverage.
