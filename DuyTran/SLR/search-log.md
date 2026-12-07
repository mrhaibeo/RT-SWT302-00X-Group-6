# Search log — Duy Trần

Current assigned source: Semantic Scholar — https://www.semanticscholar.org/
Status: not executed. Read [shared query](../../team-synthesis/search-string.md), [IC/EC](../../team-synthesis/ie_criteria.md), [protocol](../../team-synthesis/review-protocol.md).

## Common conceptual query
```text
("unit test" OR "unit testing" OR "unit test generation" OR "test case generation" OR JUnit) AND ("large language model" OR "large language models" OR LLM OR LLMs OR ChatGPT OR Claude OR GPT OR "AI-generated tests") AND ("branch coverage" OR "code coverage" OR "test coverage" OR "coverage feedback" OR "uncovered branch" OR "uncovered branches" OR JaCoCo)
```
## Source-specific search plan (not yet validated)
Semantic Scholar web search does not reliably execute long nested Boolean strings with parentheses. Following protocol guidelines for Semantic Scholar, the conceptual query is decomposed into 5 focused subqueries combining one exact term/phrase from each P, I, and O block without parentheses, to be executed separately and deduplicated upon merging:
Common conceptual query (not a claim of native syntax):
```text
"unit test generation" "large language model" "branch coverage"

"unit testing" LLM "coverage feedback"

"test case generation" ChatGPT "code coverage"

JUnit Claude "uncovered branch"

"unit test" "large language models" JaCoCo
```

## Execution log
| Date/time | Exact query | Collection/filters | Count | Export filename | Status |
|---|---|---|---:|---|---|
| Pending | "unit test generation" "large language model" "branch coverage" | Pending | — | SLR_SemanticScholar.csv | Not executed |
| Pending | "unit testing" LLM "coverage feedback" | Pending | — | SLR_SemanticScholar.csv | Not executed |
| Pending | "test case generation" ChatGPT "code coverage" | Pending | — | SLR_SemanticScholar.csv | Not executed |
| Pending | JUnit Claude "uncovered branch" | Pending | — | SLR_SemanticScholar.csv | Not executed |
| Pending | "unit test" "large language models" JaCoCo | Pending | — | SLR_SemanticScholar.csv   | Not executed |

## Snowballing
| Seed ID | Direction | Candidate DOI/title | Date | Decision | Reason |
|---|---|---|---|---|---|

No actual searches or snowballing results recorded yet.

## Source amendment — 2026-12-07

## Current source assignment — 2026-12-07 (protocol v0.5)
