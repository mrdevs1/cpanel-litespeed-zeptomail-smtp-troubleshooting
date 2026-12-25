# Troubleshooting WHMCS SMTP Connectivity to Zoho ZeptoMail on cPanel, CloudLinux and LiteSpeed

> **Production troubleshooting case study:** diagnosing and resolving an SMTP connection failure caused by cPanel's SMTP restriction mechanism, even though the WHM interface appeared to show that SMTP Restrictions were disabled.

This repository documents the investigation from the first WHMCS error through server-level testing, packet-path clues, cPanel configuration inspection, firewall-rule verification, remediation, TLS validation and cleanup of temporary diagnostic files.

The central lesson: **a successful TCP connection does not prove that an application is reaching the intended SMTP server.** In this incident, a hosting account's outbound SMTP connection was redirected to the server's local Exim service by cPanel SMTP restriction rules. A root-level test worked, which initially made the problem look inconsistent. Comparing the SMTP banners under different Unix users exposed the actual path difference.

---

## Case study at a glance

| Item | Environment / result |
|---|---|
| Application | WHMCS 8.13.x |
| Operating system | CloudLinux 8.10 |
| Control panel | cPanel / WHM, version family 138 |
| Web server | LiteSpeed |
| Mail transfer agent | Exim 4.100.3 |
| PHP runtime | PHP 8.1.34, `litespeed` SAPI |
| SMTP provider | Zoho ZeptoMail |
| SMTP endpoint | `smtp.zeptomail.com:587` |
| Expected transport | SMTP with STARTTLS |
| Initial symptom | WHMCS: `SMTP Error: Could not connect to SMTP host.` |
| Root cause | cPanel SMTP restriction setting and active redirect rules |
| Resolution | Set `smtpmailgidonly=0` through cPanel's supported WHM API and verify that the restriction tables disappeared |
| Final validation | Hosting-account connection reached the provider banner and completed a verified TLS 1.3 handshake |
| Cleanup | Temporary PHP diagnostic files were removed and their absence verified |

**Privacy note:** Public documentation deliberately uses placeholders and omits the production server IP, hostname, customer domain, account name, SMTP credentials, API keys and other identifying values. Replace placeholders only in a private working environment. Never publish secrets or customer-specific data.

---

# 1. The problem

A WHMCS installation was configured to send mail through Zoho ZeptoMail. The application returned:

```text
SMTP Error: Could not connect to SMTP host.
```

The first instinct might be to investigate the SMTP password, provider account, DNS, TLS support or PHP mail configuration. Those are reasonable possibilities, but the error alone does not identify the failing layer.

The investigation therefore separated the mail path into independently testable layers:

1. Application configuration in WHMCS.
2. PHP runtime and required extensions.
3. DNS and outbound TCP reachability.
4. The SMTP banner returned to the process.
5. cPanel's SMTP restriction configuration.
6. Live nftables rules affecting SMTP ports.
7. STARTTLS negotiation and certificate verification.
8. Final application-level validation and cleanup.

This layered approach avoided changing unrelated mail, DNS or firewall settings before evidence identified the cause.

## Expected connection path

```text
WHMCS
  |
  v
PHP running under LiteSpeed
  |
  v
Hosting account's Unix user
  |
  v
Outbound TCP connection to ZeptoMail :587
  |
  v
ZeptoMail SMTP banner
  |
  v
EHLO
  |
  v
STARTTLS
  |
  v
TLS certificate verification
  |
  v
Authenticated SMTP session
```

## Actual connection path before the fix

```text
WHMCS / PHP under the hosting account
  |
  v
Outbound connection to provider IP:587
  |
  v
cPanel SMTP restriction redirect
  |
  v
Local Exim on the hosting server
  |
  v
Local server SMTP banner
```

The connection could open at the TCP layer, but the process was not communicating with the intended provider. This distinction was the key to solving the incident.

---

# 2. Initial environment checks

The server was running CloudLinux 8.10 with cPanel/WHM and LiteSpeed. Exim provided the local MTA.

The environment was checked before making changes:

```bash
cat /etc/os-release | head -n 6
```

The relevant OS identification was:

