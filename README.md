<div align="center">

![XAI-Driven Anemia Research Banner](assets/portfolio/banner.svg)

# XAI-Driven Clinical Decision Support System

### Interpretable Anemia Classification Using Raw Hematological Parameters

**Research in explainable machine learning · Interactive hematology software prototype**

![Research](https://img.shields.io/badge/Research-Explainable_AI-2563eb?style=flat-square)
![Data](https://img.shields.io/badge/Dataset-1%2C004_records-0f766e?style=flat-square)
![Study](https://img.shields.io/badge/Study_RF_accuracy-98.98%25-16a34a?style=flat-square)
![Application](https://img.shields.io/badge/Application-React_%2B_TypeScript-3178c6?style=flat-square)

**1st Runner-Up — Research Poster Presentation · 5th National Data Science Summit 2026**

[**Explore Web Demo**](https://bilayet5821.github.io/XAI-Driven-Anemia-Detection-Clinical-Decision-Support-System/) · [**Research Poster**](assets/XAI-Anemia-Research-Poster-DIU-2026.pdf) · [**Source Code**](https://github.com/bilayet5821/XAI-Driven-Anemia-Detection-Clinical-Decision-Support-System)

</div>

> [!IMPORTANT]
> **Research and educational demonstration only. Not a diagnostic medical device.** The reported Random Forest accuracy belongs to the research experiment; the `server.ts` web API uses a separately implemented **rule-based Random Forest emulator**, not the trained Random Forest or genuine computed SHAP values. The deployed GitHub Pages frontend is static, so its server-dependent prediction request requires a separately running compatible API. Do not enter real patient data or use prototype outputs for clinical decisions.

## Project at a glance

This project explores how hematological measurements and interpretable machine-learning methods can support **anemia classification research**. It has two related, but distinct, components:

| Component | Purpose | Evidence / implementation |
|---|---|---|
| **Research study** | Compare supervised ML models on hematological data and interpret predictions with SHAP | Reported 1,004-record dataset, model comparisons, research poster |
| **Interactive web prototype** | Demonstrate parameter entry, prediction workflow, explanation visualization and responsive UI | React/TypeScript frontend, Express `/api/predict` demo endpoint |

**Research question:** How can hematological features and explainable modeling make automated anemia-screening experiments easier to interpret, rather than reporting only a class label?

### Reported study highlights

| Metric | Documented result |
|---|---|
| Dataset | 1,004 records; 9 hematological parameters (as reported in the research README) |
| Task | Binary classification: Anemia / Normal |
| Best reported model | Random Forest |
| Best reported accuracy | **98.98%** (research experiment only) |
| Explainability approach | SHAP feature-contribution analysis in the research study |
| Recognition | **1st Runner-Up**, Research Poster, 5th National Data Science Summit 2026, DIU |

**Evaluation caveat:** The repository does not currently expose the original trained-model artifact, reproducible training notebook, splits, or model-evaluation scripts supporting the 98.98% result. This number should not be interpreted as validated performance of the web API or as clinical accuracy.

## Application preview

![Existing interactive anemia dashboard screenshot](assets/anemia-cdss-dashboard.png)

The web interface includes hematological input fields, sample profiles, a model-information view, results display and a feature-contribution chart. These are demonstration UI capabilities, not proof that the reported research model runs in the web application.

[Web frontend](https://bilayet5821.github.io/XAI-Driven-Anemia-Detection-Clinical-Decision-Support-System/) · [View poster](assets/XAI-Anemia-Research-Poster-DIU-2026.pdf)

## Engineering features

- **Full-stack prototype:** React 19 + TypeScript + Vite frontend with a Node.js/Express demonstration API.
- **Validated data entry:** fields for gender, age, Hb, RBC, HCT, MCV, MCH and MCHC, with frontend and API validation.
- **Interactive workflow:** sample cases, loading and error states, prediction result rendering, risk labels and contribution charts.
- **Interpretability-inspired UI:** visualizes values returned as `shapValues` by the emulator. Those values are hand-written heuristic contributions, **not** outputs from the SHAP library or trained model.
- **Research communication:** research poster and model-comparison results are linked separately from the running prototype.

## Research approach

```mermaid
flowchart TD
    A[Hematological data] --> B[Data preparation]
    B --> C[Feature engineering including Hb-MCV ratio]
    C --> D[Supervised ML comparison]
    D --> E[Reported Random Forest result]
    E --> F[SHAP analysis in research study]
    F --> G[Research poster and findings]
```

The research README reports the following model-comparison accuracies. They are transcribed from the study documentation, **not rerun or independently verified here**.

| Research model | Reported accuracy |
|---|---:|
| Logistic Regression | 97.50% |
| Gradient Boosting | 98.80% |
| XGBoost | 97.50% |
| **Random Forest** | **98.98%** |

### Dataset and interpretability

The research README describes **1,004 patient records** from **Medical Centre Hospital, Chattogram, Bangladesh**, cited as *Raw Hematological Dataset for Anemia Analysis and Classification*, Mendeley Data, Version 1 (2026). Reuse and redistribution remain subject to the dataset publisher's terms.

The research work documents a proposed engineered **Hb–MCV ratio**, SHAP-based feature contributions, global importance and patient-level interpretations. The research poster provides a concise presentation of the experiments and results; full original model training artifacts are not included in this web repository.

## Software architecture: what actually runs

```mermaid
flowchart LR
    User[Browser] --> UI[React / TypeScript UI]
    UI -->|POST /api/predict| API[Node.js / Express]
    API --> Rules[Heuristic rule-based emulator]
    Rules --> JSON[Label, score, risk and contribution values]
    JSON --> UI
```

`server.ts` calculates a rule-based score from clinical-input thresholds and manually assigned feature contributions. The returned `confidence` and `shapValues` are **demonstration constructs**; they are not calibrated model probabilities or genuine SHAP attributions. This design does not establish patient-specific medical validity.

**Hosting note:** GitHub Pages serves static files, not an Express server. As currently implemented, the frontend requests `/api/predict` on the same origin. Consequently the public Pages site may display the interface but prediction requires hosting and connecting the API appropriately. A fully integrated production inference deployment is **not claimed**.

## Technology stack

| Layer | Technologies | Use |
|---|---|---|
| UI | React, TypeScript, Vite, CSS, Tailwind plugin, Lucide | Form controls, layout, result visualizations |
| Prototype API | Node.js, Express, TypeScript | Input validation, emulated predictions and JSON responses |
| Build tooling | npm, tsx, esbuild | Local development and bundled server output |
| Research methods (reported) | Random Forest, Logistic Regression, Gradient Boosting, XGBoost, SHAP | Separate hematology classification study |

## Running locally

**Requirements:** Node.js and npm. Clone the repository, install dependencies, and run the Node server (not just a static file server).

```bash
git clone https://github.com/bilayet5821/XAI-Driven-Anemia-Detection-Clinical-Decision-Support-System.git
cd XAI-Driven-Anemia-Detection-Clinical-Decision-Support-System
npm ci
npm run dev
```

Open **http://localhost:3000**. The Express server starts the Vite middleware in development and serves `/api/predict` on the same origin. Keep it running during the demo.

```bash
# TypeScript check
npm run lint

# Production bundle (local review)
npm run build
npm start
```

`npm run build` produces the web assets and server bundle. This documentation does **not** claim a successful fresh build, test run, or live-deployment verification in the current session.

## Repository map

```text
├── assets/
│   ├── anemia-cdss-dashboard.png             # Existing real dashboard image
│   ├── XAI-Anemia-Research-Poster-DIU-2026.pdf # Existing research poster
│   └── portfolio/banner.svg                  # README visual banner
├── src/
│   ├── App.tsx                               # Interactive React application
│   ├── components/SHAPContributionChart.tsx # Visual contribution chart
│   └── types.ts
├── server.ts                                 # Express demo API / emulator
├── package.json
├── vite.config.ts
└── README.md
```

## Research recognition

**1st Runner-Up — Research Poster Presentation**, 5th National Data Science Summit 2026, Daffodil International University.

[Read the complete research poster](assets/XAI-Anemia-Research-Poster-DIU-2026.pdf)

## Research team

| Contributor | Role / affiliation |
|---|---|
| **Md. Bilayet Hossain** | First author · CSE, Daffodil International University |
| **Md. Asif Khandokar** | CSE, Daffodil International University |
| **Sadaf M. Anis** | Lecturer, CSE, Daffodil International University |

## Limitations and next engineering steps

- **Reproducibility:** release the training code, fixed dataset split, preprocessing protocol and trained model if permitted by data rights and collaborators.
- **Inference integrity:** replace the rule-based emulator with a served, verified research-model artifact and calculate actual model-specific explanations.
- **Validation:** add external datasets, error analysis, sensitivity/specificity, calibration and subgroup testing before any clinical investigation.
- **Privacy:** avoid real patient records in this public demonstration; document retention and consent if a future approved study collects data.
- **Deployment:** host the compatible backend API securely and connect the static frontend, or use a single-origin deployment with Express serving both app and API.
- **Quality:** include automated API tests and accessible UI testing, and document actual deployment checks.

## Citation and responsible use

If referencing the research, use the team and project title below. This is **not** a claim of peer-reviewed publication.

> Md. Bilayet Hossain, Md. Asif Khandokar, and Sadaf M. Anis. *XAI-Driven Clinical Decision Support System for Interpretable Anemia Classification Using Raw Hematological Parameters*. Daffodil International University, 2026. Research poster/project.

**Educational and research prototype only.** The system is not medically validated and must not be used for diagnosis, triage, treatment, or health decisions.

---

<div align="center">

**Explainable ML Research · Responsible Healthcare AI · Full-Stack Software Prototyping**

[Repository](https://github.com/bilayet5821/XAI-Driven-Anemia-Detection-Clinical-Decision-Support-System) · [Research Poster](assets/XAI-Anemia-Research-Poster-DIU-2026.pdf) · [GitHub Profile](https://github.com/bilayet5821)

</div>
