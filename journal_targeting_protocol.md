# Journal-Targeting Protocol for Economics Manuscripts
Prepared 12 November 2026. 

---

## Part I. Core logic

Picking an outlet is a matching problem with three filters, applied in this order:

1. **Contribution size, meaning how far the paper moves the frontier.** The Contribution Evaluation Protocol you already have (Theory / Empirical / Theory+Calibration, Step 4 score) tells you how high you can realistically aim. Aiming above that score mostly costs time: top journals desk-reject most submissions, and the main reason given is "contribution not sufficient for this journal", not technical error.
2. **Audience, meaning who has to care.** A journal is a community of readers and referees. The useful question is not "which journal is best?" but "which community is already arguing about the question my paper answers, and where do they publish?" Your own reference list and your closest competitors' publication records show this better than any ranking does.
3. **Constraints, meaning what you can afford.** These are time to a decision, your institution's evaluation list (for example a university journal-tier list, ABS/AJG, or SSCI status), article processing charges (APCs), length and format limits, and whether a paper needs a quick placement (job market, tenure clock, grant reporting).

A journal is the right outlet when all three filters line up. Most "marginal contribution" rejections happen because filter 1 was skipped, so the paper went to a journal whose contribution bar sat well above where the paper actually was.

---

## Part II. The protocol (any manuscript)

### Step 0. Readiness gate (do this before choosing any journal)

Submitting a draft that isn't finished wastes a rung on your submission ladder, and editors notice. Every item should be ticked before Step 1:

| # | Check | Pass criterion |
|---|---|---|
| 0.1 | Single headline contribution | You can state it in one sentence of 25 words or fewer, with no "and" joining two separate results |
| 0.2 | Literature engagement | At least 25–40 references for a field journal, including the 5–10 closest papers, each with a sentence explaining how yours differs |
| 0.3 | Internal consistency | Notation, numbers and claims agree between abstract, intro, body and tables |
| 0.4 | Compile hygiene | No "??" cross-references, placeholders ("[Affiliation]", "[Author to confirm]"), or broken symbols |
| 0.5 | Robustness / proofs complete | Every proposition has a proof, every calibration target has a source, every estimate has an uncertainty measure |
| 0.6 | Replication package | Code and data run from a clean start (more and more journals require this at acceptance) |

### Step 1. Define the audience from the paper itself

1. Write the **"who cites this?" sentence**: *"A researcher working on ___ would cite this paper in their introduction when stating ___."*
2. Choose your **primary JEL code**, meaning the one the editor will use to route the paper. Your secondary codes describe the method. They do not decide the audience.
3. Choose the **conversation**: list the 3–5 papers your contribution most directly extends, corrects or competes with. These are your "anchor papers".

### Step 2. Collect revealed-preference evidence on where the conversation is published

This step identifies the relevant literature and the outlets that publish it.

1. **Count where your own references were published.** Tally the journals in your reference list. A journal you cite several times is one whose readers already know your conversation. A journal you never cite is a weak target, and if you still want it you need to find and engage its recent papers.
2. **Look forward from your anchor papers.** Collect papers from the last 5 years that cite your anchor papers, using Google Scholar's "cited by" or a literature search, and tally the journals they appeared in. This shows where the conversation is published now, which matters more than where it was published 20 years ago.
3. **Look at competitors.** Find the 5–10 authors closest to your topic and note where they placed their last 2–3 papers of a similar type (theory, empirical or quantitative).
4. **Check the editors.** For each candidate journal, look up the current editors and co-editors. You want at least one whose own research is on your topic. If no editor works in your area, the paper is likely to be desk-rejected as "not a fit".
5. **Count recent similar papers.** In each candidate journal's last 3 years, count papers of the same type (method) on a related topic. Zero is a red flag even when the scope statement appears to cover you. Three or more is a strong green light.

### Step 3. Build the long list and tier it

Put 8–12 journals into four bands. Assign the bands from your Contribution Evaluation score, not from how much you'd like to publish there:

| Band | Definition | Typical share of the list |
|---|---|---|
| **Stretch** | Contribution bar slightly above your current score; worth one try only if the paper is fully polished and turnaround is fast | 1–2 |
| **Target** | Bar matches your score; strong audience match from Step 2 | 3–4 |
| **Solid** | Bar below your score; reliable, reputable field journals | 2–3 |
| **Fallback** | Respectable outlets with broad scope that you'd still be glad to publish in | 1–2 |

Rough guide for economics: general-interest top five (AER, Econometrica, JPE, QJE, REStud), then top field and second-tier general journals (e.g., JEEA, EJ, REStat, AEJs, JET, JPubE, JIE, JDE, RAND), then strong field journals, then broad-scope or regional journals. Use your institution's list to place journals precisely, because the lists disagree with each other.

### Step 4. Fit-scoring matrix

Score each journal on the long list from 0 to 2 on each criterion. The first four are weighted ×2 because they decide desk rejection.

