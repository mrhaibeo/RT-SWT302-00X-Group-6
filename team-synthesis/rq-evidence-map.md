# RQ evidence map — draft
| PICOS | Evidence | Application |
|---|---|---|
| P | P05 CodeNet; P07 TestForge benchmark | Fix 100 accepted Java reference solutions from exact subset. |
| I | P02 TestART; P13 agentic TestForge | Feedback-driven generation; JaCoCo missed branch counts per source line. |
| C | P02; P03; P13 | Single-shot baseline, same initial prompt and task. |
| O | P02; P03; P10 | Branch coverage as primary outcome, not proof of fault detection. |
| S | P08; proposed protocol | Control model/context; repeat 3 times, paired analysis. |

Evidence strength varies; see individual crosscheck and evidence table. Novelty is an extension, not a claim to be first.

---

## Current filter — after Phúc update (15 Dec 2026)

| Step | Criterion | Working IDs |
|---|---|---:|
| 0 | All merged | 143 |
| 1 | P | 70 |
| 2 | P + O | 43 |
| 3 | P + O + I | 13 |
| 4 | P + O + I + C | 6 |

Standalone tag counts P=70, I=33, C=31, O=76. The 27 candidates consist of the previous 25 below plus M125 (kS-LLM, I C O, wrong PDF identity previously flagged) and M136 (Bug Whisperer, P I C O, baseline/feedback need verification). The six four-tag IDs are M019, M082, M093, M094, M117 and M136. These are source-reported broad tags only. Existing selected rows are preserved, Phúc alternative codes recorded in merge notes. No paper excluded based on these tags. See [merge audit](phuc-merge-audit.md).

## Archived filter and counter-evidence candidates (original 123 IDs, 15 Dec 2026)

The numbers and claims below describe the earlier snapshot only, not the expanded merge.

Built from `evidence-table-merged.md`: 123 papers after merging the five members' tables. IDs M001–M123 are the IDs of that table; the P-numbers above come from the earlier draft. The filter uses the Gần RQ codes of the row marked ✓ in the merged table, as `ie_criteria.md` §7 defines them: P = unit test generation evaluated on Java, I = LLM test generation with a coverage feedback loop, C = comparison with a single prompt without feedback, O = branch coverage reported. It ranks papers and excludes none: under `ie_criteria.md` §7 and `review-protocol.md` §7, neither Gần RQ nor Tin cậy may be used to exclude a paper.

| Step | Criterion | Papers |
|---|---|---|
| 0 | All papers in the merged table | 123 |
| 1 | P: unit test generation evaluated on Java | 67 |
| 2 | + O: branch coverage reported | 42 |
| 3 | + I: coverage feedback loop | 12 |
| 4 | + C: compared with a single prompt without feedback | 5 |

Step 3 keeps M019, M028, M030, M040, M043, M052, M082, M089, M093, M094, M109 and M117. Step 4 keeps M019, M082, M093, M094 and M117.

**The five papers with P, I, C and O**

| ID | Paper | Model(s) in the with/without-feedback comparison | Tin cậy | Found by |
|---|---|---|---|---|
| M019 | TestART (2024), ACM TOSEM | ChatGPT-3.5 | High (3/4) | DT ✓, Phúc, Tâm |
| M082 | CogPath (2026), SCAM 2026 | Qwen3-Coder-30B | High (4/4) | PDH ✓ |
| M093 | LLM-Test (2026), IJITRS | GPT-4 | High (4/4) | NTH ✓ |
| M094 | Panta (2026), ICSE 2026 | Llama 3.3 70B; Claude 3.5 Haiku, Mistral Large 2 and GPT-4o Mini are run only with feedback (RQ3) | High (4/4) | PDH ✓, DT |
| M117 | LLMs + genetic algorithm (2026), ACM TOSEM | DeepSeek and GPT-5-mini, against a raw zero-shot GPT-5-mini | not scored | Phúc ✓ |

None of the five measures the feedback gain for a Claude model, which is gap G1 in `rq-validation.md`. Under the course rule (4/4 = replication, 3/4 = extension), these five are the studies the RQ repeats with differences; `rq-validation.md` labels the RQ an extension of TestART and LLM-Test.

