# rq-validation.md – personal part (draft), Semantic Scholar, SP27-W5-05

**RQ:** On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

**Status:** Draft made on 2026-12-15 from `evidence-table.md` (64 papers: 51 read in full text, 13 snowballing papers from screening notes only). The verbatim quote and section/page of each limitation (step 2.1) must be copied from the PDFs by a team member; the PDFs were not available for this draft.

## 1. Step 1 – gate check of the evidence table

| Gate | Pass when | Result | Status |
|---|---|---|---|
| P1 | ≥ 12 papers included | 64 included (51 read in full text) | **Pass** |
| P2 | Tool/LLM column: ≥ 90% of rows have data | 64 / 64 = 100% | **Pass** |
| P3 | Results column: ≥ 50% of rows have a number | 50 / 64 = 78% (main part 42 / 51 = 82%) | **Pass** |
| P4 | Limitations column: ≥ 50% of rows have data | 25 / 64 = 39% (main part 25 / 51 = 49%); 26 main-part rows say "not stated in the text read" and 13 snowballing rows are not extracted | **Fail** |
| P5 | Metric column names the specific metric | 60 / 64 rows have a metric; R020, R048, R049, R067 and S06 list "accuracy" and must say what it measures | **Pass, with 5 cells to fix** |

P4 → what to do: re-read Threats to Validity and Future Work of the 26 main-part papers, and read the 13 snowballing PDFs (`fulltext_snowball.zip`). The gate passes at 32 / 64 rows (50%), so 7 more rows with limitation data are needed.

## 2. Step 2.1 – each paper against the RQ (P / I / C / O)

P = Java unit tests; I = LLM with a coverage-feedback loop; C = comparison with the same approach without feedback (single pass); O = branch coverage reported. Letters come from the `Near RQ` column of `evidence-table.md` (touches the element, not an exact match). The limitation is the shortened cell of the evidence table, with its page; the verbatim quote and section are still to be copied.

