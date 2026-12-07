# Review protocol — SP27-W5-05

Version 0.5 | 07/12/2026 | DRAFT — chưa khóa (PL ngày 1)

## 1. Research question
Trên 100 bài toán Java thuộc IBM CodeNet, khi ChatGPT và Claude sinh test JUnit 5, prompt có phản hồi nhánh chưa phủ từ JaCoCo có branch coverage cao hơn prompt một lần không có phản hồi không?

EN: On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

## 2. PICOS
P: 100 Java problems, accepted reference solutions from the exact TestForge CodeNet subset. I: JaCoCo uncovered-branch feedback, up to two rounds. C: single-shot same initial prompt, no feedback. O: branch coverage measured on compilable suites and reference source. S: three repetitions per model/prompt/problem, paired Wilcoxon and effect size. Pilot 5–10 problems before final experiment.

## 3. One conceptual search string (P/I/O)
| Block | Meaning | Terms |
|---|---|---|
| P | Unit-test generation | ("unit test" OR "unit testing" OR "unit test generation" OR "test case generation" OR JUnit) |
| I | LLM-based generation | ("large language model" OR "large language models" OR LLM OR LLMs OR ChatGPT OR Claude OR GPT OR "AI-generated tests") |
| O | Coverage and feedback | ("branch coverage" OR "code coverage" OR "test coverage" OR "coverage feedback" OR "uncovered branch" OR "uncovered branches" OR JaCoCo) |

```text
("unit test" OR "unit testing" OR "unit test generation" OR "test case generation" OR JUnit) AND ("large language model" OR "large language models" OR LLM OR LLMs OR ChatGPT OR Claude OR GPT OR "AI-generated tests") AND ("branch coverage" OR "code coverage" OR "test coverage" OR "coverage feedback" OR "uncovered branch" OR "uncovered branches" OR JaCoCo)
```
Use OR between synonyms, AND between blocks. Feedback is represented in O; do not require JaCoCo, CodeNet, Java or Claude individually, as doing so would miss relevant prior work. Screen exact intervention during extraction. C is not mandatory in the retrieval string to avoid missing papers with implicit baseline. Lecturer cites Wohlin et al. (2024), §4.3 p.54; reference https://link.springer.com/book/10.1007/978-3-662-69306-3 ; exact page text not independently verified.

## 4. Sources and query adaptation
Primary sources per lecturer: IEEE Xplore, ACM DL, OpenAlex (Scopus only if institutional access confirmed), Semantic Scholar. Google Scholar is manual supplementary search, not counted as a primary database. arXiv is optional supplementary preprints, assigned to Tam; see ie_criteria.md for allocation. Same P/I/O terms and logic across sources, only field/syntax changes. Save exact executed query, collection, filters, date/time, count and export to each member search-log.md. Verify syntax in native UI and check seed retrieval (e.g. TestART/SymPrompt). No searches or counts fabricated.

## 5. Screening and extraction
Export all records with source, seed and DOI; deduplicate before screening; apply approved IC/EC; second reviewer crosschecks and documents disagreements; record PRISMA counts. Extract research problem, model, dataset, prompt, feedback, baseline, metric definition, results, limitations, gap, source location and verification level. Seed list of 20 lecturer items is distinct from database results. Snowball backward and forward, log seed and decision. Never invent evidence or page numbers.

## 6. Freeze gate
- [x] RQ shared and conceptual P/I/O draft prepared.
- [ ] Full names and member agreement confirmed; lecturer source table received.
- [ ] Fixed IC/EC table copied and four RQ-specific rows approved.
- [ ] Same query tested in each native database; actual syntax and results logged.
- [ ] Team agreement, date and commit SHA recorded; lock protocol before first formal search as required by lecturer. If searches occurred before approval, retain their actual timestamps and classify as preliminary; rerun formal search after approval, without backdating.

## 7. Amendments
| Version | Date | Change | Approval |
|---|---|---|---|
| 0.2 | 2026-12-07 | Common RQ, P/I/O blocks, proposed 3 databases, IC/EC draft | Pending |

| 0.3 | 2026-12-07 | Add five-member roster, individual SLR templates and proposed source/crosscheck assignments; search terms unchanged | Pending |

| 0.4 | 2026-12-07 | Align sources with lecturer table; no P/I/O keyword changes; record chronology honestly | Pending |

| 0.5 | 2026-12-07 | Reassign member databases; retain all four primary sources and common search terms | Group confirmation pending |

Current assignment: Phạm Duy Hải — IEEE Xplore; Nguyễn Thái Hải — OpenAlex; Nguyễn Minh Phúc — ACM Digital Library; Duy Trần — Semantic Scholar; Tâm — Google Scholar + arXiv (bổ sung). No prior records or actual search timestamps relabeled.
