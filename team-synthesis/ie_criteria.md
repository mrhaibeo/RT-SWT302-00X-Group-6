# Final Inclusion and Exclusion Criteria (IC/EC) — SP27-W5-05

**Status:** Proposed consolidated version for confirmation by the team and PL. Do not retroactively change locked criteria. If any revisions are made, record the version, date, reason, and team decision in `search-log.md`, then consistently reassess all affected records.

## 1. Research Question (RQ)

**EN:** On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

| PICO | RQ Description |
|---|---|
| P — Population | JUnit 5 unit test generation for 100 Java problems from IBM CodeNet. |
| I — Intervention | ChatGPT and Claude using prompts supplemented with feedback on uncovered branches from JaCoCo. |
| C — Comparison | Single-shot prompt without feedback. |
| O — Outcome | Branch coverage of unit tests, measured using JaCoCo. |

## 2. Fixed Course IC/EC (Do Not Modify)

| Code | Description |
|---|---|
| IC-L | The paper is written in English. |
| IC-T | The paper is published in a conference or journal (not a blog, thesis, or unpublished preprint). |
| IC-E | At least one numerical result is reported in a table or figure. |
| EC-D | The paper is a duplicate of an existing record. |
| EC-A | The full text cannot be obtained after exhausting the retrieval methods specified in Step 5 (record the attempted methods in `search-log.md`). |
| EC-S | The paper is fewer than four pages long (e.g., an abstract or poster). |
| EC-N | The paper contains no experimental evaluation (e.g., a vision paper or tutorial). |

**Application guidelines:** A peer-reviewed Journal Early Access article with evidence of official publication may satisfy IC-T. A DOI or an arXiv version alone is insufficient to establish IC-T. A paper that is exactly four pages long does not meet EC-S. IC-E does not require branch coverage results specifically; however, the numerical values must represent experimental results reported in a table or figure, rather than merely sample sizes or configuration parameters.

## 3. RQ-Based IC/EC (FINAL)

| Code | Description | Rationale |
|---|---|---|
| IC-Y | Published in 2020 or later. This cutoff is selected because GPT-3 was introduced in 2020, marking a relevant milestone for the scope of modern LLMs. | Technological milestone for I |
| IC-P | The study investigates automated generation of unit tests or unit-level test cases from program source code (functions, methods, classes, or small programs), including generation of new tests, test prefixes, assertions, or improvement of newly generated tests within the same workflow. Java/JUnit and IBM CodeNet or other Java datasets are preferred. Other programming languages are accepted if the task still involves unit test generation from source code. | PICO.P |
| IC-I | The study uses an LLM (ChatGPT/GPT, Claude, Gemini, Llama, DeepSeek, CodeLlama, StarCoder, or equivalent models, including fine-tuned LLMs) as a core component that directly generates or improves newly generated tests, test prefixes, or assertions. Single-shot prompting, iterative prompting, coverage-guided feedback, feedback from compilation errors or execution results, and equivalent LLM-based approaches are accepted. The study is not required to use both ChatGPT and Claude, JaCoCo, or JUnit 5. | PICO.I; retains baselines for C |
| EC-O | The task falls outside the scope of unit test generation from source code, as specified in the EC-O categories below. | PICO.P scope boundary |

### EC-O Categories

1. Fuzzing or input-only generation for symbolic or concolic execution, without a relevant investigation of unit test code generation.
2. Debugging, bug detection/localization, or automated program repair: the objective is to identify or fix defects in source code rather than generate unit tests.
3. Test maintenance, test update, or test evolution: the study only modifies or updates existing tests when the source code changes, without investigating new test generation.
4. Integration testing, system testing, GUI testing, end-to-end testing, web/mobile UI testing, or conversational testing without an investigation of unit test generation.
5. Functional source code generation, code completion, type inference, and other code generation tasks unrelated to test generation.

If a study combines multiple tasks but contains an independent unit test generation component that satisfies IC-P and IC-I, do not exclude it solely because it also includes out-of-scope tasks. Examine the experimental evidence for the relevant component.

## 4. Consistent Screening Boundaries

| Scenario | Decision Under the Corresponding Criteria |
|---|---|
| Java/JUnit test generation using ChatGPT or Claude | Satisfies IC-P and IC-I if the LLM directly generates tests. |
| Unit test generation for Python/JS/C/Rust using an LLM | Satisfies IC-P and IC-I if the task and the role of the LLM meet the criteria; provides supporting evidence rather than direct results on Java. |
| Use of a dataset other than IBM CodeNet or a different version of JUnit | Do not exclude based on a different dataset or framework. |
| The LLM generates only assertions or test prefixes | Satisfies IC-P; assess IC-I and the remaining criteria. |
| The LLM generates tests and then fixes compilation or runtime errors, or adds tests to improve coverage within the same workflow | Satisfies IC-P; satisfies IC-I if the LLM is a core component. |
| Single-shot prompting without feedback | May satisfy IC-I; useful as a baseline. |
| A traditional tool generates tests while the LLM only provides assistance and does not directly generate tests | Fails IC-I; if the role is unclear, use IC-I?. |
| LLM-based fuzzing that measures branch coverage but does not generate unit test code | EC-O |
| Only modifying existing tests when source code changes | EC-O |
| Only line coverage or pass rate is reported in a table or figure | Satisfies IC-E; does not substitute for branch coverage. |
| Published only as a preprint and confirmed not to have been published in a conference or journal | Fails IC-T. |
| Publication venue, language, task, or model is unclear | Mark as UNSURE using the unverified criterion code, provided no criterion has clearly failed. |

