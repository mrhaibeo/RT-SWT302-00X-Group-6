# RQ validation — group synthesis, SP27-W5-05 (Bước 2, phần nhóm, việc 1–7)

**Registered RQ.** On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

**What was merged.** The three individual reviews on `main`:

| Member | Source | Included papers | Files used |
|---|---|---|---|
| Phạm Duy Hải | IEEE Xplore | 56 | `PhamDuyHai/SLR/evidence-table.md`, `rq-validation.md` |
| Duy Trần | Semantic Scholar | 64  | `DuyTran/SLR/evidence-table.md`; revised `rq-validation.md` and new `rq-check.md` of 15 Dec (commit 8773720) |
| Nguyễn Thái Hải | OpenAlex | 44 | `NguyenThaiHai/SLR/evidence-table.md`, `rq-validation.md` |

The 164 rows were merged by DOI (by title when a row has no DOI) into **113 papers**: 37 were found by two members and 7 by all three. Each member numbers papers differently (Panta is R135 for Phạm Duy Hải and R014 for Duy Trần), so this file uses merged IDs M001–M113; Appendix A maps them to each member's ID. **81 of the 113 papers state at least one limitation**, so N = 81 in every count below. The other 32 have N/A (22), a limitation section with no content (3), or were not extracted (7 of Duy Trần's snowballing papers).

