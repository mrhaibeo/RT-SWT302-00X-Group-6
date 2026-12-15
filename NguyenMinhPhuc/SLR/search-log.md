# Search log — Nguyễn Minh Phúc

Current assigned source: ACM Digital Library — https://dl.acm.org/search/advanced
Status: unified v0.5 Boolean query not executed yet; 47 exploratory/targeted queries executed on `2026-12-08` yielding 100 retained records in `01_all_records.csv`. Read [shared query](../../team-synthesis/search-string.md), [IC/EC](../../team-synthesis/ie_criteria.md), [protocol](../../team-synthesis/review-protocol.md).

## Common conceptual query
```text
("unit test" OR "unit testing" OR "unit test generation" OR "test case generation" OR JUnit) AND ("large language model" OR "large language models" OR LLM OR LLMs OR ChatGPT OR Claude OR GPT OR "AI-generated tests") AND ("branch coverage" OR "code coverage" OR "test coverage" OR "coverage feedback" OR "uncovered branch" OR "uncovered branches" OR JaCoCo)
```

## Prepared source-specific query
```text
("unit test" OR "unit testing" OR "unit test generation" OR "test case generation" OR JUnit) AND ("large language model" OR "large language models" OR LLM OR LLMs OR ChatGPT OR Claude OR GPT OR "AI-generated tests") AND ("branch coverage" OR "code coverage" OR "test coverage" OR "coverage feedback" OR "uncovered branch" OR "uncovered branches" OR JaCoCo)
```
Verify syntax/field selection in native interface. Record actual submitted query before screening.

## Execution log

> **Lưu ý trung thực:** Cột `Count` dưới đây ghi **số bài được giữ lại** (`retained`) vào `01_all_records.csv` (tổng `100` bản ghi: `92` ACM Digital Library, `4` arXiv, `3` IEEE, `1` worldscientific; gồm 1 bản trùng `EC-D` là `R017` trùng `R011`). Số kết quả thô (`raw hits`) và bộ lọc gốc chưa được ghi lại tại thời điểm tìm ngày `2026-12-08` nên để `N/R`.

