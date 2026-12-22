# Architecture & Design Principles

This project follows the **Contract-First**, **Zero Target Leakage**, and **Lowest Rung That Works** architecture defined in the repository root:

- [`approach.md`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/approach.md) — Core 3-module split, hard architectural guardrails, zero-leakage rule, and serverless Azure design.
- [`architecture.md`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/architecture.md) — Mapping of all 12 agentic design patterns (`Structured Outputs`, `Workflow vs Agent`, `Typed Tools`, `Retry & Fallback`, `Loops`, `Memory`, `Guardrails`, `Checkpointing`, `Tracing & Evals`, `Latency & Cost`).
- [`README.md`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/README.md) — Local setup (`uv`), synthetic dataset generation, blind out-of-time evaluation, and Azure deployment notes.

## Lightweight Architecture Diagram

![UPI Fraud Detection and TypeSafe Jev Lightweight Architecture](images/architecture_lightweight.svg)

* **Fast Path First (Modules 1 & 2):** Every UPI payment is scored deterministically in sub-second time using past-only history, 7 policy rules (including live call/screen-share pressure), and LightGBM + SHAP—with zero AI cost on safe payments.
* **Flagged Investigation Only (Module 3):** Only **Review** or **Block** alerts trigger Safety Guardrails (masking OTPs, VPAs & PII), 5 consent-first & payment-flow clues (`UPI Remark / Reason`, `QR Poster vs. Payee ID`, `Live Pressure / SMS / Calls`, `Shared Chat / Complaint`, `Spend Shifts`) + TypeSafe Jev Evals, the Bounded Copilot Agent, and the RBI/SOP & Fact Verifier.
* **Human Sign-Off:** The Interactive Analyst Workbench presents grounded evidence and SOP links so a human analyst makes the final call (Confirm Block / File SAR or Release).

## Module & Deployment Mapping

| Layer | Local MVP | Azure Production | Source |
| :--- | :--- | :--- | :--- |
| **M1 Velocity Store** | SQLite (`data/velocity.db`) | Azure Cosmos DB (Free Tier) | [`src/ingestion/`](https://github.com/SkandaBR/Project-Fraud-Detection/tree/using-jev/src/ingestion) |
| **M2 Rules + LightGBM** | In-process Python | Azure Functions v2 (`POST /api/score`) | [`src/scoring/`](https://github.com/SkandaBR/Project-Fraud-Detection/tree/using-jev/src/scoring) |
| **M3 Copilot + Jev + SOPs** | Local BM25 + `SqliteSaver` + TypeSafe Jev | Azure AI Search (Free) + Foundry + Cosmos Checkpointer | [`src/copilot/`](https://github.com/SkandaBR/Project-Fraud-Detection/tree/using-jev/src/copilot) |
| **Analyst Workbench** | Streamlit Community Cloud / Local | Azure Container Apps / App Service | [`src/ui/app.py`](https://github.com/SkandaBR/Project-Fraud-Detection/blob/using-jev/src/ui/app.py) |
