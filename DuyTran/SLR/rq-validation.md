# RQ validation — SP27-W5-05 (Trần Đỗ Thái Duy, source: Semantic Scholar)

**Registered RQ** · *On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?*

## Summary

**Research gap.** For a fixed Java solution, how much more branch coverage can a developer expect from up to three JaCoCo-guided follow-ups, how consistently does it occur, and does the gain differ between ChatGPT and Claude? The papers read show that coverage-guided workflows can beat a plain prompt on Java, but their baselines change several things at once (repair, path analysis, mutation feedback), they were run on Defects4J-style projects or small benchmarks, and Claude is paired with a feedback loop in only one of them. The registered question addresses the decision to adopt the workflow. What the branch information contributes on its own needs a further comparison.

This review combines a synthesis of 64 included papers (51 from Semantic Scholar, 13 from snowballing the seed Panta) with a supplementary web search of 2026-12-15. The details are in [rq-check.md](rq-check.md). It supports a **contextual replication with a controlled extension across two model versions**. The provisional classification remains **replication**, because R011 (TestART) and R014 (Panta) both carry all four PICO flags. The proposed contribution is a paired estimate for each model on the same reference programs. The group synthesis, the independent review and the pilot remain open. The PDFs were not re-opened for this version, so verbatim quotes and pages are still to be checked.

## 3. Closest paper and alignment table