**Status.** Draft prepared with Claude on 15 Dec 2026 from the member files, for the PL to check before the group locks §5. The limitations are the members' own extractions; no PDF was re-read. Verbatim quotes are copied from Phạm Duy Hải's `rq-validation.md` where he gave them. Every other paper still needs its quote copied from the PDF (locators are in 5.1b). Revised the same day: two figures that could not be verified were removed (CoverUp Table 5; YATE Tables 4 and 6), following Nguyễn Thái Hải's `rq-check.md`. Updated again with Duy Trần's revised `rq-validation.md` and new `rq-check.md`: his limitation cells are unchanged (gate P4 still 25/64), so the counts in 5.1 stay the same; the new evidence he adds (MutGen's ceiling, STRUT, his novelty label, the number of feedback rounds) is used in 5.2–5.4.

---

## Final decision for the proposal (bản chốt, 15 Dec 2026): four gaps → one gap

**Chosen gap: G1, GAP-T (element I).** The gain from uncovered-branch feedback over a single prompt has been measured with one model at a time: no study reports it for two models side by side, and none reports it for a Claude model (within the literature found). Panta (M094) also runs its feedback loop with Claude 3.5 Haiku (RQ3), but compares it with a single pass only for Llama 3.3 70B. The registered RQ is kept unchanged. Status: proposed for the group to confirm at the lecturer's review on Tuesday 15 Dec.

**The four gaps, one per type (the strongest line of each type in 5.1):**

| Type | Gap | Papers (x / 81) | Filled by the registered RQ? | Main risk | Decision |
|---|---|---|---|---|---|
| GAP-T (I) | G1: the feedback gain is measured with one model at a time; never for Claude | 21 / 81 (L1) | Yes, unchanged | TestART (ChatGPT-3.5) and LLM-Test (GPT-4) already measured the ChatGPT side, so the label is extension, not new | **Chosen** |
| GAP-D (P) | G2: the comparison has not been made on standalone Java programs such as CodeNet | 44 / 81 (L2) | Yes, unchanged | MutGen's plain model already reaches about 93% branch coverage on small Java programs; the TestForge benchmark (SANER 2026) already generates JUnit tests on CodeNet (no feedback arm, to confirm) | Kept as the population of the study, not as the headline gap |
| GAP-M (O) | G6: coverage does not show that tests detect faults | 19 / 81 (L6) | No: O would change to mutation score | Needs PIT runs on every problem | Threat to validity; mutation score only as a secondary measure if time allows |
| GAP-C (C) | G8: comparisons are confounded by extra attempts or repair rounds | 8 / 81 (L8) | No: C would change to follow-ups without coverage information | Fewest papers and partly an inference | Optional control arm, only with the lecturer's approval |

**Why G1 and not the others**

1. It is the only gap that every member reached from his own source (table below).
2. It is strong: 21 of the 81 papers that state limitations give it, and all 23 papers in the line before merging are rated High or Medium.
3. The registered RQ fills it as it stands, so the RQ does not have to change before the proposal.
4. It survives the "already solved" check: the four Java studies that compare feedback with a single generation each measure the gain for one model (TestART: ChatGPT-3.5; LLM-Test: GPT-4; Panta: Llama 3.3 70B; CogPath: Qwen3-Coder-30B), and none measures it for Claude. Panta also runs Claude 3.5 Haiku with feedback (branch coverage 66.52%, Table 4, p.9), but without a single-pass baseline for that model.
5. It depends less on open checks than G2, whose claim about the population still depends on TestForge and on the ceiling effect on small programs.
6. Any outcome answers it: a gain for both models, for one model only, or for neither is a result.

**What each member found that supports G1**

| Member (source) | Gaps proposed and label | Evidence for G1 in his own file |
|---|---|---|
| Phạm Duy Hải (IEEE Xplore) | GAP-T and GAP-D; new | 4 of 56 papers state that they tried only one or very few LLMs (HITS p.10, Claude prompt cost study p.8, PALM p.10, SymPrompt p.16). His 5 with/without coverage-feedback papers each run the comparison on one LLM. R027 runs GPT-4 Turbo and Claude 3.5 Sonnet but does not compare feedback with a single prompt per model. |
| Nguyễn Thái Hải (OpenAlex) | GAP-D, GAP-T, GAP-C, GAP-M; replication with a controlled extension | 5 papers discuss dependence on the chosen model (R001, R010, R064, SB055, SB056). In the TestDecision pilot, guided minus blind iteration ranges from −0.03 to +2.58 points depending on the model. A model that starts near 95% has little room to gain, so gains must be compared per model. His Panta reanalysis (guided beats one pass on 111 of 130 classes) covers one model only. |
| Duy Trần (Semantic Scholar) | GAP-D, GAP-T, GAP-C (weak), GAP-M; replication with a controlled extension | 5 papers state dependence on one model or setting (R005, R014, R027, R042, R045). Claude appears in several of his papers but is paired with a feedback loop only in Panta, whose with/without comparison uses Llama only. MutGen shows a plain model can already be near 93% on small programs. |
| Nguyễn Minh Phúc (ACM DL) | GAP-1 (P), GAP-2 (O), GAP-3 (C), GAP-4 (ChatGPT vs Claude); extension | His GAP-4: no paper compares ChatGPT and Claude under the same feedback set-up. His R043 (M114) compares four LLMs but without feedback and without branch coverage; the Claude papers he lists (R022, R049, R069) are not yet checked in the PDFs. |
| Tâm (Google Scholar, arXiv) | GAP-D and GAP-T candidates; provisional extension | His closest papers use one model each (TestART: GPT-3.5; CoverUp: GPT-4o), and he leaves "compare ChatGPT and Claude with JaCoCo uncovered-branch feedback" as the open question. |

**Gap statement for proposal §2 (two sentences).** Of the 81 papers in the merged table that state limitations, 21 say their results are tied to the one or few LLMs they used (for example HITS, p.10: "generalisation to other LLMs"; PALM, p.10: "Our study relies exclusively on a single LLM, GPT-4o mini"). The Java studies that compare test generation with and without coverage feedback each measure the gain for one model (TestART: ChatGPT-3.5; LLM-Test: GPT-4; Panta: Llama 3.3 70B; CogPath: Qwen3-Coder-30B), and none measures it for a Claude model (within the literature found; Panta runs Claude 3.5 Haiku with feedback but without a no-feedback baseline).

**RQ.** The registered RQ, unchanged. Report the gain separately for ChatGPT and for Claude, and the difference between the two gains.

**Label for the lecturer.** Extension of TestART and LLM-Test (a differentiated replication in Wohlin et al. 2024, §3.2): standalone CodeNet programs, Claude added, gains compared per model, JUnit 5.

**Before the proposal is written**

1. Copy the verbatim quote and page for the other L1 papers (4 of 23 done; locators in 5.1b).
2. Phúc's M117 (TOSEM 2026) touches P, I, C and O: JaCoCo-missed branches inside a genetic-algorithm loop with DeepSeek and GPT-5-mini, against a raw zero-shot GPT-5-mini. Check whether it reports the feedback gain for more than one model; if it does, narrow G1 to "no study measures the gain for Claude".
3. The counts in 5.1 come from the three-member set (M001–M113). The merged evidence table now also holds Phúc's 10 papers (5 new, M114–M118) and Tâm's 20 papers (5 new, M119–M123); their Hạn chế cells are the members' own remarks or extraction notes, so the counts do not change. The PICO filter of the merged table (123 → 67 → 42 → 12 → 5 papers) and the 25 counter-evidence candidates are at the end of `rq-evidence-map.md`.

---

## 5.0 Gap of the original RQ (việc 1)

> **Read first.** The guide asks the group to write this sentence *before* merging and counting. No such sentence is in the repository. The sentence below was reconstructed from the RQ wording after the counts were made, so it is not blind. If the group wrote one earlier, put that one here instead and do not edit it.

"No study has measured, on standalone Java programs, whether giving ChatGPT and Claude the uncovered branches from a JaCoCo report raises the branch coverage of their JUnit 5 tests above a single-shot prompt." Type: GAP-T (element I); element P is also new.

---

## 5.1 Merged limitation table (việc 3–5)

**Counting rules (from the guide).** One line per limitation; limitations with the same meaning share a line. Papers by the same author group, or that use the same dataset and make the same remark, count as one. Applied here:

- MutGen (M099) and CANDOR (M043) have the same four authors (Wang, Xu, Briand, Liu; arXiv 2506.02954 and 2506.02943).
- CogPath (M082) and Panta (M094) use the same Defects4J subset (14 projects, 130 classes).
- Remarks that only Defects4J was used, or that Defects4J may be in the training data, are counted once.

Strong means at least 3 papers and weak means 1–2. The "High or Medium" column counts papers rated High or Medium by every member who extracted them; where members disagree, the lower rating is used. Generic sentences are not counted (see the end of 5.1b).

| Line | Limitation (merged wording) | Papers (x / 81) | Rated High or Medium (of the papers listed) | Solved by another paper in the table? | Strength | Type |
|---|---|---|---|---|---|---|
| L1 | Results are tied to the LLM(s) used: only one or a few LLMs were tried, or the authors say results depend on the chosen LLM | **21 / 81** (23 before merging same group/dataset) | 23 of 23 | In part. Many papers test several LLMs (ASTER 6, Multi-stage test repair 9, Real-world functions benchmark 12, Newer-LLM-versions study 3, TestPilot 3), and the Newer-LLM-versions study re-ran HITS, SymPrompt, TestSpark and CoverUp on newer models. Not for the comparison the RQ makes: see G1. | Strong | GAP-T (I) |
| L2 | Results are limited to the projects, benchmark or programming language evaluated | **44 / 81** (47 before merging same group/dataset) | 45 of 47 | In part. Other datasets and languages are used across the table, but not for the comparison the RQ makes: see G2. | Strong | GAP-D (P) |
| L3 | The evaluation data may be in the LLM training data (leakage / contamination) | **19 / 81** (24 before merging same group/dataset) | 24 of 24 | In part. HITS, Cascaded pipeline, Newer-LLM-versions study, Beyond Heuristics, Test vs Mutant, MR-Coupler and TestDecision add data the models have not seen; none of them is a Java with/without coverage-feedback comparison. | Strong | GAP-D (P) |
| L4 | The approach is weaker on, or excluded, complex, stateful or dependency-heavy code | **11 / 81** | 11 of 11 | No. Methods aimed at complex code (HITS, JUnitGenie, CogPath, Panta) still state this limit. | Strong | GAP-D (P) |
| L5 | LLM output is non-deterministic and results come from one or few runs | **15 / 81** (16 before merging same group/dataset) | 16 of 16 | In part. ChatTester, CANDOR, Self-repair trap and LLM2Alloy repeat runs 3 times; LLM-Test averages 5 runs. | Strong | GAP-M (O) |
| L6 | Coverage (or mutation score) does not show that tests detect real faults or that their assertions are right | **19 / 81** (20 before merging same group/dataset) | 19 of 20 | In part. Mutation score is reported next to coverage in Panta (against SymPrompt), the Newer-LLM-versions study, CANDOR, LLM-Test, Multi-LLM chaining and MutGen. | Strong | GAP-M (O) |
| L7 | Generated tests may not compile or run, or use APIs that do not exist | **5 / 81** | 5 of 5 | In part. Compile or pass rates are reported by many papers, e.g. TestART (pass rate) and LLM-Test (compilation rate). | Strong | GAP-M (O) |
| L8 | The comparison may be unfair or confounded (baseline choice or re-implementation, unequal budget, repair rounds not separated) | **8 / 81** | 8 of 8 | In part. Panta and the TestDecision pilot separate coverage information from extra attempts. CoverUp's Table 5 figure for this could not be reproduced and is not used. | Strong | GAP-C (C) |
| L9 | The approach or the study is limited by LLM cost (calls, tokens, price) | **5 / 81** | 5 of 5 | In part. Cost is reported next to coverage in the Newer-LLM-versions study (LLM requests) and the Claude prompt cost study (cost-coverage efficiency). | Strong | GAP-M (O) |
| L10 | A fixed cap on repair or generation rounds limits the results | **3 / 81** | 3 of 3 | Not checked: no paper in the extracted cells compares different caps. | Strong | GAP-T (I) |
| L11 | Closed or cloud LLMs change over time or are not disclosed, so results are hard to reproduce | **5 / 81** | 5 of 5 | In part. The Newer-LLM-versions study re-ran four earlier tools with newer models. | Strong | GAP-T (I) |
| L12 | Part of the evaluation relies on subjective human or LLM judgement | **8 / 81** | 7 of 8 | No. | Strong | GAP-M (O) |

**No line is crossed out.** For L1–L3, L5–L9 and L11, some paper in the table does part of what the limitation says is missing. None of them does it for the comparison the RQ makes: coverage feedback against a single prompt, for ChatGPT and Claude, on standalone Java programs. L4, L10 and L12 are not solved at all. Following the guide, every line is kept, and the partly solved lines are marked "chưa đủ chắc".

### 5.1b Papers in each line, with locators for the quotes still to be copied

Locators are taken from each member's Limitations cell. "section not given" means the cell names no page or section, so the quote must be found in the PDF.

**L1** — 23 papers. Counted once: MutGen and CANDOR have the same four authors (Wang, Xu, Briand, Liu); CogPath and Panta use the same Defects4J subset (14 projects, 130 classes) and make the same remark.
- M012 SymPrompt (PDH R134 p.16; NTH SB002 section not given)
- M015 HITS (PDH R012 p.10; DT R005 p.10; NTH R001 §5.4)
- M023 Multi-agent AutoGen (TELFOR) (PDH R001 p.4; DT R060 p.4)
- M031 Claude prompt cost study (PDH R032 p.8)
- M035 CoverUp (PDH R139 p.18; NTH R064 §4.2 and 5)
- M043 CANDOR (NTH SB056 §6.2)
- M049 Agentic AI generator (NTH R030 section not given)
- M056 PALM (PDH R037 p.10, p.7; DT R045 p.10)
- M069 Logic-guided generation (NTH R034 section not given)
- M073 AI-intensive systems (NLP) (NTH R096 §VI)
- M079 CGTest (NTH R005 §6)
- M080 Change And Cover (NTH SB046 section not given)
- M082 CogPath (PDH R049 p.9)
- M084 Self-repair trap (NTH SB021 section not given)
- M089 Newer-LLM-versions study (PDH R022 p.10; DT R042 p.10; NTH R103 section not given)
- M092 Knowledge Matters (NTH R067 section not given)
- M094 Panta (PDH R135 p.10, p.7; DT R014 p.10)
- M098 MR-Coupler (NTH SB037 section not given)
- M099 MutGen (PDH R008 p.11; DT R027 p.11; NTH R010 §III-C)
- M100 External-dependency context (NTH R014 §9)
- M109 Test vs Mutant (DT R028 p.19; NTH R023 §6)
- M111 TestWeaver (NTH SB055 section not given)
- M112 Type-aware Python generation (NTH SB023 section not given)

**L2** — 47 papers. Counted once: MutGen and CANDOR have the same four authors (Wang, Xu, Briand, Liu); CogPath and Panta use the same Defects4J subset (14 projects, 130 classes) and make the same remark; 3 Defects4J papers making the same remark counted as one.
- M001 ChatGPT initial investigation (DT R010 p.9)
- M003 CodaMosa (PDH R138 p.10; NTH SB061 section not given)
- M004 MuTAP (NTH SB003 section not given)
- M007 TestPilot (PDH R016 p.15, p.16; DT R002 p.15–16; NTH R058 section not given)
- M008 Neural oracle metrics (PDH R118 p.9)
- M010 ChatGPT vs SBST (PDH R071 p.9; DT R006 p.9)
- M012 SymPrompt (PDH R134 p.16; NTH SB002 section not given)
- M013 ChatTester (PDH R130 p.19; NTH SB062 section not given)
- M015 HITS (PDH R012 p.10; DT R005 p.10; NTH R001 §5.4)
- M021 TESTEVAL (DT R008 p.9; NTH R003 §Limitations)
- M022 TestGenEval (DT R009 p.9)
- M025 Cascaded pipeline (PDH R005 p.11, p.7; DT R049 p.11)
- M029 LLM test evaluation framework (PDH R043 p.8)
- M032 Real-world functions benchmark (DT R020 p.22; NTH R078 §7.5)
- M035 CoverUp (PDH R139 p.18; NTH R064 §4.2 and 5)
- M038 Repository-aware context (PDH R039 p.17; NTH R066 §VI-D)
- M043 CANDOR (NTH SB056 §6.2)
- M046 Less Is More (NTH R011 §5.2)
- M049 Agentic AI generator (NTH R030 section not given)
- M054 LLM scientific debugging (mutation) (PDH R068 p.5)
- M060 SGTest (NTH R028 §V)
- M068 UnitTenX (NTH SB052 §6) — rated Low
- M071 AI-assisted TDD case study (PDH R110 p.5–6) — rated Low
- M074 TestCTRL (CoT + RL) (DT R021 p.24)
- M075 Beyond Coverage (NTH SB038 §5.6)
- M076 Beyond Heuristics (NTH SB060 §5.2)
- M077 Boosting (industrial C++) (PDH R046 p.14, p.15; DT R064 p.14–15)
- M079 CGTest (NTH R005 §6)
- M080 Change And Cover (NTH SB046 section not given)
- M081 Code-A1 (NTH SB044 section not given)
- M082 CogPath (PDH R049 p.9)
- M085 Buggy-code misguidance (NTH SB022 section not given)
- M086 TestDecision (NTH SB015 section not given)
- M087 Requirement-intention tests (NTH R086 section not given)
- M090 Code context and prompting (NTH R056 section not given)
- M092 Knowledge Matters (NTH R067 section not given)
- M093 LLM-Test (NTH R038 §V.D)
- M094 Panta (PDH R135 p.10, p.7; DT R014 p.10)
- M096 LLM2Alloy (PDH R084 p.4)
- M098 MR-Coupler (NTH SB037 section not given)
- M099 MutGen (PDH R008 p.11; DT R027 p.11; NTH R010 §III-C)
- M100 External-dependency context (NTH R014 §9)
- M102 Structure-aware LMs (NTH R120 §6 (Limitations))
- M105 SKY UNIT (NTH R109 section not given)
- M107 File-level data synthesis (NTH R062 section not given)
- M109 Test vs Mutant (DT R028 p.19; NTH R023 §6)
- M111 TestWeaver (NTH SB055 section not given)

**L3** — 24 papers. Counted once: MutGen and CANDOR have the same four authors (Wang, Xu, Briand, Liu); CogPath and Panta use the same Defects4J subset (14 projects, 130 classes) and make the same remark; 5 Defects4J papers making the same remark counted as one.
- M011 ChatUniTest (NTH R020 section not given)
- M012 SymPrompt (PDH R134 p.16; NTH SB002 section not given)
- M013 ChatTester (PDH R130 p.19; NTH SB062 section not given)
- M015 HITS (PDH R012 p.10; DT R005 p.10; NTH R001 §5.4)
- M020 TestBench (DT R019 p.14)
- M025 Cascaded pipeline (PDH R005 p.11, p.7; DT R049 p.11)
- M038 Repository-aware context (PDH R039 p.17; NTH R066 §VI-D)
- M043 CANDOR (NTH SB056 §6.2)
- M046 Less Is More (NTH R011 §5.2)
- M075 Beyond Coverage (NTH SB038 §5.6)
- M076 Beyond Heuristics (NTH SB060 §5.2)
- M080 Change And Cover (NTH SB046 section not given)
- M082 CogPath (PDH R049 p.9)
- M084 Self-repair trap (NTH SB021 section not given)
- M085 Buggy-code misguidance (NTH SB022 section not given)
- M086 TestDecision (NTH SB015 section not given)
- M087 Requirement-intention tests (NTH R086 section not given)
- M089 Newer-LLM-versions study (PDH R022 p.10; DT R042 p.10; NTH R103 section not given)
- M090 Code context and prompting (NTH R056 section not given)
- M093 LLM-Test (NTH R038 §V.D)
- M094 Panta (PDH R135 p.10, p.7; DT R014 p.10)
- M098 MR-Coupler (NTH SB037 section not given)
- M099 MutGen (PDH R008 p.11; DT R027 p.11; NTH R010 §III-C)
- M109 Test vs Mutant (DT R028 p.19; NTH R023 §6)

**L4** — 11 papers.
- M015 HITS (PDH R012 p.10; DT R005 p.10; NTH R001 §5.4)
- M027 ReAct/Reflexion pipeline (PDH R035 p.6)
- M038 Repository-aware context (PDH R039 p.17; NTH R066 §VI-D)
- M043 CANDOR (NTH SB056 §6.2)
- M051 MAGISTER (PDH R059 p.1, p.6)
- M055 JUnitGenie (NTH R004 §V-B)
- M063 STRUT (DT R030 p.19)
- M069 Logic-guided generation (NTH R034 section not given)
- M081 Code-A1 (NTH SB044 section not given)
- M085 Buggy-code misguidance (NTH SB022 section not given)
- M105 SKY UNIT (NTH R109 section not given)

**L5** — 16 papers. Counted once: MutGen and CANDOR have the same four authors (Wang, Xu, Briand, Liu).
- M013 ChatTester (PDH R130 p.19; NTH SB062 section not given)
- M018 RAG test generation (DT R017 p.11)
- M028 Multi-LLM chaining (PDH R002 p.11; DT R040 p.11)
- M030 ASTER (PDH R004 p.10, p.9)
- M032 Real-world functions benchmark (DT R020 p.22; NTH R078 §7.5)
- M043 CANDOR (NTH SB056 §6.2)
- M055 JUnitGenie (NTH R004 §V-B)
- M060 SGTest (NTH R028 §V)
- M084 Self-repair trap (NTH SB021 section not given)
- M085 Buggy-code misguidance (NTH SB022 section not given)
- M087 Requirement-intention tests (NTH R086 section not given)
- M089 Newer-LLM-versions study (PDH R022 p.10; DT R042 p.10; NTH R103 section not given)
- M094 Panta (PDH R135 p.10, p.7; DT R014 p.10)
- M096 LLM2Alloy (PDH R084 p.4)
- M099 MutGen (PDH R008 p.11; DT R027 p.11; NTH R010 §III-C)
- M109 Test vs Mutant (DT R028 p.19; NTH R023 §6)

**L6** — 20 papers. Counted once: MutGen and CANDOR have the same four authors (Wang, Xu, Briand, Liu).
- M003 CodaMosa (PDH R138 p.10; NTH SB061 section not given)
- M004 MuTAP (NTH SB003 section not given)
- M007 TestPilot (PDH R016 p.15, p.16; DT R002 p.15–16; NTH R058 section not given)
- M009 TestGen-LLM (Meta) (NTH SB001 section not given)
- M012 SymPrompt (PDH R134 p.16; NTH SB002 section not given)
- M023 Multi-agent AutoGen (TELFOR) (PDH R001 p.4; DT R060 p.4)
- M032 Real-world functions benchmark (DT R020 p.22; NTH R078 §7.5)
- M043 CANDOR (NTH SB056 §6.2)
- M055 JUnitGenie (NTH R004 §V-B)
- M068 UnitTenX (NTH SB052 §6) — rated Low
- M069 Logic-guided generation (NTH R034 section not given)
- M073 AI-intensive systems (NLP) (NTH R096 §VI)
- M077 Boosting (industrial C++) (PDH R046 p.14, p.15; DT R064 p.14–15)
- M080 Change And Cover (NTH SB046 section not given)
- M094 Panta (PDH R135 p.10, p.7; DT R014 p.10)
- M099 MutGen (PDH R008 p.11; DT R027 p.11; NTH R010 §III-C)
- M100 External-dependency context (NTH R014 §9)
- M105 SKY UNIT (NTH R109 section not given)
- M107 File-level data synthesis (NTH R062 section not given)
- M109 Test vs Mutant (DT R028 p.19; NTH R023 §6)

**L7** — 5 papers.
- M055 JUnitGenie (NTH R004 §V-B)
- M056 PALM (PDH R037 p.10, p.7; DT R045 p.10)
- M080 Change And Cover (NTH SB046 section not given)
- M085 Buggy-code misguidance (NTH SB022 section not given)
- M111 TestWeaver (NTH SB055 section not given)

**L8** — 8 papers.
- M019 TestART (DT R011 p.20)
- M043 CANDOR (NTH SB056 §6.2)
- M073 AI-intensive systems (NLP) (NTH R096 §VI)
- M076 Beyond Heuristics (NTH SB060 §5.2)
- M079 CGTest (NTH R005 §6)
- M089 Newer-LLM-versions study (PDH R022 p.10; DT R042 p.10; NTH R103 section not given)
- M092 Knowledge Matters (NTH R067 section not given)
- M105 SKY UNIT (NTH R109 section not given)

**L9** — 5 papers.
- M015 HITS (PDH R012 p.10; DT R005 p.10; NTH R001 §5.4)
- M030 ASTER (PDH R004 p.10, p.9)
- M048 Long-method decomposition (PDH R028 p.6)
- M093 LLM-Test (NTH R038 §V.D)
- M102 Structure-aware LMs (NTH R120 §6 (Limitations))

**L10** — 3 papers.
- M027 ReAct/Reflexion pipeline (PDH R035 p.6)
- M075 Beyond Coverage (NTH SB038 §5.6)
- M111 TestWeaver (NTH SB055 section not given)

**L11** — 5 papers.
- M004 MuTAP (NTH SB003 section not given)
- M009 TestGen-LLM (Meta) (NTH SB001 section not given)
- M010 ChatGPT vs SBST (PDH R071 p.9; DT R006 p.9)
- M035 CoverUp (PDH R139 p.18; NTH R064 §4.2 and 5)
- M090 Code context and prompting (NTH R056 section not given)

**L12** — 8 papers.
- M046 Less Is More (NTH R011 §5.2)
- M068 UnitTenX (NTH SB052 §6) — rated Low
- M076 Beyond Heuristics (NTH SB060 §5.2)
- M080 Change And Cover (NTH SB046 section not given)
- M085 Buggy-code misguidance (NTH SB022 section not given)
- M087 Requirement-intention tests (NTH R086 section not given)
- M092 Knowledge Matters (NTH R067 section not given)
- M093 LLM-Test (NTH R038 §V.D)

**Not counted (generic statements, which cannot become an RQ):** correctness of the authors' own implementation or tools: M086 TestDecision, M094 Panta (Comex CFG tool), M099 MutGen, M100 (decompiled code), M111 TestWeaver. "Small dataset" with no detail: M065. Vague mentions with no content: M039, M040, M097, M104.

**Weak lines (1–2 papers):** prompts were basic, so better prompting might do more (M017). Canonical benchmark solutions were written by the authors (M005). LLM output still needs human effort (M034, M065). Branch, path and mutation coverage were left for future work (M045). Tool-specific limits, one paper each: M003, M024, M030, M041, M044, M053, M067, M113.

---

## 5.2 Type and decision on the original RQ's gap (việc 6)

Each strong line has a type in Table 5.1: L1, L10 and L11 are GAP-T; L2–L4 are GAP-D; L5–L7, L9 and L12 are GAP-M; L8 is GAP-C.

**Closest papers (phản chứng, for §3).** Across the three individual tables, the highest match is 4/4 PICO elements touched. Duy Trần found TestART and Panta, Phạm Duy Hải found CogPath and Panta, and Nguyễn Thái Hải found LLM-Test. Checked against the exact RQ:

| Element | Registered RQ | TestART (M019; DT R011) | LLM-Test (M093; NTH R038) | Panta (M094; PDH R135, DT R014) | CogPath (M082; PDH R049) |
|---|---|---|---|---|---|
| P | 100 CodeNet Java problems, JUnit 5 | Defects4J-style Java projects; JUnit 4, OpenClover | 4 open-source Java projects, 954 classes; JUnit version not stated | 14 Defects4J projects, 130 classes; JUnit 4.13.2 | same Defects4J subset; JUnit 4.13.2 |
| I | ChatGPT and Claude, JaCoCo uncovered branches | ChatGPT-3.5, coverage-guided feedback with repair; uncovered branches according to the arXiv text, PDF check pending | GPT-4, uncovered branches (JaCoCo) + surviving mutants (PIT) + error repair, 10 rounds | Llama 3.3 70B, uncovered line and branch locations (Panta_cov) | Qwen3-Coder-30B, missed branches mixed with slicing and constraint hints |
| C | single-shot prompt, same model | ChatGPT-3.5 single prompting | GPT-4 zero-shot, no feedback loop; number of requests not stated | single pass, same model, no feedback | Vanilla Prompt, same model |
| O | branch coverage (JaCoCo) | branch and line coverage | branch coverage (JaCoCo), mutation score | branch coverage (JaCoCo) | branch coverage (JaCoCo) |
| Feedback vs no feedback | — | about +19% branch and line coverage (p.17) | 81.5% vs 74.4% (Table 2) | 50.08% vs 24.87% (Table 3, p.8) | 44.41% vs 14.90% (Table II, p.7) |

No paper matches P. TestART matches C, O and, for ChatGPT only, I. LLM-Test, Panta and CogPath match C and O. C holds as the authors describe their baselines: only CogPath describes a plain single prompt, Duy Trần notes that the baselines of TestART and Panta are not documented as exactly one request (rq-check §2.3), and LLM-Test does not state the number.

**Individual labels.** Phạm Duy Hải: new (R135 matches C and O only). Nguyễn Thái Hải: replication, contextual with a controlled extension (R038 carries all four flags). Duy Trần: replication, contextual with a controlled extension (R011 TestART and R014 Panta carry all four flags). The group label below follows the two replication readings, because TestART and LLM-Test are outside Phạm Duy Hải's IEEE set.

**Where the original RQ's gap falls (the guide's "Quyết định về gap" table):**

