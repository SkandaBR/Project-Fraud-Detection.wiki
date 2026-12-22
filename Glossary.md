# Quick Glossary

Super-short, plain-English cheat sheet for every term in the app.

## Modules (`M1`, `M2`, `M3`)
- **`M1` (Memory):** Tracks past payments (`1h`, `24h`, `prior txns`, `24h spend`, `Z-score`) using **only earlier payments** (zero future peeking). [`velocity_store.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/ingestion/velocity_store.py)
- **`M2` (Bouncer):** Runs 7 hard rules + LightGBM ML model (`19` structured inputs) to say `APPROVE`, `REVIEW`, or `BLOCK`. [`scorer.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/scoring/scorer.py)
- **`M3` (Detective + UI):** Wakes up **only** for `REVIEW` or `BLOCK` cases, calls **Jev**, checks the bank rulebook, and drafts a report for a human. [`agent.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/copilot/agent.py)

## Decisions & Cutoffs
- **`APPROVE`:** Safe payment clears right away (ML score `< 0.1014`, no rule hits; **skips Jev**).
- **`REVIEW`:** Held for M3 + Jev check (ML score `>= 0.1014` = top `1%` alert budget, or `REVIEW` rule hit, or model failsafe).
- **`BLOCK`:** Stopped right away (`BLOCK` rule hit, or `validated` ML score `>= 0.8596` = top `0.1%`).
- **`MIN_LIFT = 2.0` (`validated`):** Model must beat random guessing by at least `2x` before it is allowed to `BLOCK` on its own.

## The 7 Bank Rules ([`rules_engine.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/scoring/rules_engine.py))
- **`R001_LIMIT_BREACH` (`BLOCK`):** Payment `> ₹1,00,000`.
- **`R002_EXTREME_OUTLIER` (`BLOCK`):** `>= ₹20,000` and `Z-score >= 8`.
- **`R003_VELOCITY_BURST` (`REVIEW`):** `>= 3` payments in the last hour.
- **`R004_NIGHT_HIGH_VALUE` (`REVIEW`):** `>= ₹20,000` between `00:00` and `04:59 AM`.
- **`R005_AMOUNT_ANOMALY` (`REVIEW`):** `>= ₹10,000` and `Z-score >= 4`.
- **`R006_HIGH_VALUE_WEB` (`REVIEW`):** `>= ₹25,000` from a `Web` browser.
- **`R007_LIVE_PRESSURE` (`REVIEW`):** Active screen sharing, new remote-access app, or `>= ₹5,000` on an ongoing call.

## Z-Score Formula (`amt_zscore_entity`)
- **`Z-score = (This Payment - Past Avg) / Past Spread`** (computed strictly from earlier payments; `0.0` if `< 5` priors).
- *Note:* `M1` is the whole 5-stat memory box; `Z-score` is just one stat inside `M1`.

## TypeSafe Jev & Clues ([`jev.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/copilot/jev.py))
- **`Jev` / `System One`:** Fast AI that scores consent-first & payment-flow clues (UPI remark/reason, QR vs payee ID, SMS/call pressure, shared chat/complaint, spend shifts) with calibrated odds.
- **`Noul`:** Gives a `0%–100%` yes/no probability (used for trick-prompt checks `>= 0.75`, SAR need, and each of the 5 clues).
- **`Choice`:** Picks one label (fraud type, next action, main clue) with probabilities that add up to `100%`.
- **`Score` (`0–4`):** Overall unstructured danger score (`0` = harmless life event, `4` = multi-clue fraud ring).
- **Wedding / Namesake Trap:** Fake benign story (family wedding + wrong person in old news) to prove Jev checks context instead of guessing.

## Safety Locks & Short Terms
- **`L1`–`L5` Locks:** `L1` drops trick prompts (`>= 0.75`), `L2` locks tools to 1 case, `L3` caps speed/steps, `L4` hides private info & keeps `BLOCK` from becoming `RELEASE`, `L5` requires a human to file a SAR.
- **`V1`–`V6` Verifier:** Double-checks every number (`>= 100`) and rulebook citation came from real tool results.
- **`P2P / P2M`:** Person-to-person vs. person-to-merchant UPI payment.
- **`SHAP` / `AUC-PR` / `ROC-AUC`:** Top 3 ML reasons behind a score, plus ML accuracy metrics.
- **`CDR` / `SOP` / `SAR (STR)`:** Call log / bank rulebook / official suspicious-activity report.
