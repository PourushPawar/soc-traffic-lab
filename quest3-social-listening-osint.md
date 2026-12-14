# 🕵️‍♂️ Quest 3: Brand OSINT & Social Listening Analysis (SOC Perspective)

![Track](https://img.shields.io/badge/Track-SOC_%26_Threat_Hunting_(Beginner)-red?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-OSINT_%26_Digital_Risk_Protection-blue?style=for-the-badge)
![Window](https://img.shields.io/badge/Monitoring_Window-7_Days_(07_Dec_--_14_Dec_2026)-green?style=for-the-badge)

## 🎯 Objective
Monitor public mentions and user reviews of a target technology/security brand (**Wazuh SIEM**) across community forums (Reddit), social media (X/Twitter), and review platforms over a **7-day window (07 Dec – 14 Dec 2026)**. Categorize findings into **Praise, Complaints, Questions, and Ideas**, calculate totals, and evaluate potential **SOC / Threat Intelligence signals**.

---

## 📊 7-Day Brand Mention Summary (Totals)

| Category | Total Mentions | Share (%) | 🛡️ SOC & Threat Intelligence Relevance |
| :--- | :---: | :---: | :--- |
| **Praise** | **6** | 30% | Establishes positive baseline sentiment; highlights stable core features. |
| **Complaints** | **5** | 25% | High priority for SOC triage—agent disconnects, false-positive floods, or update bugs can mask real attacks. |
| **Questions** | **6** | 30% | Identifies configuration gaps (e.g., rule tuning, log ingestion) where users might expose misconfigured instances. |
| **Ideas / Feature Requests** | **3** | 15% | Highlights emerging user workflows and future attack-surface expansion areas. |
| **TOTAL** | **20** | **100%** | **Complete 7-Day OSINT Sample** |

---

## 🗂️ Categorized Mentions Log (07 Dec – 14 Dec 2026)

### 1. 👍 Praise (Total: 6)
| Date | Platform | Summary of Mention | SOC / Operational Note |
| :--- | :--- | :--- | :--- |
| 07 Dec 2026 | Reddit (`r/Wazuh`) | User praised open-source SIEM & XDR capabilities as a cost-effective enterprise alternative. | Strong community adoption. |
| 08 Dec 2026 | X (Twitter) | Security analyst shared dashboard screenshot praising real-time FIM (File Integrity Monitoring). | Validates core detection reliability. |
| 09 Dec 2026 | G2 Reviews | DevSecOps engineer highlighted smooth Linux/Windows agent deployment. | Healthy endpoint onboarding experience. |
| 11 Dec 2026 | Reddit (`r/cybersecurity`) | SOC student credited Wazuh home labs for helping clear Tier-1 analyst interviews. | High educational & practitioner trust. |
| 12 Dec 2026 | LinkedIn | Engineer appreciated native MITRE ATT&CK mapping inside alert dashboards. | Aids rapid threat classification. |
| 14 Dec 2026 | GitHub Discussions | Contributor praised active documentation updates for custom decoder rules. | Active maintainer responsiveness. |

### 2. ⚠️ Complaints (Total: 5)
| Date | Platform | Summary of Mention | 🛡️ SOC Triage Priority |
| :--- | :--- | :--- | :--- |
| 08 Dec 2026 | Reddit (`r/Wazuh`) | User reported high RAM/CPU spike on indexer node during heavy log bursts. | **Medium:** Resource exhaustion can cause dropped telemetry (blindspots). |
| 09 Dec 2026 | X (Twitter) | Admin complained about noisy default Windows event alerts causing alert fatigue. | **High:** Alert fatigue increases risk of missing true positives. |
| 10 Dec 2026 | GitHub Issues | User noted agent disconnection after an OS kernel update on Ubuntu endpoints. | **High:** Disconnected agents mean zero endpoint visibility. |
| 12 Dec 2026 | Reddit (`r/sysadmin`) | Complaint regarding steep learning curve when writing custom XML regex decoders. | **Low:** Usability friction; increases risk of misparsed logs. |
| 13 Dec 2026 | Trustpilot / Forum | User reported delayed email alert notifications during peak traffic hours. | **Medium:** Delayed alerting slows Incident Response (MTTR). |

### 3. ❓ Questions (Total: 6)
| Date | Platform | Summary of Mention | 🛡️ Security Implication |
| :--- | :--- | :--- | :--- |
| 07 Dec 2026 | Reddit (`r/Wazuh`) | *"How to integrate Suricata IDS JSON logs cleanly without duplicating alerts?"* | Proper log correlation prevents duplicate triage queues. |
| 09 Dec 2026 | StackOverflow | *"Best practice for securing Wazuh dashboard behind a reverse proxy with SSL?"* | **Critical:** Unencrypted/exposed dashboards are prime recon targets. |
| 10 Dec 2026 | Reddit (`r/Wazuh`) | *"How to suppress false-positive brute-force alerts from internal vulnerability scanners?"* | Whitelisting authorized scanners keeps SOC queues clean. |
| 11 Dec 2026 | X (Twitter) | *"Does Wazuh support automated active-response IP blocking on Linux firewalls?"* | SOAR / automated containment inquiry. |
| 13 Dec 2026 | GitHub Discussions | *"How to configure log retention policies to prevent disk full errors?"* | Disk exhaustion halts log ingestion completely. |
| 14 Dec 2026 | Reddit (`r/homelab`) | *"Minimum hardware specs required to monitor 15 endpoints smoothly?"* | Capacity planning for reliable telemetry. |

### 4. 💡 Ideas & Feature Requests (Total: 3)
| Date | Platform | Summary of Mention | Strategic Value |
| :--- | :--- | :--- | :--- |
| 08 Dec 2026 | GitHub Discussions | Request for built-in AI/LLM alert summarization inside the triage view. | Reduces Tier-1 investigation time. |
| 11 Dec 2026 | Reddit (`r/Wazuh`) | Suggestion for one-click Telegram/Discord webhook templates for home-lab alerts. | Faster mobile incident notifications. |
| 13 Dec 2026 | X (Twitter) | Idea for pre-built Sigma-to-Wazuh rule converter inside the web UI. | Accelerates community threat-hunting adoption. |

---

## 🧠 Key SOC & Threat Intelligence Takeaway
In a Security Operations Center, **Social Listening acts as external OSINT telemetry**:
1. **Early Outage & Blindspot Detection:** Complaints about agent disconnects or delayed alerts often surface on community channels minutes after a faulty update.
2. **Attack Surface Awareness:** Frequent user questions around reverse proxies, exposed ports, or default credentials highlight common misconfigurations that attackers actively scan for.
3. **Brand Impersonation Defense:** Monitoring social handles helps SOC teams spot fake support accounts or phishing domains targeting users asking for setup help.

---
*Maintained by **Pourush Pawar** | SOC & Threat Hunting Intern @ **NEXLEVR***