| ID | Paper | P | I | C | O | Match | Specific limitation (evidence table) | Verbatim quote, section/page | Reliability |
|---|---|---|---|---|---|---|---|---|---|
| R002 | An Empirical Evaluation of Using Large Language Models for Automate… (2023) | – | – | – | ✓ | 1/4 | Internal: example snippets are matched to functions by name only; External: 25 npm packages (p.15–16) | [copy from PDF] | High (4/4) |
| R004 | Effective Test Generation Using Pre-trained Large Language Models a… (2023) | – | – | – | – | 0/4 | not stated in the text read | [copy from PDF] | High (4/4) |
| R005 | HITS: High-coverage LLM-based Unit Test Generation via Method Slicing (2024) | ✓ | – | – | ✓ | 2/4 | Limited dataset (projects with over 30 complex methods dropped for budget) and only gpt-3.5-turbo used (p.10) | [copy from PDF] | High (3/4) |
| R006 | ChatGPT vs SBST: A Comparative Assessment of Unit Test Suite Genera… (2023) | ✓ | – | – | – | 1/4 | Only the queries made manually; ChatGPT is closed and keeps changing (p.9) | [copy from PDF] | High (3/4) |
| R007 | Using Large Language Models to Generate JUnit Tests: An Empirical S… (2023) | ✓ | – | – | ✓ | 2/4 | Internal validity: canonical Java solutions for HumanEval were written by the authors and vetted with a test set (p.8) | [copy from PDF] | High (3/4) |
| R008 | TESTEVAL: Benchmarking Large Language Models for Test Case Generation (2024) | – | – | – | ✓ | 1/4 | Limited to Python (p.9) | [copy from PDF] | High (4/4) |
| R009 | TestGenEval: A Real World Unit Test Generation and Test Completion… (2024) | – | – | – | – | 0/4 | Possible overfitting to SWE-Bench repositories; more limits in Appendix H (p.9) | [copy from PDF] | High (4/4) |
| R010 | An initial investigation of ChatGPT unit test generation capability (2023) | ✓ | – | – | – | 1/4 | Sampling bias in programs and tools; mitigated by reusing programs from earlier studies (p.9) | [copy from PDF] | High (4/4) |
| R011 | TestART: Improving LLM-based Unit Testing via Co-evolution of Autom… (2024) | ✓ | ✓ | ✓ | ✓ | 4/4 | Baselines for comparison: four kinds of solutions chosen as state of the art (p.20) | [copy from PDF] | High (3/4) |
| R012 | Test Intention Guided LLM-Based Unit Test Generation (2025) | ✓ | – | – | ✓ | 2/4 | not stated in the text read | [copy from PDF] | Low (1/4) |
| R013 | ASTER: Natural and Multi-Language Unit Test Generation with LLMs (2024) | ✓ | ✓ | – | ✓ | 3/4 | not stated in the text read | [copy from PDF] | High (3/4) |
| R014 | LLM Test Generation via Iterative Hybrid Program Analysis (2025) | ✓ | ✓ | ✓ | ✓ | 4/4 | Depends on the LLM used; coverage does not guarantee test effectiveness; Defects4J contamination possible (p.10) | [copy from PDF] | High (4/4) |
| R016 | Rug: Turbo Llm for Rust Unit Test Generation (2025) | – | – | – | – | 0/4 | not stated in the text read | [copy from PDF] | Medium (2/4) |
| R017 | Retrieval-Augmented Test Generation: How Far Are We? (2024) | – | – | – | – | 0/4 | Internal validity: LLM non-determinism, temperature set to 0 (p.11) | [copy from PDF] | High (4/4) |
| R018 | UniTSyn: A Large-Scale Dataset Capable of Enhancing the Prowess of… (2024) | – | – | – | – | 0/4 | Manual hooks needed for some languages (C++, JavaScript) (p.8) | [copy from PDF] | High (3/4) |
| R019 | TestBench: Evaluating Class-Level Test Case Generation Capability o… (2024) | ✓ | – | – | – | 1/4 | Data leakage risk; an additional newer dataset was built to mitigate (p.14) | [copy from PDF] | High (3/4) |
| R020 | Benchmarking LLMs for Unit Test Generation from Real-World Functions (2025) | – | – | – | ✓ | 1/4 | Internal validity: non-determinism of LLM output (p.22) | [copy from PDF] | High (3/4) |
| R021 | Automated Unit Test Generation via Chain-of-Thought Prompt and Rein… (2026) | ✓ | – | – | ✓ | 2/4 | Dataset bias: CoT and reward data from public Java projects (p.24) | [copy from PDF] | High (3/4) |
| R022 | Optimizing Search-Based Unit Test Generation with Large Language Mo… (2024) | – | – | – | ✓ | 1/4 | Prompts for the LLM are basic; more advanced prompting may do better (p.8) | [copy from PDF] | High (3/4) |
| R024 | Hallucination to Consensus: Multi-Agent LLMs for End-to-End JUnit T… (2025) | ✓ | ✓ | – | ✓ | 3/4 | not stated in the text read | [copy from PDF] | High (3/4) |
| R027 | Mutation-Guided Unit Test Generation With a Large Language Model (2025) | ✓ | – | ✓ | ✓ | 3/4 | LLM settings (temperature, top-p, max length) may change outcomes (p.11) | [copy from PDF] | High (4/4) |
| R028 | Test vs Mutant: Adversarial LLM Agents for Robust Unit Test Generation (2026) | ✓ | ✓ | – | ✓ | 3/4 | Construct validity: coverage and fault-detection metrics; other categories discussed (p.19) | [copy from PDF] | High (3/4) |
| R030 | STRUT: Structured Seed Case Guided Unit Test Generation for C Progr… (2025) | – | ✓ | ✓ | ✓ | 3/4 | Complex C programs (multi-threading, external dependencies, state) may limit results (p.19) | [copy from PDF] | High (3/4) |
| R031 | Clarifying Semantics of In-Context Examples for Unit Test Generation (2025) | ✓ | – | – | – | 1/4 | not stated in the text read | [copy from PDF] | High (4/4) |
| R033 | Large Language Models for C Test Case Generation: A Comparative Ana… (2025) | – | – | – | – | 0/4 | not stated in the text read | [copy from PDF] | Low (1/4) |
| R034 | Less Is More: On the Importance of Data Quality for Unit Test Gener… (2025) | ✓ | – | – | ✓ | 2/4 | not stated in the text read | [copy from PDF] | High (3/4) |
| R037 | Evaluating the Effectiveness of Large Language Models in Automated… (2025) | – | – | – | – | 0/4 | not stated in the text read | [copy from PDF] | Medium (2/4) |
| R038 | Reference-Based Retrieval-Augmented Unit Test Generation (2025) | ✓ | – | – | – | 1/4 | not stated in the text read | [copy from PDF] | High (3/4) |
| R040 | AI-Powered Unit Test Generation via Multi-LLM Chaining: A Case Stud… (2025) | ✓ | – | – | ✓ | 2/4 | Output varies between runs even at low temperature (p.11) | [copy from PDF] | High (3/4) |
| R042 | How well LLM-based test generation techniques perform with newer LL… (2026) | ✓ | ✓ | – | ✓ | 3/4 | Choice of compared tools; dependence on the underlying LLMs; possible data leakage (p.10) | [copy from PDF] | High (4/4) |
| R043 | AI-Driven Testing: Unleashing Autonomous Systems for Superior Softw… (2024) | – | – | – | – | 0/4 | not stated in the text read | [copy from PDF] | Medium (2/4) |
| R044 | CubeTesterAI: Automated JUnit Test Generation Using the LLaMA Model (2025) | ✓ | – | – | ✓ | 2/4 | not stated in the text read | [copy from PDF] | High (3/4) |
| R045 | PALM: Synergizing Program Analysis and LLMs to Enhance Rust Unit Te… (2025) | – | – | – | ✓ | 1/4 | Single LLM (GPT-4o mini) only (p.10) | [copy from PDF] | High (3/4) |
| R046 | Fine-grained Testing for Autonomous Driving Software: a Study on Au… (2025) | – | – | – | – | 0/4 | not stated in the text read | [copy from PDF] | High (3/4) |
| R047 | Leveraging GPT-4 for Vulnerability-Witnessing Unit Test Generation (2025) | ✓ | – | – | – | 1/4 | not stated in the text read | [copy from PDF] | Low (1/4) |
| R048 | Reflective Unit Test Generation for Precise Type Error Detection wi… (2025) | – | – | – | – | 0/4 | not stated in the text read | [copy from PDF] | High (4/4) |
| R049 | A Cascaded Pipeline for Self-Directed, Model-Agnostic Unit Test Gen… (2025) | ✓ | – | – | ✓ | 2/4 | Results may not carry over to other languages (p.11) | [copy from PDF] | High (4/4) |
| R050 | IntelliUnitGen: A Unit Test Case Generation Framework Based on the… (2025) | ✓ | – | – | ✓ | 2/4 | Static-analysis information is extracted incompletely (p.20) | [copy from PDF] | High (3/4) |
| R052 | Generate High-Coverage Unit Test Data Using the LLM Tool (2024) | – | ✓ | – | – | 1/4 | not stated in the text read | [copy from PDF] | Low (0/4) |
| R053 | UnitTenX: Generating Tests for Legacy Packages with AI Agents Power… (2025) | – | – | – | – | 0/4 | not stated in the text read | [copy from PDF] | Low (1/4) |
| R056 | UAgent: Adversarial Co-evolution for Targeted Bug Revelation in Uni… (2025) | – | – | – | – | 0/4 | not stated in the text read | [copy from PDF] | High (3/4) |
| R059 | Software Unit Test Automation with LLM-Based Generative AI: Evaluat… (2025) | – | – | – | – | 0/4 | not stated in the text read | [copy from PDF] | Low (1/4) |
| R060 | Unit Test Generation Multi-Agent AI System for Enhancing Software D… (2024) | – | – | – | ✓ | 1/4 | Limited by the underlying model; focused on branch coverage only (p.4) | [copy from PDF] | High (3/4) |
| R061 | DiffuTester: Accelerating Unit Test Generation for Diffusion LLMs v… (2025) | ✓ | – | – | ✓ | 2/4 | not stated in the text read | [copy from PDF] | High (3/4) |
| R063 | A Logic-Guided and Explainable Approach to LLM-Based Unit Test Gene… (2026) | ✓ | – | – | ✓ | 2/4 | not stated in the text read | [copy from PDF] | High (3/4) |
| R064 | Boosting Test Generation in Industrial Codebases: A Comparative Stu… (2026) | – | ✓ | ✓ | – | 2/4 | Line coverage does not guarantee effectiveness; fine-tuning may need repeating per project (p.14–15) | [copy from PDF] | High (4/4) |
| R065 | PR-Aware Automated Unit Test Generation: Challenges and Opportunities (2026) | ✓ | – | – | – | 1/4 | not stated in the text read | [copy from PDF] | High (4/4) |
| R066 | Synthesizing File-Level Data for Unit Test Generation with Chain-of… (2026) | – | – | – | ✓ | 1/4 | not stated in the text read | [copy from PDF] | High (3/4) |
| R067 | What Inputs Drive Effective Large Language Model-Based Unit Test Ge… (2026) | – | – | – | – | 0/4 | not stated in the text read | [copy from PDF] | High (4/4) |
| R068 | JSTestCraft: Addressing Context Deficits in JavaScript Unit Test Ge… (2026) | – | ✓ | – | ✓ | 2/4 | not stated in the text read | [copy from PDF] | High (3/4) |
| R069 | LLM Driven Unit Test Case Generation Using Agentic AI (2025) | – | ✓ | – | ✓ | 2/4 | not stated in the text read | [copy from PDF] | High (3/4) |
| S01 | Automated Unit Test Improvement using Large Language Models at Meta (2024) | – | – | – | – | 0/4 | not extracted (snowballing PDF not read) | [copy from PDF] | Not rated |
| S02 | ChatUniTest: A Framework for LLM-Based Test Generation (2023) | ✓ | – | – | – | 1/4 | not extracted (snowballing PDF not read) | [copy from PDF] | Not rated |
| S03 | Code-Aware Prompting: A Study of Coverage-Guided Test Generation in… (2024) | – | – | ✓ | ✓ | 2/4 | not extracted (snowballing PDF not read) | [copy from PDF] | Not rated |
| S04 | CAT-LM: Training Language Models on Aligned Code and Tests (2023) | ✓ | – | – | – | 1/4 | not extracted (snowballing PDF not read) | [copy from PDF] | Not rated |
| S05 | On the Evaluation of Large Language Models in Unit Test Generation (2024) | ✓ | – | – | ✓ | 2/4 | not extracted (snowballing PDF not read) | [copy from PDF] | Not rated |
| S06 | Reconstructing Objects for Software Testing (2026) | – | – | – | – | 0/4 | not extracted (snowballing PDF not read) | [copy from PDF] | Not rated |
| S07 | Can Coding Agents Write and Transpile Unit Tests (2026) | – | – | – | – | 0/4 | not extracted (snowballing PDF not read) | [copy from PDF] | Not rated |
| S08 | STARS: Static Analysis-Guided Assertion Synthesis using Large Langu… (2026) | ✓ | – | – | – | 1/4 | not extracted (snowballing PDF not read) | [copy from PDF] | Not rated |
| S09 | ConUT: Condition-Aware Test Generation for Complex Java Code (2026) | ✓ | – | – | ✓ | 2/4 | not extracted (snowballing PDF not read) | [copy from PDF] | Not rated |
| S10 | From Greedy Steps to Global Optimization: Learning Sequential Test… (2026) | – | ✓ | ✓ | ✓ | 3/4 | not extracted (snowballing PDF not read) | [copy from PDF] | Not rated |
| S11 | TestTailor: Generating High-Coverage Tests via Path-Proximal Tests… (2026) | – | ✓ | – | ✓ | 2/4 | not extracted (snowballing PDF not read) | [copy from PDF] | Not rated |
| S12 | TAM-Eval: Evaluating LLMs for Automated Unit Test Maintenance (2026) | ✓ | – | – | – | 1/4 | not extracted (snowballing PDF not read) | [copy from PDF] | Not rated |
| S13 | Navigating the Labyrinth: Path-Sensitive Unit Test Generation with… (2025) | ✓ | – | – | ✓ | 2/4 | not extracted (snowballing PDF not read) | [copy from PDF] | Not rated |

