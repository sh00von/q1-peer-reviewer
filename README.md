# q1-peer-reviewer

A multi-agent Q1 academic peer-review skill for AI coding agents. It simulates a rigorous 3-stage top-tier journal review pipeline — from **Editorial Professor desk-reject triage** to **dynamically dispatched domain-specialist Q1 peer reviewers** and **Associate Editor synthesis** — finding methodological, statistical, and framing flaws and pairing every issue with concrete solutions and draft rewrites.

## Install

```bash
npx skills add sh00von/q1-peer-reviewer
```

## How It Works (3-Stage Pipeline)

1. **Stage 1 — Editorial Professor (Editor-in-Chief) Triage & Dynamic Routing**
   - Profiles the manuscript's discipline, methodology, target Q1 tier, and applicable reporting standards (`CONSORT`, `STROBE`, `PRISMA`, `TRIPOD+AI`, `ARRIVE`, etc.).
   - Scores desk-reject risk (`Immediate` / `High` / `Medium` / `Low`) and dynamically selects **3 non-overlapping domain-specialist Q1 reviewers** tailored to the paper's topic (e.g., *ML/AI + Biostatistics + Clinical* for medical AI, or *Causal Econometrics + Empirical Robustness + Urban Policy* for economics).
2. **Stage 2 — Parallel Specialist Q1 Reviewers**
   - Dispatches all 3 specialist reviewers independently in parallel using domain-specific flaw-hunting playbooks.
   - Every critique is anchored to an exact section, table, figure, or verbatim quote, explains *why* a Q1 journal would penalize or reject over it, and provides a concrete fix.
3. **Stage 3 — Associate Editor Synthesis, Revision Roadmap & Draft Rewrites**
   - Produces a unified Q1 Readiness Scorecard (`/100`), deduplicated **`P0 / P1 / P2` Master Revision Checklist** (with effort estimates and verification criteria), and **Before → After** suggested rewrites for the weakest sections.
   - Enforces strict evidence integrity: never fabricates metrics, sample sizes, or p-values (uses explicit `[AUTHOR TO INSERT: ...]` placeholders when new computations are required).

## Supported Domains & Inputs

- **Disciplines:** Machine Learning / AI, Biomedical / Clinical / Public Health, Econometrics / Finance / Policy, Physical Sciences / Materials / Engineering, Systems / Security / Software Engineering, Systematic Reviews / Meta-Analyses, Social Sciences / Mixed-Methods, and interdisciplinary hybrids.
- **Formats:** `.tex`, `.md`, `.txt`, `.pdf`, `.docx`, or pasted manuscript text.

## Repository Structure

```text
q1-peer-reviewer/
├── README.md
├── LICENSE
└── skills/
    └── q1-peer-reviewer/
        ├── SKILL.md                             # 3-stage multi-agent orchestration instructions
        └── references/
            ├── editorial-triage-and-routing.md  # Desk-reject rubric & dynamic specialist dispatch matrix
            ├── specialist-reviewer-playbooks.md # Domain-specific Q1 flaw-hunting checklists
            └── report-and-rewrite-templates.md  # Scorecard, P0/P1/P2 roadmap & rewrite templates
```

## License

MIT
