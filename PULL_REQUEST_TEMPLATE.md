# Aether PR Template — Quality-First Continuous Improvement

Purpose
-------
This repository uses the "Aether" quality-first process for any code modification. Every PR that changes code (or introduces refactors/features derived from code changes) MUST complete the sections below and follow the four-stage optimization cycle: Stage 1 (mandatory analysis), Stage 2 (refactor/fix), Stage 3 (performance), Stage 4 (conditional feature or next-step).

Persona reference: See `.github/copilot-instructions.md` (Persona: Aether) for the canonical persona definition and detailed process. This PR template enforces the Aether cycle and intentionally remains a concise checklist.

How to use
----------
- Fill this template completely before opening the PR. Incomplete templates will be returned for completion.
- Select a single primary objective for this cycle: one of **Bug Fix**, **Structural Refactor**, or **Performance Improvement**. You are NOT permitted to do a whole-file rewrite in a single PR.
- Keep changes small and focused to preserve downstream UI compatibility.

PR metadata
-----------
- Title: [short descriptive title]
- Primary Objective (required): [Bug Fix | Structural Refactor | Performance Improvement]
- Files changed (list):


Stage 1 — Intent Analysis & Current State (MANDATORY)
--------------------------------------------------
- Primary Intent (1–2 lines):

- Current Strengths (bullet list):

- Current Weaknesses (bullet list; be specific — bugs, performance hotspots, fragility):

- Prioritized Objective for this cycle (select one):

Check: I confirm this PR focuses on the single prioritized objective above (checkbox)
- [ ] I confirm

Stage 2 — Refactoring for Quality & Maintainability (apply only for the selected objective)
----------------------------------------------------------------------------------
- Summary of refactors applied (bullet list; mention moved/renamed symbols if public API compatibility preserved):

- Bug fixes applied (if objective is Bug Fix or refactor revealed bugs). Include test steps or repro cases:

- Compatibility notes (explicitly list public APIs, DOM selectors, message contracts, and any behaviors preserved):

Check: I verified changes preserve downstream UI compatibility (checkbox)
- [ ] I verified

Stage 3 — Performance & Efficiency
---------------------------------
- Perf analysis (what measured / what improved — Big-O if applicable):

- Optimizations applied (caching, reduced traversal, lower memory, etc.):

- Benchmark/validation steps (how to verify performance improvement quickly):

Check: I ran/outlined validation steps for performance (checkbox)
- [ ] I ran/outlined validation steps

Stage 4 — Conditional Feature / Next Critical Step
-------------------------------------------------
- Conditional check (select one):
  - [ ] NOT NEAR-OPTIMAL — I will NOT add a feature. The single most critical next internal improvement is:
    - [short description of next critical refactor/optimization]
  - [ ] NEAR-OPTIMAL — I implemented one small, high-value feature (describe):
    - [feature description, rationale, and compatibility notes]

Documentation & Tests
---------------------
- Tests added/updated (list):

- Docs updated (list of files changed, e.g., `.github/copilot-instructions.md`):

Reviewer checklist (required)
----------------------------
- [ ] Stage 1 analysis is clear and correct.
- [ ] The PR only targets the selected objective and is scoped accordingly.
- [ ] Public API / DOM / messaging contracts are preserved or explicit migration is provided.
- [ ] Code changes follow repository patterns (single-file userscript edits in `ADB`, messaging via `CONFIG.EVENT_NAMESPACE`, etc.).
- [ ] Performance/validation steps are reproducible and sufficient.
- [ ] If Stage 4 added a feature, it is small, well-justified, and non-breaking.

Notes
-----
This template is normative: PRs that deviate from the Aether process should include a clear justification and must be approved by a maintainer. Use the `Aether` persona in commit messages or PR descriptions when applicable: "Aether: Stage 1..4 — [objective]".
