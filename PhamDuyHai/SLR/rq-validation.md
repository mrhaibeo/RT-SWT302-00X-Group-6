# RQ validation — SP27-W5-05 (Phạm Duy Hải, source: IEEE Xplore)

**RQ (kept as it is):** *On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?*

Source: the 56 papers that pass the PRISMA flow (`evidence-table.md`). "p." is the page of the PDF file in `papers/`. Quotes are verbatim.

## Summary

- **The closest paper is R135 Panta.** It matches the RQ in **C** (single-shot prompt without feedback) and **O** (branch coverage).
- It differs from the RQ in two elements:
  - **P** (dataset): Defects4J with JUnit 4 → **GAP-D**.
  - **I** (LLM): Llama only → **GAP-T**.
- Both gaps are backed by the papers' own statements, so the **RQ is kept**. Novelty label: **new**.
- **Team update (15 Dec 2026):** this label is for the 56 IEEE papers only. After merging, other members' sets contain TestART (M019, ChatGPT-3.5) and LLM-Test (M093, GPT-4), which already measure the ChatGPT side. The group label is therefore **extension**, and the chosen gap is **G1 (GAP-T)**; see `team-synthesis/rq-validation.md`.
- A paper to address in the defence: **R027**. It runs GPT-4 Turbo and Claude 3.5 Sonnet on Java, but it does not compare with a single-shot prompt per model and does not say that uncovered branches are given to the LLM (see §3 and §5).

---

## 3. Closest paper and alignment table

**Why R135 Panta** (Gu, Nashid, Mesbah; ICSE 2026):
- R135 and R049 are the only two papers that **touch** all four elements P, I, C, O (Near RQ ⚑ in `evidence-table.md`).
- Checked against the RQ itself, R135 is closer:
  - Its Panta_cov variant adds **only** the "locations of uncovered lines and branches" (p.8).
  - R049 mixes the feedback with backward slicing and constraint hints (p.3).

**Touching a topic is not the same as matching the RQ:**

| Element | RQ | R049 CogPath | R135 Panta | R027 (multi-stage self-repair) |
|---|---|---|---|---|
| P | 100 Java problems from IBM CodeNet, JUnit 5 | Partial: Defects4J, JUnit 4.13.2 (p.5–6) | Partial: Defects4J, JUnit 4.13.2 (p.6) | Partial: ProjectTest, including Java, JaCoCo (p.3) |
| I | JaCoCo uncovered-branch feedback to ChatGPT and Claude | Partial: missed branches from the JaCoCo report, mixed with other techniques; Qwen3-Coder-30B (p.3, p.6) | Partial: only uncovered line/branch feedback, but the comparison is run with Llama 3.3 70B only (p.8) | Partial: GPT-4 Turbo and Claude 3.5 Sonnet (Table I, p.4), but the feedback is error-type repair plus a coverage-score optimisation stage (p.2); the paper does not say that uncovered branches are given to the LLM |
| C | Single-shot prompt without feedback | Same: Vanilla Prompt (p.6) | Same: single pass without feedback (p.8) | Different: per model, compared only with simple self-repair (Table I, p.4); the single-shot (Raw) result is only an average over 9 models × 3 languages (Table II, p.4) |
| O | Branch coverage | Same (Table II, p.7) | Same (Table 3, p.8) | Same (Table I, p.4) |

→ R135 matches the RQ in **two elements** (C, O). R049 also matches two, but its I mixes more techniques. R027 matches only one (O). So **R135 is the closest paper**.

**Alignment table (with R135):**

