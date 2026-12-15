# search-log.md – Semantic Scholar, SP27-W5-05

|Item|Value|
|-|-|
|Researcher|\[to fill: name of the member]|
|Source|Semantic Scholar (semanticscholar.org), the source assigned to this member|
|RQ|On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?|
|IC/EC|`ie\_criteria\_FINAL.md` (FINAL), the same version for Round 1, Round 2 and snowballing|
|Last updated|2026-12-15|

## 1\. Search runs

One run, made on 2026-12-10 (retrieved at 07:07 UTC, the `Retrieved At` value of every record). The string has 3 blocks, P AND I AND O, with no C block. The records were collected with the `Source` and `Search Query` columns filled for all of them.

|Run|Date|String|Results on Semantic Scholar|Recorded|Record file|
|-|-|-|-|-|-|
|1|2026-12-10|String A (used for the record set)|100|100|`01\_all\_records.csv` (sheet `v1\_screening`)|

String A (verbatim; identical to the `Search Query` column of every record):

```
("unit test" OR "unit testing" OR "unit test generation" OR "test case generation" OR JUnit) AND ("large language model" OR "large language models" OR LLM OR LLMs OR ChatGPT OR Claude OR GPT OR "AI-generated tests") AND ("branch coverage" OR "code coverage" OR "test coverage" OR "coverage feedback" OR "uncovered branch" OR "uncovered branches" OR JaCoCo)
```

\[to fill by the researcher: search interface used (web or API), whether any year or field-of-study filter was set, and the export file name.]

## 2\. Changes to the search

