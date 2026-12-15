# RBL-2 — RQ check (individual) — Trần Đỗ Thái Duy / Semantic Scholar

- Group · SP27-W5-05 · SWT302 · 2026-12-15 (ICT). Companion file: [rq-validation.md](rq-validation.md) (gap statements and RQ).
- Status: **Provisional individual review; not a locked group RQ.** Prepared from the lecturer's Step 1–3 screenshots, `evidence-table.md` (64 papers: 51 main part read in full text, 13 snowballing papers filled from screening notes), `03_final_included.csv`, [prisma-flow.md](prisma-flow.md), [search-log.md](search-log.md) and `ie_criteria.md`.
- Limits of this draft: the PDFs were **not re-opened** for this version. Limitations, numbers and pages are those of `evidence-table.md` (shortened cells); verbatim quotations are not reproduced and are marked "to copy from PDF". Nothing here is an independent crosscheck.
- The group merged evidence table and RQ evidence map are incomplete. This file is input to the PL's `team-synthesis/rq-validation.md`, not a substitute for it.

## 1. Literature grounding and counterevidence (Step 2)

### 1.1 Registered RQ and scope

On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

| Element | Exact registered scope | Papers carrying the broad flag | Evidence and remaining check |
|---|---|---:|---|
| P | 100 Java problems from IBM CodeNet / one accepted reference solution per problem; JUnit 5 | 32 | R042 Table I (6 Java projects, 393 classes); R027 (HumanEval-Java and LeetCode-Java, 204 subjects, p.7); R024 (HumanEvalJava, LeetCode-Java, JUnit 5, p.14); R014 Table 1 (14 Defects4J projects). These ground Java unit-test generation, not the 100 CodeNet problems. Only R018 mentions CodeNet, and not as the evaluation set (evidence table, `Research gap`). |
| I | ChatGPT and Claude, iterative JaCoCo uncovered-branch feedback | 13 | R011 (coverage-guided feedback iterations, ChatGPT-3.5); R014 (dynamic coverage feedback, Llama 3.3 70B main, Claude 3.5 Haiku among four LLMs); R024 (JaCoCo uncovered lines in the prompt); R030 (uncovered branch conditions fed back, C). Isolated JaCoCo-only feedback for both chosen models is not established. Claude appears with a feedback loop only in R014. |
| C | Single-shot prompt without feedback | 7 | R011 (ChatGPT-3.5 single prompting, p.16–17); R014 (same LLM without analysis and feedback, Table 3, p.8–9); R027 (GEN_vanilla, Table I, p.9); R030 (ablation without feedback optimisation); S10 (direct single call, pilot Table 1, notes only). Match initial prompt, model, solution and evaluation; record unequal call budgets. |
| O | JUnit 5 branch coverage measured by JaCoCo | 34 | R011, R014, R024, R027, R042 Table II (p.6). Do not substitute line coverage, mutation score or pass rate for branch coverage. |

These counts use the `Near RQ` column of `evidence-table.md` (after the cross-check of the full texts), not a new exact-match coding. The flags overlap. A flag means the paper touches the element, not that it matches the RQ. All four elements have literature grounding at the concept level; the exact sample and the content of the feedback still require verification.

### 1.2 Evidence-table entry gate (PL's Step 1 — individual check)

| Gate | Pass when | Result | Status |
|---|---|---|---|
| P1 | ≥ 12 papers included | 64 included (51 read in full text) | Pass |
| P2 | Tool/LLM column: ≥ 90% of rows have data | 64 / 64 = 100% | Pass |
| P3 | Results column: ≥ 50% of rows have a number | 50 / 64 = 78% (main part 42 / 51 = 82%) | Pass |
| P4 | Limitations column: ≥ 50% of rows have data | 25 / 64 = 39% (main part 25 / 51 = 49%) | **Fail** |
| P5 | Metric column names the specific metric | 60 / 64 rows have a metric; R020, R048, R049, R067 and S06 list "accuracy" and must say what it measures | Pass, 5 cells to fix |