Papers with limitation data: 25 of 64 (main part 25 of 51).

## 3. Step 2.2 – result: how many papers match the RQ

| Match | Papers |
|---|---|
| 4/4 | R011, R014 (R011 TestART, R014 Panta) |
| 3/4 | R013, R024, R027, R028, R030, R042, S10 |

Reading by the lecturer's table: some papers reach 4/4 touching, so the RQ is **not clearly new**; the case "a paper matches all 4 elements" means the same four elements have been done, so the group must tell the PL and the lecturer now and, if the RQ is kept, treat it as a replication or change I or C. Whether R011 and R014 really match all four elements (and not only touch them) is a team decision. What is different from the RQ in each:

| | TestART (R011) | Panta (R014) |
|---|---|---|
| P – language, framework | Java, Defects4J-style sub-projects; JUnit 4 + OpenClover | Java, 14 Defects4J v2.0.1 projects; JUnit 4 |
| I – feedback | coverage-guided feedback loop with repair | static CFG path analysis + dynamic coverage feedback, repair up to 3 attempts |
| C – baseline | ChatGPT-3.5 single prompting | ablation baseline of the same LLM, no analysis, no feedback (Table 3) |
| O – metric | branch and line coverage | branch and line coverage (JaCoCo) |
| LLMs | ChatGPT-3.5 | Llama 3.3 70B main; Mistral Large 2, GPT-4o Mini, Claude 3.5 Haiku |
| Dataset | Defects4J-style projects, not 100 CodeNet problems | Defects4J, not 100 CodeNet problems |

