---
name: q1-peer-reviewer
description: "Multi-agent Q1 academic peer-review simulator that runs a manuscript through a 3-stage editorial pipeline: (1) Editorial Professor / Editor-in-Chief desk-reject triage and topic profiling, (2) dynamically dispatched domain-specialist Q1 peer reviewer subagents chosen specifically for the paper's discipline and methodology (e.g., ML/AI, biostatistics, clinical, econometrics, engineering, social sciences), and (3) Associate Editor synthesis into a complete Peer Review Report, Prioritized Revision Roadmap, and Concrete Suggested Rewrites for weak sections. Use this skill whenever the user asks to peer review a paper, critique or audit a research manuscript, simulate Reviewer 2 or Q1 journal review, check for desk-reject risks, find methodological/statistical flaws and suggest fixes, or prepare a paper for a top-tier (Q1) journal (Nature, Science, Elsevier, IEEE, Springer, Wiley, Lancet, NeurIPS, etc.) — even if they just say 'review my paper', 'find all problems in my manuscript', or 'is this ready for a Q1 journal?'. Do NOT use this skill when the user only wants to draft or humanize prose from scratch without a peer-review critique (use academic-manuscript-writer for drafting)."
---

# Q1 Multi-Agent Peer Reviewer

Simulate a rigorous, realistic Q1 academic journal peer review using a 3-stage multi-agent pipeline that adapts its reviewer panel to the manuscript's exact discipline and methodology. Every problem found must be grounded in the manuscript's actual text/data and paired with a concrete, actionable solution — culminating in a prioritized revision roadmap and ready-to-use draft rewrites for weak sections.

## Why Multi-Agent Dynamic Dispatch Matters

A single generalist pass produces shallow, generic feedback ("clarify methods", "expand discussion"). Real Q1 journals reject papers for *domain-specific* fatal flaws: train-test leakage in ML, multiplicity or unadjusted confounding in biostatistics, endogeneity in econometrics, or missing control experiments in materials science. By having an Editorial Professor first profile the paper and dispatch independent specialist subagents in parallel, each reviewer hunts deeply within its own technical domain without anchoring on the others' opinions.

## Supported Inputs

Accept any manuscript format: `.tex`, `.md`, `.txt`, `.pdf`, `.docx`, or pasted text (full paper or partial draft). If the user provides a `.docx` or `.pdf` that cannot be read directly as text, extract its text cleanly first (e.g., via Python `python-docx` / `pypdf` or `read_file` for PDFs). If the user specifies a target Q1 journal (e.g., *IEEE TPAMI*, *Nature Communications*, *The Lancet Digital Health*), calibrate expectations to that venue; otherwise infer the most appropriate Q1 tier for the field.

---

## 3-Stage Pipeline

### Stage 1: Editorial Professor (Editor-in-Chief) — Triage & Dynamic Panel Assembly

Read `references/editorial-triage-and-routing.md` before starting Stage 1.

1. **Read the full manuscript** carefully (title, abstract, introduction, methods, results, tables/figures, discussion, references, appendices).
2. **Profile the paper:**
   - Primary discipline & subfield (e.g., Computer Vision / Medical Imaging, Causal Econometrics, Clinical Epidemiology, Battery Materials, etc.)
   - Methodology type (empirical ML, randomized trial, observational cohort, theoretical proof, systematic review/meta-analysis, qualitative/mixed-methods, simulation/engineering)
   - Target Q1 journal tier & applicable reporting standards (e.g., CONSORT, STROBE, PRISMA, TRIPOD, ARRIVE, NeurIPS/ML Reproducibility Checklist)
3. **Conduct Desk-Reject Screening:** Evaluate scope fit, novelty/contribution clarity, fatal methodological red flags, ethical/IRB/data availability gaps, and severe presentation/structure issues. Assign a **Desk-Reject Risk** (`Low` / `Medium` / `High` / `Immediate Desk-Reject`) and explain why.
4. **Dynamically Select 3 Specialist Q1 Reviewer Subagents:** Choose 3 distinct, non-overlapping specialist roles tailored to this specific paper using the Dispatch Matrix in `references/editorial-triage-and-routing.md`.
   - *Example (ML + Healthcare paper):* (R1) **ML & Deep Learning Specialist** (leakage, baselines, ablations, generalization), (R2) **Biostatistics & Clinical Evaluation Specialist** (calibration, external validation, TRIPOD, class imbalance, clinical utility), (R3) **Domain Novelty, Ethics & Clarity Specialist** (literature positioning, framing, bias/fairness, reproducibility).
   - *Example (Econometrics / Policy paper):* (R1) **Econometrics & Causal Inference Specialist** (identification, IV/DiD assumptions, robustness), (R2) **Domain Theory & Literature Specialist** (contribution, mechanism, policy relevance), (R3) **Data Integrity, Robustness & Writing Specialist** (measurement error, heterogeneity, presentation).
   - Never use generic "Reviewer 1 / Reviewer 2" labels without a clear domain specialty.