| Case | Applies? | Evidence | Action |
|---|---|---|---|
| Matches a strong gap (≥ 3 papers left) | **Yes.** The I part (Claude, two models compared) falls under L1 (21/81). The P part (standalone programs) falls under L2 (44/81). | G1 and G2 in 5.3 | Keep the RQ and write G1 and G2 with their numbers in §5 (done in 5.3 A). |
| Matches a weak gap (1–2 papers) | No | — | — |
| Matches no line | No | — | — |
| Matches a line already solved by another paper | **In part.** No line is crossed out, but the ChatGPT half of "no study has measured…" is already done. TestART did it for ChatGPT-3.5 on Java (High, 3/4). LLM-Test did it for GPT-4 on Java, with feedback mixed with mutants and repair (High, 4/4). | Closest-paper table above | **Tell the PL and the lecturer now.** Keep the RQ, but do not call it new. Call it an **extension** of TestART and LLM-Test: P changes to standalone CodeNet programs, Claude is added, gains are compared per model, and tests use JUnit 5. In Wohlin et al. (2024, §3.2) this is a *differentiated replication*. |

The other strong lines (L3–L12) do not match the original RQ's gap. The registered RQ does not fill them. Each is written in 5.3 B as a gap with a one-element RQ, so the group can use them as threats to validity or alternative RQs.