**Check before the table is used as a gap:** the `Research gap` of `evidence-table.md` says that no Java paper states that its prompt lists uncovered branches. The text of TestART found on arXiv (2408.03095) says its feedback module "extracts all uncovered branch content" and puts it into a coverage report for the next round (OpenClover). The row R011 and the gap statement must be re-read against the PDF (`2408.03095v6.pdf`) before the gap on element I is written.

## 4. Step 2.4 – strongest recent papers on the same topic (search of 2026-12-15)

Queries are also written in `search-log.md` (section 10). Window: December 2025 – December 2026, Semantic Scholar was not used for this step (web search).

| Paper | Date | Why it is close | Why it is not the RQ | Added to the comparison |
|---|---|---|---|---|
| FeedbackLLM: Metadata driven Multi-Agentic Language Agnostic Test Case Generator with Evolving prompt and Coverage Feedback (arXiv 2605.01264v1) | May 2026 | Branch feedback agent turns unexecuted branches into constraints for the next prompt; compares with single-shot prompting | C and Python benchmarks, not Java; preprint (IC-T not met) | I ✓, O ✓, C ✓ by the abstract, P – (3/4, to confirm in the PDF) |
| NEUROTESTGEN (arXiv) | 2026 | Prompts built from uncovered elements identified by JaCoCo, Java, Defects4J | Already screened as IC-T in `Snowball_v2` | not added (already in the record set) |
| YATE (arXiv 2507.18316) | Jul 2025 | Re-prompts the LLM with uncovered branches; Java, 4 LLMs, 393 problems | Older than 12 months; already screened as IC-T | not added (already in the record set) |