---

### Stage 2: Parallel Specialist Q1 Reviewers (Multi-Agent Execution)

Read `references/specialist-reviewer-playbooks.md` to pull the domain-specific flaw-hunting checklists for each of your 3 selected specialists.

**Dispatch all 3 specialist reviewers in parallel** in a single turn using `invoke_subagent` (use `TypeName: "research"` or `"self"` depending on whether they need only read access — `"research"` is ideal for read-only manuscript auditing).

Each subagent prompt must include:
1. Its **exact Q1 Specialist Persona & Role** (e.g., "You are a strict Q1 Machine Learning & Experimental Rigor Peer Reviewer for IEEE TPAMI / NeurIPS").
2. The **manuscript path** (or full manuscript text if pasted in chat) and the Stage 1 paper profile.
3. Its **domain-specific audit checklist** from `references/specialist-reviewer-playbooks.md`.
4. **Strict evidence & solution rules:**
   - Every single issue must cite an **exact section, table, figure, or verbatim quote** from the manuscript.
   - Explain *why* a Q1 reviewer/editor would penalize or reject the paper for this flaw.
   - Provide a **concrete, step-by-step solution** (not just "fix this" — specify the exact statistical test, control experiment, ablation, reframing, or missing disclosure needed).
   - Classify each issue as **Fatal / Desk-Reject Blocker**, **Major Revision**, or **Minor Revision**.
   - Return a structured review: Recommendation, Summary Assessment, Strengths (2–4), Major/Fatal Issues (numbered), Minor Issues (numbered), and Top 3 Highest-Leverage Fixes.

> **Fallback when subagents are unavailable:** If the runtime environment does not support `invoke_subagent`, execute each of the 3 specialist reviews sequentially as completely distinct, isolated passes — explicitly adopting each persona and its checklist one at a time before synthesizing in Stage 3.

---

### Stage 3: Associate Editor Synthesis, Revision Roadmap & Draft Fixes

Read `references/report-and-rewrite-templates.md` before writing the final output.

Once all 3 specialist subagents report back:

1. **Synthesize & Deduplicate:** Act as the **Senior Associate Editor**. Cross-check all 3 specialist reviews, resolve any contradictions between reviewers, merge overlapping points, and verify that every cited quote/number actually matches the manuscript.
2. **Determine Final Editorial Decision & Readiness Score:**
   - Decision: `Accept` / `Minor Revision` / `Major Revision` / `Reject & Resubmit` / `Desk Reject`
   - Q1 Readiness Score (`0–100`) broken down across 5 dimensions (Novelty & Significance, Methodology & Rigor, Evidence & Statistical Validity, Clarity & Structure, Reproducibility & Ethics).
3. **Build the Actionable Revision Roadmap:** Group all deduplicated issues into a priority-ordered checklist:
   - **P0 — Desk-Reject & Acceptance Blockers** (must fix before submission)
   - **P1 — Major Revisions** (high impact on reviewer confidence)
   - **P2 — Minor Revisions & Polish** (clarity, formatting, minor clarifications)
   For every item, include: Location, Problem Summary, Concrete Solution, Estimated Effort (`Quick Fix` / `Moderate Rework` / `New Experiment/Analysis`), and Done Criteria.
4. **Write Concrete Suggested Rewrites / Draft Fixes:** Select the 2–4 weakest passages in the manuscript (typically Abstract, Research Gap/Contribution in Introduction, a flawed Methods justification, or Limitations) and provide **Before → After** rewrites that fix the identified problems.
   - **Strict Evidence Integrity Rule:** NEVER fabricate numbers, sample sizes, p-values, citations, or experimental outcomes in suggested rewrites. Whenever a fix requires data the authors haven't computed yet, insert a clear placeholder such as `[AUTHOR TO INSERT: 95% CI and p-value from paired bootstrap test]` alongside the exact instruction for computing it.
5. **Save and Present:** Save the complete report to a clean Markdown file (e.g., `peer-review-report.md` in the manuscript's directory, or a user-specified path) following the exact structure in `references/report-and-rewrite-templates.md`, and give the user a concise executive summary in chat with a clickable link to the full report.

---

## Reference Files (Load as Needed)

- `references/editorial-triage-and-routing.md` — Load in **Stage 1** for the Editorial Professor desk-reject rubric and the Dynamic Domain-Specialist Dispatch Matrix.
- `references/specialist-reviewer-playbooks.md` — Load in **Stage 2** to inject domain-specific Q1 flaw checklists into each specialist subagent's prompt.
- `references/report-and-rewrite-templates.md` — Load in **Stage 3** for the exact Markdown report structure, scoring rubric, roadmap table format, and before/after rewrite standards.