No change to String A is recorded after the run of 2026-12-10: no second string, no extra source, and no change to IC/EC. \[Researcher to confirm, and to add the lecturer's approval date for the string if there was one.]

## 3\. Record set and deduplication

* Record set: the 100 records of the run, in the sheet `v1\_screening` (one row per record). For every record, `Source` = Semantic Scholar, `Search Query` = String A and `Retrieved At` = 2026-12-10.
* Deduplication (EC-D): 100 records before, 100 after. EC-D: 0 records.
* One-minute check (empty cells):

|Column|Empty in the record set|Note|
|-|-|-|
|DOI|3|\[to fill: how these 3 were handled]|
|Abstract|1|\[to fill: how this record was handled in Round 1]|
|Venue|1||
|Year|0|2020: 1, 2023: 7, 2024: 25, 2025: 48, 2026: 19 (all ≥ 2020)|

* Abstract source: Semantic Scholar 97, OpenAlex 1, OpenAlex by title match 1, none 1.

## 4\. Round 1 – title + abstract + metadata (sheet `v1\_screening`)

* Order: IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I.
* Records screened: 100.
* First pass: INCLUDE 50 | UNSURE 25 | EXCLUDE 25. The original decision of each changed row is kept in the column `v1\_before\_review`.
* UNSURE resolved (decision of the team): 25 records, each read again against the same IC/EC.

  * UNSURE → INCLUDE (goes to Round 2): 19 – IC-T? 16 (the abstract does not show whether the paper is published), IC-I? 2, IC-L? 1.
  * UNSURE → EXCLUDE in Round 1: 6 – EvoGPT (IC-T); Automation of Test Skeletons Within Test-Driven Development, ATCG, LLM-Enhanced Test Case Generation, CVeDRL, Enhancing Software Testing Efficiency with Generative AI (IC-P each).
* Final Round 1: INCLUDE 69 | UNSURE 0 | EXCLUDE 31 (EC-O 15, IC-P 13, IC-I 2, IC-T 1).
* Records entering Round 2: 69.

## 5\. Round 2 – full text (sheet `v2\_screening`)

* Order: IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I → IC-E → EC-S → EC-N.
* Records: 69. Full text read: 66; full text not in `fulltext.zip` (EC-A): 3.
* INCLUDE 51 | EXCLUDE 18 (IC-T 12, EC-A 3, IC-E 1, IC-I 1, EC-S 1) | UNSURE 0.
* 12 of the 18 EXCLUDE records were UNSURE in the first full-text pass and were changed to EXCLUDE by the decision of 2026-12-14 (no UNSURE is left): IC-T 8, EC-A 3, IC-I 1. The reason of each is in the column `v2\_notes`; the sheet `Summary` (Round 3) counts them.
* IC-T 12: AthenaTest (Unit Test Case Generation with Transformers), Parameter-Efficient Fine-Tuning, YATE, PolyTest (Unify and Triumph) – each checked on the arXiv page (no journal reference) and a web search; and, from the UNSURE group, LLM-based Unit Test Generation via Property Retrieval, The Potential of LLMs in Automating Software Testing, Impact of Code Context and Prompting Strategies, Evaluating LLM-Based Test Generation Under Software Evolution, LLM vs. Human Unit Tests, SPARC, Multi-Agent LLM Collaboration for Unit Test Generation, ATTest – arXiv version only, no venue in the PDF and no published version found.
* EC-A 3: LLM-enhanced evolutionary test generation for untyped languages; Prompt engineering in LLMs for automated unit test generation; Evaluating the Effectiveness and Cost-Efficiency of Large Language Models (SBQS; IC-L could not be checked). See section 6.
* Other exclusions: IC-I – Improving the Readability of Automatically Generated Tests (EvoSuite writes the tests, the LLM only renames them; the team decided on IC-I); IC-E and EC-N – A Review of Large Language Models for Automated Test Case Generation (the tables only summarise other studies); EC-S – QAagent (AAAI 2025 student abstract, 3 pages).
* Decision notes for borderline records:

  * TELFOR 2024 (multi-agent system, MBPP): exactly 4 pages, so EC-S does not apply.
  * MuTAP: the venue (Information and Software Technology 171) was confirmed from papers that cite it; the PDF is the preprint.
  * TESTEVAL: the NAACL 2025 venue was confirmed from citations in other papers; the PDF is arXiv v2. TestGenEval: the PDF states "Published as a conference paper at ICLR 2025".
  * TestBench: the PDF is arXiv v1, and the published version is in Frontiers of Computer Science (DOI 10.1007/s11704-025-50078-9); citations should use the journal version.
  * UnitTenX: the PDF states the workshop GeCoIn@ECAI 2025; it is accepted as a named workshop (to be confirmed by the lecturer).
  * What Inputs Drive Effective LLM-Based Unit Test Generation: the PDF is the author version "accepted for publication" in IEEE Software.
  * RTED (type errors): the output is unit test code, so EC-O (category 2) does not apply.
  * DiffuTester: Semantic Scholar gives 2026 (EMNLP); the arXiv number is 2509.24975.
* Full-text files read: 66 PDFs in `fulltext.zip`, of which 41 have an arXiv file name (arXiv versions, some of them preprints of papers that are published; the published DOI is used for citation) and 25 are other files (publisher versions or author versions).

## 6\. Full-text retrieval (Step 5)

Format: record | methods tried | date.

### EC-A (3 records)

These 3 records had no full text in `fulltext.zip` and were excluded with EC-A by the decision of 2026-12-14 (before that, they were UNSURE).

|record|methods tried|date|
|-|-|-|
|LLM-enhanced evolutionary test generation for untyped languages|not in `fulltext.zip`; \[to fill: publisher page, arXiv title search, web search by title, other access]|2026-12-14|
|Prompt engineering in LLMs for automated unit test generation: a large-scale study|not in `fulltext.zip`; \[to fill: methods tried]|2026-12-14|
|Evaluating the Effectiveness and Cost-Efficiency of Large Language Models in Automated Unit Test Generation|not in `fulltext.zip`; \[to fill: methods tried]|2026-12-14|

Step 5 requires the methods tried to be written down before EC-A is used; the third column above must be completed.

## 7\. PRISMA counts (Semantic Scholar, main part)

|Stage|Records|Counted from|
|-|-|-|
|Identified (String A)|100|search result|
|Duplicates removed (EC-D)|0||
|Screened in Round 1|100|rows of `v1\_screening`|
|Excluded in Round 1|31 (EC-O 15, IC-P 13, IC-I 2, IC-T 1)|EXCLUDE in `v1\_decision`|
|Sought for full text (Round 2)|69|rows of `v2\_screening`|
|Full text not obtained (EC-A)|3|EXCLUDE with code EC-A in `v2\_decision`|
|Full text assessed|66||
|Excluded after full-text reading|15 (IC-T 12, IC-E 1, IC-I 1, EC-S 1)|EXCLUDE in `v2\_decision`, codes other than EC-A|
|Included in the main part|51|INCLUDE in `v2\_decision`|

Check: 100 − 0 = 100; 100 − 31 = 69; 69 − 18 = 51 (18 = 3 EC-A + 15 after reading).

## 8\. Snowballing (Step 7) – one round from one seed

### Seed choice

The first snowballing started from TestART (DOI 10.1145/3844945). Its near\_rq is P I O in `v2\_screening`, but the full-text check found the feedback only at region/line level and the single-shot comparison unconfirmed, so it did not reach 3 of 4 elements strictly. The seed was changed to **Panta**. The records of the TestART round are kept only in the sheets `OLD\_TestART\_\*` and are not counted anywhere.

|Seed|near\_rq|evidence class|references|citations (Semantic Scholar)|note|
|-|-|-|-|-|-|
|Panta, LLM Test Generation via Iterative Hybrid Program Analysis (ICSE 2026, DOI 10.1145/3744916.3764553)|P I C O|Direct, with differences from the RQ|39|43|Java (Defects4J), JaCoCo line and branch coverage, a dynamic coverage-feedback loop, a baseline of the same LLM without iterations, repair or feedback; differences from the RQ: Defects4J and JUnit 4 instead of IBM CodeNet and JUnit 5, Llama 3.3 70B as the main model (Claude 3.5 Haiku among four LLMs) instead of ChatGPT and Claude|

### Snowballing table

Backward: the 39 entries of the reference list of Panta were skimmed by title. Forward: the 43 citing papers were taken from the Semantic Scholar API. The skimming of every entry is in the sheet `Snowball\_skim`. No AI tool was used for the decisions.

|Seed (DOI)|Round|Direction|Skimmed|Added to 01|Final include|
|-|-|-|-|-|-|
|10.1145/3744916.3764553|1|backward|39|11|5|
|10.1145/3744916.3764553|1|forward|43|35|8|

How the 82 entries were handled (82 = 39 + 43):

* Not added, already in the record set (EC-D): 15 – 7 backward and 8 forward.
* Not added after the title skim (outside the topic, before 2020, web pages or blogs, search-based tools without an LLM, and the seed itself): 21, all backward.
* Added: 46 (11 backward + 35 forward). Rows: sheet `Snowball\_v1`, with `Source` = snowball-back or snowball-fwd and `seed (DOI)` = DOI of Panta. Eight forward records reuse the Round-1 decision of the same study from the TestART round.

### Round 1 (same IC/EC, title + abstract + metadata)

* INCLUDE 16 | UNSURE 15 | EXCLUDE 15 (EC-O 10, IC-P 4, IC-T 1 – a master's thesis, TU Delft).
* Backward 11: INCLUDE 6, UNSURE 3, EXCLUDE 2. Forward 35: INCLUDE 10, UNSURE 12, EXCLUDE 13.
* 4 of 5 backward records without an abstract got one from the backward data (Libro → EXCLUDE IC-P; CAT-LM and On the Evaluation of LLMs in Unit Test Generation → INCLUDE; Atlas → UNSURE IC-I?). Retrieval-Based Prompt Selection has no abstract on Semantic Scholar and stays UNSURE IC-P?.
* 31 records go to Round 2 (INCLUDE + UNSURE).

### Round 2 (full text, 2026-12-11)

* 31 records in the sheet `Snowball\_v2`; 23 PDFs are in `fulltext\_snowball.zip` and 8 are not (EC-A).
* IC-T is used only when the PDF itself shows that the paper is not published (the word "Preprint", a submission to ICSE 2027, an ACM template with placeholders). An arXiv version that names no venue is treated like the main part and was excluded with IC-T by the decision of 2026-12-14.
* Result: INCLUDE 13 | EXCLUDE 18 | UNSURE 0. Codes: IC-T 8 (NEUROTESTGEN; LLMSuite for NLP libraries; What Survives the Next Model?; KITE; SCATE; TATG; CAT, Call-Chain-Aware; the survey on 178 works, Achievements, Challenges, and Opportunities), EC-A 8 (CodaMosa; CoverUp; Retrieval-Based Prompt Selection; CogPath; ReviewTestFuse; When Iterative Prompting Fails; a survey on prompt-engineering-based test generation; A Python Unit Test Generation Method Based on Fine-Tuned Language Models and Coverage), IC-I 1 (Atlas – an RNN encoder–decoder, not an LLM), EC-O 1 (Evaluating LLM-Based Regression Test Generation – the LLM writes inputs for parsers, not unit tests).
* The 13 included: TestGen-LLM at Meta; ChatUniTest; Code-Aware Prompting (SymPrompt); CAT-LM; On the Evaluation of LLMs in Unit Test Generation (backward: 5); Reconstructing Objects for Software Testing; Can Coding Agents Write and Transpile Unit Tests; STARS; ConUT; From Greedy Steps to Global Optimization (TestDecision); TestTailor; TAM-Eval; Navigating the Labyrinth (JUnitGenie) (forward: 8).
* Sources for the 8 EC-A records: see section 6; the methods tried must be added in the same way as for the main part.

### Snowballing summary (Step 8)

||Records|
|-|-|
|Added to 01|46|
|Excluded in Round 1|15 (EC-O 10, IC-P 4, IC-T 1)|
|Full text sought|31|
|Excluded in Round 2|18 (IC-T 8, EC-A 8, IC-I 1, EC-O 1)|
|Included from snowballing|13|
|Final included (main part 51 + snowballing 13)|64|

## 9\. Updates

### 2026-12-10 – search run and Round 1

String A run on Semantic Scholar: 100 records, no duplicate. Round 1: 69 INCLUDE, 31 EXCLUDE after the UNSURE records were resolved.

### 2026-12-11 – snowballing from Panta

Seed changed from TestART to Panta \[date of the change to be confirmed]; 46 records added to 01; Round 2 of the 31 snowball records read in full text on 2026-12-11.

### 2026-12-15 – near\_rq and evidence table

* `near\_rq` of the 51 main-part papers was cross-checked against the full texts (sheet `Round3\_near\_rq`); 15 rows differ from the column `near\_rq` in `v2\_screening` and are listed in `evidence-table.md`. The values must be corrected in both files together.
* Step 9: `evidence-table.md` (51 main-part rows read from full text; 13 snowballing rows filled from the screening notes until `fulltext\_snowball.zip` is read).

## 10\. Step 2 – search for recent strong papers (web search, not Semantic Scholar)

Purpose: find 2–3 of the strongest papers of the last 12 months (December 2025 – December 2026) on the same topic as the RQ, to add to the comparison in `rq-validation.md`. Order of choice: same problem and metric first, then venue or benchmark, then recency. Run on 2026-12-15.

|#|Date|Query|Result used|
|-|-|-|-|
|1|2026-12-15|`LLM unit test generation uncovered branch feedback JaCoCo Java branch coverage iterative 2026`|FeedbackLLM (arXiv 2605.01264v1, May 2026); NEUROTESTGEN and YATE found, both already screened as IC-T in `Snowball\_v2` / `v2\_screening`|
|2|2026-12-15|`ChatGPT Claude JUnit 5 test generation coverage feedback loop single-shot prompt branch coverage comparison`|no new paper; confirmed R042 (How well LLM-based test generation techniques perform with newer LLM versions?)|
|3|2026-12-15|`IBM CodeNet Java problems LLM test generation JUnit branch coverage`|no paper using CodeNet Java problems for test generation; only a code-generation benchmark (PROBE)|

Kept as a candidate: FeedbackLLM (C/Python, preprint, so IC-T and IC-P not met; used only for the comparison, not added to the included set). No change to the IC/EC.