---

## 5.3 Gap statements and RQ for each strong gap (việc 7)

The rules from the guide's "Ghi gap cho hợp lệ và viết RQ cho từng gap" section are as follows. Each statement has a denominator and paper names, one gap and one type, a verbatim quote with its page, and the phrase "within the literature found". It has no solution and no predicted result, and it is 1–2 sentences long so that it can go straight into proposal §2. The RQ for each gap changes only the PICO element named by the gap type (GAP-T: I; GAP-M: O; GAP-D: P; GAP-C: C) and keeps the rest of the original RQ.

### A. Gaps the registered RQ fills

#### G1 — GAP-T (element I): the effect of coverage feedback has been measured with one model at a time

**Gap statement.** Of the 81 papers in the merged table that state limitations, 21 say their results are tied to the one or few LLMs they used, or depend on the chosen LLM (L1: M012, M015, M023, M031, M035, M043/M099, M049, M056, M069, M073, M079, M080, M082/M094, M084, M089, M092, M098, M100, M109, M111, M112). In the nine papers that compare generation with and without coverage feedback, each Java study uses one model (TestART: ChatGPT-3.5; LLM-Test: GPT-4; Panta: Llama 3.3 70B; CogPath: Qwen3-Coder-30B), the only comparison reported across several models is a Python pilot with three open 7–8B models (TestDecision), and no study measures the gain for a Claude model (within the literature found; Panta runs Claude 3.5 Haiku with feedback but compares with a single pass only for Llama).

