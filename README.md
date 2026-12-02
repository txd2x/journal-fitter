# Research Contribution Evaluation & Journal-Targeting Protocols

A structured, literature-grounded self-evaluation system designed to help researchers—particularly in economics and related social sciences—identify the strongest defensible contribution of a manuscript, map its position relative to the research frontier, and select appropriately matched journals before submitting.

By diagnosing the gap between a draft's current evidence and a target journal's significance threshold, these protocols help researchers avoid desk rejections and wasted time on unmatched outlets.

---

## Repository Structure

This repository contains three core markdown files for end-to-end manuscript evaluation and journal selection, plus a background literature synthesis:

* **`contribution_evaluation_protocol.md`** — The core five-stage evaluation framework. It guides researchers through literature positioning, contribution articulation, frontier mapping, "distance-from-significance" scoring, and gap-closing actions across three distinct tracks:
  * **Protocol A:** Pure theory papers
  * **Protocol B:** Empirical papers
  * **Protocol C:** Theory + calibration/simulation papers
* **`journal_targeting_protocol.md`** — A companion decision framework for building a calibrated submission ladder (Stretch, Target, Solid, and Fallback bands). Includes a pre-submission readiness gate, revealed-preference audience mapping, a weighted 26-point fit-scoring matrix, and a copyable one-page submission checklist.
* **`use_protocol_with_AI.md`** — A practical prompt-engineering and workflow guide for running these protocols inside AI systems (such as Claude, ChatGPT, or Gemini). Includes multi-pass evaluation prompts, paper-type add-ons, rejection-letter diagnostic prompts, and guardrails to prevent hallucinated citations or premature acceptance predictions.
* **`sufficient_contribution_insights.md`** — *(Background Reference)* The literature synthesis underlying the protocols, summarizing key insights on knowledge frontiers, the contribution continuum, novelty vs. significance, structural assimilability, and editorial gatekeeping.

---

## Quick-Start Workflow

### Option 1: Self-Evaluation (Human-Only)
1. **Assess your manuscript's contribution:** Open `contribution_evaluation_protocol.md`, select the track matching your paper type (A, B, or C), and work through Steps 1–5 to score your manuscript's distance from significance.
2. **Close critical gaps:** Implement the highest-priority analytical or framing revisions identified in Step 5 before choosing an outlet.
3. **Build your submission ladder:** Use `journal_targeting_protocol.md` to verify readiness (Step 0), identify where your target audience publishes (Steps 1–2), score candidate journals (Steps 3–4), and verify current journal policies (Step 5).

### Option 2: AI-Assisted Evaluation
1. **Prepare your input bundle:** Gather your current draft (`.pdf`, `.docx`, or `.tex`), appendices/supplements, and an explicit note on your draft's status (e.g., *early working paper*, *revised draft*). *(Note: Check co-author and institutional privacy rules and disable model training before uploading unpublished manuscripts or confidential referee reports.)*
2. **Load the governing framework:** Attach `contribution_evaluation_protocol.md` alongside your manuscript and use the prompts in `use_protocol_with_AI.md`.
3. **Run in modular passes:** Rather than relying on a single monolithic prompt, execute the five sequential passes in `use_protocol_with_AI.md`:
   * **Pass 1:** Manuscript audit (separating demonstrated results from asserted claims)
   * **Pass 2:** Literature and competitor map
   * **Pass 3:** Contribution compression (distilling one primary headline claim)
   * **Pass 4:** Frontier and significance assessment
   * **Pass 5:** Prioritized revision design
4. **Target journals last:** Once your primary contribution and evidence are stable, attach `journal_targeting_protocol.md` and run the journal-targeting prompt (Section 7 of `use_protocol_with_AI.md`).

---

## How the Protocols Were Built

`contribution_evaluation_protocol.md` was developed through a two-stage process prior to inspecting any specific author manuscripts or rejection letters:

1. **Scholarly Search & Deduplication:** Queried SciSpace (Basic and Full Text) and Google Scholar across nine core themes—including contribution thresholds for top-tier journals, knowledge-frontier definitions, marginal vs. substantial gains, novelty vs. significance, editorial/peer-review criteria, and incremental vs. transformative research. This yielded 631 raw records and 209 unique papers (including 64 highly or partially relevant works across economics, management, scientometrics, and scholarly publishing).
2. **Synthesis & Operational Design:** Synthesized conceptual themes—such as Ladik and Stewart's *contribution continuum*, Whetten's theoretical contribution criteria, Bayesian belief-updating metrics of significance, and *structural assimilability*—into an actionable five-step workflow, paper-specific rubrics, and journal-matching heuristics.

---

## Scope & Limitations

* **Comparative Decision Aid, Not a Prediction Model:** The scoring rubrics, "distance-from-significance" heuristics, and journal-tier mappings are structured aids for self-diagnosis and comparative positioning against your closest competing papers. They are not statistically estimated predictors of editorial outcomes.
* **Cross-Disciplinary Foundations:** While tailored for economics manuscripts, the underlying publishing literature draws from management, scientometrics, research integrity, and general science studies, mixing peer-reviewed articles with recent working papers and preprints.
* **Verify Current Journal Policies:** Journal scopes, editorial boards, open-access fees (APCs), and replication requirements change frequently. Always verify journal details directly on publisher websites before submitting.
