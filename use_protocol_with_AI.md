# Using the Contribution-Evaluation Protocol with Other AI Systems

## 1. What the protocol is for

Use the protocol as a **structured evaluation procedure**, not as a request for a generic summary or an acceptance prediction. The AI should help you answer five separate questions:

1. **Where does the manuscript sit in the literature?**
2. **What is its strongest defensible contribution claim?**
3. **What is the relevant research frontier?**
4. **How far is the manuscript from a contribution that is significant for the intended journal and audience?**
5. **What concrete revisions would close the gap?**

The protocol is deliberately not a binary “good paper/bad paper” test. It is a way of distinguishing a promising idea from a sufficiently demonstrated contribution and of identifying the revisions needed for a particular publication target.

## 2. Prepare the input bundle

Give the AI enough material to distinguish what the manuscript actually establishes from what it merely claims. A useful bundle contains:

### Essential files

- The current manuscript PDF or Word file.
- The reference list, preferably in the manuscript and also as a `.bib`, `.ris`, or `.csv` file if available.
- Appendices, online supplements, proofs, tables, and figures.
- A short note stating whether the manuscript is an early draft, working paper, revised manuscript, or submission-ready draft.

### Strongly recommended files

- Replication code and a README for empirical work.
- Data documentation and variable definitions.
- Calibration targets, parameter tables, and simulation code for theory-plus-quantitative work.
- Previous referee reports, editor letters, and response letters.
- The intended journal or a shortlist of possible journals.
- A one-paragraph statement of what you currently believe the main contribution is.

Do not ask the AI to infer the manuscript’s status. State it explicitly, for example:

> This is a working paper, not a finished manuscript. Treat missing robustness checks, unresolved placeholders, incomplete references, and uncertain claims as open issues rather than silently assuming that they have been completed.

If you provide rejection letters, identify whether each decision was a desk rejection, rejection after review, revise-and-resubmit failure, or a rejection based primarily on fit.

## 3. Give the AI the protocol before giving the task

Upload or paste `/home/sandbox/reports/contribution_evaluation_protocol.md` together with the manuscript. Then tell the AI to use the protocol as an evaluation framework, not as a source of facts about your paper.

A short instruction is:

> Use the attached contribution-evaluation protocol as the governing framework. Apply its five stages in order. Do not give a generic summary, an acceptance prediction, or a list of stylistic edits. Separate evidence from interpretation, identify the strongest contribution that the manuscript actually supports, map the relevant frontier, assess the distance from significance for the stated journal audience, and give prioritized actions for closing the gap. Treat the manuscript as unfinished unless I explicitly state otherwise.

## 4. Reusable master prompt

Copy and adapt the following prompt:

