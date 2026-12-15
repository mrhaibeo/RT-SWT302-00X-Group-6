# search-log.md – OpenAlex, SP27-W5-05

| Item | Value |
|---|---|
| Researcher | Nguyễn Thái Hải |
| Source | [OpenAlex](https://openalex.org/) |
| RQ | On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback? |
| IC/EC | [Team inclusion and exclusion criteria](../../team-synthesis/ie_criteria.md) for both rounds. This update preserves the recorded decisions. |
| Last updated | 2026-12-14. Screening decisions as of 2026-12-11. |

**Current selection** — 44 studies, comprising 27 from the OpenAlex search and 17 from snowballing. Another 86 records remain UNSURE. The [individual PRISMA counts](prisma-flow.md) are provisional.

## 1. Search runs

The saved OpenAlex export contains one query and one retrieval timestamp. All 136 titles match R001–R136 in the same order in [01_all_records.csv](01_all_records.csv). Each row has the same three search blocks, P AND I AND O. The search omitted a separate C block. The evidence table records the comparisons used in each included study.

| Run | Date and time | String | OpenAlex hits | Exported | Export file |
|---|---|---|---|---:|---|
| 1 | 2026-12-07, 16:17:33 ICT (09:17:33 UTC) | String A, original RQ | Unconfirmed | 136 | [SLR_papers_OpenAlex_2026-12-07.csv](SLR_papers_OpenAlex_2026-12-07.csv) |

**String A** appears verbatim in all 136 `Search Query` cells in the export and all 136 `query` cells with `source = search` in file 01.

```text
("unit test generation" OR "JUnit" OR "test case generation" OR "IBM CodeNet") AND ("large language model" OR LLM OR ChatGPT OR Claude OR "prompt strategy" OR "coverage feedback") AND ("branch coverage" OR "line coverage" OR JaCoCo)
```

The CSV records the source, query and retrieval time. It leaves the search field, interface or API endpoint, filters and total hit count unspecified. The year distribution below describes the exported records.

## 2. Changes to the search

| Date | Change | Reason and effect |
|---|---|---|
| 2026-12-07 | The assignment changed from ACM Digital Library to OpenAlex. | The team reassigned sources. The OpenAlex export supplies the 136 search records. The earlier ACM plan contributed no rows. |
| 2026-12-10 to 2026-12-11 | One round of backward and forward snowballing added 61 records. | Each addition retains its seed DOI and direction. The OpenAlex export and its search string stayed unchanged. |

**String B** is shown here for comparison with the team protocol. Only String A contributes OpenAlex search records.

```text
("unit test generation" OR "unit test" OR "unit testing" OR "test generation" OR "test case generation" OR "JUnit") AND ("large language model" OR "large language models" OR LLM OR LLMs OR ChatGPT OR GPT-4 OR Claude OR "coverage feedback") AND ("branch coverage" OR "line coverage" OR "code coverage" OR "test coverage" OR JaCoCo)
```

The [previous planning log](https://github.com/mrhaibeo/RT-SWT302-00X-Group-6/blob/9675422f3a86bd4b4e952489090acfb54275702d/NguyenThaiHai/SLR/search-log.md) preserves the earlier v0.2 search drafts, database syntax alternatives and source assignment history.

## 3. Record set and deduplication

The 136 search records have `database = OpenAlex`, `source = search`, `retrieved_date = 2026-12-07` and an empty `seed`. File 01 also contains 61 snowball records, bringing its total to 197 rows.

**Deduplication (EC-D)** — Five search rows share a title and year with a retained record. The DOI cells are blank in all three groups. The links and the `duplicate_of` column identify the retained versions.

| Retained | Removed | Study | Check |
|---|---|---|---|
| R038 | R041 | LLM-Test | Same author, title and year. R038 links to the [journal article](https://doi.org/10.63090/IJITRS/3139.3209.0022) and R041 to [Zenodo](https://doi.org/10.5281/zenodo.19508535). |
| R046 | R077, R079 | BenjiTest | All three point to [SSRN 6843084](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6843084). |
| R120 | R121, R123 | Program Structure-aware Language Models | All three point to the [same ACL paper](https://aclanthology.org/2026.findings-acl.540/). |

The remaining **131 search records** entered Round 1. The five duplicates were removed once, before screening.

**One-minute check** — Empty cells among the same 136 search rows, including the five duplicates.

| Column | Original export | File 01 | Check |
|---|---:|---:|---|
| DOI | 108 | 95 | 13 previously blank cells now contain a DOI. Some other records have a DOI only in the URL field. |
| Abstract | 108 | 39 | 69 previously blank cells now contain text. R085 has a flagged abstract mismatch. Use the corrected MACO summary in the workbook. |
| URL | 108 | 13 | 95 previously blank cells now contain a link. |
| Year | 0 | 0 | 2023 (2), 2024 (7), 2025 (39), 2026 (88). |

File 01 preserves an earlier metadata snapshot. The workbook contains additional abstracts and some paraphrased summaries. Blank cells in the CSV alone do not establish that a paper was inaccessible.

## 4. Round 1 – title + abstract + metadata ([02_after_screening_v1.csv](02_after_screening_v1.csv))

The screening order was IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I. The following counts use only `source = search`. Section 8 covers the snowball records.

| Decision | Records | Next step |
|---|---:|---|
| INCLUDE | 49 | Advance to Round 2 |
| UNSURE | 55 | Advance to Round 2 for clarification |
| EXCLUDE | 27 | Stop after Round 1 |
| **Screened** | **131** | **104 advanced** |

**Round 1 exclusions** — One primary reason per excluded record.

| Code | Count | Record IDs | Reason |
| --- | ---: | --- | --- |
| EC-O | 15 | R024, R025, R026, R048, R061, R068, R069, R070, R071, R073, R094, R097, R098, R111, R135 | Outside the scope of unit test generation from source code |
| IC-T | 11 | R043, R053, R099, R114, R119, R122, R126, R127, R132, R133, R136 | Ineligible publication type, including theses and replication packages |
| IC-I | 1 | R084 | R084 uses the LLM to extract inputs from bug reports. EvoSuite and Randoop generate the tests. |

Of the 55 UNSURE records, 53 have an empty `v1_reason`. The two populated cells contain EC-S (R009) and EC-N (R055). Both records advanced. These full-text codes need review because the protocol applies them in Round 2.

## 5. Round 2 – full text ([03_final_included.csv](03_final_included.csv))

The screening order was IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I → IC-E → EC-S → EC-N. File 03 contains every record that advanced, including cases still awaiting evidence. Filter `v2_decision = INCLUDE` for the selected papers.

| Round 1 decision | Entered Round 2 | INCLUDE | UNSURE | EXCLUDE |
|---|---:|---:|---:|---:|
| INCLUDE | 49 | 23 | 26 | 0 |
| UNSURE | 55 | 4 | 44 | 7 |
| **OpenAlex total** | **104** | **27** | **70** | **7** |

R023, R062, R078 and R120 moved from UNSURE to INCLUDE. All 26 records that moved from INCLUDE to UNSURE need a numerical result in a table or figure (IC-E).

**Seven exclusions**

| Code | Records | Evidence recorded in file 03 |
|---|---|---|
| IC-T | [R007](https://arxiv.org/abs/2507.18316), [R021](https://arxiv.org/abs/2605.01264), [R113](https://arxiv.org/abs/2604.22046) | The 2026-12-10 checks found preprints and could not establish conference or journal publication. Reopen if a published version is located. |
| IC-P | [R022](https://doi.org/10.1145/3744916.3773163), [R075](https://iris.polito.it/handle/11583/3010756) | R022 used API documentation and related material. R075 supplied signatures and problem descriptions. Neither supplied the implementation to the generator. |
| IC-L | [R059](https://sedici.unlp.edu.ar/handle/10915/202020) | The repository lists Spanish as the document language. |
| EC-S | [R083](https://www.repository.cam.ac.uk/items/7c8b1a1e-384a-4d7b-b0c8-931d5341f253) | The paper is three pages long, below the four-page minimum. |

**Open decisions** — Of the 70 UNSURE records, 37 need publication checks (IC-T?), 26 need verification of a numerical result (IC-E?), 3 need confirmation of source-code input (IC-P?), 3 need confirmation of the LLM’s role (IC-I?) and 1 needs a language check (IC-L?). R134 concerns the feedback-driven TestForge study on TestGenEval. The similarly named CodeNet benchmark is a separate work.

<details>
<summary>OpenAlex record IDs by Round 2 decision and pending criterion</summary>

| Decision | Count | Record IDs |
| --- | ---: | --- |
| INCLUDE | 27 | R001, R003, R004, R005, R010, R011, R014, R018, R020, R023, R028, R029, R030, R034, R038, R056, R058, R062, R064, R066, R067, R078, R086, R096, R103, R109, R120 |
| UNSURE · IC-T? | 37 | R008, R015, R017, R019, R033, R039, R040, R042, R046, R047, R052, R054, R060, R074, R080, R087, R089, R090, R092, R093, R095, R101, R102, R104, R105, R106, R107, R108, R110, R112, R116, R117, R118, R125, R130, R131, R134 |
| UNSURE · IC-E? | 26 | R002, R006, R012, R013, R016, R027, R032, R037, R044, R045, R049, R050, R051, R057, R063, R065, R072, R076, R081, R082, R085, R088, R115, R124, R128, R129 |
| UNSURE · IC-P? | 3 | R009, R036, R091 |
| UNSURE · IC-I? | 3 | R031, R035, R100 |
| UNSURE · IC-L? | 1 | R055 |

</details>

## 6. Full-text retrieval (Step 5)

### EC-A and access attempts

**No record carries EC-A.** The protocol requires documented attempts through the available retrieval routes before an access exclusion. The 104 OpenAlex and 57 snowball entries are the Round 2 queue. The log does not establish a complete count of full texts obtained or read.

| Records | Method and date | Recorded result |
|---|---|---|
| 69 of the 70 OpenAlex UNSURE records | Match against the two supplied PDF archives, as recorded by 2026-12-11 | No match in those archives. R134 has a separate publication-status note. |
| SB008, SB029, SB039, SB043, SB048, SB049 | Publisher and access notes in workbook sheet `4_Dong_them_vao_01`, 2026-12-11 | The workbook lists limited publisher access. All six remained IC-E?. Two have matching entries in the IEEE review below. |
| SB012, SB014, SB035, SB042 | ACM PDF links in the workbook, 2026-12-11 | The initial downloads failed. The follow-up below records what could be verified on 2026-12-14. |

### Follow-up retrieval on 2026-12-14

| ID and DOI | Methods tried | Result and remaining check |
|---|---|---|
| R002 · [10.1109/ICSE55347.2025.00243](https://doi.org/10.1109/ICSE55347.2025.00243) | [ICSE research track](https://conf.researchr.org/details/icse-2025/icse-2025-research-track/242/Test-Intention-Guided-LLM-based-Unit-Test-Generation) and [author list, C32](https://kui-liu.github.io/publications.html) | The author PDF link did not open. The matching IEEE entry points to Table IV, p. 9. |
| SB012 · [10.1145/3832783.3844564](https://doi.org/10.1145/3832783.3844564) | ACM PDF and [ASE programme](https://conf.researchr.org/details/ase-2026/ase-2026-student-research-competition/6/Correct-According-to-Whom-Auditing-What-LLM-Generated-Tests-Actually-Check) | The programme confirms the Student Research Competition track. Verify the length and numerical results in the paper. |
| SB014 · [10.1145/3832098](https://doi.org/10.1145/3832098) | [ACM full text](https://dl.acm.org/doi/pdf/10.1145/3832098?download=true), §3.3, Table 3 | The numerical evidence is now available. Valid tests killed 763 of 815 non-equivalent mutants (93.6%) with existing tests in the prompt. This supports IC-E. The remaining criteria still require review. |
| SB035 · [10.1145/3786181.3788709](https://doi.org/10.1145/3786181.3788709) | ACM PDF and [DBLP proceedings](https://dblp.org/db/conf/llm4code/llm4code2026.html) | DBLP confirms pp. 192–196. IC-P still depends on whether the generator receives program source. |
| SB042 · [10.1145/3802827](https://doi.org/10.1145/3802827) | ACM PDF and title search | The record describes a systematic review. The full text is still needed to check for an original experimental evaluation. |

### Cross-check against the IEEE Xplore records


<details>
<summary>19 matched records, DOI links and locations to check</summary>

| Nguyễn Thái Hải | Phạm Duy Hải | DOI in IEEE file | Pending | Evidence in IEEE review |
| --- | --- | --- | --- | --- |
| R002 | R009 | [10.1109/ICSE55347.2025.00243](https://doi.org/10.1109/ICSE55347.2025.00243) | IC-E? | Table IV, p. 9 |
| R009 | R045 | [10.1109/ICST69053.2026.00052](https://doi.org/10.1109/ICST69053.2026.00052) | IC-P? | IEEE PDF obtained. Check whether the task generates unit test code. |
| R012 | R014 | [10.1109/CISP-BMEI68103.2025.11259220](https://doi.org/10.1109/CISP-BMEI68103.2025.11259220) | IC-E? | Table II, p. 5 |
| R016 | R001 | [10.1109/TELFOR63250.2024.10819096](https://doi.org/10.1109/TELFOR63250.2024.10819096) | IC-E? | Figs. 5–6, p. 4. IEEE document 10819096. |
| R027 | R030 | [10.1109/ICoDSE68111.2025.11351627](https://doi.org/10.1109/ICoDSE68111.2025.11351627) | IC-E? | Fig. 10, p. 5, single-function example |
| R032 | R028 | [10.1109/SMC58881.2025.11343523](https://doi.org/10.1109/SMC58881.2025.11343523) | IC-E? | Table IV, p. 6 |
| R035 | R034 | [10.1109/ICSCSA69367.2026.11708564](https://doi.org/10.1109/ICSCSA69367.2026.11708564) | IC-I? | IEEE PDF obtained. Check whether the LLM generates tests or only summaries. |
| R049 | R005 | [10.1109/ISSRE66568.2025.00037](https://doi.org/10.1109/ISSRE66568.2025.00037) | IC-E? | Coverage and accuracy table, p. 8 |
| R050 | R046 | [10.1109/ACCESS.2026.3690571](https://doi.org/10.1109/ACCESS.2026.3690571) | IC-E? | Table 3, p. 11 |
| R051 | R029 | [10.1109/CISP-BMEI68103.2025.11259411](https://doi.org/10.1109/CISP-BMEI68103.2025.11259411) | IC-E? | Table I, p. 5 |
| R063 | R002 | [10.1109/ACCESS.2025.3637221](https://doi.org/10.1109/ACCESS.2025.3637221) | IC-E? | Table 4, pp. 9–10 |
| R065 | R049 | [10.1109/SCAM71261.2026.00009](https://doi.org/10.1109/SCAM71261.2026.00009) | IC-E? | Table II, p. 7, author version |
| R076 | R043 | [10.1109/ISSREW67781.2025.00081](https://doi.org/10.1109/ISSREW67781.2025.00081) | IC-E? | Table I, p. 5 |
| R082 | R010 | [10.1109/ICAIRA72375.2026.11768884](https://doi.org/10.1109/ICAIRA72375.2026.11768884) | IC-E? | The IEEE log reports unsuccessful retrieval. Check other authorised sources. |
| R101 | R026 | [10.1109/IJCNN69854.2026.11728643](https://doi.org/10.1109/IJCNN69854.2026.11728643) | IC-T? | IEEE IJCNN proceedings and Table II, p. 5. Verify the publication record. |
| R115 | R031 | [10.1109/APSEC66846.2025.00049](https://doi.org/10.1109/APSEC66846.2025.00049) | IC-E? | Table II, p. 7 |
| R129 | R073 | [10.1109/ICAICTA72237.2026.11811741](https://doi.org/10.1109/ICAICTA72237.2026.11811741) | IC-E? | The IEEE log reports unsuccessful retrieval. Check other authorised sources. |
| SB043 | R007 | [10.1109/SANER67736.2026.00013](https://doi.org/10.1109/SANER67736.2026.00013) | IC-E? | Table II, p. 7 |
| SB048 | R052 | [10.1109/APSEC66846.2025.00028](https://doi.org/10.1109/APSEC66846.2025.00028) | IC-E? | Table III, p. 11 |

</details>

The [evidence table](evidence-table.md) separately records the checks on the 44 included papers. Its 2026-12-14 verification log lists 22 local PDF result checks, 8 online result checks, 1 publisher metadata check and 13 prior extractions awaiting verification.

## 7. PRISMA counts (OpenAlex, database search)

| Stage | Records | Counted from |
|---|---:|---|
| Identified in the export (String A) | 136 | Original CSV |
| Duplicates removed (EC-D) | 5 | File 01, `dedup_status = EC-D` |
| Screened in Round 1 | 131 | File 02, `source = search` |
| Excluded in Round 1 | 27 | EC-O 15, IC-T 11, IC-I 1 |
| Sought for full text | 104 | 49 INCLUDE + 55 UNSURE in file 02 |
| Excluded for access (EC-A) | 0 | File 03, no EC-A decision |
| Full texts assessed | Unconfirmed | Access history is incomplete |
| Excluded in Round 2 | 7 | IC-T 3, IC-P 2, IC-L 1, EC-S 1 |
| Awaiting a decision | 70 | File 03, `v2_decision = UNSURE` |
| **Included from OpenAlex** | **27** | File 03, `source = search` and `v2_decision = INCLUDE` |

**Reconciliation** — 136 − 5 = 131 screened. After 27 first-round exclusions, 104 advanced. Their recorded outcomes sum to 27 + 70 + 7 = 104.

## 8. Snowballing (Step 7) – one round from two seeds

### Seed choice

Both seeds came from the 27 included OpenAlex records. Citation counts reflect the search dates. The reviewer stopped after the first generation of references and citing papers.

| Seed and DOI | Date | near_rq | References skimmed | Citing papers skimmed | Selection reason |
|---|---|---|---:|---:|---|
| R064 CoverUp · [10.1145/3729398](https://doi.org/10.1145/3729398) | 2026-12-10 | I C O | 44 | 149 | FSE 2025. The selection sheet reports 74.5 citations per year and a count within the 10–200 range. |
| R038 LLM-Test · [10.63090/IJITRS/3139.3209.0022](https://doi.org/10.63090/IJITRS/3139.3209.0022) | 2026-12-11 | P I C O | 21 | 1 | The only included paper with all four tags. The workbook reports a lecturer-requested exception to the minimum of 10 citations. Independent confirmation is pending. |

### Snowballing table

For each seed, the reviewer checked the reference list (backward) and the papers citing the seed (forward). The title check set aside duplicates, out-of-scope studies and unusable entries. Counts in the last two columns are Round 2 decisions.

| Seed | Round | Direction | Skimmed | Duplicates | Other removals | Added to 01 | INCLUDE | UNSURE |
|---|---:|---|---:|---:|---:|---:|---:|---:|
| R064 | 1 | Backward | 44 | 2 | 36 | 6 | 3 | 0 |
| R064 | 1 | Forward | 149 | 23 | 74 | 52 | 12 | 15 |
| R038 | 1 | Backward | 21 | 2 | 16 | 3 | 2 | 1 |
| R038 | 1 | Forward | 1 | 1 | 0 | 0 | 0 | 0 |
| **Total** | | | **215** | **28** | **126** | **61** | **17** | **16** |

**R064, backward.** The reviewer skimmed all 44 references returned by the Semantic Scholar Graph API. Two matched R020 and R058. The 36 other removals included six non-paper entries. The six new records are SB001–SB006.

**R064, forward.** The Semantic Scholar Graph API search covered papers from 2020 onward. The reviewer also retained two undated entries for the title check. The reviewer skimmed all 149 titles. Of the 54 initial additions, two were removed before file 01. SB041 was the preprint of SB015. The companion paper SB034 was grouped with R004, pending confirmation by the project lead. Both are already in the 23 duplicates. This leaves 52 records in SB007–SB060.

**R038, backward.** Semantic Scholar listed seven references. The reviewer used all 21 entries in the [journal PDF, pp. 57–58](https://www.eduresearchjournal.com/index.php/ijitrs/article/download/642/616/3468#page=6). References 11 and 17 matched R058 and SB005. Sixteen entries were outside scope. Three were added.

| Record | Reference on p. 58 | Paper and version recorded | Round 2 |
|---|---:|---|---|
| SB061 | 9 | [CodaMosa, ICSE 2023](https://doi.org/10.1109/ICSE48619.2023.00085) | INCLUDE |
| SB062 | 16 | [Evaluating and Improving ChatGPT for Unit Test Generation, FSE 2024](https://doi.org/10.1145/3660783) | INCLUDE |
| SB063 | 18 | [A3Test, Information and Software Technology 2024](https://doi.org/10.1016/j.infsof.2024.107565) | UNSURE, IC-I? |

**R038, forward.** Semantic Scholar and OpenAlex identified one citing paper. Its DOI matched [R082](https://doi.org/10.1109/ICAIRA72375.2026.11768884), so the search added no new row.

The 61 retained records consist of 9 backward and 52 forward additions. Of the 17 included studies, 5 came from references and 12 from citing papers. Their `source` values are `snowball-back` and `snowball-fwd`. The `seed` column stores the originating DOI.

<details>
<summary>All 61 additions with their source positions and both screening decisions</summary>

Positions refer to the numbered entries in the workbook’s four reference and citation sheets. A dash means the record stopped in Round 1.

| ID | Source entry | Paper | Round 1 | Round 2 |
| --- | --- | --- | --- | --- |
| SB001 | R064 ref. 1 | [Automated Unit Test Improvement using Large Language Models at Meta](https://doi.org/10.1145/3663529.3663839) | INCLUDE | INCLUDE |
| SB002 | R064 ref. 2 | [Code-Aware Prompting: A Study of Coverage-Guided Test Generation in Regression Setting using LLM](https://doi.org/10.1145/3643769) | INCLUDE | INCLUDE |
| SB003 | R064 ref. 4 | [Effective Test Generation Using Pre-trained Large Language Models and Mutation Testing](https://doi.org/10.1016/j.infsof.2024.107468) | INCLUDE | INCLUDE |
| SB004 | R064 ref. 14 | [Code Generation Tools (Almost) for Free? A Study of Few-Shot, Pre-Trained Language Models on Code](https://doi.org/10.48550/arXiv.2206.01335) | UNSURE | EXCLUDE IC-T |
| SB005 | R064 ref. 21 | [Unit Test Case Generation with Transformers](https://doi.org/10.48550/arXiv.2009.05617) | UNSURE | EXCLUDE IC-T |
| SB006 | R064 ref. 41 | [Can Large Language Models Write Good Property-Based Tests?](https://doi.org/10.48550/arXiv.2307.04346) | EXCLUDE | — |
| SB007 | R064 citing 8 | [RASTGen: Retrieval-Augmented Sequence Modeling with Syntax-Constrained Decoding for Unit Test Case Generation](https://doi.org/10.55938/ijgasr.v5i5.562) | UNSURE | UNSURE IC-I? |
| SB008 | R064 citing 10 | [Context-aware unit test generation and error-driven iterative repair with locally deployed large language models](https://doi.org/10.1016/j.infsof.2026.108386) | INCLUDE | UNSURE IC-E? |
| SB009 | R064 citing 11 | [No More Import Errors: Constrained Decoding for Guaranteed Valid Imports in LLM-Generated Tests](https://doi.org/10.48550/arXiv.2610.41878) | UNSURE | EXCLUDE IC-T |
| SB010 | R064 citing 16 | [Testuary: Agentic Test Generation with Zero-Shot Parallelism](https://doi.org/10.48550/arXiv.2610.14808) | UNSURE | EXCLUDE IC-T |
| SB011 | R064 citing 17 | [On the Risks of using LLM-Generated Tests for Regression Testing](https://doi.org/10.48550/arXiv.2610.11835) | UNSURE | EXCLUDE IC-T |
| SB012 | R064 citing 25 | [Correct According to Whom? Auditing What LLM-Generated Tests Actually Check](https://doi.org/10.1145/3832783.3844564) | INCLUDE | UNSURE IC-E? |
| SB013 | R064 citing 29 | [LLM-Based Test Generation: Information Sources, Generation Strategies, and Quality Evidence](https://doi.org/10.48550/arXiv.2610.05001) | UNSURE | EXCLUDE IC-T |
| SB014 | R064 citing 31 | [LLMutantKiller: Using Large Language Models to Generate Tests That Kill Mutants](https://doi.org/10.1145/3832098) | INCLUDE | UNSURE IC-E? |
| SB015 | R064 citing 33 | [From Greedy Steps to Global Optimization: Learning Sequential Test Suite Generation](https://doi.org/10.1145/3832162) | INCLUDE | INCLUDE |
| SB016 | R064 citing 37 | [Evaluating the effectiveness of class-level LLM-generated test suites in Python](https://doi.org/10.48550/arXiv.2609.24341) | UNSURE | EXCLUDE IC-T |
| SB017 | R064 citing 39 | [Correct Tests Are Not Enough: Measuring and Training Oracle Conversion in Specification-Based Test Generation](https://doi.org/10.48550/arXiv.2609.05879) | EXCLUDE | — |
| SB018 | R064 citing 40 | [Progress-Guided Test Generation for C-to-Rust Transpilation: Effectiveness and Limitations](https://doi.org/10.1109/MSEC.2026.3710378) | UNSURE | UNSURE IC-P? |
| SB019 | R064 citing 43 | [ReviewTestFuse: Fusing review-guided and direct test generation for deployable regression testing](https://doi.org/10.1007/s10515-026-00669-y) | UNSURE | UNSURE IC-I? |
| SB020 | R064 citing 44 | [Auditing and Decomposing Feedback-Driven Evolution in LLM Test Generation under the Oracle Problem](https://doi.org/10.48550/arXiv.2608.19626) | UNSURE | EXCLUDE IC-T |
| SB021 | R064 citing 48 | [Escaping the Self-Repair Trap: Improving Test Oracle Generation via Dual-Context Awareness](https://doi.org/10.1145/3832783.3834421) | INCLUDE | INCLUDE |
| SB022 | R064 citing 52 | [Evaluating and Mitigating the Misguidance Effect of Buggy Code in LLM-Generated Unit Tests](https://doi.org/10.1145/3832204) | INCLUDE | INCLUDE |
| SB023 | R064 citing 53 | [Type-aware LLM-based Test Generation for Python Programs](https://doi.org/10.1145/3830083) | INCLUDE | INCLUDE |
| SB024 | R064 citing 57 | [Knowledge-Guided Synthetic Bug Feedback for LLM-Based Unit Test Generation](https://doi.org/10.48550/arXiv.2607.11573) | UNSURE | EXCLUDE IC-T |
| SB025 | R064 citing 59 | [SCATE: Learning to Supervise Coding Agents for Cost-Effective Test Generation](https://doi.org/10.48550/arXiv.2607.08983) | UNSURE | EXCLUDE IC-T |
| SB026 | R064 citing 69 | [Beyond Test Presence: Assessing the Quality and Robustness of Agent-Generated Tests in Open-Source Projects](https://doi.org/10.1109/COMPSAC69091.2026.00059) | UNSURE | UNSURE IC-P? |
| SB027 | R064 citing 72 | [A Study on the Continuous Generation of Test Cases for Large Language Models with Project Memory](https://doi.org/10.1109/CISAT71030.2026.11682047) | UNSURE | UNSURE IC-P? |
| SB028 | R064 citing 76 | [TestMap: Evidence Infrastructure for Foundation-Model-Assisted Test Generation](https://doi.org/10.48550/arXiv.2606.10211) | UNSURE | EXCLUDE IC-T |
| SB029 | R064 citing 78 | [Class-Level Test Code Generation and Evaluation Approach Based on Large Language Models](https://doi.org/10.1109/ICBASE70763.2026.11619458) | INCLUDE | UNSURE IC-E? |
| SB030 | R064 citing 79 | [Sakura: An Approach for Generating Complex Tests from Natural Language Test Descriptions](https://doi.org/10.1145/3832112) | UNSURE | EXCLUDE IC-P |
| SB031 | R064 citing 83 | [Understanding and Overcoming Limitations of Automated Test Generation](https://doi.org/10.1109/ICST69053.2026.00012) | UNSURE | EXCLUDE EC-S |
| SB032 | R064 citing 85 | [PBT-Bench: Benchmarking AI Agents on Property-Based Testing](https://doi.org/10.48550/arXiv.2605.15229) | UNSURE | EXCLUDE IC-T |
| SB033 | R064 citing 86 | [ConCovUp: Effective Agent-Based Test Driver Generation for Concurrency Testing](https://doi.org/10.48550/arXiv.2605.09573) | UNSURE | EXCLUDE IC-T |
| SB035 | R064 citing 92 | [LLM-Powered On-Demand Test Suites in Self-Graded Student Programming Assignments](https://doi.org/10.1145/3786181.3788709) | UNSURE | UNSURE IC-P? |
| SB036 | R064 citing 94 | [Reinforcement Learning from Testing Targets for Effective SLM Test Generation](https://doi.org/10.1145/3774748.3787638) | UNSURE | EXCLUDE EC-S |
| SB037 | R064 citing 95 | [MR-Coupler: Automated Metamorphic Test Generation via Functional Coupling Analysis](https://doi.org/10.1145/3808213) | INCLUDE | INCLUDE |
| SB038 | R064 citing 96 | [Beyond Coverage: Automatic Test Suite Augmentation for Enhanced Effectiveness using Large Language Models](https://doi.org/10.1145/3798251) | INCLUDE | INCLUDE |
| SB039 | R064 citing 97 | [A survey on test case generation based on prompt engineering and large language models](https://doi.org/10.1117/12.3109691) | UNSURE | UNSURE IC-E? |
| SB040 | R064 citing 98 | [Planning to Explore: Curiosity-Driven Planning for LLM Test Generation](https://doi.org/10.48550/arXiv.2604.05159) | UNSURE | EXCLUDE IC-T |
| SB042 | R064 citing 100 | [Enhancing Automated Unit Test Generation with Large Language Models: A Systematic Literature Review](https://doi.org/10.1145/3802827) | UNSURE | UNSURE IC-E? |
| SB043 | R064 citing 102 | [HieraTest: Hierarchical Dependency-Driven Framework with Multi-Strategy Repair for LLM-Based Unit Test Generation](https://doi.org/10.1109/SANER67736.2026.00013) | INCLUDE | UNSURE IC-E? |
| SB044 | R064 citing 103 | [Code-A1: Adversarial Evolving of Code LLM and Test LLM via Reinforcement Learning](https://doi.org/10.48550/arXiv.2603.15611) | UNSURE | INCLUDE |
| SB045 | R064 citing 105 | [Real-World Fault Detection for C-Extended Python Projects with Automated Unit Test Generation](https://doi.org/10.1109/ICST69053.2026.00061) | EXCLUDE | — |
| SB046 | R064 citing 111 | [Change And Cover: Last-Mile, Pull Request-Based Regression Test Augmentation](https://doi.org/10.1145/3744916.3787768) | INCLUDE | INCLUDE |
| SB047 | R064 citing 112 | [On the Flakiness of LLM-Generated Tests for Industrial and Open-Source Database Management Systems](https://doi.org/10.1145/3786583.3786919) | UNSURE | EXCLUDE IC-P |
| SB048 | R064 citing 114 | [MUATC: Multi-Agent Utilization to Augment Test Coverage](https://doi.org/10.1109/APSEC66846.2025.00028) | INCLUDE | UNSURE IC-E? |
| SB049 | R064 citing 115 | [From Heuristics to Intelligence: Large Language Model-Driven Test Case Generation](https://doi.org/10.1109/MC.2025.3609478) | UNSURE | UNSURE IC-E? |
| SB050 | R064 citing 116 | [Large Language Models for Unit Test Generation: Achievements, Challenges, and Opportunities](https://doi.org/10.48550/arXiv.2511.21382) | UNSURE | EXCLUDE IC-T |
| SB051 | R064 citing 119 | [Nexus: Execution-Grounded Multi-Agent Test Oracle Synthesis](https://doi.org/10.48550/arXiv.2510.26423) | UNSURE | EXCLUDE IC-T |
| SB052 | R064 citing 122 | [UnitTenX: Generating Tests for Legacy Packages with AI Agents Powered by Formal Verification](https://doi.org/10.48550/arXiv.2510.05441) | INCLUDE | INCLUDE |
| SB053 | R064 citing 127 | [A Review of Large Language Models for Automated Test Case Generation](https://doi.org/10.3390/make7030097) | UNSURE | EXCLUDE IC-E |
| SB054 | R064 citing 128 | [Learning to Generate Unit Test via Adversarial Reinforcement Learning](https://doi.org/10.48550/arXiv.2508.21107) | EXCLUDE | — |
| SB055 | R064 citing 129 | [TestWeaver: Execution-aware, Feedback-driven Regression Testing Generation with Large Language Models](https://doi.org/10.1145/3744916.3787805) | INCLUDE | INCLUDE |
| SB056 | R064 citing 131 | [Hallucination to Consensus: Multi-Agent LLMs for End-to-End JUnit Test Generation](https://doi.org/10.1145/3803418) | INCLUDE | INCLUDE |
| SB057 | R064 citing 134 | [Design choices made by LLM-based test generators prevent them from finding bugs](https://doi.org/10.48550/arXiv.2412.14137) | UNSURE | EXCLUDE IC-T |
| SB058 | R064 citing 144 | [Unit Test Case Generation using Large Language Models for Students in Computer Programming](https://doi.org/10.21203/rs.3.rs-8822709/v1) | UNSURE | EXCLUDE IC-T |
| SB059 | R064 citing 145 | [When Generative AI Writes Test Cases: Scenario-Driven Evaluation of Generated Tests](https://doi.org/10.21203/rs.3.rs-9238547/v1) | UNSURE | EXCLUDE IC-T |
| SB060 | R064 citing 146 | [Beyond Heuristics? Rethinking Targeted Unit Test Generation in the Era of LLM Agents](https://doi.org/10.4230/lipics.esem.2026.47) | UNSURE | INCLUDE |
| SB061 | R038 ref. 9 | [CodaMosa: Escaping Coverage Plateaus in Test Generation with Pre-trained Large Language Models](https://doi.org/10.1109/ICSE48619.2023.00085) | INCLUDE | INCLUDE |
| SB062 | R038 ref. 16 | [Evaluating and Improving ChatGPT for Unit Test Generation](https://doi.org/10.1145/3660783) | INCLUDE | INCLUDE |
| SB063 | R038 ref. 18 | [A3Test: Assertion-Augmented Automated Test case generation](https://doi.org/10.1016/j.infsof.2024.107565) | UNSURE | UNSURE IC-I? |

</details>

### Round 1 (same IC/EC, title + abstract + metadata)

Of 61 records, **21 were INCLUDE, 36 UNSURE and 4 EXCLUDE**. SB006, SB017 and SB054 failed IC-P. SB045 failed IC-I. The other 57 advanced.

The 36 UNSURE records break down as IC-T? (19), IC-P? (7), IC-I? (5), IC-E? (4) and EC-O? (1). SB039, SB042, SB049 and SB053 carried IC-E? early. Their Round 1 decisions stayed UNSURE, so they advanced to the numerical evidence check.

### Round 2 (full text)

| Round 1 decision | Entered Round 2 | INCLUDE | UNSURE | EXCLUDE |
|---|---:|---:|---:|---:|
| INCLUDE | 21 | 15 | 6 | 0 |
| UNSURE | 36 | 2 | 10 | 24 |
| **Snowball total** | **57** | **17** | **16** | **24** |

**Exclusions and open decisions**

| Decision | Code | Count | Records |
| --- | --- | ---: | --- |
| EXCLUDE | IC-T | 19 | SB004, SB005, SB009, SB010, SB011, SB013, SB016, SB020, SB024, SB025, SB028, SB032, SB033, SB040, SB050, SB051, SB057, SB058, SB059 |
| EXCLUDE | IC-P | 2 | SB030, SB047 |
| EXCLUDE | EC-S | 2 | SB031, SB036 |
| EXCLUDE | IC-E | 1 | SB053 |
| UNSURE | IC-E? | 9 | SB008, SB012, SB014, SB029, SB039, SB042, SB043, SB048, SB049 |
| UNSURE | IC-P? | 4 | SB018, SB026, SB027, SB035 |
| UNSURE | IC-I? | 3 | SB007, SB019, SB063 |

The workbook classified 19 records as preprint-only on 2026-12-11. Recheck publication status before finalising IC-T. SB031 and SB036 were three pages each. SB053 was a review without its own numerical experiment.

**Borderline decisions** — SB044 and SB060 moved from UNSURE to INCLUDE. The project lead still needs to confirm the scope of combined code and test generation for SB044 and bug-reproduction testing for SB060. SB007 and SB063 raise the model-equivalence question for CodeT5 and PLBART. SB026 requires a check of whether the study generates tests or analyses existing ones.

### Snowballing summary (Step 8)

| Stage | OpenAlex | Snowballing | Total |
|---|---:|---:|---:|
| Rows in file 01 | 136 | 61 | 197 |
| Duplicates removed from file 01 | 5 | 0 | 5 |
| Screened in Round 1 | 131 | 61 | 192 |
| Excluded in Round 1 | 27 | 4 | 31 |
| Entered Round 2 | 104 | 57 | 161 |
| Excluded in Round 2 | 7 | 24 | 31 |
| UNSURE in Round 2 | 70 | 16 | 86 |
| **Included so far** | **27** | **17** | **44** |

The 28 duplicate snowball entries were filtered out before the 61 additions reached file 01. The full selection reconciles as 197 − 5 − 31 − 31 − 86 = **44**.

## 9. Updates

### 2026-12-07 – OpenAlex export

The saved String A export contains 136 records. The provisional planning text in the earlier log predates the completed export.

### 2026-12-10 to 2026-12-11 – Snowballing and screening

Sheet `5_Nhat_ky_B7_B8` of the OpenAlex workbook (`OpenAlex_03_final_included_va_snowball_R064`, 2026-12-11) records the R064 search, the addition of R038 and the two duplicate corrections. Its four title lists account for 215 entries. The screening sheets retain the detailed reasons and extraction notes.

### 2026-12-14 – Record and retrieval checks

- File 02 contains exactly the 192 retained IDs from file 01. File 03 contains exactly the 161 Round 1 INCLUDE and UNSURE IDs. All 161 Round 2 decisions match the workbook.
- The 44 included IDs match [papers/manifest.csv](papers/manifest.csv). The [independent crosscheck](crosscheck.md) for R038, R064 and SB056 remains open.
- AI-assisted checks used ChatGPT for CSV reconciliation, DOI and title matching, and targeted source searches by title or DOI. The checks asked whether the cited versions and numerical results could be located. Sections 6 and 8 record the retrieval outcomes and source links. No screening decision changed, and no new database or snowball run was added.
- The 86 pending decisions comprise 37 IC-T?, 35 IC-E?, 7 IC-P?, 6 IC-I? and 1 IC-L?. Changes to these decisions require a corresponding update to the screening files and PRISMA counts.

### 2026-12-15 – Targeted source checks for the individual research gap

ChatGPT assisted with targeted web searches, comparison of original tables and methods, arithmetic and drafting. The question was whether a study already compares one prompt with JaCoCo-guided JUnit generation on fixed CodeNet solutions for both target models, and whether its design can distinguish feedback from additional generation. This was a supplementary check for RBL-2 after the planned search window. The original database export, selection decisions, snowballing and PRISMA counts remain unchanged.

Selected queries, in addition to title and DOI lookups for the cited studies, were

- `"CodeNet" "JUnit" "JaCoCo" LLM Java branch coverage test generation feedback single-shot Claude GPT iterative experimental studies prompt 2026 results`
- `Java automated test generation iterative prompting unit tests feedback branch coverage "uncovered" no feedback same budget JUnit one-shot Llama ChatGPT Claude comparison ablation 2026 feedback generation`
- `"TestForge: Benchmarking LLM-Based Test Case Generation" 10.1109/SANER67736.2026.00014 Marco Vieira IEEE test code dataset`
- `"YATE: The Role of Test Repair" DOI "2026" 2507.18316 site:conf.researchr.org OR site:dblp.org OR site:arxiv.org OR site:dl.acm.org`
- `Inozemtseva Holmes Coverage Is Not Strongly Correlated with Test Suite Effectiveness Java control size paper 2014 pdf`

| Source examined | Disposition and reason |
|---|---|
| Existing INCLUDE studies | The [source excerpts](rq-check.md#22-evidence-for-the-gap-statements) support the task and model limitations. The [comparison notes](rq-check.md#14-priority-counterevidence-nine-include-with-3-broad-flags) distinguish single prompts, repair and iterative coverage. R038's inconsistent baseline label and R064's unverified Table 5 attribution remain visible. |
| [Gu et al., Panta, Table 3](https://arxiv.org/pdf/2503.13580v2#page=8) and [CogPath](https://doi.org/10.1109/SCAM71261.2026.00009) | Panta is external comparison evidence from [Phạm Duy Hải’s review](../../PhamDuyHai/SLR/evidence-table.md), R135. It reports both basic iteration and a coverage variant. CogPath is R049 there and R065 here. R065 remains UNSURE (IC-E?) for team reconciliation. |
| [SANER TestForge benchmark](https://conf.researchr.org/details/saner-2026/saner-2026-papers/38/TestForge-A-Benchmarking-Framework-for-LLM-Based-Test-Case-Generation) and [CodeNet](https://arxiv.org/pdf/2105.12655v2#page=6) | Background on previous JUnit generation and sampling. The exact 100 problem and submission IDs remain to be checked. [R134](https://arxiv.org/abs/2503.14713) is a distinct TestForge agent paper and stays UNSURE (IC-T?). |
| [YATE, Table 6](https://arxiv.org/pdf/2507.18316v1#page=8) | Candidate counterexample for coverage augmentation. R007 retains its recorded EXCLUDE decision (IC-T). |
| [Inozemtseva and Holmes, ICSE 2014](https://www.cs.ubc.ca/~rtholmes/papers/icse_2014_inozemtseva.pdf#page=1), [JaCoCo counters](https://www.jacoco.org/jacoco/trunk/doc/counters.html) and [report schema](https://github.com/jacoco/jacoco/blob/master/org.jacoco.report/src/org/jacoco/report/xml/report.dtd#L59-L78) | Methodological background only. The article predates the search window. The documentation defines the metric and the information available by source line. |

The [revised synthesis](rq-validation.md#5-gaps-and-the-rq-that-fills-them) gives differences in percentage points calculated from the published percentages. The [analysis plan](rq-check.md#24-estimates-and-interpretation) is proposed work. Independent human verification and the pilot remain pending. No new inclusion, reviewer approval or experimental result is recorded.

### 2026-12-15 – Secondary analysis and comparator checks

**Question.** In previously reported Java experiments, does a coverage-guided workflow retain its advantage when the comparator can also make further attempts? This check extends the individual RBL-2 interpretation of the literature. It reuses public data and leaves the original search window and screening decisions intact.

**Retrieval.** ChatGPT assisted with targeted searches, reading published methods and tables, and drafting. The searches included the following queries, plus exact title and identifier checks for R038, R064, R103, R007, R054, SB015 and the SANER TestForge paper.

- `Panta ICSE LLM Test Generation via Iterative Hybrid Program Analysis Gu github Defects4J replication package Zenodo ablation`
- `"coverage feedback" "branch coverage" "unit test generation" iterative "coverage-guided" matched budget iterative baseline without feedback Java coverage ablations LLM unit tests site:arxiv.org`
- `"Seed&Steer" "Branch" unit test Java LLM test generation missed branch coverage budget JUnit author artifact download pdf`
- `"TestForge" "Priyam Shah" IBM CodeNet github Testforge dashboard dataset Khadloya SANER files test data original paper Zenodo`

**Data and checks.** The [Panta replication package](https://github.com/PANTA-TestAutomation/Panta/tree/e8e0c679263b27b9e5bf590110827f4beadc52ce) was selected because it contains one-pass, basic iterative and coverage-guided scores on the same Java classes. Python calculations matched the 130 keys in `coverage_statistics.csv` and `class_list.csv`, checked column definitions against the authors’ parser and reproduced the four overall branch means in [Table 3](https://arxiv.org/pdf/2503.13580v2#page=8) at the printed precision. The [reproduction notes and code](rq-check.md#25-secondary-analysis-of-panta) document all derived contrasts. No generation run was repeated.

**Disposition.** The external Panta results inform GAP-C. R054 distinguishes static hints from measured feedback and stays UNSURE (IC-T?). R007 remains excluded (IC-T) and its inconsistent configuration labels are [flagged for verification](rq-check.md#23-counterevidence-and-limits-of-inference). R064 informs the distinction between generated functions and API calls. For CodeNet, the [SANER program](https://conf.researchr.org/details/saner-2026/saner-2026-papers/38/TestForge-A-Benchmarking-Framework-for-LLM-Based-Test-Case-Generation) establishes previous JUnit use. The group's exact sample remains unverified. No additional paper was admitted and the independent crosscheck remains open.
