# Search log — Nguyen Thai Hai / OpenAlex

## Update 2026-12-11
Source: user-supplied workbook OpenAlex_03_final_included_va_snowball_R064.,.xlsx; sheet 5_Nhat_ky_B7_B8. Decisions copied from workbook, not a new independent review.

OpenAlex export 2026-12-07: 136 records. Query recorded in original CSV. Search field/endpoint and approval of revised common query still require verification; do not retroactively claim String B was used.

### Snowballing
R064 CoverUp DOI 10.1145/3729398, selected 2026-12-10, near_rq I C O, 149 citations and 44 references on Semantic Scholar (user supplied API screenshot); official publication 2025; 74.5 citations/year. R038 LLM-Test DOI 10.63090/IJITRS/3139.3209.0022, selected as second seed 2026-12-11 per workbook's report of lecturer request; near_rq P I C O, only 1 citation, exception to 10–200 condition. No further snowballing from candidates.

| Seed | Round | Direction | Skimmed | Added to 01 | Round 2 INCLUDE | Round 2 UNSURE |
|---|---:|---|---:|---:|---:|---:|
| R064 | 1 | Backward | 44 | 6 | 3 | 0 |
| R064 | 1 | Forward | 149 | 52 | 12 | 15 |
| R038 | 1 | Backward | 21 | 3 | 2 | 1 |
| R038 | 1 | Forward | 1 | 0 | 0 | 0 |
| Total | | | 215 | 61 | 17 | 16 |

R064: Semantic Scholar Graph API; forward year >=2020, 2 unknown-year records retained for title skim. R038: PDF bibliography 21 (Semantic Scholar lists 7), forward Semantic Scholar/OpenAlex 1. SB041 preprint duplicate of SB015; SB034 companion tool paper treated as duplicate of R004, PL confirmation pending. R038 forward citation already R082. SB061–SB063 added from R038 backward. Keep provenance and do not repeat snowballing.

Round 1 snowballing: 21 INCLUDE / 36 UNSURE / 4 EXCLUDE. Round 2: 17 INCLUDE / 16 UNSURE / 24 EXCLUDE. Combined counts in prisma-flow.md. Preserve IC/EC; no EC-A based solely on failed retrieval. 19 snowball IC-T exclusions in supplied workbook need final publication check; SB044/SB060 need PL scope confirmation. Some Round 1 UNSURE codes in workbook refer to full-text criteria (IC-E?, EC-S, EC-N); preserve as supplied for audit, reconcile with PL rather than silently changing decisions. Some UNSURE reasons are blank in supplied workbook. Source workbook contains full abstract enrichments, detailed reasons, title-skim lists and trial crosscheck. This GitHub update is a screening/traceability projection from earlier CSV snapshots and exact latest decision codes, not a byte-for-byte copy of all enriched workbook cells. No independent validation implied.

## Previous log (historical; superseded where applicable)

# Search log — Nguyen Thai Hai

Status: preparation, not executed. Current assignment: OpenAlex — https://openalex.org/. Previous ACM DL plan retained below for audit. The existing 20-item list is lecturer-provided seed material, not the output of the queries below.

## Shared RQ
Trên 100 bài toán Java thuộc IBM CodeNet, khi ChatGPT và Claude sinh test JUnit 5, prompt có phản hồi nhánh chưa phủ từ JaCoCo có branch coverage cao hơn prompt một lần không có phản hồi không?

## Common query v0.2
```text
("unit test" OR "unit testing" OR "unit test generation" OR "test case generation" OR JUnit) AND ("large language model" OR "large language models" OR LLM OR LLMs OR ChatGPT OR Claude OR GPT OR "AI-generated tests") AND ("branch coverage" OR "code coverage" OR "test coverage" OR "coverage feedback" OR "uncovered branch" OR "uncovered branches" OR JaCoCo)
```

## Syntax adaptation plans (same P/I/O and synonyms)
### ACM Digital Library
https://dl.acm.org/search/advanced — select ACM Full-Text Collection (proposed), use query below in one search field (e.g. All fields) and inspect Edit Query syntax after submission. Save actual collection and executed syntax. Guidance: https://library-guides.ucl.ac.uk/ACM-Digital-Library/editing-searches
```text
("unit test" OR "unit testing" OR "unit test generation" OR "test case generation" OR JUnit) AND ("large language model" OR "large language models" OR LLM OR LLMs OR ChatGPT OR Claude OR GPT OR "AI-generated tests") AND ("branch coverage" OR "code coverage" OR "test coverage" OR "coverage feedback" OR "uncovered branch" OR "uncovered branches" OR JaCoCo)
```
### IEEE Xplore
https://ieeexplore.ieee.org/search/advanced/command — Command Search, metadata default; confirm search scope. Guidance: https://ieeexplore.ieee.org/Xplorehelp/searching-ieee-xplore/search-examples
```text
("unit test" OR "unit testing" OR "unit test generation" OR "test case generation" OR JUnit) AND ("large language model" OR "large language models" OR LLM OR LLMs OR ChatGPT OR Claude OR GPT OR "AI-generated tests") AND ("branch coverage" OR "code coverage" OR "test coverage" OR "coverage feedback" OR "uncovered branch" OR "uncovered branches" OR JaCoCo)
```
### Scopus (conditional alternative to OpenAlex only if school access confirmed; not assigned)
https://www.scopus.com/search/form.uri?display=advanced — Advanced Search, title/abstract/keywords. Guidance: https://www.elsevier.support/scopus/answer/how-can-i-best-use-the-advanced-search
```text
TITLE-ABS-KEY(("unit test" OR "unit testing" OR "unit test generation" OR "test case generation" OR JUnit)) AND TITLE-ABS-KEY(("large language model" OR "large language models" OR LLM OR LLMs OR ChatGPT OR Claude OR GPT OR "AI-generated tests")) AND TITLE-ABS-KEY(("branch coverage" OR "code coverage" OR "test coverage" OR "coverage feedback" OR "uncovered branch" OR "uncovered branches" OR JaCoCo))
```

These are prepared query variants, not verified successful native searches. Search field scopes may differ across databases; record this limitation. Do not change terms without shared approval.

## Execution log
| Date/time | Reviewer | Database | Query/version | Filters/collection | Results | Export | Status |
|---|---|---|---|---|---:|---|---|
| Pending | Nguyen Thai Hai | OpenAlex | v0.2 | Pending | — | — | Not executed |

## Snowballing
| Seed ID | Direction | Candidate DOI/title | Date | Decision | Reason |
|---|---|---|---|---|---|
No confirmed snowballing outcomes yet.

## Team allocation update (07/12/2026)
Five sources allocated in [work-allocation.md](../../team-synthesis/work-allocation.md). ACM DL remains the proposed primary source for Nguyen Thai Hai. Independent evidence reviewer: Pham Duy Hai. Shared terms unchanged; native search pending.

## Source allocation amendment — 2026-12-07
ACM DL assignment unchanged. See team-synthesis/ie_criteria.md for corrected four primary sources and supplementary sources. Use actual search date and exact query; preliminary exports must not be represented as formal post-freeze searches.

## Current source assignment — 2026-12-07 (protocol v0.5)
Previous plan: ACM Digital Library. New assignment: OpenAlex — https://openalex.org/. Use unchanged common P/I/O terms; verify native syntax and log exact submitted query, date, filters, counts and exports. Earlier query plans retained for audit; do not run them as current assignment. Existing records retain actual source and reviewer; do not relabel or transfer without evidence. No new search performed by this commit.