| Criterion | 0 | 1 | 2 | Weight |
|---|---|---|---|---|
| A. Scope statement covers question and method | No | Implicitly | Explicitly | ×2 |
| B. Recent similar papers (last 3 yrs) | 0 | 1–2 | ≥3 | ×2 |
| C. Editor/co-editor in your area | None | Adjacent | Direct | ×2 |
| D. Contribution bar vs your score | Far above | Slightly above | At or below | ×2 |
| E. Your references cite this journal | 0 | 1–2 | ≥3 | ×1 |
| F. Format fit (length, appendix policy, notes vs articles) | Major cut needed | Minor | Fits | ×1 |
| G. Time to first decision / desk-reject speed | Slow (>6 m) | Moderate | Fast (<3 m) | ×1 |
| H. Cost (APC, submission fee) vs your budget | Unaffordable | Waiver needed | Free/affordable | ×1 |
| I. Counts in your evaluation list | No | Lower tier | Target tier | ×1 |

Maximum score is 26. Drop any journal that scores **0 on A, C or D**, whatever its total.

### Step 5. Verify the current facts (one session per paper)

For each of the top 5 journals, open the journal's own pages (Aims & Scope, Guide for Authors, editorial board) and record:
- whether the scope wording still covers you, and the current editors;
- length limits, abstract and keyword rules, and whether a submission fee or APC applies (several Elsevier and Springer economics titles have recently switched to full open access, so check this every time);
- data and code policy;
- current rankings in your institution's list and in SJR/JCR.

Also look out for:
- **predatory or "fast-track" outlets**: guaranteed timelines, unsolicited invitations, APC-first models with no recognisable editorial board;
- **sponsored or supplemental issues**: some legitimate journals offer paid fast publication in sponsored issues (EJPE says so on its own scope page). Check how your evaluation committee treats these before using them.

### Step 6. Plan the submission ladder

1. Order the journals by **fit score within band**: one Stretch attempt (optional), then Target journals in descending score, then Solid.
2. **Decision rules:**
   - *Desk reject:* read the letter for a reason. If it says "not a fit", move one journal sideways within the same band. If it says "contribution insufficient", move down one band.
   - *Reject after review:* **revise before resubmitting anywhere.** The next journal may draw on the same small pool of referees.
   - *R&R:* stop the ladder and treat the revision as the top priority.
3. **Rung limit:** after three rejections in the same band, rerun your Contribution Evaluation score. It is probably lower than you think, or the paper needs reframing.
4. **Time budget:** set a date by which the paper must be accepted somewhere, and work backwards to decide how many Stretch attempts you can afford.

### Step 7. Tailor the paper to the journal

- **First two paragraphs of the introduction:** frame the question in the vocabulary of the target journal's audience. The same model can be "political economy of redistribution" for EJPE or "multiplicity and hysteresis in a dynamic system" for JEDC.
- **Engage the journal's recent papers** in your literature section, but only those you really build on.
- **Cover letter (about 150–250 words):** the question, the headline result, why *this journal's* readers specifically, and 3–5 suggested referees with no conflicts.
- **Abstract:** put the contribution in the first two sentences. Editors decide on desk rejection from the abstract, the introduction and the cover letter.

### Step 8. Log and learn

Keep a submission log with these columns: journal, date, decision, days to decision, the main reason given, and changes made afterwards. After 5–10 submissions across papers, the log will tell you how well calibrated your own scoring is.

---

## Part III. Notes by paper type

| Issue | Theory | Empirical | Theory + calibration/simulation |
|---|---|---|---|
| What the editor screens on first | Generality and economic insight of the result. "Is this a new mechanism or a new parameterisation?" | Identification credibility and the importance of the question | Whether the quantitative part answers a question the theory alone cannot |
| Natural homes | JET, Theoretical Economics, Economic Theory, GEB, J. Math. Econ., and field journals' theory sections | Field journals by topic (JPubE, JDE, JIE, JLE, J. Pop. Econ., etc.) | Field journals plus JEDC, Review of Economic Dynamics, Macroeconomic Dynamics, Quantitative Economics |
| Common mismatch | Sending applied-flavoured theory to pure-theory journals (insight judged "too specific") or to policy journals (math judged excessive) | Sending descriptive correlations to journals that require causal identification | Calibration seen as decorative ("illustrative numbers"). Fix this by stating which data moments the model is disciplined by and what counterfactual it delivers |
| Framing lever | Lead with the mechanism and the general theorem, and put the application second | Lead with the question and the identification strategy | Lead with the quantitative question ("how large is…") and show the theory is needed to answer it |

---


---

## Part IV. One-page checklist (copy for each new manuscript)

```
MANUSCRIPT: ____________________   TYPE: Theory / Empirical / Theory+Quant
Contribution score (from Contribution Evaluation Protocol): ___ / ___
Step 0  Readiness gate:     [ ]0.1 [ ]0.2 [ ]0.3 [ ]0.4 [ ]0.5 [ ]0.6
Step 1  "A researcher working on ____ would cite this when stating ____."
        Primary JEL: ____  Anchor papers: 1.____ 2.____ 3.____
Step 2  Top journals in my references: ____ / ____ / ____
        Where post-2021 citers of anchors publish: ____ / ____ / ____
        Editors in my area at: ____ / ____
Step 3  Stretch: ____  Target: ____ ____ ____  Solid: ____ ____  Fallback: ____
Step 4  Fit scores (max 26): ____=__ ____=__ ____=__ ____=__ ____=__
Step 5  Verified on ____ (date): scope / editors / APC / length / list tier
Step 6  Ladder order: 1.____ 2.____ 3.____ 4.____   Deadline: ______
Step 7  Intro reframed for journal 1? [ ]  Cover letter? [ ]  Referees? [ ]
Step 8  Log entry created? [ ]
```

---

