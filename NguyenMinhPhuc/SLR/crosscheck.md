# Crosscheck — Nguyễn Minh Phúc (ACM Digital Library)

**Date:** 2026-12-15 · **Assigned reviewer:** Nguyễn Thái Hải (see [work allocation](../../team-synthesis/work-allocation.md)).  
**Status:** AI-assisted crosscheck prepared for Nguyễn Thái Hải; human verification/sign-off pending. This is not a blind second extraction: the first reviewer's CSV and evidence table were visible before the check. No agreement rate or kappa is claimed.

## 1. Scope and method

- Reconcile [all records](01_all_records.csv), [round 1](02_after_screening_v1.csv), [round 2](03_final_included.csv), [PRISMA](prisma-flow.md), [search log](search-log.md), [evidence table](evidence-table.md) and [team IC/EC](../../team-synthesis/ie_criteria.md).
- Review the six records originally assigned in this file, joining by DOI/title and original record ID rather than relying on filtered row positions. R001–R100 are original record IDs; original spreadsheet row number = ID number + 1.
- Verify publicly accessible primary full-text versions for TestART, HITS, TELPA and R083; consult official conference abstract for IntUT and publicly available author abstract for LegaTest. Repository PDF filenames were checked against the directory listing; the connector did not provide readable binary PDF contents, so the exact repository copies, page counts and LegaTest Tables 2–7 are not independently certified here.
- P = Java unit test experiment; I = coverage feedback loop; C = single-shot/no-feedback baseline (not simply any baseline); O = actual branch coverage results. Differences from exact CodeNet/JUnit 5/JaCoCo/ChatGPT+Claude RQ must be explicit. Proposed corrections do not alter Phúc's original screening data.

## 2. Independent evidence comparison (six assigned records)

