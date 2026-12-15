# search-log.md – IEEE Xplore, SP27-W5-05

| Item | Value |
|---|---|
| Researcher | Phạm Duy Hải |
| Source | IEEE Xplore (ieeexplore.ieee.org), the source assigned to this member |
| RQ | On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback? |
| IC/EC | `ie_criteria_FINAL_EN.md` (FINAL), the same version for Round 1 and Round 2; no criterion was changed |
| Last updated | 2026-12-10 |

## 1. Search runs

Both runs were made in the same way: Advanced Search → Command Search, with the string pasted unchanged (no syntax change was needed); search field All Metadata (default); 3 blocks, P AND I AND O, with no C block; no year or document-type filter; results exported with Export → Search Results → CSV.

| Run | Date | String | Results on IEEE Xplore | Exported | Export file |
|---|---|---|---|---|---|
| 1 | 2026-12-07 | String A (from the RQ card) | 37 (Conferences 31, Journals 5, Early Access 1) | 37 | `export2026.12.07-03.23.14.csv` |
| 2 | 2026-12-07 | String B (used for the record set) | 129 (Conferences 111, Journals 15, Early Access 2, Magazines 1) | 129 | `export2026.12.07-04.21.58.csv` |

String A (verbatim):

```
("unit test generation" OR "JUnit" OR "test case generation" OR "IBM CodeNet") AND ("large language model" OR LLM OR ChatGPT OR Claude OR "prompt strategy" OR "coverage feedback") AND ("branch coverage" OR "line coverage" OR JaCoCo)
```

String B (verbatim; identical to the `query` column of every record):

```
("unit test generation" OR "unit test" OR "unit testing" OR "test generation" OR "test case generation" OR "JUnit") AND ("large language model" OR "large language models" OR LLM OR LLMs OR ChatGPT OR GPT-4 OR Claude OR "coverage feedback") AND ("branch coverage" OR "line coverage" OR "code coverage" OR "test coverage" OR JaCoCo)
```

Check: all 37 records of String A are among the 129 records of String B.

## 2. Changes to the search

| Date | Change | Reason |
|---|---|---|
| 2026-12-07 | String A → String B, keeping the 3 blocks. P: added "unit test", "unit testing", "test generation"; dropped "IBM CodeNet". I: added "large language models", LLMs, GPT-4; dropped "prompt strategy". O: added "code coverage", "test coverage". | String A returned 37 results, below the threshold of about 50 in Step 2, so the string was broadened with synonyms. String B returned 129 results, within "a few dozen to a few hundred", so it was kept as it is. The lecturer approved String B on 2026-12-07. No record was lost: all 37 records of String A are in String B. |

No other change was made: no year filter, no document-type filter, no extra source, and no change to IC/EC.

## 3. Record set and deduplication

- Record set: the 129 records of the String B export, numbered R001–R129. All of them come from the database search. For every record, `database` = IEEE Xplore, `query` = String B, `retrieved_date` = 2026-12-07, and `seed` is empty.
- Deduplication (EC-D): 129 records before, 129 after. Duplicates by DOI: 0. Duplicates by normalised title and year: 0. Conference and journal versions of the same study: none. The only pair with similar titles, R034 and R040, has different authors and venues. EC-D: 0 records.
- One-minute check (empty cells):

| Column | Empty in the export | Empty now | Note |
|---|---|---|---|
| doi | 2 | 0 | DOI added by hand from the ACM Digital Library page on 2026-12-07: R012 (HITS, ASE 2024) → 10.1145/3691620.3695501; R120 (Coverage-based Strategies for the Automated Synthesis of Test Scenarios for Conversational Agents, AST 2024) → 10.1145/3644032.3644456 |
| abstract | 0 | 0 | |
| year | 0 | 0 | 2022: 1, 2023: 1, 2024: 13, 2025: 68, 2026: 46 (all ≥ 2020) |

## 4. Round 1 – title + abstract + metadata (`02_after_screening_v1.xlsx`)