```text
NAME="CloudLinux"
VERSION="8.10 (Vladimir Aksyonov)"
ID="cloudlinux"
ID_LIKE="rhel fedora centos"
VERSION_ID="8.10"
```

The SMTP service banner identified the local MTA as Exim 4.100.3. The PHP diagnostic later confirmed:

```text
PHP VERSION: 8.1.34
SAPI: litespeed
```

Why these details matter:

- CloudLinux and cPanel determine which configuration files and service controls are relevant.
- LiteSpeed means the PHP runtime used by the website should be tested, not only the command-line PHP binary.
- Exim's banner can help identify when an outbound connection is being redirected to the local server.
- The PHP SAPI helps distinguish web-runtime behavior from CLI behavior.

---

# 3. Confirming PHP capabilities

A temporary diagnostic script was used to establish whether the web PHP runtime had the capabilities required for an SMTP connection.

The checks included:

- PHP version.
- Server API / SAPI.
- OpenSSL extension.
- Sockets extension.
- TCP connection attempt.
- SMTP server banner.

The diagnostic output confirmed:

```text
PHP VERSION: 8.1.34
SAPI: litespeed
OPENSSL: ENABLED
SOCKETS: ENABLED
TCP CONNECTION: SUCCESS
```

This ruled out a missing OpenSSL or sockets extension as the immediate explanation.

**Important:** CLI PHP and website PHP may load different versions, INI files, extensions and execution settings. A CLI-only test is not a substitute for a test executed by the actual website runtime.

A diagnostic PHP file should be temporary, protected from public access, contain no credentials, and be deleted immediately after testing. Do not leave `phpinfo()` or SMTP diagnostic scripts publicly accessible.

---

# 4. Testing basic TCP connectivity

The SMTP destination was `smtp.zeptomail.com` on port `587`.

A TCP test established whether the hosting account could open a connection to the destination. The first test showed that a TCP connection could be established. However, that result alone did not prove that the connection reached ZeptoMail.

A useful distinction:

| Test | What it proves | What it does not prove |
|---|---|---|
| DNS lookup | A name resolves to an address | That outbound traffic reaches the provider |
| TCP connect | A TCP session can be opened | That the remote endpoint is the intended SMTP provider |
| SMTP banner | Which SMTP service answered | That TLS or authentication will succeed |
| STARTTLS handshake | TLS negotiation can complete | That SMTP credentials are valid |
| SMTP authentication | Credentials are accepted | That a message will be accepted or delivered |
| Message delivery test | The message passed the tested delivery path | That all future messages will be delivered |

The next test therefore inspected the SMTP banner instead of stopping at `TCP CONNECTION: SUCCESS`.

---

# 5. The critical clue: compare SMTP banners

The investigation compared the SMTP banner returned to a privileged root-level test with the banner returned to the hosting account.

The destination address shown below is a documentation placeholder. In the actual investigation, the resolved provider address was used.

## Root-level test

A root-level TCP test reached the external provider and returned a provider SMTP banner.

## Hosting-account test

The same destination and port, when tested as the website's hosting account, returned a banner identifying the server's own Exim service:

```text
220-server-host.example ESMTP Exim ...
```

This was not the expected provider response.

The difference was decisive:

- Root reached the external SMTP provider.
- The hosting account was redirected to local Exim.
- The application ran as the hosting account, so the hosting-account result was the relevant one for WHMCS.

This is why testing only as root can produce a misleading sense of success. The effective network path can differ according to the Unix user, group, firewall exemptions and control-panel policy.

## Reproducing the account-context test

The actual test used the hosting account's Unix user:

```bash
runuser -u ACCOUNT_USER -- nc -v -w 5 PROVIDER_IP 587
```

Replace:

- `ACCOUNT_USER` with the relevant cPanel account username.
- `PROVIDER_IP` with the provider address obtained for the SMTP endpoint.

The expected result is a banner from the external SMTP provider. A banner from the local server indicates that the connection may be redirected or intercepted.

Do not assume that every local banner means cPanel is responsible. Correlate it with the active cPanel configuration and firewall rules, as was done in this case.

---

# 6. Inspecting cPanel SMTP restriction settings

The WHM interface appeared to indicate that SMTP Restrictions were disabled. However, the behavior did not match that UI state.

