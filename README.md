<div align="center">

# Hirujan Rangaraj

**Data science & ML engineering — clinical trials, finance, and healthcare**

I build end-to-end analytics systems: reproducible pipelines, leakage-safe models,
explainable outputs, and the interfaces that make them usable.

[Repositories](https://github.com/Hirujan-R?tab=repositories) ·
[CRAN](https://cran.r-project.org/package=trialdiff) ·
[R-universe](https://hirujan-r.r-universe.dev)

[![trialdiff on CRAN](https://www.r-pkg.org/badges/version/trialdiff)](https://CRAN.R-project.org/package=trialdiff)

</div>

---

## Featured projects

### [trialdiff](https://github.com/Hirujan-R/trialdiff) · R package on CRAN

Clinical-trial **data-cut change detection and downstream impact assessment**.
`trialdiff` answers the question that follows *"these two cuts differ"*: what
changed, what does it mean clinically, and which outputs are affected?

Deterministic by design — no ML, no statistical impact claims:

`compare_cut()` → `classify_changes()` → `trace_dependencies()` → `assess_impact()` → `report_diff()`

[CRAN](https://cran.r-project.org/package=trialdiff) ·
[Docs](https://hirujan-r.github.io/trialdiff/) ·
[Source](https://github.com/Hirujan-R/trialdiff)

### [Financial Forecasting Platform](https://github.com/Hirujan-R/financial-forecasting-platform) · MLOps

Predicts whether an equity is entering a **volatility expansion or contraction**
regime — from experimentation to a deployed dashboard.

`Kedro` · `DVC` · `MLflow` · `FastAPI` · `Streamlit` · `AWS ECS Fargate` · `RDS` · `S3`

### [Customer Lifetime Value & Churn Engine](https://github.com/Hirujan-R/Customer-Lifetime-Value-and-Churn-Analysis) · Decision science

Value-weighted retention on UCI Online Retail II: calibrated churn, supervised
CLV, and prioritisation by **expected revenue at risk = P(churn) × CLV**.
At a top-100 budget, it captures **24.9× more revenue at risk** than a recency rule.

`Kedro` · `LightGBM` · `SHAP` · `lifelines` · `Streamlit`

### [Financial Crime AI](https://github.com/Hirujan-R/financial-crime-ai) · Applied AI

AML/fraud investigation platform: transaction anomaly models, graph features,
risk scoring, a ranked case queue, and a **RAG-based investigator agent** that
explains flags and recommends next actions.

`Kedro` · `XGBoost` · `Isolation Forest` · `RAG` · `Streamlit`

---

## More projects

| Project | What it does | Stack |
| --- | --- | --- |
| **[CreditRiskAPI](https://github.com/Hirujan-R/CreditRiskAPI)** | Interpretable HELOC default model with a cost-optimised threshold; test ROC-AUC 0.793 | Python · FastAPI · SHAP · Streamlit |
| **[Brain Tumor CNN Classification](https://github.com/Hirujan-R/Brain-Tumor-CNN-Classification)** | CNN fine-tuning vs. transfer learning + SVM on MRI scans, with Grad-CAM | PyTorch · MLflow · DVC · S3 |
| **[CLIP Zero-Shot Chest X-rays](https://github.com/Hirujan-R/CLIP-zero-shot-concept-extraction-on-chest-X-rays)** | BiomedCLIP concept extraction evaluated against CheXpert labels | PyTorch · Transformers · Kedro · Gradio |
| **[Bayesian DILI Prediction](https://github.com/Hirujan-R/bayesian-lidi-prediction)** | Code-faithful reproduction of Bayesian POLR and BNN toxicity models | PyMC · ArviZ |
| **[PayGuard](https://github.com/Hirujan-R/PayGuard)** | Fraud-aware payment gateway: idempotency, ledger, circuit breakers, dead-letter queue | Java · Spring Boot · PostgreSQL · Docker |
| **[Password Manager](https://github.com/Hirujan-R/Password-Manager)** | Full-stack vault using AWS KMS envelope encryption and CSRF-protected sessions | React · Express · PostgreSQL · AWS KMS |
| **[Recall](https://github.com/Hirujan-R/AI-Flashcard-Generator)** | Turns documents into importable Anki decks entirely in the browser | Next.js · DeepSeek · SQLite WASM |

---

## Open source contributions

- **[pyrefly #5421](https://github.com/meta/pyrefly/pull/5421)** *(accepted, landed in `main`)* —
  Implemented numpydoc `Parameters` / `Other Parameters` parsing **in Rust** for
  hover and signature help, including multiple parameter names, `*args` /
  `**kwargs`, defaults, and multi-line descriptions. Reviewed and landed through
  Meta's Phabricator workflow
  ([landed commit](https://github.com/meta/pyrefly/commit/4e8e31ac7af11417c839042db9c4e684548b5b43)).
- **[kedro-viz #2771](https://github.com/kedro-org/kedro-viz/pull/2771)** *(merged)* —
  Extended dataset stats to dictionaries of DataFrames, covering
  `PartitionedDataset`, `IncrementalDataset`, and multi-sheet Excel datasets.
  Backend, frontend, and regression tests.
- **[Pact OS #690](https://github.com/TheVicky1/Pact_OS/pull/690)** *(merged)* —
  Social-jetlag and sleep-debt circadian phase-delay calculator, with 23 unit tests.
- **TrialFlow AI** *(private collaboration)* —
  Added a GitHub Actions CI workflow and ingestion/embedding test coverage.

Maintainer of **[trialdiff](https://cran.r-project.org/package=trialdiff)** on CRAN
and the **[Hirujan-R R-universe](https://hirujan-r.r-universe.dev)** registry.

---

## Toolbox

**Languages** — Python · R · TypeScript · Java · Rust · SQL

**ML & statistics** — PyTorch · scikit-learn · PyMC · LightGBM · XGBoost · SHAP · lifelines

**Data & MLOps** — Kedro · MLflow · DVC · Docker · GitHub Actions · AWS (ECS, RDS, S3, KMS)

**Applications** — FastAPI · Streamlit · Next.js · PostgreSQL

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Hirujan-R&show_icons=true&hide_rank=true&hide=stars&theme=github_dark&bg_color=00000000&hide_border=true" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=Hirujan-R&show_icons=true&hide_rank=true&hide=stars&theme=default&bg_color=00000000&hide_border=true" />
    <img height="165" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=Hirujan-R&show_icons=true&hide_rank=true&hide=stars&theme=default&bg_color=00000000&hide_border=true" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Hirujan-R&layout=compact&langs_count=8&exclude_repo=pyrefly,kedro-viz,kedro,Pact_OS&theme=github_dark&bg_color=00000000&hide_border=true" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Hirujan-R&layout=compact&langs_count=8&exclude_repo=pyrefly,kedro-viz,kedro,Pact_OS&theme=default&bg_color=00000000&hide_border=true" />
    <img height="165" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Hirujan-R&layout=compact&langs_count=8&exclude_repo=pyrefly,kedro-viz,kedro,Pact_OS&theme=default&bg_color=00000000&hide_border=true" />
  </picture>
</p>

---

<div align="center">
<sub>Interested in clinical data tooling, applied ML, and reproducible analytics.</sub>
</div>
