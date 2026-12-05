# PhantomStealer Infection Investigation

**Type:** Training/lab investigation  
**Analyst:** Rihan Chauhan  
**Date in report:** 5 December 2026  
**Severity assessment:** High — payload download observed in the capture  
**Affected lab host:** 10.1.30.101

## Executive summary

A phishing email titled **PAYMENT** impersonated a bank notice and carried a RAR attachment named `SwiftCopyDetails_1-30-2026.rar`. The archive contained a JavaScript file disguised as a PDF. The script downloaded two files from a staging domain and reconstructed a Windows PE executable whose strings were consistent with PhantomStealer, an infostealer targeting browser credentials and cookies, FTP/mail clients, cryptocurrency wallets, Discord, and Telegram.

The investigation verdict was **true positive for a PhantomStealer infection in the lab capture**. The report recommends treating credentials stored on the affected host as exposed.

## Investigation workflow

1. **Email and lure analysis:** Reviewed the sender, headers, MIME structure, and decoded message. The message used a generic payment notification and a fake PDF-style attachment preview.
2. **Attachment analysis:** Decoded the attachment and found a RAR archive containing a JavaScript dropper rather than a PDF. The approximately 1.1 MB script contained extensive junk padding and received 26/56 malicious detections on VirusTotal.
3. **Network analysis:** Used Wireshark to review DNS, HTTP objects, and conversations. The host queried `scxzswx[.]lovestoblog[.]com`, `res[.]cloudinary[.]com`, `icanhazip[.]com`, and `exczx[.]com`. Two staged files were retrieved over HTTP from `185.27.134[.]154`.
4. **Payload reconstruction:** In CyberChef, reversed the encoded content, decoded Base64, and removed null bytes. The result began with an MZ header and Windows executable marker text.
5. **Capability review:** Strings in the reconstructed payload referenced browser credential databases, cookies, autofill data, FileZilla configuration, mail clients, cryptocurrency wallets, Discord, Telegram, and anti-analysis artefacts.
6. **Threat intelligence:** Reviewed VirusTotal relations and reputation data for related infrastructure. The report notes `exczx[.]com` was flagged by 17/92 vendors.

## Key tools

- Sublime Text — email header and MIME inspection
- CyberChef — Base64 decoding, payload reconstruction, and strings review
- Wireshark — DNS, HTTP object, and conversation analysis
- VirusTotal — file and infrastructure reputation
- urlscan.io — related infrastructure context

## Selected indicators of compromise

| Type | Indicator |
|---|---|
| Sender | `transportcsd@vescomto[.]com[.]my` |
| Dropper | `SwiftCopyDetails_1-30-2026.rar` / JavaScript inside |
| Dropper SHA-256 | `a5952e45646d033bff8380fc508a0b9527bb4043f2788046005f0e80e6ebb290` |
| Staging domain | `scxzswx[.]lovestoblog[.]com` |
| Staging IP | `185.27.134[.]154` |
| Related domain | `exczx[.]com` |
| Related mail host | `mail[.]exczx[.]com` — `185.38.151[.]11` |
| Family marker | `phantomsoftwares[.]site` |
| Host artefact | `Phantom-DebugFile.log` |

## MITRE ATT&CK mapping

- **Initial access / execution:** T1566.001 Spearphishing Attachment; T1204.002 Malicious File; T1059.007 JavaScript
- **Defence evasion:** T1027 Obfuscated Files or Information; T1140 Deobfuscate/Decode Files or Information; T1497 Virtualization/Sandbox Evasion; T1036 Masquerading
- **Command and control / discovery:** T1105 Ingress Tool Transfer; T1071.001 Web Protocols; T1016 System Network Configuration Discovery
- **Credential access / collection:** T1555.003 Credentials from Web Browsers; T1539 Steal Web Session Cookie; T1552.001 Credentials In Files; T1056.001 Keylogging

## Escalation and response recommendations

- Isolate the affected host and block the identified domains, IPs, and URL paths.
- Search for and remove the phishing email from other mailboxes.
- Reset passwords accessible from the host and revoke active sessions and tokens; enforce MFA.
- Reimage the affected endpoint after evidence collection and hunt other systems for the listed hashes, filenames, and indicators.
- Block risky archive/script attachment combinations at the email gateway and alert on script interpreters making unexpected network connections.

## Limitations

The available evidence did **not** confirm successful data exfiltration, persistence, or impact to other hosts or mailboxes. Endpoint logs and SPF/DKIM/DMARC authentication results were unavailable. The small flow to `185.38.151[.]11` requires further inspection before it can be called exfiltration. The reconstructed PE was not separately hashed in the original report.

**Evidence boundary:** This is a training/lab investigation based on the supplied email and packet capture, not a claim of professional incident-response employment or a confirmed real-world victim incident.
