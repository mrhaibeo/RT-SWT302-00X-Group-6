# RQ validation — SP27-W5-05 (Nguyễn Thái Hải, source: OpenAlex)

**Registered RQ** · *On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?*

## Summary

A Java developer choosing a test generation strategy faces two questions. How much does branch coverage change when one request is followed by up to two rounds of JaCoCo feedback? How much of any improvement comes from the coverage information itself? The registered comparison can answer the first question. The second requires an iterative control with the same opportunity to generate tests.

This individual review supports **contextual replication with a controlled extension across two model versions**. Under [§8 of the group protocol](../../team-synthesis/review-protocol.md), the provisional classification remains **replication** because R038 carries all four [PICO flags](../../team-synthesis/ie_criteria.md) for population, intervention, comparison and outcome. The narrower contribution is a paired estimate for each model on the same reference programs. Group synthesis, independent review and the pilot remain open.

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

The [Round 2 records](03_final_included.csv) contain 44 included studies, 27 from the database search and 17 from snowballing. Of the 28 records tagged for branch coverage, 16 also carry the Java tag. Only three of those carry the coverage-feedback tag (R038, R103, SB056), and only R038 also carries the comparison tag. This narrowing identifies which designs merit direct examination. An absent tag alone cannot establish that a paper omitted a method. The [nine papers with at least three tags](rq-check.md#14-priority-counterevidence-nine-include-with-3-broad-flags) include R062, where coverage informs training data generation. That use differs from feeding the current test result back to a model during evaluation.

| Gap | Evidence in this review | What remains unresolved |
|---|---|---|
| **GAP-D · Dataset and task** | Six documented examples among 44 studies (R001, R028, R038, R056, SB022, SB056) describe limits on sample size or transfer across tasks. | How large is the paired difference on fixed, independently testable Java solutions? |
| **GAP-T · Model dependence** | Five documented examples (R001, R010, R064, SB055, SB056) discuss dependence on model selection. R096 and R103 compare multiple models. | How much does each model gain over its own baseline when the task and feedback format stay fixed? |
| **GAP-C · Comparison** | R038 and R064 change multiple components. SB015 explicitly compares iteration with and without guidance. | How much of a workflow difference survives when both sides receive the same generation opportunities? |
| **GAP-M · Measurement** | R004, R014, R078, R109 and SB056 describe limits of execution, coverage or mutation measures. | What conclusions about test quality can the chosen outcome support? |

These overlapping counts are lower bounds from a targeted check. They cannot estimate how often each limitation occurs across the literature. [The evidence notes](rq-check.md#22-evidence-for-the-gap-statements) give short source excerpts and page numbers. The comparison issue is a methodological inference. The measurement issue sets a boundary on interpretation.

### 5.2 Gap statements

#### GAP-D — Transfer from project classes to individual Java solutions

A class in a library may require a particular constructor sequence, object state or external dependency before a test can reach a branch. An algorithmic solution may instead require an input at a boundary or a particular combination of values. A report that identifies a missed branch can be equally accurate in both settings while leaving very different work for the model.

This distinction matters even among Java studies. [HITS, §5.4](https://arxiv.org/pdf/2408.11324v1#page=10) excluded projects with more than 30 complex methods for budget reasons. [CANDOR, §6.2](https://arxiv.org/pdf/2506.02943v7#page=20) used HumanEvalJava and LeetCodeJava and identified uncertainty about programs with external dependencies. The [SANER TestForge benchmark](https://conf.researchr.org/details/saner-2026/saner-2026-papers/38/TestForge-A-Benchmarking-Framework-for-LLM-Based-Test-Case-Generation) already evaluates JUnit generation on a curated CodeNet subset using zero-shot, few-shot and chain-of-thought prompts.

**The remaining gap concerns transfer of the feedback comparison.** The studies examined here leave uncertain the difference between guided and single-shot generation on the same 100 accepted CodeNet solutions. Two accepted solutions to one problem can implement different decisions. Holding the submission fixed keeps the available branches constant. Any conclusion will apply first to those implementations and their test harnesses.

A concrete example illustrates the mechanism. For a condition such as `if (x > 0 && y == 0)`, the input `x = 0` prevents Java from evaluating the second comparison. A generator that sees missed branches must still infer that positive values of `x` are needed to exercise both outcomes of `y == 0`. A report can direct attention to the line while leaving the constraint-solving work to the model.

#### GAP-T — Variation in the response to feedback

A model can achieve higher final coverage yet gain less from feedback because its initial suite already covers most branches. Comparing the final scores of ChatGPT and Claude would mix initial ability with response to guidance. [R096, Table V](https://www.svedbergopen.com/index.php/ijaiml/article/download/1637/1058#page=9) compares both model families on Java under three prompt strategies. It measures coverage after execution. Its comparison does not estimate the effect of returning missed-branch counts to each model.

The [TestDecision pilot, §2.2 and Table 1](https://arxiv.org/pdf/2604.01799v2#page=4) illustrates why the distinction matters. Each suite contained five tests for a Python function. A single call requested all five tests together. Blind iteration generated one test at a time and retained previous tests. Guided iteration also supplied information about uncovered lines and branches. The table below uses the authors’ branch percentages and our subtractions in percentage points (pp).

| Model | Single call | Blind iteration | Guided iteration | Guided − single | Guided − blind |
|---|---:|---:|---:|---:|---:|
| Qwen2.5-Coder-7B | 38.77% | 43.52% | 43.49% | +4.72 pp | −0.03 pp |
| CodeLlama-7B | 35.92% | 39.03% | 39.05% | +3.13 pp | +0.02 pp |
| Llama-3.1-8B | 38.51% | 38.47% | 41.05% | +2.54 pp | +2.58 pp |

All three guided scores exceed their single-call baselines. Against blind iteration, the differences are close to zero for two models. For Llama-3.1-8B the larger coverage difference coincides with a drop in syntax correctness from 96.52% to 90.51%. These descriptive results motivate reporting both coverage and validity. They cannot predict the response of either target model on Java.

**The remaining gap is the within-model difference under a common Java protocol.** Its magnitude and uncertainty for each fixed model version matter more to this decision than a ranking of model brands.

#### GAP-C — Extra attempts and the information in feedback

A direct Java comparison comes from [Gu, Nashid and Mesbah, Panta, Table 3, p. 8](https://arxiv.org/pdf/2503.13580v2#page=8), identified in [Phạm Duy Hải’s IEEE review](../../PhamDuyHai/SLR/evidence-table.md) as R135. This study is external to the 44-record count. On 130 Defects4J classes, the single-pass baseline reached 24.87% branch coverage. Repeated generation with basic information reached 50.64%. Adding uncovered line and branch locations yielded 50.08%.

Changing the comparator changes the apparent benefit of the same 50.08% result.

| Comparison within Panta | Difference | Interpretation |
|---|---:|---|
| Coverage-guided iteration versus one pass | 50.08 − 24.87 = **+25.21 pp** | The difference includes repeated generation and repair. |
| Coverage-guided iteration versus basic iteration | 50.08 − 50.64 = **−0.56 pp** | The authors found no statistically significant overall difference. Equivalence remains untested. |

The full Panta system reached 60.83% after adding path selection and related analysis. Table 4 compares complete systems across models, whereas Table 3 uses Llama 3.3 70B for the component comparison. The two tables cannot supply separate feedback effects for ChatGPT and Claude.

The definition of the baseline also matters in less direct comparisons. [R103, Fig. 1 and Table II](https://arxiv.org/pdf/2601.09695v2#page=4) reports 35.33% for method-level LLM-Plain and 25.11% for CoverUp with GPT-4o-mini. LLM-Plain permits up to five error-repair rounds. Treating it as single-shot would misclassify the baseline. The [full CoverUp ablation, §§4.3 and 4.6](https://arxiv.org/pdf/2403.16218v4#page=17) removes computed imports, access to code information and follow-up conversations along with coverage guidance. Its 49.2% versus 19.0% comparison therefore measures a much broader change.

**The registered RQ estimates the practical gain from adopting a workflow.** Isolating the additional value of the branch information would require an approved third condition that repeats generation without coverage data under matched rules. That comparison remains optional.

#### GAP-M — What branch coverage can establish

A JUnit test can execute both outcomes of a condition yet check only that the method returned a value. An incorrect return value could go undetected. [R014, §9](https://doi.org/10.1111/exsy.70401) discusses this limitation of branch coverage. [SB056, Table 1](https://arxiv.org/pdf/2506.02943v7#page=14) illustrates it on LeetCode-Medium. CANDOR obtained lower branch coverage than EvoSuite (94.9% versus 95.9%) but a higher mutation score (93.9% versus 84.5%). The reported branch difference was not statistically significant. Neither measure establishes performance against real faults.

Suite size introduces an additional ambiguity. In an earlier study of 31,000 suites across five Java systems, [Inozemtseva and Holmes (ICSE 2014)](https://www.cs.ubc.ca/~rtholmes/papers/icse_2014_inozemtseva.pdf#page=1) found only a low to moderate association between coverage and mutation-based effectiveness after accounting for the number of tests. This background study lies outside the review window. In our setting, extra requests can increase the number of tests. Recording the final number of distinct executable tests alongside the number of calls helps explain how a workflow achieved its score.

The primary outcome therefore remains **the share of instrumented branches executed on the reference solution**. Compilation, execution, assertion validity and cost help explain that outcome. Claims about defect detection would require separate evidence.

### 5.3 RQ that fills the gaps

Taken together, the studies support two plausible explanations for higher coverage. Additional requests let a model explore more inputs, even when it receives no execution data. Branch counts may also redirect those attempts toward decisions that earlier tests missed. For CodeNet, the unresolved empirical question is the size and consistency of the combined change for each model on identical programs. This yields the registered question.

> On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

For each model, compare one request with the same initial prompt followed by up to two guided requests. Keep the problem, accepted solution, JUnit harness, validation policy and model version fixed. Supply the source line and JaCoCo’s missed and covered branch counts. [JaCoCo’s XML schema](https://github.com/jacoco/jacoco/blob/master/org.jacoco.report/src/org/jacoco/report/xml/report.dtd#L59-L78) gives counts per line. The counts alone do not identify the missing outcome on a line with several decisions.

Average the three planned repetitions within each problem and condition, then subtract single-shot coverage from guided coverage. Give each problem equal weight. Report the paired differences separately for the two models, including their distribution, uncertainty and valid-pair counts. The [analysis plan](rq-check.md#24-estimates-and-interpretation) explains how to compare gains across models and handle failed generations.

### 5.4 Benefit statement

A testing team needs to know how much additional coverage it obtains, how often the tests run successfully and how many calls the workflow requires. A gain concentrated in a few problems with many uncovered branches has different practical implications from a small consistent gain across most tasks. Reporting wins, ties, losses and generation costs alongside the average makes this distinction visible. An imprecise estimate spanning useful gains and losses leaves the decision open.

## Feasibility and decision

| Gate | Assessment | Evidence needed before approval |
|---|---|---|
| A — Value and testability | The two-condition comparison directly addresses the workflow decision. | Agree on the smallest worthwhile gain and maximum acceptable cost before seeing outcomes. |
| B — Feasibility | Pending | Verify the 100 problem and submission IDs, two model versions, API access, budget, JaCoCo reports and a 5–10-problem pilot. |

The planned upper bound is 100 problems × 2 models × 3 repetitions × (1 single-shot call + up to 3 guided calls) = **2,400 generation calls** before retries. The optional control is outside this estimate. The group and lecturer have yet to approve the final design. The [feasibility review](rq-check.md) records the assumptions behind this estimate.

*Individual synthesis updated 15 December 2026 against [the repository snapshot](https://github.com/mrhaibeo/RT-SWT302-00X-Group-6/tree/61fdbdfa287451f16eda9cb988d06c867adcb97a/NguyenThaiHai/SLR). The [search log](search-log.md) records the supplementary checks. The [crosscheck](crosscheck.md) remains pending, and 86 records remain UNSURE. All numerical study results above come from prior research.*
