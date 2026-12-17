# Live Demo Example: Simulated Transaction & Calibrated Jev Decision

This walkthrough captures an actual end-to-end run on the live **[UPI Fraud Analyst Workbench](https://project-fraud-detection-playfully-serious.streamlit.app/)**, showing how fast structured screening (**M1 + M2**) pairs with **TypeSafe Jev (System One)** calibrated semantic reasoning across unstructured intelligence—**without retraining LightGBM**.

---

## Why This Separation Is SOTA Architecture

> **Zero Retraining, Fast Checkout, Calibrated Reasoning:**  
> LightGBM never touches the 5 unstructured text feeds (Telegram, news, CDR, e-commerce, spend shifts), keeping real-time payment scoring fast and leakage-free. Once a transaction is flagged (`REVIEW` or `BLOCK`), **TypeSafe Jev** (`Noul`, `Score`, `Choice` in [`src/copilot/jev.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/copilot/jev.py)) handles calibrated cross-channel semantic reasoning on demand—without ever touching or retraining the tabular ML model.

![Live Case Vector Recap](images/live_demo_case_summary.svg)

> *Tip: Click any screenshot below (or its **Open full-size image to zoom** link) to open it in a full browser tab and zoom in.*

---

## Screen 1 — Real-Time Structured Screening (`M1* + M2*`)

A simulated **`₹45,000` `P2P`** transfer via **`Web`** at **`21:00` (`9 PM`)** (`HDFC → SBI`) is submitted for customer **`U004334`**:

[![Screen 1: Real-Time Screening M1 and M2](images/live_demo_screen1_screening.jpg)](https://raw.githubusercontent.com/wiki/SkandaBR/Project-Fraud-Detection/images/live_demo_screen1_screening.jpg)  
<sub>[🔍 Open full-size Screen 1 image to zoom](https://raw.githubusercontent.com/wiki/SkandaBR/Project-Fraud-Detection/images/live_demo_screen1_screening.jpg)</sub>

| Signal | Observed Value | What It Means |
| :--- | :--- | :--- |
| **Point-in-Time Velocity (`M1`)** | `1h = 0`, `24h = 0`, `Z-score = 19.7841` | Amount is nearly **20 standard deviations** above `U004334`'s historical baseline |
| **Policy Rules (`M2`)** | `R002_EXTREME_OUTLIER` (`BLOCK`), `R005_AMOUNT_ANOMALY` (`REVIEW`), `R006_HIGH_VALUE_WEB` (`REVIEW`) | Immediately blocked (`CASE-TXN9997502384`) and routed into Jev's ambit |
| **LightGBM + TreeSHAP (`M2`)** | `Score = 0.01413` (`validated`); top drivers: `Web` (`+2.0393`), `Other` (`+1.593`), `amt_zscore_entity` (`+0.6412`) | Shows why **Rules + ML together** catch extreme single-event outliers even when short-term velocity is `0` |

---

## Screen 2 — 5 Unstructured Context Feeds Pulled (`get_unstructured_intel`)

Because `CASE-TXN9997502384` landed inside Jev's ambit, the workbench exposes the **5 cross-channel unstructured feeds** (here tested with **`Suspicious Escalation (Mule Handler + Gift Cards)`**) and lets the analyst save & trigger **Copilot + Jev**:

[![Screen 2: Unstructured Context and Real-Life Event Input](images/live_demo_screen2_unstructured.jpg)](https://raw.githubusercontent.com/wiki/SkandaBR/Project-Fraud-Detection/images/live_demo_screen2_unstructured.jpg)  
<sub>[🔍 Open full-size Screen 2 image to zoom](https://raw.githubusercontent.com/wiki/SkandaBR/Project-Fraud-Detection/images/live_demo_screen2_unstructured.jpg)</sub>

- **1. Social Media Nexus:** Follows 3 public Telegram channels (`FastP2P Commission Hub`, `UPI Rent Desk`) and shares Instagram/X connections with suspended mule handler `@vikram_fx9`.
- **2. Adverse Media / News:** Nov 2024 local cyber-cell bulletin naming an associated syndicate recruiter in a fake task-commission / mule-account rental investigation.
- **3. Call Registry (CDR):** `6` incoming VoIP/virtual-number calls (`42–110s`) from cluster `CDR-H77` within 20 minutes before rapid outbound P2P transfers (same caller contacted `4` other flagged VPAs).
- **4. Recent E-Commerce Purchases:** `INR 18,500` in digital gift vouchers and `2` unlocked dual-SIM routers shipped to an out-of-state locker (`Noida`) within 48 hours.
- **5. Expenditure Shifts:** 7-day outbound spend jumped `11.4×` vs. 90-day baseline (`INR 620/txn` groceries → `INR 28,000+` rapid P2P & voucher purchases) with no matching income credit.

---

## Screen 3 — Calibrated TypeSafe Jev Assessment & Grounded SAR Outcome

Clicking **`Save Real-Life Event & Run Copilot + Jev`** runs the bounded LangGraph workflow (`mode=template`, `verifier passed`, `tool calls 6`):

[![Screen 3: TypeSafe Jev Assessment and Grounded Outcome](images/live_demo_screen3_jev_outcome.jpg)](https://raw.githubusercontent.com/wiki/SkandaBR/Project-Fraud-Detection/images/live_demo_screen3_jev_outcome.jpg)  
<sub>[🔍 Open full-size Screen 3 image to zoom](https://raw.githubusercontent.com/wiki/SkandaBR/Project-Fraud-Detection/images/live_demo_screen3_jev_outcome.jpg)</sub>

### Top Panel — How Jev Connected the Dots (`Noul` + `Score` + `Choice`)
- **Per-Feed Risk Probabilities (`Noul`):** `Social Nexus: 98%`, `Adverse Media: 92%`, `Call Registry: 95%`, `E-Commerce: 98%`, `Spend Shift: 97%`.
- **Overall Nexus Severity (`Score`):** **`4.00 / 4.0`**.
- **Primary Nexus Driver (`Choice`):** **`call_registry`** (`56% conf`).
- **Calibrated Case Classification (`classify_case`):**
  - `Typology`: **`high_value_anomaly`** (`68% conf`)
  - `Action`: **`CONFIRM_BLOCK`** (`83% conf`)
  - `Confidence`: **`high`**
  - `SAR Need`: **`Yes`** (**`p=0.98`**)

### Bottom Panel — Grounded Outcome & SOP Citations
- Produces a fact-checked **`CONFIRM_BLOCK`** investigation summary citing `get_transaction`, `get_risk_score`, `get_velocity_features`, `get_unstructured_intel`, and matched bank SOP sections (`high-value-and-limits#amount-anomaly-review` and `high-value-and-limits#recommended-outcomes`), ready for immediate human compliance SAR sign-off (`L5`).

---

## Try Next: Late-Night Simulation & Contrast Test
1. **Late-Night Simulation:** Set `Hour` to `2` (`02:00 AM`) and `Amount` to `28,000` (`Android` / `Web`) to trigger `R004_NIGHT_HIGH_VALUE` (`REVIEW`) and inspect Jev's calibrated classification.
2. **Real-Life Event Contrast (`REVIEW` case):** On a `REVIEW` case, toggle **`Edit / Inject Real-Life Event`** ON, pick **`Family Wedding (Bonus + Catering + Namesake Trap)`**, and watch Jev recalibrate severity down and update its recommended action.
