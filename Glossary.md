# Glossary & Key Terms

Plain-language guide to every module, threshold, AI primitive, guardrail, and banking acronym used across the **UPI Fraud Detection & TypeSafe Jev** workbench.

---

## 1. Core Modules (`M1`, `M2`, `M3`)

| Term | Meaning | Plain-English Role | Code Reference |
| :--- | :--- | :--- | :--- |
| **`M1`** | **Module 1** — Ingestion & Velocity Store | Tracks each customer's past activity (`1h` / `24h` count, `24h` total spend, spending z-score) strictly before the current payment (**zero future leakage**). | [`src/ingestion/velocity_store.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/ingestion/velocity_store.py) |
| **`M2`** | **Module 2** — Policy Rules + LightGBM Scorer | Evaluates 6 hard bank rules (`R001`–`R006`) + LightGBM ML model (`19` structured features) to route payments into `APPROVE`, `REVIEW`, or `BLOCK`. | [`src/scoring/scorer.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/scoring/scorer.py) |
| **`M3`** | **Module 3** — Investigator Copilot, Jev & UI | Runs **only** on flagged `REVIEW` / `BLOCK` cases to gather evidence, score unstructured clues via Jev, cite bank SOPs, and draft SARs for human review. | [`src/copilot/agent.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/copilot/agent.py) |

---

## 2. Decisions, Cutoffs & Who Sets Thresholds

