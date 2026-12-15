# RQ validation — SP27-W5-05 (Nguyễn Thái Hải, source: OpenAlex)

**Registered RQ** · *On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?*

## Summary

**Research gap.** For a fixed Java solution, how much more branch coverage can a developer expect from up to two JaCoCo-guided follow-ups, how consistently does that improvement occur, and does it differ between ChatGPT and Claude? Existing studies show that guided workflows can outperform one request. They also show that repeating generation can account for much of the observed difference. The registered question addresses the decision to adopt the workflow. Establishing what the branch information contributes on its own would require a further comparison.

This review combines a synthesis of 44 included studies with a [secondary analysis of public data from Panta](rq-check.md#25-secondary-analysis-of-panta). In those data, coverage-guided generation outperformed one pass on 111 of 130 Java classes. On 38 of those 111 classes, the advantage disappeared or reversed against basic iteration. This dependence on the comparator motivates reporting results for individual problems alongside the overall mean.

This individual review supports **contextual replication with a controlled extension across two model versions**. Under [§8 of the group protocol](../../team-synthesis/review-protocol.md), the provisional classification remains **replication** because R038 carries all four [PICO flags](../../team-synthesis/ie_criteria.md) for population, intervention, comparison and outcome. The proposed contribution is a paired estimate for each model on the same reference programs. Group synthesis, independent review and the pilot remain open.

## 3. Closest paper and alignment table

Of the 44 included records, [R038, George’s LLM-Test](https://www.eduresearchjournal.com/index.php/ijitrs/article/download/642/616/3468#page=3) is the closest match under the existing flags. The distinction between a topic match and an identical experiment affects how its results can be used.

| Element | Registered study | R038, printed pp. 54–56 | Consequence |
|---|---|---|---|
| P · Population | 100 CodeNet problems, fixed Java solutions and JUnit 5 | Four open-source Java projects, with classes as targets. JUnit version unspecified. | Different units of analysis and dependencies. |
| I · Intervention | ChatGPT and Claude, each given JaCoCo branch counts by line | GPT-4 as primary model, up to ten refinement rounds, JaCoCo, surviving PIT mutants and error repair | Several sources of guidance change together. |
| C · Comparison | One request to the same model without feedback | Zero-shot GPT-4 with a basic template and the same validation pipeline | Zero-shot specifies that no examples were supplied. The exact request count remains unclear. |
| O · Outcome | JaCoCo branch coverage of the reference solution | Average branch coverage measured with JaCoCo | The metric aligns. The aggregation and programs differ. |

[Table 2, p. 56](https://www.eduresearchjournal.com/index.php/ijitrs/article/download/642/616/3468#page=5) reports **81.5%** for LLM-Test and **74.4%** for zero-shot GPT-4. The **7.1 percentage point** difference compares the complete workflows. Section IV.B reports five repetitions, but Table 2 gives no dispersion from which to estimate the uncertainty of this difference. Section V.A calls the comparator Codex. We follow the GPT-4 label shared by §IV.B and Table 2 and retain this discrepancy as a limitation.

## 5. Gaps and the RQ that fills them

### 5.1 Gap table

**Scope and method.** The [Round 2 records](03_final_included.csv) contain 44 included studies, 27 from the OpenAlex search and 17 from snowballing. We examined the [nine studies with at least three PICO tags](rq-check.md#14-priority-counterevidence-nine-include-with-3-broad-flags) and checked specific claims against the original papers. For each comparison, we asked what the model saw, when it received that information, how often it could generate or repair tests, and which code contributed to the coverage denominator. These distinctions determine which comparisons address the same question.

Of the 28 records tagged for branch coverage, 16 also carry the Java tag. Three of those carry the coverage-feedback tag (R038, R103 and SB056). R038 alone also carries the comparison tag. The same three studies remain when analysis is restricted to the 38 records rated High in the [individual index](evidence-index.csv). However, the four-tag classification depends on how R038’s zero-shot baseline is interpreted. If the comparison required explicit evidence of a single request, its eligibility would remain uncertain. The [sensitivity checks](rq-check.md#21-original-gap-hypothesis) preserve the original tags.

We use Panta as external evidence because it reports both one-pass and iterative comparators on the same Java classes. We keep it separate from the individual screening count. Differences are calculated within studies in percentage points (pp). Pooling coverage percentages across projects, languages and generation budgets would obscure which change each study actually tested.

| Gap | Evidence in this review | What remains unresolved |
|---|---|---|
| **GAP-D · Dataset and task** | Six documented examples among 44 studies (R001, R028, R038, R056, SB022, SB056) describe limits on sample size or transfer across tasks. | How large is the paired difference on fixed, independently testable Java solutions? |
| **GAP-T · Model dependence** | Five documented examples (R001, R010, R064, SB055, SB056) discuss dependence on model selection. R096 and R103 compare multiple models. | How much does each model gain over its own baseline when the task and feedback format stay fixed? |
| **GAP-C · Comparison** | R038 and R064 change multiple components. SB015 and the external Panta study include iterative controls. | How much does the workflow improve on one request? How much would remain under a matched generation budget? |
| **GAP-M · Measurement** | R004, R014, R078, R109 and SB056 describe limits of execution, coverage or mutation measures. | What conclusions about test quality can the chosen outcome support? |

These overlapping counts are lower bounds from a targeted check. They cannot estimate how often each limitation occurs across the literature. [The evidence notes](rq-check.md#22-evidence-for-the-gap-statements) give short source excerpts and page numbers. The comparison issue is a methodological inference. The measurement issue sets a boundary on interpretation.

### 5.2 Gap statements

#### GAP-D — Transfer from project classes to individual Java solutions

A class in a library may require a particular constructor sequence, object state or external dependency before a test can reach a branch. An algorithmic solution may instead require an input at a boundary or a particular combination of values. A report that identifies a missed branch can be equally accurate in both settings while leaving very different work for the model.

This distinction matters even among Java studies. [HITS, §5.4](https://arxiv.org/pdf/2408.11324v1#page=10) excluded projects with more than 30 complex methods for budget reasons. [CANDOR, §6.2](https://arxiv.org/pdf/2506.02943v7#page=20) used HumanEvalJava and LeetCodeJava and identified uncertainty about programs with external dependencies. The [SANER TestForge benchmark](https://conf.researchr.org/details/saner-2026/saner-2026-papers/38/TestForge-A-Benchmarking-Framework-for-LLM-Based-Test-Case-Generation) already evaluates JUnit generation on a curated CodeNet subset using zero-shot, few-shot and chain-of-thought prompts.

**What changes on CodeNet?** Consider an illustrative Java condition, `if (x > 0 && y == 0)`. The suites containing only `(1, 0)` and only `(1, 7)` can produce the same counts of missed and covered branches at that line, even though each misses a different outcome of the second comparison. Both still need a case such as `(0, 0)` to exercise short-circuit evaluation. The counts locate a decision. The source and the existing tests help the model infer which input to try next.

This distinction separates three kinds of guidance. [JaCoCo’s report format](https://github.com/jacoco/jacoco/blob/master/org.jacoco.report/src/org/jacoco/report/xml/report.dtd#L59-L78) supplies execution counts by line. [Seed&Steer, §3.3](https://arxiv.org/pdf/2507.17271#page=4) derives conditions from static analysis before execution. [Panta, §3](https://arxiv.org/pdf/2503.13580v2#page=5) adds path selection to guide generation. A result obtained with explicit path information need not transfer to a prompt that supplies counts alone. Seed&Steer is used here only to distinguish mechanisms. Its screening status remains UNSURE (R054).

The remaining uncertainty concerns the transfer of a specific feedback policy to algorithmic Java programs. Two accepted submissions for the same problem can implement different decisions. Conversely, [CodeNet, §§4–5](https://arxiv.org/pdf/2105.12655v2#page=6) documents identical problems and near-duplicate submissions. Holding one accepted implementation fixed per distinct task stabilises the branch denominator. It also bounds the conclusion to those implementations and harnesses. Generalisation to industrial classes with complex object state would require a separate sample.

#### GAP-T — Variation in the response to feedback

A model can achieve higher final coverage yet gain less from feedback because its initial suite already covers most branches. Comparing the final scores of ChatGPT and Claude would mix initial ability with response to guidance. [R096, Table V](https://www.svedbergopen.com/index.php/ijaiml/article/download/1637/1058#page=9) compares both model families on Java under three prompt strategies. It measures coverage after execution. Its comparison does not estimate the effect of returning missed-branch counts to each model.

The [TestDecision pilot, §2.2 and Table 1](https://arxiv.org/pdf/2604.01799v2#page=4) illustrates why the distinction matters. Each suite contained five tests for a Python function. A single call requested all five tests together. Blind iteration generated one test at a time and retained previous tests. Guided iteration also supplied information about uncovered lines and branches. The last two columns show differences calculated from the published scores.

| Model | Single call | Blind iteration | Guided iteration | Guided − single | Guided − blind |
|---|---:|---:|---:|---:|---:|
| Qwen2.5-Coder-7B | 38.77% | 43.52% | 43.49% | +4.72 pp | −0.03 pp |
| CodeLlama-7B | 35.92% | 39.03% | 39.05% | +3.13 pp | +0.02 pp |
| Llama-3.1-8B | 38.51% | 38.47% | 41.05% | +2.54 pp | +2.58 pp |

All three guided scores exceed their single-call baselines. Against blind iteration, the differences are close to zero for two models. For Llama-3.1-8B the larger coverage difference coincides with a drop in syntax correctness from 96.52% to 90.51%. These descriptive results motivate reporting both coverage and validity. They cannot predict the response of either target model on Java.

**The unresolved quantity is the difference in gains.** For each model, the relevant baseline is that same model generating tests once on the same solution. Subtracting the two resulting gains answers whether the workflow changes coverage more for one version than for the other. This also makes a ceiling effect visible. A model starting at 95% has at most five percentage points available, even if it can solve every remaining input constraint. Report initial coverage, remaining branches and absolute gains together. The proposed study can estimate variation between two fixed versions. It cannot establish a general property of either model family.

#### GAP-C — Extra attempts and the information in feedback

R038 bundles branch feedback, surviving mutants and error repair. The observed 7.1-point difference therefore leaves two explanations open. A model may explore additional inputs simply because it receives more requests. Alternatively, the coverage report may direct those attempts towards decisions it would otherwise miss. A useful comparison must separate these explanations as far as the data permit.

**Secondary analysis of 130 Java classes.** [Gu, Nashid and Mesbah, Table 3](https://arxiv.org/pdf/2503.13580v2#page=8) report a single pass, basic iteration and iteration with uncovered line and branch locations. The respective mean branch coverages are 24.87%, 50.64% and 50.08%. Using the authors’ [class-level data](https://github.com/PANTA-TestAutomation/Panta/blob/e8e0c679263b27b9e5bf590110827f4beadc52ce/evaluation/data/coverage_statistics.csv), we paired the three scores by project and class before calculating the following contrasts.

| Guided generation compared with | Mean difference | Median difference | Higher | Tied | Lower |
|---|---:|---:|---:|---:|---:|
| One generation pass | +25.21 pp | +21.32 pp | 111 | 13 | 6 |
| Basic iteration | −0.56 pp | +1.43 pp | 73 | 9 | 48 |

The second row explains why a mean close to zero can be misleading on its own. Where guided generation scored higher, the mean gain was 13.07 points. Where it scored lower, the mean loss was 21.39 points. The larger losses outweighed the more frequent gains. Even among the 111 classes with an advantage over one pass, 34 scored below basic iteration and four tied it. In other words, changing the comparator removed the apparent advantage in **38 of 111 cases (34.2%)**.

The aggregate finding also depends on project composition. Giving each of the 14 projects equal weight yields −0.48 points. Leaving out one project at a time gives estimates from −1.33 to +0.07 points. These are descriptive sensitivity checks. The authors report one run per class, adaptive stopping and repair. The data cannot separate stable class differences from variation across generations or establish equal spending across conditions. The [reproduction notes](rq-check.md#25-secondary-analysis-of-panta) give the exact fields, calculations and limitations.

**Why the comparison remains open.** The full Panta workflow reaches 60.83% after adding path selection and related analysis. Its four-model comparison evaluates that full workflow. The component comparison uses Llama 3.3 70B. Neither provides separate estimates of the incremental value of branch counts for ChatGPT and Claude. Similarly, [R103, Fig. 1 and Table II](https://arxiv.org/pdf/2601.09695v2#page=4) reports 35.33% for method-level LLM-Plain and 25.11% for CoverUp with GPT-4o-mini. The plain method permits up to five error-repair rounds. Calling it a one-request baseline would change the meaning of the observed difference.

For the registered study, the most defensible claim concerns how much a developer gains by adopting the full guided workflow. A separate, approved comparison against iteration with the same generation opportunities and no coverage information would address the narrower question of attribution.

#### GAP-M — What branch coverage can establish

A JUnit test can execute both outcomes of a condition yet check only that the method returned a value. An incorrect return value could go undetected. [R014, §9](https://doi.org/10.1111/exsy.70401) discusses this limitation of branch coverage. [SB056, Table 1](https://arxiv.org/pdf/2506.02943v7#page=14) illustrates it on LeetCode-Medium. CANDOR obtained lower branch coverage than EvoSuite (94.9% versus 95.9%) but a higher mutation score (93.9% versus 84.5%). The reported branch difference was not statistically significant. Neither measure establishes performance against real faults.

Suite size introduces an additional ambiguity. In an earlier study of 31,000 suites across five Java systems, [Inozemtseva and Holmes (ICSE 2014)](https://www.cs.ubc.ca/~rtholmes/papers/icse_2014_inozemtseva.pdf#page=1) found only a low to moderate association between coverage and mutation-based effectiveness after accounting for the number of tests. This background study lies outside the review window. In our setting, extra requests can increase the number of tests. Recording the final number of distinct executable tests alongside the number of calls helps explain how a workflow achieved its score.

[CoverUp, §4.6 and Fig. 18](https://arxiv.org/pdf/2403.16218v4#page=19) illustrates a second possibility. Removing coverage guidance left the final coverage relatively close, yet the model generated 11,222 test functions compared with 7,366 under the complete workflow. The authors counted generated test functions. Measuring API use requires separate request logs. The finding motivates recording both the work generated and the fraction that reaches a previously missed branch. Two workflows with similar coverage may differ considerably in execution and review effort.

The primary outcome therefore remains **the share of instrumented branches executed on the reference solution**. Compilation, execution, assertion validity and cost help explain that outcome. Claims about defect detection would require separate evidence.

### 5.3 RQ that fills the gaps

**Research gap statement.** The reviewed evidence leaves uncertain the magnitude, consistency and cost of the branch-coverage change when a developer adds at most two rounds of line-level JaCoCo feedback to one JUnit 5 generation request. The missing comparison is a paired estimate for each of two specified model versions on identical accepted Java implementations, under a common rule for failed and unusable tests. The ability of a workflow to improve coverage on average and the frequency with which it improves an individual program are distinct outcomes. The Panta reanalysis shows why both matter.

The registered question addresses this decision within the selected CodeNet sample.

> On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

**Planned comparison.** Each model receives the same initial prompt in two conditions. S stops after one request. G permits at most two additional requests informed by the source line, covered and missed branch counts and the tests already produced. Both conditions use the same submission, model version, harness, per-call limits and validation policy. Each condition starts in a fresh session so that neither can reuse the other’s tests. Within G, record the score after every round to show when an improvement first occurred.

For each problem and model, average the three planned repetitions within each condition. Subtract the S average from the G average. The primary estimate is the mean of these differences, weighting each eligible problem equally. Report the median, interval estimate, number of valid pairs and counts of gains, ties and losses. The [analysis plan](rq-check.md#24-estimates-and-interpretation) distinguishes failed generation from missing measurement and specifies a direct comparison of model-specific gains.

### 5.4 Benefit statement

A developer deciding whether to automate feedback needs to know where it helps and what the extra requests buy. The following interpretations are conditional on future results.

| Possible finding | Defensible interpretation |
|---|---|
| Positive mean, positive median and improvements across many tasks | The workflow may have broad practical value if uncertainty and cost meet the agreed criteria. |
| Positive mean driven by a small subset of large gains | A universal recommendation would hide concentration of benefit. Report which tasks contributed and validate any proposed selection rule on new tasks. |
| A small mean accompanied by large gains and losses | Average performance conceals variability. Examine failure rates, available branches and the distribution of paired differences. |
| Higher coverage only after unusable generations are removed | The apparent advantage depends on successful generation. Report end-to-end results alongside the restricted comparison. |

The study can inform a choice between prompting workflows for a fixed set of Java solutions. An isolated effect of the feedback information, general superiority of one model family and improved detection of real defects each require additional evidence.

## Feasibility and decision

| Gate | Assessment | Evidence needed before approval |
|---|---|---|
| A — Value and testability | The two-condition comparison directly addresses the workflow decision. | Agree on the smallest worthwhile gain and maximum acceptable cost before seeing outcomes. |
| B — Feasibility | Pending | Verify the 100 problem and submission IDs, two model versions, API access, budget, JaCoCo reports and a 5–10-problem pilot. |

The planned upper bound is 100 problems × 2 models × 3 repetitions × (1 single-shot call + up to 3 guided calls) = **2,400 generation calls** before retries. The optional control is outside this estimate. The group and lecturer have yet to approve the final design. The [feasibility review](rq-check.md) records the assumptions behind this estimate.

*Individual synthesis updated 15 December 2026 against [the repository snapshot](https://github.com/mrhaibeo/RT-SWT302-00X-Group-6/tree/8e70d1fbe144ab4e5588e2fbca92727907aa96be/NguyenThaiHai/SLR). The [search log](search-log.md) records the supplementary checks. The [crosscheck](crosscheck.md) remains pending, and 86 records remain UNSURE. The Panta calculations reuse public observations from prior research. The proposed CodeNet experiment has not been run.*