```text
You are evaluating an economics research manuscript using the attached
contribution-evaluation protocol. The manuscript is [THEORY / EMPIRICAL /
THEORY PLUS CALIBRATION OR SIMULATION]. Its current status is [WORKING PAPER /
DRAFT / REVISED DRAFT / SUBMISSION-READY]. The intended audience or journal is
[INSERT AUDIENCE OR JOURNAL].

Your job is diagnosis and revision guidance, not an acceptance prediction.
Apply the protocol in five stages:

1. Literature positioning
2. Contribution articulation
3. Research-frontier mapping
4. Distance-from-significance assessment
5. Actionable gap-closing plan

Follow these rules:

- Treat the manuscript as unfinished unless I explicitly say otherwise.
- Base manuscript-specific claims on the uploaded manuscript and supplements.
  Give page, section, proposition, table, figure, or equation locations whenever
  possible.
- Distinguish clearly among: (a) what the manuscript demonstrates, (b) what it
  claims, (c) what the literature appears to establish, and (d) your own
  inference.
- Do not invent papers, citations, journal policies, quotations, empirical
  estimates, proofs, data features, or results.
- If external literature access is unavailable, say so and identify the exact
  literature claims that require verification rather than fabricating references.
- Do not treat novelty as sufficient by itself. Assess importance, mechanism,
  identification or proof quality, robustness, interpretability, and audience
  relevance.
- Separate a contribution that is technically correct from a contribution that
  is likely to matter to the intended audience.
- Identify competing papers and explain whether the manuscript extends,
  distinguishes itself from, overturns, unifies, or merely repeats them.
- Do not penalize the paper merely because it is unfinished; instead label each
  issue as completed, partially addressed, missing, or not assessable.
- Do not recommend adding analyses merely because they are conventional. Explain
  what decision, mechanism, or contribution each proposed addition would support.
- Rank revision actions by expected contribution gain, evidentiary importance,
  feasibility, and priority.

Return the following structure:

A. Executive diagnosis
- One-sentence description of the paper’s research question.
- Strongest defensible contribution at present.
- Main reason the contribution may not yet clear the intended threshold.
- Overall status: promising idea, credible contribution, significant contribution,
  or not yet assessable. Explain the label.

B. Manuscript evidence
Create a table with columns:
Claim | Where it appears | Evidence currently provided | What remains unsupported | Severity

C. Literature positioning
- Core literature conversation.
- Closest papers or paper families.
- What each closest paper already does.
- The precise residual gap.
- Whether the paper’s framing is accurate, incomplete, or overstated.

D. Contribution diagnosis
Assess separately:
- question importance;
- novelty;
- conceptual or theoretical mechanism;
- empirical identification or proof;
- quantitative discipline, if relevant;
- robustness and scope conditions;
- interpretation and policy or economic meaning;
- accessibility to the intended audience.

E. Frontier map
Describe:
- the established frontier;
- the nearest frontier papers;
- the frontier movement claimed by this manuscript;
- whether the movement is incremental, substantial, integrative, or potentially
  transformative;
- the evidence needed to make that classification credible.

F. Distance-from-significance scorecard
Use a 0–4 scale for each dimension, where 0 means absent or not assessable and
4 means strong. Score only with an explanation:
- importance of the question;
- distinctiveness of the result;
- support for the central claim;
- connection to the frontier;
- robustness or validity;
- clarity of the main message;
- fit with the stated audience.

G. Prioritized revision plan
For each action state:
1. the problem it addresses;
2. the exact revision or analysis;
3. why it increases contribution rather than only polish;
4. the evidence required;
5. expected difficulty;
6. priority: essential, high-value, useful, or optional.

H. Revised contribution statement
Write:
- a one-sentence main contribution;
- a three-sentence editor-facing version;
- a cautious abstract-style version;
- claims that should be removed or softened.

I. Uncertainty and verification list
List every conclusion that depends on literature, data, code, proofs, or journal
information that you could not directly verify.
```

## 5. Run the evaluation in separate passes

A single giant prompt often produces a polished but shallow answer. Use several passes and preserve the outputs.

### Pass 1: Manuscript audit

```text
Read the manuscript as an unfinished economics paper. Extract its research
question, model or design, main results, claimed contributions, assumptions,
limitations, unresolved placeholders, and internal inconsistencies. Do not
assess journal fit yet. For every extracted claim, give its location in the
manuscript and label it demonstrated, partially demonstrated, asserted, or not
assessable.
```

### Pass 2: Literature and competitor map

```text
Identify the precise literature conversation this manuscript enters. Separate
foundational papers, closest competing papers, methodological comparators, and
papers that could be mistaken for prior versions of the same contribution. For
each paper, state what it actually contributes and the exact dimension on which
this manuscript differs. Do not invent citations. Mark any citation that needs
external verification.
```

If the AI has browsing or scholarly-search capability, require it to search using
several formulations of the research question. If it does not, supply the
relevant papers yourself and ask it to compare the manuscripts directly.

### Pass 3: Contribution compression

```text
Compress the manuscript into one primary contribution and at most two secondary
contributions. For each candidate contribution, complete this sentence:
"Relative to [closest literature], this paper shows [new result or mechanism],
using [method or evidence], which matters because [economic implication]."
Reject any candidate that is only a method, dataset, setting, or result label
unless the manuscript explains why that feature changes what economists know.
Then recommend the strongest single primary contribution and explain why the
others should be secondary or removed.
```

This pass is especially useful when a response letter or referee report says that
the manuscript has too many possible contributions.

### Pass 4: Frontier and significance assessment

```text
Map the relevant research frontier and evaluate whether this manuscript moves it.
Do not use the word "frontier" as a synonym for "recent." Identify the unresolved
question, the nearest existing answer, the limitation of that answer, and the
new knowledge produced here. Distinguish technical novelty from economically
meaningful advancement. Explain what a skeptical editor would need to see before
calling the contribution significant for the stated audience.
```

