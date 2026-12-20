# 🚨 Intermediate Quest 2: Website & Social Channel Alert Rules (Detection Engineering)

![Track](https://img.shields.io/badge/Track-SOC_%26_Threat_Hunting_(Intermediate)-red?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Alert_Tuning_%26_False_Positive_Analysis-blue?style=for-the-badge)
![Deliverable](https://img.shields.io/badge/Deliverable-5_Alert_Rules-green?style=for-the-badge)

## 🎯 Objective
Define **5 actionable alert rules** covering a business's website telemetry (traffic, uptime, latency, HTTP errors) and public social/review channels. For each rule, specify the exact trigger condition, severity, SOC security hypothesis, **estimated false-alarm (false-positive) frequency**, and recommended tuning steps to prevent alert fatigue.

---

## 📋 5 Alert Rules Summary Matrix

*Note: False-alarm rates below are approximate planning estimates for a typical small-to-mid-sized web property and vary based on traffic volume and baseline tuning.*

| # | Rule Name | Trigger Condition | Channel / Tool | Severity | Est. False-Alarm Rate |
| :---: | :--- | :--- | :--- | :---: | :--- |
| **1** | **Sudden Traffic Drop** | Active Users / Sessions drop **≥ 35%** over 30 mins vs. same-hour 4-week baseline | Website (GA4 / Logs) | High | Low–Moderate (~1–2 / month) |
| **2** | **Site Downtime / Outage** | **HTTP status ≠ 200** (or timeout > 10s) for **2 consecutive checks** (10 mins) | Website (UptimeRobot) | Critical | Low (~1 / quarter) |
| **3** | **Page Speed / Latency Spike** | Page load time / LCP **> 4.0 seconds** (or +100% over baseline) for 15 mins | Website (PageSpeed / RUM) | Medium | Moderate (~3–5 / month) |
| **4** | **HTTP 404 / 5xx Error Burst** | **404 errors > 50/min** OR **5xx errors > 5% of requests** over 5 mins | Website (Server / GSC) | High | High if untuned (~5–10 / month) |
| **5** | **1-Star Review / Security Keyword** | Any **1-star review** OR social post mentioning *"hacked"*, *"scam"*, *"phishing"*, *"down"* | Social / Reviews (OSINT) | High | Moderate–High (~4–8 / month) |

---

## 🔍 Detailed Rule Breakdown & False-Positive Notes

### Rule 1: Sudden Traffic Drop (Telemetry Blindspot / Outage Detection)
* **Trigger:** Active users or sessions fall **≥ 35% below** the same-hour baseline (averaged over the past 4 weeks) for **30 consecutive minutes**.
* **SOC Meaning:** Could indicate a **DoS/DDoS outage**, **DNS hijacking**, broken CDN routing, or a deleted analytics script (`gtag.js` / `GTM`) creating a blindspot.
* **False-Alarm Frequency:** **Low to Moderate (~1–2 times/month).**
* **Common False Positives:** Public holidays, late-night maintenance windows, or scheduled ad campaign pauses.
* **Tuning Tip:** Exclude scheduled maintenance windows and compare against server-level HTTP request logs before paging on-call.

---

### Rule 2: Site Downtime / HTTP Failure (Availability Pillar)
* **Trigger:** Synthetic probe receives **non-200 HTTP response** (or connection timeout > 10s) on **2 consecutive 5-minute checks** from multiple regions.
* **SOC Meaning:** Direct indicator of **availability loss**—server crash, expired SSL certificate, hosting outage, or active volumetric DDoS attack.
* **False-Alarm Frequency:** **Low (~1 time/quarter).**
* **Common False Positives:** Temporary ISP/routing glitches affecting only a single monitoring node, or brief GitHub Pages / hosting deployments.
* **Tuning Tip:** Require **multi-region confirmation** (e.g., 2+ probe locations failing) and suppress alerts during known deployment windows.

---

### Rule 3: Website Slowdown / Latency Degradation
* **Trigger:** Average page load time / **LCP exceeds 4.0 seconds** (or doubles relative to the 7-day average) for **15 continuous minutes**.
* **SOC Meaning:** Potential **application-layer DoS (Slowloris)**, resource exhaustion, heavy automated scraping bots, or unauthorized/unoptimized third-party scripts (e.g., crypto-miners).
* **False-Alarm Frequency:** **Moderate (~3–5 times/month).**
* **Common False Positives:** Heavy marketing landing-page image uploads, temporary CDN cache cold-starts, or short bursts of legitimate promotional traffic.
* **Tuning Tip:** Alert on **sustained 15-minute averages** rather than single-check spikes, and separate synthetic checks from mobile 3G user metrics.

---

### Rule 4: HTTP 404 / 5xx Error Spike (Recon & Instability Detection)
* **Trigger:** **> 50 HTTP 404 responses/minute** from a single IP/subnet (or **5xx server error rate > 5%** of total requests over 5 minutes).
* **SOC Meaning:** Rapid `404` bursts from one source indicate **directory fuzzing / vulnerability scanning** (e.g., Gobuster, Nikto). Spikes in `5xx` suggest backend crashes or active exploitation attempts (e.g., SQLi/RCE fuzzing).
* **False-Alarm Frequency:** **High if untuned (~5–10 times/month).**
* **Common False Positives:** Broken links in a newly sent email newsletter, renamed URLs missing redirects, or harmless search-engine crawlers hitting old indexed pages.
* **Tuning Tip:** Whitelist verified search crawlers (Googlebot/Bingbot), filter out missing static assets (`favicon.ico`, `robots.txt`), and correlate `404` bursts with unique source IP counts.

---

### Rule 5: 1-Star Review or Security-Keyword Social Mention (Brand OSINT)
* **Trigger:** Any new **1-star review** OR public social/forum post matching the brand name combined with keywords: `("hacked" OR "scam" OR "phishing" OR "data leak" OR "login failed" OR "down")`.
* **SOC Meaning:** Early-warning **Digital Risk Protection (DRP)** signal—often detects **phishing clones, account takeovers (ATO), fake support scams, or payment outages** minutes before internal SIEM alerts fire.
* **False-Alarm Frequency:** **Moderate to High (~4–8 times/month).**
* **Common False Positives:** Frustrated users exaggerating minor UI bugs (*"this app is a scam"*), sarcastic tweets, or competitors/spam bots dropping generic negative reviews.
* **Tuning Tip:** Route routine 1-star UX complaints to Customer Support queues, and escalate to **SOC Triage (High Priority)** only when **2+ independent users** report login/security issues within 1 hour.

---

## 🧠 Key SOC Takeaway
Good detection engineering balances **visibility** with **signal-to-noise ratio**:
* Use **time-window thresholds** (e.g., 2+ consecutive checks, 15–30 min sustained drops) to eliminate transient blips.
* Always attach a **false-positive tuning step** to every alert rule so analysts spend time hunting real threats instead of dismissing noise.

---
*Maintained by **Pourush Pawar** | SOC & Threat Hunting Intern @ **NEXLEVR***