Of the 64 included papers, [R011 TestART](https://doi.org/10.1145/3844945) is the closest in design (Java, coverage-guided feedback, an explicit comparison with ChatGPT-3.5 single prompting, branch coverage); [R014 Panta](https://doi.org/10.1145/3744916.3764553) is the closest in model coverage (Claude 3.5 Haiku among four LLMs). The distinction between a topic match and an identical experiment affects how their results can be used.

| Element | Registered study | R011 TestART (p.16–17) | R014 Panta (pp.6–9) | Consequence |
|---|---|---|---|---|
| P · Population | 100 CodeNet problems, one fixed Java solution each, JUnit 5 | Java: focal methods and five sub-projects of Defects4J-style projects | 14 Defects4J v2.0.1 projects, complex methods | Different units and dependencies; neither uses small standalone programs |
| I · Intervention | ChatGPT and Claude, each given JaCoCo branch counts | Coverage-guided feedback iterations plus template-based repair; ChatGPT-3.5 | Static CFG path analysis, dynamic coverage feedback, repair up to 3 attempts; Llama 3.3 70B main model | Several kinds of guidance change together; feedback content to be re-read |
| C · Comparison | One request to the same model without feedback | ChatGPT-3.5 single prompting; EvoSuite and DL baselines | Ablation of the same LLM without analysis and feedback (Table 3); SymPrompt (Table 2) | The ablation is not documented as one request |
| O · Outcome | JaCoCo branch coverage of the reference solution | Test branch and line coverage | Line and branch coverage (JaCoCo) | The metric aligns; aggregation and programs differ |

TestART reports 88.54% branch and 90.96% line coverage on five sub-projects, and about +19% in branch and line coverage over ChatGPT-3.5 (p.16–17). Panta reports +23% branch coverage over the state of the art in the abstract and higher coverage than its ablation baseline in Table 3 (p.8). No dispersion over repeated runs is extracted for either, so the uncertainty of these differences is unknown. The repository of Panta was not found in the text read.

## 5. Gaps and the RQ that fills them

### 5.1 Gap table

**Scope and method.** The [Round 2 records](03_final_included.csv) contain 64 included papers, 51 from the Semantic Scholar search and 13 from snowballing. Nine papers carry at least three PICO flags (R011, R013, R014, R024, R027, R028, R030, R042, S10); their claims were compared with the RQ element by element. For each comparison the questions were: what the model saw, when, how many requests it had, and which code counts in the denominator. Differences are within papers, in percentage points. Coverage percentages across projects and languages were not pooled.

Of the 34 papers tagged for branch coverage, 21 also carry the Java tag, six carry the coverage-feedback tag as well (R011, R013, R014, R024, R028, R042), and two (R011, R014) also carry the comparison tag. The same counts hold when only the 42 papers rated High are kept for the six; for the four-tag count, the result depends on how the baselines of R011 and R014 are read. If the comparison required explicit evidence of a single request, their eligibility would stay uncertain.

| Gap | Evidence in this review | What remains unresolved |
|---|---|---|
| **GAP-D · Dataset and task** | Seven documented examples among 64 papers (R005, R009, R010, R014, R019, R021, R042) state limits on dataset size, selection or leakage. No paper is evaluated on IBM CodeNet; only R018 mentions it. | How large is the paired difference on fixed, independently testable Java solutions from competitive-programming problems? |
| **GAP-T · Model dependence** | Five examples (R005, R014, R027, R042, R045) state dependence on one model or setting. Claude is used with a feedback loop only in R014. | How much does each of ChatGPT and Claude gain over its own single-shot baseline when task and feedback format stay fixed? |
| **GAP-C · Comparison** (weak) | R011, R014, R027, R030 and S10 have a no-feedback comparator, but with repair, path analysis or mutation feedback in the same workflow. | How much does the workflow improve on one request, and how much would remain under a matched request budget? |
| **GAP-M · Measurement** | R014, R028, R060 and R064 state that coverage does not guarantee test effectiveness, or that only line or branch coverage was measured. | What conclusions about test quality can the chosen outcome support? It is a threat to validity, not a gap of the RQ. |

These overlapping counts are lower bounds from a targeted check, not frequencies in the literature. The limitation excerpts and pages are in [rq-check.md §2.2](rq-check.md#22-evidence-for-the-gap-statements). GAP-C is a methodological inference; GAP-M sets a boundary on interpretation.

### 5.2 Gap statements

#### GAP-D — Transfer to individual Java solutions from competitive-programming problems

A class in a library may need a constructor sequence, an object state or an external dependency before a test reaches a branch. A competitive-programming solution may instead need an input at a boundary or a combination of values. A report that names a missed branch can be equally accurate in both settings and leave very different work to the model.

The Java papers read use project classes or benchmark methods: Defects4J projects (R011, R014), six projects and 393 classes (R042), HumanEvalJava and LeetCode-Java (R024, R027). R005 dropped projects with more than 30 complex methods for budget reasons (p.10). R014 and R042 state that benchmark contamination is possible (p.10). CodeNet is public too, so it does not remove contamination; it gives a different population, small programs with one accepted reference solution each. Holding one implementation fixed per problem stabilises the branch denominator and bounds the conclusion to those implementations and that harness. Industrial classes with complex state would need a separate sample.

#### GAP-T — Variation in the response to feedback

A model can reach higher final coverage and still gain less from feedback, because its first suite already covers most branches. Comparing the final scores of ChatGPT and Claude mixes initial ability with the response to guidance. R027 shows how close to the ceiling a plain LLM can be on small programs: 92.8% and 92.7% branch coverage without mutation feedback on HumanEval-Java and LeetCode-Java (Table I, p.9), so there is little room for any feedback to add.

The papers do not give the model-specific gain. R014 compares four LLMs (Claude 3.5 Haiku among them) inside one framework, but its component comparison uses one main model. R005, R027, R042 and R045 state dependence on one model or one setting. For each model the relevant baseline is that same model generating tests once on the same solution; subtracting the two gains answers whether the workflow changes coverage more for one model version than for the other. Report initial coverage, remaining branches and absolute gain together. The study can estimate variation between two fixed versions; it cannot establish a property of a whole model family.

#### GAP-C — Extra attempts and the information in feedback

The baselines in the closest papers are not single requests in the sense of the RQ: TestART adds template-based repair, Panta adds path analysis and repair, MutGen feeds back surviving mutants, and the plain-LLM baseline of R042 has an unverified request budget. A gain therefore leaves two explanations open: the model explores more inputs because it gets more requests, or the coverage report directs the requests to decisions it would miss. A useful comparison separates the two as far as the data allow. The optional blind-iteration arm of [rq-check.md §2.4](rq-check.md#24-estimates-and-interpretation) does this, and it needs PL and lecturer approval.

For the registered study, the most defensible claim is how much a developer gains by adopting the guided workflow. The narrower question of what the branch information adds needs the matched-budget arm.

#### GAP-M — What branch coverage can establish

A test can execute both outcomes of a condition and check only that the method returned something, so a wrong value can go unnoticed. R014 (p.10), R028 (p.19) and R064 (pp.14–15) state this limit of coverage as a measure of effectiveness. The primary outcome therefore stays **the share of instrumented branches executed on the reference solution**. Compilation rate, execution, assertion validity and cost help explain it. A claim about defect detection would need separate evidence with independently verified faults.

### 5.3 RQ that fills the gaps

**Research gap statement.** The reviewed evidence leaves the size, consistency and cost of the branch-coverage change uncertain when a developer adds at most three rounds of line-level JaCoCo feedback to one JUnit 5 generation request. The missing comparison is a paired estimate for each of two named model versions on identical accepted Java implementations, with a common rule for failed and unusable tests.

The registered question addresses this decision within the selected CodeNet sample.

> On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

**Planned comparison.** Each model receives the same initial prompt in two conditions. S stops after one request. G allows up to three further requests that return the source line, the covered and missed branch counts and the tests produced so far. Both use the same submission, model version, harness, per-call limits and validation, each in a fresh session. For each problem and model average the three repetitions per condition and subtract the S average from the G average. The primary estimate is the mean of these differences with equal weight per problem; report the median, a bootstrap interval, the number of valid pairs and the counts of gains, ties and losses, and compare the two models' gains directly. [rq-check.md §2.4](rq-check.md#24-estimates-and-interpretation) gives the analysis plan.

### 5.4 Benefit statement

A developer deciding whether to automate feedback needs to know where it helps and what the extra requests buy. The readings below depend on future results.

| Possible finding | Defensible interpretation |
|---|---|
| Positive mean, positive median, gains across many problems | The workflow may have broad practical value if uncertainty and cost meet the agreed criteria. |
| Positive mean driven by a few large gains | A general recommendation would hide the concentration of benefit; report which problems contributed. |
| Small mean with large gains and losses | The average hides variability; examine failure rates, available branches and the distribution of paired differences. |
| Higher coverage only after unusable generations are removed | The advantage depends on successful generation; report end-to-end results next to the restricted comparison. |

The study can inform a choice between prompting workflows for a fixed set of Java solutions. An isolated effect of the feedback information, general superiority of one model family and better detection of real defects each need additional evidence.

## Feasibility and decision

| Gate | Assessment | Evidence needed before approval |
|---|---|---|
| A — Value and testability | The two-condition comparison addresses the workflow decision directly; metric, comparison and H0/H1 are testable; the effect size and N are △. | Agree on the smallest worthwhile gain and the maximum acceptable cost before seeing outcomes; set the threshold from a pilot. |
| B — Feasibility | Pending (3 △: dataset, API cost, code base; skills and time [team]) | Verify the 100 problem and submission IDs, two model versions, API access and budget, JaCoCo reports, and a 5–10-problem pilot. |

The planned upper bound is 100 problems × 2 models × 3 repetitions × (1 single-shot call + up to 3 guided calls) = **2,400 generation calls** before retries; the optional control adds up to 1,800 calls. With 100 paired problems the study detects a standardised effect of about 0.31 (two tests, α = 0.025, power 0.8). The group and the lecturer have not yet approved the final design.

*Individual synthesis updated 2026-12-15. The [search log](search-log.md) records the supplementary checks. No PDF was re-opened for this version, no pilot has been run, and the proposed CodeNet experiment has not been run.*