The investigation checked the underlying cPanel configuration directly.

```bash
grep -n '^smtpmailgidonly=' /var/cpanel/cpanel.config
```

The setting was:

```text
smtpmailgidonly=1
```

This was an important finding. The setting was enabled even though the WHM interface appeared to show the restriction as disabled.

The cPanel WHM API was also queried:

```bash
/usr/local/cpanel/bin/whmapi1 get_tweaksetting key=smtpmailgidonly
```

The API confirmed the active value.

## Why this setting mattered

The SMTP restriction mechanism can constrain which local users are permitted to connect directly to remote SMTP services. Depending on the server configuration, non-exempt users can have outbound SMTP connections redirected to the local mail service.

That behavior explains the earlier observations:

- Root was able to reach the provider.
- The hosting account received the local Exim banner.
- WHMCS ran under the hosting account and therefore experienced the failure.

---

# 7. Inspecting the marker file and service state

The investigation checked for the cPanel SMTP restriction marker file:

```bash
ls -l /var/cpanel/smtpgidonlytweak
```

The file existed:

```text
-rw-r--r-- 1 root root 0 ... /var/cpanel/smtpgidonlytweak
```

The service state was also checked:

```bash
systemctl status smtpmailgidonly.service
```

The service was reported as active with an `exited` state. For a oneshot-style service, `active (exited)` does not necessarily mean a long-running daemon is processing traffic. The relevant point was to inspect the actual configuration and live firewall rules rather than infer behavior from the service label alone.

The marker file and service state were supporting evidence. They were not treated as the sole proof of the cause.

---

# 8. Inspecting live nftables rules

Because the observed behavior was a redirect, the next step was to inspect the active packet-filtering rules.

The investigation used nftables:

```bash
nft list table ip cpanel_smtp_restrict
nft list table ip6 cpanel_smtp_restrict
```

Both tables existed before the fix.

The rules showed output NAT handling for SMTP ports:

- Port 25
- Port 465
- Port 587

The rules included exemptions for selected UIDs/GIDs and a final redirect for non-exempt traffic.

The relevant account was not exempt. This matched the banner comparison: its connection was redirected to the local Exim service.

After remediation, both table lookups returned:

```text
No such file or directory
```

That absence was consistent with the restriction mechanism no longer installing those redirect tables.

## Why nftables was used

The `iptables-legacy` executable was not present on this server. The live rules were therefore inspected with the available nftables tooling.

Do not assume that every cPanel or CloudLinux server uses the same firewall backend. Inspect the actual system and the active rules before choosing a diagnostic command.

---

# 9. Checking other possible firewall controls

The investigation also checked whether another security component was independently blocking outbound SMTP.

## Imunify360

The installed Imunify360 version was 8.17.2.

Its configuration was inspected for SMTP blocking:

```text
SMTP_BLOCKING.enable=false
```

This indicated that Imunify360 SMTP blocking was not enabled in the inspected configuration.

The firewall backend status was also reviewed. The reported backend was `iptables`, while an nftables probe reported an unsupported condition (`probe:no-interval-overlap`).

No backend switch was made. Changing a firewall backend during a production incident without a demonstrated need could introduce unrelated connectivity problems.

## CSF

CSF was checked and was not installed on the server.

## Why these checks are included

A useful troubleshooting record should show not only the cause that was found, but also why plausible alternative causes were investigated and not selected as the fix.

The evidence pointed to cPanel's SMTP restriction mechanism. There was no reason to make unrelated Imunify360, CSF or firewall-backend changes.

---

# 10. Root cause

The root cause was the cPanel SMTP restriction setting:

```text
smtpmailgidonly=1
```

The restriction was active even though the WHM interface appeared to show SMTP Restrictions as disabled.

The live nftables tables confirmed that SMTP traffic from non-exempt users was redirected. The hosting account was affected, while the root-level test was not.

This explained all of the key observations:

1. WHMCS could not establish the expected SMTP session.
2. Basic TCP connectivity appeared to succeed.
3. Root-level testing reached the provider.
4. The hosting account received the local Exim banner.
5. SMTP ports 25, 465 and 587 appeared in the cPanel restriction rules.
6. The account was not among the exempt users/groups.

