# Stage 2: Specialist Q1 Reviewer Playbooks

When dispatching each specialist subagent in Stage 2, copy the relevant checklist(s) below into that subagent's prompt so it audits with Q1-level depth. Every reviewer must pair **every identified flaw** with an **exact manuscript anchor (section/table/quote)**, **why Q1 reviewers reject over it**, and a **concrete solution**.

---

## Playbook A: Machine Learning / Deep Learning / AI Specialist
Hunt specifically for:
1. **Data Leakage & Split Contamination:** Preprocessing (scaling, imputation, SMOTE, feature selection) applied *before* train/test split; patient/user/time-series overlap across splits; test set used for hyperparameter tuning or early stopping.
2. **Weak, Outdated, or Unfair Baselines:** Missing strong recent Q1 baselines; tuning the proposed model heavily while leaving baselines at default hyperparameters; comparing against numbers copied from papers with different splits/preprocessing.
3. **Missing or Unconvincing Ablations:** Proposed architecture has multiple new modules, but no ablation isolates each module's contribution; performance gains fall within random seed noise.
4. **Statistical & Reproducibility Weakness:** Single-seed runs with no mean ± std or confidence intervals; no significance testing; missing hyperparameters, hardware/runtime/FLOPs cost, or code/data availability.
5. **Generalization & Shortcut Learning:** Only tested on one small/clean benchmark; no out-of-distribution (OOD), cross-dataset, or failure-case analysis; class imbalance masked by Accuracy instead of AUROC/AUPRC/F1/MCC.
6. **Overclaiming:** Claiming "explainability", "causality", or "clinical readiness" from post-hoc saliency maps or retrospective benchmark accuracy.

## Playbook B: Statistics, Biostatistics & Quantitative Evaluation Specialist
Hunt specifically for:
1. **Sample Size, Power & Underpowered Subgroups:** No power analysis or sample size justification; drawing strong conclusions from tiny subgroups or null results ("absence of evidence ≠ evidence of absence").
2. **Multiplicity & P-Hacking / HARKing:** Dozens of hypothesis tests with no multiple-testing correction (Bonferroni, Holm, Benjamini–Hochberg FDR); cherry-picked thresholds or post-hoc subgroup analyses presented as confirmatory.
3. **Violated Statistical Assumptions:** Parametric tests (t-test, ANOVA, linear regression) applied to heavily skewed, clustered, or non-independent data without checking normality, homoscedasticity, or autocorrelation; ignoring repeated measures/clustering (inflated Type I error).
4. **Missing Data & Selection Bias:** Complete-case analysis without examining MCAR/MAR/MNAR; unaddressed attrition, survivorship bias, or immortal time bias.
5. **Effect Sizes & Uncertainty:** Reporting only p-values without effect sizes, 95% confidence intervals, or calibration metrics (Brier score, calibration slope/intercept for predictive models).
6. **Confounding & Causal Overclaiming:** Observational associations described with causal verbs ("increases", "causes", "reduces") without causal identification; adjusting for colliders or mediators.

## Playbook C: Clinical / Biomedical / Epidemiology Specialist
Hunt specifically for:
1. **Reporting Guideline Compliance:** Check against CONSORT (RCTs), STROBE (observational), PRISMA (reviews), TRIPOD+AI (clinical prediction), or ARRIVE (animal studies).
2. **Study Design & Cohort Validity:** Ambiguous inclusion/exclusion criteria; missing CONSORT/STROBE flow diagram; unmeasured key clinical confounders; single-center retrospective bias.
3. **Clinical Utility vs. Statistical Significance:** Statistically significant difference that is clinically trivial (below MCID); prediction models evaluated only on AUROC without Decision Curve Analysis (DCA), sensitivity/specificity at clinically actionable thresholds, or external validation.
4. **Ethics, Consent & Governance:** Missing IRB/ethics committee name and approval number, informed consent statement, trial registration (ClinicalTrials.gov/PROSPERO), or de-identification/privacy safeguards.