The decisions in this table assess only the criteria specified in each row; they do not imply a final INCLUDE decision.

## 5. Screening Procedure

### Deduplication

Apply EC-D before Round 1. Retain one representative record for the same study (preferably the officially published version) and record the links to its duplicates. Do not count EC-D again among the exclusions in Round 1 or Round 2.

### Round 1 — Title + Abstract + Metadata

Order: **IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I**.

- Record `v1_decision` and `v1_reason` in the screening records. Retain the decisions for both included and excluded papers for PRISMA reconciliation.
- Assess EC-O before IC-P to assign the correct code to confirmed out-of-scope tasks.
- Do not exclude papers based on IC-E, EC-S, or EC-N before reviewing the full text.
- INCLUDE and UNSURE records proceed to Round 2; EXCLUDE records do not proceed further in screening.

### Round 2 — Full-text

Order: **IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I → IC-E → EC-S → EC-N**.

- Reassess all Round 1 criteria and evaluate the remaining criteria using the full text.
- Apply EC-A only after exhausting the full-text retrieval methods specified in Step 5 and documenting the attempts in the log. Do not make assumptions about criteria that could not be assessed.
- Record `v2_decision`, `v2_reason`, evidence (page/section/table/figure), and `near_rq` if the decision is INCLUDE.
- `03_final_included.csv` contains all records that entered Round 2 (Round-1 INCLUDE + UNSURE), including those later excluded or still uncertain. The final included set is the rows with `v2_decision = INCLUDE`.
- For UNSURE records, obtain additional evidence and consult the PL before finalizing the decision. Do not automatically change UNSURE to EXCLUDE.

## 6. Decision Recording Rules

| Decision | Conditions | Reason |
|---|---|---|
| INCLUDE | Round 1: satisfies all criteria applicable to this round. Round 2: satisfies all inclusion criteria, meets no exclusion criteria, and has been verified through full-text review. | Leave blank. |
| EXCLUDE | Clear evidence confirms that the paper fails an inclusion criterion or meets an exclusion criterion. | Record exactly one primary code: the first confirmed failing or applicable exclusion criterion in the specified order. |
| UNSURE | Insufficient information is available, and no failing criterion has been confirmed. | Record the unverified criterion code followed by a question mark, e.g., IC-I?. Provide the detailed explanation in notes. |

Record secondary reasons in notes without counting them again in PRISMA. The total count across primary exclusion codes must equal the corresponding number of EXCLUDE records in each round.

## 7. Assessment of Relevance to the RQ — `near_rq`

Complete this field only for papers with an INCLUDE decision in Round 2. Record the verified PICO elements, for example, `P I O`. Do not use `near_rq` as an additional exclusion criterion.

| Symbol | Conditions for Recording |
|---|---|
| P | Experimental evaluation of unit test generation in Java; specify the dataset and framework in notes. |
| I | LLM-based unit test generation with a coverage feedback loop; specify whether the feedback identifies uncovered branches. |
| C | Comparison against a single-shot prompt without feedback; specify the baseline configuration. |
| O | Reported branch coverage results for the generated unit tests. |

Record related but non-equivalent evidence separately in notes (e.g., programming languages other than Java, compilation or execution feedback without coverage feedback, line coverage, and statement coverage). Do not mark the corresponding P/I/O elements solely on the basis of proxy evidence.

### Evidence Classification (in Notes or the Evidence Table)

- **Direct:** Covers all four PICO elements (P, I, C, and O), with comparative branch coverage results on Java. If the study does not use the exact IBM CodeNet dataset, ChatGPT/Claude, JUnit 5, or JaCoCo, document the differences. Do not extrapolate the findings as results for the team's 100 problems.
- **Partial:** Provides direct evidence for at least one PICO element (P/I/C/O), but does not cover all four.
- **Supporting:** Satisfies the IC/EC but primarily provides methods or indirect results, such as unit test generation for a different programming language with only line coverage measurements.

## 8. Criteria Locking Principles

- All team members must use the same IC/EC version. Do not change the criteria based on the number of selected papers or desired outcomes.
- If the previous version has already been locked, this consolidated version may be used only after the PL and the team agree on the revision procedure. Record the date, reason, and details of the changes in `search-log.md` and reassess all affected records.
- Finalize an INCLUDE decision only after verifying all criteria. Do not set a predetermined number of papers to include.
- Numerical results from other studies are not experimental results of the team's RQ. Answering the RQ requires a controlled experiment on 100 Java problems from IBM CodeNet, following the registered research design.
