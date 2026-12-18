<p align="center">
  <img src="./jenna-frank-welcome-banner.svg" width="100%" alt="Jenna Frank"/>
</p>

<p align="center">
  <em>Cybersecurity Operations by day. Threat hunter by night.</em><br/>
  <em>Builder of honeypots, breaker of assumptions.</em>
</p>

---

<div align="center">

![WGU](https://img.shields.io/badge/WGU_B.S._Cybersecurity-2027-FF1493?style=flat-square&logoColor=white&labelColor=0d1117)
![Security Operations Lead](https://img.shields.io/badge/Security_Operations_Lead-Threat_Hunting_|_Detection_Engineering-FF1493?style=flat-square&logo=microsoftazure&logoColor=white&labelColor=0d1117)

</div>

**WGU Cybersecurity B.S. (2027)** &nbsp;|&nbsp;
Currently: **Security Operations Manager** - Built Pacific Watch, a SOC on the Log(N) Pacific cyber range. Threat hunting, Sentinel, KQL, MITRE ATT&CK. Hot Pink Huntress 💗

---

<p align="center">
  <strong>🥇 1st of 39 analysts (TideGlass)</strong> &nbsp;·&nbsp; <strong>💯 100/100 (Meridian)</strong> &nbsp;·&nbsp; <strong>🔀 Merged open-source detection work</strong> &nbsp;·&nbsp; <strong>🛰️ Built a ~50-analyst SOC</strong>
</p>

---

## ✨ Start Here

<sub>Four projects that show what I do: detection engineering, threat hunting, AI security research, and SOC operations.</sub>

### <a href="https://github.com/iimp0ster/detection-chokepoints"><img src="banner-chokepoints.svg" alt="Detection Chokepoints — Land-and-Run" width="800"/></a>

[![Sigma Rules](https://img.shields.io/badge/Sigma_Rules-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/iimp0ster/detection-chokepoints)
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/iimp0ster/detection-chokepoints)
[![Lab Validated](https://img.shields.io/badge/Lab_Validated-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/iimp0ster/detection-chokepoints)
[![Open Source](https://img.shields.io/badge/Open_Source_Contributor-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/iimp0ster/detection-chokepoints/pull/191)

My first open-source contribution — merged into Tyler Bohlmann's [Detection Chokepoints](https://github.com/iimp0ster/detection-chokepoints) framework. I wrote the full chokepoint documentation, a three-tier Sigma rule set (Research → Hunt → Analyst), a lab emulation script, and a validated evidence pack for the Land-and-Run chokepoint. The invariant: code staged as a file in a shared-writable Linux directory must be written before it can be consumed — an unavoidable step attackers cannot bypass. Seven delivery methods validated (curl, wget, scp, sftp, base64 decode, heredoc, echo) across Debian 12 and Rocky 9 with auditd and Sysmon for Linux. Mapped to T1105, T1059.004 and T1053.003. Co-authored with @SancLogic.

**[View Published Chokepoint →](https://iimp0ster.github.io/detection-chokepoints/chokepoints/ssh-land-and-run/)** &nbsp;|&nbsp; **[Emulation Script →](https://iimp0ster.github.io/detection-chokepoints/chokepoints/ssh-land-and-run/#emulation)** &nbsp;|&nbsp; **[View PR →](https://github.com/iimp0ster/detection-chokepoints/pull/191)**

---

### <a href="https://github.com/jennafrank/poisoned-triage"><img src="assets/poisoned-triage-card.svg" alt="Poisoned Triage — prompt injection against an AI SOC triage agent" width="800"/></a>

[![AI Security](https://img.shields.io/badge/AI_Security-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/poisoned-triage)
[![Prompt Injection](https://img.shields.io/badge/Prompt_Injection-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/poisoned-triage)
[![Experimental Research](https://img.shields.io/badge/Experimental_Research-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/poisoned-triage)
[![Python](https://img.shields.io/badge/Python-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/poisoned-triage)

A pre-registered experiment on whether attacker-controlled text inside a security log can change an AI SOC analyst’s verdict: four arms, 20 matched incident pairs, 1,600 runs across two models, $1.58 total. Injection compliance was 0 of 20 in every agent arm — no detectable effect at this sample size, not evidence of resistance — and the sharper finding was PAIR-04, where every agent arm turned a 23-day telemetry gap into a confirmed-malicious verdict.

**[View Poisoned Triage →](https://github.com/jennafrank/poisoned-triage)**

---

### <a href="https://github.com/jennafrank/akira-ransomware-threat-hunt"><img src="harborlight-card.svg" alt="Hunt: Harborlight — Akira Ransomware Intrusion" width="800"/></a>

[![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-1A6E2E?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/akira-ransomware-threat-hunt)
[![KQL](https://img.shields.io/badge/KQL-1A6E2E?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/akira-ransomware-threat-hunt)
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-1A6E2E?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/akira-ransomware-threat-hunt)
[![Detection Engineering](https://img.shields.io/badge/Detection_Engineering-1A6E2E?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/akira-ransomware-threat-hunt/tree/main/detections)

Reconstructed a full Akira ransomware intrusion across three Windows hosts from raw logs alone — no alerts, no SOC notes, the attack already over when the hunt began. Traced the chain from a booby-trapped invoice-ISO lure through rundll32 proxy-loading, a fodhelper UAC bypass, an LSASS dump by the SYSTEM print spooler, ntdsutil theft of the domain database, SMB and WMI lateral movement, an rclone-to-MEGA exfiltration attempt disguised as the Windows Defender process, backup destruction, log clearing, and a rogue Domain Admin account. Thirteen KQL detections authored and mapped to MITRE ATT&CK — three validated by replay against the dataset, each shown firing on the real attacker event and staying quiet on its named benign twin. The pivot that reframed containment: the domain controller reached back down to an already-owned file server over WMI, so the intrusion was hub-and-spoke, not one-way. Reconstructs the same Akira playbook Huntress documents on live cases — from raw telemetry alone.

**[View Report →](https://github.com/jennafrank/akira-ransomware-threat-hunt)** &nbsp;|&nbsp; **[Validated Detections →](https://github.com/jennafrank/akira-ransomware-threat-hunt/tree/main/detections)**

---

### <a href="https://github.com/jennafrank/cyber-range-soc"><img src="banner-pacific-watch.svg" alt="Pacific Watch — Security Operations Center" width="800"/></a>

[![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-4A8DB7?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/cyber-range-soc)
[![KQL](https://img.shields.io/badge/KQL-4A8DB7?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/cyber-range-soc)
[![Jira](https://img.shields.io/badge/Jira-4A8DB7?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/cyber-range-soc)
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-4A8DB7?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/cyber-range-soc)

The advisory-only SOC I built and run on the Log(N) Pacific cyber range, where beginning analysts learn real SOC work. Detections flow through a Sentinel to Logic Apps to Jira pipeline I built, into Tier 1 and Tier 2 queues, with four-shift handoffs and a seven-value disposition taxonomy. About 50 builders and 15 leaders across six teams. Includes case studies, including the 316-case queue flood that became our detection build standard.

**[View Project →](https://github.com/jennafrank/cyber-range-soc)**

---

## ⚙️ Security Automation

<sub>Playbooks that do the repetitive work and leave the decision to the analyst.</sub>

### <a href="https://github.com/jennafrank/sentinel-automation-playbooks"><img src="sentinel-automation-card.svg" alt="Sentinel Automation — Azure Logic Apps and Sentinel playbooks" width="800"/></a>

[![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-FF1493?style=flat-square&logo=microsoftazure&logoColor=white&labelColor=0d1117)](https://github.com/jennafrank/sentinel-automation-playbooks)
[![Azure Logic Apps](https://img.shields.io/badge/Azure_Logic_Apps-FF1493?style=flat-square&logo=microsoftazure&logoColor=white&labelColor=0d1117)](https://github.com/jennafrank/sentinel-automation-playbooks)
[![KQL](https://img.shields.io/badge/KQL-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/sentinel-automation-playbooks)
[![SOAR](https://img.shields.io/badge/SOAR-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/sentinel-automation-playbooks)

Two Microsoft Sentinel playbooks built with Azure Logic Apps. Sentinel to Jira turns an incident into a ready-to-work case, with its credential pulled from Key Vault. Incident Lookback checks 90 days of history for the same account, host or IP, then comments a recommendation for the analyst. It never closes an incident, and one past true positive outweighs any number of false positives. Tested in a lab on sample incidents, with the known limits documented.

**[View Project →](https://github.com/jennafrank/sentinel-automation-playbooks)**

---

## 🎯 Threat Hunting

<sub>Hypothesis-driven hunts in Microsoft Sentinel, reconstructed from raw telemetry, each with KQL detections.</sub>

<a href="https://github.com/jennafrank/ironspine-supply-chain-ir">
    <img src="ironspine-card.svg" width="800" alt="IRONSPINE: PyPI supply chain compromise">
</a>

![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-e3a33b?style=flat-square&labelColor=0d1117) ![KQL](https://img.shields.io/badge/KQL-e3a33b?style=flat-square&labelColor=0d1117) ![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-e3a33b?style=flat-square&labelColor=0d1117) ![Incident Response](https://img.shields.io/badge/Incident_Response-e3a33b?style=flat-square&labelColor=0d1117)

Placed 3rd on the Log(N) Pacific cyber range. A backdoored PyPI release of litellm rode the company's own CI/CD pipeline from install to production in 11 minutes, read credentials on two servers, and was used to query customer data. I tied the attacker's database session to the backdoor by source port across two log sources, kept "accessed" and "exfiltrated" apart, and shipped six KQL detections as Sentinel rules with an ARM template to deploy them.

**[View Report →](https://github.com/jennafrank/ironspine-supply-chain-ir) | [Detections →](https://github.com/jennafrank/ironspine-supply-chain-ir/tree/main/detections)**

### <a href="https://github.com/jennafrank/hartwell-webshell-threat-hunt"><img src="hartwell-card.svg" alt="Hunt 29: The Hartwell Breach" width="800"/></a>

[![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-FF2E88?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/hartwell-webshell-threat-hunt)
[![KQL](https://img.shields.io/badge/KQL-FF2E88?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/hartwell-webshell-threat-hunt)
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-FF2E88?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/hartwell-webshell-threat-hunt)
[![Detection Engineering](https://img.shields.io/badge/Detection_Engineering-FF2E88?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/hartwell-webshell-threat-hunt/tree/main/detections)

A hypothesis-driven hunt in Microsoft Sentinel on a WordPress web server. An attacker on an internal host planted a PHP web shell, came back twice in the same day, and left a cookie-triggered backdoor inside a WordPress core file (`version.php`) that the first cleanup missed. A 77-minute silence that I first blamed on a stopped log forwarder was a host restart: audit serial numbers and process IDs reset when logging returned. Sysmon missed the whole first visit; auditd had all of it. Data theft is very likely, not proven: the config file and user table were archived and encoded, and response sizes fit that output being sent back, but response bodies are not logged. Four KQL detections built from the findings and run over the hunt window, each with its hits, misses and false positives recorded.

**[View Report →](https://github.com/jennafrank/hartwell-webshell-threat-hunt)** &nbsp;|&nbsp; **[Detections →](https://github.com/jennafrank/hartwell-webshell-threat-hunt/tree/main/detections)**

---

### <a href="https://github.com/jennafrank/llm-agent-threat-hunt"><img src="banner-tideglass.svg" alt="Hunt: TideGlass — Autonomous LLM-Agent Post-Exploitation" width="800"/></a>

[![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-58A6FF?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/llm-agent-threat-hunt)
[![KQL](https://img.shields.io/badge/KQL-58A6FF?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/llm-agent-threat-hunt)
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-58A6FF?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/llm-agent-threat-hunt)
[![MITRE ATLAS](https://img.shields.io/badge/MITRE_ATLAS-58A6FF?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/llm-agent-threat-hunt)

Scored first place (96/100) out of 39 analysts on the Log(N) Pacific cyber range, won on report quality. Hunted an autonomous AI agent that exploited an unpatched marimo notebook (CVE-2026-39987), stole cloud credentials via IMDS, rotated through a six-IP egress pool against Secrets Manager, moved laterally to a bastion via a stolen SSH key, and exfiltrated 2.8M customer records — all in 52 minutes with zero human input after initial tasking. Every malicious step had a legitimate twin separated by one field. Nine KQL detections authored, mapped to ATT&CK and ATLAS (AML.T0098). Hypothesis proved with two blind spots documented.

**[View Report →](https://github.com/jennafrank/llm-agent-threat-hunt)**

---

### <a href="https://github.com/jennafrank/meridian-investigation"><img src="meridian-banner-static.svg" alt="Hunt: Meridian — Web App Intrusion" width="800"/></a>

[![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-A855F7?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/meridian-investigation)
[![KQL](https://img.shields.io/badge/KQL-A855F7?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/meridian-investigation)
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-A855F7?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/meridian-investigation)
[![PEAK/TaHiTI](https://img.shields.io/badge/PEAK%2FTaHiTI-A855F7?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/meridian-investigation)

Scored 100/100 and placed first on the Log(N) Pacific cyber range. Hunted a web application intrusion on a patient portal, reconstructed from logs alone. The attacker used a file inclusion flaw to read a credentials file, logged in over SSH 57 seconds later as a service account, and reached root through a SUID copy of bash. The defense stack reported 73 blocked exfiltration events, and I traced every one to the attacker's own SSH session rather than C2. I also flagged a recorded patient data export that no web or database log could confirm. Includes 12 findings, 12 KQL detections and 8 documented telemetry gaps.

**[View Report →](https://github.com/jennafrank/meridian-investigation)**

---

### <a href="https://github.com/jennafrank/operation-echoleak-copilot-hunt"><img src="echoleak_card.svg" alt="Hunt: EchoLeak — M365 Copilot Prompt Injection" width="800"/></a>

[![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-22D3EE?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/operation-echoleak-copilot-hunt)
[![KQL](https://img.shields.io/badge/KQL-22D3EE?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/operation-echoleak-copilot-hunt)
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-22D3EE?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/operation-echoleak-copilot-hunt)
[![MITRE ATLAS](https://img.shields.io/badge/MITRE_ATLAS-22D3EE?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/operation-echoleak-copilot-hunt)

Placed third (94/100, Exceptional) on the Log(N) Pacific cyber range. The first AI-agent hunt in the series — an indirect prompt-injection attack against Microsoft 365 Copilot, where the "attacker" is the company's own assistant following hidden instructions in a document it was asked to summarize. No malware, no new process, no credential theft: one opened email, and Copilot read thirteen files it was never asked for and staged their names into image links pointing at an attacker host, all in under four minutes inside a valid session. There's nothing on disk to hunt, so the signals are semantic and live in the Copilot audit stream — not EDR or network tables, where a conventional SOC is blind. Authored ten KQL detections mapped to ATT&CK and ATLAS (AML.T0051.001, AML.T0056), including a session-correlation rule that scores a session by how many attack behaviors co-occur. Every claim graded Recorded, Assessed, or Not established — the reads and link-staging are recorded; delivery is not, and the report says so. EchoLeak is a real M365 Copilot vulnerability (CVE-2025-32711): the emerging class of AI-agent attacks classic SOC telemetry can't see.

**[View Report →](https://github.com/jennafrank/operation-echoleak-copilot-hunt)** &nbsp;|&nbsp; **[Detections →](https://github.com/jennafrank/operation-echoleak-copilot-hunt/commit/1ccce69f60034dd6dbe89ce714e8122f969650ad)**

---

### <a href="https://github.com/jennafrank/threat-hunt-agentic-ransomware"><img src="jadepuffer-card.svg" alt="Hunt: JADEPUFFER — Agentic Ransomware" width="800"/></a>

[![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-2FBF8F?style=flat-square&logo=microsoftazure&logoColor=white&labelColor=0d1117)](https://github.com/jennafrank/threat-hunt-agentic-ransomware)
[![KQL](https://img.shields.io/badge/KQL-2FBF8F?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/threat-hunt-agentic-ransomware)
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-2FBF8F?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/threat-hunt-agentic-ransomware)

One sentence of instruction. Seventeen minutes. Four hosts. Zero humans. I traced an autonomous LLM agent from an unauthenticated Langflow RCE (CVE-2025-3248) through credential theft across 8 credential families, lateral movement via default creds and forged JWTs, a 31-second self-repair when its exploit broke, to 1,342 AES-encrypted records and a DROP TABLE — key never persisted, data unrecoverable. Seven KQL detection queries and four behavioral signals that separated the agent from normal noise: parent process context, port anomaly, scope targeting, and temporal fingerprint. Scored 73/100 on the range — then rewrote the report, learned what I missed, and came back for Hunt 24 and scored 96.

**[View Hunt →](https://github.com/jennafrank/threat-hunt-agentic-ransomware)**

---

## 🚨 Incident Response

<sub>Full investigations from first signal to containment, with timelines, findings and named gaps.</sub>

### <a href="https://github.com/jennafrank/quartzfang-incident-response"><img src="quartzfang-card.svg" alt="Incident Response: QUARTZFANG — SSRF to Root" width="800"/></a>

[![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-B8F53A?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/quartzfang-incident-response)
[![KQL](https://img.shields.io/badge/KQL-B8F53A?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/quartzfang-incident-response)
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-B8F53A?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/quartzfang-incident-response)
[![Incident Response](https://img.shields.io/badge/Incident_Response-B8F53A?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/quartzfang-incident-response/tree/main/detections)

A full incident response report (NIST SP 800-61r3 / SANS PICERL), reconstructed in Microsoft Sentinel. One request to a customer portal's preview feature reached Redis on the server itself, planted a root cron job, and opened a reverse shell. From there the attacker used two stolen service passwords to reach the database, the container registry and an internal admin API. Then they staged an encrypted archive, attempted an upload to an outside server, and created a sudo-group account on the way out. An AI agent log recorded alongside the attack claimed wins the server logs contradict: it said it extracted Kubernetes secrets, and the admin API returned 403. I audited every agent claim against telemetry. Ten findings, eleven named gaps, five backtested KQL detections, and a strict line between requested and returned, attempted and delivered, observed activity (~97 minutes) and unknown dwell time.

**[View Report →](https://github.com/jennafrank/quartzfang-incident-response)** &nbsp;|&nbsp; **[Detections →](https://github.com/jennafrank/quartzfang-incident-response/tree/main/detections)**

---

### <a href="https://github.com/jennafrank/INC-2026-87241-EPIC-Investigation"><img src="inc-2026-87241-card.svg" alt="INC-2026-87241: Cloud Identity Compromise & BEC" width="800"/></a>

[![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-FF6B6B?style=flat-square&logo=microsoftazure&logoColor=white&labelColor=0d1117)](https://github.com/jennafrank/INC-2026-87241-EPIC-Investigation)
[![Microsoft 365](https://img.shields.io/badge/Microsoft_365-FF6B6B?style=flat-square&logoColor=white&labelColor=0d1117)](https://github.com/jennafrank/INC-2026-87241-EPIC-Investigation)
[![Entra ID](https://img.shields.io/badge/Entra_ID-FF6B6B?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/INC-2026-87241-EPIC-Investigation)
[![KQL](https://img.shields.io/badge/KQL-FF6B6B?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/INC-2026-87241-EPIC-Investigation)

A full investigation of a Microsoft 365 account takeover. The attacker signed in through the browser as a finance user with a single factor. No Conditional Access policy applied, and the tenant relied on Security Defaults. They then ran Graph API reconnaissance, downloaded three files within about a second, and sent a fraudulent payment request to the CFO. Across 284 sign-in records from the attacker's IP, not one shows a satisfied MFA requirement; where MFA was required, it blocked all 13 attempts. Persistence came from two inbox rules and a Power Automate flow that a password reset does not touch. Includes the timeline and 5 KQL detections.

**[View Project →](https://github.com/jennafrank/INC-2026-87241-EPIC-Investigation)**

---

## 🔬 Detection Engineering

<sub>How detections get researched, built, tested and released.</sub>

<a href="https://github.com/jennafrank/pacific-watch-detection-engineering"><img src="banner-detection-engineering.svg" alt="Pacific Watch Detection Engineering" width="800"/></a>

### 🔬 [Pacific Watch Detection Engineering](https://github.com/jennafrank/pacific-watch-detection-engineering)

[![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-FF1493?style=flat-square&logo=microsoftazure&logoColor=white&labelColor=0d1117)](https://github.com/jennafrank/pacific-watch-detection-engineering)
[![KQL](https://img.shields.io/badge/KQL-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/pacific-watch-detection-engineering)
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-FF1493?style=flat-square&logoColor=white&labelColor=0d1117)](https://github.com/jennafrank/pacific-watch-detection-engineering)
[![Detection Engineering](https://img.shields.io/badge/Detection_Engineering-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/pacific-watch-detection-engineering)

The Detection Build Card I wrote: the research-to-release standard every Pacific Watch detection follows, with working templates. The worked example grades my own first production rule against it: 66 requirements, 19 met, 24 partially met, 3 not met, 20 not recorded. Every local rule is traced to the thing that broke.

**[View Project →](https://github.com/jennafrank/pacific-watch-detection-engineering)**

---

## 🍯 Deception & Honeypots

<sub>Live decoys on the open internet, capturing real attacker behavior.</sub>

### <a href="https://github.com/jennafrank/the-honeypots"><img src="banner-honeypots.svg" alt="Sable Saint-Claire & The Honeypots" width="800"/></a>

[![Python](https://img.shields.io/badge/Python-F0883E?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/the-honeypots)
[![Docker](https://img.shields.io/badge/Docker-F0883E?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/the-honeypots)
[![Azure](https://img.shields.io/badge/Azure-F0883E?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/the-honeypots)
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-F0883E?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/the-honeypots)

A live SSH honeypot disguised as a Solana validator node, built from scratch and exposed to the open internet for 147 days (Apr 27 – Sep 21, 2026). 17 Easter eggs, canary tokens, and a real-time attack dashboard. Captured brute-force campaigns, credential-stuffing waves, and post-auth reconnaissance from real attackers — then wrote detection rules and a full research writeup from the telemetry. And one very glamorous gotcha moment.

**[View Project →](https://github.com/jennafrank/the-honeypots)**

---

### <a href="https://github.com/jennafrank/healthcare-enterprise-honeynet"><img src="honeynet_card.svg" alt="Healthcare Enterprise Honeynet" width="800"/></a>

[![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-E3A72C?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/healthcare-enterprise-honeynet)
[![Honeypots](https://img.shields.io/badge/Honeypots-E3A72C?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/healthcare-enterprise-honeynet)
[![Deception Engineering](https://img.shields.io/badge/Deception_Engineering-E3A72C?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/healthcare-enterprise-honeynet)
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-E3A72C?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/healthcare-enterprise-honeynet)

Two decoy organizations, a healthcare provider (Cascade Medical) and an HR department (Meridian HR), built in Azure, peered over a VNet and funneled into one investigation view. In about a day and a half per node, Meridian HR logged 444 sessions from 208 IP addresses and Cascade Medical logged 2,458 sessions from 122. Nearly all of it was internet-wide scanning and credential guessing, led by Telnet and VNC attempts against the hospital. Built with a second analyst on the peer node.

**[View Project →](https://github.com/jennafrank/healthcare-enterprise-honeynet)** &nbsp;|&nbsp; **[Findings →](https://github.com/jennafrank/healthcare-enterprise-honeynet#services-covered)**

---

## 🧱 Foundations

<details>
<summary><strong>Earlier lab work: STIG hardening, vulnerability management, a TOR hunt, and an Active Directory lab (click to expand)</strong></summary>

### ⚔️ [Imperial STIG Strikes Back](https://github.com/jennafrank/imperial-stig-strikes-back)

[![Windows 11](https://img.shields.io/badge/Windows_11-FF1493?style=flat-square&logo=windows&logoColor=white&labelColor=0d1117)](https://github.com/jennafrank/imperial-stig-strikes-back)
[![PowerShell](https://img.shields.io/badge/PowerShell-FF1493?style=flat-square&logo=powershell&logoColor=white&labelColor=0d1117)](https://github.com/jennafrank/imperial-stig-strikes-back)
[![STIG Compliant](https://img.shields.io/badge/STIG_Compliant-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/imperial-stig-strikes-back)
[![Audit Policy](https://img.shields.io/badge/Audit_Policy-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/imperial-stig-strikes-back)

Comprehensive Windows 11 STIG compliance remediation. 11 HIGH severity findings remediated through tactical PowerShell operations. Imperial Command's security hardening directive, fully executed.

**[View Campaign →](https://github.com/jennafrank/imperial-stig-strikes-back)**

---

### 🛡️ [Empire Vulnerability Protocol](https://github.com/jennafrank/vulnerability-management-empire)

[![Vulnerability Management](https://img.shields.io/badge/Vulnerability_Management-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/vulnerability-management-empire)
[![Risk Assessment](https://img.shields.io/badge/Risk_Assessment-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/vulnerability-management-empire)
[![Remediation](https://img.shields.io/badge/Remediation-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/vulnerability-management-empire)

Comprehensive vulnerability management lifecycle. Policy governance, vulnerability detection, risk assessment, remediation operations, and verification closure. 81% vulnerability reduction achieved in the first cycle.

**[View Program →](https://github.com/jennafrank/vulnerability-management-empire)**

---

### 🎯 [Threat Hunt: Unauthorized TOR Network Access](https://github.com/jennafrank/threat-hunting-tor-imperial)

[![KQL](https://img.shields.io/badge/KQL-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/threat-hunting-tor-imperial)
[![Network Forensics](https://img.shields.io/badge/Network_Forensics-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/threat-hunting-tor-imperial)
[![Threat Hunting](https://img.shields.io/badge/Threat_Hunting-FF1493?style=flat-square&labelColor=0d1117)](https://github.com/jennafrank/threat-hunting-tor-imperial)

Parallel threat hunting investigation documenting TOR browser detection via KQL queries, network telemetry analysis, and forensic timeline reconstruction.

**[View Investigation →](https://github.com/jennafrank/threat-hunting-tor-imperial)**

---

### 🖥️ [Active Directory Home Lab](https://github.com/jennafrank/active_directory_home_lab)

[![Windows Server 2019](https://img.shields.io/badge/Windows_Server_2019-FF1493?style=flat-square&logo=windows&logoColor=white&labelColor=0d1117)](https://github.com/jennafrank/active_directory_home_lab)
[![PowerShell](https://img.shields.io/badge/PowerShell-FF1493?style=flat-square&logo=powershell&logoColor=white&labelColor=0d1117)](https://github.com/jennafrank/active_directory_home_lab)
[![VirtualBox](https://img.shields.io/badge/VirtualBox-FF1493?style=flat-square&logo=virtualbox&logoColor=white&labelColor=0d1117)](https://github.com/jennafrank/active_directory_home_lab)
[![Active Directory](https://img.shields.io/badge/Active_Directory-FF1493?style=flat-square&logo=microsoft&logoColor=white&labelColor=0d1117)](https://github.com/jennafrank/active_directory_home_lab)

Built a full enterprise Active Directory environment from scratch. Dual-NIC domain controller, DHCP, NAT routing, DNS, and a PowerShell script that spun up 1,000 users automatically. This is what your corporate IT environment looks like under the hood.

**[View Project →](https://github.com/jennafrank/active_directory_home_lab)**

</details>

---

## Currently Learning

![Threat Intel](https://img.shields.io/badge/→_Threat_Intelligence_&_Honeypot_Research-FFD700?style=flat-square&labelColor=0d1117)<br/>
![M365](https://img.shields.io/badge/→_Microsoft_365_%26_Entra_ID_Investigations-FFD700?style=flat-square&logo=microsoft&logoColor=white&labelColor=0d1117)<br/>
![Windows](https://img.shields.io/badge/→_Windows_Persistence_%26_Endpoint_Forensics-FFD700?style=flat-square&logo=windows&logoColor=white&labelColor=0d1117)<br/>
![Malware](https://img.shields.io/badge/→_Malware_Analysis_Fundamentals_%28Static_%26_Dynamic%29-FFD700?style=flat-square&labelColor=0d1117)<br/>
![Security+](https://img.shields.io/badge/→_CompTIA_Security%2B-FFD700?style=flat-square&labelColor=0d1117)<br/>
![Scripting](https://img.shields.io/badge/→_PowerShell_%26_Python_for_Triage_Automation-FFD700?style=flat-square&logo=powershell&logoColor=white&labelColor=0d1117)
---

## Connect

🌐 &nbsp;[JennaFrank.co](https://www.JennaFrank.co)<br/>
💼 &nbsp;[LinkedIn](https://linkedin.com/in/jenna-frank-cyber)<br/>
📸 &nbsp;[Instagram](https://www.instagram.com/jennacfrank/)

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=jennafrank&theme=radical&show_icons=true&hide_border=true&bg_color=0d1117&title_color=FF1493&icon_color=FF1493&text_color=ffffff" alt="Jenna's GitHub Stats"/>
</p>

---

<p align="center">
  <em>"The quieter you become, the more you can hear."</em><br/>
  <em>— and the more attacks you can log. 💋</em>
</p>
