# RQ validation — SP27-W5-05 (Nguyễn Thái Hải, source: OpenAlex)

**Registered RQ (proposed to be kept conditionally):** *On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?*

**Status:** Provisional individual review, 2026-12-14. Based on [evidence-table.md](evidence-table.md), [rq-check.md](rq-check.md), [03_final_included.csv](03_final_included.csv), and [prisma-flow.md](prisma-flow.md). Structure adapted from [Phạm Duy Hải's RQ validation](../../PhamDuyHai/SLR/rq-validation.md), not its paper IDs, counts or conclusions. No additional independent full-text verification is claimed in this presentation update.

![RQ validation summary — Nguyen Thai Hai, OpenAlex](rq-validation.png)

## Summary

- 44 currently included papers (27 search, 17 snowballing); 86 UNSURE remain pending. Nine included papers have at least three broad Near RQ flags; R038 alone has all four. Topic flags are not exact experimental matches.
- The closest broad PICO candidate is R038 (LLM-Test). Table 2, printed p.56 (PDF p.5), reports 81.5% branch coverage for LLM-Test versus 74.4% for zero-shot GPT-4 (+7.1 percentage points, our calculation).
- GAP-D (dataset scope) and GAP-T (model dependence) motivate an exact-scope contextual extension or replication. Existing broad PICO coding makes replication a conservative provisional classification, not proof of an identical experiment.
- Recommendation: keep the registered RQ conditionally. Do not claim an entirely new RQ or final group approval. Complete counterevidence checks, independent crosscheck and practical feasibility before lock.

## 3. Closest paper and alignment table

| Element | Registered RQ | R038 — LLM-Test | Alignment and evidence |
|---|---|---|---|
| P | 100 Java problems from IBM CodeNet; JUnit 5 | Four Java projects; JUnit version not established | Partial; Table 1, §IV.A. GAP-D. |
| I | ChatGPT and Claude; JaCoCo uncovered-branch feedback | GPT-4; JaCoCo and PIT surviving mutants, repair, ten rounds | Partial; §§III.C–D. GAP-T and bundled intervention. |
| C | Single-shot prompt without feedback | Zero-shot GPT-4 comparator | Related; §IV.B, Table 2. Exact call protocol needs independent confirmation. Zero-shot does not by itself establish one call. |
| O | Branch coverage measured by JaCoCo | Branch coverage | Match; Table 2, printed p.56. |

R038 touches P, I, C and O but is not established as an exact replication of the registered design.

| Additional candidate | Relevant finding or limitation |
|---|---|
| R064 CoverUp | Python; LLM-only ablation removes multiple components, §4.3, Fig.16. |
| R062 Repo-Smith | Coverage feedback occurs in training-data synthesis, not the same inference-time intervention, Table 1. |
| R096 | Java/JUnit 5; compares prompt strategies and model families without coverage feedback, Table V. |
| R103 | Plain-M branch coverage 35.33% vs CoverUp 25.11%, Table II; Plain-M is not a confirmed single-shot baseline. |
| SB015 TestDecision | Direct 38.77%, blind iteration 43.52%, coverage-guided 43.49%, Table 1; guided does not necessarily beat matched iteration. |
| SB056 CANDOR | JaCoCo uncovered lines, multi-agent setup and test-fixing component, §§3.2,4.2; strict single-shot comparator not confirmed. |

See [rq-check.md](rq-check.md) for the other candidates and excluded preprints. Panta and CogPath in Phạm Duy Hải's evidence table are additional group-level comparison candidates, not part of these 44 individual rows. Group synthesis must reconcile both sets by DOI/version.

## 5. Gaps and the RQ that fills them

### 5.1 Gap table

| Limitation | Named supporting studies and locators (paraphrased from individual extraction) | Work already addressing it | Remaining issue / conclusion |
|---|---|---|---|
| Dataset/domain limits | R038 §V.D; R001 §5.4; R028 §V; R056 limitations; SB022 §6; SB056 §6.2 | Java benchmarks and other datasets are already used in prior studies. | Six named studies support GAP-D as a recurring limitation. CodeNet is a proposed contextual test, not proof of an unused dataset. |
| Dependence on selected LLMs | R001 §5.4; R010 §III.C; R064 §5; SB055 limitations; SB056 §6.2 | R096 and R103 already compare model configurations. | Five named studies support GAP-T at a broad level; exact feedback-by-model comparison still needs verification. |
| Feedback vs extra iterations and other components | R038 §§III–IV; R064 §4.3; SB015 Table 1 | SB015 compares blind and guided iteration in Python. | Candidate GAP-C; not yet established as a recurring author-stated limitation. |
| Coverage is not fault detection | R004 §V-B; R014 §9; R078 §7.5; R109; SB056 §6.2 | Some papers already use mutation or fault-detection measures. | GAP-M is relevant but not the primary scope. |

Counts are named examples in the 44-paper review, not exhaustive systematic counts or verbatim quotes. See the detailed evidence table for locators and verification status.

### 5.2 Gap statements

**GAP-D (P):** Several reviewed studies acknowledge limits to dataset scope and generalizability. The proposed fixed CodeNet Java subset provides a context for testing whether feedback-related results generalize under a reproducible protocol.

**GAP-T (I):** Several reviewed studies acknowledge dependence on the chosen model. Other studies already compare models, so evidence remains to be checked for the exact JaCoCo-only intervention across ChatGPT and Claude with the same initial prompt and evaluation.

Both statements are bounded by the reviewed literature and do not predict a positive result. Exact novelty and the lecturer's complete evidence gate require further review.

### 5.3 RQ that fills the gaps

Retain the registered RQ above as a conditional contextual replication/controlled extension. The primary outcome remains JaCoCo branch coverage. Use the same reference solution and initial prompt in both arms; distinguish the effect of additional rounds from the information in feedback. JaCoCo XML reports missed/covered branch counts by line, not exact true/false branch identities. Any matched-budget additional control requires approval.

### 5.4 Benefit statement

The experiment can help Java testing teams decide whether coverage-guided prompting justifies additional LLM calls. Positive, null and negative effects are all informative when reported with uncertainty, validity rates and costs. A coverage gain does not establish better fault detection.

## Feasibility and decision

| Gate | Status | Required work |
|---|---|---|
| A — Worthwhile and testable | Conceptually supported | Define paired effects, fixed reference code, and common validation rules. |
| B — Practical feasibility | Pending | Confirm the 100 problem IDs, API access, fixed model versions, budget, JaCoCo pipeline and a 5–10-problem pilot. |

Planned upper bound: 100 problems × 2 models × 3 repetitions × (1 single-shot call + up to 3 feedback-arm calls) = 2,400 generation calls, excluding extra retries. This is a design estimate, not measured cost or executed experiments.

**Conclusion:** Keep RQ conditionally, with explicit replication/extension framing pending group and lecturer review. No RQ lock, screening change, independent crosscheck or experimental result is claimed.

Sources read at repository snapshot `e378a300cd57d3eafd0a5cc2d28eaf6354ab4ea0`. The PNG is a concise visual summary; this Markdown and existing RQ check retain qualifications and source locators.