No paper using IBM CodeNet **Java** problems for test generation was found. CodeNet appears as a source of problems in code-generation benchmarks (e.g. PROBE, Python), not for JUnit tests.

## 5. Limitations → gap candidates (for the group table)

GAP-T = tool/LLM not tried; GAP-M = metric not measured; GAP-D = dataset/domain missing; GAP-C = control not compared. Types are my reading of the shortened cells and must be confirmed against the quotes.

| Gap type | Papers naming it | Count (of 25 with data) | With Reliability High or Medium |
|---|---|---|---|
| GAP-T | R005, R014, R022, R027, R042, R045 | 6 | 6 |
| GAP-M | R014, R028, R060, R064 | 4 | 4 |
| GAP-D | R002, R005, R008, R009, R010, R014, R019, R021, R030, R042, R049 | 11 | 11 |
| GAP-C | R042 | 1 | 1 |

Papers from the same author group count as one; this has not been checked yet. The counts show how many papers mention a limitation, not that the gap is important. Candidate gaps close to this RQ: only one or two LLMs tried (R005, R045; Claude only in R014 on Java); no paper compares ChatGPT and Claude with and without branch feedback on the same Java problems (see the table in section 3).

## 6. Open items

- Copy the verbatim limitation quote and section/page for each paper (section 2).
- Fix the 5 metric cells (P5), and read the limitations of the 26 + 13 rows (P4).
- Re-read TestART (R011) for the level of its coverage feedback (section 3).
- Decide with the PL whether the RQ is kept as a replication or I/C is changed.
