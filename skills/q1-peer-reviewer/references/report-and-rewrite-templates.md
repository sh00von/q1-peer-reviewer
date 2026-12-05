# Stage 3: Report, Roadmap & Rewrite Templates

Follow this exact structure when generating the final peer-review deliverable (`peer-review-report.md`). Keep tone authoritative, constructive, and specific — like a seasoned Q1 Associate Editor who wants the authors to succeed after a tough, honest review.

---

## Complete Report Template

```markdown
# Q1 Multi-Agent Peer Review Report: [Manuscript Title]

- **Target Venue / Q1 Tier:** [Specified or Inferred Q1 Journal / Tier]
- **Detected Discipline & Methodology:** [e.g., Medical AI / Deep Learning Classification]
- **Applicable Reporting Standard(s):** [e.g., TRIPOD+AI, CONSORT, PRISMA, or N/A]
- **Editorial Decision:** `[Desk Reject | Reject & Resubmit | Major Revision | Minor Revision | Accept]`
- **Desk-Reject Risk:** `[Immediate | High | Medium | Low]`
- **Overall Q1 Readiness Score:** `[XX / 100]`

---

## 1. Editorial Professor's Desk-Check & Panel Assignment

### Editorial Summary
[2–3 concise sentences summarizing the paper's core claim, its biggest strength, and the primary barrier(s) to Q1 acceptance.]

### Q1 Readiness Scorecard
| Dimension | Score (/20) | Editorial Diagnosis |
| :--- | :---: | :--- |
| Novelty & Q1 Significance | X / 20 | [1-line evidence-backed verdict] |
| Methodology & Rigor | X / 20 | [1-line evidence-backed verdict] |
| Evidence & Statistical Validity | X / 20 | [1-line evidence-backed verdict] |
| Clarity, Structure & Consistency | X / 20 | [1-line evidence-backed verdict] |
| Reproducibility & Ethics | X / 20 | [1-line evidence-backed verdict] |
| **Total** | **XX / 100** | **[Decision Verdict]** |

### Dynamically Assembled Q1 Specialist Panel
- **Reviewer 1 — [Exact Specialist Title]:** [Why this specialist was deployed for this manuscript]
- **Reviewer 2 — [Exact Specialist Title]:** [Why this specialist was deployed for this manuscript]
- **Reviewer 3 — [Exact Specialist Title]:** [Why this specialist was deployed for this manuscript]

---

## 2. Specialist Q1 Peer Reviews

### Reviewer 1: [Exact Specialist Title]
- **Recommendation:** `[Reject | Major Revision | Minor Revision | Accept]`
- **Summary Assessment:** [1 paragraph]
- **Strengths:**
  - [Strength 1]
  - [Strength 2]
- **Fatal & Major Issues:**
  1. **[Issue Title]** `[FATAL | MAJOR]`
     - **Location / Quote:** `[Section X, Table Y / "exact quote..."]`
     - **Problem & Q1 Impact:** [Why this breaks validity or triggers rejection]
     - **Concrete Solution:** [Exact fix, statistical test, experiment, or reframing]
- **Minor Issues:**
  1. **[Issue Title]** `[MINOR]`
     - **Location / Quote:** `[Section X]`
     - **Problem & Solution:** [Concise problem + exact fix]

*(Repeat identically for Reviewer 2 and Reviewer 3)*

---

## 3. Associate Editor Consensus & Prioritized Revision Roadmap

### Consensus & Conflict Resolution
[Briefly note where all 3 reviewers converged and resolve any tension between reviewers so the authors have one unified direction.]

### Master Revision Checklist (Ordered by Impact on Acceptance)

#### P0 — Desk-Reject & Acceptance Blockers (Fix Before Submitting)
| ID | Source | Location | Problem | Concrete Solution | Effort | Done Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| P0-1 | R1, R2 | Sec 3.2 | [Problem] | [Actionable fix] | [Quick / Moderate / New Analysis] | [How to verify fixed] |

#### P1 — Major Revisions (High Impact on Reviewer Confidence)
| ID | Source | Location | Problem | Concrete Solution | Effort | Done Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| P1-1 | R2 | Sec 4.1 | [Problem] | [Actionable fix] | [Moderate] | [How to verify fixed] |

#### P2 — Minor Revisions & Polish
| ID | Source | Location | Problem | Concrete Solution | Effort | Done Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| P2-1 | R3 | Table 2 | [Problem] | [Actionable fix] | [Quick] | [How to verify fixed] |

---

## 4. Concrete Suggested Rewrites & Draft Fixes

*(Provide 2–4 high-impact Before → After rewrites for the weakest passages — e.g., Abstract, Research Gap, Methods Justification, Limitations. Strictly preserve evidence integrity: never invent metrics, sample sizes, or p-values; use `[AUTHOR TO INSERT: ...]` placeholders wherever new computations are needed.)*

### Fix 1: [Section Name — e.g., Abstract Overclaiming & Missing Uncertainty]
- **Issues Addressed:** `P0-1`, `P1-2`
- **Original Text:**
  > "[Exact quote from manuscript]"
- **Suggested Rewrite:**
  > "[Polished, Q1-ready academic prose fixing the flaw, with explicit `[AUTHOR TO INSERT: ...]` placeholders if new data is required]"
- **Why This Works:** [1–2 sentences explaining how this resolves the reviewer objection]
```

---

## Quality Guardrails for Stage 3
- **Verify every quote:** Before finalizing, confirm that every quoted snippet and number in the report matches the manuscript verbatim.
- **No empty advice:** Replace generic phrases like *"strengthen the discussion"* or *"add more baselines"* with specifics like *"add a comparison against XGBoost and LightGBM on the exact same 5-fold patient-stratified split and report paired DeLong test p-values for AUROC."*
- **Zero fabricated data:** If a rewrite fixes a statistical omission, insert `[AUTHOR TO INSERT: exact metric + how to compute it]` rather than making up numbers.
