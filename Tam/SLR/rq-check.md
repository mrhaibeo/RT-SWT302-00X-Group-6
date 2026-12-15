# TranBinhTam — SP27-W5-05

# RQ check — V62, 15/12/2026

**RQ (protocol gốc):** On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

Protocol: ie_criteria_FINAL_EN (1)(1).md, trạng thái proposed, chờ PL. Không thay đổi tiêu chí. near_rq là mức liên quan rộng, không phải điều kiện loại.

| PICO | Yêu cầu RQ chính xác | Số mã near_rq lưu trong V62 |
|---|---|---:|
| P | 100 Java IBM CodeNet, JUnit 5 | 13 |
| I | ChatGPT và Claude, JaCoCo uncovered-branch feedback | 4 |
| C | Single-shot không feedback | 8 |
| O | Branch coverage bằng JaCoCo | 13 |

Các số đếm là mã rộng, không phải số bài đáp ứng chính xác từng yêu cầu RQ. Sửa thống kê P trước đây 12 thành 13. Direct 1, Partial 18, Supporting 1 theo nhãn lưu trữ. Không xác lập bài khớp toàn bộ thiết kế chính xác.

## Bằng chứng từng nghiên cứu (kế thừa, không đọc lại)

| ID | near_rq | Nhãn V62 | Bằng chứng / vị trí | Nguồn |
|---|---|---|---|---|
| R003 | P O | Partial | Section 4.2 Table 2: CATGen compile success 91.83% vs RATester 67.11%; structural coverage measured with JaCoCo. Java/Defects4J; context and static repair, not uncovered-branch feedback. | https://arxiv.org/html/2607.19682 |
| R032 | P C | Partial | Sections III-C and IV, Figures 3–4: GPT-4o single prompt; F2P success 13% vs EvoSuite 36%; Java PRs. No branch coverage outcome established. | https://arxiv.org/html/2605.25285 |
| R101 | P I C O | Direct | Sections 3.3.2, 4.4, Tables 3–4: Defects4J, GPT-3.5 initial generation baseline 43.10% TBC vs TestART 69.40%; uncovered true/false branches fed back using OpenClover, not JaCoCo. Repair and iteration also differ. | https://arxiv.org/html/2408.03095 |
| R103 | P C O | Partial | Sections 3, 5.2, 6.2; Table 5: ChatGPT branch coverage 65.6%, manual 68.9%; basic prompt baseline. Java; compiler-error feedback, not coverage feedback. | https://arxiv.org/html/2305.04207 |
| R105 | P C | Partial | Sections 3.4, 4.3 Table 10: GPT-3.5 Defects4J cannot-find-symbol share 84.21%; section 4.6 explicitly excludes branch coverage. Java, zero-shot and other prompting strategies. | https://arxiv.org/html/2407.00225 |
| R107 | P | Partial | Sections 3–5, Table 4: GPT-4 line coverage 92.51%, mutation kill 26.10% among successful meaningful tests; 108 Java programs. No branch result established. | https://arxiv.org/html/2409.17561 |
| R111 | — | Supporting | Sections 3–5, Table 2: Go projects; RATester mean line coverage 26.25% vs ChatUniTest 22.57%; compile rate 61.84%. Context retrieval, not branch feedback. | https://arxiv.org/html/2501.07425 |
| R198 | P O | Partial | PDF p.6 Table 3: HumanEval Codex-4K branch coverage 92.8%, SF110 0.7%; JUnit 5 and JaCoCo; zero-shot context variants, no feedback intervention. | https://joannacss.com/preprints/ease24-preprint.pdf |
| R185 | P O | Partial | 2.2, 4.1, 4.4 Table 4: GPT-4 generates tests from corrected reference source; experts review; independent comparison of manual and semi-automated test construction, 40 vs 175.9 minutes, line and branch coverage measured. | https://arxiv.org/html/2405.04520 |
| R117 | I O | Partial | Sections 3.4, 4.1, 4.5; Figs 6–7, Table 3: 183 Python modules; GPT-4o; pytest; line 83.0%, branch 70.8%; CoverUp 65.3%, CodaMosa 48.3% branch. Coverage across generations 65.2%, 71.2%, 74.1% (metric unspecified in Table 3). Coverage-guided selection of functions, not explicit uncovered-branch prompts. No isolated single-shot no-feedback comparator. TOSEM DOI 10.1145/3830083 supported by V42 and Paperity; direct DOI inaccessible. | https://arxiv.org/html/2503.14000 |
| R184 | I O | Partial | Sections 2.1–2.4, 3.1–3.2, Tables 2–3: Python function-level tests, GPT-4o; branch coverage thresholds 80%/100%, missing-line feedback; retained train/eval mean branch coverage 97.8%/100%. Filtering biases coverage upward; no single-shot comparator. COLM 2025 camera-ready indexed as published; direct OpenReview PDF challenge. arXiv v1 statistics used, not final-version statistics. | https://arxiv.org/html/2503.07358 |
| R201 | P O | Partial | Java focal-method slicing; Table 1 reports coverage and Section 4 evaluates generated tests; published pp.1258–1268. | https://arxiv.org/html/2408.11324 |
| R205 | P O | Partial | Sections 2–3; Table 2: CPR 100%; branch coverage 55.46% vs HITS 45.93%; JaCoCo; 110 tasks; pp.1275–1287. Citation edge indexed by Pith. | https://doi.org/10.1145/3744916.3787769 |
| R208 | C | Partial | Sections 3, 4.2.1 Table 2; Python; Codex and Llama-2-chat; surviving-mutant feedback, not coverage feedback. Zero-shot before-refining Codex mutation score 72.15%; MuTAP 89.13%; few-shot Llama-2-chat MuTAP 93.57%. No branch coverage outcome established. | https://arxiv.org/html/2308.16557 |
| R210 | I C O | Partial | Sections 3.2–3.3, 4.3 Figure 16; Python; GPT-4o; uncovered lines/branches and iterative execution feedback. Ablated LLM-only prompt without coverage or continued chats: overall branch coverage 19% vs 49%; median per-module 7% vs 67% (rounded). Multiple components differ. v4 overall combined coverage vs MuTAP 89% vs 77%, not branch-only. | https://arxiv.org/html/2403.16218 |
| R211 | C O | Partial | Sections 3.2–3.4, 4.1 Table 1, 4.3 Table 2; Python focal methods; CodeGen2/GPT-4; static path constraints, not measured coverage feedback. CodeGen2 baseline completion vs SymPrompt branch coverage 40% vs 44% on 897 methods; unseen subset 45% vs 35%. GPT-4 two-stage baseline is not single-shot. | https://arxiv.org/html/2402.00097 |
| R213 | P C | Partial | Sections 3.4.1, 4.3 Table 6, 5.1 Table 7; Java Defects4J (partly JUnit 3), industrial Maven/JUnit 4; 37 models across tasks. Zero-shot GPT-3.5 correct 49.16%, passing 51.03% (Table 6); compares fine-tuning, not coverage feedback. No branch coverage result established. Table 6 and narrative disagree for DeepSeek; do not extract disputed value. | https://arxiv.org/html/2412.16620 |
| R216 | P O | Partial | Sections III, IV-A, V-A Table V: Java DynaMOSA 346 classes/117 projects; LLM refines newly generated EvoSuite tests. Branch coverage 17.87% vs 18.68%; pass rate 73.27% vs 79.01%. No coverage feedback or single-shot comparator established. | https://arxiv.org/html/2408.11710 |
| R224 | O | Partial | Sections II, III-B, IV-A/B Table II: JavaScript 25 npm packages, 1684 API functions; GPT-3.5-turbo; median branch 52.8% vs Nessie 25.6%; statement 70.2% vs 51.3%. Error reprompting is not coverage feedback; Nessie is not single-shot LLM. | https://arxiv.org/html/2302.06527 |
| R227 | P | Partial | Accepted manuscript Section 4.3 Tables 13-14: 207 Java classes/75 projects; ChatGPT GPT-3.5 vs EvoSuite. JaCoCo instruction coverage only, not branch. Example jgaap 83% vs 95% average EvoSuite. No isolated single-shot comparator or coverage feedback established. | https://eprints.gla.ac.uk/324030/3/324030.pdf |

