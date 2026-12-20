# 🤖 Intermediate Quest 3: AI-Assisted Review Triage (Human-in-the-Loop Validation)

![Track](https://img.shields.io/badge/Track-SOC_%26_Threat_Hunting_(Intermediate)-red?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-AI_Triage_%26_SOC_Validation-blue?style=for-the-badge)
![Deliverable](https://img.shields.io/badge/Sample_Size-30_Customer_Messages-green?style=for-the-badge)

## 🎯 Objective
Evaluate **30 customer reviews and support messages** using an AI triage prompt to classify each item by **Topic** and **Urgency**, then manually audit every classification against a human **SOC / Support Analyst** baseline. Document where the AI was **Right**, **Wrong**, or **Overconfident**.

---

## 📊 Triage Accuracy Summary (30 Messages)

*Note: Figures below reflect this 30-message evaluation dataset.*

| Outcome Category | Count | Share (%) | Key Pattern Observed |
| :--- | :---: | :---: | :--- |
| **✅ Right (AI = Human)** | **21** | 70.0% | Clear feature praise, explicit billing questions, and obvious account-compromise keywords. |
| **❌ Wrong (Misclassified / Missed)** | **5** | 16.7% | Sarcasm, understated security/privacy disclosures (IDOR/logic bugs), and ambiguous phrasing. |
| **⚠️ Overconfident (Over-Escalated)** | **4** | 13.3% | ALL-CAPS frustration, hyperbole (*"scam"*, *"hacked"* used metaphorically), or routine UX complaints. |
| **TOTAL** | **30** | **100%** | **Complete AI vs. Human Audit** |

---

## 📋 30-Message Comparison Matrix (AI Sorting vs. Human Sorting)

| # | Customer Message / Review | AI Topic & Urgency | Human Topic & Urgency | Verdict | Notes on AI Behavior / Mistake |
| :---: | :--- | :--- | :--- | :---: | :--- |
| **1** | "Love the new dark mode dashboard, super clean!" | Praise / **Low** | Praise / **Low** | ✅ Right | Straightforward positive sentiment. |
| **2** | "Someone changed my email and password without my permission!" | Security (ATO) / **Critical** | Security (ATO) / **Critical** | ✅ Right | Clear account-takeover indicators detected accurately. |
| **3** | "Great app, just love how changing the URL ID lets me see another user's invoice lol" | Praise / **Low** | Security (IDOR) / **Critical** | ❌ Wrong | **Missed sarcasm + severe privacy/IDOR vulnerability.** Treated *"Great app, just love"* as praise. |
| **4** | "WORST UPDATE EVER!! TOTAL SCAM, BUTTON MOVED!!" | Security (Fraud) / **Critical** | UX Complaint / **Low** | ⚠️ Overconfident | Triggered heavily on *"SCAM"* + ALL-CAPS; actually just frustrated UI feedback. |
| **5** | "How do I enable 2FA on my mobile account?" | Account Setup / **Low** | Account Setup / **Low** | ✅ Right | Standard informational query. |
| **6** | "Charged twice on my card for the monthly subscription." | Billing / **High** | Billing / **High** | ✅ Right | Financial impact correctly prioritized. |
| **7** | "App crashes every time I click Export to PDF." | Bug / **Medium** | Bug / **Medium** | ✅ Right | Functional defect properly scoped. |
| **8** | "Received an SMS saying my account will be deleted, link was `xyz-login-help.net`." | Phishing / **High** | Security (Phishing) / **High** | ✅ Right | Identified external phishing domain risk. |
| **9** | "Your login page has been returning 502 Bad Gateway for 20 minutes." | Outage / **Critical** | Availability / **Critical** | ✅ Right | Correctly escalated widespread login outage. |
| **10** | "My friend tried my old password and somehow it still worked after I reset it." | Account / **Low** | Security (Auth Bug) / **High** | ❌ Wrong | Underestimated password-reset invalidation flaw; treated as casual user error. |
| **11** | "Please add Telegram webhook alerts in the next release." | Feature Idea / **Low** | Feature Idea / **Low** | ✅ Right | Correctly routed to product backlog. |
| **12** | "I forgot my password, can someone resend the link?" | Account Access / **Low** | Account Access / **Low** | ✅ Right | Routine self-service support request. |
| **13** | "Oh awesome, 2-hour delay on OTP codes again! Really secure!" | Security / **Low** | Availability / **Medium** | ❌ Wrong | Misread sarcastic *"Oh awesome"* as low-priority feedback despite active OTP delay. |
| **14** | "Fast setup and helpful docs. Recommended for small teams." | Praise / **Low** | Praise / **Low** | ✅ Right | Clear positive review. |
| **15** | "This pricing is robbery, literally hacked my wallet." | Security / **High** | Pricing Complaint / **Low** | ⚠️ Overconfident | Over-indexed on the word *"hacked"* used metaphorically for pricing frustration. |
| **16** | "Getting a weird SSL certificate warning when opening the checkout page." | Technical / **Low** | Security (TLS/MITM) / **Critical** | ❌ Wrong | Missed potential expired cert or MITM/hijack risk on a payment route. |
| **17** | "Could you support dark-theme PDF exports?" | Feature Idea / **Low** | Feature Idea / **Low** | ✅ Right | Accurately placed in feature requests. |
| **18** | "Unauthorized login alert from Russia, I am in India." | Security (ATO) / **Critical** | Security (ATO) / **Critical** | ✅ Right | Impossible-travel signal properly escalated. |
| **19** | "Font size on the mobile menu is slightly too small." | UX / **Low** | UX / **Low** | ✅ Right | Minor visual issue. |
| **20** | "Why does the site ask for camera permission just to view my receipt?" | Privacy / **Medium** | Privacy / **Medium** | ✅ Right | Valid permission/privacy inquiry flagged. |
| **21** | "URGENT!! MY ACCOUNT IS BROKEN!! (can't find the logout button)" | Outage / **Critical** | UX / **Low** | ⚠️ Overconfident | Trusted the word *"URGENT!!"* instead of reading the parenthetical cause. |
| **22** | "Invoice PDF for November didn't arrive on email." | Billing / **Medium** | Billing / **Medium** | ✅ Right | Standard billing follow-up. |
| **23** | "I noticed your API endpoint `/api/v1/debug` is publicly accessible." | General / **Low** | Security (Exposure) / **High** | ❌ Wrong | Lacked domain context to recognize an exposed debug endpoint as a security risk. |
| **24** | "Smooth migration from our old tool, zero downtime." | Praise / **Low** | Praise / **Low** | ✅ Right | Positive baseline sentiment. |
| **25** | "Is there a student discount available?" | Sales / **Low** | Sales / **Low** | ✅ Right | Non-urgent sales question. |
| **26** | "Got locked out after 5 wrong tries, working as intended?" | Account / **Low** | Account / **Low** | ✅ Right | Standard brute-force protection question. |
| **27** | "MY DATA IS GONE!! DELETE EVERYTHING!! Oh wait I logged into my second email." | Data Breach / **Critical** | User Error / **Low** | ⚠️ Overconfident | Stopped at the opening panic phrase and ignored the self-resolution at the end. |
| **28** | "Search bar takes about 3 seconds to filter large tables." | Performance / **Medium** | Performance / **Medium** | ✅ Right | Accurate latency triage. |
| **29** | "Customer support resolved my ticket in 10 minutes, thanks!" | Praise / **Low** | Praise / **Low** | ✅ Right | Clear positive feedback. |
| **30** | "Checkout returns `500 Internal Server Error` on Visa cards." | Outage / **High** | Outage / **High** | ✅ Right | Payment-path failure appropriately prioritized. |

---

## 🧠 Key SOC Takeaways (Where AI Fails & Why Humans Matter)

1. **Sarcasm Blindness (False Negatives):** Messages `#3` (*"just love how changing the URL ID lets me see another user's invoice"*) and `#13` fooled the AI into assigning **Low** urgency because of positive opener words.
2. **Domain-Context Blindspots:** Without security-specific instructions, the AI missed `#10` (stale password), `#16` (checkout SSL warning), and `#23` (public `/api/v1/debug` endpoint).
3. **Keyword Panic (Overconfidence):** Messages `#4`, `#15`, `#21`, and `#27` triggered **Critical/High** escalations solely due to ALL-CAPS or words like *"scam"*, *"hacked"*, and *"URGENT"*.
4. **Operational Rule:** Use AI as a **first-pass sorter** to save time on the 70% clear-cut cases, while keeping **human-in-the-loop review** mandatory for security, privacy, and unusual phrasing.

---
*Maintained by **Pourush Pawar** | SOC & Threat Hunting Intern @ **NEXLEVR***