The issue was not resolved by changing the ZeptoMail password, changing PHP extensions, or switching the mail server. The evidence identified a server-level outbound SMTP restriction.

---

# 11. Remediation

After confirming the cause, the cPanel WHM API was used to change the tweak setting:

```bash
/usr/local/cpanel/bin/whmapi1 set_tweaksetting key=smtpmailgidonly value=0
```

This was the configuration change used to disable the cPanel SMTP restriction behavior in this case.

**Production caution:** Changing SMTP restrictions affects server-wide outbound SMTP policy, not just one website. Before applying this change on another server, confirm the intended security policy, authorization, cPanel version and operational requirements. Some hosting providers intentionally restrict direct SMTP to reduce abuse. If the restriction must remain enabled, the correct solution may instead be to configure an approved SMTP relay or an appropriate account exemption under the provider's policy.

No broad firewall flush, manual NAT deletion, service removal, or unrelated security-component disablement was used as the fix.

---

# 12. Verifying the configuration change

The setting was queried again through the WHM API:

```bash
/usr/local/cpanel/bin/whmapi1 get_tweaksetting key=smtpmailgidonly
```

The local configuration was also checked:

```bash
grep -n '^smtpmailgidonly=' /var/cpanel/cpanel.config
```

Both confirmed:

```text
smtpmailgidonly=0
```

The nftables restriction tables were checked again:

```bash
nft list table ip cpanel_smtp_restrict
nft list table ip6 cpanel_smtp_restrict
```

Both returned:

```text
No such file or directory
```

This showed that the setting had changed and the corresponding restriction tables were no longer present.

---

# 13. Retesting as the actual hosting account

The most important validation was performed as the same Unix account used by the website, rather than only as root.

```bash
runuser -u ACCOUNT_USER -- nc -v -w 5 PROVIDER_IP 587
```

This time, the connection returned the external ZeptoMail SMTP banner.

That confirmed that the hosting account was no longer being redirected to the local Exim service.

This test directly validated the original failure condition.

---

# 14. Validating STARTTLS and the certificate

After the SMTP banner was correct, OpenSSL was used to test SMTP STARTTLS:

```bash
runuser -u ACCOUNT_USER -- \
  openssl s_client \
  -starttls smtp \
  -connect PROVIDER_IP:587 \
  -servername smtp.zeptomail.com \
  -crlf
```

The test completed successfully.

The observed TLS details included:

```text
TLSv1.3
TLS_AES_256_GCM_SHA384
Verify return code: 0 (ok)
```

The certificate verification result was successful.

The PHP diagnostic running under LiteSpeed also reported:

```text
PHP VERSION: 8.1.34
SAPI: litespeed
REMOTE PEER: PROVIDER_IP:587
SMTP BANNER: [ZeptoMail provider banner]
EHLO: [accepted]
STARTTLS: 220
TLS HANDSHAKE SUCCESS
TLS VERSION: TLSv1.3
CIPHER: TLS_AES_256_GCM_SHA384
```

This provided validation at both the operating-system account level and the web PHP runtime level.

## What this proves

- The hosting account could reach the intended SMTP endpoint.
- The expected provider banner was returned.
- SMTP STARTTLS negotiation succeeded.
- TLS 1.3 was negotiated.
- Certificate verification succeeded in the OpenSSL test.
- The LiteSpeed PHP runtime could complete the TLS handshake.

## What this does not prove by itself

A successful TLS handshake does not independently prove that SMTP authentication succeeds or that a message is accepted and delivered. Those are later stages and should be documented only if separately tested.

---

# 15. WHMCS validation

After the server-level connection path and TLS handshake were restored, the WHMCS SMTP configuration could be tested again using the intended ZeptoMail endpoint.

Recommended configuration fields:

| WHMCS setting | Value |
|---|---|
| Mail provider | SMTP |
| SMTP host | `smtp.zeptomail.com` |
| SMTP port | `587` |
| Encryption | STARTTLS / TLS |
| Authentication | Enabled |
| Username | The provider-issued SMTP username |
| Password | The provider-issued SMTP password / token |

Use the exact credentials and authentication format supplied by ZeptoMail for the account. Do not put live credentials in this repository, shell history, screenshots, public issue reports or diagnostic output.

