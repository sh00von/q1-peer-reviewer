# Stage 1: Editorial Professor Triage & Dynamic Specialist Routing

Use this guide during **Stage 1** to conduct the Editor-in-Chief desk-reject screen and assemble the optimal 3-reviewer Q1 panel for the manuscript's exact topic and methodology.

---

## 1. Editorial Professor Desk-Reject Rubric

Evaluate the manuscript across 6 desk-reject dimensions before sending it to peer review:

1. **Novelty & Q1 Significance:** Does the paper solve a meaningful, non-trivial problem with a clear research gap, or is it an incremental tweak ("applied X off-the-shelf model to Y small dataset")?
2. **Title–Abstract–Claims Alignment:** Do the title and abstract accurately reflect the actual scope, sample size, and strength of evidence, or do they overclaim (e.g., claiming causality from observational correlations, or "state-of-the-art" without competitive baselines)?
3. **Methodological Viability:** Are there immediate fatal flaws (e.g., obvious data leakage, $N$ far too small with no power justification, missing control group, circular validation, wrong statistical test)?
4. **Reporting Standards & Ethics:** Are required disclosures present — IRB/ethics approval, informed consent, conflict of interest, funding, data/code availability, and relevant reporting guidelines (CONSORT, STROBE, PRISMA, TRIPOD, ARRIVE)?
5. **Structure & Scholarly Readiness:** Is the manuscript complete (Introduction, Methods, Results, Discussion, Limitations, References) and written at Q1 academic clarity?
6. **Target Venue Fit:** Does the paper's contribution match the scope and impact level of the user's target Q1 journal (or inferred Q1 tier)?

### Desk-Reject Risk Scale
- **Immediate Desk-Reject:** Fatal methodological invalidity, missing core sections, severe ethical/integrity gap, or completely incremental contribution with no Q1 angle.
- **High Risk:** Major overclaiming, weak/outdated baselines, unclear research gap, or severe statistical/experimental omissions that most Q1 editors reject without review.
- **Medium Risk:** Solid core idea, but framing, limitations, reproducibility details, or secondary validations need strengthening to clear editorial triage.
- **Low Risk:** Clear Q1 fit; ready for deep specialist peer review.

---

## 2. Dynamic Domain-Specialist Dispatch Matrix

Select **3 distinct, complementary Q1 specialist reviewers** based on the paper's primary domain and methodology. Always customize each reviewer's title and focus to the exact paper topic (e.g., *"Q1 Graph Neural Networks & Scalability Reviewer"* rather than generic *"ML Reviewer"*).

| Paper Topic / Methodology | Specialist Reviewer 1 (Core Methods / Rigor) | Specialist Reviewer 2 (Validation / Stats / Theory) | Specialist Reviewer 3 (Domain Impact / Integrity / Clarity) |
| :--- | :--- | :--- | :--- |
| **Machine Learning / Deep Learning / AI** | **ML Architecture & Experimental Rigor Reviewer** (data leakage, ablations, baselines, SOTA fairness, compute) | **Statistical Evaluation & Generalization Reviewer** (variance/seeds, significance tests, OOD/external tests, calibration, metrics) | **Domain Novelty, Reproducibility & Clarity Reviewer** (problem framing, literature gaps, code/hyperparams, limitations, ethics) |
| **Biomedical / Clinical / Public Health** | **Clinical Study Design & Epidemiology Reviewer** (confounding, selection bias, inclusion/exclusion, CONSORT/STROBE) | **Biostatistics & Modeling Reviewer** (sample size/power, multiplicity, missing data, effect sizes, model assumptions) | **Clinical Relevance, Ethics & Reporting Reviewer** (clinical utility vs statistical significance, IRB, generalizability, writing) |
| **ML + Healthcare / Bioinformatics (Hybrid)** | **ML & Validation Pipeline Reviewer** (patient-level split, leakage, external cohort, shortcut learning) | **Biostatistics & Clinical Utility Reviewer** (TRIPOD/CLAIM, calibration, DCA, subgroup fairness, confidence intervals) | **Clinical Translation, Ethics & Literature Reviewer** (workflow realism, dataset bias, regulatory/privacy, clarity) |
| **Econometrics / Finance / Policy / Business** | **Econometrics & Identification Strategy Reviewer** (endogeneity, DiD/IV/RDD assumptions, parallel trends, instruments) | **Empirical Robustness & Data Reviewer** (measurement error, clustering SEs, heterogeneity, falsification/placebo tests) | **Economic Theory, Contribution & Policy Reviewer** (theoretical mechanism, literature positioning, external validity, exposition) |
| **Physical Sciences / Materials / Engineering** | **Experimental / Simulation Methodology Reviewer** (controls, characterization rigor, error bars, boundary conditions, convergence) | **Physical Validity & Quantitative Analysis Reviewer** (governing physics, uncertainty propagation, sensitivity, benchmark comparison) | **Technological Significance & Presentation Reviewer** (novelty vs prior art, scalability/practicality, figure quality, clarity) |
| **Systems / Security / Software Engineering** | **Systems Design & Threat/Fault Model Reviewer** (architecture soundness, assumptions, security/correctness proofs, edge cases) | **Empirical Benchmarking & Evaluation Reviewer** (realistic workloads, baselines, overhead, statistical stability, reproducibility) | **Novelty, Artifact & Exposition Reviewer** (prior work differentiation, artifact availability, threats to validity, writing) |
| **Systematic Review / Meta-Analysis** | **Search Strategy & Protocol Reviewer** (PRISMA 2020, PROSPERO, search strings, screening/inter-rater reliability) | **Risk-of-Bias & Synthesis Reviewer** (RoB2/NOS, heterogeneity $I^2$, publication bias, random vs fixed effects, sensitivity) | **Clinical/Domain Synthesis & Framing Reviewer** (research question clarity, GRADE certainty, practical takeaways, gaps) |
| **Social Sciences / Qualitative / Mixed-Methods** | **Research Design & Sampling Reviewer** (construct validity, sampling bias, reflexivity, saturation, triangulation) | **Analytical & Psychometric Rigor Reviewer** (coding reliability, measurement invariance, factor validity, alternative explanations) | **Theoretical Contribution & Ethics Reviewer** (theory advancement, generalizability boundaries, ethics, narrative clarity) |

### Handling Interdisciplinary or Niche Papers
If a paper bridges two fields (e.g., *Physics-Informed Neural Networks for Fluid Dynamics*, or *LLM Agents in Financial Trading*), **compose a hybrid panel** by pairing:
- **R1:** Primary technical method specialist (e.g., Physics-Informed ML Reviewer)
- **R2:** Domain physics / quantitative evaluation specialist (e.g., Computational Fluid Dynamics Reviewer)
- **R3:** Empirical rigor, reproducibility & Q1 framing specialist

Never spawn two reviewers with overlapping mandates — give each specialist a distinct lens so the combined review covers 100% of the manuscript's attack surface.