### Pass 5: Revision design

```text
Construct a revision plan that maximizes contribution gain per unit of effort.
Separate changes that alter the core contribution from changes that improve
credibility, exposition, or compliance. Rank actions as essential, high-value,
useful, or optional. For every action explain which likely objection it answers
and what new evidence would count as success.
```

## 6. Use the appropriate paper-type prompt

### A. Pure theory

Add this instruction to the master prompt:

```text
For this theory paper, evaluate the economic importance of the question, the
minimality and interpretation of assumptions, the novelty of the mechanism, the
relationship to benchmark models, the generality of the propositions, the
strength of comparative statics or characterization, and whether the results
produce a reusable insight rather than only a technically different solution.
Check whether the main theorem is stronger than the assumptions justify. Identify
which assumptions are essential, which are expositional, and which should be
relaxed, interpreted, or defended. Distinguish a new theorem from a new economic
mechanism.
```

Ask the AI to verify every proposition, lemma, and proof only if it has access to
the full mathematical text. Otherwise ask for a **proof-audit checklist**, not a
claim that the proofs are correct.

### B. Empirical research

Add:

```text
For this empirical paper, evaluate the research question, identification,
variation, data quality, measurement, sample selection, estimation, inference,
placebos, robustness, external validity, mechanism evidence, and economic
magnitude. Distinguish descriptive association, prediction, causal effect, and
structural interpretation. Do not treat a statistically significant coefficient
as a contribution without assessing identification and economic meaning.
```

Require a separate table:

```text
For every central empirical claim, list the identifying assumption, the evidence
supporting it, the most credible threat, the analysis that addresses that threat,
and what remains unresolved.
```

### C. Theory plus calibration or simulation

Add:

```text
For this theory-plus-calibration/simulation paper, evaluate the theoretical
mechanism separately from the quantitative exercise. Check parameter origins,
identification or calibration targets, degrees of freedom, normalization,
validation, sensitivity analysis, counterfactual discipline, aggregation,
simulation design, and interpretation of quantitative magnitudes. Assess whether
the quantitative exercise tests, disciplines, or merely illustrates the theory.
Flag overfitting risks when the number of free parameters is large relative to the
number of targets or observations. Require leave-one-out, out-of-sample, or
comparable validation when the paper makes predictive claims.
```

## 7. Use a separate prompt for journal targeting

Do not ask “What is the best journal?” without specifying the paper’s audience and
current readiness. Use:

```text
Using the manuscript evaluation and the attached journal-targeting protocol,
recommend a submission ladder rather than a single journal.

First identify the paper’s primary audience and the literature conversation it
serves. Then classify the manuscript as theory, empirical, theory plus
calibration/simulation, or mixed. Evaluate each candidate journal on:

1. scope and audience fit;
2. fit with the paper’s actual contribution, not its broad topic;
3. methodological and evidentiary expectations;
4. likely contribution threshold;
5. recent-paper comparability;
6. manuscript readiness;
7. format, length, data/code, and submission requirements;
8. risk that the paper will be desk-rejected for fit or contribution.

Return four bands:
- stretch target;
- realistic target;
- solid target;
- fallback or specialist outlet.

For each journal provide a fit score, the main reason for fit, the main reason
against fit, the revision needed before submission, and the evidence used. Do not
invent acceptance rates, rankings, editor preferences, or current policies. Mark
all journal information that requires checking on the journal website. Treat all
manuscripts as unfinished unless their status says otherwise.
```

A useful journal decision is not merely “Journal X is prestigious.” It is:

> “This journal is a realistic target if the paper foregrounds mechanism M, removes secondary claims, and supplies evidence E; otherwise the paper is more likely to be read as contribution type N and should move to journal band Y.”

## 8. Use rejection letters as structured evidence

Provide the manuscript that was rejected, the editor letter, the referee reports,
and your response letter together. Then use:

```text
Analyze these decision letters and reports as noisy evidence about the manuscript,
not as unquestionable truth. Classify every criticism as:

- journal fit;
- insufficient contribution or significance;
- literature positioning;
- theory or proof;
- identification or empirical execution;
- calibration, validation, or simulation;
- exposition or organization;
- missing robustness or scope analysis;
- presentation or compliance.

For each criticism state:
1. whether it is specific and actionable;
2. whether it is supported by a concrete manuscript feature;
3. whether it conflicts with another referee’s view;
4. whether it recurs across independent letters;
5. whether it requires a major redesign, a targeted revision, or only clarification;
6. whether addressing it would improve the paper for future journals or only fit the
   rejected journal.

Then produce:
- recurring signals;
- isolated opinions;
- criticisms already addressed in the response letter;
- criticisms that remain unresolved;
- a revised central contribution statement;
- a prioritized revision and resubmission plan.
```

