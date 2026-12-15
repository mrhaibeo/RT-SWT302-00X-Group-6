# TranBinhTam — SP27-W5-05

# Crosscheck, 15/12/2026

## Kiểm tra thực hiện trực tiếp

- 232 ID duy nhất trong metadata và vòng 1, hai tập ID khớp.
- 126 ID vòng 2 khớp chính xác tập INCLUDE + UNSURE vòng 1.
- 20 ID INCLUDE khớp cả ba bảng lọc, Evidence Table và PDF manifest; near_rq khớp từng ID (ô trống giữ nguyên).
- Vòng 1: 23 INCLUDE + 103 UNSURE + 106 EXCLUDE = 232. Vòng 2: 20 INCLUDE + 101 UNSURE + 5 EXCLUDE = 126.
- Mã loại vòng 1: EC-O 83 + IC-P 17 + IC-I 6 = 106. Vòng 2: EC-O 3 + IC-T 1 + IC-E 1 = 5.
- near_rq P 13, I 4, C 8, O 13; nhãn Direct 1, Partial 18, Supporting 1.
- PDF manifest: 20/20 Not checked / not bundled. R185 thiếu số trang; R205 URL DOI không phải PDF đã xác minh.

## Giới hạn và quyết định

Không sửa Excel nguồn, không đánh giá lại 101 UNSURE, không tra cứu mới. Bằng chứng và quyết định INCLUDE/EXCLUDE kế thừa; không xác nhận độc lập tính chính xác từng nghiên cứu. Không có số hit trước dedup, số full-text lấy được/không lấy được đầy đủ; forward snowballing chưa hoàn thành. RQ chưa được kiểm nghiệm trên 100 bài. Protocol chờ PL. Các báo cáo dùng tiếng Việt, giữ nguyên RQ tiếng Anh. PRISMA là sơ đồ tạm thời, không phải kết quả cuối cùng. Xem rq-check.md cho cảnh báo mã PICO.

## Submission packaging

Full V62 records: 232; round 1: 232; round 2: 126 (20 INCLUDE, 101 UNSURE, 5 EXCLUDE). Raw export: 200 rows. No screening changes.

## Independent evidence review (template-aligned)
No independent reviewer assigned or review completed. The following claims are queued, not certified.

