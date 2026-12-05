# Cybersecurity Portfolio Proofs

This index links public evidence for hands-on cybersecurity work. Lab completion and a published proof are distinct; keep descriptions accurate and add only sanitized material you are allowed to share.

## Existing public evidence

### 1. Boss of the Splunk
- **Status:** Splunk challenge/practice documented.
- **Focus:** SIEM investigation and SPL-based log analysis.
- **Public proof:** https://lnkd.in/p/gNfWxMAE
- **Next evidence:** Sanitized SPL query, explanation of the search logic, key observations, and conclusion.

### 2. PCAP Files Analysis
- **Status:** Public LinkedIn post shared.
- **Focus:** Network traffic / packet-capture analysis.
- **Public proof:** https://lnkd.in/p/g5cATAYT
- **Next evidence:** Sanitized Wireshark screenshots, useful filters, packet observations, and a short evidence-based conclusion.

### 3. CTF Achievement
- **Status:** CTF achievement shared publicly.
- **Public proof:** https://lnkd.in/p/g5cATAYT
- **Next evidence:** Event or competition name, team/individual context, date, and publicly shareable result details.

### 8. TryHackMe — Volt Typhoon Threat Hunt
- **Status:** Investigation documented in a sanitized case study.
- **Focus:** ADSelfService Plus account takeover, Splunk log correlation, WMIC discovery, PowerShell analysis, credential access, data staging, lateral movement, and defence evasion.
- **Report:** [Open the Volt Typhoon threat-hunt write-up](tryhackme-volt-typhoon-threat-hunt.md)
- **Tools:** Splunk and CyberChef.

## Hands-on lab reports and evidence templates

### 4. Atomic Red Team — Splunk detection evidence
- **Status:** Evidence PDF published.
- **Focus:** Four ATT&CK-aligned tests: T1082 System Information Discovery, T1053.005 Scheduled Task, T1547.001 Registry Run Keys, and T1136.001 Local Account Creation.
- **Evidence:** [Open the Atomic Red Team Splunk detection report (PDF)](Atomic_Red_Team_Splunk_Detection_Evidence.pdf)

### 4. Splunk Universal Forwarder — Windows-to-Splunk home lab
- **Status:** Setup completed; Windows events were reported arriving in Splunk.
- **Focus:** Forwarding endpoint telemetry to a central SIEM and validating ingestion.
- **Report:** [Open the Universal Forwarder proof](splunk-universal-forwarder-home-lab.md)
- **Still needed:** Sanitized screenshot of incoming Windows events, actual validation query, source/sourcetype, and date tested.

### 5. TryHackMe — Exploring Splunk 1
- **Status:** Lab completed.
- **Focus:** Exploring indexed data, fields, and basic SPL investigation workflow.
- **Still needed:** Completion screenshot, a sanitized SPL query, and what the result showed.

### 7. Home SOC lab architecture
- **Status:** Lab components and setup described; verify current configuration and data flows before final publication.
- **Focus:** Endpoint telemetry, Universal Forwarder, Splunk ingestion, and investigation workflow.
- **Report:** [Open the home SOC lab architecture report](home-soc-lab-architecture.md)
- **Still needed:** Sanitized architecture diagram, current service status, and a validated end-to-end event.

## Evidence checklist
- [ ] Name the lab or challenge and date completed.
- [ ] Explain the investigation question and approach.
- [ ] Include only sanitized screenshots or sample data you are permitted to share.
- [ ] Explain relevant queries/commands and the observed evidence.
- [ ] State what the evidence supports and any limitations.
- [ ] Remove credentials, tokens, challenge flags, private IPs, personal data, and restricted content.
- [ ] Link the case study from the portfolio homepage.

These entries record work reported by the portfolio owner; they are not independent verification. Templates are not completed case studies. Add actual screenshots, queries, and findings before describing an item as a fully documented investigation.

### 9. PhantomStealer — Phishing-to-Infostealer Investigation
- **Status:** Training/lab investigation documented in a case study.
- **Focus:** Phishing email and MIME analysis, JavaScript dropper triage, Wireshark DNS/HTTP analysis, CyberChef payload reconstruction, VirusTotal infrastructure review, IOCs, and MITRE ATT&CK mapping.
- **Report:** [Open the PhantomStealer investigation summary](PhantomStealer_Investigation_Report.md)
- **Public proof:** https://www.linkedin.com/posts/rihan-chauhan-376a85394_phantomstealer-ugcPost-7534876544121425920-yW9g/
- **Evidence boundary:** Payload download and stealer indicators were observed in the lab capture; actual data exfiltration, persistence, and impact to other hosts were not confirmed.