**Counter-evidence candidates: the 27 papers with at least three of P, I, C and O** — the table below lists the 25 from the 123-ID snapshot; M125 and M136 (added 15 Dec from Phúc's table) are described at the top of this file (`review-protocol.md` §8). The member whose row is used (✓) checks the candidate against the full text. R = database search, S/SB = snowballing. Sources: PDH IEEE Xplore, DT Semantic Scholar, NTH OpenAlex, Phúc ACM DL, Tâm Google Scholar and arXiv.

| ID | Paper | Gần RQ | Tin cậy | Claude in the study | Found by (✓ = checks) |
|---|---|---|---|---|---|
| M013 | Evaluating and Improving ChatGPT for Unit Test Generation (2024), FSE 2024 | P C O | High (4/4) | — | PDH R130 ✓ · NTH SB062 · Tâm R103 |
| M019 | TestART (2024), ACM TOSEM | P I C O | High (3/4) | — | DT R011 ✓ · Phúc R002 · Tâm R101 |
| M026 | Python unit test generation with a fine-tuned LM and coverage (2025), CISP-BMEI 2025 | I C O | High (4/4) | — | PDH R029 ✓ |
| M028 | Multi-LLM chaining with GPT-4o, Gemini and Claude-3.5 (2025), IEEE Access | P I O | High (3/4) | Claude-3.5 Sonnet alone and in a Gemini + Claude chain; not compared with a single prompt without feedback | PDH R002 ✓ · DT R040 |
| M030 | ASTER (2025), ICSE-SEIP 2025 | P I O | High (3/4) | — | PDH R004 ✓ · DT R013 |
| M035 | CoverUp (2025), FSE 2025 | I C O | High (4/4) | — | PDH R139 ✓ · NTH R064 · Tâm R210 |
| M040 | Code-analysis-driven unit test generation (2025), CISP-BMEI 2025 | P I O | Medium (2/4) | — | PDH R014 ✓ |
| M043 | CANDOR, multi-agent JUnit test generation (2026), ACM TOSEM | P I O | High (4/4) | — | DT R024 · NTH SB056 ✓ |
| M052 | MUATC (2025), APSEC 2025 | P I O | High (4/4) | — | PDH R052 ✓ |
| M053 | RustTest, multi-stage Rust unit tests (2025), APSEC 2025 | I C O | High (3/4) | — | PDH R031 ✓ |
| M063 | STRUT (2025), Proc. ACM Softw. Eng. | I C O | High (3/4) | — | DT R030 ✓ |
| M064 | IntUT, test-intention-guided generation (2025), ICSE 2025 | P C O | Low (1/4) | — | PDH R009 ✓ · DT R012 |
| M070 | Multi-stage LLM repair of test cases (2026), ICNLP 2026 | P C O | High (4/4) | Claude 3.5 Sonnet among 9 LLMs; feedback not compared with a single prompt per model | PDH R027 ✓ |
| M073 | Test generation for AI-intensive systems, 5 LLMs compared (2026), IJAIML | P C O | High (4/4) | Claude Opus 4.7 among 5 LLMs; no feedback loop | NTH R096 ✓ |
| M082 | CogPath (2026), SCAM 2026 | P I C O | High (4/4) | — | PDH R049 ✓ |
| M085 | Misguidance of buggy code in LLM-generated tests (2026), ISSTA 2026 | P C O | High (3/4) | Claude 4 Sonnet among 11 LLMs; no coverage feedback loop | NTH SB022 ✓ |
| M086 | TestDecision (2026), Proc. ACM Softw. Eng. | I C O | High (4/4) | — | DT S10 · NTH SB015 ✓ |
| M089 | LLM-based test generators with newer LLM versions (2026), ICST 2026 | P I O | High (4/4) | — | PDH R022 ✓ · DT R042 · NTH R103 |
| M093 | LLM-Test (2026), IJITRS | P I C O | High (4/4) | — | NTH R038 ✓ |
| M094 | Panta (2026), ICSE 2026 | P I C O | High (4/4) | Claude 3.5 Haiku run with feedback only (RQ3, branch coverage 66.52%); no single-pass baseline for it | PDH R135 ✓ · DT R014 |
| M099 | MutGen (2026), IEEE TSE | P C O | High (4/4) | — | PDH R008 ✓ · DT R027 · NTH R010 |
| M107 | Repo-Smith, file-level data synthesis (2026), ASE 2026 | I C O | High (4/4) | — | DT R066 · NTH R062 ✓ |
| M109 | AdverTest (2026), ISSTA 2026 | P I O | High (3/4) | — | DT R028 ✓ · NTH R023 |
| M115 | TELPA (2025), ACM TOSEM | I C O | not scored | — | Phúc R024 ✓ |
| M117 | LLMs + genetic algorithm (2026), ACM TOSEM | P I C O | not scored | — | Phúc R013 ✓ |

Claude appears in 5 of the 27 candidates (M028, M070, M073, M085, M094), and none of them measures the coverage-feedback gain for Claude. The two added candidates do not use Claude: M136 BugWhisper (GPT-4.1, CodeLlama, DeepSeek, Qwen; Table 7, p. 21) and M125 kS-LLM (C and Python programs).

**Codes still to settle in the crosscheck.** M028 (DT: P O), M064 (DT: P O), M107 (DT: O) and M109 (NTH: P O) drop below three elements under the other member's code. M099 keeps three elements (PDH and DT: P C O; NTH: P O). M015 HITS reaches three under Phúc's code (P C O) but not under the other four members' (P O). None of the 25 is among the four papers flagged in the IC/EC re-check of `evidence-table-merged.md`.
