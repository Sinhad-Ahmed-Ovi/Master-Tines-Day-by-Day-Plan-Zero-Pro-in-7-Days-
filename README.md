
## ⚙️ GOAL:

By the end of 7 days, you will:

* Understand all Tines core concepts (Actions, Events, Stories, Credentials, Webhooks).
* Build complete real-world workflows — phishing detection, email enrichment, IP/URL reputation checks, and automated alert response.
* Know how to integrate with APIs like EmailRep, IPQualityScore, VirusTotal, CrowdStrike, etc.
* Be able to deploy automation at scale — confidently.

---

## 🗓️ 7-Day Master Plan to Become a Tines Pro

### **🧠 DAY 1 — Foundation + Platform Setup**

**Goal:** Understand the platform deeply and set it up properly.

* ✅ Learn what Tines is and how it works:

  * Watch: [Tines Quick Start (YouTube, 15 min)](https://www.youtube.com/@TinesSecurity)
  * Read: [Tines Documentation → Core Concepts](https://docs.tines.com/)
* ✅ Create your **Tines Community account** (if not done): [https://www.tines.com/community-edition](https://www.tines.com/community-edition)
* ✅ Explore Interface:

  * Learn **Stories**, **Actions**, **Credentials**, **Webhooks**, **Templates**.
  * Try creating your first Story (simple one: “Webhook → Send Email”).
* ✅ Learn **Action types**:

  * Webhook Action
  * HTTP Request Action
  * Trigger Action
  * Send Email Action
  * Event Transformation Action
* 🔍 Assignment: Rebuild a simple automation: “Webhook receives JSON → parses data → emails summary to you.”

---

### **⚙️ DAY 2 — Core Logic & Event Flow**

**Goal:** Master Tines logic, event flow, and conditional actions.

* ✅ Study: How data moves between actions (Events → Action → Output).
* ✅ Practice:

  * Use **Event Transformations** to clean JSON.
  * Add **Conditions** (IF/ELSE) using Jinja2 expressions.
* ✅ Learn Tines Data Syntax:

  * `{{ event.action_name.output.field }}`
  * Arrays, filters, conditions.
* ✅ Watch: “Tines: Data Transformation Deep Dive” (official Tines channel)
* 🔍 Assignment:

  * Build: “Webhook receives login alert → checks if location is new → sends Slack alert.”

---

### **🧩 DAY 3 — API Integrations (Cybersecurity Focus)**

**Goal:** Connect Tines with real cybersecurity APIs.

* ✅ Learn about **HTTP Request Action** → make GET/POST API calls.
* ✅ Add your API Keys (Credentials):

  * EmailRep
  * IPQualityScore
  * VirusTotal
  * AbuseIPDB
* ✅ Practice building enrichment workflows:

  * Input: Suspicious Email or IP.
  * Output: Reputation check summary → Slack alert → Jira ticket.
* 🔍 Assignment:

  * Build one complete flow:
    “Email → Extract sender IP → Check IP with IPQualityScore → Alert with score.”

---

### **📧 DAY 4 — Build a Phishing Detection Workflow**

**Goal:** Create a full **phishing response** automation.

* ✅ Learn from template: “Phishing Detection & Response” (Tines Library)
* ✅ Steps to build manually:

  1. Webhook receives EML or alert.
  2. Parse Email body (check URLs, sender).
  3. Enrich sender via EmailRep.
  4. Analyze URLs with VirusTotal.
  5. If malicious → alert team & create Jira ticket.
* 🔍 Assignment:

  * Recreate this story fully yourself — no copy-paste.
  * Test it using demo phishing emails.

---

### **🚨 DAY 5 — Multi-Tool Integration + Incident Response**

**Goal:** Combine different tools and automate response actions.

* ✅ Learn integration with:

  * Jira (ticket creation)
  * Slack (notification)
  * CrowdStrike (threat lookup)
* ✅ Build Workflow:

  * Suspicious alert → Enrich indicators → Post summary → Auto create incident ticket.
* ✅ Learn error handling (retry logic, branching).
* 🔍 Assignment:

  * Create an “Incident Automation” story where alerts automatically generate a report.

---

### **🧠 DAY 6 — Advanced Workflows & Optimization**

**Goal:** Learn efficiency, scalability, and reusable components.

* ✅ Learn:

  * Reusable Stories (like subroutines)
  * Secrets Management (Credentials)
  * Loops, Branching, JSON transformations
  * Use of Tines “Templates” for speed
* ✅ Build advanced flow:

  * Daily threat feed ingestion → parse → match against internal logs → send alerts.
* 🔍 Assignment:

  * Optimize your phishing workflow — add logging, error branches, and summary reports.

---

### **💥 DAY 7 — Pro Project & Finalization**

**Goal:** Build your own full professional Tines project.

* ✅ Create your **Final Pro Project:**
  Example:
  🔹 “AI-Powered Threat Detection & Response”
  Flow:

  1. Receive email alert/webhook
  2. Extract indicators (email, IP, URL)
  3. Enrich with EmailRep, IPQS, VirusTotal
  4. Score risk automatically
  5. If score > threshold → Slack + Jira alert
  6. Store summary in Google Sheet or SIEM
* ✅ Test every branch.
* ✅ Export your story (for portfolio or resume).
* ✅ Optional: Connect OpenAI or Claude API for automated analysis text (smart reports).

---

## 📘 BONUS — After Week:

* Apply for **Tines Community Badges** or join **Tines Builders Slack.**
* Recreate 2–3 templates from their [Library](https://www.tines.com/library).
* Share your final story on GitHub or LinkedIn as your **portfolio project**.