**Verbatim evidence (from Phạm Duy Hải's file):**
- HITS, p.10: "The threats to the validity of HITS are the limited dataset and generalisation to other LLMs"
- Claude prompt cost study, p.8: "may not be directly generalizable to other architectures"
- PALM, p.10: "Our study relies exclusively on a single LLM, GPT-4o mini"
- SymPrompt, p.16: "This restricts the generalizability of our findings to other languages or models"
- The other 19 papers: quote to copy (locators in 5.1b, L1).

**The nine with/without coverage-feedback papers:** TestART (M019), LLM-Test (M093), Panta (M094) and CogPath (M082) on Java; CoverUp (M035), Fine-tuned Python generator (M026) and TestDecision (M086) on Python; Boosting (M077) on C++; STRUT (M063) on C, whose ablation models were not extracted (Duy Trần, R030). A Low-reliability paper (M014) runs a ChatGPT loop on uncovered statements and branches but has no baseline.

**Why is this gap still open? (one line)** Most likely nobody has looked yet, rather than it was tried and failed: no with/without comparison in the merged table uses a Claude model or compares two models on Java, and none reports feedback doing worse than a single prompt (within the literature found).

**RQ.** On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

**Difference from the original RQ.** None: this is the registered RQ. To answer G1, report the gain separately for ChatGPT and for Claude, and report the difference between the two gains.

#### G2 — GAP-D (element P): the comparison has not been made on standalone Java programs

**Gap statement.** Of the 81 papers in the merged table that state limitations, 44 say their results are limited to the projects, benchmark or programming language they evaluated (L2, all 47 papers listed in 5.1b). The four Java papers that compare coverage feedback with a single generation all evaluate classes of open-source projects (Defects4J in Panta and CogPath, Defects4J-style projects in TestART, four open-source projects in LLM-Test), and none makes this comparison on standalone Java programs such as IBM CodeNet submissions (within the literature found).

**Verbatim evidence (from Phạm Duy Hải's file):**
- Cascaded pipeline, p.11: "may not be applicable across different datasets"
- Repository-aware context, p.17: "may not be generalizable to different unit test generation datasets"
- Boosting (industrial C++), p.16: "would also be confirmed by extending the across more projects or languages" [sic]
- CogPath, p.9: "Our evaluation is further limited to Java projects from the Defects4J benchmark"
- ChatGPT vs SBST, p.10: "due to size of the benchmarks, we do not attempt to generalize our results and conclusions"
- Neural oracle metrics, p.10: "it could not be enough to generalize to all data points in the world"
- ChatTester, p.19: "Our findings might not generalize to other datasets"
- HITS, p.10: see G1.
- The other 39 papers: quote to copy (locators in 5.1b, L2).

**Why is this gap still open? (one line)** Most likely nobody has looked yet: no paper in the merged table tests generation on CodeNet (Duy Trần found it only as a data source in UniTSyn), and the one paper outside the table that does, the TestForge benchmark (SANER 2026), is listed by Nguyễn Thái Hải with zero-shot, few-shot and chain-of-thought prompts only (to be confirmed, open item 6).

**RQ.** The registered RQ, as in G1.

**Difference from the original RQ.** None.

**Check for "it was tried and did not work" (guide, case 3), for G1 and G2.** Every Java comparison of feedback against a single-pass or zero-shot baseline favours feedback: TestART about +19%, LLM-Test 81.5% vs 74.4%, Panta 50.08% vs 24.87%, CogPath 44.41% vs 14.90%. Mixed results appear only with other comparators:
- Iteration without coverage information. Panta_basic scored 50.64% against Panta_cov's 50.08%. In the TestDecision pilot, guided minus blind iteration ranged from −0.03 to +2.58 points. A −1.6-point figure for CoverUp (Table 5) is not used: Nguyễn Thái Hải could not reproduce it in arXiv v4 (rq-check §1.4).
- Plain prompting with error repair. In the Newer-LLM-versions study on GPT-4o-mini, CoverUp reached 25.11% and LLM-Plain 35.33% (Table II, p.6).
- Ceiling on small Java programs. The only with/without-feedback comparison on standalone Java programs is MutGen (mutation feedback, Llama 3.3 70B). Its plain model already reached 92.8% and 92.7% branch coverage on HumanEval-Java and LeetCode-Java, against 95.8% and 94.8% with feedback (Table I, p.9; Duy Trần, rq-check §1.4). CANDOR, by the same authors, uses the same two datasets with JaCoCo uncovered lines but has no arm without feedback. On CodeNet-like programs the room for a gain may therefore be small (open item 10).
- Outside the merged table: YATE (arXiv 2507.18316). The authors find that compilation repair matters more than coverage feedback. Its Tables 4 and 6 disagree on which configuration reached 51.06% branch coverage (Nguyễn Thái Hải, rq-check §2.3), so no YATE number is used here.

Because the RQ uses a single-shot comparator, a null or negative result would still be a valid result. Record this one-line answer in §5 under the gap statements.

### B. Other strong gaps (the registered RQ does not fill them)

| Gap | Gap statement (within the literature found) | RQ (one element changed) | Difference from the original RQ |
|---|---|---|---|
| **G3** — GAP-D (P), from L3 | Of the 81 papers, 19 say their evaluation data may be in the LLMs' training data (L3: M011, M012, M013, M015, M020, M025, M038, M043/M099, M075, M076, M080, M084, M086, M087, M089, M090, M093, M098, plus five Defects4J papers counted once: M046, M082, M085, M094, M109). The Java papers that compare coverage feedback with a single generation all use long-public projects (Defects4J; Commons CLI, Gson, JFreeChart and FastJSON), and none repeats the comparison on data published after the models' training cut-off. | On 100 Java problems published after the training cut-off of the ChatGPT and Claude versions used, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback? | P: CodeNet → problems published after the models' cut-off. CodeNet has been public since 2021, so the registered RQ carries this threat; write it under threats to validity. |
| **G4** — GAP-D (P), from L4 | Of the 81 papers, 11 say their approach is weaker on complex, stateful or dependency-heavy code, or that they left such code out (L4: M015, M027, M038, M043, M051, M055, M063, M069, M081, M085, M105). These papers therefore do not show how much coverage feedback helps on such code. | On 100 Java classes with object state or external dependencies, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback? | P: standalone CodeNet programs → classes with state or dependencies. The registered RQ avoids such code on purpose, so its results will not cover it. |
| **G5** — GAP-M (O), from L5 | Of the 81 papers, 15 name LLM non-determinism, or results from one or few runs, as a limitation (L5: M013, M018, M028, M030, M032, M043/M099, M055, M060, M084, M085, M087, M089, M094, M096, M109). Among the Java with/without coverage-feedback comparisons, Panta reports one run per class, and LLM-Test reports the mean of five runs without their spread. | On 100 Java problems from IBM CodeNet, how consistent across three repeated runs is the branch-coverage gain that JaCoCo uncovered-branch feedback gives ChatGPT and Claude over a single-shot prompt without feedback? | O: mean branch coverage → consistency of the gain across runs. The planned three repetitions already collect the data. |
| **G6** — GAP-M (O), from L6 | Of the 81 papers, 19 say coverage or mutation score does not show that tests detect real faults or that their assertions are right (L6: M003, M004, M007, M009, M012, M023, M032, M043/M099, M055, M068, M069, M073, M077, M080, M094, M100, M105, M107, M109). Among the Java with/without coverage-feedback comparisons, only LLM-Test reports a fault-related outcome: mutation score and unique bugs, with GPT-4. | On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield a higher mutation score (PIT) of JUnit 5 tests than a single-shot prompt without feedback? | O: branch coverage → mutation score. |
| **G7** — GAP-M (O), from L7 | Of the 81 papers, 5 say LLM-generated tests may not compile or run, or may call APIs that do not exist (L7: M055, M056, M080, M085, M111). Among the Java with/without coverage-feedback comparisons, test validity is reported only for one OpenAI model per paper: TestART gives a pass rate and LLM-Test a compilation rate. | On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield a higher share of JUnit 5 tests that compile and pass on the reference solution than a single-shot prompt without feedback? | O: branch coverage → share of valid tests. The plan records validity as a secondary outcome. |
| **G8** — GAP-C (C), from L8 | Of the 81 papers, 8 say their comparison may be unfair or confounded by the choice or re-implementation of baselines, unequal budgets, or repair rounds folded into the result (L8: M019, M043, M073, M076, M079, M089, M092, M105). Coverage information is separated from extra attempts only in Panta (Llama 3.3 70B, Defects4J) and the TestDecision pilot (three open models, Python), and not for ChatGPT or Claude on Java. | On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than the same number of follow-up prompts without coverage information? | C: single-shot prompt → the same number of follow-ups without coverage information. This is Nguyễn Thái Hải's optional control. |
| **G9** — GAP-M (O), from L9 | Of the 81 papers, 5 say LLM cost limits the approach or the study (L9: M015, M030, M048, M093, M102). Cost is reported next to coverage in the Newer-LLM-versions study (LLM requests) and the Claude prompt cost study (cost–coverage efficiency), but in neither for coverage feedback against a single prompt. | On 100 Java problems from IBM CodeNet, how much branch coverage of JUnit 5 tests does each extra API call with JaCoCo uncovered-branch feedback add for ChatGPT and Claude, compared with a single-shot prompt without feedback? | O: branch coverage → coverage gain per extra call. |
| **G10** — GAP-T (I), from L10 | Of the 81 papers, 3 say a fixed cap on repair or generation rounds limits their results (L10: M027, M075, M111). The Java with/without coverage-feedback comparisons each use one fixed cap (Panta: up to 3 repair attempts; LLM-Test: 10 rounds; CogPath: up to 20 iterations), and the extracted results do not compare caps. | On 100 Java problems from IBM CodeNet, does the gain in branch coverage of JUnit 5 tests over a single-shot prompt differ between one and two rounds of JaCoCo uncovered-branch feedback for ChatGPT and Claude? | I: up to two rounds → one round against two. The plan records coverage after each round, so this is an analysis of the registered data. |
| **G11** — GAP-T (I), from L11 | Of the 81 papers, 5 say closed or cloud LLMs change over time or are not disclosed, so their results are hard to reproduce (L11: M004, M009, M010, M035, M090). The Newer-LLM-versions study re-ran four earlier tools with newer models, but no with/without coverage-feedback comparison is repeated on two versions of the same model. | On 100 Java problems from IBM CodeNet, does JaCoCo uncovered-branch feedback give two dated versions of ChatGPT, and two of Claude, the same gain in branch coverage of JUnit 5 tests over a single-shot prompt? | I: one version per model → two dated versions per model. At minimum, record the exact model snapshots and dates. |
| **G12** — GAP-M (O), from L12 | Of the 81 papers, 8 say part of their evaluation relies on subjective human or LLM judgement, such as readability scores, manual labels or LLM-written intentions (L12: M046, M068, M076, M080, M085, M087, M092, M093). The only with/without coverage-feedback comparison that rates readability, LLM-Test, uses three raters. | On 100 Java problems from IBM CodeNet, are the JUnit 5 tests that ChatGPT and Claude write with JaCoCo uncovered-branch feedback rated as readable as those from a single-shot prompt, by independent raters with measured agreement? | O: branch coverage → readability rated with measured agreement. This is outside the registered outcome. |

### Check against the 5 conditions

| Condition | G1 | G2 | G3 | G4–G12 |
|---|---|---|---|---|
| 1. Denominator and paper names | ✔ 21/81, IDs listed | ✔ 44/81, names in 5.1b | ✔ 19/81, IDs listed | ✔ x/81, IDs listed |
| 2. One gap, one type | ✔ GAP-T | ✔ GAP-D | ✔ GAP-D | ✔ one type each |
| 3. Verbatim quote with page | ◐ 4 of 23 copied | ◐ 8 of 47 copied | ◐ 2 of 24 available (Panta p.10: "may have encountered parts of the Defects4J codebase during pretraining"; ChatTester p.19: "potential data leakage") | ✘ quotes to copy |
| 4. Claimed only within the literature found | ✔ | ✔ | ✔ | ✔ |
| 5. No solution, no predicted result | ✔ | ✔ | ✔ | ✔ |

---

## 5.4 Open items before the PL locks §5

1. **Quotes.** Copy the verbatim quote and page from the PDF for every paper in L1–L12 that has none above. Locators are in 5.1b. Condition 3 is not met until this is done.
2. **TestART.** Re-read TestART (arXiv 2408.03095) to check that its prompt lists the uncovered branches (Duy Trần, §3). The answer decides whether the ChatGPT arm is an extension or a replication. Report the result to the lecturer with the TestART and LLM-Test overlap.
3. **Duy Trần's gate P4 failed.** Only 25 of his 64 rows have limitations: 26 main-part rows say "not stated in the text read" and 13 snowballing rows were not extracted. His revised files of 15 Dec confirm this (rq-check §1.2), and his quotes are still marked "to copy from PDF". The counts above are therefore lower bounds for his part.
4. **Reliability.** Members rated some shared papers differently, for example UnitTenX (Low for Duy Trần, Medium for Nguyễn Thái Hải). The lower rating was used.
5. **Author groups.** Only MutGen and CANDOR were checked. Check the author lists of the other papers in L1–L12 before the counts are final.
6. **Papers found but not included.** Duy Trần's search found YATE (arXiv 2507.18316: Java, coverage-augmentation ablation on GPT-4o-mini), FeedbackLLM (arXiv 2605.01264: branch feedback against single-shot prompting, C and Python) and NeuroTestGen. Two different papers are called TestForge, and `team-synthesis/rq-evidence-map.md` cites both:
   - The SANER 2026 benchmark (P07 in that map) generates JUnit tests on a curated CodeNet subset. It is the only paper found that uses CodeNet for test generation. Read it to confirm it has no coverage-feedback arm; if it has one, it is closer to the RQ than any paper above, and G2 must be rewritten.
   - The agentic TestForge (P13; Jain and Le Goues, arXiv 2503.14713) refines zero-shot tests with execution and coverage feedback on TestGenEval repositories. It is one more single-pipeline feedback comparison and bears on G1, as YATE does.

   Decide with the lecturer whether any of these papers should enter the merged table.
7. **Section 5.0.** Replace it with the group's own sentence if one was written before counting.
8. **Merged evidence table.** Build `team-synthesis/evidence-table-merged.md` from Appendix A (merged ID, DOI, which member found each paper).
9. **Number of feedback rounds.** Nguyễn Thái Hải plans up to two follow-up requests in G (three calls), Duy Trần up to three (four calls). Duy Trần's budget of 2,400 calls assumes three calls in G, so it does not match his own design; with three follow-ups the budget is 3,000 calls. Fix one value before the pilot.
10. **Ceiling and power.** MutGen's plain model is already near 93% branch coverage on small Java programs, and Duy Trần estimates that 100 paired problems detect a standardised paired effect of about 0.31 (two models at α = 0.025, power 0.8; rq-check §2.4). Use the pilot to measure baseline coverage on CodeNet, and decide before sampling whether to require a minimum number of branches per problem.
11. **Panta's data.** Duy Trần found no repository for Panta, while Nguyễn Thái Hải reanalysed the authors' class-level CSV files (rq-check §2.5). Share the link so that both files agree.
12. **STRUT.** Check which models its with/without-feedback ablation used. G1 assumes that it is not a multi-model comparison.

---

## Appendix A — Merged ID map (113 papers)

| Merged | Short name | Title (year) | DOI | Phạm Duy Hải | Duy Trần | Nguyễn Thái Hải |
|---|---|---|---|---|---|---|
| M001 | ChatGPT initial investigation | An initial investigation of ChatGPT unit test generation capability (2023) | 10.1145/3624032.3624035 | — | R010 | — |
| M002 | CAT-LM | CAT-LM: Training Language Models on Aligned Code and Tests (2023) | 10.1109/ASE56229.2023.00193 | — | S04 | — |
| M003 | CodaMosa | CodaMosa: Escaping Coverage Plateaus in Test Generation with Pre-trained Large Language Models (2023) | 10.1109/ICSE48619.2023.00085 | R138 | — | SB061 |
| M004 | MuTAP | Effective Test Generation Using Pre-trained Large Language Models and Mutation Testing (2023) | 10.48550/arXiv.2308.16557 | — | R004 | SB003 |
| M005 | JUnit tests empirical study | Using Large Language Models to Generate JUnit Tests: An Empirical Study (2023) | 10.1145/3661167.3661216 | — | R007 | — |
| M006 | AI-Driven Testing | AI-Driven Testing: Unleashing Autonomous Systems for Superior Software Quality Using Generative AI (2024) | 10.1109/ITC-Egypt61547.2024.10620598 | R089 | R043 | — |
| M007 | TestPilot | An Empirical Evaluation of Using Large Language Models for Automated Unit Test Generation (2024) | 10.1109/TSE.2023.3334955 | R016 | R002 | R058 |
| M008 | Neural oracle metrics | Assessing Evaluation Metrics for Neural Test Oracle Generation (2024) | 10.1109/TSE.2024.3433463 | R118 | — | — |
| M009 | TestGen-LLM (Meta) | Automated Unit Test Improvement using Large Language Models at Meta (2024) | 10.1145/3663529.3663839 | — | S01 | SB001 |
| M010 | ChatGPT vs SBST | ChatGPT vs SBST: A Comparative Assessment of Unit Test Suite Generation (2024) | 10.1109/TSE.2024.3382365 | R071 | R006 | — |
| M011 | ChatUniTest | ChatUniTest: A Framework for LLM-Based Test Generation (2024) | 10.1145/3663529.3663801 | R131 | S02 | R020 |
| M012 | SymPrompt | Code-Aware Prompting: A Study of Coverage-Guided Test Generation in Regression Setting using LLM (2024) | 10.1145/3643769 | R134 | S03 | SB002 |
| M013 | ChatTester | Evaluating and Improving ChatGPT for Unit Test Generation (2024) | 10.1145/3660783 | R130 | — | SB062 |
| M014 | Generate High-Coverage Unit Test Data | Generate High-Coverage Unit Test Data Using the LLM Tool (2024) | 10.35940/ijitee.l9996.13121124 | — | R052 | — |
| M015 | HITS | HITS: High-coverage LLM-based Unit Test Generation via Method Slicing (2024) | 10.1145/3691620.3695501 | R012 | R005 | R001 |
| M016 | LLM unit-test evaluation study | On the Evaluation of Large Language Models in Unit Test Generation (2024) | 10.1145/3691620.3695529 | — | S05 | — |
| M017 | SBST with LLMs | Optimizing Search-Based Unit Test Generation with Large Language Models: An Empirical Study (2024) | 10.1145/3671016.3674813 | — | R022 | — |
| M018 | RAG test generation | Retrieval-Augmented Test Generation: How Far Are We? (2024) | 10.1145/3744916.3773163 | — | R017 | — |
| M019 | TestART | TestART: Improving LLM-based Unit Testing via Co-evolution of Automated Generation and Repair Iteration (2024) | 10.1145/3844945 | — | R011 | — |
| M020 | TestBench | TestBench: Evaluating Class-Level Test Case Generation Capability of Large Language Models (2024) | 10.48550/arXiv.2409.17561 | — | R019 | — |
| M021 | TESTEVAL | TESTEVAL: Benchmarking Large Language Models for Test Case Generation (2024) | 10.48550/arXiv.2406.04531 | — | R008 | R003 |
| M022 | TestGenEval | TestGenEval: A Real World Unit Test Generation and Test Completion Benchmark (2024) | 10.48550/arXiv.2410.00752 | — | R009 | — |
| M023 | Multi-agent AutoGen (TELFOR) | Unit Test Generation Multi-Agent AI System for Enhancing Software Documentation and Code Coverage (2024) | 10.1109/TELFOR63250.2024.10819096 | R001 | R060 | — |
| M024 | UniTSyn | UniTSyn: A Large-Scale Dataset Capable of Enhancing the Prowess of Large Language Models for Program Testing (2024) | 10.1145/3650212.3680342 | — | R018 | — |
| M025 | Cascaded pipeline | A Cascaded Pipeline for Self-Directed, Model-Agnostic Unit Test Generation via LLMs (2025) | 10.1109/ISSRE66568.2025.00037 | R005 | R049 | — |
| M026 | Fine-tuned Python generator | A Python Unit Test Generation Method Based on Fine-Tuned Language Models and Coverage (2025) | 10.1109/CISP-BMEI68103.2025.11259411 | R029 | — | — |
| M027 | ReAct/Reflexion pipeline | A Three-Stage Pipeline using ReAct and Reflexion for Reliable LLM-based Java Unit Test Case Generator (2025) | 10.1109/ICoDSE68111.2025.11351825 | R035 | — | — |
| M028 | Multi-LLM chaining | AI-Powered Unit Test Generation via Multi-LLM Chaining: A Case Study With GPT-4o, Gemini, and Claude-3.5 (2025) | 10.1109/ACCESS.2025.3637221 | R002 | R040 | — |
| M029 | LLM test evaluation framework | An Evaluation Framework for Software Unit Tests Generated by Large Language Models (2025) | 10.1109/ISSREW67781.2025.00081 | R043 | — | — |
| M030 | ASTER | ASTER: Natural and Multi-Language Unit Test Generation with LLMs (2025) | 10.1109/ICSE-SEIP66354.2025.00042 | R004 | R013 | — |
| M031 | Claude prompt cost study | Balancing Cost and Quality in LLM-based Test Case Generation by Prompt Engineering (2025) | 10.1109/FLLM67465.2025.11391174 | R032 | — | — |
| M032 | Real-world functions benchmark | Benchmarking LLMs for Unit Test Generation from Real-World Functions (2025) | 10.1145/3805043 | — | R020 | R078 |
| M033 | Clarifying Semantics of In-Context Examples | Clarifying Semantics of In-Context Examples for Unit Test Generation (2025) | 10.1109/ASE63991.2025.00250 | R024 | R031 | — |
| M034 | GenAI comparative study | Comparative Study on Test Case generation using Generative AI (2025) | 10.1109/IMSA65733.2025.11166964 | R023 | — | — |
| M035 | CoverUp | CoverUp: Effective High Coverage Test Generation for Python (2025) | 10.1145/3729398 | R139 | — | R064 |
| M036 | CubeTesterAI | CubeTesterAI: Automated JUnit Test Generation Using the LLaMA Model (2025) | 10.1109/ICST62969.2025.10988978 | R044 | R044 | — |
| M037 | DiffuTester | DiffuTester: Accelerating Unit Test Generation for Diffusion LLMs via Mining Structural Pattern (2025) | 10.18653/2026.emnlp-main.1046 | — | R061 | — |
| M038 | Repository-aware context | Enhancing LLM’s Ability to Generate More Repository-Aware Unit Tests Through Precise Context Injection (2025) | 10.1109/ASE63991.2025.00058 | R039 | — | R066 |
| M039 | LLM effectiveness evaluation | Evaluating the Effectiveness of Large Language Models in Automated Unit Test Generation (2025) | 10.1109/ICARC64760.2025.10962997 | R006 | R037 | — |
| M040 | Code-analysis-driven generation | Exploration of Code Analysis Driven Unit Test Generation Method Based on Llm (2025) | 10.1109/CISP-BMEI68103.2025.11259220 | R014 | — | — |
| M041 | FailMapper | FailMapper: Automated Generation of Unit Tests Guided by Failure Scenarios (2025) | 10.1109/ASE63991.2025.00197 | R099 | — | — |
| M042 | Autoware LLM testing | Fine-grained Testing for Autonomous Driving Software: a Study on Autoware with LLM-driven Unit Testing (2025) | 10.48550/arXiv.2501.09866 | — | R046 | — |
| M043 | CANDOR | Hallucination to Consensus: Multi-Agent LLMs for End-to-End JUnit Test Generation (2025) | 10.1145/3803418 | — | R024 | SB056 |
| M044 | IntelliUnitGen | IntelliUnitGen: A Unit Test Case Generation Framework Based on the Integration of Static Analysis and Prompt Learning (2025) | 10.1109/ACCESS.2025.3615990 | R042 | R050 | — |
| M045 | C test generation study | Large Language Models for C Test Case Generation: A Comparative Analysis (2025) | 10.3390/electronics14112284 | — | R033 | R018 |
| M046 | Less Is More | Less Is More: On the Importance of Data Quality for Unit Test Generation (2025) | 10.1145/3715778 | — | R034 | R011 |
| M047 | Vulnerability-witnessing tests (GPT-4) | Leveraging GPT-4 for Vulnerability-Witnessing Unit Test Generation (2025) | 10.1145/3756681.3757075 | — | R047 | — |
| M048 | Long-method decomposition | Leveraging Long Method Decomposition to Improve Large Language Model-Based Test Case Generation (2025) | 10.1109/SMC58881.2025.11343523 | R028 | — | — |
| M049 | Agentic AI generator | LLM Driven Unit Test Case Generation Using Agentic AI (2025) | 10.36548/jucct.2025.4.003 | — | R069 | R030 |
| M050 | LSPAI | LSPAI: An IDE Plugin for LLM-Powered Multi-Language Unit Test Generation with Language Server Protocol (2025) | — | — | — | R029 |
| M051 | MAGISTER | MAGISTER: LLM-Based Test Generation with Role-Specialized Agents (2025) | 10.1109/SITA67914.2025.11273637 | R059 | — | — |
| M052 | MUATC | MUATC: Multi-Agent Utilization to Augment Test Coverage (2025) | 10.1109/APSEC66846.2025.00028 | R052 | — | — |
| M053 | Rust multi-stage | Multi-Stage Generation of Rust Unit Tests with LLMs (2025) | 10.1109/APSEC66846.2025.00049 | R031 | — | — |
| M054 | LLM scientific debugging (mutation) | Mutation Testing via Iterative Large Language Model-Driven Scientific Debugging (2025) | 10.1109/ICSTW64639.2025.10962485 | R068 | — | — |
| M055 | JUnitGenie | Navigating the Labyrinth: Path-Sensitive Unit Test Generation with Large Language Models (2025) | 10.1109/ASE63991.2025.00063 | R003 | S13 | R004 |
| M056 | PALM | PALM: Synergizing Program Analysis and LLMs to Enhance Rust Unit Test Coverage (2025) | 10.1109/ASE63991.2025.00223 | R037 | R045 | — |
| M057 | Reference-based RAG generation | Reference-Based Retrieval-Augmented Unit Test Generation (2025) | 10.1145/3765758 | — | R038 | — |
| M058 | Reflective type-error tests | Reflective Unit Test Generation for Precise Type Error Detection with Large Language Models (2025) | 10.1109/ASE63991.2025.00233 | R015 | R048 | — |
| M059 | Rug | Rug: Turbo Llm for Rust Unit Test Generation (2025) | 10.1109/ICSE55347.2025.00097 | R020 | R016 | — |
| M060 | SGTest | SGTest: A Semantics-Guided Framework for LLM-Driven Unit Test Generation (2025) | 10.18293/SEKE2025-043 | — | — | R028 |
| M061 | Unit-test automation (edge cases) | Software Unit Test Automation with LLM-Based Generative AI: Evaluating Test Quality through Code Coverage and Edge-Case Analysis (2025) | 10.1109/UBMK67458.2025.11206953 | R041 | R059 | — |
| M062 | Static analysis + LLM (Java) | Static Analysis and LLM for Comprehensive Java Unit Test Generation (2025) | 10.1109/AEMCSE65292.2025.11042526 | R011 | — | — |
| M063 | STRUT | STRUT: Structured Seed Case Guided Unit Test Generation for C Programs using LLMs (2025) | 10.1145/3728970 | — | R030 | — |
| M064 | Test-intention guided generation | Test Intention Guided LLM-Based Unit Test Generation (2025) | 10.1109/ICSE55347.2025.00243 | R009 | R012 | — |
| M065 | Transformer-based generation | Transformer-Based Unit Test Generation (2025) | 10.1109/CAI64502.2025.00115 | R025 | — | — |
| M066 | UAgent | UAgent: Adversarial Co-evolution for Targeted Bug Revelation in Unit Testing (2025) | 10.1145/3733821.3763027 | — | R056 | — |
| M067 | CFG-based generation | Unit Test Case Generation from Source Code Based on Control Flow Graph (2025) | 10.1109/ICoDSE68111.2025.11351627 | R030 | — | — |
| M068 | UnitTenX | UnitTenX: Generating Tests for Legacy Packages with AI Agents Powered by Formal Verification (2025) | 10.48550/arXiv.2510.05441 | — | R053 | SB052 |
| M069 | Logic-guided generation | A Logic-Guided and Explainable Approach to LLM-Based Unit Test Generation (2026) | 10.3390/app16052542 | — | R063 | R034 |
| M070 | Multi-stage test repair | A Multi-Stage Approach for LLM-Based Automated Repair of Test Cases (2026) | 10.1109/ICNLP69856.2026.11527996 | R027 | — | — |
| M071 | AI-assisted TDD case study | AI-Assisted Unit Test Writing and Test-Driven Code Refactoring: A Case Study (2026) | 10.1109/MIPRO70003.2026.11591524 | R110 | — | — |
| M072 | Agentic codebase enhancement | An Intelligent Agentic System for Autonomous Codebase Enhancement (2026) | 10.1109/ICoICET68875.2026.11761319 | R117 | — | — |
| M073 | AI-intensive systems (NLP) | Automated Test Case Generation For Ai-Intensive Systems: an Nlp-Based Comparative Evaluation of Large Language Models (2026) | 10.51483/IJAIML.6.3.2026.37-51 | — | — | R096 |
| M074 | TestCTRL (CoT + RL) | Automated Unit Test Generation via Chain-of-Thought Prompt and Reinforcement Learning from Coverage Feedback (2026) | 10.1145/3745765 | — | R021 | — |
| M075 | Beyond Coverage | Beyond Coverage: Automatic Test Suite Augmentation for Enhanced Effectiveness using Large Language Models (2026) | 10.1145/3798251 | — | — | SB038 |
| M076 | Beyond Heuristics | Beyond Heuristics? Rethinking Targeted Unit Test Generation in the Era of LLM Agents (2026) | 10.4230/LIPIcs.ESEM.2026.47 | — | — | SB060 |
| M077 | Boosting (industrial C++) | Boosting Test Generation in Industrial Codebases: A Comparative Study of Base and Fine-Tuned LLMs (2026) | 10.1109/ACCESS.2026.3690571 | R046 | R064 | — |
| M078 | Coding agents write and transpile tests | Can Coding Agents Write and Transpile Unit Tests (2026) | 10.48550/arXiv.2611.21797 | — | S07 | — |
| M079 | CGTest | CGTest: A hybrid coverage-guided framework for cost-effective unit test generation (2026) | — | — | — | R005 |
| M080 | Change And Cover | Change And Cover: Last-Mile, Pull Request-Based Regression Test Augmentation (2026) | 10.1145/3744916.3787768 | — | — | SB046 |
| M081 | Code-A1 | Code-A1: Adversarial Evolving of Code LLM and Test LLM via Reinforcement Learning (2026) | — | — | — | SB044 |
| M082 | CogPath | CogPath: A Constraint-Guided Context-Reduction Framework for LLM-Based Test Generation (2026) | 10.1109/SCAM71261.2026.00009 | R049 | — | — |
| M083 | ConUT | ConUT: Condition-Aware Test Generation for Complex Java Code (2026) | 10.1145/3832260 | — | S09 | — |
| M084 | Self-repair trap | Escaping the Self-Repair Trap: Improving Test Oracle Generation via Dual-Context Awareness (2026) | 10.1145/3832783.3834421 | — | — | SB021 |
| M085 | Buggy-code misguidance | Evaluating and Mitigating the Misguidance Effect of Buggy Code in LLM-Generated Unit Tests (2026) | 10.1145/3832204 | — | — | SB022 |
| M086 | TestDecision | From Greedy Steps to Global Optimization: Learning Sequential Test Suite Generation (2026) | 10.1145/3832162 | — | S10 | SB015 |
| M087 | Requirement-intention tests | Generating Project-Specific Test Cases with Requirement Validation Intention (2026) | 10.1145/3832181 | — | — | R086 |
| M088 | HieraTest | HieraTest: Hierarchical Dependency-Driven Framework with Multi-Strategy Repair for LLM-Based Unit Test Generation (2026) | 10.1109/SANER67736.2026.00013 | R007 | — | — |
| M089 | Newer-LLM-versions study | How well LLM-based test generation techniques perform with newer LLM versions? (2026) | 10.1109/ICST69053.2026.00040 | R022 | R042 | R103 |
| M090 | Code context and prompting | Impact of code context and prompting strategies on automated unit test generation with modern general-purpose large language models (2026) | 10.1016/j.jss.2026.112834 | — | — | R056 |
| M091 | JSTestCraft | JSTestCraft: Addressing Context Deficits in JavaScript Unit Test Generation via Agentic Multi-Level Contextual Analysis (2026) | 10.1145/3828725 | — | R068 | — |
| M092 | Knowledge Matters | Knowledge Matters: Injecting Project and Testing Knowledge into LLM-based Unit Test Generation (2026) | 10.1145/3744916.3787769 | — | — | R067 |
| M093 | LLM-Test | Large Language Models for Automated Software Test Generation (2026) | 10.63090/IJITRS/3139.3209.0022 | — | — | R038 |
| M094 | Panta | LLM Test Generation via Iterative Hybrid Program Analysis (Panta) (2026) | 10.1145/3744916.3764553 | R135 | R014 | — |
| M095 | React/Vue/Angular component tests | LLM-Based Unit Test Cases Generation for React, Vue, and Angular Components (2026) | 10.1109/ICARC68737.2026.11453759 | R017 | — | — |
| M096 | LLM2Alloy | LLM2Alloy: Investigating LLM-Generated Formal Specifications for Automated Test Derivation in Production Software (2026) | 10.1109/ICST69053.2026.00092 | R084 | — | — |
| M097 | LSPRAG | LSPRAG: LSP-Guided RAG for Language-Agnostic Real-Time Unit Test Generation (2026) | 10.1145/3744916.3773189 | R140 | — | — |
| M098 | MR-Coupler | MR-Coupler: Automated Metamorphic Test Generation via Functional Coupling Analysis (2026) | 10.1145/3808213 | — | — | SB037 |
| M099 | MutGen | Mutation-Guided Unit Test Generation With a Large Language Model (2026) | 10.1109/TSE.2026.3682975 | R008 | R027 | R010 |
| M100 | External-dependency context | Optimizing Context and Cost in LLM ‐Based Unit Test Generation: A Study on External Dependency Retrieval Strategies (2026) | 10.1111/exsy.70401 | — | — | R014 |
| M101 | PR-aware generation | PR-Aware Automated Unit Test Generation: Challenges and Opportunities (2026) | 10.1109/COMPSAC69091.2026.00055 | R013 | R065 | — |
| M102 | Structure-aware LMs | Program Structure-aware Language Models: Targeted Software Testing beyond Textual Semantics (2026) | — | — | — | R120 |
| M103 | Reconstructing Objects for Software Testing | Reconstructing Objects for Software Testing (2026) | 10.1145/3864372 | — | S06 | — |
| M104 | SAD-Gen | SAD-Gen: Structure-Aware Unit Test Generation via Dual-Encoder Fusion and Latent Space Disentanglement (2026) | 10.1109/IJCNN69854.2026.11728643 | R026 | — | — |
| M105 | SKY UNIT | SKY UNIT: AN LLM-DRIVEN UNIT TEST GENERATOR FOR EMBEDDED C (2026) | 10.48009/1_iis_2026_146 | — | — | R109 |
| M106 | STARS | STARS: Static Analysis-Guided Assertion Synthesis using Large Language Models (2026) | 10.1145/3832283 | — | S08 | — |
| M107 | File-level data synthesis | Synthesizing File-Level Data for Unit Test Generation with Chain-of-Thoughts via Self-Debugging (2026) | 10.1145/3832783.3837477 | — | R066 | R062 |
| M108 | TAM-Eval | TAM-Eval: Evaluating LLMs for Automated Unit Test Maintenance (2026) | 10.1109/SANER-C67878.2026.00057 | R086 | S12 | — |
| M109 | Test vs Mutant | Test vs Mutant: Adversarial LLM Agents for Robust Unit Test Generation (2026) | 10.1145/3832122 | — | R028 | R023 |
| M110 | TestTailor | TestTailor: Generating High-Coverage Tests via Path-Proximal Tests with LLMs (2026) | 10.1145/3797140 | — | S11 | — |
| M111 | TestWeaver | TestWeaver: Execution-aware, Feedback-driven Regression Testing Generation with Large Language Models (2026) | 10.1145/3744916.3787805 | — | — | SB055 |
| M112 | Type-aware Python generation | Type-aware LLM-based Test Generation for Python Programs (2026) | 10.1145/3830083 | — | — | SB023 |
| M113 | Inputs for LLM test generation | What Inputs Drive Effective Large Language Model-Based Unit Test Generation? (2026) | 10.1109/MS.2025.3621625 | R047 | R067 | — |