**Evidence boundary:** This case study confirms restoration of the connection path and successful TLS negotiation. Do not claim successful message delivery unless a separate authenticated send and recipient-side receipt were tested and recorded.

---

# 16. Temporary diagnostic file cleanup

Temporary diagnostic files were removed after testing:

```bash
rm -f /home/ACCOUNT_USER/WEBROOT/smtp-runtime-test.php
rm -f /root/zeptomail-test.php
```

The paths were then checked to confirm that the files were absent.

The check reported:

```text
REMOVED
REMOVED
```

This cleanup matters because a publicly accessible PHP diagnostic script can reveal server details and may become an unnecessary security exposure.

A good incident workflow includes removing temporary test files, not just fixing the original error.

---

# 17. Final verification checklist

Use this checklist when documenting a similar incident.

## Environment and application

- [x] Confirmed CloudLinux version.
- [x] Identified cPanel/WHM environment.
- [x] Identified LiteSpeed as the web server.
- [x] Identified Exim as the local MTA.
- [x] Confirmed the website PHP version and SAPI.
- [x] Confirmed OpenSSL and sockets support in web PHP.
- [x] Recorded the initial WHMCS SMTP connection error.

## Network and SMTP path

- [x] Tested outbound TCP connectivity.
- [x] Compared the SMTP banner from root and the hosting account.
- [x] Identified the local Exim banner returned to the hosting account.
- [x] Retested the same path as the hosting account after remediation.
- [x] Confirmed the provider SMTP banner after remediation.

## cPanel and firewall investigation

- [x] Queried `smtpmailgidonly` through the WHM API.
- [x] Inspected `/var/cpanel/cpanel.config`.
- [x] Checked `/var/cpanel/smtpgidonlytweak`.
- [x] Checked `smtpmailgidonly.service`.
- [x] Inspected IPv4 and IPv6 cPanel SMTP restriction tables.
- [x] Identified redirect rules for SMTP ports 25, 465 and 587.
- [x] Checked Imunify360 SMTP blocking configuration.
- [x] Checked whether CSF was installed.
- [x] Avoided an unnecessary firewall-backend change.

## Fix and validation

- [x] Changed the cPanel tweak setting through the WHM API.
- [x] Confirmed the setting value became `0`.
- [x] Confirmed the cPanel SMTP restriction tables were absent.
- [x] Confirmed the hosting account reached the provider banner.
- [x] Completed STARTTLS negotiation using OpenSSL.
- [x] Confirmed TLS 1.3 and successful certificate verification.
- [x] Confirmed the LiteSpeed PHP diagnostic completed the TLS handshake.
- [x] Removed temporary diagnostic files.
- [x] Verified that the temporary files were removed.

---

# 18. Troubleshooting commands reference

The following is a compact reference of the commands used during the investigation. Run only the commands relevant to your environment and understand their effect before making production changes.

### Operating system

```bash
cat /etc/os-release | head -n 6
```

### cPanel SMTP restriction setting

```bash
grep -n '^smtpmailgidonly=' /var/cpanel/cpanel.config
/usr/local/cpanel/bin/whmapi1 get_tweaksetting key=smtpmailgidonly
```

### Marker file and service

```bash
ls -l /var/cpanel/smtpgidonlytweak
systemctl status smtpmailgidonly.service
```

### Live nftables restriction tables

```bash
nft list table ip cpanel_smtp_restrict
nft list table ip6 cpanel_smtp_restrict
```

### Test as the cPanel account

```bash
runuser -u ACCOUNT_USER -- nc -v -w 5 PROVIDER_IP 587
```

### Test SMTP STARTTLS

```bash
runuser -u ACCOUNT_USER -- \
  openssl s_client \
  -starttls smtp \
  -connect PROVIDER_IP:587 \
  -servername smtp.zeptomail.com \
  -crlf
```

### Remediation used in this case

```bash
/usr/local/cpanel/bin/whmapi1 set_tweaksetting key=smtpmailgidonly value=0
```

### Verify remediation

```bash
/usr/local/cpanel/bin/whmapi1 get_tweaksetting key=smtpmailgidonly
grep -n '^smtpmailgidonly=' /var/cpanel/cpanel.config
nft list table ip cpanel_smtp_restrict
nft list table ip6 cpanel_smtp_restrict
```

