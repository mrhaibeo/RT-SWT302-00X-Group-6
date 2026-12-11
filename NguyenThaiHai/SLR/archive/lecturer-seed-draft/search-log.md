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