| Date/time | Exact query | Collection/filters | Count | Export filename | Status |
|---|---|---|---:|---|---|
| Pending | `("unit test" OR "unit testing" OR "unit test generation" OR "test case generation" OR JUnit) AND ("large language model" OR "large language models" OR LLM OR LLMs OR ChatGPT OR Claude OR GPT OR "AI-generated tests") AND ("branch coverage" OR "code coverage" OR "test coverage" OR "coverage feedback" OR "uncovered branch" OR "uncovered branches" OR JaCoCo)` | ACM Digital Library (`dl.acm.org/search/advanced`, Pending) | — | — | Not executed |
| 2026-12-08T08:27:00.000Z | `mutation testing large language model generated tests` | ACM Digital Library (filters: N/R) | 7 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:49:00.000Z | `LLM test generation industrial deployment experience developers` | ACM Digital Library (filters: N/R) | 6 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T07:40:00.000Z | `JaCoCo uncovered-branch feedback prompt JUnit5 test generation` | ACM Digital Library (filters: N/R) | 5 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T07:40:00.000Z | `LLM unit test generation coverage-guided feedback uncovered branches` | ACM Digital Library (filters: N/R) | 5 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:49:00.000Z | `test oracle assertion generation large language models` | ACM Digital Library (filters: N/R) | 5 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:27:00.000Z | `LLM test generation uncovered branches iterative prompting Java` | ACM Digital Library (filters: N/R) | 4 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:49:00.000Z | `test smells quality of LLM-generated unit tests` | ACM Digital Library (filters: N/R) | 4 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T07:40:00.000Z | `CoverUp TELPA TestART coverage feedback` | ACM Digital Library (filters: N/R) | 3 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:27:00.000Z .. 2026-12-08T08:49:00.000Z | `JaCoCo coverage report LLM prompt test improvement` | ACM Digital Library (filters: N/R) | 3 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:49:00.000Z | `agent-based LLM unit test generation framework repair compilation errors` | ACM Digital Library (filters: N/R) | 3 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:49:00.000Z | `code coverage prediction large language models` | ACM Digital Library (filters: N/R) | 3 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:49:00.000Z | `large language models software testing survey roadmap` | ACM Digital Library (filters: N/R) | 3 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T04:23:00.000Z .. 2026-12-08T04:55:00.000Z | `Measuring the Influence of Incorrect Code on Test Generation` | ACM Digital Library (filters: N/R) | 2 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T07:40:00.000Z | `ChatGPT JUnit test generation branch coverage prompt` | ACM Digital Library (filters: N/R) | 2 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:27:00.000Z | `LLM unit test generation coverage feedback` | ACM Digital Library (filters: N/R) | 2 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:27:00.000Z | `ChatGPT unit test generation empirical study JUnit` | ACM Digital Library (filters: N/R) | 2 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:27:00.000Z | `EvoSuite versus LLM test generation comparison` | ACM Digital Library (filters: N/R) | 2 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:27:00.000Z .. 2026-12-08T08:49:00.000Z | `code coverage guided LLM fuzzing test generation feedback` | ACM Digital Library (filters: N/R) | 2 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:49:00.000Z | `ChatUniTest Defects4J LLM generated tests prompt adaptive` | ACM Digital Library (filters: N/R) | 2 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:49:00.000Z | `project-level class-level unit test generation LLM benchmark` | ACM Digital Library (filters: N/R) | 2 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:49:00.000Z | `LLM unit test generation student programming assignments education` | ACM Digital Library (filters: N/R) | 2 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:49:00.000Z | `mocking dependencies LLM unit test generation Mockito` | ACM Digital Library (filters: N/R) | 2 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:49:00.000Z | `LLM unit test generation C++ Go Rust empirical` | ACM Digital Library (filters: N/R) | 2 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:49:00.000Z | `data leakage benchmark contamination LLM test generation evaluation` | ACM Digital Library (filters: N/R) | 2 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:49:00.000Z | `GPT-4 open-source LLMs comparison unit test generation correctness coverage` | ACM Digital Library (filters: N/R) | 2 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:49:00.000Z | `Javadoc documentation context LLM test generation oracle` | ACM Digital Library (filters: N/R) | 2 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T02:29:00.000Z | `Requirements-Based Test Generation: A Comprehensive Survey` | ACM Digital Library (filters: N/R) | 1 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T03:15:00.000Z | `TestART: Improving LLM-based Unit Testing via Co-evolution of Automated Generation and Repair Iteration` | ACM Digital Library (filters: N/R) | 1 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T03:26:00.000Z | `Code-Aware Prompting: A Study of Coverage-Guided Test Generation in Regression Setting using LLM` | ACM Digital Library (filters: N/R) | 1 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T03:32:00.000Z | `HITS: High-coverage LLM-based Unit Test Generation via Method Slicing` | ACM Digital Library (filters: N/R) | 1 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T03:51:00.000Z | `From Scenario to Code: Structured Prompting for LLM-Based Unit Test Generation` | ACM Digital Library (filters: N/R) | 1 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T04:19:00.000Z | `"Do Coverage and Mutation Scores of LLM-Generated Test Suites Correlate With Their Effectiveness? (Replicability Study)"` | ACM Digital Library (filters: N/R) | 1 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T04:32:00.000Z | `Fusing LLMs and Genetic Algorithm for High-Quality Unit Test Generation` | ACM Digital Library (filters: N/R) | 1 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T04:49:00.000Z | `A Developer-Written Multi-variant Dataset and Benchmark Suite for Test Oracle Generation` | ACM Digital Library (filters: N/R) | 1 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T04:59:00.000Z | `Productive Coverage: Improving the Actionability of Code Coverage` | ACM Digital Library (filters: N/R) | 1 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:27:00.000Z | `benchmark LLM test case generation competitive programming Java` | ACM Digital Library (filters: N/R) | 1 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:49:00.000Z | `search-based software testing combined with LLM CodaMosa` | ACM Digital Library (filters: N/R) | 1 retained (raw hits: N/R) | `01_all_records.csv` | Executed (2026-12-08) |
| 2026-12-08T08:49:00.000Z | `test amplification LLM improve existing test suites` | ACM Digital Library (filters: N/R) | 1 retained (raw hits: N/R) | `01_
