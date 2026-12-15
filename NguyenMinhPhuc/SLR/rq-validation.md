## 5. Gaps and the RQ that fills them

Pool: 100 records → 56 passed V1 → 54 included after full text (B84 excluded by IC-E; B24 pending full text, so not counted). Paper IDs are `B` + Excel row number (B14 = row 14, PDF `14_...pdf`). Only 10 of the 54 were read from the PDF (B3, B4, B5, B7, B12, B14, B25, B34, B42, B44); the rest rely on abstracts/NotebookLM.

### 5.1 Gap table

| Limitation (short) | Papers stating it / evidence in this review | Remaining | Conclusion |
|---|---|---|---|
| Dataset & task transfer (project classes → fixed competitive-programming Java solutions) | B3 (Defects4J, JUnit 4), B14 (project classes), B25, B44 (Defects4J/SF110/CMD); B8 (IBM CodeNet, but no branch coverage, no feedback) | Paired difference on 100 fixed IBM CodeNet Java solutions with JUnit 5 | **GAP-D** |
| Model dependence & response to feedback (ChatGPT vs. Claude) | B3 (ChatGPT-3.5), B14 (DeepSeek and GPT), B44 (GPT); Claude appears only in B23, B50, B70 per NotebookLM (unverified) | Per-model paired gain over one-shot on the same Java solutions | **GAP-T** |
| Feedback bundled with repair / program analysis / search, rarely isolated | B3, B14, B25, B71 bundle feedback with repair, genetic search or program analysis; B30 (Python) and B42 (patch coverage) separate it | Gain from uncovered-branch feedback alone vs. one-shot, in Java | **GAP-C** |
| Branch coverage often not the measured outcome | B44 (JaCoCo without branch), B62 (line only), B80 (counts/time only); B48, B72 (line coverage, NotebookLM); 11 of 49 records with a NotebookLM branch entry are not "Có" | Branch coverage by JaCoCo as the single numeric outcome | **GAP-M** |

**Papers that compare with and without coverage feedback in this review:**

| Paper | Scope / comparator | Notes |
|---|---|---|
| B14 | Full method vs. zero-shot GPT-5-mini baseline (Table 7), also EvoSuite, ChatUniTest, UTGen | Feedback bundled with a genetic algorithm; Java, JUnit 5, JaCoCo (PDF read) |
| B42 (ChaCo) | Feedback loop vs. variant without feedback | Python; patch coverage, not branch (PDF read) |
| B30 | Direct generation vs. blind iteration vs. coverage-feedback iteration | Python; abstract/snippet only, PDF not read |
| B25 (TELPA) | Feedback with counterexample samples vs. baselines | Java + Python, branch coverage; feedback bundled with program analysis (PDF read) |

**Papers that try multiple models / systems but do not isolate this exact paired comparison:**
- B44: 4 LLMs × 5 prompt styles, but JUnit 4, no branch coverage and no coverage feedback loop.
- B3, B71: near_rq P I C O, but on Defects4J or project benchmarks, with feedback combined with repair or path constraints.

### 5.2 Gap statements

**GAP-D (element P, dataset & task):**
Of the 54 included studies, 3 (B3, B14, B71) match all of P, I, C, O, and all three use project-level benchmarks. The only included study on IBM CodeNet (B8) measures neither branch coverage nor coverage feedback.

**GAP-T (element I/O per model, model dependence):**
Among the 10 PDF-read papers, none compares ChatGPT and Claude with coverage feedback. Claude shows up in 3 records (B23, B50, B70) by NotebookLM only, still to be verified.

**GAP-C (element C, comparison):**
B3, B14, B25 and B71 present feedback inside larger pipelines. The two studies that isolate it (B30, B42) use Python or patch coverage, so the effect of uncovered-branch feedback alone on Java is not separated.

**GAP-M (element O, measurement):**
B44, B62 and B80 do not report branch coverage as an outcome. 11 of 49 records with a NotebookLM branch entry also lack it, so branch coverage is not a consistent outcome.

Check against the 5 conditions (gaps):

| Condition | GAP-D | GAP-T | GAP-C | GAP-M |
|---|---|---|---|---|
| 1. Denominator and paper names | 3/54, named | 0/10 PDF-read, 3 NotebookLM names | 4 bundled, 2 isolating, named | 3 PDF/table-read + NotebookLM 11/49 |
| 2. One gap, one type | GAP-D, element P | GAP-T, model response | GAP-C, element C | GAP-M, element O |
| 3. Evidence | PDF + table | PDF + NotebookLM | PDF + abstract | PDF + NotebookLM |
| 4. Claimed only within the literature found | ✓ | ✓ | ✓ | ✓ |
| 5. No solution and no predicted result | ✓ | ✓ | ✓ | ✓ |

### 5.3 RQ that fills the gaps

| Gap | RQ | Difference from the closest prior work (B14) |
|---|---|---|
| GAP-D, GAP-T, GAP-C, GAP-M | On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a one-shot prompt without feedback? | B14 combines LLM generation with a genetic algorithm on project classes. This study compares feedback vs. one-shot per model on 100 fixed CodeNet solutions and measures branch coverage only |

O is measured as a number: branch coverage computed by JaCoCo on the reference Java solution.

### 5.4 Benefit statement

We want to know whether JaCoCo uncovered-branch feedback helps ChatGPT and Claude reach higher JUnit 5 branch coverage than a one-shot prompt on 100 IBM CodeNet Java problems.
- **Both models improve clearly:** adopt the feedback workflow for both models when the extra calls are acceptable.
- **Only one model improves:** use the feedback workflow only for that model.
- **No difference / mixed results:** keep the one-shot prompt to save calls, and report per-problem gains/losses with confidence intervals.