| Term | Meaning | Rationale & Ownership |
| :--- | :--- | :--- |
| **`APPROVE`** | Payment clears immediately; **skips Jev completely** | Decided by `decide()` in [`scorer.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/scoring/scorer.py#L66-L89) only when zero `BLOCK` rules fire, the ML model is healthy, the ML score is `< 0.1014`, and zero `REVIEW` rules fire. |
| **`REVIEW`** | Payment held/queued for M3 + Jev investigation | Triggered by `REVIEW` rules (`R003`–`R006`), ML score `>= 0.1014`, or model `FAILSAFE` (never fails open). |
| **`BLOCK`** | High-confidence risk stop (still enters M3 for explanation/SAR) | Triggered by hard rules (`R001`, `R002`) or a `validated` ML model score `>= 0.8596`. |
| **Alert Budget (`0.1014` & `0.8596`)** | `REVIEW_PERCENTILE = 99.0` (top 1%) and `BLOCK_PERCENTILE = 99.9` (top 0.1%) | **In real enterprises:** set jointly by a Fraud Risk & Compliance committee (Ops capacity vs. fraud loss vs. false blocks). **In our code:** [`train.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/scoring/train.py#L29-L31) picks the cutoff automatically from validation percentiles (`0.1014` / `0.8596` in [`model_meta.json`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/scoring/artifacts/model_meta.json)) so ops teams get a predictable ~1% review queue. |
| **`MIN_LIFT = 2.0` (`validated`)** | Model quality gate | LightGBM must beat random guessing (`AUC-PR >= 2.0 × base_rate`) to earn `"validated"` status; a `below_baseline` model can route to `REVIEW` but can **never** `BLOCK`. |

### Illustrative Example: How `0.1014` Was Calculated

- **Validation rows:** [`train.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/scoring/train.py#L68-L92) holds out the newest 20% of data (`n_valid = 64,277` transactions in [`model_meta.json`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/scoring/artifacts/model_meta.json)).
- **Score & sort:** LightGBM predicts a fraud score (`0.0` to `1.0`) for all `64,277` rows and sorts them lowest to highest.
- **Pick the 99th percentile (`REVIEW_PERCENTILE = 99.0`):** `np.percentile(p, 99.0)` reads the score at position `0.99 × (64,277 - 1) ≈ 63,633`, leaving only the **top 1% (~643 transactions)** at or above it.
- **Exact cutoff value:** That 99th-percentile score is **`0.10144076989644923`** (`0.1014`) — catching `55.6%` of all fraud (`recall_at_review`) at `21.8%` precision (`precision_at_review`).
- **Mini 100-row picture:** Sort 100 payments from `0.001` to `0.95` → `99` sit below `0.1014` (`APPROVE`), and the **1 riskiest** (`>= 0.1014`) goes to `REVIEW`.
- **Important caveat (not all fraud is in the top 1%):** Here `base_rate` is `0.39%` (`~252` frauds in `64,277`), and the top `1%` (`~643` flagged) catches `55.6%` (`~140` frauds)—meaning `44.4%` (`~112` frauds) sit *below* `0.1014`! A `1%` alert budget is a **workload trade-off**, not an assumption that fraud is always under `1%`; if fraud spikes above `1%`, banks must lower the percentile or rely on hard rules (`R001`–`R006`).

---

## 3. Policy Rules (`R001`–`R006`)

Deterministic rules in [`rules_engine.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/scoring/rules_engine.py) checked **before** the LightGBM model.

| Rule ID | Severity | Exact Condition | Concise Example |
| :--- | :--- | :--- | :--- |
| **`R001_LIMIT_BREACH`** | `BLOCK` | `amount_inr > 100,000` | Trying to send `₹1,50,000` in one UPI payment (crosses the ₹1L per-txn cap). |
| **`R002_EXTREME_OUTLIER`** | `BLOCK` | `amount_inr >= 20,000` **and** `amt_zscore_entity* >= 8` | A user who normally spends `₹500` suddenly tries `₹45,000` (`Z = 19.78`). |
| **`R003_VELOCITY_BURST`** | `REVIEW` | `txn_count_1h >= 3` | Already made 3 payments in the last hour and starts a 4th rapid transfer. |
| **`R004_NIGHT_HIGH_VALUE`** | `REVIEW` | `amount_inr >= 20,000` **and** `hour_of_day <= 4` | Sending `₹28,000` at `03:00 AM` (between midnight and `04:59 AM`). |
| **`R005_AMOUNT_ANOMALY`** | `REVIEW` | `amount_inr >= 10,000` **and** `amt_zscore_entity* >= 4` | A user whose average is `₹1,000` suddenly sends `₹12,000` (`4+` std-devs). |
| **`R006_HIGH_VALUE_WEB`** | `REVIEW` | `amount_inr >= 25,000` **and** `device_type == "Web"` | Sending `₹45,000` from a browser instead of a mobile UPI app. |

> **\* How `amt_zscore_entity` is calculated ([`velocity_store.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/ingestion/velocity_store.py#L31-L67)):**  
> - **Formula:** `(current_amount - prior_mean) / prior_std`, using **only** strictly earlier transactions (`ts < current_ts`) for that customer/entity (`0.0` if `prior_count < 5` or `std <= 1e-9`).  
> - **Live example (`U004334`):** Across `34` prior payments (`₹45`–`₹9,260`), `mean = ₹1,194.35` and `std = ₹2,214.18`; a `₹45,000` transfer gives `(45,000 - 1,194.35) / 2,214.18 = 19.7841` → trips both `R005` (`>= 4`) and `R002` (`>= 8`) (also shown live in the sidebar's **Chosen Sender Baseline**).

---

## 4. TypeSafe Jev & Unstructured Intelligence

| Term | Meaning | Plain-English Role |
| :--- | :--- | :--- |
| **`Jev` / `System One`** | TypeSafe fast calibrated reasoning engine | Produces calibrated probabilities and classifications in [`src/copilot/jev.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/copilot/jev.py) without free-text hallucination. |
| **`Noul`** | Binary probability (`0.0` to `1.0`) | Scores yes/no questions—used for L1 prompt-injection detection (`>= 0.75`), SAR need, and each of the 5 unstructured feeds. |
| **`Choice`** | Single calibrated category over a fixed list | Picks the fraud `typology`, `recommended_action`, `confidence`, and `primary_nexus_driver` with per-option probabilities summing to `1.0`. |
| **`Score`** | Expected ordinal score (`0.0` to `4.0`) | Grades overall cross-channel `nexus_severity_score` across a 5-level rubric (`0` = benign/explained, `4` = severe multi-feed syndicate). |
| **`JEV_INJECTION_THRESHOLD = 0.75`** | L1 safety cutoff for analyst questions | Only checks whether the **analyst's question** tries to trick/override the AI (e.g., `Semantic bypass` scores `0.99 >= 0.75` and is dropped); normal questions (`< 0.75`) pass through. Never blocks Jev from investigating the payment itself. |
| **Hard-Negative Trap ("Wedding / Namesake")** | Benign lookalike test dossier | Simulates an honest customer spending `4.5×` more for a family wedding (plus an unrelated namesake in old news) so we can verify Jev looks at full context instead of flagging keywords blindly. |

---

## 5. Guardrails (`L1–L5`) & Verifier (`V1–V6`)

| Code | Name | What It Enforces |
| :--- | :--- | :--- |
| **`L1`** | Input Guardrail | Regex + Jev `Noul` block prompt-injection / override instructions in analyst questions and tag suspicious text inside data ([`guardrails.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/copilot/guardrails.py)). |
| **`L2`** | Least Privilege | Copilot has 6 read-only tools strictly locked to the active case's `transaction_id` ([`tools.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/copilot/tools.py)). |
| **`L3`** | Rate & Step Budgets | Max `10` investigations/min per analyst, `8` tool calls per run, and `2` verifier retries. |
| **`L4`** | Output Guardrail | Masks PII (`VPA`, email, phone, PAN, card/account) and **forbids changing a `BLOCK` decision to `RELEASE`**. |
| **`L5`** | Human-in-the-Loop | Only a human compliance analyst can approve or reject a SAR filing ([`case_store.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/copilot/case_store.py)). |
| **`V1–V6`** | Deterministic Verifier | Checks cited tools ran (`V1`), SOP `chunk_id`s are real (`V2`), numbers `>= 100` match tool outputs (`V3`), risk score ran (`V4`), `BLOCK != RELEASE` (`V5`), and SAR amount equals txn amount (`V6`) ([`verifier.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/copilot/verifier.py)). |

---

## 6. Banking & ML Terms

| Term | Meaning |
| :--- | :--- |
| **`P2P` / `P2M`** | **Person-to-Person** transfer vs. **Person-to-Merchant** payment over UPI. |
| **`Z-score`** | How many standard deviations above or below a customer's normal transaction amount the current payment is (`0.0` if `< 5` prior transactions). |
| **`SHAP` (`TreeSHAP`)** | Feature-attribution method showing the top 3 inputs pushing LightGBM's risk score upward. |
| **`AUC-PR` / `ROC-AUC`** | Precision-Recall area (best for rare-fraud data) and Receiver Operating Characteristic area. |
| **`CDR`** | **Call Detail Record** — telecom call log summary showing call timing and shared caller clusters. |
| **`SOP`** | **Standard Operating Procedure** — bank Fraud/AML policy chunks indexed for retrieval and citation. |
| **`SAR` / `STR`** | **Suspicious Activity Report / Suspicious Transaction Report** — formal regulatory filing approved by a human analyst (`L5`). |