---

# 19. Lessons learned

### 1. Test from the same execution context as the application

A root test is not equivalent to a website process running as a cPanel account. User- or group-based network policy can make the results different.

### 2. Read the SMTP banner

A TCP connection can succeed while reaching the wrong SMTP service. The banner quickly distinguished the local Exim service from the external provider.

### 3. Do not trust one interface indicator without checking effective configuration

The WHM interface appeared to show SMTP Restrictions disabled, while the underlying tweak setting and live rules showed otherwise. Cross-check the UI, configuration file, API and active firewall state.

### 4. Inspect before changing

The investigation checked cPanel, nftables, Imunify360 and CSF before choosing a remediation. This avoided unrelated changes to the production firewall.

### 5. Validate each layer separately

The final tests progressed from the provider banner to STARTTLS and certificate verification, then to the actual LiteSpeed PHP runtime. Each test answered a different question.

### 6. Clean up diagnostic artifacts

Temporary PHP scripts should not remain in a production webroot after troubleshooting.

---

# 20. Scope, limitations and security notes

- This case documents one CloudLinux/cPanel/LiteSpeed environment. Other versions and firewall configurations may behave differently.
- The cPanel tweak setting is server-wide. Evaluate the hosting security policy before changing it.
- Do not disable a security control simply because it blocks SMTP. If outbound SMTP restrictions are intentional, use an approved relay or an authorized exception.
- Never publish SMTP passwords, provider tokens, customer domains, private IPs, production hostnames, account usernames or unredacted logs.
- A successful TCP connection is not the same as a successful SMTP authentication.
- A successful TLS handshake is not the same as a successful message delivery.
- The evidence in this repository supports the conclusion that the SMTP connection path and TLS negotiation were restored. It does not invent delivery metrics or claim tests that were not recorded.

---

# 21. Repository structure

```text
cpanel-litespeed-zeptomail-smtp-troubleshooting/
├── README.md
├── CASE-STUDY.md
├── UPWORK-PORTFOLIO.md
├── SECURITY.md
├── LICENSE
├── .gitignore
└── docs/
    ├── DIAGNOSTIC-WALKTHROUGH.md
    └── WHMCS-CONFIGURATION.md
```

- `README.md`: full public-facing case study and detailed troubleshooting guide.
- `CASE-STUDY.md`: concise project narrative and technical outcome.
- `UPWORK-PORTFOLIO.md`: client-facing portfolio version.
- `docs/DIAGNOSTIC-WALKTHROUGH.md`: command-by-command investigation notes.
- `docs/WHMCS-CONFIGURATION.md`: safe WHMCS SMTP configuration reference.
- `SECURITY.md`: reporting and disclosure guidance.

---

# 22. Suggested GitHub repository metadata

**Repository name**

```text
cpanel-litespeed-zeptomail-smtp-troubleshooting
```

**Description**

```text
A production troubleshooting case study resolving WHMCS SMTP connectivity to Zoho ZeptoMail on CloudLinux, cPanel and LiteSpeed by identifying cPanel SMTP restriction redirects.
```

**Suggested topics**

```text
whmcs
cpanel
cloudlinux
litespeed
exim
smtp
zeptomail
zoho
nftables
server-troubleshooting
```

**Suggested initial commit**

```text
docs: add detailed ZeptoMail SMTP troubleshooting case study
```

---

## Conclusion

This incident was resolved by identifying a mismatch between the WHM interface and the effective cPanel SMTP restriction configuration. Comparing SMTP banners under root and the actual hosting account revealed that the account's traffic was being redirected to local Exim. Inspection of the cPanel tweak setting and nftables rules confirmed the cause.

After changing the setting through the WHM API, the hosting account reached the external ZeptoMail SMTP service, STARTTLS completed successfully, certificate verification passed, and the LiteSpeed PHP runtime completed its TLS handshake. Temporary diagnostic files were then removed and verified absent.

The case demonstrates a repeatable troubleshooting method: **test as the application user, inspect the SMTP banner, verify effective policy, change only the confirmed cause, and validate every layer after the fix.**