Treat one referee’s unusual preference as weak evidence. Treat the same objection
from independent referees, or a recurring objection across journals, as a stronger
signal—especially when it points to a concrete gap in contribution, identification,
proof, or exposition.

## 9. Prevent common AI failure modes

### Hallucinated literature

Require a source table with title, authors, year, DOI or stable URL, and the exact
claim supported by each source. Ask the AI to label a source as “not verified” when
it cannot inspect it. Verify important papers independently through a scholarly
database or publisher page.

### Generic contribution language

Reject sentences such as “This paper contributes to the literature by providing
new insights” unless they name the closest literature, the new result, and why the
result matters. Require the relative form:

> Relative to what? New in what dimension? Why does that change what the audience
> can explain, measure, predict, or do?

### Overconfident journal recommendations

Do not ask the AI to predict acceptance probabilities. Ask for fit bands, reasons,
risks, and required revisions. Check current scope and submission policies on the
journal websites before submitting.

### Treating the draft as finished

Repeat the status instruction in every major prompt. Ask the AI to label issues as
completed, partial, missing, or not assessable. This prevents it from interpreting
placeholders, missing robustness checks, or unresolved references as completed work.

### Confusing polish with contribution

Require two separate lists:

- revisions that increase the paper’s intellectual contribution or credibility;
- revisions that improve clarity, organization, or compliance.

Both matter, but they solve different problems.

## 10. Recommended iterative workflow

1. **Run the manuscript audit.** Fix factual extraction errors before proceeding.
2. **Run the literature comparison.** Supply missing papers and remove hallucinated
   or irrelevant comparisons.
3. **Choose one primary contribution.** Rewrite the title, abstract, introduction,
   and conclusion around it.
4. **Run the frontier assessment again.** Check whether the revised framing is
   genuinely different from the closest papers.
5. **Run the gap-closing plan.** Implement essential and high-value actions first.
6. **Re-run the evaluation with the revised manuscript.** Ask the AI to compare
   version 1 and version 2 and identify which objections are actually resolved.
7. **Run journal targeting last.** Journal choice is more reliable after the paper’s
   primary contribution and readiness are stable.

For high-stakes decisions, run the same structured prompt in two independent AI
systems, compare their diagnoses, and investigate disagreements. Agreement is not
proof, but disagreement identifies where your framing or evidence needs closer
human review.

## 11. Minimal version for routine use

When you need a quick assessment, use this shorter prompt:

```text
Evaluate this unfinished economics manuscript using the attached contribution-
evaluation protocol. Identify the primary research question, the strongest
contribution the manuscript actually supports, the three closest literature
comparators, the precise frontier gap, and the main reason the paper may not yet
clear the intended journal’s significance threshold. Separate demonstrated results
from asserted claims. Give five prioritized revisions, each tied to a specific
objection and a measurable success criterion. Do not invent citations or treat
this as an acceptance prediction. Include page or section locations for every
manuscript-specific claim.
```

## 12. Suggested final output template

Ask the AI to finish with this compact decision sheet:

| Item | Diagnosis |
|---|---|
| Research question |  |
| Primary audience |  |
| Strongest defensible contribution |  |
| Closest literature |  |
| Exact frontier gap |  |
| Main evidentiary weakness |  |
| Most important revision |  |
| Current readiness |  |
| Suitable journal band |  |
| Claims to remove or soften |  |
| Evidence still required |  |

The final sheet should be treated as a decision aid, not as a substitute for
reading the manuscript, checking the literature, verifying proofs or code, and
using expert judgment about the intended field.

## References

- `/home/sandbox/reports/contribution_evaluation_protocol.md` — the underlying
  five-stage contribution-evaluation protocol for theory, empirical, and
  theory-plus-calibration/simulation papers.
- `/home/sandbox/journal_targeting_protocol.md` — the companion protocol for
  identifying journal fit, submission bands, readiness, and revision priorities.