The screenshot definitions of P1–P5 were read at low resolution; the thresholds above are those printed in the screenshot. P4 → re-read Threats to Validity and Future Work of the 26 main-part papers marked N/A and read the 13 snowballing PDFs; 7 more rows with data are needed to reach 50% (32 / 64). Imported reliability: 42 High, 3 Medium, 6 Low, 13 not rated. No UNSURE is left (see `prisma-flow.md`).

### 1.3 Comparison of all 64 INCLUDE papers

— = not assigned. The limitation column is the wording of `evidence-table.md`, not a new full-text extraction. Do not treat missing evidence as proof that a technique has never been used.

| ID | Paper | P | I | C | O | Reliability | Author limitations / extraction note |
|---|---|---|---|---|---|---|---|
| R002 | An Empirical Evaluation of Using Large Language Models for Automate… (2023) | — | — | — | ✓ | High (4/4) | Internal: example snippets are matched to functions by name only; External: 25 npm packages (p.15–16) |
| R004 | Effective Test Generation Using Pre-trained Large Language Models a… (2023) | — | — | — | — | High (4/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R005 | HITS: High-coverage LLM-based Unit Test Generation via Method Slicing (2024) | ✓ | — | — | ✓ | High (3/4) | Limited dataset (projects with over 30 complex methods dropped for budget) and only gpt-3.5-turbo used (p.10) |
| R006 | ChatGPT vs SBST: A Comparative Assessment of Unit Test Suite Genera… (2023) | ✓ | — | — | — | High (3/4) | Only the queries made manually; ChatGPT is closed and keeps changing (p.9) |
| R007 | Using Large Language Models to Generate JUnit Tests: An Empirical S… (2023) | ✓ | — | — | ✓ | High (3/4) | Internal validity: canonical Java solutions for HumanEval were written by the authors and vetted with a test set (p.8) |
| R008 | TESTEVAL: Benchmarking Large Language Models for Test Case Generation (2024) | — | — | — | ✓ | High (4/4) | Limited to Python (p.9) |
| R009 | TestGenEval: A Real World Unit Test Generation and Test Completion… (2024) | — | — | — | — | High (4/4) | Possible overfitting to SWE-Bench repositories; more limits in Appendix H (p.9) |
| R010 | An initial investigation of ChatGPT unit test generation capability (2023) | ✓ | — | — | — | High (4/4) | Sampling bias in programs and tools; mitigated by reusing programs from earlier studies (p.9) |
| R011 | TestART: Improving LLM-based Unit Testing via Co-evolution of Autom… (2024) | ✓ | ✓ | ✓ | ✓ | High (3/4) | Baselines for comparison: four kinds of solutions chosen as state of the art (p.20) |
| R012 | Test Intention Guided LLM-Based Unit Test Generation (2025) | ✓ | — | — | ✓ | Low (1/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R013 | ASTER: Natural and Multi-Language Unit Test Generation with LLMs (2024) | ✓ | ✓ | — | ✓ | High (3/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R014 | LLM Test Generation via Iterative Hybrid Program Analysis (2025) | ✓ | ✓ | ✓ | ✓ | High (4/4) | Depends on the LLM used; coverage does not guarantee test effectiveness; Defects4J contamination possible (p.10) |
| R016 | Rug: Turbo Llm for Rust Unit Test Generation (2025) | — | — | — | — | Medium (2/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R017 | Retrieval-Augmented Test Generation: How Far Are We? (2024) | — | — | — | — | High (4/4) | Internal validity: LLM non-determinism, temperature set to 0 (p.11) |
| R018 | UniTSyn: A Large-Scale Dataset Capable of Enhancing the Prowess of… (2024) | — | — | — | — | High (3/4) | Manual hooks needed for some languages (C++, JavaScript) (p.8) |
| R019 | TestBench: Evaluating Class-Level Test Case Generation Capability o… (2024) | ✓ | — | — | — | High (3/4) | Data leakage risk; an additional newer dataset was built to mitigate (p.14) |
| R020 | Benchmarking LLMs for Unit Test Generation from Real-World Functions (2025) | — | — | — | ✓ | High (3/4) | Internal validity: non-determinism of LLM output (p.22) |
| R021 | Automated Unit Test Generation via Chain-of-Thought Prompt and Rein… (2026) | ✓ | — | — | ✓ | High (3/4) | Dataset bias: CoT and reward data from public Java projects (p.24) |
| R022 | Optimizing Search-Based Unit Test Generation with Large Language Mo… (2024) | — | — | — | ✓ | High (3/4) | Prompts for the LLM are basic; more advanced prompting may do better (p.8) |
| R024 | Hallucination to Consensus: Multi-Agent LLMs for End-to-End JUnit T… (2025) | ✓ | ✓ | — | ✓ | High (3/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R027 | Mutation-Guided Unit Test Generation With a Large Language Model (2025) | ✓ | — | ✓ | ✓ | High (4/4) | LLM settings (temperature, top-p, max length) may change outcomes (p.11) |
| R028 | Test vs Mutant: Adversarial LLM Agents for Robust Unit Test Generation (2026) | ✓ | ✓ | — | ✓ | High (3/4) | Construct validity: coverage and fault-detection metrics; other categories discussed (p.19) |
| R030 | STRUT: Structured Seed Case Guided Unit Test Generation for C Progr… (2025) | — | ✓ | ✓ | ✓ | High (3/4) | Complex C programs (multi-threading, external dependencies, state) may limit results (p.19) |
| R031 | Clarifying Semantics of In-Context Examples for Unit Test Generation (2025) | ✓ | — | — | — | High (4/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R033 | Large Language Models for C Test Case Generation: A Comparative Ana… (2025) | — | — | — | — | Low (1/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R034 | Less Is More: On the Importance of Data Quality for Unit Test Gener… (2025) | ✓ | — | — | ✓ | High (3/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R037 | Evaluating the Effectiveness of Large Language Models in Automated… (2025) | — | — | — | — | Medium (2/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R038 | Reference-Based Retrieval-Augmented Unit Test Generation (2025) | ✓ | — | — | — | High (3/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R040 | AI-Powered Unit Test Generation via Multi-LLM Chaining: A Case Stud… (2025) | ✓ | — | — | ✓ | High (3/4) | Output varies between runs even at low temperature (p.11) |
| R042 | How well LLM-based test generation techniques perform with newer LL… (2026) | ✓ | ✓ | — | ✓ | High (4/4) | Choice of compared tools; dependence on the underlying LLMs; possible data leakage (p.10) |
| R043 | AI-Driven Testing: Unleashing Autonomous Systems for Superior Softw… (2024) | — | — | — | — | Medium (2/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R044 | CubeTesterAI: Automated JUnit Test Generation Using the LLaMA Model (2025) | ✓ | — | — | ✓ | High (3/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R045 | PALM: Synergizing Program Analysis and LLMs to Enhance Rust Unit Te… (2025) | — | — | — | ✓ | High (3/4) | Single LLM (GPT-4o mini) only (p.10) |
| R046 | Fine-grained Testing for Autonomous Driving Software: a Study on Au… (2025) | — | — | — | — | High (3/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R047 | Leveraging GPT-4 for Vulnerability-Witnessing Unit Test Generation (2025) | ✓ | — | — | — | Low (1/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R048 | Reflective Unit Test Generation for Precise Type Error Detection wi… (2025) | — | — | — | — | High (4/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R049 | A Cascaded Pipeline for Self-Directed, Model-Agnostic Unit Test Gen… (2025) | ✓ | — | — | ✓ | High (4/4) | Results may not carry over to other languages (p.11) |
| R050 | IntelliUnitGen: A Unit Test Case Generation Framework Based on the… (2025) | ✓ | — | — | ✓ | High (3/4) | Static-analysis information is extracted incompletely (p.20) |
| R052 | Generate High-Coverage Unit Test Data Using the LLM Tool (2024) | — | ✓ | — | — | Low (0/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R053 | UnitTenX: Generating Tests for Legacy Packages with AI Agents Power… (2025) | — | — | — | — | Low (1/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R056 | UAgent: Adversarial Co-evolution for Targeted Bug Revelation in Uni… (2025) | — | — | — | — | High (3/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R059 | Software Unit Test Automation with LLM-Based Generative AI: Evaluat… (2025) | — | — | — | — | Low (1/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R060 | Unit Test Generation Multi-Agent AI System for Enhancing Software D… (2024) | — | — | — | ✓ | High (3/4) | Limited by the underlying model; focused on branch coverage only (p.4) |
| R061 | DiffuTester: Accelerating Unit Test Generation for Diffusion LLMs v… (2025) | ✓ | — | — | ✓ | High (3/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R063 | A Logic-Guided and Explainable Approach to LLM-Based Unit Test Gene… (2026) | ✓ | — | — | ✓ | High (3/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R064 | Boosting Test Generation in Industrial Codebases: A Comparative Stu… (2026) | — | ✓ | ✓ | — | High (4/4) | Line coverage does not guarantee effectiveness; fine-tuning may need repeating per project (p.14–15) |
| R065 | PR-Aware Automated Unit Test Generation: Challenges and Opportunities (2026) | ✓ | — | — | — | High (4/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R066 | Synthesizing File-Level Data for Unit Test Generation with Chain-of… (2026) | — | — | — | ✓ | High (3/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R067 | What Inputs Drive Effective Large Language Model-Based Unit Test Ge… (2026) | — | — | — | — | High (4/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R068 | JSTestCraft: Addressing Context Deficits in JavaScript Unit Test Ge… (2026) | — | ✓ | — | ✓ | High (3/4) | N/A – no threats-to-validity or limitations section found in the text read |
| R069 | LLM Driven Unit Test Case Generation Using Agentic AI (2025) | — | ✓ | — | ✓ | High (3/4) | N/A – no threats-to-validity or limitations section found in the text read |
| S01 | Automated Unit Test Improvement using Large Language Models at Meta (2024) | — | — | — | — | Not rated | not extracted (snowballing PDF not read; screening notes only) |
| S02 | ChatUniTest: A Framework for LLM-Based Test Generation (2023) | ✓ | — | — | — | Not rated | not extracted (snowballing PDF not read; screening notes only) |
| S03 | Code-Aware Prompting: A Study of Coverage-Guided Test Generation in… (2024) | — | — | ✓ | ✓ | Not rated | not extracted (snowballing PDF not read; screening notes only) |
| S04 | CAT-LM: Training Language Models on Aligned Code and Tests (2023) | ✓ | — | — | — | Not rated | not extracted (snowballing PDF not read; screening notes only) |
| S05 | On the Evaluation of Large Language Models in Unit Test Generation (2024) | ✓ | — | — | ✓ | Not rated | not extracted (snowballing PDF not read; screening notes only) |
| S06 | Reconstructing Objects for Software Testing (2026) | — | — | — | — | Not rated | not extracted (snowballing PDF not read; screening notes only) |
| S07 | Can Coding Agents Write and Transpile Unit Tests (2026) | — | — | — | — | Not rated | not extracted (snowballing PDF not read; screening notes only) |
| S08 | STARS: Static Analysis-Guided Assertion Synthesis using Large Langu… (2026) | ✓ | — | — | — | Not rated | not extracted (snowballing PDF not read; screening notes only) |
| S09 | ConUT: Condition-Aware Test Generation for Complex Java Code (2026) | ✓ | — | — | ✓ | Not rated | not extracted (snowballing PDF not read; screening notes only) |
| S10 | From Greedy Steps to Global Optimization: Learning Sequential Test… (2026) | — | ✓ | ✓ | ✓ | Not rated | not extracted (snowballing PDF not read; screening notes only) |
| S11 | TestTailor: Generating High-Coverage Tests via Path-Proximal Tests… (2026) | — | ✓ | — | ✓ | Not rated | not extracted (snowballing PDF not read; screening notes only) |
| S12 | TAM-Eval: Evaluating LLMs for Automated Unit Test Maintenance (2026) | ✓ | — | — | — | Not rated | not extracted (snowballing PDF not read; screening notes only) |
| S13 | Navigating the Labyrinth: Path-Sensitive Unit Test Generation with… (2025) | ✓ | — | — | ✓ | Not rated | not extracted (snowballing PDF not read; screening notes only) |

### 1.4 Priority counterevidence (nine papers touching 3 or more elements)

| Paper | Flags | Reported evidence and locator | Difference from the exact RQ / challenge |
|---|---|---|---|
| R011 TestART (TOSEM) | P I C O | Five sub-projects: 88.54% branch / 90.96% line; about +19% branch and line over ChatGPT-3.5 single prompting (p.16–17). | Defects4J-style projects, ChatGPT-3.5 only; the workflow also contains template-based repair. The text on arXiv (2408.03095) says that the feedback step collects the uncovered branch content, so element I may be a closer match than the table says; **verify in the PDF**. |
| R014 Panta (ICSE 2026) | P I C O | Higher branch coverage than SymPrompt (Table 2, p.7) and than the ablation baseline of the same LLM (Table 3, p.8); abstract +23% branch over the state of the art (p.1). | 14 Defects4J projects; Llama 3.3 70B main model, Claude 3.5 Haiku and GPT-4o Mini among four LLMs; the baseline removes program analysis and feedback together, so it is not a documented single request. No repository link found. |
| R013 ASTER | P I O | Prompts target uncovered lines (p.2–3); Java EE +10.6% branch over EvoSuite (abstract-level). | Comparator is EvoSuite, not a no-feedback prompt; line-level feedback. |
| R024 CANDOR | P I O | JaCoCo uncovered lines in the prompt; JUnit 5 on HumanEvalJava and LeetCode-Java (p.14); oracle correctness 0.991 vs 0.704 for the best baseline (p.14). | Multi-agent pipeline with open LLMs; branch-coverage tables not extracted. The nearest to the RQ in programme size and JUnit version. |
| R027 MutGen | P C O | Branch 95.8% / 94.8% vs 92.8% / 92.7% for the same LLM without feedback (HumanEval-Java / LeetCode-Java, Table I, p.9). | Mutation feedback, not branch feedback; Llama 3.3 70B. Shows a ceiling: the plain LLM already covers about 93%. |
| R028 AdverTest | P I O | Removing one component lowers coverage by 22.17% line / 30.75% branch (p.14). | Adversarial agents with coverage map and mutants; Defects4J; DeepSeek-class LLM. |
| R030 STRUT | I C O | Uncovered branch conditions fed back; +33% branch over GPT-4o, ablation with / without feedback (p.3). | C programs (1,709 focal methods), not Java. |
| R042 Newer LLM versions | P I O | Table II (p.6), branch: LLM-Plain 35.33%, HITS 29.49%, SymPrompt 27.19%, CoverUp 25.11%, TestSpark 16.48%. | Replication of tools on GPT-4o-mini, Llama 3.3 70B, DeepSeek V3; the request budget of each baseline is not verified, so it is not evidence about feedback versus one request. |
| S10 TestDecision | I C O | Pilot Table 1: direct single call against guided iteration with uncovered line/branch feedback (notes only). | Python; numbers not extracted; PDF not read. |

Other counterevidence outside the 64 (screened out as IC-T or IC-P, so not counted): YATE (arXiv 2507.18316: re-prompts the LLM with uncovered branches, Java, four LLMs), NEUROTESTGEN (prompts built from JaCoCo uncovered elements, Defects4J), FeedbackLLM (arXiv 2605.01264, May 2026: branch-feedback agent, C and Python). R052 (Low reliability) describes a small ChatGPT loop that reads uncovered statements and branches and re-prompts. No excluded record is counted as INCLUDE.

### 1.5 Conclusion about novelty — one of the lecturer's four outcomes

The provisional course classification is **Replication (4/4 match)**, because R011 and R014 both carry all four flags. At the level of the exact design, the registered study is a **contextual replication with a controlled extension**: it would fix one accepted Java solution per CodeNet problem, give two named model families the same JaCoCo missed-branch information, use JUnit 5, and compare each model with its own single-shot prompt. The two closest papers differ in dataset (Defects4J), in the LLMs (ChatGPT-3.5; Llama 3.3 70B with a Claude Haiku among four) and in the content of the feedback.

Retain the registered question conditionally. The group still has to reconcile the evidence table, re-read TestART and Panta, and report the 4/4 match to the PL and the lecturer before the RQ is locked; if the group refuses a replication, change I or C under the rules of the RQ registration.

## 2. Research gaps and candidate RQ (end of Step 2)

### 2.1 Original gap hypothesis

The working hypothesis was that pointing the generator at missed branches raises branch coverage over one prompt. This is a retrospective statement: no dated sentence written before counting the papers was available, and the group's original gap sentence has to be added here verbatim by the PL.

**How the evidence was selected.** On 2026-12-15 the 64 rows of `evidence-table.md` were read for stated limitations, the nine closest papers of §1.4 were compared with the RQ, and a supplementary search was run (see `search-log.md`, section 10). For each comparison the checks were: unit under test, model version, information returned after execution, number of requests, and coverage definition. Percentages from different datasets were never pooled.

**Sensitivity to the evidence set.** Rows whose space-separated tags contain every letter of each column heading:

| Records retained | Records | O | P and O | P, I and O | All four |
|---|---:|---:|---:|---:|---:|
| All INCLUDE | 64 | 34 | 21 | 6 | 2 |
| Rated High only | 42 | 27 | 17 | 6 | 2 |
| Main part only (Semantic Scholar) | 51 | 28 | 18 | 6 | 2 |
| Without R011 and R014 | 62 | 32 | 19 | 4 | 0 |

The six P-I-O papers are R011, R013, R014, R024, R028 and R042. The two four-tag papers are R011 and R014; without them no paper carries all four flags, so the 4/4 conclusion rests on two papers whose C flag depends on how their baselines are read.

### 2.2 Evidence for the gap statements

The limitations below are shortened cells from `evidence-table.md`, with the page of the paper. The verbatim quotation and section of each is **to copy from the PDF** before submission. Counts are documented examples, not frequencies in the literature.

#### GAP-D. Transfer across datasets and tasks

| Study and page | Limitation stated (shortened) | Scope of the evidence |
|---|---|---|
| R005 HITS, p.10 | Limited dataset; projects with over 30 complex methods dropped for budget | Selection changes which difficult inputs are represented. |
| R009 TestGenEval, p.9 | Possible overfitting to SWE-Bench repositories | Python repository files, not small programs. |
| R010 ChatGPT initial investigation, p.9 | Sampling bias in programs and tools | 33 Java programs only. |
| R014 Panta, p.10 | Defects4J contamination possible | The closest paper evaluates on a public benchmark. |
| R019 TestBench, p.14 | Data-leakage risk; a newer dataset added | 108 Java classes from 9 GitHub projects. |
| R021 TestCTRL, p.24 | Dataset bias: data from public Java projects | Training-time use of public projects. |
| R042 Newer LLM versions, p.10 | Choice of tools, dependence on LLMs, possible leakage | 6 Java projects, 393 classes. |

Seven examples support a **bounded replication on a new kind of data**: small programs from competitive-programming problems with one fixed reference solution each. CodeNet is also public, so it is not contamination-free; the gap is "not yet evaluated on this kind of data", not "cleaner data". Record problem ID, submission ID, source hash, adapter and exclusions.

#### GAP-T. Dependence on model choice

| Study and page | Limitation stated (shortened) | Implication |
|---|---|---|
| R005 HITS, p.10 | Only gpt-3.5-turbo used | The slicing result cannot predict another model's response to feedback. |
| R014 Panta, p.10 | Depends on the LLM used | Four LLMs, but the component comparison uses one main model. |
| R027 MutGen, p.11 | LLM settings (temperature, top-p, length) may change outcomes | One model, one setting. |
| R042 Newer LLM versions, p.10 | Dependence on the underlying LLMs | Tools compared across three LLMs without a feedback arm. |
| R045 PALM, p.10 | Single LLM (GPT-4o mini) only | Rust, but the same limit. |

Claude appears in six papers (R014, R033, R037, R040, R063, S07), and only R014 combines it with a feedback loop. The proposed extension estimates, for each fixed model version, the gain over that model's own single-shot prompt, and compares the two gains. A model that starts near full coverage has few branches left to gain, so report baseline coverage with every gain.

### 2.3 Counterevidence and limits of inference

**GAP-C is an inference from study designs.** A baseline called "single prompting" (R011), "ablation of the same LLM" (R014, Table 3) or "GEN_vanilla" (R027) does not prove one request. In R011 and R014 the full system also adds repair or path analysis, so the observed gain mixes extra requests with information. No paper in the table separates the two for ChatGPT and Claude.

**The closest papers weaken the claim of novelty.** TestART (R011) already reports about +19% branch coverage over ChatGPT-3.5 single prompting on Java with coverage-guided feedback. Whether its feedback lists uncovered branches at the level the RQ proposes must be settled from the PDF before gap I is written. The same applies to YATE and NEUROTESTGEN, which are outside the set only because of IC-T.

**GAP-M limits the claim.** R014 (p.10), R028 (p.19), R060 (p.4) and R064 (p.14–15) state that coverage does not guarantee test effectiveness or that only branch or line coverage was measured. A claim about detecting real defects would need independently verified faults; the registered RQ measures branch coverage only, so this is a threat to validity, not a gap.

### 2.4 Estimates and interpretation

Proposed for review before the pilot; it keeps the registered RQ unchanged.

1. **Eligible problem.** Fix one accepted Java submission per problem; check for duplicate problems before sampling; fix the Java version and harness; score only the reference classes; coverage = 100 × covered / (covered + missed) branches from JaCoCo; a zero denominator gives undefined coverage and the problem is replaced by a rule fixed before generation, with every replacement logged.
2. **Fixed comparison.** S = one request. G = the same first request plus up to three follow-up requests (for a maximum of four) that return the source line and the JaCoCo covered and missed branch counts. Same source, output format, validation, per-call limits and fresh session for each arm. Log requests, tokens, runnable tests and time.
3. **Failures.** A run with no compiling test gets coverage 0 under the primary analysis; repeat the analysis on pairs with usable suites as a sensitivity check. Keep "missing measurement" (API outage, broken harness) separate from "measured zero".
4. **Estimate.** For each problem and model average the three repetitions per arm and compute d = mean(G) − mean(S) in percentage points. The primary estimate is the mean of d with equal weight per problem; report median, interquartile range, wins, ties, losses, a 95% bootstrap interval resampling problem IDs, the paired Wilcoxon signed-rank test per model (α = 0.025 for two models) and a paired effect size.
5. **Compare models.** Estimate d(ChatGPT) − d(Claude) on the same problems with a paired interval; one significant and one inconclusive result do not show a difference between models.

**Power.** With 100 paired problems, two tests at α = 0.025 (two-sided) and power 0.8, the study detects a standardised paired effect of about 0.31 (Wilcoxon, with the 0.955 efficiency correction); an effect of 0.30 would need 111 problems and 0.25 would need 159. The standard deviation of d is unknown, so the smallest useful gain in percentage points must be fixed from the pilot, before the main run.

**Interpretation safeguard.** Within G, tests are kept across rounds, so coverage rises as the suite grows; compare G with the separately started S runs, not the last round with the first round of G. A problem with two branches changes by 50 points when one branch is covered; equal problem weighting estimates the gain for the average task, and the branch-count distribution is reported next to it.

**Optional arm (needs PL and lecturer approval).** Blind iteration B with the same rounds, tokens and validation as G but no coverage data, to separate the value of the branch information (G − B) from the value of extra requests (G − S).

## 3. Final feasibility review (Step 3 — individual assessment for the group)

Gates A and B of the screenshots are applied to the RQ and the three gaps of `rq-validation.md`. ✓ safe; △ needs handling; ✗ cannot be done. Cells marked [team] depend on facts about the group that are not in the files.

| Gap + RQ | Gate A: worthwhile and testable | Gate B: feasible with the resources | Decision |
|---|---|---|---|
| GAP-D + registered RQ (contextual replication) | ✓ paired branch-coverage difference per model; useful even if null | △ exact CodeNet subset, API budget, harness and pilot not yet checked | Preferred, conditional |
| GAP-T + model-specific gains | ✓ separate gains for two fixed versions | △ API access to both models and version pinning not shown; same study as the registered RQ | Fold into the registered design |
| GAP-C + matched-budget blind arm | ✓ separates extra requests from information | △ adds up to 1,800 calls and design scope | Optional, after pilot and approval |
| GAP-M + mutation / fault detection | △ complementary but changes O | ✗ no real-fault oracle or budget | Do not expand the primary scope |

**Panel A — can the RQ be tested?** Metric (O) ✓ JaCoCo branch coverage, used by the Java papers read. Comparison (C) ✓ same model, same problem, one request. H0/H1 ✓ per model, paired by problem; H0: median difference = 0, H1: > 0; Wilcoxon signed-rank. Threshold or effect size △ unknown in advance; on small programs the plain LLM is already near the ceiling (R027: 92.8% / 92.7%, Table I, p.9), so the gain may be a few points. Sample size N △ N = 100 detects an effect of about 0.31 only (see §2.4). Count: 0 ✗, 2 △.

**Panel B — are there enough resources?**

| Item | Status | Evidence / action before lock |
|---|---|---|
| Dataset | △ | CodeNet is public; choose 100 Java problems and one accepted solution each, make them compile, set a rule for programs that read standard input. [team] to confirm the selection rule and the Java version. |
| API / tool | △ | JUnit 5, Maven and JaCoCo are free. Workload is 100 problems × 2 models × 3 runs × (1 + up to 3 calls) = **2,400 generation calls** before retries, about 3.6M input and 1.2M output tokens per model if a call uses 3k input and 1k output tokens (assumption, to measure in the pilot). A small model tier costs a few dollars; flagship models are likely above the "≤ $5" level and would become ✗. [team] to check today's prices and free credits. |
| Computation | ✓ | A laptop is enough: JaCoCo on 100 small programs, no GPU. |
| Ground truth | ✓ | JaCoCo gives branch coverage automatically. |
| Control | ✓ | The control is the same model with one request; no human-written tests. |
| Code base | △ | No repository found for Panta (R014); TestART and LLM-Plain (R042) have code for other settings. The group writes its own loop: run the tests, read the JaCoCo XML (covered and missed branch counts per line), re-prompt. JaCoCo does not say which outcome of a condition was missed, so feed back line and counts and do not invent branch identities. |
| Skills | △ [team] | Maven, JUnit 5, JaCoCo and API scripting. |
| Time | △ [team] | Not in the files; the pilot takes about 1–2 days. |

Count B so far: 0 ✗, 3 △ (dataset, API cost, code base), up to 5 △ once skills and time are filled. By the rule of the screenshots (3 or more △ → high risk), the proposal needs a written handling plan.

**Pilot (before the lock).** Run 5–10 problems × 2 models × both arms (up to 120–240 calls). Take from it: the standard deviation of d, to set the threshold in percentage points; the real token count and cost; the number of programs that do not compile or run; the JaCoCo denominator. Downscope options if it fails: a smaller model tier, fewer repetitions (3 → 1), fewer follow-up rounds, or choosing problems with more branches. No pilot has been run; no execution or API access is claimed by this review.

## 4. Submission status / inputs to group RQ validation

- Prepared: individual comparison table, counterevidence, gap types with supporting limitations, feasibility review, entry-gate check.
- Provisional novelty: Replication at the broad PICO level (R011, R014); contextual extension with the exact scope of §1.5. Strongest gap: GAP-D. GAP-T gives separate model gains. GAP-C (weak) motivates the optional arm. GAP-M is a threat to validity.
- To do before the group meeting: copy verbatim quotes and sections; fix P4 and the five P5 cells; re-read TestART and Panta for the feedback content and the baseline; read the 13 snowballing PDFs; correct the 15 `near_rq` differences in `v2_screening` and `evidence-table.md` together.
- The PL must merge the members' papers by DOI, resolve the 4/4 question with the lecturer, and write `team-synthesis/rq-validation.md` only after the group discussion. Conclusions apply to the reviewed sources only, not to "nobody has done this". No RQ lock, pilot, group sign-off or experiment result is claimed.