- Order: IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I.
- Records screened: 129.
- First pass: INCLUDE 39 | UNSURE 31 | EXCLUDE 59 (EC-O 47, IC-P 10, IC-I 2).
- UNSURE re-read: each of the 31 UNSURE records was read again (title + abstract) against the same IC/EC, with three possible outcomes:
  - clearly meets all six Round-1 criteria → INCLUDE, goes to Round 2: 5 – R010 (was IC-I?), R024 (IC-P?), R032 (IC-P?), R086 (EC-O?), R118 (IC-I?);
  - still unclear, and no criterion clearly fails → stays UNSURE, goes to Round 2 for the full text: 21;
  - clearly fails a criterion → EXCLUDE in Round 1: 5 – R058 IC-P, R061 IC-P, R092 EC-O, R100 IC-P, R107 IC-P.
- The 39 INCLUDE and 59 EXCLUDE records of the first pass did not change.
- Strict re-read (2026-12-10, lecturer's instruction that Round 1 must filter carefully): the titles and abstracts of all 65 records that had gone to Round 2 (44 INCLUDE + 21 UNSURE) were read again against the same IC/EC (no criterion changed). An abstract that names an out-of-scope test basis or task now counts as clear evidence; an abstract with mixed signals (for example, source code also named as an input) stays UNSURE. Result: 4 UNSURE records → EXCLUDE in Round 1:
  - R021 IC-P – the abstract goes "from requirements to automated test case generation" and names no source code or unit level (same rule as R056);
  - R072 IC-P – black-box test generation ("function-level black-box testing"), not from source code (same rule as R058);
  - R078 IC-P – "scenario-driven software testing" compared with manual black-box test design; no source code or unit level;
  - R082 EC-O (category 3) – "just-in-time test updates in response to production code changes"; only existing tests are repaired or enhanced.
  The other 40 INCLUDE abstracts (all 44 except the 4 without full text) and 17 UNSURE abstracts did not clearly fail a criterion, so they did not change. The 4 records without full text (R010, R049, R057, R073) clearly meet the Round-1 criteria, and R081 and R101 remain unclear, so none of the 6 can be excluded in Round 1. The R034 reason was corrected (IC-I: "met" → UNCLEAR, because the abstract gives the LLM a summarising role); its decision stays UNSURE (IC-P?). The full texts of R021, R072, R078 and R082 had already been read in Round 2 and agree with the exclusion; their Round-1 reasons cite only the title and abstract.
- Final Round 1: INCLUDE 44 | UNSURE 17 | EXCLUDE 68 (EC-O 49, IC-P 17, IC-I 2).
- UNSURE codes: IC-P? 8, IC-I? 6, EC-O? 2, IC-T? 1.
- Records entering Round 2: 44 + 17 = 61.

## 5. Round 2 – full text (`03_final_included.xlsx`)

- Order: IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I → IC-E → EC-S → EC-N.
- Records: 61. Full text read: 57; full text not obtained (EC-A): 4.
- INCLUDE 49 | EXCLUDE 12 (EC-A 4: R010, R057, R073, R101; IC-P 3: R018, R036, R040; IC-E 2: R019, R033; IC-I 2: R034, R081; EC-O 1: R045) | UNSURE 0.
- The 44 Round-1 INCLUDE records: 41 read in full text – INCLUDE 39 (R049 added on 2026-12-10, see the update at the end), EXCLUDE 2 (R033, R045); EC-A 3 (R010, R057, R073).
- The 17 Round-1 UNSURE records: 16 read in full text – INCLUDE 10 (R015, R023, R025, R026, R030, R047, R084, R099, R110, R117), EXCLUDE 6 (R018, R019, R034, R036, R040, R081); EC-A 1 (R101).
- Decision notes for borderline records:
  - R025: fine-tuned CodeT5, CodeBERT and CodeGen generate the tests themselves; accepted as equivalent models for IC-I.
  - R026: the tests are generated by a fine-tuned CodeT5+ backbone; accepted as an equivalent model for IC-I (same rule as R025).
  - R030: IC-E is met by Fig. 10 alone (coverage of one example function on the tool's result screen).
  - R036: IC-P fails. The prompt asks for test cases for the requirements, and each test case is a natural-language description, although the source code is also an input (same rule as R018).
  - R034: IC-I fails. The LLM (CodeLlama-34B) only writes summaries of the methods; the tests come from a separate generator that optimises randomly initialised test parameters, and the ablation still generates tests without the LLM.
  - R040: IC-P fails. The LLMs write requirement-driven test scenarios for software modules, and the paper never shows a unit test (same rule as R036).
  - R045: EC-O, category 1. The LLM writes input values for whole C programs and branch coverage is measured with GCOV; no unit test code is generated.
  - R047: IC-T is met. The full text is the author version accepted by IEEE Software, a peer-reviewed IEEE periodical that IEEE lists as a magazine.
  - R081: IC-I fails. The tests are generated by the search-based tool PYNGUIN; the paper (an ICST 2026 Doctoral Symposium research plan, 3 pages) only plans to use an LLM to label test-generation failures. EC-S and EC-N would also apply (secondary notes).
  - R084: IC-P is met through the pipeline that turns the library source code into an Alloy specification and then into pytest unit tests.
  - R086: the result tables aggregate the creation, repair and update tasks; creation is discussed separately in the text.
  - R117: IC-I is met because the agents run on an LLM workflow engine and the paper places its test generation among LLM-based approaches; the model is not named.
- Full-text versions read for the 56 included records (counted from the "Version read" cells of `evidence-table.md`, corrected 2026-12-15): 34 published IEEE/ACM versions (6 of them provided by the lecturer), 20 arXiv preprints (17 in the main funnel plus R135, R139 and R140 from snowballing) and 2 author versions (R047, accepted by IEEE Software; R049). R081 (author preprint on Zenodo, record 20229583) was read but is EXCLUDE (IC-I), so it is not one of the 56. Preprints (version noted; citations use the published DOI): R003 2509.23812v2; R004 2409.03093v3; R008 2506.02954v8; R012 2408.11324v1; R013 2605.25285v1; R015 2507.02318v2; R016 2302.06527v4; R022 2601.09695v2; R024 2510.01994v1; R037 2506.09002v3; R039 2501.07425v1; R044 2504.15286v1; R068 2503.08182v1; R071 2307.00588v1; R086 2601.18241v1; R110 2604.03135v1; R118 2310.07856v1. Author version: R047 (accepted by IEEE Software).

## 6. Full-text retrieval (Step 5)

Format: DOI | methods tried | date.

### EC-A (4 records)

The full text of these records could not be obtained with the methods below, so they do not meet the conditions to go on to full-text screening and are excluded with EC-A (2026-12-10). For R057 an open author version was found, but the team could not download it.

| record_id | DOI | methods tried | date |
|---|---|---|---|
| R010 | 10.1109/ICAIRA72375.2026.11768884 | IEEE Xplore (no PDF access); arXiv title search (no preprint) [2026-12-09]; web search by title and model names HCRN/CLGT (no open version) [2026-12-10] | 2026-12-10 |
| R073 | 10.1109/ICAICTA72237.2026.11811741 | IEEE Xplore (no PDF access); arXiv title search (no preprint) [2026-12-09]; web search by title/authors (no open version) [2026-12-10] | 2026-12-10 |
| R057 | 10.1109/IJCNN69854.2026.11729616 | IEEE Xplore (no PDF access); arXiv title search (no preprint) [2026-12-09]; web search: open author version found on the first author's website, https://batmanzzmc.github.io/assets/pdf/ijcnn_2026.pdf (the team could not download it) [2026-12-10] | 2026-12-10 |
| R101 | 10.1109/NQComp68334.2026.11497649 | IEEE Xplore (no PDF access); arXiv title search (no preprint) [2026-12-09]; web search by title (no open version) [2026-12-10] | 2026-12-10 |


### Obtained after the first log entry

| record_id | DOI | result | date |
|---|---|---|---|
| R018 | 10.1109/CBASE67452.2025.11335495 | full text obtained: official IEEE version (downloaded by the team); arXiv had no preprint | 2026-12-09 |
| R021 | 10.1109/ISCTIS65944.2025.11065082 | full text obtained: official IEEE version (downloaded by the team); arXiv had no preprint; record later excluded in Round 1 (re-read of 2026-12-10) | 2026-12-09 |
| R036 | 10.1109/ComManTel68363.2025.11368431 | full text obtained: official IEEE version (downloaded by the team); arXiv had no preprint | 2026-12-09 |
| R007 | 10.1109/SANER67736.2026.00013 | full text obtained: official IEEE version, provided by the lecturer (shared folder) | 2026-12-10 |
| R017 | 10.1109/ICARC68737.2026.11453759 | full text obtained: official IEEE version, provided by the lecturer (shared folder) | 2026-12-10 |
| R019 | 10.1109/SWC69865.2026.11764032 | full text obtained: official IEEE version, provided by the lecturer (shared folder) | 2026-12-10 |
| R026 | 10.1109/IJCNN69854.2026.11728643 | full text obtained: official IEEE version, provided by the lecturer (shared folder) | 2026-12-10 |
| R027 | 10.1109/ICNLP69856.2026.11527996 | full text obtained: official IEEE version, provided by the lecturer (shared folder) | 2026-12-10 |
| R034 | 10.1109/ICSCSA69367.2026.11708564 | full text obtained: official IEEE version, provided by the lecturer (shared folder) | 2026-12-10 |
| R040 | 10.1109/ICIMIA69818.2026.11744879 | full text obtained: official IEEE version, provided by the lecturer (shared folder) | 2026-12-10 |
| R045 | 10.1109/ICST69053.2026.00052 | full text obtained: official IEEE version, provided by the lecturer (shared folder) | 2026-12-10 |
| R072 | 10.1109/ICSTW72326.2026.00018 | full text obtained: official IEEE version, provided by the lecturer (shared folder); record later excluded in Round 1 (re-read of 2026-12-10) | 2026-12-10 |
| R078 | 10.1109/ASIANComNet68615.2025.11579685 | full text obtained: official IEEE version, provided by the lecturer (shared folder); record later excluded in Round 1 (re-read of 2026-12-10) | 2026-12-10 |
| R084 | 10.1109/ICST69053.2026.00092 | full text obtained: official IEEE version, provided by the lecturer (shared folder) | 2026-12-10 |
| R117 | 10.1109/ICoICET68875.2026.11761319 | full text obtained: official IEEE version, provided by the lecturer (shared folder) | 2026-12-10 |
| R081 | 10.1109/ICST69053.2026.00012 | full text obtained: author preprint on Zenodo, record 20229583 (linked as a pre-print in the ICST 2026 program), downloaded by the team | 2026-12-10 |
| R049 | 10.1109/SCAM71261.2026.00009 | full text obtained: author version of the SCAM 2026 paper (11 pages), downloaded by the team; earlier excluded with EC-A, now screened in Round 2 → INCLUDE | 2026-12-10 |

## 7. PRISMA counts (IEEE Xplore, database search)

| Stage | Records | Counted from |
|---|---|---|
| Identified (String B) | 129 | export file |
| Duplicates removed (EC-D) | 0 | |
| Screened in Round 1 | 129 | rows of `02_after_screening_v1.xlsx` |
| Excluded in Round 1 | 68 (EC-O 49, IC-P 17, IC-I 2) | EXCLUDE in `v1_decision` |
| Sought for full text (Round 2) | 61 | rows of `03_final_included.xlsx` |
| Full text not obtained (EC-A) | 4 | EXCLUDE with code EC-A in `v2_decision` |
| Full text assessed | 57 | |
| Excluded after full-text reading | 8 (IC-P 3, IC-E 2, IC-I 2, EC-O 1) | EXCLUDE in `v2_decision`, codes other than EC-A |
| Included so far | 49 | INCLUDE in `v2_decision` |

## 8. Snowballing (Step 7) – one round from one seed (restarted 2026-12-10 22:20)

### Seed choice

The first snowballing of 2026-12-10 used two seeds, R004 ASTER (P I O) and R031 (I C O), chosen together to cover P, I, C and O. At that time R049 CogPath had no full text (EC-A), so it could not be a seed. Its full text was obtained at 22:05 and Round 2 gave INCLUDE with near_rq **P I C O** – the only record of the main funnel that covers all four PICO elements alone. The researcher therefore restarted snowballing with **one seed, R049**, and withdrew the earlier snowball records (R004/R031 seeds, former R130–R163); they are kept only in the backup folder and are not counted anywhere.

| Seed | near_rq | evidence class | references | citations (Semantic Scholar, 2026-12-10) | note |
|---|---|---|---|---|---|
| R049 CogPath (SCAM 2026, DOI 10.1109/SCAM71261.2026.00009) | P I C O | Direct | 36 in the full text (Semantic Scholar lists 37) | 0 | the citation count is below the usual 10–200 range (published Sept 2026); chosen because it is the only record covering all four PICO elements |

### Snowballing table

Backward: the 36 entries of the reference list in the R049 full text were skimmed by title (Semantic Scholar was used to check venues). Forward: Semantic Scholar lists 0 citing papers on 2026-12-10, so no forward record. No AI tool was used for the decisions.

| Seed (DOI) | Round | Direction | Skimmed | Added to 01 | Final include |
|---|---|---|---|---|---|
| 10.1109/SCAM71261.2026.00009 | 1 | backward | 36 | 11 (R130–R140) | see Round 2 |
| 10.1109/SCAM71261.2026.00009 | 1 | forward | 0 | 0 | 0 |

How the 36 references were handled:
- Not added, already in the record set (EC-D): 4 – HITS (R012), JUnitGenie "Navigating the Labyrinth" (R003), FailMapper (R099), PALM (R037).
- Not added, before 2020 (IC-Y) – classic non-LLM tools and theory: 12 – KLEE, EvoSuite, McMinn's SBST survey, Randoop, the symbolic-execution survey, DART, Weiser's program slicing, the program dependence graph, Defects4J, McCabe's complexity measure, Allamanis's big-code survey, Tip's slicing survey.
- Not added, clearly outside unit test generation: 9 – "Lost in the middle", two long-context LLM papers, JavaSlicer, the Qwen3.5 report, Monte Carlo tree search for reasoning, NS-Slicer, "Program slicing in the era of LLMs", CodeBERT.
- Added: 11 (36 = 4 + 12 + 9 + 11).

| record_id | reference in R049 | paper |
|---|---|---|
| R130 | [6] | Evaluating and Improving ChatGPT for Unit Test Generation (ChatTester, FSE 2024) |
| R131 | [7] | ChatUniTest (FSE 2024 Companion; cited as arXiv) |
| R132 | [8] | LLMs for Unit Test Generation: Achievements, Challenges, and the Road Ahead (survey, arXiv 2511.21382) |
| R133 | [9] | YATE (arXiv 2507.18316) |
| R134 | [11] | SymPrompt, Code-Aware Prompting (FSE 2024) |
| R135 | [12] | Panta, LLM Test Generation via Iterative Hybrid Program Analysis (ICSE 2026; cited as arXiv 2503.13580) |
| R136 | [24] | ATLAS, On Learning Meaningful Assert Statements for Unit Test Cases (ICSE 2020) |
| R137 | [25] | AthenaTest, Unit Test Case Generation with Transformers (arXiv 2009.05617) |
| R138 | [27] | CodaMosa (ICSE 2023) |
| R139 | [28] | CoverUp (FSE 2025) |
| R140 | [32] | LSPRAG (ICSE 2026) |

Rows: `01_all_records.csv` (source = snowball-back, seed = DOI of R049) and `02_after_screening_v1.xlsx`. Papers already screened in the withdrawn round (ChatTester, ChatUniTest, YATE, SymPrompt, AthenaTest, CodaMosa) keep their metadata, abstracts and assessments under the new record_id. Every snowball record now has an abstract (R132, R136, R139, R140 were added by hand on 2026-12-10).

### Round 1 (same IC/EC, title + abstract + metadata)

- INCLUDE 5 (R130, R131, R134, R135, R140) | UNSURE 3 (R136 IC-I?, R138 IC-P?, R139 IC-P?) | EXCLUDE 3 (IC-T: R132, R133, R137 – arXiv preprint only).
- Abstracts of R132, R136, R139 and R140 were pasted by hand from the arXiv/publisher pages on 2026-12-10 (23:35) and Round 1 was re-read: R140 LSPRAG changes from UNSURE (IC-I?) to INCLUDE (the abstract says LSP back-ends "supply LLMs" with context for unit test generation); R136 and R139 stay UNSURE; R132 stays EXCLUDE (IC-T). The same 8 records go to Round 2, so the Round-2 results and PRISMA counts do not change.
- R135 Panta: the arXiv record states that the paper was accepted at ICSE 2026 (DOI 10.1145/3744916.3764553), so IC-T is met.
- 8 records go to Round 2.

### Round 2 (full text)

- R130, R131, R134, R138: the full texts and Round-2 assessments of the withdrawn round are reused (same papers, same IC/EC): all INCLUDE (R130 P C O; R131 P; R134 C; R138 none).
- R135 Panta (arXiv 2503.13580v2, the accepted version, 12 pages): INCLUDE, near_rq **P I C O** (Java/Defects4J, JaCoCo uncovered paths in the prompt, a single-pass baseline "without leveraging multiple iterations, test repair, or feedback", branch coverage); evidence class Direct.
- R136 ATLAS (arXiv 2002.05800v2, ICSE 2020 version, 12 pages): EXCLUDE IC-I – the model is an LSTM RNN encoder–decoder, not an LLM or an equivalent pre-trained transformer.
- R139 CoverUp (arXiv 2403.16218v4, FSE 2025 version, 23 pages): INCLUDE, near_rq I C O (Python, so no P; the prompt tags lines lacking line or branch coverage; the ablated version is a single prompt without feedback; branch coverage reported).
- R140 LSPRAG (arXiv 2510.22210v2, ICSE 2026 version, 13 pages): INCLUDE, near_rq P (Java projects among the subjects; feedback is LSP diagnostics, not coverage; line coverage only).
- The three PDFs are the open arXiv versions, downloaded by the team on 2026-12-10 (Step 5).
- Result: INCLUDE 7 (R130, R131, R134, R135, R138, R139, R140) | EXCLUDE 1 (IC-I: R136) | UNSURE 0.

### Snowballing summary (Step 8)

| | Records |
|---|---|
| Added to 01 | 11 |
| Excluded in Round 1 | 3 (IC-T 3) |
| Full text sought | 8 |
| Excluded in Round 2 | 1 (IC-I 1) |
| Included from snowballing | 7 |
| Final included (main funnel 49 + snowballing 7) | 56 |

## 9. Updates

### 2026-12-10 21:30 – check before PRISMA

Consistency check on the CSV files: no duplicate DOI or title in 01; 03 contains exactly the Round-1 INCLUDE + UNSURE rows of 02; every EXCLUDE has one primary code; every INCLUDE row has a full-text PDF in papers/ (final: 56 PDFs).

### 2026-12-10 22:05 – R049 full text obtained

R049 (CogPath, DOI 10.1109/SCAM71261.2026.00009): the author version of the SCAM 2026 paper (11 pages) was obtained by the team; EC-A no longer applies and Round 2 gives INCLUDE, near_rq P I C O (differences from the RQ: Defects4J and JUnit 4 instead of IBM CodeNet and JUnit 5; Qwen, GPT-5.4-Mini and DeepSeek instead of ChatGPT and Claude). Main funnel Round 2: INCLUDE 49 | EXCLUDE 12 (EC-A 4, IC-P 3, IC-E 2, IC-I 2, EC-O 1). Full texts read at the same time for MACO, the ICSE-Companion doctoral paper on static-method mocking and the C unit-test framework belonged to the withdrawn snowball round and are not counted.

### 2026-12-10 22:20 – snowballing restarted from R049 (see section 8)

### 2026-12-10 22:35 – full texts of R136, R139, R140 read; snowballing finished: 7 included; final included 56

### 2026-12-14 – papers/ completed with the full texts of excluded records; evidence table and gap analysis added

- Lecturer's checklist for the proposal input: the papers downloaded in Round 2 and snowballing are kept, not only the included ones. `papers/` now holds **65 PDFs**: 56 INCLUDE + 9 records excluded after full-text reading (R018, R036, R040 IC-P; R019, R033 IC-E; R034, R081, R136 IC-I; R045 EC-O). The 4 EC-A records (R010, R057, R073, R101) have no PDF. `papers/README.md` lists all 69 records sought for full text with their file name, decision and code. Counts unchanged: 57 + 8 full texts assessed, 56 included.
- Step 9: `evidence-table.md` (one row per included paper, 56 rows; page numbers refer to the PDFs in `papers/`).
- Gap analysis and closest-paper alignment: `rq-validation.md` §3 and §5 (closest paper R135; gaps GAP-T and GAP-D; RQ kept, novelty label new). *Update 2026-12-15: the label "new" holds for these 56 IEEE papers only; after the team merge the group label is **extension** and the chosen gap is G1 (GAP-T), see `team-synthesis/rq-validation.md`.*

### 2026-12-15 – responses to the independent crosscheck (Trần Bình Tâm)

- R006: dataset size added to the evidence table (106 test cases from 23 test suites, p.1–2). Q2 stays No because the number of functions/programs under test is not stated; reliability unchanged (2/4). Branch-coverage values 95.39 / 81.88 / 76.53 / 67.76 confirmed in Table III, p.5.
- R118: corrected to three neural oracle generators (ATLAS, IR, TOGA) plus ChatGPT, four models in total (p.2–3), in `evidence-table.md` and in the v2_reason of `03_final_included.xlsx`. The V1 reason in `02` is kept as recorded at screening time (it followed the abstract, which says "four state-of-the-art test oracle generation models"). Oracle-only scope: `team-synthesis/ie_criteria.md` states that a study in which the LLM generates only assertions satisfies IC-P, so the decision stays INCLUDE.
- R117: decision unchanged. The multi-task rule in `ie_criteria.md` keeps a study whose unit-test generation component is evaluated on its own; here the 114 generated tests are evaluated separately (Test Generation Quality, p.4–5; Fig. 3, p.5). No branch coverage is reported, which is already recorded (near_rq = none).
- R136: decision unchanged. The v2_reason already follows the Round-2 order IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I: IC-Y is met (2020 ≥ 2020), IC-P is met (assertions), and IC-I is the first criterion that fails (LSTM RNN encoder–decoder, p.5).
- R135 / R139: interpretation note added to `rq-validation.md` §3 (feedback gains measure the whole workflow; Panta_cov − Panta_basic = −0.56 pp, not significant).
- R057: on 2026-12-15 the author version (https://batmanzzmc.github.io/assets/pdf/ijcnn_2026.pdf) was reachable through a web fetch: "High-Coverage LLM-based Unit Test Code Generation through Control Flow Graph Guidance" (Java, line and branch coverage). Its PDF must still be downloaded and screened in full text; until then R057 stays EC-A and all counts are unchanged.
- §5 count of full-text versions corrected (R081 removed from the 56); §9 note on the group label added.
