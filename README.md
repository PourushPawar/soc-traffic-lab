# 🛡️ SOC & Threat Hunting: Web Traffic Baseline & Anomaly Lab

![Role](https://img.shields.io/badge/Role-SOC_%26_Threat_Hunting_Intern-red?style=for-the-badge)
![Organization](https://img.shields.io/badge/Internship-NEXLEVR-black?style=for-the-badge)
![Telemetry](https://img.shields.io/badge/Telemetry-Google_Analytics_4_(GA4)-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active_Monitoring-brightgreen?style=for-the-badge)

> **"You cannot detect an anomaly until you understand the baseline."**  
> This lab simulates a Security Operations Center (SOC) web telemetry pipeline—deploying a live web endpoint on GitHub Pages integrated with **Google Analytics (GA4)** to establish traffic baselines, analyze user behavior, and triage automated bot/crawler activity.

---

## 🎯 Lab Objectives
1. **Telemetry Deployment:** Instrument a live web application with client-side tracking (`gtag.js`) to capture real-time visitor sessions, page views, and geographic metadata.
2. **Baseline Establishment:** Define normal traffic patterns (active users, engagement duration, traffic sources) to distinguish legitimate human visits from automated reconnaissance.
3. **Anomaly Triage:** Investigate unexpected geographic pings and non-human interaction signatures using a Blue Team / SOC mindset.

---

## 🏗️ Lab Architecture & Telemetry Flow

```text
[ End User / Automated Bot ]
             │
             ▼  (HTTPS Request)
[ GitHub Pages Web Endpoint ]  ──►  https://<your-github-username>.github.io/soc-traffic-lab/
             │
             ▼  (gtag.js Beacon)
[ Google Analytics 4 (GA4) ]   ──►  Real-Time Telemetry & Geo/Device Logs
             │
             ▼
[ SOC Analyst Triage & Baseline Documentation ]
```

---

## 📊 Key Web Metrics: Standard vs. SOC Analyst Perspective

In a SOC environment, marketing metrics generally act as **behavioral indicators** for threat hunting and incident triage:

| Metric | Standard Definition | 🛡️ SOC & Threat Hunting Interpretation |
| :--- | :--- | :--- |
| **Active Users** | Unique visitors interacting with the site within a specific window. | Sudden unexplained spikes from unfamiliar regions often signal botnets, DDoS reconnaissance, or mass vulnerability scanning. |
| **Sessions** | A complete visit window (expires after 30 minutes of inactivity). | High session counts paired with zero downstream events typically indicate automated scripts or health-check crawlers. |
| **Views (Pageviews)** | Total number of times pages are loaded or reloaded. | Abnormal view bursts on specific routes (e.g., `/login`, `/admin`) point toward brute-force attempts or directory enumeration. |
| **Engagement Rate** | Percentage of sessions lasting >10s, triggering a conversion, or viewing 2+ pages. | Separates genuine human browsing from low-effort automated HTTP requests. |
| **Bounce Rate** | Percentage of single-page sessions with zero interaction. | A near-100% bounce rate combined with rapid request intervals is a classic signature of web scrapers or recon bots. |
| **Avg. Engagement Time** | Average duration a user actively keeps the page in focus. | Sub-second (`<1s`) or artificially uniform durations indicate headless browsers (Puppeteer/Selenium) or scripted traffic. |
| **Traffic Acquisition** | Origin of visitors (`Direct`, `Organic Search`, `Social`, `Referral`). | Traffic from unknown referral domains can indicate referrer spam, malicious redirects, or unauthorized link leaks. |
| **Events & Conversions** | Specific user actions (button clicks, scrolls, form submissions). | Custom event tracking helps detect automated form spamming and abnormal UI interaction sequences. |
| **Geo & Device Breakdown** | Visitor country/city, browser, OS, and device category. | Traffic originating outside expected geographic baselines or using outdated/headless User-Agents warrants threat hunting triage. |

---

## 🔍 Live Telemetry Observation & Initial Triage (Quest 1)

During live baseline testing of the endpoint, real-time telemetry captured the following snapshot:
* **Active Users (30-min window):** `6`
* **Total Pageviews:** `7` (`SOC Traffic Monitoring Lab`)
* **Geographic Telemetry:**
  * **Primary Cluster:** India (Expected baseline from controlled test devices).
  * **Secondary Ping:** Western Europe (Unexpected external hit).

![GA4 Realtime Dashboard](dashboard-proof.png)

### 🧠 SOC Analyst Triage Verdict
* **Classification:** `Benign / Informational (False Positive for Attack)`
* **Analysis:** Since the lab URL was only accessed locally from India, the isolated hit from Western Europe likely represents an **automated cloud crawler or link-preview bot** (common when URLs are deployed or shared across platforms) rather than targeted exploitation.
* **Action Taken:** Documented as expected background crawler noise in the baseline profile.

---

## 🚀 Next Steps (Upcoming Quests)
- [x] **Quest 1:** Deploy live web telemetry & document SOC key metrics baseline.
- [ ] **Quest 2:** Traffic pattern analysis—identifying abnormal spikes, drops, and bot signatures.
- [ ] **Quest 3:** OSINT & Social Listening—monitoring brand mentions, typosquatting, and external threat signals.

---

*Maintained by **Pourush Pawar** | SOC & Threat Hunting Intern @ **NEXLEVR***
