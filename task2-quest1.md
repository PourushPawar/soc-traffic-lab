# 🛡️ Task 2 (Intermediate) — Quest 1: Website Monitoring Dashboard

![Track](https://img.shields.io/badge/Track-SOC_%26_Threat_Hunting_(Intermediate)-red?style=for-the-badge)
![Focus](https://img.shields.io/badge/CIA_Triad-Availability_%26_Integrity-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/System_Status-Operational-brightgreen?style=for-the-badge)

## 🎯 Objective
Set up continuous, free monitoring for the live **`soc-traffic-lab`** website using **UptimeRobot**, **PageSpeed Insights**, and **Google Search Console**, and consolidate uptime, speed, and error telemetry into a single dark-mode **SOC Website Monitoring Dashboard** (`dashboard.html`).

* **Live Dashboard:** `https://<your-github-username>.github.io/soc-traffic-lab/dashboard.html`
* **Target Asset:** `https://<your-github-username>.github.io/soc-traffic-lab/`

---

## 🖥️ Unified SOC Monitoring Dashboard
Consolidated view displaying real-time availability status, performance score, crawl/HTTP error state, and SOC triage matrix:

![SOC Website Monitoring Dashboard](intermediate-quest1.png)

---

## 📸 Monitoring Tools & Alert Verification Screenshots

### 1. UptimeRobot — Availability & Down Alerts
* **Purpose:** Checks HTTP 200 status every 5 minutes and sends instant email alerts on downtime to detect potential DoS/outages early.
![UptimeRobot Monitor Status](uptimerobot.png)

### 2. PageSpeed Insights — Latency & Core Web Vitals
* **Purpose:** Tracks page load speed and rendering performance to flag sudden slowdowns caused by resource exhaustion, bots, or heavy injected scripts.
![PageSpeed Insights Report](pagespeed.png)

### 3. Google Search Console — Crawl & HTTP Error Monitoring
* **Purpose:** Verifies domain ownership and monitors indexing/HTTP errors (`4xx` / `5xx`) that can indicate directory fuzzing or backend misconfigurations.
![Google Search Console Verification](gsc.png)

---

## 🔍 SOC Alert & Triage Summary

| Monitoring Layer | Tool Used | Security / Operational Signal |
| :--- | :--- | :--- |
| **Availability / Uptime** | UptimeRobot | Sudden downtime alerts on DoS/DDoS, DNS hijacking, or server outage. |
| **Latency / Speed** | PageSpeed Insights | Sudden performance drops hint at resource exhaustion or unauthorized scripts. |
| **Crawl / HTTP Errors** | Google Search Console | Spikes in `404` indicate recon/fuzzing; `5xx` spikes indicate server instability. |

---
*Maintained by **Pourush Pawar** | SOC & Threat Hunting Intern @ **NEXLEVR***
