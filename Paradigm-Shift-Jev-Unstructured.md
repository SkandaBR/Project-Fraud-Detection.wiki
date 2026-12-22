# Paradigm Shift: Unstructured Cross-Channel Intelligence & TypeSafe Jev

A code-reviewer walkthrough and architectural illustration of how unstructured OSINT and behavioral feeds connect with **TypeSafe Jev (System One)** to expose multi-channel fraud nexuses beyond tabular UPI scoring.

---

## 1. Illustration — End-to-End Dot-Connecting Flow

![End-to-End Paradigm Shift Flowchart](images/paradigm_shift_flow.svg)

---

## 2. Ten-Point Code Review Summary

1. **Contract-First Schema Extension ([`contracts/schemas.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/contracts/schemas.py)):** Added `"get_unstructured_intel"` to the closed `Literal` union on `Evidence.source_tool` and added the backwards-compatible optional field `jev_nexus: Optional[dict] = None` to `InvestigateResponse` so verifier checks and UI serialization stay strongly typed.
2. **Centralized Dossier Store Configuration ([`src/common/config.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/common/config.py)):** Added `INTEL_PATH` (`UNSTRUCTURED_INTEL_PATH`, defaulting to `data/unstructured_intel.json`) to decouple dossier storage location from code and allow clean test/deployment overrides.
3. **Synthetic Consent-First & Payment-Flow Generator ([`scripts/generate_unstructured_intel.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/scripts/generate_unstructured_intel.py)):** Replaced passive background social scraping with 5 realistic consent-first & payment-flow signals: `upi_remark_and_reason` (UPI remark + `"Why are you paying?"` on flagged payments), `qr_payee_mismatch` (QR poster label vs. actual payee VPA), `call_registry` (live call/screen-share/remote-app pressure + pre-payment fake KYC/OTP SMS), `shared_chat_complaint` (user-shared WhatsApp/Telegram screenshot or complaint text), and `expenditure_shifts`, while keeping ~15% benign life-event traps (`benign_namesake_and_wedding`, `benign_trader_or_travel`); generated `906` dossiers covering `43` open-case entities into [`data/unstructured_intel.json`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/data/unstructured_intel.json).
4. **Mtime-Invalidated, Label-Free Intel Store ([`src/copilot/intel_store.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/copilot/intel_store.py)):** Implemented `get_intel()` and `intel_stats()` with file `st_mtime` cache invalidation (so UI regenerations take effect immediately without restart) and strict projection to `INTEL_FIELDS` so internal `dossier_profile` labels never leak to tools or models.
5. **6th Read-Only, Case-Scoped Tool with L1/L4 Controls ([`src/copilot/tools.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/copilot/tools.py), [`src/copilot/guardrails.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/copilot/guardrails.py)):** Added `get_unstructured_intel(transaction_id)` to `TOOLS`, enforcing `CASE_CONTEXT` isolation via `_scoped()`, scanning unstructured text for indirect prompt injections via `detect_injection()`, and scrubbing `[OTP]`, `[VPA]`, `[EMAIL]`, `[PHONE]`, `[PAN]`, and `[ACCOUNT/CARD]` via `mask_pii()`.
6. **Multi-Primitive System One Nexus Engine & `R007_LIVE_PRESSURE` ([`src/copilot/jev.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/copilot/jev.py), [`src/scoring/rules_engine.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/scoring/rules_engine.py)):** Kept deterministic live-pressure triggers (`ongoing_call`, `screen_sharing_active`, `remote_access_app_new`) in M2 via `R007_LIVE_PRESSURE`, while `analyze_unstructured_nexus()` runs 5 `Noul` classifiers (`payment_story_mismatch`, `qr_payee_mismatch_risk`, `call_sms_pressure_nexus`, `shared_chat_complaint_risk`, `expenditure_shift_unexplained`), a `0–4` `Score` (`nexus_severity_score`), and a `Choice` (`primary_nexus_driver`) in a single masked `client.system_one()` call.
7. **LangGraph & Prompt Integration Without Test Overhead ([`src/copilot/agent.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/copilot/agent.py), [`src/copilot/prompts/system.md`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/copilot/prompts/system.md)):** Added `"get_unstructured_intel"` to `CORE_TOOLS`, `jev_nexus` to `CaseState`/`_response()`, and gated `analyze_unstructured_nexus()` on `ev.unstructured_intel.get("available")` so entities without dossiers incur zero extra System One calls while active dossiers feed advisory nexus priors into the senior LLM report prompt.
8. **Deterministic Template Fallback & Verifier Grounding ([`src/copilot/template.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/copilot/template.py), [`src/copilot/verifier.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/copilot/verifier.py)):** Added `RunEvidence.unstructured_intel` and updated `build_report(..., jev_nexus=...)` to emit a grounded `get_unstructured_intel` `Evidence` item and nexus summary note without introducing ungrounded numbers `>= 100` that would trip verifier check `V3`.
9. **Simulator-Only Workbench & Combined `AGAINST` `OR` `FOR` Demo Mode ([`src/ui/app.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/ui/app.py), [`knowledgebase/Demo autopopulation texts.md`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/knowledgebase/Demo%20autopopulation%20texts.md)):** Streamlined the workbench to **Simulate New Transaction** (suppressing `"Flagged Case Queue"` as dead code), added 9 realistic presets across `M2` (`R001`–`R007`) with `Merchant Category`, `Network`, `Sender/Receiver Bank`, `Sender State`, `Customer Profile`, and live pressure flags, and defaulted **Outside Clues** to `Edit: Combined (AGAINST / FOR)` parsed from `Demo autopopulation texts.md` so presenters can retain either side live before submitting to Jev.
10. **Expanded Test Coverage & Verification ([`tests/test_guardrails.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/tests/test_guardrails.py), [`tests/test_jev.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/tests/test_jev.py), [`tests/test_rules_and_scorer.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/tests/test_rules_and_scorer.py)):** Verified `[OTP]` + VPA masking, `R007_LIVE_PRESSURE` routing, knowledgebase parser, and consent-first Jev `Noul`/`Score`/`Choice` assertions; `64 passed in 19.15s` (`pytest`).

---

## 3. Illustration — Runtime Investigation & Guardrail Sequence

![Runtime Investigation and Guardrail Sequence](images/jev_nexus_sequence.svg)

---

## 4. Illustration — Contextual Reasoning vs. Hard-Negative Traps

Why Jev evaluates explicit `true`/`false` criteria instead of naive keyword rules:

![Contextual Reasoning vs Hard-Negative Traps](images/hard_negative_filtering.svg)

---

## 5. Verification Snapshot

| Check | Command | Observed Result |
| :--- | :--- | :--- |
| **Intel Generation** | `.\.venv\Scripts\python.exe -m scripts.generate_unstructured_intel` | `906` dossiers (`43` open-case entities covered) written to `data/unstructured_intel.json` |
| **Unit & Guardrail Suite** | `.\.venv\Scripts\pytest.exe` | `64 passed in 19.15s` (incl. `R007_LIVE_PRESSURE`, `[OTP]` masking & consent-first Jev tests) |
| **Golden Scenario Evals** | `.\.venv\Scripts\python.exe -m tests.evals.run_evals` | `7/7` answer, `7/7` working (`template` mode; judge skipped with `LLM_PROVIDER=none`) |
| **Live Jev API Smoke Test** | `jev.analyze_unstructured_nexus(NEXUS_PRESETS["Mule Syndicate + Handler Call + Gift Cards"])` | `typesafe/jev-1.14-20261014` -> `nexus_severity_score=3.99/4` (`0.99` conf), `primary_driver='call_registry'` |