| Record ID | Claim in original extraction | Evidence locator / source consulted | Reviewer | Verdict | Proposed correction | Date |
|---|---|---|---|---|---|---|
| R002 (row 3), TestART | INCLUDE; P I C O; Defects4J, JUnit 4, coverage feedback; branch result not extracted | [arXiv v6](https://arxiv.org/html/2408.03095v6), §§3.3.2, 4.1–4.3, 5.2–5.3; Fig. 5, Tables 3–4 | Nguyễn Thái Hải (AI-assisted draft) | Supported with corrections | P, I and O supported; C has a direct ChatGPT baseline in Table 4 but confirm its single-shot configuration before finalizing. Extract Defects4J total branch coverage 69.40% vs ChatGPT-3.5 43.10% (+26.30 pp), with repair 62.13%, repair + iteration 66.48%. Include HITS dataset and internal Java dataset. Do not attribute the entire gain solely to feedback (repair and prompt injection also change). | 2026-12-15 |
| R004 (row 5), HITS | INCLUDE; P C O (extension); no coverage feedback; results and model N/R | [arXiv v1](https://arxiv.org/html/2408.11324v1), §§4.1–4.2, Tables 4–5 | Nguyễn Thái Hải (AI-assisted draft) | Discrepancy in C; extraction incomplete | P O supported. Main baselines ChatUniTest, ChatTester, SymPrompt and EvoSuite do not establish a matched single-shot/no-feedback comparison. Use P O provisionally unless a qualifying baseline is identified. Model gpt-turbo-3.5-0125; branch coverage averages 48.12%, 27.07%, 18.20%, 25.10%, 38.46% respectively (HITS first); measured with JaCoCo. HITS vs EvoSuite +9.66 pp. Do not equate slicing with feedback. | 2026-12-15 |
| R013 (row 14), LegaTest | INCLUDE; P I C O; 66.95% line, 54.37% branch, 93.3% success; raw zero-shot GPT-5-mini in Table 7 | [DOI](https://doi.org/10.1145/3819237); [author abstract](https://www.researchgate.net/publication/407271826_Fusing_LLMs_and_Genetic_Algorithm_for_High-Quality_Unit_Test_Generation); repository file papers/14_LegaTest.pdf (listing only) | Nguyễn Thái Hải (AI-assisted draft) | Partially verified | Abstract corroborates P I O and the three reported values. C, exact model variants, JaCoCo, JUnit 5, Table 7 numbers and 35-page version still require direct PDF verification. Keep P I O as independently supported, C pending; retain candidate flag. GA + repair + feedback is not an isolated feedback experiment. | 2026-12-15 |
| R023 (row 24), IntUT | PENDING, awaiting full text; CSV assigns P O | [ICSE 2025 official abstract](https://conf.researchr.org/details/icse-2025/icse-2025-research-track/242/Test-Intention-Guided-LLM-based-Unit-Test-Generation), DOI 10.1109/ICSE55347.2025.00243; no row-24 PDF in directory listing | Nguyễn Thái Hải (AI-assisted draft) | Pending justified; coding correction | Normalize PENDING to UNSURE with explanation (e.g. IC-E? pending full-text); do not apply EC-A until retrieval attempts are exhausted and documented. Abstract reports Java industry projects and relative improvements in branch coverage (94%) and line coverage (49%), not absolute scores. Clear near_rq until V2 INCLUDE; keep provisional P/O in notes. | 2026-12-15 |
| R024 (row 25), TELPA | INCLUDE; I C O (extension); Java + Python; branch result N/R | [arXiv v2](https://arxiv.org/html/2404.04966v2), §§3.4, 4.1.2, 4.6–4.7, Tables 7–9; [ASE journal-first abstract](https://conf.researchr.org/details/ase-2025/ase-2025-journal-first-track/41/Advancing-Code-Coverage-Incorporating-Program-Analysis-with-Large-Language-Models) | Nguyễn Thái Hải (AI-assisted draft) | Discrepancy in P/C; extraction incomplete | P I O supported: four Defects4J Java projects (Table 7) and three internal Java projects (Table 9), besides Python. Table 7 branch 68.52% TELPA vs 62.68% EvoSuite (+5.84 pp); Table 9 69.71% vs 52.75% CHATTESTER (+16.96 pp). Main tool comparisons and component ablation are not a verified matched single-shot baseline; C unconfirmed. Keep extension/candidate flag, note intervention also uses program analysis and counterexamples. | 2026-12-15 |
| R083 (row 84), Capture/Replay | EXCLUDE (IC-E); three-page doctoral symposium, evaluation plan | [Published paper, TU Delft](https://repository.tudelft.nl/file/File_4050ab9d-f690-4cf0-ab96-5c1e8b8ecea5), printed pp. 261–263, §§3–4, p.262; [official doctoral symposium](https://conf.researchr.org/details/icse-2024/icse-2024-doctoral-symposium/9/Understandable-Test-Generation-Through-Capture-Replay-and-LLMs) | Nguyễn Thái Hải (AI-assisted draft) | Supported | Retain EXCLUDE; IC-E is appropriate if earlier scope criteria are met, EC-S secondary. The paper reports sample sizes for earlier RP1 work but no numerical experimental results in a table/figure for the LLM approach; RP2–4 largely prospective. Avoid claiming no prior study at all. | 2026-12-15 |

## 3. Crosscheck of screening and PRISMA

| Check | Recount from repository | Verdict / required action |
|---|---|---|
| Identification | 100 retained rows: ACM DL 92, arXiv 4, IEEE 3, worldscientific 1; all source=search | Matches PRISMA; not raw search hits. |
| Deduplication | EC-D=1; 99 unique | Matches; keep duplicate separate from V1 exclusions. |
| Round 1 | 56 INCLUDE, 44 EXCLUDE including EC-D; 43 actual V1 exclusions (IC-P 23, EC-O 9, IC-I 7, IC-T 4) | Counts reconcile. |
| Round 2 | 56 rows: 54 INCLUDE, 1 EXCLUDE (IC-E), 1 PENDING | Counts reconcile. PENDING is not final INCLUDE. Normalize status according to protocol after reviewer confirmation. |
| Evidence completeness | Evidence-table introduction describes a partial extraction of ten studies; CSV has 54 INCLUDE | Not sufficient to certify all included studies. Reconcile outdated evidence-table header (mentions 52 ACM INCLUDE / 42 remaining) with current CSV; join each included study by DOI/ID and supply complete evidence and verification status. |
| Search reproducibility | 47 exploratory queries; unified query not executed; raw hits/filters not recorded; no snowball records | Do not report completed unified search or snowballing. Preserve actual search dates and counts. |
| Traceability | Original 01 CSV contains record_id; V1/V2 TSV files lack explicit ID column | Add stable record_id and original row_no through DOI/title join; preserve decisions and verify duplicates manually. Files named .csv currently use tabs. |
| Evidence locators | Several entries list page counts / number of tables instead of exact result locator | Record paper version, page/section and table/figure number for every numerical claim. |

## 4. Resolution and follow-up

1. Phúc should review the proposed corrections for R002, R004, R013 and R024 and amend the evidence table and V2 coding only after confirming the cited versions and baseline definitions.
2. Keep R023 unresolved until the actual full text is obtained or retrieval exhaustion is documented in search-log.md. Reassess all IC/EC criteria; do not use abstract alone for final INCLUDE.
3. Preserve R083 exclusion and check earlier criteria order if necessary.
4. Complete the ten-field pilot extraction and compare each cell against original PDFs before signing off; the six-record review above is a targeted claim audit, not a completed blind three-paper/30-cell pilot.
5. Update evidence coverage for all 54 currently marked INCLUDE; reconcile PRISMA again if final decisions change. Escalate remaining disagreements to the PL per [review protocol](../../team-synthesis/review-protocol.md).

**Conclusion:** Screening arithmetic is consistent, but PICO coding and extraction completeness need correction. TestART, TELPA and LegaTest remain important near-RQ candidates; the current evidence does not establish that the exact team RQ has already been answered. No individual reviewer approval or all-paper verification is claimed.

**Human reviewer sign-off:** Pending Nguyễn Thái Hải. **Author response / resolution:** Pending Nguyễn Minh Phúc.

## 5. Prior self-check notes (retained from Phúc; not independently certified)

- `R013` (dòng 14): NotebookLM ghi 28 trang → PDF thật **35 trang** (đã sửa).
- `R033` (dòng 34): NotebookLM ghi 12 trang → PDF thật **13 trang** (đã sửa).
- `R041` (dòng 42): NotebookLM ghi FSE 2025 → PDF thật **ICSE 2026, 12 trang** (đã sửa).
- `R043` (dòng 44): NotebookLM ghi 28 trang → PDF thật **55 trang** (đã sửa).
- `R083` (dòng 84): NotebookLM ghi 12 trang có bảng → PDF thật **3 trang, doctoral symposium** → đã chuyển thành `EXCLUDE (IC-E)`.
- `R024` (dòng 25): NotebookLM 31 trang ↔ PDF thật **31 trang** (khớp).
