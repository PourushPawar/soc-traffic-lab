# 🔍 Quest 2: Traffic Pattern & Anomaly Analysis (SOC Perspective)

![Track](https://img.shields.io/badge/Track-SOC_%26_Threat_Hunting_(Beginner)-red?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Dataset-GA4_Demo_Account_(13_Nov_--_12_Dec_2026)-blue?style=for-the-badge)

## 🎯 Objective
Analyze a 30-day web telemetry dataset (**13 Nov – 12 Dec 2026**) from the **Google Analytics 4 (GA4) Demo Account** (*Traffic acquisition: Average online session engagement by Session primary channel group*) to identify 3 distinct spikes or drops, determine their likely operational causes, and define **SOC / Threat Hunting triage steps**.

![GA4 Traffic Acquisition Graph](quest2-graph.png)

---

## 📊 Traffic Spikes & Drops Analysis Table (13 Nov – 12 Dec 2026)

*Note: Probable causes and SOC verification steps below reflect typical analytical hypotheses and standard triage workflows.*

| # | Pattern Type & Channel | Exact Date / Window & Metric Shift | Likely Business / Operational Cause | 🛡️ SOC & Threat Hunting Triage (Verification Steps) |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Extreme Engagement Spike (`Organic Video`)** | **~23 Nov, 02 Dec & 06 Dec 2026:** Green line (`Organic Video`) spiked sharply from a near-zero baseline up to **~8m 30s – 9m 00s** (vs. overall average of ~1m). | Users landing from long-form YouTube product reviews/demos and watching embedded videos on the site, or low-volume sample outliers skewing the daily average. | **Session Hijack / Idle Tab vs. Bot Check:** Verify total session count for `Organic Video` on those dates. Small session counts with long durations indicate genuine video viewers (False Positive for attack); massive concurrent sessions with identical durations would warrant automated headless-browser checks. |
| **2** | **Synchronized Multi-Channel Drop (`All Channels`)** | **~27 Nov & 06 Dec 2026:** Overall average engagement (dotted blue line) and major channels (`Organic Social`, `Email`, `Cross-network`) dipped sharply toward **~30s – 45s**. | Weekend off-peak browsing window or post-holiday (Thanksgiving/Black Friday) traffic cooldown when casual users bounce faster. | **Availability & Telemetry Integrity Check:** Cross-check server uptime logs (e.g., UptimeRobot) and HTTP 5xx error rates to rule out partial service degradation, slow page loads, or tracking script (`gtag.js`) misfires. |
| **3** | **Mid-Range Engagement Surge (`Organic Social` & `Email`)** | **~14 Nov, 22 Nov & 24 Nov 2026:** Blue (`Organic Social`) and dark-blue (`Email`) lines surged to **~3m 20s – 4m 00s** (more than 3x the baseline average). | Targeted promotional email blasts and social media campaigns driving high-intent shoppers to browse multiple product pages. | **Phishing / Malicious Redirect Triage:** Confirm the surge aligns with authorized marketing campaigns. If `Email` or `Social` spikes occur without a scheduled campaign, inspect referrer URLs and landing pages for unauthorized link leaks or spoofed campaign redirects.[cite: 3] |

---

## 🧠 Key SOC Takeaway
Looking at **Average Engagement Time** alongside channel spikes prevents false alarms:
* **High Engagement Spikes (`8m+` on Organic Video)** paired with low session volume usually indicate high-intent human visitors rather than automated DDoS or scraping bots (which typically exhibit `<1s` engagement and near-100% bounce rates).
* **Synchronized Drops** across all channels require checking **Availability (CIA Triad)** and telemetry health before assuming normal weekend behavior.

---
*Maintained by **Pourush Pawar** | SOC & Threat Hunting Intern @ **NEXLEVR***