## Cảnh báo kiểm chứng
- R101 Direct theo quy ước rộng của protocol, nhưng OpenClover, Defects4J và repair khác thiết kế RQ; không đổi nhãn.
- R032: mã C lưu trữ nhưng đối chứng EvoSuite không tự chứng minh so sánh với single-shot LLM; R213 cũng cần làm rõ cấu hình đối chứng. R003/R185: mô tả lưu trữ chưa chỉ rõ giá trị branch coverage tương ứng. Giữ nguyên mã và đánh dấu cần xác minh khi sử dụng.
- R111 không có mã PICO đã xác lập. Không dùng line/statement coverage, mutation score, pass rate thay branch coverage.
- Không suy ra hiệu quả trên 100 bài CodeNet từ các nghiên cứu khác.

## PICOS check (template-aligned)
| PICOS element | Supporting study ID | Locator | Supports/challenges | Implication for RQ |
|---|---|---|---|---|
| P | R101, R198 | R101 Tables 3–4; R198 p.6 Table 3 | Java benchmarks; not CodeNet | Test transfer to CodeNet |
| I | R101, R210 | R101 §3.3.2; R210 §§3.2–3.3 | Coverage feedback; different tools/models | Compare both target models using JaCoCo |
| C | R101, R210 | R101 Tables 3–4; R210 Fig.16 | Baselines available; multiple components differ | Control iteration and repair |
| O | R101, R210, R198 | Tables 3–4; Fig.16; p.6 Table 3 respectively | Branch coverage reported; tools differ | Use same JaCoCo metric across arms |
| S | R101, R210 | Archived experimental comparisons above | Relevant empirical designs; exact protocol not established | Prespecify paired design and failure handling |

Novelty: provisional extension, not a first-ever claim. Locators inherited; no independent PDF verification.

