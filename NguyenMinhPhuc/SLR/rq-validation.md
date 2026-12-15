## 5. Gaps and the RQ that fills them

### 5.1 Gap table

| Limitation (short) | Papers stating it / evidence in this review | Remaining | Conclusion |
|---|---|---|---|
| Dataset & task transfer (from project classes to fixed Java solutions) | R001, R028, R038, R056, SB022, SB056; HITS, CANDOR, TestForge, Seed&Steer, Panta | Paired difference on 100 fixed IBM CodeNet Java solutions with JUnit 5 | **GAP-D** |
| Model dependence & response to feedback (ChatGPT vs. Claude) | R001, R010, R064, SB055, SB056; R096, TestDecision pilot | Per-model paired gain over single-shot on the same Java solutions | **GAP-T** |
| Extra attempts vs. coverage feedback information | R038, R064, SB015, R103; Panta secondary analysis (130 Java classes) | Gain over single-shot and what holds under matched iteration / budget | **GAP-C** |
| Branch coverage limits vs. fault detection & cost | R004, R014, R078, R109, SB056; CoverUp, Inozemtseva & Holmes (2014) | Branch coverage share alongside valid test count, call count, and limits | **GAP-M** |

**Papers that compare with and without coverage feedback / iteration in this review:**

| Paper | Scope / comparator | Notes |
|---|---|---|
| R038 (LLM-Test) | Full guided workflow vs. zero-shot baseline (7.1 pp branch coverage difference) | Bundles JaCoCo branch counts, PIT mutants, and error repair |
| Panta (external secondary analysis) | Guided vs. single pass (+25.21 pp) and vs. basic iteration (−0.56 pp; advantage disappears/reverses in 38/111 cases) | 130 Java classes; shows comparator sensitivity |
| TestDecision pilot | Guided vs. single-call and vs. blind iteration across 3 models | Shows small differences vs. blind iteration and syntax trade-offs |
| R103 | LLM-Plain vs. CoverUp on GPT-4o-mini | Plain allows up to 5 error-repair rounds |

**Papers that try multiple models / systems but do not isolate this exact paired comparison:**
- R096: compares model families on Java under prompt strategies, without isolating missed-branch count feedback per model.
- R064, SB015, SB056: involve broader pipelines, multiple components, or different datasets/settings.

### 5.2 Gap statements

**GAP-D (element P, dataset & task):**
Of the 44 included studies (and 28 branch-coverage records), 6 documented examples (R001, R028, R038, R056, SB022, SB056) note limits on sample size or task transfer, while benchmarks and baselines (HITS, CANDOR, TestForge, Seed&Steer, Panta) differ in dependencies, inputs, or guidance mechanisms.

**GAP-T (element I/O per model, model dependence):**
5 documented examples (R001, R010, R064, SB055, SB056) discuss dependence on model selection, R096/R103 compare multiple models, and the TestDecision pilot shows varying gains and validity trade-offs across models.

**GAP-C (element C, comparison & extra attempts):**
Guided workflows (such as R038 and Panta) combine feedback with extra attempts or repair, and Panta's 130-class reanalysis shows that gains over single-pass generation do not always hold against basic iteration.

**GAP-M (element O, measurement & cost):**
5 documented examples (R004, R014, R078, R109, SB056) plus CoverUp and Inozemtseva & Holmes (2014) show branch coverage alone does not capture mutation/fault detection or generation/call effort.

Check against the 5 conditions (gaps):

| Condition | GAP-D | GAP-T | GAP-C | GAP-M |
|---|---|---|---|---|
| 1. Denominator and paper names | 6/44, named | 5/44, named | Named + Panta (130 classes) | 5/44, named |
| 2. One gap, one type | GAP-D, element P | GAP-T, model response | GAP-C, element C | GAP-M, element O |
| 3. Evidence | Cited studies + benchmarks | Cited studies + pilot | Cited studies + Panta reanalysis | Cited studies + CoverUp / ICSE 2014 |
| 4. Claimed only within the literature found | ✓ | ✓ | ✓ | ✓ |
| 5. No solution and no predicted result | ✓ | ✓ | ✓ | ✓ |

### 5.3 RQ that fills the gaps

| Gap | RQ | Difference from the closest prior work (R038) |
|---|---|---|
| GAP-D, GAP-T, GAP-C, GAP-M | On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback? | Evaluates paired S vs. G (up to 2 JaCoCo branch-feedback rounds) per model on 100 fixed IBM CodeNet Java solutions with JUnit 5, reporting paired differences, counts, and effort/validity context |

O is measured as a number: branch coverage computed by JaCoCo on the reference Java solution.

### 5.4 Benefit statement

We want to know whether up to two rounds of JaCoCo uncovered-branch feedback help ChatGPT and Claude reach higher JUnit 5 branch coverage than a single-shot prompt on 100 IBM CodeNet Java problems.
- **Both models improve clearly:** adopt the guided workflow for both models when cost/gain criteria are met.
- **Only one model improves:** apply the guided workflow selectively to the model that benefits.
- **No difference / mixed results:** keep the single-shot prompt to save calls, and report per-problem gains/losses and confidence intervals.
