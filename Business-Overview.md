# Business Overview: Connecting Unstructured Intelligence with Jev AI

A non-technical walkthrough for fraud operations, compliance, and leadership teams explaining how traditional UPI transaction screening now connects with **unstructured customer intelligence** and **Jev AI**—without skipping a single step in the end-to-end process.

---

## 1. End-to-End Business Flow (Mobile-Friendly Vertical View)

Every block from real-time payment screening to human SAR sign-off is shown top-to-bottom below for easy mobile viewing or snipping:

![End-to-End Business Workflow](images/business_vertical_flow.svg)

---

## 2. What Changed: Why Unstructured Intelligence Matters

Traditional payment monitoring only sees numbers and categories inside a single UPI payment. This enhancement connects **five real-world intelligence feeds** so hidden fraud rings stand out while legitimate customers avoid false blocks:

| Intelligence Feed | What It Captures | Business Value |
| :--- | :--- | :--- |
| **1. UPI Remark & Payment Reason** | UPI remarks (`"refund"`, `"customs charge"`, `"job fee"`) plus the `"Why are you paying?"` answer (triggered **only** on flagged alerts) | Catches scripted scam pretexts while letting weddings or hospital bills pass |
| **2. QR Poster vs. Payee ID** | Text shown on a scanned QR poster (`"Electricity Board"`) compared against the actual underlying UPI handle | Spots impersonated merchant QRs hiding personal accounts |
| **3. Live Pressure, SMS & Calls** | Active call, screen-sharing, or remote-access app signals plus pre-payment fake KYC/OTP SMS or long unknown calls | Exposes scammers coaching victims live during checkout |
| **4. Shared Chat / Complaint Upload** | User-consented WhatsApp/Telegram screenshot or complaint note (replacing unrealistic silent social spying; OTPs auto-masked) | Clean legal consent, stronger evidence, and SAR training data |
| **5. Sudden Spending Changes** | Abrupt jumps in spending scale/timing vs. normal customer profile | Separates fraud spikes from bonuses or seasonal events |

---

## 3. How Jev AI Supports Compliance Teams (Without Taking Over Decisions)

Jev plays three focused roles inside the investigation process—while **never** overriding bank policy rules or human authority:

| Step | Jev's Role | Business Safeguard |
| :--- | :--- | :--- |
| **Safety Screening** | Screens optional analyst notes for instructions trying to bypass fraud controls or force an approval | Protects policy integrity before any investigation begins |
| **Cross-Channel Scoring** | Evaluates all 5 unstructured feeds (`0–100%` per feed), assigns an overall **Nexus Severity (`0–4`)**, and names the **Primary Risk Driver** | Surfaces hidden multi-channel patterns in seconds |
| **Case Classification** | Suggests the fraud pattern (e.g., Account Takeover, Mule Activity, Scam), confidence level, and likelihood a **SAR** is needed | Blocked payments can never be auto-released; a **human analyst** always signs off |

---

## 4. Real Fraud vs. False-Positive Traps (Mobile-Friendly View)

Instead of flagging keywords blindly, Jev evaluates context across all five signals together:

![How Jev Separates Real Fraud from Noise](images/business_vertical_filtering.svg)

---

## 5. How to Demonstrate This Live in the Workbench

| Step | What to Show Stakeholders |
| :--- | :--- |
| **Step 1 — Pick a Realistic Scenario** | Use **Simulate New Transaction** (sole active flow) to pick a scenario—such as *Electricity Bill Fake QR + Ongoing Call*, *Customs Screen Share*, *Sister's Wedding Caterer*, or *Morning Grocery (`APPROVE`)*—with realistic bank, category, device, network, and live-pressure flags |
| **Step 2 — Watch Fast Screening (`M1 + M2`)** | Safe payments clear immediately with zero AI delay; `REVIEW` / `BLOCK` alerts unlock Jev's **5 Consent & Flow Clues** |
| **Step 3 — Compare `AGAINST` vs. `FOR` Fraud Live** | In **Edit: Combined (AGAINST / FOR)** mode (loaded from `knowledgebase/Demo autopopulation texts.md`), keep either the **AGAINST FRAUD** or **FOR FRAUD** side in each box, delete the other + `OR`, and click **Save Story & Run Jev Check** to show Jev flip severity and action |
| **Step 4 — Human Sign-Off** | Review the grounded summary, bank SOP citations, and draft SAR, then record the final compliance decision (`L5`) |