| Record ID | Claim | Evidence locator | Reviewer | Verdict | Correction | Date |
|---|---|---|---|---|---|---|
| R003 | Section 4.2 Table 2: CATGen compile success 91.83% vs RATester 67.11%; structural coverage measured with JaCoCo. Java/Defects4J; context and static repair, not uncovered-branch feedback. | https://arxiv.org/html/2607.19682 | Unassigned | Pending | None verified | — |
| R032 | Sections III-C and IV, Figures 3–4: GPT-4o single prompt; F2P success 13% vs EvoSuite 36%; Java PRs. No branch coverage outcome established. | https://arxiv.org/html/2605.25285 | Unassigned | Pending | None verified | — |
| R101 | Sections 3.3.2, 4.4, Tables 3–4: Defects4J, GPT-3.5 initial generation baseline 43.10% TBC vs TestART 69.40%; uncovered true/false branches fed back using OpenClover, not JaCoCo. Repair and iteration also differ. | https://arxiv.org/html/2408.03095 | Unassigned | Pending | None verified | — |
| R103 | Sections 3, 5.2, 6.2; Table 5: ChatGPT branch coverage 65.6%, manual 68.9%; basic prompt baseline. Java; compiler-error feedback, not coverage feedback. | https://arxiv.org/html/2305.04207 | Unassigned | Pending | None verified | — |
| R105 | Sections 3.4, 4.3 Table 10: GPT-3.5 Defects4J cannot-find-symbol share 84.21%; section 4.6 explicitly excludes branch coverage. Java, zero-shot and other prompting strategies. | https://arxiv.org/html/2407.00225 | Unassigned | Pending | None verified | — |
| R107 | Sections 3–5, Table 4: GPT-4 line coverage 92.51%, mutation kill 26.10% among successful meaningful tests; 108 Java programs. No branch result established. | https://arxiv.org/html/2409.17561 | Unassigned | Pending | None verified | — |
| R111 | Sections 3–5, Table 2: Go projects; RATester mean line coverage 26.25% vs ChatUniTest 22.57%; compile rate 61.84%. Context retrieval, not branch feedback. | https://arxiv.org/html/2501.07425 | Unassigned | Pending | None verified | — |
| R198 | PDF p.6 Table 3: HumanEval Codex-4K branch coverage 92.8%, SF110 0.7%; JUnit 5 and JaCoCo; zero-shot context variants, no feedback intervention. | https://joannacss.com/preprints/ease24-preprint.pdf | Unassigned | Pending | None verified | — |
| R185 | 2.2, 4.1, 4.4 Table 4: GPT-4 generates tests from corrected reference source; experts review; independent comparison of manual and semi-automated test construction, 40 vs 175.9 minutes, line and branch coverage measured. | https://arxiv.org/html/2405.04520 | Unassigned | Pending | None verified | — |
| R117 | Sections 3.4, 4.1, 4.5; Figs 6–7, Table 3: 183 Python modules; GPT-4o; pytest; line 83.0%, branch 70.8%; CoverUp 65.3%, CodaMosa 48.3% branch. Coverage across generations 65.2%, 71.2%, 74.1% (metric unspecified in Table 3). Coverage-guided selection of functions, not explicit uncovered-branch prompts. No isolated single-shot no-feedback comparator. TOSEM DOI 10.1145/3830083 supported by V42 and Paperity; direct DOI inaccessible. | https://arxiv.org/html/2503.14000 | Unassigned | Pending | None verified | — |
| R184 | Sections 2.1–2.4, 3.1–3.2, Tables 2–3: Python function-level tests, GPT-4o; branch coverage thresholds 80%/100%, missing-line feedback; retained train/eval mean branch coverage 97.8%/100%. Filtering biases coverage upward; no single-shot comparator. COLM 2025 camera-ready indexed as published; direct OpenReview PDF challenge. arXiv v1 statistics used, not final-version statistics. | https://arxiv.org/html/2503.07358 | Unassigned | Pending | None verified | — |
| R201 | Java focal-method slicing; Table 1 reports coverage and Section 4 evaluates generated tests; published pp.1258–1268. | https://arxiv.org/html/2408.11324 | Unassigned | Pending | None verified | — |
| R205 | Sections 2–3; Table 2: CPR 100%; branch coverage 55.46% vs HITS 45.93%; JaCoCo; 110 tasks; pp.1275–1287. Citation edge indexed by Pith. | https://doi.org/10.1145/3744916.3787769 | Unassigned | Pending | None verified | — |
| R208 | Sections 3, 4.2.1 Table 2; Python; Codex and Llama-2-chat; surviving-mutant feedback, not coverage feedback. Zero-shot before-refining Codex mutation score 72.15%; MuTAP 89.13%; few-shot Llama-2-chat MuTAP 93.57%. No branch coverage outcome established. | https://arxiv.org/html/2308.16557 | Unassigned | Pending | None verified | — |
| R210 | Sections 3.2–3.3, 4.3 Figure 16; Python; GPT-4o; uncovered lines/branches and iterative execution feedback. Ablated LLM-only prompt without coverage or continued chats: overall branch coverage 19% vs 49%; median per-module 7% vs 67% (rounded). Multiple components differ. v4 overall combined coverage vs MuTAP 89% vs 77%, not branch-only. | https://arxiv.org/html/2403.16218 | Unassigned | Pending | None verified | — |
| R211 | Sections 3.2–3.4, 4.1 Table 1, 4.3 Table 2; Python focal methods; CodeGen2/GPT-4; static path constraints, not measured coverage feedback. CodeGen2 baseline completion vs SymPrompt branch coverage 40% vs 44% on 897 methods; unseen subset 45% vs 35%. GPT-4 two-stage baseline is not single-shot. | https://arxiv.org/html/2402.00097 | Unassigned | Pending | None verified | — |
| R213 | Sections 3.4.1, 4.3 Table 6, 5.1 Table 7; Java Defects4J (partly JUnit 3), industrial Maven/JUnit 4; 37 models across tasks. Zero-shot GPT-3.5 correct 49.16%, passing 51.03% (Table 6); compares fine-tuning, not coverage feedback. No branch coverage result established. Table 6 and narrative disagree for DeepSeek; do not extract disputed value. | https://arxiv.org/html/2412.16620 | Unassigned | Pending | None verified | — |
| R216 | Sections III, IV-A, V-A Table V: Java DynaMOSA 346 classes/117 projects; LLM refines newly generated EvoSuite tests. Branch coverage 17.87% vs 18.68%; pass rate 73.27% vs 79.01%. No coverage feedback or single-shot comparator established. | https://arxiv.org/html/2408.11710 | Unassigned | Pending | None verified | — |
| R224 | Sections II, III-B, IV-A/B Table II: JavaScript 25 npm packages, 1684 API functions; GPT-3.5-turbo; median branch 52.8% vs Nessie 25.6%; statement 70.2% vs 51.3%. Error reprompting is not coverage feedback; Nessie is not single-shot LLM. | https://arxiv.org/html/2302.06527 | Unassigned | Pending | None verified | — |
| R227 | Accepted manuscript Section 4.3 Tables 13-14: 207 Java classes/75 projects; ChatGPT GPT-3.5 vs EvoSuite. JaCoCo instruction coverage only, not branch. Example jgaap 83% vs 95% average EvoSuite. No isolated single-shot comparator or coverage feedback established. | https://eprints.gla.ac.uk/324030/3/324030.pdf | Unassigned | Pending | None verified | — |
