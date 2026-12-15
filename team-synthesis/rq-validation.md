# RQ validation · Group 6 · SP27-W5-05

**SWT302 · RBL-2 · 15 December 2026**

**Decision proposed for group review — Keep the registered RQ.** Novelty: **EXTENSION (contextual replication with a controlled two-model extension)**. See current update below. Six studies have four broad tags, one newly provisional. The exact comparison for ChatGPT and Claude remains open in the evidence reviewed here.

> **Research question**
>
> On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

> **Câu hỏi nghiên cứu**
>
> Trên 100 bài toán Java thuộc IBM CodeNet, khi ChatGPT và Claude sinh test JUnit 5, prompt có phản hồi nhánh chưa phủ từ JaCoCo có branch coverage cao hơn prompt một lần không có phản hồi không?

[Evidence base](#1-evidence-base) · [PICO screen](#2-pico-screen) · [Closest studies](#3-closest-studies) · [Counterevidence](#4-counterevidence) · [Gap decision](#5-gap-decision) · [Study plan](#6-study-plan) · [Review status](#7-review-status) · [Paper index](#appendix-a-paper-index)

## Current evidence update — 15 December 2026

The five-member merge now contains **238 INCLUDE evidence rows, 95 overlaps and 143 working IDs** (M001–M143), superseding the earlier 194→123 count. Phúc has 55 entries, 54 INCLUDE and one PENDING (IntUT). Of the 54, 34 match earlier IDs and 20 receive new IDs. See [updated table](evidence-table-merged.md), [merge audit](phuc-merge-audit.md) and [team PRISMA](prisma-team.md). New rows include incomplete extraction; three PDF identity problems remain (P18, P42, P48).

Current source-selected PICO tags: P=70, I=33, C=31, O=76; cumulative P→PO→PIO→PICO = 70→43→13→6. 27 have at least three tags; the two new candidates are M125 (kS-LLM, ICO, PDF identity unresolved) and M136 (Bug Whisperer, PICO, claims require independent checking). Six broad four-tag IDs: M019, M082, M093, M094, M117, M136. No exact match is established by these tags. New source tags for TELPA and other overlaps differ; keep both until adjudication.

**Novelty label proposed: EXTENSION** (contextual replication with a controlled two-model extension; broad 4/4 course rule implies replication, ask mentor to confirm the label before lock). No claim to be first. The exact registered RQ remains unchanged. No pilot or group/mentor sign-off is claimed.

The following detailed analysis is retained as an **archived 123-ID evidence snapshot**. Its 194/123 counts, 25 candidate IDs, 5 four-tag IDs, quality totals and limitation denominators describe the earlier version, not the current merge. The 23 model-transfer limitations remain a documented minimum from that snapshot; do not infer their prevalence among the 143. New 20 IDs require full extraction and independent crosscheck before redoing that analysis.

## 1. Evidence base — archived snapshot

The [review protocol](review-protocol.md) supplies the question and design. The [merged table](evidence-table-merged.md) supplies the study IDs, member IDs, screening codes and quality ratings. This review uses the [15 December repository snapshot](https://github.com/mrhaibeo/RT-SWT302-00X-Group-6/tree/e7d5422c82006a99269426c9813227bb0563520b). The outcome figures below come from the linked PDFs. They describe prior studies. Group 6 has no pilot results in this snapshot.

| Member and review | Search stream | INCLUDE (search + snowball) | Rows merged | Checks |
| --- | --- | --- | --- | --- |
| [Phạm Duy Hải](../PhamDuyHai/SLR/rq-validation.md) (PDH) | IEEE Xplore | [49 + 7](../PhamDuyHai/SLR/prisma-flow.md) | [56](../PhamDuyHai/SLR/evidence-table.md) | [RQ check](../PhamDuyHai/SLR/rq-check.md) · [Review](../PhamDuyHai/SLR/crosscheck.md) |
| [Duy Trần](../DuyTran/SLR/rq-validation.md) (DT) | Semantic Scholar | [51 + 13](../DuyTran/SLR/prisma-flow.md) | [64](../DuyTran/SLR/evidence-table.md) | [RQ check](../DuyTran/SLR/rq-check.md) · [Review](../DuyTran/SLR/crosscheck.md) |
| [Nguyễn Thái Hải](../NguyenThaiHai/SLR/rq-validation.md) (NTH) | OpenAlex | [27 + 17](../NguyenThaiHai/SLR/prisma-flow.md) | [44](../NguyenThaiHai/SLR/evidence-table.md) | [RQ check](../NguyenThaiHai/SLR/rq-check.md) · [Review](../NguyenThaiHai/SLR/crosscheck.md) |
| [Nguyễn Minh Phúc](../NguyenMinhPhuc/SLR/rq-validation.md) (Phúc) | ACM DL review | [54 + 0](../NguyenMinhPhuc/SLR/prisma-flow.md) | [10](../NguyenMinhPhuc/SLR/evidence-table.md) | [RQ check](../NguyenMinhPhuc/SLR/rq-check.md) · [Review](../NguyenMinhPhuc/SLR/crosscheck.md) |
| [Trần Bình Tâm](../Tam/SLR/rq-validation.md) (Tâm) | Google Scholar and arXiv | [11 + 9](../Tam/SLR/prisma-flow.md) | [20](../Tam/SLR/evidence-table.md) | [RQ check](../Tam/SLR/rq-check.md) · [Review](../Tam/SLR/crosscheck.md) |
| **All five** | Four primary streams and supplements | **238** | **194** | **123 merged IDs** |

The five individual flows report **238 INCLUDE records before cross-member deduplication**. The evidence tables supply **194 rows**. Removing 71 overlapping rows yields **123 working study IDs**. The difference of 44 rows comes from Phúc’s screening and extraction files. The [team PRISMA](prisma-team.md) is still pending.

- **Overlap check.** 72 studies occur in one member table, 36 in two, 12 in three, one in four and two in all five. The weighted sum is 194. HITS (M015) and SymPrompt (M012) appear in every table.
- **Versions.** The merge uses DOI, then normalised title and version checks. M114 joins the ASE and EMSE records. Page numbers count from page 1 of the linked PDF, including front matter. For M038 / NTH R066 the citation uses the [22-page manuscript](../NguyenThaiHai/SLR/papers/R066_Yin_2025_ContextInjection.pdf#page=19).
- **Coverage of this review.** One PDF per merged ID was indexed, including all [44 OpenAlex and snowballing PDFs](../NguyenThaiHai/SLR/papers/manifest.csv). The checks focused on methods, baselines, result tables and the passages in §5.1. [Phạm Duy Hải’s independent check](../PhamDuyHai/SLR/crosscheck.md) covers NTH R038, R064 and SB056. Of 30 cells, 27 agree, one has numerical differences (R064) and two have publication metadata differences (R064 and SB056). The remaining 41 OpenAlex review rows are provisional.

<details>
<summary>Reconcile the 54 INCLUDE records in the ACM review with its 10 extracted rows</summary>

The [screening file](../NguyenMinhPhuc/SLR/03_final_included.csv) uses the V2 decision. B numbers follow Phúc’s PDF numbering. Of the 54 INCLUDE entries, a provisional check matched 33 by DOI including the ASE version in the notes for M114, and one by normalised title (M004, MuTAP). Ten of these 34 matches have an extraction credited to Phúc. Of the other 44 records, **24 already have an ID through another member** and **20 need adjudication**.

**24 additional overlaps** — B52 → M001, B47 → M004, B27 → M005, B36 → M007, B72 → M009, B45 → M010, B62 → M011, B26 → M013, B39 → M016, B37 → M018, B83 → M032, B21 → M035, B29 → M043, B15 → M056, B54 → M057, B85 → M059, B38 → M063, B63 → M066, B22 → M074, B33 → M075, B30 → M086, B23 → M094, B40 → M120, B61 → M123.

**20 without a confirmed merged ID** — [B08](../NguyenMinhPhuc/SLR/papers/08_TestForgeBenchmark.pdf), [B31](../NguyenMinhPhuc/SLR/papers/31_kSLLM.pdf), [B32](../NguyenMinhPhuc/SLR/papers/32_FewShotSuiteEnhancement.pdf), [B48](../NguyenMinhPhuc/SLR/papers/48_Meta_ACH.pdf), [B49](../NguyenMinhPhuc/SLR/papers/49_PRIMG.pdf), [B50](../NguyenMinhPhuc/SLR/papers/50_LLMutantKille.pdf), [B56](../NguyenMinhPhuc/SLR/papers/56_AssertionGeneration.pdf), [B58](../NguyenMinhPhuc/SLR/papers/58_ChatAssert.pdf), [B59](../NguyenMinhPhuc/SLR/papers/59_TOGLL.pdf), [B65](../NguyenMinhPhuc/SLR/papers/65_MitGen.pdf), [B66](../NguyenMinhPhuc/SLR/papers/66_PythonTestQuality.pdf), [B70](../NguyenMinhPhuc/SLR/papers/70_CorrectAccordingToWhom.pdf), [B71](../NguyenMinhPhuc/SLR/papers/71_BugWhisperer.pdf), [B73](../NguyenMinhPhuc/SLR/papers/73_SeGa.pdf), [B74](../NguyenMinhPhuc/SLR/papers/74_AutoCoverUber.pdf), [B79](../NguyenMinhPhuc/SLR/papers/79_EverImprovingTestSuite.pdf), [B80](../NguyenMinhPhuc/SLR/papers/80_StaticAnalysisGuided.pdf), [B82](../NguyenMinhPhuc/SLR/papers/82_CITYWALK.pdf), [B87](../NguyenMinhPhuc/SLR/papers/87_Bhatia_GenAIvsPynguin.pdf), [B88](../NguyenMinhPhuc/SLR/papers/88_Doc2OracLL.pdf).

Three PDF identities require correction before extraction. The file names below refer to the copies in this snapshot.

| Record | Expected from the CSV | Content found in the PDF |
|---|---|---|
| [B31 p. 1](../NguyenMinhPhuc/SLR/papers/31_kSLLM.pdf#page=1) | kS-LLM | FeedbackLLM |
| [B65 p. 1](../NguyenMinhPhuc/SLR/papers/65_MitGen.pdf#page=1) | Less Is More, failing test generation (MitGen) | Reference-Based Retrieval-Augmented Unit Test Generation, already represented by M057 |
| [B74 p. 1](../NguyenMinhPhuc/SLR/papers/74_AutoCoverUber.pdf#page=1) | Automated software test generation at industry scale | Human–AI Collaboration for Scaling Agile Regression Testing |

B08 and B71 are useful checks outside the merged set. No B record is added to the 123 by this reconciliation. R023 remains pending and R083 was excluded.

</details>

## 2. PICO screen — archived snapshot

The [screening criteria, §7](ie_criteria.md) use broad tags. The [evidence map](rq-evidence-map.md) applies those tags cumulatively in the order P → O → I → C. The rightmost column below gives the stricter test for reproducing the registered question.

| Filter | Tag alone | After all filters so far | What an exact match requires |
|---|---:|---:|---|
| All merged IDs | — | 123 | One record per merged study |
| P · Java unit test generation | 67 | 67 | Same 100 IBM CodeNet problems, fixed Java solutions and JUnit 5 |
| O · Branch coverage | 70 | 42 | JaCoCo branch coverage on the same reference code |
| I · Coverage feedback in generation | 30 | 12 | A designated ChatGPT version and a designated Claude version each receive missed-branch information from JaCoCo |
| C · Baseline coded as single-shot | 29 | **5** | One request per model and problem with the same initial prompt and no feedback or repair |

A separate screen keeps every study with **at least three tags**. It returns 25 candidates, including all five above. Of the 25, 21 are rated High, one Medium, one Low and two unscored. The merged set as a whole has 79 High, 18 Medium, 9 Low and 17 unscored. These ratings assess evidence quality. A 4/4 quality score and a four-tag PICO match answer different questions.

| Tags | Count | Merged studies | Screening interpretation |
| --- | --- | --- | --- |
| PICO | 5 | M019, M082, M093, M094, M117 | All four broad tags |
| PIO | 7 | M028, M030, M040, M043, M052, M089, M109 | Single-shot comparison needs evidence |
| ICO | 7 | M026, M035, M053, M063, M086, M107, M115 | Java setting needs evidence |
| PCO | 6 | M013, M064, M070, M073, M085, M099 | Coverage feedback needs evidence |

The five four-tag studies remain after applying the alternative member codes documented in the table. M028, M064, M099, M107 and M109 each have a lower coding from at least one reviewer. Phúc alone gives M015 a third tag. M115 also reports a Java experiment ([M115 pp. 23–24](../NguyenMinhPhuc/SLR/papers/25_TELPA.pdf#page=23)), so its P tag needs review. These are checks for the group before changing the shared map.

## 3. Closest studies

**Panta is the closest comparison of workflows. LegaTest is the strongest check on the two-model argument.** TestART and LLM-Test establish prior work with OpenAI models. CogPath shows how much extra information a guided system can supply. The table uses branch coverage percentages throughout. A difference in **pp** means percentage points, computed as the second value minus the first within a row.

| Study and evidence | Evaluation and comparison | Branch coverage | What the comparison supports |
|---|---|---:|---|
| **TestART** · [M019 p. 15](../DuyTran/SLR/papers/R011_Gu_2024_TestART.pdf#page=15), Table 4 | Defects4J, ChatGPT-3.5. Initial generation → full TestART | 43.10% → 69.40% **(+26.30 pp)** | Repair alone reaches 62.13% and repair plus iteration reaches 66.48%. The final step adds **2.92 pp** over that variant. |
| **CogPath** · [M082 p. 7](../PhamDuyHai/SLR/papers/R049_Liu_2026_CogPath.pdf#page=7), Table II | 130 Defects4J classes, Qwen3-Coder-30B-A3B. Vanilla prompt → CogPath | 14.90% → 44.41% **(+29.51 pp)** | The method combines path selection, program slicing and constraint hints with coverage information. |
| **LLM-Test** · [M093 p. 5](../NguyenThaiHai/SLR/papers/R038_George_2026_LLMTest.pdf#page=5), Table 2 | Four Java projects. Zero-shot GPT-4 as labelled in the table → LLM-Test | 74.4% → 81.5% **(+7.1 pp)** | JaCoCo feedback, surviving PIT mutants and repairs enter the same loop. The effect of branch information alone remains unclear. |
| **Panta** · [M094 p. 8](../PhamDuyHai/SLR/papers/R135_Gu_2026_Panta.pdf#page=8), Table 3 | 130 Defects4J classes, Llama 3.3 70B. Single pass → Panta_cov | 24.87% → 50.08% **(+25.21 pp)** | Basic iteration reaches **50.64%**. The coverage variant scores **0.56 pp lower** than basic iteration. Full Panta, with path analysis, reaches 60.83%. |
| **LegaTest** · [M117 p. 19](../NguyenMinhPhuc/SLR/papers/14_LegaTest.pdf#page=19), Table 4 | Same 100 Java classes, structured initial suite → genetic optimisation | DeepSeek 49.38% → 67.75% **(+18.37 pp)**. GPT-5-mini 62.74% → 72.90% **(+10.16 pp)** | The study measures improvement for two models. Only GPT-5-mini also has a raw zero-shot baseline in Table 7. |

<details>
<summary>Check the setup and the baseline behind each result</summary>

| Study | Method and scope checks |
|---|---|
| TestART | [M019 p. 9](../DuyTran/SLR/papers/R011_Gu_2024_TestART.pdf#page=9) describes OpenClover reports with the missed true or false outcome and code. [M019 p. 13](../DuyTran/SLR/papers/R011_Gu_2024_TestART.pdf#page=13) describes JUnit 4 and the models. [M019 p. 16](../DuyTran/SLR/papers/R011_Gu_2024_TestART.pdf#page=16) discusses the ablation. The initial ChatGPT figure is the correct reference for the full workflow comparison. |
| CogPath | [M082 p. 3](../PhamDuyHai/SLR/papers/R049_Liu_2026_CogPath.pdf#page=3) describes the added context. [M082 pp. 5–6](../PhamDuyHai/SLR/papers/R049_Liu_2026_CogPath.pdf#page=5) gives JUnit 4.13.2, the 14 projects and the primary model. [M082 p. 9](../PhamDuyHai/SLR/papers/R049_Liu_2026_CogPath.pdf#page=9), Table IV, evaluates other backbones. The matched vanilla comparison in Table II is for Qwen. |
| LLM-Test | [M093 pp. 3–4](../NguyenThaiHai/SLR/papers/R038_George_2026_LLMTest.pdf#page=3) describes the four projects and a budget of ten refinements. The text on p. 4 calls the 74.4% baseline Codex. Table 2 labels it GPT-4. Retain the table label with this discrepancy. Zero-shot describes the prompt and leaves the number of requests uncertain. |
| Panta | [M094 pp. 6–7](../PhamDuyHai/SLR/papers/R135_Gu_2026_Panta.pdf#page=6) documents 2,971 methods across 14 projects, JUnit 4.13.2 and Llama 3.3 70B. Table 3 defines a single generation pass. [M094 p. 9](../PhamDuyHai/SLR/papers/R135_Gu_2026_Panta.pdf#page=9), Table 4, reports **66.52%** for full Panta with Claude 3.5 Haiku. A single-pass Claude score is missing, so subtracting Llama’s 24.87% from Claude’s 66.52% would mix models. |
| LegaTest | [M117 p. 6](../NguyenMinhPhuc/SLR/papers/14_LegaTest.pdf#page=6) specifies JUnit 5. [M117 pp. 12–15](../NguyenMinhPhuc/SLR/papers/14_LegaTest.pdf#page=12) describes branch targets, repairs and genetic search. [M117 p. 35](../NguyenMinhPhuc/SLR/papers/14_LegaTest.pdf#page=35), Table 7, gives raw GPT-5-mini 43.15% and full LegaTest 72.90% (**+29.75 pp**). Some raw project cells are empty, including Commons_Cli. These are reported aggregate differences. Class-level paired effects cannot be reconstructed from those totals. |

</details>

Panta and CogPath use the same 130-class benchmark. LegaTest’s 100 units are project classes. The group’s 100 units are distinct CodeNet problems. Baseline strength, program structure, tools and iteration budgets differ, so the five results are kept separate. A pooled effect or a predicted gain for the group would be misleading.

## 4. Counterevidence

### 4.1 What happens when the model gets another attempt?

TestDecision ([M086 p. 6](../NguyenThaiHai/SLR/papers/SB015_Wang_2026_GreedySteps.pdf#page=6), Table 1) compares direct generation, blind iteration and guided iteration on Python. The same paper defines the conditions on [M086 pp. 4–5](../NguyenThaiHai/SLR/papers/SB015_Wang_2026_GreedySteps.pdf#page=4).

| Model | Direct | Blind | Guided | Guided − direct | Guided − blind |
|---|---:|---:|---:|---:|---:|
| Qwen2.5-Coder-7B | 38.77% | 43.52% | 43.49% | +4.72 pp | −0.03 pp |
| CodeLlama-7B | 35.92% | 39.03% | 39.05% | +3.13 pp | +0.02 pp |
| Llama-3.1-8B | 38.51% | 38.47% | 41.05% | +2.54 pp | +2.58 pp |

The guided workflow beats direct generation for all three models. Comparing against another iterative workflow changes both the size and sometimes the sign of the difference. Panta shows the same risk on Java. The registered comparison estimates the overall value of using the guided workflow, including extra attempts.

### 4.2 Which studies could overturn the proposed gap?

| Challenge | Evidence checked | Consequence for the RQ |
|---|---|---|
| Multiple models already receive feedback | LegaTest and TestDecision above. STRUT studies feedback in RQ3 and the model switch in RQ4 on C ([M063 p. 12](../DuyTran/SLR/papers/R036_Liu_2025_STRUT.pdf#page=12), [M063 pp. 16–18](../DuyTran/SLR/papers/R036_Liu_2025_STRUT.pdf#page=16)). | Multi-model feedback experiments exist. The unresolved comparison concerns the two designated models under the same Java protocol. |
| Claude already generates or improves tests | Panta reports a guided Claude score. TestTailor reports **78.3% → 92.3%** branch coverage after augmenting Claude 3.7 Sonnet suites on 17 Python projects ([M110 p. 18](../DuyTran/SLR/papers/R131_Zhou_2026_TestTailor.pdf#page=18)). | Claude appears in relevant experiments. Neither result supplies both within-model comparisons on CodeNet. |
| GPT and Claude appear together | [M028 pp. 8–9](../PhamDuyHai/SLR/papers/R002_Kumar_2025_AIPowered.pdf#page=8) studies model chaining. [M070 pp. 3–4](../PhamDuyHai/SLR/papers/R027_Wang_2026_MultiStageRepair.pdf#page=3) compares multi-stage and simple repair. [M073 pp. 8–9](../NguyenThaiHai/SLR/papers/R096_AryaDevi_2026_AIIntensiveSystems.pdf#page=8) compares zero-shot, few-shot and chain-of-thought prompts. [M085 pp. 6–8](../NguyenThaiHai/SLR/papers/SB022_Zhao_2026_MisguidanceEffect.pdf#page=6) studies buggy code and test misguidance. | Check the actual feedback and comparator in each experiment. Model names alone cannot establish the target contrast. |
| CodeNet with JUnit 5 already exists | TestForge, SANER benchmark ([B08 p. 1](../NguyenMinhPhuc/SLR/papers/08_TestForgeBenchmark.pdf#page=1), [B08 pp. 5–6](../NguyenMinhPhuc/SLR/papers/08_TestForgeBenchmark.pdf#page=5)), uses 489 curated problems, three prompt strategies and JaCoCo line coverage. The evaluated conditions do not include a missed-branch feedback arm. | This is a population precedent outside the current 123 IDs. Keep CodeNet as the study setting. Distinguish this benchmark from the agentic TestForge on TestGenEval. |
| Another Java experiment looks close | TELPA evaluates Java as well as Python ([M115 p. 21](../NguyenMinhPhuc/SLR/papers/25_TELPA.pdf#page=21), [M115 pp. 23–24](../NguyenMinhPhuc/SLR/papers/25_TELPA.pdf#page=23)). BugWhisperer lists CodeLlama, DeepSeek, Qwen and GPT-4.1 and uses Cobertura ([B71 p. 14](../NguyenMinhPhuc/SLR/papers/71_BugWhisperer.pdf#page=14), [B71 p. 27](../NguyenMinhPhuc/SLR/papers/71_BugWhisperer.pdf#page=27)). | Recheck code assignments separately. Neither passage establishes both named models with JaCoCo feedback and single-shot controls. |

### 4.3 What could make the result small or negative?

- **Little room to improve.** MutGen’s plain model already reaches 92.8% and 92.7% on HumanEval-Java and LeetCode-Java ([M099 p. 9](../NguyenThaiHai/SLR/papers/R010_Wang_2026_MutationGuided.pdf#page=9), Table I). Its feedback uses surviving mutants. Measure the baseline distribution on CodeNet before making a power claim.
- **A stronger comparator.** On GPT-4o-mini, CoverUp scores 25.11% against 35.33% for LLM-Plain ([M089 p. 6](../NguyenThaiHai/SLR/papers/R103_Konstantinou_2026_NewerLLMs.pdf#page=6), Table II). LLM-Plain permits up to five repair iterations ([M089 p. 4](../NguyenThaiHai/SLR/papers/R103_Konstantinou_2026_NewerLLMs.pdf#page=4), Fig. 1). The label “plain” therefore needs a method check.
- **A different measure of quality.** In CANDOR’s LeetCode-Medium results, CANDOR trails EvoSuite in branch coverage (94.9% vs 95.9%) but leads in mutation score (93.9% vs 84.5%) ([M043 p. 14](../NguyenThaiHai/SLR/papers/SB056_Xu_2025_HallucinationToConsensus.pdf#page=14), Table 1). Coverage alone cannot establish fault detection.

The [OpenAlex cross-check](../NguyenThaiHai/SLR/rq-check.md) also records the [class-level Panta data](https://github.com/PANTA-TestAutomation/Panta/blob/e8e0c679263b27b9e5bf590110827f4beadc52ce/evaluation/data/coverage_statistics.csv). Treat the reanalysis as another view of M094. The linked CoverUp edition reports its ablation graphically ([M035 p. 19](../NguyenThaiHai/SLR/papers/R064_AltmayerPizzorno_2025_CoverUp.pdf#page=19), Fig. 17). The disputed CoverUp and YATE estimates are excluded from these comparisons.

## 5. Gap decision

### 5.0 Original expectation

The registered wording suggests that the gain from missed-branch feedback may depend on the model used to generate the tests. This is a reconstruction from the question after merging the records. The repository does not establish a separate gap statement written before counting.

### 5.1 Limitations reported in the papers

The earlier three-member review used 81 papers with limitation entries among M001–M113. The five-member table includes shortened cells, reviewer observations and missing extractions. To avoid treating those cells as author statements, this section counts a paper only when the linked PDF supplies the quoted evidence below.

**How to read the counts.** The denominator is the 123 merged IDs. Each numerator is a documented minimum, counting each ID once per theme. The search for passages prioritised model choice and the closest comparisons. A paper can support several themes. These counts describe the evidence checked here and cannot rank the prevalence of limitations across the full literature. The 68 supporting passages come from 41 distinct papers. Five additional passages are kept separate as qualifications.

| Theme | Type | Papers with evidence | High or Medium | Implication |
| --- | --- | --- | --- | --- |
| L1 · Model choice and transfer | GAP-T | 23/123 | 20 | Check the gain separately for each model. |
| L2 · Dataset and language limits | GAP-D | 11/123 | 11 | Bound the claim to the sampled Java solutions. |
| L3 · Possible training-data overlap | GAP-D | 4/123 | 4 | Document task provenance and likely exposure. |
| L4 · State, dependencies and complex paths | GAP-D | 3/123 | 3 | Describe program complexity and exclusions. |
| L5 · Generation variability | GAP-M | 5/123 | 3 | Repeat runs and retain within-problem variation. |
| L6 · Coverage and test effectiveness | GAP-M | 3/123 | 3 | Report structural coverage separately from faults. |
| L7 · Invalid or unusable tests | GAP-M | 3/123 | 3 | Track compilation, execution and assertion failures. |
| L8 · Baseline choice or unequal effort | GAP-C | 4/123 | 3 | Record requests and repairs in each arm. |
| L9 · Model cost and resource limits | GAP-M | 3/123 | 3 | Measure tokens, time and actual cost. |
| L10 · Fixed iteration limits | GAP-T | 3/123 | 3 | Set and report one round cap. |
| L11 · Model versions and opaque services | GAP-T | 3/123 | 3 | Log model IDs, dates and configuration. |
| L12 · Subjective judgements | GAP-M | 3/123 | 3 | Define criteria and independent review. |

**Independence check.** The 23 studies in L1 include 20 rated High or Medium. Grouping CANDOR with MutGen (same authors) and CogPath with Panta (same 130-class sample) leaves **21 provisional groups**, or **18** after setting aside the three unscored papers. These group counts use the two documented overlaps. Further overlap checks are pending. The strength test of at least three distinct sources still holds using HITS, the Claude prompt cost study and PALM alone. A reported model limitation motivates the question. Establishing what remains unanswered also requires the baseline checks in §§3–4.

<details>
<summary>L1 · Model choice — 23 source passages</summary>

| Line | Study and PDF page | Passage |
| --- | --- | --- |
| L1 | [M012 · SymPrompt p. 16](../NguyenThaiHai/SLR/papers/SB002_Ryan_2024_CodeAwarePrompting.pdf#page=16) | “This restricts the generalizability of our findings to other languages or models” |
| L1 | [M015 · HITS p. 10](../NguyenThaiHai/SLR/papers/R001_Wang_2024_HITS.pdf#page=10) | “generalisation to other LLMs” |
| L1 | [M023 · Multi-agent AutoGen (TELFOR) p. 4](../PhamDuyHai/SLR/papers/R001_Stojanovic_2024_MultiAgent.pdf#page=4) | “constraints of the underlying model” |
| L1 | [M031 · Claude prompt cost study p. 8](../PhamDuyHai/SLR/papers/R032_Onishi_2025_BalancingCost.pdf#page=8) | “may not be directly generalizable to other architectures” |
| L1 | [M035 · CoverUp p. 20](../NguyenThaiHai/SLR/papers/R064_AltmayerPizzorno_2025_CoverUp.pdf#page=20) | “Its ultimate performance naturally depends on the model’s ability” |
| L1 | [M043 · CANDOR p. 19](../NguyenThaiHai/SLR/papers/SB056_Xu_2025_HallucinationToConsensus.pdf#page=19) | “Our results may be influenced by the choice of LLMs” |
| L1 | [M056 · PALM p. 10](../PhamDuyHai/SLR/papers/R037_Chu_2025_PALM.pdf#page=10) | “Our study relies exclusively on a single LLM” |
| L1 | [M057 · Reference-based RAG generation p. 29](../DuyTran/SLR/papers/R049_Zhang_2025_ReferenceRetrieval.pdf#page=29) | “performance may vary with different underlying LLMs” |
| L1 | [M073 · AI-intensive systems (NLP) p. 13](../NguyenThaiHai/SLR/papers/R096_AryaDevi_2026_AIIntensiveSystems.pdf#page=13) | “depends on the quality of the underlying models and prompts” |
| L1 | [M079 · CGTest p. 11](../NguyenThaiHai/SLR/papers/R005_Yang_2026_CGTest.pdf#page=11) | “the performance of CGTEST may vary across LLMs” |
| L1 | [M080 · Change And Cover p. 10](../NguyenThaiHai/SLR/papers/SB046_Zhou_2026_ChangeAndCover.pdf#page=10) | “the prompt engineering and the specific model used” |
| L1 | [M082 · CogPath p. 9](../PhamDuyHai/SLR/papers/R049_Liu_2026_CogPath.pdf#page=9) | “depends on the capabilities of the underlying LLM” |
| L1 | [M089 · Newer-LLM-versions study p. 10](../NguyenThaiHai/SLR/papers/R103_Konstantinou_2026_NewerLLMs.pdf#page=10) | “depends on the underlying LLMs” |
| L1 | [M094 · Panta p. 10](../PhamDuyHai/SLR/papers/R135_Gu_2026_Panta.pdf#page=10) | “depends on the capabilities of the LLM used” |
| L1 | [M098 · MR-Coupler p. 18](../NguyenThaiHai/SLR/papers/SB037_Xu_2026_MRCoupler.pdf#page=18) | “whether our findings based on the selected LLMs are representative” |
| L1 | [M099 · MutGen p. 12](../NguyenThaiHai/SLR/papers/R010_Wang_2026_MutationGuided.pdf#page=12) | “evaluating its performance relative to other LLMs is left for future work” |
| L1 | [M100 · External-dependency context p. 19](../NguyenThaiHai/SLR/papers/R014_Ferrer_2026_ContextAndCost.pdf#page=19) | “A residual threat nonetheless remains, since this validation covered three models” |
| L1 | [M103 · Reconstructing Objects for Software Testing p. 24](../DuyTran/SLR/papers/R112_Qiu_2026_ReconstructingObjects.pdf#page=24) | “may not generalize to other LLMs” |
| L1 | [M109 · Test vs Mutant p. 20](../NguyenThaiHai/SLR/papers/R023_Chang_2026_TestVsMutant.pdf#page=20) | “computational constraints prevent exhaustive evaluation of the entire model landscape” |
| L1 | [M111 · TestWeaver p. 10](../NguyenThaiHai/SLR/papers/SB055_Le_2025_TestWeaver.pdf#page=10) | “The results may vary for other LLMs” |
| L1 | [M112 · TypeTest p. 10](../NguyenThaiHai/SLR/papers/SB023_Liu_2026_TypeTest.pdf#page=10) | “different LLMs may yield varied outcomes” |
| L1 | [M120 · Fine-tuning LLMs for unit testing p. 19](../Tam/SLR/papers/0112_R213.pdf#page=19) | “The final threat to validity is the choice of LLMs” |
| L1 | [M123 · Context Matters (CATGen) p. 19](../Tam/SLR/papers/0004_R003.pdf#page=19) | “A potential threat to external validity arises from the choice of models” |

</details>

<details>
<summary>L2–L4 · Dataset, training overlap and complexity</summary>

| Line | Study and PDF page | Passage |
| --- | --- | --- |
| L2 | [M013 · ChatTester p. 19](../NguyenThaiHai/SLR/papers/SB062_Yuan_2024_ChatTester.pdf#page=19) | “Our findings might not generalize to other datasets” |
| L2 | [M038 · Repository-aware context p. 19](../NguyenThaiHai/SLR/papers/R066_Yin_2025_ContextInjection.pdf#page=19) | “may not be generalizable to different unit test generation datasets” |
| L2 | [M043 · CANDOR p. 20](../NguyenThaiHai/SLR/papers/SB056_Xu_2025_HallucinationToConsensus.pdf#page=20) | “our evaluation is conducted on only two datasets” |
| L2 | [M060 · SGTest p. 6](../NguyenThaiHai/SLR/papers/R028_Lin_2025_SGTest.pdf#page=6) | “may not fully capture the structural and functional diversity” |
| L2 | [M079 · CGTest p. 11](../NguyenThaiHai/SLR/papers/R005_Yang_2026_CGTest.pdf#page=11) | “our evaluation is conducted on Java focal methods” |
| L2 | [M080 · Change And Cover p. 11](../NguyenThaiHai/SLR/papers/SB046_Zhou_2026_ChangeAndCover.pdf#page=11) | “only three open-source Python projects” |
| L2 | [M082 · CogPath p. 9](../PhamDuyHai/SLR/papers/R049_Liu_2026_CogPath.pdf#page=9) | “Our evaluation is further limited to Java projects from the Defects4J benchmark” |
| L2 | [M085 · Buggy-code misguidance p. 18](../NguyenThaiHai/SLR/papers/SB022_Zhao_2026_MisguidanceEffect.pdf#page=18) | “Defects4J may not fully capture two real-world scenarios” |
| L2 | [M090 · Code context and prompting p. 3](../NguyenThaiHai/SLR/papers/R056_Walczak_2026_CodeContext.pdf#page=3) | “the size of the dataset is limited” |
| L2 | [M093 · LLM-Test p. 6](../NguyenThaiHai/SLR/papers/R038_George_2026_LLMTest.pdf#page=6) | “The evaluation was limited to four Java projects” |
| L2 | [M109 · Test vs Mutant p. 19](../NguyenThaiHai/SLR/papers/R023_Chang_2026_TestVsMutant.pdf#page=19) | “only two programming ecosystems” |
| L3 | [M013 · ChatTester p. 19](../NguyenThaiHai/SLR/papers/SB062_Yuan_2024_ChatTester.pdf#page=19) | “the potential data leakage” |
| L3 | [M075 · Beyond Coverage p. 25](../NguyenThaiHai/SLR/papers/SB038_Lu_2026_BeyondCoverage.pdf#page=25) | “The main threat to internal validity lies in data leakage” |
| L3 | [M093 · LLM-Test p. 6](../NguyenThaiHai/SLR/papers/R038_George_2026_LLMTest.pdf#page=6) | “the possibility that the LLM was trained on the test projects' existing tests cannot be fully ruled out” |
| L3 | [M094 · Panta p. 10](../PhamDuyHai/SLR/papers/R135_Gu_2026_Panta.pdf#page=10) | “may have encountered parts of the Defects4J codebase during pretraining” |
| L4 | [M027 · ReAct/Reflexion pipeline p. 5](../PhamDuyHai/SLR/papers/R035_Ubaidillah_2025_ThreeStage.pdf#page=5) | “higher logical complexity and stateful interactions” |
| L4 | [M055 · JUnitGenie p. 11](../NguyenThaiHai/SLR/papers/R004_Liao_2025_NavigatingLabyrinth.pdf#page=11) | “under 1% suffer severe path explosion” |
| L4 | [M063 · STRUT p. 19](../DuyTran/SLR/papers/R036_Liu_2025_STRUT.pdf#page=19) | “multi-threading, external dependencies” |

</details>

<details>
<summary>L5–L8 · Variability, test quality, failures and baselines</summary>

| Line | Study and PDF page | Passage |
| --- | --- | --- |
| L5 | [M013 · ChatTester p. 19](../NguyenThaiHai/SLR/papers/SB062_Yuan_2024_ChatTester.pdf#page=19) | “randomness in ChatGPT” |
| L5 | [M028 · Multi-LLM chaining p. 11](../PhamDuyHai/SLR/papers/R002_Kumar_2025_AIPowered.pdf#page=11) | “Randomness cannot be completely eliminated” |
| L5 | [M085 · Buggy-code misguidance p. 19](../NguyenThaiHai/SLR/papers/SB022_Zhao_2026_MisguidanceEffect.pdf#page=19) | “the inherent randomness of LLMs” |
| L5 | [M115 · TELPA p. 24](../NguyenMinhPhuc/SLR/papers/25_TELPA.pdf#page=24) | “Regarding randomness, following the previous guideline [21], we repeated all the experiments for 20 times” |
| L5 | [M123 · Context Matters (CATGen) p. 20](../Tam/SLR/papers/0004_R003.pdf#page=20) | “the non-deterministic nature of LLMs may introduce variability in generated tests” |
| L6 | [M043 · CANDOR p. 19](../NguyenThaiHai/SLR/papers/SB056_Xu_2025_HallucinationToConsensus.pdf#page=19) | “we use the mutation score as a proxy for bug-finding capability” |
| L6 | [M077 · Boosting (industrial C++) p. 16](../PhamDuyHai/SLR/papers/R046_Ahmad_2026_BoostingIndustrial.pdf#page=16) | “path coverage and semantic accuracy are not taken into consideration by line coverage alone” |
| L6 | [M094 · Panta p. 10](../PhamDuyHai/SLR/papers/R135_Gu_2026_Panta.pdf#page=10) | “coverage does not necessarily imply meaningful assertions” |
| L7 | [M055 · JUnitGenie p. 11](../NguyenThaiHai/SLR/papers/R004_Liao_2025_NavigatingLabyrinth.pdf#page=11) | “causing compilation or runtime errors” |
| L7 | [M056 · PALM p. 9](../PhamDuyHai/SLR/papers/R037_Chu_2025_PALM.pdf#page=9) | “compilation failures” |
| L7 | [M080 · Change And Cover p. 10](../NguyenThaiHai/SLR/papers/SB046_Zhou_2026_ChangeAndCover.pdf#page=10) | “hallucinations could result in the generation of irrelevant or incorrect tests” |
| L8 | [M019 · TestART p. 20](../DuyTran/SLR/papers/R011_Gu_2024_TestART.pdf#page=20) | “The selection of baselines is one of the vital elements that threaten validity” |
| L8 | [M079 · CGTest p. 11](../NguyenThaiHai/SLR/papers/R005_Yang_2026_CGTest.pdf#page=11) | “our implementations may differ slightly from the original ones” |
| L8 | [M092 · KTester p. 11](../NguyenThaiHai/SLR/papers/R067_Li_2026_KnowledgeMatters.pdf#page=11) | “we rely on official implementations or carefully reimplement them” |
| L8 | [M117 · LegaTest p. 28](../NguyenMinhPhuc/SLR/papers/14_LegaTest.pdf#page=28) | “do not enforce a unified wall-clock time budget across tools” |

</details>

<details>
<summary>L9–L12 · Resources, round limits, versions and judgement</summary>

| Line | Study and PDF page | Passage |
| --- | --- | --- |
| L9 | [M015 · HITS p. 10](../NguyenThaiHai/SLR/papers/R001_Wang_2024_HITS.pdf#page=10) | “Due to our limited budget” |
| L9 | [M030 · ASTER p. 8](../PhamDuyHai/SLR/papers/R004_Pan_2025_ASTER.pdf#page=8) | “the cost can be significantly high” |
| L9 | [M093 · LLM-Test p. 6](../NguyenThaiHai/SLR/papers/R038_George_2026_LLMTest.pdf#page=6) | “cost considerations that may limit practical adoption” |
| L10 | [M027 · ReAct/Reflexion pipeline p. 5](../PhamDuyHai/SLR/papers/R035_Ubaidillah_2025_ThreeStage.pdf#page=5) | “10-iteration repair limit may have been insufficient” |
| L10 | [M075 · Beyond Coverage p. 25](../NguyenThaiHai/SLR/papers/SB038_Lu_2026_BeyondCoverage.pdf#page=25) | “a limited number of iterations” |
| L10 | [M111 · TestWeaver p. 10](../NguyenThaiHai/SLR/papers/SB055_Le_2025_TestWeaver.pdf#page=10) | “after a fixed number of attempts” |
| L11 | [M010 · ChatGPT vs SBST p. 9](../PhamDuyHai/SLR/papers/R071_Tang_2024_ChatGPTVs.pdf#page=9) | “we cannot map our results to the details or characteristics of ChatGPT’s internal model” |
| L11 | [M035 · CoverUp p. 18](../NguyenThaiHai/SLR/papers/R064_AltmayerPizzorno_2025_CoverUp.pdf#page=18) | “OpenAI does not disclose details of their computing environment” |
| L11 | [M089 · Newer-LLM-versions study p. 1](../NguyenThaiHai/SLR/papers/R103_Konstantinou_2026_NewerLLMs.pdf#page=1) | “old LLM versions and relatively weak prompts” |
| L12 | [M080 · Change And Cover p. 10](../NguyenThaiHai/SLR/papers/SB046_Zhou_2026_ChangeAndCover.pdf#page=10) | “these quality metrics are subjective” |
| L12 | [M085 · Buggy-code misguidance p. 19](../NguyenThaiHai/SLR/papers/SB022_Zhao_2026_MisguidanceEffect.pdf#page=19) | “annotator subjectivity may affect the labels” |
| L12 | [M093 · LLM-Test p. 6](../NguyenThaiHai/SLR/papers/R038_George_2026_LLMTest.pdf#page=6) | “remains inherently subjective” |

</details>

<details>
<summary>Five qualifications excluded from the L1 numerator</summary>

| Study | Passage | Reason |
| --- | --- | --- |
| [M049 p. 15](../NguyenThaiHai/SLR/papers/R030_Baskaran_2025_AgenticAI.pdf#page=15) | “may necessitate trying different LLMs” | Suggestion for future testing. |
| [M069 p. 28](../NguyenThaiHai/SLR/papers/R034_Zeng_2026_LogicGuided.pdf#page=28) | “the framework’s degree of model portability” | The authors observe transfer between backends. |
| [M084 p. 10](../NguyenThaiHai/SLR/papers/SB021_Li_2026_SelfRepairTrap.pdf#page=10) | “a more comprehensive evaluation across additional large models remains future work” | Broader testing is a future direction after testing several models. |
| [M092 p. 11](../NguyenThaiHai/SLR/papers/R067_Li_2026_KnowledgeMatters.pdf#page=11) | “all approaches are evaluated using the same model version” | A control for fairness. |
| [M117 p. 28](../NguyenMinhPhuc/SLR/papers/14_LegaTest.pdf#page=28) | “To mitigate the threat of model dependency” | The study tests a second model and reports robustness. |

</details>

### 5.2 Decision against the course criteria

Under [protocol §8](review-protocol.md), a four-tag study triggers the replication category and a three-tag study suggests an extension. Apply that rule to the whole group. The narrower extension describes what changes in this replication.

| Possible finding | Assessment | Group action |
|---|---|---|
| The gap has strong support (at least three sources) | **Yes.** Model dependence appears in HITS ([M015 p. 10](../NguyenThaiHai/SLR/papers/R001_Wang_2024_HITS.pdf#page=10)), the Claude study ([M031 p. 8](../PhamDuyHai/SLR/papers/R032_Onishi_2025_BalancingCost.pdf#page=8)) and PALM ([M056 p. 10](../PhamDuyHai/SLR/papers/R037_Chu_2025_PALM.pdf#page=10)), among others. | Retain G1 and specify the model versions. |
| Only one or two sources support the gap | No. The three examples above use distinct study designs. | No change on this ground. |
| No limitation corresponds to the RQ | No. L1 motivates the model comparison. L2 sets its boundary. | Restrict the inference to the selected Java tasks and model versions. |
| Prior studies already address the gap | **Partly.** TestART and LLM-Test cover OpenAI workflows. LegaTest and TestDecision make multi-model comparisons. Panta reports a Claude result. | Retain the RQ as a replication with an extension. Reopen it if a study provides both matched effects under the target conditions. |

**Why the member labels differ.** Phạm Duy Hải’s comparison with Panta emphasises the change in population and intervention. Duy Trần and Nguyễn Thái Hải identify replication candidates under the broader screening rule. Nguyễn Minh Phúc adds the two-model LegaTest results. Trần Bình Tâm lists TestART as the closest candidate in his set. The group decision incorporates all five sources and uses the protocol rule consistently.

### 5.3 One primary gap for the proposal

| Candidate | What remains uncertain | Decision |
|---|---|---|
| **G1 · GAP-T · I** | How much each of the two named models gains from the same guided workflow over its own single request | **Primary gap.** Estimate both gains on the same problems. |
| G2 · GAP-D · P | Whether project-class results transfer to standalone Java solutions | Study setting. The TestForge benchmark already establishes a CodeNet precedent. |
| G6 · GAP-M · O | Whether coverage gains come with stronger assertions or more fault detection | Interpretation limit. Mutation score would require a separate outcome and budget. |
| G8 · GAP-C · C | How much of the change is due to the information supplied during extra attempts | Optional matched-iteration comparison. It changes the comparator. |

**Proposal §2 — gap statement**

> Within the 123 merged studies of the 15 December snapshot (before the 20 IDs M124–M143 added from Phúc's table), at least 23 flag limits on transferring results across models, including PALM, whose authors write “Our study relies exclusively on a single LLM” ([M056 p. 10](../PhamDuyHai/SLR/papers/R037_Chu_2025_PALM.pdf#page=10)). In the evidence reviewed, we could not verify a study reporting, for both ChatGPT and Claude on the same IBM CodeNet Java problems, how JUnit 5 branch coverage changes from one request to a workflow guided by JaCoCo missed-branch feedback.

*Update, 15 Dec 2026:* the 20 IDs added from Phúc's table (M124–M143) were checked for this gap. Only M135 involves Claude (Claude Code in an audit of test correctness, not a with/without-feedback comparison). The two new core candidates do not use Claude: M136 BugWhisper uses GPT-4.1, CodeLlama, DeepSeek and Qwen (Table 7, p. 21, `NguyenMinhPhuc/SLR/papers/71_BugWhisperer.pdf`), and M125 kS-LLM evaluates C and Python programs. G1 therefore still holds; the limitation counts (x/123) have not been recounted on 143 IDs.

**Registered RQ.** On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

**Why the question remains useful.** Panta and TestDecision show that the reference condition can change the conclusion. Existing evidence supports testing the workflow but leaves the direction and size of each model’s result on CodeNet uncertain. A null result or loss is informative.

<details>
<summary>Five checks for the selected gap and alternatives for the other themes</summary>

| Check | Evidence |
|---|---|
| Denominator and named studies | 23 of 123, with the source list and overlap sensitivity in §5.1 |
| One primary gap and one element | G1, model dependence in the intervention (I) |
| Exact passage and page | PALM p. 10 in the statement, additional quotations in §5.1 |
| Bounded scope | The claim covers the repository evidence reviewed on 15 December |
| Neutral wording | No predicted gain, performance threshold or recommended model is assumed |

The questions below preserve the other three PICO elements of the registered RQ. G2 uses the registered population as written. The remaining options would require a change to the study plan.

| Theme | Single element | Alternative question or interpretation |
|---|---|---|
| G2 · Dataset transfer | P | Does the gain observed in project-based studies persist on the 100 fixed CodeNet problems? |
| G3 · Training overlap | P | Does the guided workflow improve branch coverage on Java problems first released after the documented training cutoffs of both models? |
| G4 · Program complexity | P | Does the gain change across prespecified Java complexity strata? |
| G5 · Run variation | O | Does guidance change the variation in branch coverage across repeated generations? |
| G6 · Test effectiveness | O | Does guidance increase mutation score under a fixed mutation configuration? |
| G7 · Executability | O | Does guidance increase the proportion of generated suites that compile and pass against the reference? |
| G8 · Additional attempts | C | Does guidance improve branch coverage over blind iteration with the same request and token limits? |
| G9 · Cost | O | What is the additional generation cost per additional branch covered, including tasks with no gain? |
| G10 · Round limit | I | How does the gain over a single request change when the guided workflow permits one versus two follow-ups? |
| G11 · Model changes | I | Does the gain persist across two pinned releases of each model family? |
| G12 · Subjective assessment | O | Do blinded reviewers rate guided tests as more readable using a fixed rubric? |

</details>

### 5.4 Benefit to the reader

A developer choosing a test-generation workflow needs to know the additional branches covered, the chance of receiving a usable test suite and the extra requests required. Reporting these for each model makes it possible to decide whether another round is worth its cost. A result near zero would also identify settings where one request may be sufficient.

## 6. Study plan

**Proposed implementation under [protocol §1](review-protocol.md).** The two follow-ups in G resolve a difference between the individual drafts by following the shared protocol. The group still needs to approve the detailed failure and analysis rules before collecting results.

| Component | Rule for the pilot and main study |
|---|---|
| P · Problems | Select one accepted Java reference solution for each of 100 distinct CodeNet problems. Record problem and submission IDs, source hashes, test oracle and sampling seed. Set eligibility before seeing model output. Record zero-branch solutions as ineligible for branch coverage. |
| Common setup | Pin API model IDs, dates, prompt text, available context, sampling parameters, JDK, Maven, JUnit 5 and JaCoCo versions. Give both conditions the same initial instructions, source and output format. Isolate generated code and enforce the same timeouts and validation rules. |
| S · Single-shot | One request, no feedback, no repair. Score the resulting suite once. |
| G · Guided | Start with the same initial prompt. Allow up to **two** follow-up requests. Supply the prior suite, source lines and JaCoCo missed and covered branch counts. A line count alone cannot identify the missing true or false edge. Log each request, any repair input and reason for stopping. |
| O · Outcome | Measure only the fixed reference code. Branch coverage (%) = 100 × covered branches / (covered + missed branches). Check that the denominator is unchanged for the pair. Use percentage points for differences. |
| Repetition | Three runs per problem, model and condition. Block by problem and model and randomise execution order. Keep the problem as the analysis unit. |
| Validity and missing data | Check expected outputs independently. Record compilation, execution, assertion failures and timeouts. A generation with no usable tests covers zero branches in the proposed workflow analysis. Keep infrastructure failures missing, record retries separately and report a valid-suite sensitivity analysis. |

### 6.1 Estimate the gain for each model

1. For each problem and model, compute **d = mean coverage in G − mean coverage in S** over the three runs. Use the same eligible problems for both arms. Report missing pairs and the number of usable runs.
2. For each model report the mean and median of the problem differences, a paired confidence interval, wins, ties, losses and the distribution of baseline coverage. Give each problem equal weight. Show a branch-weighted result separately if useful.
3. Apply the planned paired Wilcoxon signed-rank test to the problem differences for each model. Report the effect size (matched-pairs rank-biserial correlation), handling of ties and zeros, and a multiplicity adjustment for the two primary tests. Check the symmetry assumption and use a paired sign test as a sensitivity analysis when appropriate.
4. For the extension, estimate **d(ChatGPT) − d(Claude)** on each common problem. Report the mean contrast with a confidence interval from resampling whole problems. A significant result for only one model does not establish a difference between models.

| Possible outcome | Interpretation |
|---|---|
| Both gains are positive with adequate precision | State the gain and cost for each model. Use the paired contrast to discuss any model difference. |
| Gains differ in direction or magnitude | Check the paired contrast, initial coverage, request counts and test failures before attributing the difference to model choice. |
| Effects are small, negative or imprecise | Report uncertainty, remaining uncovered branches and the number of ceiling cases. An imprecise estimate cannot demonstrate equivalence. |

**Limits of inference.** G − S compares two complete workflows. To isolate the value of coverage information, an optional blind arm B would receive the same previous-test context, validation rules, round limit, stopping policy and token allowance as G, with coverage data withheld. G − B would be a separate contrast. The current question keeps S as the comparator.

### 6.2 Feasibility

| Check | Assessment |
|---|---|
| A · Is the question worth testing and measurable? | **Yes, in principle.** Each problem provides a within-model comparison with a fixed JaCoCo denominator. The outcome addresses structural coverage only. |
| B · Can the team run it with current resources? | **Pending pilot.** The [dataset notes](../data/raw/README.md) and [scripts folder](../scripts/) provide starting points. The snapshot lacks a verified sample, runnable end-to-end pilot results and measured API costs. |

The main design has **1,200 runs** (100 × 2 models × 2 conditions × 3 repeats). S costs 600 requests and G up to 1,800. The total is **at most 2,400 generation requests** before retries and pilot calls. A separately run 5–10 problem pilot needs up to 120–240 calls. Adding a full blind arm would require up to 1,800 more requests.

Use the pilot to check reference outputs, branch counts, prompt contents, invalid suites, model access, token use, elapsed time and baseline ceilings. Define the smallest worthwhile gain in percentage points and the precision target before the main run. Reassess the sample size with the pilot variability. The published percentages above are unsuitable as automatic success thresholds.

## 7. Review status

**Ready for proposal discussion.** The document reconciles the current evidence tables, checks the closest comparisons and proposes a bounded gap. Final PRISMA counts, reviewer agreement and experiment approval remain open. The checks below follow the [team allocation](work-allocation.md) and are proposed responsibilities.

| Reviewer | Evidence to close before sign-off |
|---|---|
| Phạm Duy Hải | Reconcile the 44 remaining extraction records with Phúc, check author and sample overlap and update team counts after adjudication. |
| Duy Trần | Confirm the publication status of M042 and M078, complete outstanding fields for the 13 snowballing rows, and validate the CodeNet problem and solution manifest. |
| Nguyễn Thái Hải | Resolve the 86 UNSURE records, reconcile the R064 results and the R038 and SB056 notes with the independent review, and freeze the shared prompt and failure policy. |
| Nguyễn Minh Phúc | Verify B31, B65 and B74, complete extraction and quality scoring, keep R023 pending until full text is available, and validate the JUnit 5 and JaCoCo run. |
| Trần Bình Tâm | Review the 101 UNSURE records, adjudicate the scope of M119 and M122, complete quality checks and verify the paired analysis plan. |
| Group and lecturer | Review the four-tag precedents, settle disputed codes and the final model IDs, and review pilot feasibility before locking the design. |

If all four current IC/EC holds (M042, M078, M119 and M122) were excluded, 119 IDs would remain in the present table. None belongs to the 25 counterevidence candidates. Keep the current 123 IDs for traceability until the group records a decision. Revisit G1 if any newly extracted study reports both within-model gains for the target design.

## Appendix A. Paper index

Each ID opens the repository PDF used for this review. The [merged evidence table](evidence-table-merged.md) contains the complete bibliographic fields and merge notes. The check mark identifies the member row used for the merged extraction. It carries no reviewer sign-off. A PDF may be another version of the same work, especially M038, M112, M113 and M114.

<details>
<summary>M001–M030</summary>

| PDF | Study and record | Tags | Quality | Member IDs |
| --- | --- | --- | --- | --- |
| [M001](../DuyTran/SLR/papers/R010_Guilherme_2023_InitialInvestigation.pdf) | ChatGPT initial investigation [DOI](https://doi.org/10.1145/3624032.3624035) | P | High | DT R010 ✓ |
| [M002](../DuyTran/SLR/papers/R108_Rao_2023_CATLM.pdf) | CAT-LM [DOI](https://doi.org/10.1109/ASE56229.2023.00193) | P | Unscored | DT S04 ✓ |
| [M003](../NguyenThaiHai/SLR/papers/SB061_Lemieux_2023_CodaMosa.pdf) | CodaMosa [DOI](https://doi.org/10.1109/ICSE48619.2023.00085) | — | High | PDH R138 ✓ · NTH SB061 |
| [M004](../NguyenThaiHai/SLR/papers/SB003_Dakhel_2024_MuTAP.pdf) | MuTAP [DOI](https://doi.org/10.48550/arXiv.2308.16557) | C | High | DT R004 · NTH SB003 ✓ · Tâm R208 |
| [M005](../DuyTran/SLR/papers/R006_Siddiq_2023_GenerateJUnit.pdf) | JUnit tests empirical study [DOI](https://doi.org/10.1145/3661167.3661216) | PO | High | DT R007 ✓ · Tâm R198 |
| [M006](../PhamDuyHai/SLR/papers/R089_Helmy_2024_AIDrivenTesting.pdf) | AI-Driven Testing [DOI](https://doi.org/10.1109/ITC-Egypt61547.2024.10620598) | C | Medium | PDH R089 ✓ · DT R043 |
| [M007](../NguyenThaiHai/SLR/papers/R058_Schafer_2023_TestPilot.pdf) | TestPilot [DOI](https://doi.org/10.1109/TSE.2023.3334955) | O | High | PDH R016 ✓ · DT R002 · NTH R058 · Tâm R224 |
| [M008](../PhamDuyHai/SLR/papers/R118_Shin_2024_AssessingEvaluation.pdf) | Neural oracle metrics [DOI](https://doi.org/10.1109/TSE.2024.3433463) | P | High | PDH R118 ✓ |
| [M009](../NguyenThaiHai/SLR/papers/SB001_Alshahwan_2024_TestGenLLM.pdf) | TestGen-LLM (Meta) [DOI](https://doi.org/10.1145/3663529.3663839) | — | High | DT S01 · NTH SB001 ✓ |
| [M010](../PhamDuyHai/SLR/papers/R071_Tang_2024_ChatGPTVs.pdf) | ChatGPT vs SBST [DOI](https://doi.org/10.1109/TSE.2024.3382365) | P | High | PDH R071 ✓ · DT R006 · Tâm R227 |
| [M011](../NguyenThaiHai/SLR/papers/R020_Chen_2024_ChatUniTest.pdf) | ChatUniTest [DOI](https://doi.org/10.1145/3663529.3663801) | P | Medium | PDH R131 · DT S02 · NTH R020 ✓ |
| [M012](../NguyenThaiHai/SLR/papers/SB002_Ryan_2024_CodeAwarePrompting.pdf) | SymPrompt [DOI](https://doi.org/10.1145/3643769) | C | High | PDH R134 ✓ · DT S03 · NTH SB002 · Phúc R003 · Tâm R211 |
| [M013](../NguyenThaiHai/SLR/papers/SB062_Yuan_2024_ChatTester.pdf) | ChatTester [DOI](https://doi.org/10.1145/3660783) | PCO | High | PDH R130 ✓ · NTH SB062 · Tâm R103 |
| [M014](../DuyTran/SLR/papers/R069_Do_2024_GenerateHigh.pdf) | Generate High-Coverage Unit Test Data [DOI](https://doi.org/10.35940/ijitee.l9996.13121124) | I | Low | DT R052 ✓ |
| [M015](../NguyenThaiHai/SLR/papers/R001_Wang_2024_HITS.pdf) | HITS [DOI](https://doi.org/10.1145/3691620.3695501) | PO | High | PDH R012 ✓ · DT R005 · NTH R001 · Phúc R004 · Tâm R201 |
| [M016](../DuyTran/SLR/papers/R110_Yang_2024_OnThe.pdf) | LLM unit-test evaluation study [DOI](https://doi.org/10.1145/3691620.3695529) | PO | Unscored | DT S05 ✓ |
| [M017](../DuyTran/SLR/papers/R028_Xiao_2024_OptimizingSearch.pdf) | SBST with LLMs [DOI](https://doi.org/10.1145/3671016.3674813) | O | High | DT R022 ✓ |
| [M018](../DuyTran/SLR/papers/R020_Shin_2024_RetrievalAugmented.pdf) | RAG test generation [DOI](https://doi.org/10.1145/3744916.3773163) | — | High | DT R017 ✓ |
| [M019](../DuyTran/SLR/papers/R011_Gu_2024_TestART.pdf) | TestART [DOI](https://doi.org/10.1145/3844945) | PICO | High | DT R011 ✓ · Phúc R002 · Tâm R101 |
| [M020](../DuyTran/SLR/papers/R023_Zhang_2024_TestBench.pdf) | TestBench [DOI](https://doi.org/10.48550/arXiv.2409.17561) | P | High | DT R019 ✓ · Tâm R107 |
| [M021](../NguyenThaiHai/SLR/papers/R003_Wang_2025_TESTEVAL.pdf) | TESTEVAL [DOI](https://doi.org/10.48550/arXiv.2406.04531) | O | High | DT R008 ✓ · NTH R003 |
| [M022](../DuyTran/SLR/papers/R009_Jain_2024_TestGenEval.pdf) | TestGenEval [DOI](https://doi.org/10.48550/arXiv.2410.00752) | — | High | DT R009 ✓ |
| [M023](../PhamDuyHai/SLR/papers/R001_Stojanovic_2024_MultiAgent.pdf) | Multi-agent AutoGen (TELFOR) [DOI](https://doi.org/10.1109/TELFOR63250.2024.10819096) | O | Medium | PDH R001 ✓ · DT R060 |
| [M024](../DuyTran/SLR/papers/R022_He_2024_UniTSyn.pdf) | UniTSyn [DOI](https://doi.org/10.1145/3650212.3680342) | — | High | DT R018 ✓ |
| [M025](../PhamDuyHai/SLR/papers/R005_Ni_2025_CascadedPipeline.pdf) | Cascaded pipeline [DOI](https://doi.org/10.1109/ISSRE66568.2025.00037) | PO | High | PDH R005 ✓ · DT R049 |
| [M026](../PhamDuyHai/SLR/papers/R029_Long_2025_PythonMethod.pdf) | Fine-tuned Python generator [DOI](https://doi.org/10.1109/CISP-BMEI68103.2025.11259411) | ICO | High | PDH R029 ✓ |
| [M027](../PhamDuyHai/SLR/papers/R035_Ubaidillah_2025_ThreeStage.pdf) | ReAct/Reflexion pipeline [DOI](https://doi.org/10.1109/ICoDSE68111.2025.11351825) | PO | Medium | PDH R035 ✓ |
| [M028](../PhamDuyHai/SLR/papers/R002_Kumar_2025_AIPowered.pdf) | Multi-LLM chaining [DOI](https://doi.org/10.1109/ACCESS.2025.3637221) | PIO | High | PDH R002 ✓ · DT R040 |
| [M029](../PhamDuyHai/SLR/papers/R043_Nguyen_2025_EvaluationFramework.pdf) | LLM test evaluation framework [DOI](https://doi.org/10.1109/ISSREW67781.2025.00081) | P | High | PDH R043 ✓ |
| [M030](../PhamDuyHai/SLR/papers/R004_Pan_2025_ASTER.pdf) | ASTER [DOI](https://doi.org/10.1109/ICSE-SEIP66354.2025.00042) | PIO | High | PDH R004 ✓ · DT R013 |

</details>

<details>
<summary>M031–M060</summary>

| PDF | Study and record | Tags | Quality | Member IDs |
| --- | --- | --- | --- | --- |
| [M031](../PhamDuyHai/SLR/papers/R032_Onishi_2025_BalancingCost.pdf) | Claude prompt cost study [DOI](https://doi.org/10.1109/FLLM67465.2025.11391174) | C | High | PDH R032 ✓ |
| [M032](../NguyenThaiHai/SLR/papers/R078_Huang_2026_RealWorldFunctions.pdf) | Real-world functions benchmark [DOI](https://doi.org/10.1145/3805043) | O | High | DT R020 ✓ · NTH R078 |
| [M033](../PhamDuyHai/SLR/papers/R024_Yang_2025_ClarifyingSemantics.pdf) | Clarifying Semantics of In-Context Examples [DOI](https://doi.org/10.1109/ASE63991.2025.00250) | P | High | PDH R024 · DT R031 ✓ |
| [M034](../PhamDuyHai/SLR/papers/R023_Azzam_2025_ComparativeStudy.pdf) | GenAI comparative study [DOI](https://doi.org/10.1109/IMSA65733.2025.11166964) | — | Medium | PDH R023 ✓ |
| [M035](../NguyenThaiHai/SLR/papers/R064_AltmayerPizzorno_2025_CoverUp.pdf) | CoverUp [DOI](https://doi.org/10.1145/3729398) | ICO | High | PDH R139 ✓ · NTH R064 · Tâm R210 |
| [M036](../PhamDuyHai/SLR/papers/R044_Gorla_2025_CubeTesterAI.pdf) | CubeTesterAI [DOI](https://doi.org/10.1109/ICST62969.2025.10988978) | PO | High | PDH R044 ✓ · DT R044 |
| [M037](../DuyTran/SLR/papers/R085_Yang_2025_DiffuTester.pdf) | DiffuTester [DOI](https://doi.org/10.18653/2026.emnlp-main.1046) | PO | High | DT R061 ✓ |
| [M038](../NguyenThaiHai/SLR/papers/R066_Yin_2025_ContextInjection.pdf) | Repository-aware context [DOI](https://doi.org/10.1109/ASE63991.2025.00058) | P | High | PDH R039 · NTH R066 ✓ · Tâm R111 |
| [M039](../PhamDuyHai/SLR/papers/R006_Godage_2025_EvaluatingEffectiveness.pdf) | LLM effectiveness evaluation [DOI](https://doi.org/10.1109/ICARC64760.2025.10962997) | O | Medium | PDH R006 ✓ · DT R037 |
| [M040](../PhamDuyHai/SLR/papers/R014_Wang_2025_ExplorationCode.pdf) | Code-analysis-driven generation [DOI](https://doi.org/10.1109/CISP-BMEI68103.2025.11259220) | PIO | Medium | PDH R014 ✓ |
| [M041](../PhamDuyHai/SLR/papers/R099_Dong_2025_FailMapper.pdf) | FailMapper [DOI](https://doi.org/10.1109/ASE63991.2025.00197) | PI | High | PDH R099 ✓ |
| [M042](../DuyTran/SLR/papers/R061_Wang_2025_FineGrained.pdf) | Autoware LLM testing [DOI](https://doi.org/10.48550/arXiv.2501.09866) | — | High | DT R046 ✓ |
| [M043](../NguyenThaiHai/SLR/papers/SB056_Xu_2025_HallucinationToConsensus.pdf) | CANDOR [DOI](https://doi.org/10.1145/3803418) | PIO | High | DT R024 · NTH SB056 ✓ |
| [M044](../PhamDuyHai/SLR/papers/R042_Yang_2025_IntelliUnitGen.pdf) | IntelliUnitGen [DOI](https://doi.org/10.1109/ACCESS.2025.3615990) | PO | High | PDH R042 ✓ · DT R050 |
| [M045](../NguyenThaiHai/SLR/papers/R018_Guzu_2025_CTestCaseGeneration.pdf) | C test generation study [DOI](https://doi.org/10.3390/electronics14112284) | — | Low | DT R033 · NTH R018 ✓ |
| [M046](../NguyenThaiHai/SLR/papers/R011_Zhang_2025_LessIsMore.pdf) | Less Is More [DOI](https://doi.org/10.1145/3715778) | PO | High | DT R034 · NTH R011 ✓ |
| [M047](../DuyTran/SLR/papers/R062_Antal_2025_LeveragingGPT.pdf) | Vulnerability-witnessing tests (GPT-4) [DOI](https://doi.org/10.1145/3756681.3757075) | P | Low | DT R047 ✓ |
| [M048](../PhamDuyHai/SLR/papers/R028_Qi_2025_LeveragingLong.pdf) | Long-method decomposition [DOI](https://doi.org/10.1109/SMC58881.2025.11343523) | PO | Medium | PDH R028 ✓ |
| [M049](../NguyenThaiHai/SLR/papers/R030_Baskaran_2025_AgenticAI.pdf) | Agentic AI generator [DOI](https://doi.org/10.36548/jucct.2025.4.003) | IO | Medium | DT R069 ✓ · NTH R030 |
| [M050](../NguyenThaiHai/SLR/papers/R029_Go_2025_LSPAI.pdf) | LSPAI [link](https://conf.researchr.org/details/fse-2025/fse-2025-industry-papers/12/LSPAI-An-IDE-Plugin-for-LLM-Powered-Multi-Language-Unit-Test-Generation-with-Languag) | P | Medium | NTH R029 ✓ |
| [M051](../PhamDuyHai/SLR/papers/R059_Ahammad_2025_MAGISTER.pdf) | MAGISTER [DOI](https://doi.org/10.1109/SITA67914.2025.11273637) | — | Medium | PDH R059 ✓ |
| [M052](../PhamDuyHai/SLR/papers/R052_Ma_2025_MUATC.pdf) | MUATC [DOI](https://doi.org/10.1109/APSEC66846.2025.00028) | PIO | High | PDH R052 ✓ |
| [M053](../PhamDuyHai/SLR/papers/R031_Chen_2025_MultiStage.pdf) | RustTest [DOI](https://doi.org/10.1109/APSEC66846.2025.00049) | ICO | High | PDH R031 ✓ |
| [M054](../PhamDuyHai/SLR/papers/R068_Straubinger_2025_MutationTesting.pdf) | LLM scientific debugging (mutation) [DOI](https://doi.org/10.1109/ICSTW64639.2025.10962485) | CO | High | PDH R068 ✓ |
| [M055](../NguyenThaiHai/SLR/papers/R004_Liao_2025_NavigatingLabyrinth.pdf) | JUnitGenie [DOI](https://doi.org/10.1109/ASE63991.2025.00063) | PO | Medium | PDH R003 · DT S13 · NTH R004 ✓ |
| [M056](../PhamDuyHai/SLR/papers/R037_Chu_2025_PALM.pdf) | PALM [DOI](https://doi.org/10.1109/ASE63991.2025.00223) | O | High | PDH R037 ✓ · DT R045 |
| [M057](../DuyTran/SLR/papers/R049_Zhang_2025_ReferenceRetrieval.pdf) | Reference-based RAG generation [DOI](https://doi.org/10.1145/3765758) | P | High | DT R038 ✓ |
| [M058](../PhamDuyHai/SLR/papers/R015_Yang_2025_ReflectivePrecise.pdf) | Reflective type-error tests [DOI](https://doi.org/10.1109/ASE63991.2025.00233) | — | High | PDH R015 ✓ · DT R048 |
| [M059](../PhamDuyHai/SLR/papers/R020_Cheng_2025_Rug.pdf) | Rug [DOI](https://doi.org/10.1109/ICSE55347.2025.00097) | — | Medium | PDH R020 ✓ · DT R016 |
| [M060](../NguyenThaiHai/SLR/papers/R028_Lin_2025_SGTest.pdf) | SGTest [DOI](https://doi.org/10.18293/SEKE2025-043) | PO | High | NTH R028 ✓ |

</details>

<details>
<summary>M061–M090</summary>

| PDF | Study and record | Tags | Quality | Member IDs |
| --- | --- | --- | --- | --- |
| [M061](../PhamDuyHai/SLR/papers/R041_Genc_2025_SoftwareAutomation.pdf) | Unit-test automation (edge cases) [DOI](https://doi.org/10.1109/UBMK67458.2025.11206953) | — | Low | PDH R041 ✓ · DT R059 |
| [M062](../PhamDuyHai/SLR/papers/R011_Wei_2025_StaticAnalysis.pdf) | Static analysis + LLM (Java) [DOI](https://doi.org/10.1109/AEMCSE65292.2025.11042526) | P | Medium | PDH R011 ✓ |
| [M063](../DuyTran/SLR/papers/R036_Liu_2025_STRUT.pdf) | STRUT [DOI](https://doi.org/10.1145/3728970) | ICO | High | DT R030 ✓ |
| [M064](../PhamDuyHai/SLR/papers/R009_Nan_2025_IntentionGuided.pdf) | IntUT [DOI](https://doi.org/10.1109/ICSE55347.2025.00243) | PCO | Low | PDH R009 ✓ · DT R012 |
| [M065](../PhamDuyHai/SLR/papers/R025_Rafique_2025_Transformer.pdf) | Transformer-based generation [DOI](https://doi.org/10.1109/CAI64502.2025.00115) | — | High | PDH R025 ✓ |
| [M066](../DuyTran/SLR/papers/R075_Fu_2025_UAgent.pdf) | UAgent [DOI](https://doi.org/10.1145/3733821.3763027) | — | High | DT R056 ✓ |
| [M067](../PhamDuyHai/SLR/papers/R030_Zahrani_2025_SourceCode.pdf) | CFG-based generation [DOI](https://doi.org/10.1109/ICoDSE68111.2025.11351627) | O | Low | PDH R030 ✓ |
| [M068](../NguyenThaiHai/SLR/papers/SB052_Charalambous_2025_UnitTenX.pdf) | UnitTenX [DOI](https://doi.org/10.48550/arXiv.2510.05441) | I | Low | DT R053 · NTH SB052 ✓ |
| [M069](../NguyenThaiHai/SLR/papers/R034_Zeng_2026_LogicGuided.pdf) | Logic-CoT [DOI](https://doi.org/10.3390/app16052542) | PO | High | DT R063 · NTH R034 ✓ |
| [M070](../PhamDuyHai/SLR/papers/R027_Wang_2026_MultiStageRepair.pdf) | Multi-stage test repair [DOI](https://doi.org/10.1109/ICNLP69856.2026.11527996) | PCO | High | PDH R027 ✓ |
| [M071](../PhamDuyHai/SLR/papers/R110_Smolic_2026_AIAssisted.pdf) | AI-assisted TDD case study [DOI](https://doi.org/10.1109/MIPRO70003.2026.11591524) | O | Low | PDH R110 ✓ |
| [M072](../PhamDuyHai/SLR/papers/R117_Gawali_2026_AgenticCodebase.pdf) | Agentic codebase enhancement [DOI](https://doi.org/10.1109/ICoICET68875.2026.11761319) | — | Low | PDH R117 ✓ |
| [M073](../NguyenThaiHai/SLR/papers/R096_AryaDevi_2026_AIIntensiveSystems.pdf) | AI-intensive systems (NLP) [DOI](https://doi.org/10.51483/IJAIML.6.3.2026.37-51) | PCO | High | NTH R096 ✓ |
| [M074](../DuyTran/SLR/papers/R026_Zhang_2026_ChainThought.pdf) | TestCTRL (CoT + RL) [DOI](https://doi.org/10.1145/3745765) | PO | High | DT R021 ✓ |
| [M075](../NguyenThaiHai/SLR/papers/SB038_Lu_2026_BeyondCoverage.pdf) | Beyond Coverage [DOI](https://doi.org/10.1145/3798251) | P | High | NTH SB038 ✓ |
| [M076](../NguyenThaiHai/SLR/papers/SB060_Liu_2026_BeyondHeuristics.pdf) | Beyond Heuristics [DOI](https://doi.org/10.4230/LIPIcs.ESEM.2026.47) | P | High | NTH SB060 ✓ |
| [M077](../PhamDuyHai/SLR/papers/R046_Ahmad_2026_BoostingIndustrial.pdf) | Boosting (industrial C++) [DOI](https://doi.org/10.1109/ACCESS.2026.3690571) | I | High | PDH R046 ✓ · DT R064 |
| [M078](../DuyTran/SLR/papers/R113_Pasternak_2026_CanCoding.pdf) | Coding agents write and transpile tests [DOI](https://doi.org/10.48550/arXiv.2611.21797) | — | Unscored | DT S07 ✓ |
| [M079](../NguyenThaiHai/SLR/papers/R005_Yang_2026_CGTest.pdf) | CGTest [link](https://www.sciencedirect.com/science/article/abs/pii/S0164121226002888) | PO | High | NTH R005 ✓ |
| [M080](../NguyenThaiHai/SLR/papers/SB046_Zhou_2026_ChangeAndCover.pdf) | Change And Cover [DOI](https://doi.org/10.1145/3744916.3787768) | IC | High | NTH SB046 ✓ · Phúc R041 |
| [M081](../NguyenThaiHai/SLR/papers/SB044_Wang_2026_CodeA1.pdf) | Code-A1 [link](https://aclanthology.org/2026.findings-emnlp.480/) | — | High | NTH SB044 ✓ |
| [M082](../PhamDuyHai/SLR/papers/R049_Liu_2026_CogPath.pdf) | CogPath [DOI](https://doi.org/10.1109/SCAM71261.2026.00009) | PICO | High | PDH R049 ✓ |
| [M083](../DuyTran/SLR/papers/R116_Yu_2026_ConUT.pdf) | ConUT [DOI](https://doi.org/10.1145/3832260) | PO | Unscored | DT S09 ✓ |
| [M084](../NguyenThaiHai/SLR/papers/SB021_Li_2026_SelfRepairTrap.pdf) | Self-repair trap [DOI](https://doi.org/10.1145/3832783.3834421) | PC | High | NTH SB021 ✓ |
| [M085](../NguyenThaiHai/SLR/papers/SB022_Zhao_2026_MisguidanceEffect.pdf) | Buggy-code misguidance [DOI](https://doi.org/10.1145/3832204) | PCO | High | NTH SB022 ✓ |
| [M086](../NguyenThaiHai/SLR/papers/SB015_Wang_2026_GreedySteps.pdf) | TestDecision [DOI](https://doi.org/10.1145/3832162) | ICO | High | DT S10 · NTH SB015 ✓ |
| [M087](../NguyenThaiHai/SLR/papers/R086_Qi_2026_ProjectSpecificTests.pdf) | Requirement-intention tests [DOI](https://doi.org/10.1145/3832181) | P | High | NTH R086 ✓ |
| [M088](../PhamDuyHai/SLR/papers/R007_Liu_2026_HieraTest.pdf) | HieraTest [DOI](https://doi.org/10.1109/SANER67736.2026.00013) | PO | High | PDH R007 ✓ |
| [M089](../NguyenThaiHai/SLR/papers/R103_Konstantinou_2026_NewerLLMs.pdf) | Newer-LLM-versions study [DOI](https://doi.org/10.1109/ICST69053.2026.00040) | PIO | High | PDH R022 ✓ · DT R042 · NTH R103 |
| [M090](../NguyenThaiHai/SLR/papers/R056_Walczak_2026_CodeContext.pdf) | Code context and prompting [DOI](https://doi.org/10.1016/j.jss.2026.112834) | CO | Medium | NTH R056 ✓ |

</details>

<details>
<summary>M091–M123</summary>

| PDF | Study and record | Tags | Quality | Member IDs |
| --- | --- | --- | --- | --- |
| [M091](../DuyTran/SLR/papers/R093_Liu_2026_JSTestCraft.pdf) | JSTestCraft [DOI](https://doi.org/10.1145/3828725) | IO | High | DT R068 ✓ |
| [M092](../NguyenThaiHai/SLR/papers/R067_Li_2026_KnowledgeMatters.pdf) | KTester [DOI](https://doi.org/10.1145/3744916.3787769) | PO | High | NTH R067 ✓ · Phúc R033 · Tâm R205 |
| [M093](../NguyenThaiHai/SLR/papers/R038_George_2026_LLMTest.pdf) | LLM-Test [DOI](https://doi.org/10.63090/IJITRS/3139.3209.0022) | PICO | High | NTH R038 ✓ |
| [M094](../PhamDuyHai/SLR/papers/R135_Gu_2026_Panta.pdf) | Panta [DOI](https://doi.org/10.1145/3744916.3764553) | PICO | High | PDH R135 ✓ · DT R014 |
| [M095](../PhamDuyHai/SLR/papers/R017_Wimalagunasekara_2026_ReactVueAngular.pdf) | React/Vue/Angular component tests [DOI](https://doi.org/10.1109/ICARC68737.2026.11453759) | O | High | PDH R017 ✓ |
| [M096](../PhamDuyHai/SLR/papers/R084_Rashid_2026_LLM2Alloy.pdf) | LLM2Alloy [DOI](https://doi.org/10.1109/ICST69053.2026.00092) | CO | High | PDH R084 ✓ |
| [M097](../PhamDuyHai/SLR/papers/R140_Go_2026_LSPRAG.pdf) | LSPRAG [DOI](https://doi.org/10.1145/3744916.3773189) | P | Medium | PDH R140 ✓ |
| [M098](../NguyenThaiHai/SLR/papers/SB037_Xu_2026_MRCoupler.pdf) | MR-Coupler [DOI](https://doi.org/10.1145/3808213) | P | High | NTH SB037 ✓ |
| [M099](../NguyenThaiHai/SLR/papers/R010_Wang_2026_MutationGuided.pdf) | MutGen [DOI](https://doi.org/10.1109/TSE.2026.3682975) | PCO | High | PDH R008 ✓ · DT R027 · NTH R010 |
| [M100](../NguyenThaiHai/SLR/papers/R014_Ferrer_2026_ContextAndCost.pdf) | External-dependency context [DOI](https://doi.org/10.1111/exsy.70401) | PO | High | NTH R014 ✓ |
| [M101](../PhamDuyHai/SLR/papers/R013_Haratian_2026_PRAware.pdf) | PR-aware generation [DOI](https://doi.org/10.1109/COMPSAC69091.2026.00055) | P | High | PDH R013 ✓ · DT R065 · Tâm R032 |
| [M102](../NguyenThaiHai/SLR/papers/R120_Tran_2026_ProgramStructure.pdf) | Structure-aware LMs [link](https://aclanthology.org/2026.findings-acl.540/) | O | High | NTH R120 ✓ |
| [M103](../DuyTran/SLR/papers/R112_Qiu_2026_ReconstructingObjects.pdf) | Reconstructing Objects for Software Testing [DOI](https://doi.org/10.1145/3864372) | — | Unscored | DT S06 ✓ |
| [M104](../PhamDuyHai/SLR/papers/R026_Gao_2026_SADGen.pdf) | SAD-Gen [DOI](https://doi.org/10.1109/IJCNN69854.2026.11728643) | PO | Medium | PDH R026 ✓ |
| [M105](../NguyenThaiHai/SLR/papers/R109_Rigdon_2026_SkyUnit.pdf) | SKY UNIT [DOI](https://doi.org/10.48009/1_iis_2026_146) | O | Medium | NTH R109 ✓ |
| [M106](../DuyTran/SLR/papers/R115_Cao_2026_STARS.pdf) | STARS [DOI](https://doi.org/10.1145/3832283) | P | Unscored | DT S08 ✓ |
| [M107](../NguyenThaiHai/SLR/papers/R062_Hua_2026_FileLevelData.pdf) | Repo-Smith [DOI](https://doi.org/10.1145/3832783.3837477) | ICO | High | DT R066 · NTH R062 ✓ |
| [M108](../PhamDuyHai/SLR/papers/R086_Bruches_2026_TAMEval.pdf) | TAM-Eval [DOI](https://doi.org/10.1109/SANER-C67878.2026.00057) | P | High | PDH R086 ✓ · DT S12 |
| [M109](../NguyenThaiHai/SLR/papers/R023_Chang_2026_TestVsMutant.pdf) | Test vs Mutant [DOI](https://doi.org/10.1145/3832122) | PIO | High | DT R028 ✓ · NTH R023 |
| [M110](../DuyTran/SLR/papers/R131_Zhou_2026_TestTailor.pdf) | TestTailor [DOI](https://doi.org/10.1145/3797140) | IO | Unscored | DT S11 ✓ |
| [M111](../NguyenThaiHai/SLR/papers/SB055_Le_2025_TestWeaver.pdf) | TestWeaver [DOI](https://doi.org/10.1145/3744916.3787805) | IO | High | NTH SB055 ✓ |
| [M112](../NguyenThaiHai/SLR/papers/SB023_Liu_2026_TypeTest.pdf) | TypeTest [DOI](https://doi.org/10.1145/3830083) | IO | High | NTH SB023 ✓ · Tâm R117 |
| [M113](../PhamDuyHai/SLR/papers/R047_Agarwal_2026_WhatInputs.pdf) | Inputs for LLM test generation [DOI](https://doi.org/10.1109/MS.2025.3621625) | — | High | PDH R047 ✓ · DT R067 |
| [M114](../NguyenMinhPhuc/SLR/papers/44_LLMsAndPrompting.pdf) | Prompting for unit tests (ASE / EMSE) [DOI](https://doi.org/10.1007/s10664-026-10840-4) | PC | Unscored | Phúc R043 · Tâm R105 ✓ |
| [M115](../NguyenMinhPhuc/SLR/papers/25_TELPA.pdf) | TELPA [DOI](https://doi.org/10.1145/3748505) | ICO | Unscored | Phúc R024 ✓ |
| [M116](../NguyenMinhPhuc/SLR/papers/07_Diop_FromScenarioToCode.pdf) | From Scenario to Code [DOI](https://doi.org/10.1145/3779657.3779658) | PO | Unscored | Phúc R006 ✓ |
| [M117](../NguyenMinhPhuc/SLR/papers/14_LegaTest.pdf) | LegaTest [DOI](https://doi.org/10.1145/3819237) | PICO | Unscored | Phúc R013 ✓ |
| [M118](../NguyenMinhPhuc/SLR/papers/12_Huang_IncorrectCodeTestGen.pdf) | Incorrect code and test generation [DOI](https://doi.org/10.1145/3744916.3764532) | — | Unscored | Phúc R011 ✓ |
| [M119](../Tam/SLR/papers/0096_R185.pdf) | NaturalCodeBench [DOI](https://doi.org/10.18653/v1/2024.findings-acl.471) | PO | Unscored | Tâm R185 ✓ |
| [M120](../Tam/SLR/papers/0112_R213.pdf) | Fine-tuning LLMs for unit testing [DOI](https://doi.org/10.1145/3728951) | PC | Unscored | Tâm R213 ✓ |
| [M121](../Tam/SLR/papers/0114_R216.pdf) | Understandability of generated tests [DOI](https://doi.org/10.1109/icse55347.2025.00032) | PO | Unscored | Tâm R216 ✓ |
| [M122](../Tam/SLR/papers/0095_R184.pdf) | RepoST [DOI](https://doi.org/10.48550/arxiv.2503.07358) | IO | Unscored | Tâm R184 ✓ |
| [M123](../Tam/SLR/papers/0004_R003.pdf) | Context Matters (CATGen) [DOI](https://doi.org/10.1145/3832242) | PO | Unscored | Tâm R003 ✓ |

</details>