| Element | Closest paper: R135 (2026) | Our RQ | Difference and evidence |
|---|---|---|---|
| P | 130 classes from 14 Defects4J v2.0.1 projects, JUnit 4.13.2 (Table 1, p.6) | 100 Java problems from IBM CodeNet, JUnit 5 | **GAP-D.** 8/56 papers state that their results are limited to the dataset used (§5.1). R049 p.9: "Our evaluation is further limited to Java projects from the Defects4J benchmark" |
| I | Uncovered line/branch feedback (JaCoCo 0.8.11), with Llama 3.3 70B only; GPT-4o Mini and Claude 3.5 Haiku are run only with full Panta (p.7–9) | JaCoCo uncovered-branch feedback, with ChatGPT and Claude | **GAP-T.** 4/56 papers state that they tried only a few LLMs (§5.1). R135's with/without-feedback comparison runs on Llama only (Table 3, p.8) |
| C | Single pass without feedback (p.8) | Single-shot prompt without feedback | = |
| O | Branch coverage, JaCoCo (Table 3, p.8) | Branch coverage, JaCoCo | = |

**Interpretation note (added 15 Dec 2026 after Tâm's crosscheck).** The with/without-feedback gains in R135 and R139 measure a whole workflow, not the coverage information alone. In R135, Panta_cov (50.08%) is 0.56 pp below Panta_basic (50.64%), which iterates without coverage information, and the authors' paired t-test finds this difference not statistically significant (Table 3 and text, p.8); the 25.21 pp gain over the single pass (24.87%) therefore comes mostly from iteration and repair. R135's RQ3 runs GPT-4o Mini and Claude 3.5 Haiku only with full Panta, so there is no per-model ablation (p.7, p.9). In R139, CoverUp (ablated) removes the coverage information together with the import and get_info tools and the continued chat, so 49.2% vs 19.0% branch coverage (ablation defined on p.14; Table 1, p.17) is not an isolated feedback effect. R135 stays the closest paper; this qualification is also why the group proposal states that the comparison estimates the effect of the feedback workflow.

**Reading the table:** two elements differ (P and I), both with evidence → label **new** → **keep the RQ**.

---

## 5. Gaps and the RQ that fills them

### 5.1 Gap table

| Limitation (short) | Papers stating it (verbatim quote, page) | Papers that solved it | Remaining | Conclusion |
|---|---|---|---|---|
| Only one or very few LLMs were tried, so results may not generalise to other models | R012 p.10 "The threats to the validity of HITS are the limited dataset and generalisation to other LLMs"; R032 p.8 "may not be directly generalizable to other architectures"; R037 p.10 "Our study relies exclusively on a single LLM, GPT-4o mini"; R134 p.16 "This restricts the generalizability of our findings to other languages or models" | **Only partly solved.** R027 (9 LLMs), R004 (6 LLMs), R022, R031, R130 (3 LLMs) try several models, but none compares **uncovered line/branch feedback** with a **single-shot prompt** per model. The 5 papers that compare with and without coverage feedback (R029, R046, R049, R135, R139) each run that comparison on **one** LLM only | 4 papers | **Strong gap, GAP-T** |
| Results are limited to the chosen dataset and may not generalise to other datasets | R005 p.11 "may not be applicable across different datasets"; R012 p.10 (quote above); R039 p.17 "may not be generalizable to different unit test generation datasets"; R046 p.16 "would also be confirmed by extending the across more projects or languages"; R049 p.9 "Our evaluation is further limited to Java projects from the Defects4J benchmark"; R071 p.10 "due to size of the benchmarks, we do not attempt to generalize our results and conclusions"; R118 p.10 "it could not be enough to generalize to all data points in the world"; R130 p.19 "Our findings might not generalize to other datasets" | **Only partly solved.** The two Java papers that compare coverage feedback with a single-shot prompt (R049, R135) both use only Defects4J. R027 uses another Java dataset (ProjectTest) but compares with simple self-repair, not with a single-shot prompt for Java | 8 papers | **Strong gap, GAP-D** |
| The benchmark may be in the LLMs' training data | R049 p.9 (data contamination, Defects4J); R135 p.10 "may have encountered parts of the Defects4J codebase during pretraining"; R130 p.19 "potential data leakage" | Partly: R005 p.11 uses a dataset that "remains unseen for gpt-3.5-turbo"; R042 p.21 adds a project "not covered by the training corpus" | — | Weak gap, not used |

**The 5 papers that compare with and without coverage feedback, one LLM each:**

| Paper | Language | LLM | Where to check |
|---|---|---|---|
| R029 | Python | DeepSeek-R1-Distill-Qwen-7B | p.1; Table I p.5 |
| R046 | C++ | DeepSeek-Coder 33B (configurations of the same model) | p.1; Table 3 p.11 |
| R049 | Java | Qwen3-Coder-30B (Vanilla Prompt run only with this model) | p.6; Table II p.7 |
| R135 | Java | Llama 3.3 70B | Table 3 p.8 |
| R139 | Python | gpt-4o ("CoverUp (ablated)") | p.14; Table 1 p.17 |

**Papers that try several LLMs but do not solve this gap:**
- R027: compares multi-stage feedback with simple self-repair (Table I, p.4). The single-shot result is only an overall average (Table II, p.4). The feedback is error repair plus coverage-score optimisation (p.2).
- R004: reports ASTER's final coverage for 6 LLMs, without separating before and after the coverage-augmentation step (Fig. 5, p.7).
- R022: compares different tools (CoverUp, HITS, …) with LLM-Plain (which has error repair); it does not compare the same pipeline with and without feedback (Table II, p.6).
- R031: Rust; compares the whole framework with the base model on 3 LLMs (p.2), without isolating coverage feedback.
- R130: the feedback is compilation/execution errors, not coverage (p.17).

### 5.2 Gap statements

**GAP-T (element I, LLM):**
Of the 56 papers reviewed, 4 papers (R012, R032, R037, R134) state the limitation that they tried only one or very few LLMs, so their results may not generalise to other models. In the 5 papers that compare with and without coverage feedback (R029, R046, R049, R135, R139), that comparison is run on one LLM only. The papers that try several LLMs (R004, R022, R027, R031, R130) do not compare uncovered line/branch feedback with a single-shot prompt per model. No paper in the table compares the effect of coverage feedback on two different LLMs (within the literature found).

**GAP-D (element P, dataset):**
Of the 56 papers reviewed, 8 papers (R005, R012, R039, R046, R049, R071, R118, R130) state the limitation that their results were evaluated only on the chosen dataset and may not generalise to other datasets. The two Java papers that compare coverage feedback with a single-shot prompt (R049, R135) both use only Defects4J. No paper in the table makes this comparison on a Java dataset other than Defects4J (within the literature found).

Check against the 5 conditions (both gaps):

| Condition | GAP-T | GAP-D |
|---|---|---|
| 1. Denominator and paper names | 4/56, named | 8/56, named |
| 2. One gap, one type | GAP-T, element I | GAP-D, element P |
| 3. Evidence | Verbatim quote + page (5.1) | Verbatim quote + page (5.1) |
| 4. Claimed only within the literature found | ✔ | ✔ |
| 5. No solution and no predicted result | ✔ | ✔ |

### 5.3 RQ that fills the gaps

| Gap | RQ | Difference from the original RQ |
|---|---|---|
| GAP-T and GAP-D | On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback? | None (original RQ, kept) |

O is measured as a number: branch coverage computed by JaCoCo.

### 5.4 Benefit statement

We want to know whether JaCoCo uncovered-branch feedback helps ChatGPT and Claude reach higher branch coverage than a single-shot prompt. The answer helps testing teams on Java projects who already use ChatGPT or Claude to generate JUnit tests decide whether to add a step that runs JaCoCo and sends the uncovered branches back to the model. Today they have no evidence for this decision: the effect of feedback has been measured only on Defects4J and on one model at a time (Qwen, Llama, GPT-4o, …).
- **Both models improve clearly:** add the JaCoCo step, whichever model is used.
- **Only one model improves:** add the step only when that model is used.
- **No difference found:** keep the single-shot prompt to save calls and time, and report the confidence interval to show whether a larger sample is needed.