## Playbook D: Econometrics, Causal Inference & Social Science Specialist
Hunt specifically for:
1. **Identification Strategy Flaws:** Unconvincing instrumental variables (weak first-stage F-stat, exclusion restriction violations); Difference-in-Differences without pre-trend tests or staggered-adoption bias checks (Callaway & Sant'Anna / Sun & Abraham); RDD without McCrary density/manipulation tests or bandwidth sensitivity.
2. **Inference & Standard Errors:** Failing to cluster standard errors at the treatment/group level; too few clusters without wild cluster bootstrap.
3. **Robustness & Alternative Explanations:** Missing placebo/falsification tests, omitted variable bias sensitivity (e.g., Oster bounds), or alternative mechanism checks.
4. **Measurement & Construct Validity:** Noisy proxies treated as exact constructs; missing reliability/validity checks (Cronbach's alpha, CFA, measurement invariance) in survey/psychometric work.

## Playbook E: Physical Sciences, Materials & Engineering Specialist
Hunt specifically for:
1. **Experimental Controls & Characterization:** Missing negative/positive controls, blank measurements, or orthogonal characterization techniques to confirm composition/structure/mechanism.
2. **Uncertainty, Error Bars & Repeatability:** Single-measurement plots with no error bars or replicate counts ($n$); unclear whether error bars represent SD, SEM, or instrumental error.
3. **Simulation & Modeling Rigor:** Missing mesh/grid convergence study, boundary/initial condition justification, sensitivity analysis, or experimental validation of numerical models.
4. **Practicality & Benchmarking:** Claims of superior efficiency/stability without standardized testing conditions, long-term degradation tests, or fair comparison tables against state-of-the-art materials/systems.

## Playbook F: Systems, Security & Software Engineering Specialist
Hunt specifically for:
1. **Threat / Fault Model Gaps:** Unstated or overly convenient adversary/failure assumptions; missing proofs or formal reasoning for safety/liveness/security properties.
2. **Evaluation Realism:** Microbenchmarks only (no end-to-end realistic workloads); missing tail latency (p95/p99), memory/energy overhead, or scalability stress tests.
3. **Threats to Validity & Artifacts:** Missing internal/external/construct threats to validity; unverified claims of "zero overhead"; missing artifact/reproducibility package.

## Playbook G: Domain Novelty, Literature Positioning, Integrity & Clarity Specialist
Hunt specifically for:
1. **Weak Research Gap & Contribution Framing:** Introduction reads like a laundry list of citations instead of building a sharp tension/gap; contributions are vague or not explicitly listed and verified in Results.
2. **Literature Blind Spots & Citation Issues:** Outdated references (missing key papers from the last 2–3 years); mischaracterizing prior work to exaggerate novelty; unsupported factual assertions lacking citations.
3. **Internal Consistency Errors:** Numbers in Abstract, text, Tables, and Figures disagree; sample sizes don't add up; acronyms undefined; notation changes mid-paper.
4. **Discussion & Limitations Honesty:** Discussion merely repeats Results instead of explaining mechanisms, comparing with conflicting literature, and articulating real limitations and boundary conditions.
5. **Presentation & Figure/Table Quality:** Unreadable or self-insufficient captions (figures/tables must be understandable standalone), missing axis units, misleading truncated y-axes, or repetitive/bloated prose.

---

## Subagent Prompt Template (Stage 2)

Use this structure when invoking each of the 3 specialist subagents in parallel:

```text
You are serving as [EXACT SPECIALIST ROLE, e.g., "Q1 Machine Learning & Experimental Rigor Peer Reviewer"] for a top-tier Q1 journal ([TARGET OR INFERRED JOURNAL]).

Manuscript to review: [PATH OR FULL TEXT]
Editorial Professor's Paper Profile: [DOMAIN, METHOD, TARGET TIER, REPORTING STANDARD]

Your specific audit mandate:
[INSERT RELEVANT PLAYBOOK CHECKLIST + ANY PAPER-SPECIFIC PROBES]

Strict Review Rules:
1. Be rigorous, skeptical, and constructive — like a top Q1 reviewer who wants the paper to either meet Q1 standards or be fixed until it does.
2. Ground EVERY critique in an exact section number, table/figure reference, or verbatim quote from the manuscript. Never write vague complaints.
3. For EVERY problem you identify, explain (a) WHY a Q1 journal would reject or demand major revision over it, and (b) a CONCRETE, ACTIONABLE SOLUTION (exact test, control, ablation, reframing, or disclosure).
4. Never fabricate data or citations. If a fix requires new analysis, specify the exact protocol.
5. Classify every issue as: [FATAL / DESK-REJECT BLOCKER], [MAJOR], or [MINOR].

Return your review in this exact structure:
- **Reviewer Role & Recommendation:** (Accept / Minor Revision / Major Revision / Reject)
- **Overall Assessment (1 paragraph)**
- **Key Strengths (2-4 bullets)**
- **Fatal & Major Issues** (numbered; each with Location/Quote, Problem & Q1 Impact, Concrete Solution)
- **Minor Issues** (numbered; each with Location/Quote, Problem, Concrete Solution)
- **Top 3 Highest-Leverage Fixes**
```
