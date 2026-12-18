# Melanoma Research Explorer — Survival, Explainable AI & R&D Analytics

**An interactive clinical-data research demonstration by Vahid Monfared**

[Open the live dashboard (GitHub Pages)](https://vahidmonfared.github.io/melanoma-research-explorer/)

## Objective

Explore how historical melanoma clinical features relate to tumor thickness, melanoma-specific survival and observed deaths; compare interpretable statistical models with machine learning; turn predictions into explanations and measurable research-workflow simulations.

## Dataset and study design

- Public `boot::melanoma` cohort, 205 patients treated at Odense University Hospital in Denmark (1962–1977).
- 57 melanoma-specific deaths, 14 deaths from other causes and 134 patients alive/censored at follow-up. Seven original variables, with age, sex, thickness and ulceration as candidate baseline predictors.
- Source: [R boot melanoma documentation](https://stat.ethz.ch/R-manual/R-devel/library/boot/help/melanoma.html). Original reference: Andersen, Borgan, Gill and Keiding (1993), *Statistical Models Based on Counting Processes*.

## Explore the dashboard

| Module | What it demonstrates |
|---|---|
| Executive summary and dataset | Study objective, cohort composition, data dictionary, limitations and interactive raw-data preview |
| Statistical analysis | Distribution and normality checks, Welch test, Mann–Whitney, effect sizes, Kaplan–Meier curves and Cox proportional hazards |
| Machine learning and validation | Penalized Cox, random survival forest, Cox boosting, compact neural Cox and weighted ensemble; repeated nested cross-validation, concordance, time-dependent AUC and Brier score |
| What-if analysis | Change baseline features and time horizon; compare individualized modeled net risk |
| Explainable AI | Global permutation importance, local SHAP values, feature-interaction contrasts, mathematical Cox equation, teacher–student regression trees and neuron ablation |
| Research alert simulator | Explore retrospective thresholds, observed events, review burden and missed cases |
| Industry impact | Capacity-aware queue ranking, simple and random baselines, disagreement-triggered human review, workflow assumptions and a proposed R&D pilot |

## Selected findings

- Ulcerated tumors were thicker on average (4.34 mm vs 1.81 mm; Welch p ≈ 2.04 × 10⁻⁹; Hedges' g ≈ 0.937).
- The tuned Cox model had the highest mean C-index in the repeated nested validation (0.757); the weighted ensemble reached 0.751. More complex AI did not establish superiority; the fixed Cox model had a lower five-year Brier score.
- In an illustrative retrospective five-year scenario with capacity for 40 initial reviews, the ensemble queue contained 21 of 45 observed melanoma deaths, compared with 18 using thickness alone and 8.8 expected under random ordering. The tuned Cox queue contained 22. This is NOT evidence of deaths prevented or actual workload savings.
- A small distilled tree approximating the tuned forest achieved held-out mean R² ≈ 0.922 and mean absolute fidelity error ≈ 3 percentage points. Fidelity to a teacher model is not clinical outcome accuracy.

## Run locally

Download or clone the repository and open `index.html` in a modern browser. The static, bilingual dashboard is self-contained; it runs without an API key, a server or an external AI service. English is the default presentation language.

## Important limitations

Educational and research demonstration only. Historical single-center cohort, modest sample size, no independent contemporary validation, no genomic features, no treatment-effect or causal inference, and no proven mortality reduction, clinical benefit or actual efficiency improvement. Other-cause deaths are censored for cause-specific net-risk modeling; net risk is not cumulative incidence accounting for competing risks. Do not use it for patient management.

The dashboard was created with AI-assisted coding. It is not affiliated with or endorsed by a diagnostic test manufacturer.
