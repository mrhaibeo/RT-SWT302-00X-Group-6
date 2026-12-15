# RBL-2 — RQ check (individual) — Nguyen Thai Hai / OpenAlex

- Group 6 · SP27-W5-05 · SWT302 · 2026-12-14 (ICT). [Research gap analysis](rq-validation.md#5-gaps-and-the-rq-that-fills-them) revised 2026-12-15.
- Status: **Provisional individual review; not a locked group RQ.** Prepared from the lecturer's five RBL-2 screenshots supplied 2026-12-14, the 2026-12-11 individual workbook (sheet 6_Evidence_Table, exported evidence-audit.csv), and the original repository snapshot `a63ccc9c9317c7f6c5f48105b71b1a6e6fc63ca7`.
- Sources: [Round 2](03_final_included.csv), [evidence index](evidence-index.csv), [evidence table](evidence-table.md), [PRISMA](prisma-flow.md), [crosscheck](crosscheck.md), [group protocol](../../team-synthesis/review-protocol.md), [IC/EC](../../team-synthesis/ie_criteria.md). The full workbook's extraction is used for the limitations below. It remains provisional: individual extraction is not independent crosscheck. R038's PDF (lecturer archive lienquantt6.pdf, §§III–V) was additionally checked directly, including the rendered Table 2; R064 and R103 were checked against supplied PDF text. No claim of independent reviewer approval.
- The group merged evidence table and RQ evidence map remain incomplete. This is input to PL's future `team-synthesis/rq-validation.md`, not a substitute for that file.

## 1. Literature grounding and counterevidence (Step 2)

### 1.1 Registered RQ and scope

On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

| Element | Exact registered scope | Number of individual papers with the broad near_rq flag | Evidence and remaining check |
|---|---|---:|---|
| P | 100 Java problems from IBM CodeNet / fixed accepted reference solutions | 24 | R001 HITS, Table 2 (120 complex Java methods, 10 projects); R004 JUnitGenie, Table I (2,258 Java methods); R038 Table 1 (four Java projects). These ground Java unit-test generation, not the exact 100 CodeNet problem IDs. CodeNet and TestForge supplied by the lecturer are background sources; confirm the exact subset and reference solution IDs. |
| I | ChatGPT and Claude, iterative JaCoCo uncovered-branch feedback | 12 | R038 §§III.C–D (printed p.54): JaCoCo missed branches plus PIT surviving mutants and repair; R064 §§3.2–3.3: Python SlipCover feedback; SB056 §3.2: JaCoCo feedback with multi-agent generation. Isolated JaCoCo-only feedback for both chosen models not yet established. |
| C | Single-shot prompt without feedback | 12 | R038 §IV.B (p.55), Table 2; R064 §4.3 and Table 1 (LLM-only ablation); SB015 Table 1 (direct vs blind vs guided). Match the same initial prompt, model, reference solution and evaluation; record unequal call budgets. |
| O | JUnit 5 branch coverage measured by JaCoCo | 28 | R038 Table 2, R001 Table 5 (48.12% HITS average), R103 Table II. Do not substitute line coverage, mutation score or branch accuracy for branch coverage. |

These counts use the **existing broad near_rq tags**, not a new exact-match coding. They overlap. All four elements have literature grounding at the conceptual level; the exact sample and the content of the feedback still require verification.

### 1.2 Evidence-table entry gate (PL's Step 1 — provisional checks)

- Count: 44 individual INCLUDE = 44 evidence-index rows = 44 full extraction rows in the supplied workbook. The individual threshold of 12 is exceeded; group unique count has not been reconciled.
- Workbook contains the ten required columns, including tools, dataset, metric, comparator, results, code, limitations, near_rq and confidence. Some cells are legitimately N/A; verify that results and metrics are specific and locators resolve before synthesis. The [full extraction](evidence-table.md) is available alongside the shorter CSV index.
- Imported confidence: 38 High, 6 Medium. Three pilot records R038/R064/SB056 await independent crosscheck; the other 41 entries are provisional. RBL-1 remains 86 UNSURE (161 Round 2, 44 INCLUDE, 31 EXCLUDE).
- The provided screenshots refer to five gates P1–P5, but their complete definitions are not visible. Do not mark all five as passed or invent missing conditions. PL must reconcile the merged table, counts, duplicates and evidence before group approval.

### 1.3 Comparison of all 44 INCLUDE papers

✓ = existing broad near_rq flag, — = not assigned. The limitation column is the wording imported from the individual workbook's Threats to Validity column, not a new independent full-text extraction. Full-text source column records the workbook's source; any uncertainty remains for crosscheck. Do not treat missing evidence as proof that a technique has never been used.

| ID | Paper | P | I | C | O | Confidence | Author limitations / extraction note | Full-text source recorded in workbook |
|---|---|---|---|---|---|---|---|---|
| R001 | HITS: High-coverage LLM-based Unit Test Generation via Method Slicing | ✓ | — | — | ✓ | High (4/4) | 5.4: dataset nhỏ do giới hạn chi phí (bỏ dự án có hơn 30 phương thức phức tạp); chỉ thử một LLM (gpt-3.5-turbo) nên chưa biết khái quát sang LLM khác; LLM có thể đã nhớ 6 dự án có trong dữ liệu huấn luyện. | arXiv 2408.11324 (https://arxiv.org/pdf/2408.11324), bản ASE 2024; đọc 2026-12-11. |
| R003 | TESTEVAL: Benchmarking Large Language Models for Test Case Generation | — | — | — | ✓ | High (4/4) | Mục Limitations: chỉ đánh giá Python (tác giả cho rằng lời giải LeetCode ở ngôn ngữ khác có logic tương tự nhưng chưa kiểm); bài LeetCode có thể khác phần mềm thực tế (dù độ phức tạp trung bình 13.35, cao hơn CodaMOSA 5.85). | ACL Anthology PDF: https://aclanthology.org/2025.findings-naacl.197.pdf; đọc 2026-12-11. |
| R004 | Navigating the Labyrinth: Path-Sensitive Unit Test Generation with Large Language Models | ✓ | — | — | ✓ | High (3/4) | V-B: bùng nổ số đường đi ở phương thức nhiều nhánh (99% phương thức có dưới 100 đường CFG); test đôi khi dùng API không tương thích phiên bản hoặc thư viện không có; 'valid' chỉ nghĩa là chạm tới focal method, chưa chắc phát hiện lỗi (rủi ro chất lượng oracle); tính ngẫu nhiên của EvoSuite, Randoop và LLM (giảm bằng dataset cố định và 4 mức ngân sách thời gian). | arXiv 2509.23812 (https://arxiv.org/pdf/2509.23812), bản ASE 2025; đọc 2026-12-11. |
| R005 | CGTest: A hybrid coverage-guided framework for cost-effective unit test generation | ✓ | — | — | ✓ | High (3/4) | Mục 6: nội tại – một số baseline không có gói tái lập nên tác giả cài lại theo mô tả, có thể khác bản gốc; biến thiên giữa các LLM (dùng cùng DeepSeek-Instruct-6.7B trừ RQ3); bên ngoài – chỉ đánh giá phương thức Java (chưa kiểm ngôn ngữ khác). | Bản preprint SSRN (https://ssrn.com/abstract=6140639) trong thư mục 'PDF tai lieu' của nhóm (de192b5a-…-meca.pdf, 14 trang); bản JSS 2026 không mở được; đọc 2026-12-11. |
| R010 | Mutation-Guided Unit Test Generation With a Large Language Model | ✓ | — | — | ✓ | High (4/4) | III-C: nội tại – độ đúng của cài đặt, cấu hình LLM (temperature, top-p, độ dài) và tính ngẫu nhiên; bên ngoài – chỉ đối tượng mức phương thức (Defects4J để sau), chỉ một LLM (Llama-3.3); cấu trúc – mutant tương đương (PITest chỉ giảm bớt), vấn đề oracle (giả định mã gốc đúng), không loại trừ rò rỉ dữ liệu huấn luyện. | arXiv 2506.02954v8 (https://arxiv.org/pdf/2506.02954), bản IEEE TSE 2026; đọc 2026-12-11. |
| R011 | Less Is More: On the Importance of Data Quality for Unit Test Generation | ✓ | — | — | ✓ | High (4/4) | 5.2: luật heuristic chỉ áp dụng cho Java; gán nhãn thủ công mang tính chủ quan; lấy mẫu ngẫu nhiên 50,000 cặp có thể bỏ sót loại nhiễu; dùng Cobertura để khớp Defects4J; có thể rò rỉ dữ liệu giữa Defects4J và dữ liệu coverage (giảm bằng cách bỏ focal method trùng tên). | arXiv 2502.14212 (https://arxiv.org/pdf/2502.14212), bản FSE 2025; đọc 2026-12-11. |
| R014 | Optimizing Context and Cost in LLM ‐Based Unit Test Generation: A Study on External Dependency Retrieval Strategies | ✓ | — | — | ✓ | High (4/4) | Mục 9: nội tại – mã giải dịch có thể khác mã gốc (giảm bằng CFR và vòng sửa của ChatUniTest); cấu trúc – branch coverage là đại diện duy nhất cho hiệu quả test, token là đại diện cho chi phí, thời gian chịu ảnh hưởng độ trễ mạng của API (đã loại 4/3,200 và 56/7,240 lần chạy bất thường); bên ngoài – gắn với ChatUniTest và Java/Maven, EDR chỉ lấy phụ thuộc có trong kho Maven cục bộ, nghiên cứu chính dựa trên Codestral-2501 (đã lặp lại cut vs ecr trên 2 LLM khác); kết luận – dùng kiểm định và hiệu chỉnh đa so sánh. | PDF bản Expert Systems 43(10), 2026 (truy cập mở, CC BY 4.0) trong thư mục 'PDF tai lieu' của nhóm; đọc 2026-12-11. |
| R018 | Large Language Models for C Test Case Generation: A Comparative Analysis | — | — | — | — | High (3/4) | N/A – không có mục Threats to Validity; bài chỉ nêu branch/path/mutation là việc làm sau (3.3.2). | MDPI (truy cập mở): https://www.mdpi.com/2079-9292/14/11/2284; đọc 2026-12-11. |
| R020 | ChatUniTest: A Framework for LLM-Based Test Generation | ✓ | — | — | — | Medium (2/4) | Không có mục Threats to Validity (bài công cụ 5 trang); trong bài có nêu: Cli và Csv có thể nằm trong dữ liệu huấn luyện của GPT-3.5; TestSpark lỗi ở Csv do vượt giới hạn token; EvoSuite lỗi ở Ecommerce do không tương thích JDK. | arXiv 2305.04764 (https://arxiv.org/pdf/2305.04764), bản FSE Companion 2024; đọc 2026-12-11. |
| R023 | Test vs Mutant: Adversarial LLM Agents for Robust Unit Test Generation | ✓ | — | — | ✓ | High (4/4) | Mục 6: cấu trúc – phụ thuộc độ chính xác chú thích của Defects4J/GrowingBugs và công cụ Cobertura; test và mutant dựng trên bản đã sửa (tác giả coi là hạn chế thật); nội tại – có thể rò rỉ dữ liệu dù dùng dự án GrowingBugs sau mốc huấn luyện, ablation chỉ trên 50 bug, LLM vẫn không tất định; bên ngoài – chỉ 2 hệ sinh thái (Java, Python), ít công cụ, phần Python nhỏ, ít LLM được thử. | arXiv 2602.08146 (https://arxiv.org/pdf/2602.08146), bản ISSTA 2026 (PACMSE); đọc 2026-12-11. |
| R028 | SGTest: A Semantics-Guided Framework for LLM-Driven Unit Test Generation | ✓ | — | — | ✓ | High (3/4) | V: đầu ra LLM ngẫu nhiên (tác giả chọn ChatGPT-3.5 vì API ổn định); chỉ 5 dự án Java, có thể không đại diện phần mềm công nghiệp. | PDF kỷ yếu SEKE 2025: https://ksiresearch.org/seke/seke25paper/paper043.pdf; đọc 2026-12-11. |
| R029 | LSPAI: An IDE Plugin for LLM-Powered Multi-Language Unit Test Generation with Language Server Protocol | ✓ | — | — | — | Medium (2/4) | Không có mục Threats to Validity; bài nêu: mức tăng ở Python nhỏ vì tính động của Python hạn chế phát hiện lỗi qua LSP; Copilot chỉ thử với GPT-4o; coverage có thể thấp hơn EvoSuite; tích hợp chỉ ở mức prompt engineering (4.1, 4.2, 5). | PDF của tác giả: https://gwihwan-go.github.io/files/papers/FSE-Industry25-LSPAI.pdf (FSE Companion 2025, tr. 144–149); đọc 2026-12-11. |
| R030 | LLM Driven Unit Test Case Generation Using Agentic AI | — | ✓ | — | — | Medium (2/4) | N/A – không có mục Threats to Validity/Limitations; mục 6 (hướng phát triển) nêu hỗ trợ nhiều ngôn ngữ và thử LLM khác là việc chưa làm. | PDF của tạp chí: https://irojournals.com/jucct/article/download/1818/1646/3264; đọc 2026-12-11. |
| R034 | A Logic-Guided and Explainable Approach to LLM-Based Unit Test Generation | ✓ | — | — | ✓ | High (4/4) | Không có mục Threats to Validity riêng; phần hạn chế nêu: số tổ hợp điều kiện tăng theo hàm mũ ở phương thức phức tạp; khó áp dụng cho chương trình phụ thuộc môi trường (đối tượng thử chủ yếu không phụ thuộc ngoài); phụ thuộc khả năng suy luận của LLM; nguy cơ assertion nhất quán nhưng sai nghĩa; 9 ca thất bại trên HumanEval-X (sai suy luận đường đi 33.33%, sửa không hội tụ 33.33%, suy luận oracle sai 22.22%, môi trường 11.11%). | MDPI (truy cập mở): https://www.mdpi.com/2076-3417/16/5/2542; đọc 2026-12-11. |
| R038 | Large Language Models for Automated Software Test Generation | ✓ | ✓ | ✓ | ✓ | High (4/4) | V.D: chỉ 4 dự án Java nên chưa kiểm được khả năng khái quát; chi phí GPT-4 có thể cản trở áp dụng; điểm readability do người chấm nên chủ quan (3 người); không loại trừ hoàn toàn khả năng rò rỉ dữ liệu huấn luyện. | PDF của tạp chí: https://www.eduresearchjournal.com/index.php/ijitrs/article/download/642/616 (đọc 2026-12-11). |
| R056 | Impact of code context and prompting strategies on automated unit test generation with modern general-purpose large language models | — | — | ✓ | ✓ | Medium (2/4) | Bài thừa nhận đối tượng rất nhỏ (12 phương thức) nên khó khái quát; mutant thiết kế tay; đếm kịch bản bằng tay; phiên bản model có thể thay đổi theo nhà cung cấp; rò rỉ dữ liệu chỉ được giảm, chưa loại trừ. | arXiv 2507.14256 (https://arxiv.org/pdf/2507.14256), bản JSS 2026; đọc 2026-12-11. |
| R058 | An Empirical Evaluation of Using Large Language Models for Automated Unit Test Generation | — | — | — | ✓ | High (4/4) | Nội tại – snippet khớp theo tên hàm nên hàm trùng tên có thể lấy nhầm ví dụ; cấu trúc – assertion không tầm thường chỉ là ngưỡng thấp cho chất lượng oracle, chưa đánh giá khả năng đọc; bên ngoài – chỉ 25 package npm và JavaScript; kiểm khả năng ghi nhớ bằng package GitLab và độ tương đồng (92.8% test có độ tương đồng ≤ 0.5, không có bản sao). | arXiv 2302.06527 (https://arxiv.org/pdf/2302.06527), bản IEEE TSE; đọc 2026-12-11. |
| R062 | Synthesizing File-Level Data for Unit Test Generation with Chain-of-Thoughts via Self-Debugging | — | ✓ | ✓ | ✓ | High (4/4) | Bên ngoài – pymethod2test có thể thiếu một số dự án (vd PyTorch, TensorFlow bản mới do lỗi tương thích), giảm bằng cách bỏ repo trùng; nội tại – ảnh hưởng của việc đo đạc (tác giả kiểm tay vài chục file); giả định file nguồn là hành vi đúng trong khi có thể chứa lỗi (5.1). | arXiv 2602.03181 (https://arxiv.org/pdf/2602.03181), bản ASE 2026; đọc 2026-12-11. |
| R064 | CoverUp: Effective High Coverage Test Generation for Python | — | ✓ | ✓ | ✓ | High (4/4) | 4.2 và 5: kết quả có thể đổi theo bộ benchmark (tác giả nêu thấy coverage cao tương tự ở package khác); module thiếu trong môi trường chạy bị bỏ qua, ảnh hưởng cả CoverUp và CodaMosa; chỉ phát triển và đánh giá với họ GPT-4 nên kết quả phụ thuộc model; timeout ở youtube_dl, ngữ cảnh yếu với import có điều kiện, loại cả phản hồi khi một test hỏng. | arXiv 2403.16218v4 (https://arxiv.org/pdf/2403.16218v4), bản tương ứng FSE 2025; đọc 2026-12-11. |
| R066 | Enhancing LLM’s Ability to Generate More Repository-Aware Unit Tests Through Precise Context Injection | ✓ | — | — | — | High (3/4) | VI-D: hiệu năng (thời gian truy vấn language server, ngữ cảnh lớn – đề xuất cache, truy xuất tăng dần, cắt bớt); khả năng mở rộng sang kho mã lớn (truy xuất lâu hơn, tràn cửa sổ ngữ cảnh, phụ thuộc liên module phức tạp). | PDF bản ASE 2025 (bản chép trên tsingpig.github.io): https://tsingpig.github.io/files/ASE%202025%20papers/ASE%202025/pdfs/ASE2025-5DQL9ko9OwpjaORDC0qal7/573300a623/573300a623.pdf; link vinci-grape.github.io ghi ở sheet 03 không mở được; đọc 2026-12-11. |
| R067 | Knowledge Matters: Injecting Project and Testing Knowledge into LLM-based Unit Test Generation | ✓ | — | — | ✓ | High (4/4) | Chỉ dùng một phiên bản LLM để công bằng; baseline cài lại hoặc chỉnh từ code chính thức; chỉ đánh giá Java (ngôn ngữ khác cần công cụ AST khác); khả năng đọc và bảo trì đánh giá chủ quan, mẫu người tham gia nhỏ và có thể thiên lệch. | arXiv 2511.14224v3 (https://arxiv.org/html/2511.14224v3), bản ICSE 2026; đọc 2026-12-11. |
| R078 | Benchmarking LLMs for Unit Test Generation from Real-World Functions | — | — | — | ✓ | High (4/4) | 7.5: nội tại – greedy decoding và Docker cố định để giảm ngẫu nhiên; bên ngoài – chỉ Python, 12 model, có thể không chuyển sang ngôn ngữ khác hay codebase lớn hơn; cấu trúc – coverage và mutation score là đại diện chưa hoàn hảo, BigCodeBench chỉ là đại diện cho năng lực code, prompt 'mới và khác biệt' có thể được hiểu khác nhau. | arXiv 2508.00408 (https://arxiv.org/pdf/2508.00408), bản ACM TOSEM 2026; đọc 2026-12-11. |
| R086 | Generating Project-Specific Test Cases with Requirement Validation Intention | ✓ | — | — | — | High (4/4) | Ý định chủ yếu do LLM tổng hợp, có thể khác ý định do lập trình viên viết; LLM có thể đã nhớ mã test (giảm bằng prompt 'unlearning' trong ngữ cảnh); tính không tất định của LLM (giảm bằng temperature 0); kết quả trên dự án lâu năm, chưa kiểm với repo mới hoặc ít test. | arXiv 2507.20619 (https://arxiv.org/pdf/2507.20619), bản ISSTA 2026 (PACMSE); đọc 2026-12-11. |
| R096 | Automated Test Case Generation For Ai-Intensive Systems: an Nlp-Based Comparative Evaluation of Large Language Models | ✓ | — | ✓ | ✓ | High (4/4) | VI: kết quả phụ thuộc chất lượng model và prompt; sửa lỗi chỉ giới hạn ở lỗi biên dịch; chưa đánh giá khả năng đọc, bảo trì, quy ước dự án; vấn đề oracle chỉ giải quyết một phần. III-C: test của EvoSuite vừa làm mẫu few-shot vừa làm chuẩn so độ tương đồng – có thể gây nhiễu. | PDF của tạp chí: https://www.svedbergopen.com/index.php/ijaiml/article/download/1637/1058; đọc 2026-12-11. |
| R103 | How well LLM-based test generation techniques perform with newer LLM versions? | ✓ | ✓ | — | ✓ | High (3/4) | VIII (bài đặt tên 'Threads'): bên ngoài – so sánh công cụ dựa trên nền ChatUniTest, đã thử nhiều model; nội tại – biến thiên và tính không tất định của model (temperature 0.1, nhiều họ model); cấu trúc – rò rỉ dữ liệu (chia kho đã thấy/chưa thấy theo ngày tạo). | arXiv 2601.09695 (https://arxiv.org/pdf/2601.09695) và PDF bản ICST 2026 trong thư mục 'PDF tai lieu' của nhóm (số ở Table I–II khớp); đọc 2026-12-11. |
| R109 | SKY UNIT: AN LLM-DRIVEN UNIT TEST GENERATOR FOR EMBEDDED C | — | — | — | ✓ | Medium (2/4) | Phần Failure Analysis and Limitations / Validity Concerns: phụ thuộc phần cứng (thanh ghi, DMA, ngắt) làm 7 file không dùng được; logic trạng thái nhiều bước; VectorCAST không stub được một số hàm nội bộ/static; nội tại – tỉ lệ pass đã gồm vòng sửa, không báo riêng lần đầu; bên ngoài – một dòng sản phẩm, một trình biên dịch, một framework, một đích ARM; cấu trúc – coverage chỉ là đại diện, test phản ánh điều LLM đoán chứ không phải yêu cầu. | PDF của IACIS: https://iacis.org/iis/2026/1_iis_2026_677-689.pdf; đọc 2026-12-11. |
| R120 | Program Structure-aware Language Models: Targeted Software Testing beyond Textual Semantics | — | — | — | ✓ | High (3/4) | Mục 6 (Limitations): huấn luyện trên ít dự án, khái quát giữa dự án yếu; sinh test nhắm từng nhánh tốn kém với hệ thống lớn nhiều nhánh; CPG tĩnh có thể chứa nhánh không tới được (đề xuất phân tích động). | ACL Anthology PDF: https://aclanthology.org/2026.findings-acl.540.pdf; đọc 2026-12-11. |
| SB001 | Automated Unit Test Improvement using Large Language Models at Meta | — | — | — | — | High (4/4) | Kết quả triển khai bị nhiễu (tăng coverage khó dần khi test tích luỹ, cấu hình nhiều lần thử bị thiệt); cỡ mẫu không đều giữa các temperature và LLM; không công bố chi tiết LLM vì lý do thương mại; chỉ dùng line coverage (branch coverage không có ở quy mô Meta); Facebook có nhiều test viết tay hơn Instagram khoảng 10 lần; bối cảnh test-a-thon có thể làm kỹ sư hăng hái hơn; test sinh ra thường gần trùng nhau, một số thiếu assertion, một số giống test tích hợp; LLM có thể chép phong cách code lỗi thời. | arXiv 2402.09171 (https://arxiv.org/pdf/2402.09171), bản FSE 2024 Companion; đọc 2026-12-11. |
| SB002 | Code-Aware Prompting: A Study of Coverage-Guided Test Generation in Regression Setting using LLM | — | — | ✓ | ✓ | High (3/4) | Chỉ Python và 2 model nên khó khái quát; CodeGen2 có thể đã nhớ focal method (đã giảm nhưng chưa loại trừ); metric có thể không phản ánh hết giá trị của test; giả định bối cảnh hồi quy (focal method đã đúng) nên test có thể không tìm được lỗi cài đặt. | arXiv 2402.00097 (https://arxiv.org/pdf/2402.00097), bản FSE 2024; đọc 2026-12-11. |
| SB003 | Effective Test Generation Using Pre-trained Large Language Models and Mutation Testing | — | — | ✓ | — | High (3/4) | Nội tại – không thay đổi chỉ dẫn và ví dụ few-shot, rút gọn tham lam có thể chưa tối ưu, chỉ xét assertion kiểu nguyên thủy, prompt sửa cú pháp không kèm thông báo lỗi; cấu trúc – mutant là nhân tạo, không đo coverage; bên ngoài – chỉ Python, 2 dataset; độ tin cậy – LLM được cập nhật có thể khiến không tái lập chính xác. | arXiv 2308.16557 (https://arxiv.org/pdf/2308.16557), bản Information and Software Technology 2024; đọc 2026-12-11. |
| SB015 | From Greedy Steps to Global Optimization: Learning Sequential Test Suite Generation | — | ✓ | ✓ | ✓ | High (4/4) | Nội tại – rủi ro cài đặt (giảm bằng thư viện chuẩn và kiểm tay), rò rỉ dữ liệu được giảm nhờ ULT và LCB, baseline dùng cấu hình chính thức; bên ngoài – chỉ Python, ULT kém đại diện cho kiểm thử hệ thống công nghiệp, phụ thuộc lớp phức tạp có thể gây khó cho môi trường RL; cấu trúc – mutant tương đương có thể làm giảm mutation score (thiên lệch như nhau cho mọi phương pháp). | arXiv 2604.01799 (https://arxiv.org/pdf/2604.01799), bản Proc. ACM Softw. Eng. 2026; đọc 2026-12-11. |
| SB021 | Escaping the Self-Repair Trap: Improving Test Oracle Generation via Dual-Context Awareness | ✓ | — | ✓ | — | High (4/4) | Nội tại – LLM không tất định (temperature 0.2, chạy 3 lần, không thấy test flaky); cấu trúc – cô lập cache, áp dụng cùng biện pháp bảo vệ cho baseline, tác dụng phụ của truy vấn chỉ kiểm một phần (1.60% bị đánh dấu), JDB có thể lỗi với mock nặng hoặc mã bất đồng bộ; bên ngoài – có thể rò rỉ dữ liệu (độ chính xác thấp của Direct Prompting cho thấy ít), chỉ 2 model trong đánh giá chính, chỉ bài một assertion. | arXiv 2608.05917 (https://arxiv.org/html/2608.05917), bản ASE 2026; đọc 2026-12-11. |
| SB022 | Evaluating and Mitigating the Misguidance Effect of Buggy Code in LLM-Generated Unit Tests | ✓ | — | ✓ | ✓ | High (4/4) | Bên ngoài – chỉ Defects4J; mã độc quyền hoặc nhiều phụ thuộc có thể thiếu ngữ cảnh; docstring mức phương thức có thể bỏ sót trạng thái; nội tại – gán nhãn docstring thủ công có tính chủ quan (có báo κ); cấu trúc – LLM ngẫu nhiên (temperature 0 khi có thể), có thể nhiễm dữ liệu (test Defects4J có thể nằm trong dữ liệu huấn luyện), prompt nâng cao có thể sinh hành vi ảo. | arXiv 2607.22883 (https://arxiv.org/html/2607.22883), bản ISSTA 2026 (PACMSE 3(ISSTA)); đọc 2026-12-11. |
| SB023 | Type-aware LLM-based Test Generation for Python Programs | — | ✓ | — | ✓ | High (3/4) | Kết quả phụ thuộc một LLM (GPT-4o); codebase lớn và hàm rất dài có thể làm giảm hiệu quả so khớp RAG và vượt giới hạn token. | arXiv 2503.14000 (https://arxiv.org/html/2503.14000) – bản preprint mang tên 'LLM-based Unit Test Generation for Dynamically-Typed Programs', không phải bản TOSEM 2026; đọc 2026-12-11. |
| SB037 | MR-Coupler: Automated Metamorphic Test Generation via Functional Coupling Analysis | ✓ | — | — | — | High (4/4) | Tính đại diện của LLM (chọn từ bảng xếp hạng EvalPlus); nhiễm dữ liệu (tập con sau mốc huấn luyện: hợp lệ 73.17% vs 71.84%, báo động giả 9.52% vs 14.16%; không thấy rò rỉ từ ví dụ ở 50 đối tượng lỗi); chỉ đánh giá Java; chất lượng chuẩn (99/100 MTC của người lấy mẫu là hợp lệ). | arXiv 2604.10126 (https://arxiv.org/html/2604.10126), bản Proc. ACM Softw. Eng. 3(FSE) 2026; đọc 2026-12-11. |
| SB038 | Beyond Coverage: Automatic Test Suite Augmentation for Enhanced Effectiveness using Large Language Models | ✓ | — | — | — | High (4/4) | 5.6: cấu trúc – mutant tương đương không xác định được nên không xử lý riêng; giới hạn số vòng để tránh lặp vô hạn; nội tại – có thể rò rỉ dữ liệu (giảm bằng sinh mutant và test mới), bỏ test quá khớp khỏi pass@k; bên ngoài – có thể không khái quát ngoài 1,035 phương thức từ 526 bài và 27 dự án. | Bản tác giả (Glasgow eprints): https://eprints.gla.ac.uk/397763/1/397763.pdf, bản OOPSLA 2026; đọc 2026-12-11. |
| SB044 | Code-A1: Adversarial Evolving of Code LLM and Test LLM via Reinforcement Learning | — | — | — | — | High (4/4) | Cần lời giải đúng để kiểm test sinh ra; chỉ test dạng assertion (không gồm test có trạng thái, I/O, property-based); chủ yếu đánh giá Python mức hàm, chưa chứng minh chuyển sang ngôn ngữ khác hay ngữ cảnh dài. | ACL Anthology PDF: https://aclanthology.org/2026.findings-emnlp.480.pdf; đọc 2026-12-11. |
| SB046 | Change And Cover: Last-Mile, Pull Request-Based Regression Test Augmentation | — | ✓ | ✓ | — | High (3/4) | Cấu trúc – 2 người review thay cho lập trình viên gốc, điểm chất lượng chủ quan; nội tại – phụ thuộc thiết lập môi trường tự động, thiết kế prompt và model, không có cơ chế chặn test ảo, giả định PR không có lỗi và chỉ giữ test pass; bên ngoài – chỉ 3 dự án Python có thể nằm trong dữ liệu huấn luyện, chưa rõ khái quát sang ngôn ngữ/miền khác. | arXiv 2601.10942 (https://arxiv.org/html/2601.10942), bản ICSE 2026; đọc 2026-12-11. |
| SB052 | UnitTenX: Generating Tests for Legacy Packages with AI Agents Powered by Formal Verification | — | ✓ | — | — | Medium (2/4) | Mục 6: chỉ một codebase nên khó khái quát; điểm chất lượng do LLM chấm mang tính chủ quan; không có metric phát hiện lỗi khách quan; đề xuất đưa coverage khách quan vào điểm Reflection. | CEUR-WS Vol-4075 paper 5: https://ceur-ws.org/Vol-4075/paper5.pdf; đọc 2026-12-11. |
| SB055 | TestWeaver: Execution-aware, Feedback-driven Regression Testing Generation with Large Language Models | — | ✓ | — | ✓ | High (3/4) | Slicing cài lại có thể thiếu ngữ cảnh lớp phụ thuộc; LLM đôi khi sinh test không chạy được; dòng khó đạt có thể không có test gần nhất; giới hạn số lần thử cố định; chỉ một LLM (DeepSeek) và chỉ Python; công cụ phân tích bên thứ ba có thể gây lỗi; độ trễ mạng ảnh hưởng số lần gọi API. | arXiv 2508.01255 (https://arxiv.org/html/2508.01255), bản ICSE 2026; đọc 2026-12-11. |
| SB056 | Hallucination to Consensus: Multi-Agent LLMs for End-to-End JUnit Test Generation | ✓ | ✓ | — | ✓ | High (4/4) | 6.2: không có tập lỗi thật, mutation score chỉ là đại diện cho khả năng tìm lỗi; kết quả phụ thuộc LLM được chọn (rò rỉ dữ liệu được giảm bằng cách dùng mutant); tính ngẫu nhiên của LLM (giảm bằng 3 lần lặp và kiểm định); chỉ 2 bộ dữ liệu, chưa xử lý phụ thuộc ngoài; cách so với TOGLL bất lợi cho CANDOR. | arXiv 2506.02943 (https://arxiv.org/html/2506.02943); bản xuất bản: TOSEM 35(12), 2026-11-18; đọc 2026-12-11. |
| SB060 | Beyond Heuristics? Rethinking Targeted Unit Test Generation in the Era of LLM Agents | ✓ | — | — | — | High (4/4) | 5.2: nội tại – có thể nhiễm dữ liệu (giảm bằng 41 bug sau mốc huấn luyện), phân loại lỗi mang tính chủ quan; bên ngoài – chỉ ngoại lệ runtime Java từ dự án mã nguồn mở, không có Python hay lỗi đồng thời; cấu trúc – có thể dương tính giả do đường ngoại lệ ngẫu nhiên (giảm bằng so stack trace), thiên lệch cấu hình baseline và ngân sách. | LIPIcs (truy cập mở): https://drops.dagstuhl.de/storage/00lipics/lipics-vol394-esem2026/LIPIcs.ESEM.2026.47/LIPIcs.ESEM.2026.47.pdf; đọc 2026-12-11. |
| SB061 | CodaMosa: Escaping Coverage Plateaus in Test Generation with Pre-trained Large Language Models | — | ✓ | — | — | High (4/4) | Nội tại – đầu ra Codex có thể không được chuyển đổi đầy đủ/đúng; bên ngoài – có thể không khái quát cho mọi module Python, nhiều module không khác biệt có ý nghĩa; cấu trúc – coverage chỉ là đại diện không hoàn hảo cho khả năng tìm lỗi. | PDF bản ICSE 2023 trên trang Microsoft Research: https://microsoft.com/en-us/research/uploads/prod/2023/03/codamosa_icse23.pdf; đọc 2026-12-11. |
| SB062 | Evaluating and Improving ChatGPT for Unit Test Generation | ✓ | — | ✓ | ✓ | High (4/4) | Tính ngẫu nhiên của ChatGPT (giảm bằng chạy ChatTester 3 lần; nghiên cứu thực nghiệm không lặp); khả năng khái quát của benchmark (dùng tập đánh giá riêng và kiểm thêm Python); có thể rò rỉ dữ liệu huấn luyện (khoảng cách Levenshtein lớn so với test viết tay, chỉ 5% dưới 200 ký tự). | arXiv 2305.04207 (https://arxiv.org/pdf/2305.04207), bản Proc. ACM Softw. Eng. 1(FSE) 2024; đọc 2026-12-11. |

### 1.4 Priority counterevidence (nine INCLUDE with >=3 broad flags)

| Paper | Broad near_rq | Reported evidence and locator | Difference from exact RQ / challenge |
|---|---|---|---|
| [R038 — LLM-Test](https://doi.org/10.63090/ijitrs/3139.3209.0022) | P I C O | [§§III.C–IV.B and Table 2, printed pp. 54–56](https://www.eduresearchjournal.com/index.php/ijitrs/article/download/642/616/3468#page=3) report 81.5% branch coverage versus 74.4% for zero-shot GPT-4 (+7.1 points) and 77.2% for few-shot GPT-4. | Four Java projects, GPT-4, up to ten rounds, JaCoCo, PIT and repair. Exact call count for zero-shot is unclear. See [the baseline discrepancy](rq-validation.md#3-closest-paper-and-alignment-table). |
| [R062 — Repo-Smith](https://arxiv.org/abs/2602.03181) | I C O | Earlier Round-2 audit Table 1: R5 52.90% branch vs R0 33.90%; full evidence extraction Table 3/4 also reports fine-tuned results. | Python; self-debugging combines execution, coverage and mutation feedback in **training data synthesis**. Recheck I/C for inference-time intervention; not direct evidence of same experiment. |
| [R064 — CoverUp](https://doi.org/10.1145/3729398) | I C O | [Table 1 and Fig. 17](https://arxiv.org/pdf/2403.16218v4#page=17) give 49.2% versus 19.0% branch coverage for the complete system and the LLM-only ablation, and show component removals separately. | Python and SlipCover. Several components change in the full comparison. The workbook’s Table 5 attribution for a −1.6 point change could not be reproduced in v4 and is excluded from the gap argument. |
| [R096 — NLP-based comparative evaluation](https://doi.org/10.51483/IJAIML.6.3.2026.37-51) | P C O | [Table V, printed p. 45](https://www.svedbergopen.com/index.php/ijaiml/article/download/1637/1058#page=9) gives GPT-5.5 chain-of-thought 67.4% versus zero-shot 52.8%, and Claude Opus 4.7 65.8% versus 51.4%. | This Java comparison varies prompting strategies. It gives no within-model estimate for returning JaCoCo branch counts. |
| [R103 — Newer LLM Versions](https://doi.org/10.1109/ICST69053.2026.00040) | P I O | [Table II, p. 6](https://arxiv.org/pdf/2601.09695v2#page=6) gives method-level LLM-Plain 35.33%, HITS 29.49% and CoverUp 25.11% with GPT-4o-mini. | Java. The plain method permits up to five repair iterations (Fig. 1 and accompanying text). Table VI prints 35.35% for the corresponding row. We use Table II consistently for this comparison. Neither table establishes an advantage over one request. |
| [SB015 — TestDecision](https://doi.org/10.1145/3832162) | I C O | [Pilot, §2.2 and Table 1](https://arxiv.org/pdf/2604.01799v2#page=4) compare direct, blind and guided generation for three models. Qwen2.5-Coder-7B scores 38.77%, 43.52% and 43.49%. | The pilot uses Python, uncovered lines and branches. Relative to blind iteration, guided generation is within 0.03 points for two models and 2.58 points higher for the third. |
| [SB022 — Misguidance effect](https://doi.org/10.1145/3832204) | P C O | Table 12 (non-buggy code): 66.61% branch for code vs 69.58% enhanced method. | Defects4J; documentation/prompt method, not branch feedback. |
| [SB056 — CANDOR](https://doi.org/10.1145/3803418) | P I O | [§§3.2, 4.2 and Table 1](https://arxiv.org/pdf/2506.02943v7#page=7) give 95.0% branch coverage on HumanEvalJava, 94.9% on LeetCode-Medium and 98.0% on LeetCode-Hard. | The planner receives uncovered lines. The GPT-3.5 Turbo comparator includes test fixing. Keep the original tags pending review of the intervention and call limit. |
| [SB062 — ChatTester](https://doi.org/10.1145/3660783) | P C O | Table 10: zappos-json 5.2% vs 21.5% branch (ChatGPT vs ChatTester). | Java/JUnit 4, compiler feedback, not branch feedback. |

Other counterevidence to retain outside the INCLUDE set: R007 YATE (excluded IC-T in Round 2, see the [conflicting configuration labels](#23-counterevidence-and-limits-of-inference) before interpreting the ablation); R021 FeedbackLLM (IC-T exclusion; I relevant, P/C/O not yet verified); R134 TestForge (publication status unresolved; distinguish feedback-driven preprint from the separate published benchmark). Lecturer-supplied TestART and LegaTest remain separate candidate materials: check DOI, paper identity, PICO and team dedup rather than add to the 44. No excluded or uncertain record is counted as INCLUDE.

### 1.5 Conclusion about novelty — one of the lecturer's four outcomes

The provisional course classification is **Replication (4/4 match)** because R038 is already tagged P I C O. At the level of the exact design, this is a **contextual replication with a controlled extension**. The study would restrict the additional execution information to JaCoCo branch counts, exclude mutation guidance and estimate the change from one call to a guided workflow for two fixed models on the same 100 accepted Java solutions. Both the extra calls and the information change. Section 2.4 specifies the additional comparison needed to separate them.

Retain the registered question conditionally. The group still needs to reconcile the evidence, the open decisions and possible matches such as CANDOR and YATE before PL/GV approval.

## 2. Research gaps and candidate RQ (end of Step 2)

### 2.1 Original gap hypothesis

The original working hypothesis was that directing the generator to missed branches would increase coverage over one prompt. This is a retrospective reconstruction. No dated statement written before counting the papers was available. The [research gap synthesis](rq-validation.md#5-gaps-and-the-rq-that-fills-them) develops the narrower question that survives comparison with earlier studies.

**How the evidence was selected.** On 15 December 2026, the individual review revisited the studies cited for dataset and model limitations, examined the closest comparisons in §1.4 and [searched for contrary evidence](search-log.md#9-updates). For each comparison the relevant checks were the unit under test, model version, information returned after execution, opportunity for another request and definition of coverage. A reported difference was retained with its original comparator. Percentages from different datasets were never pooled.

The starting set is the 44 INCLUDE rows in [Round 2](03_final_included.csv). Filtering their existing tags successively gives 28 with O, 16 with P and O, three with P, I and O (R038, R103, SB056), and one with all four (R038). Restricting attention to that last row would miss SB015, which has a particularly informative control despite using Python. The external studies in §2.3 are kept separate from these counts.

**Sensitivity to the evidence set.** We joined [the evidence index](evidence-index.csv) to Round 2 by record ID and counted rows whose space-separated `near_rq` tags contain every letter in each column heading. The restrictions below are diagnostic views of the same file. None changes eligibility.

| Records retained for the check | Records | O | P and O | P, I and O | All four |
|---|---:|---:|---:|---:|---:|
| All INCLUDE | 44 | 28 | 16 | 3 | 1 |
| Only records rated High in the individual extraction | 38 | 26 | 16 | 3 | 1 |
| Database search only | 27 | 21 | 13 | 2 | 1 |
| Temporarily set aside the three selected for independent checking (R038, R064, SB056) | 41 | 26 | 14 | 1 | 0 |

The two three-tag candidates from the database are R038 and R103. Snowballing adds SB056. Excluding the six Medium ratings leaves the intersection of Java and branch coverage unchanged. The single four-tag result is sensitive to R038's comparison tag. Strictly requiring a documented one-call limit would leave that comparison unresolved. The fourth row illustrates this dependency and supplies no evidence of novelty. An individual High rating still requires independent verification.

### 2.2 Evidence for the gap statements

Each quotation below is a short fragment from the linked version. The last column gives the reviewer's interpretation. Page numbers refer to the PDF except where marked as printed. The counts are documented examples among the 44 papers. R001 and SB056 occur in both groups, so the eleven entries represent **nine distinct studies**.

#### GAP-D. Transfer across datasets and tasks

| Study and location | Authors’ words | Scope of the evidence |
|---|---|---|
| [R001 · §5.4, p. 10](https://arxiv.org/pdf/2408.11324v1#page=10) | “the limited dataset” | The budget led HITS to exclude projects with more than 30 complex methods. The selection affects which difficult inputs are represented. |
| [R028 · §V, p. 6](https://ksiresearch.org/seke/seke25paper/paper043.pdf#page=6) | “may not fully capture the structural and functional diversity” | SGTest used five Java projects. Larger systems may require other forms of setup. |
| [R038 · §V.D, printed p. 57](https://www.eduresearchjournal.com/index.php/ijitrs/article/download/642/616/3468#page=6) | “The evaluation was limited to four Java projects” | Even the closest broad match estimates coverage for project classes. Its reported average cannot be transferred directly to standalone programs. |
| [R056 · §III.A, pp. 2–3](https://arxiv.org/pdf/2507.14256v1#page=3) | “the size of the dataset is limited” | Twelve Python shopping-cart methods illustrate a narrow application domain. The authors argue that some logic may generalise. |
| [SB022 · §6, p. 18](https://arxiv.org/pdf/2607.22883v1#page=18) | “Defects4J may not fully capture two real-world scenarios” | A sample spanning 17 projects still leaves uncertainty about specialised code and stateful dependencies. |
| [SB056 · §6.2, p. 20](https://arxiv.org/pdf/2506.02943v7#page=20) | “our evaluation is conducted on only two datasets” | HumanEvalJava and LeetCodeJava provide close algorithmic comparisons. Their task definitions and test interfaces differ from CodeNet submissions. |

These six examples motivate a **bounded replication**. CodeNet makes it possible to hold one implementation fixed across workflows. It cannot resolve the question of transfer to dependency-heavy production systems. Record the problem ID, submission ID, source hash, adapter and exclusions so readers can identify the population actually tested.

#### GAP-T. Dependence on model choice

| Study and location | Authors’ words | Implication for the proposed comparison |
|---|---|---|
| [R001 · §5.4, p. 10](https://arxiv.org/pdf/2408.11324v1#page=10) | “generalisation to other LLMs” | HITS used GPT-3.5 Turbo. Its slicing result cannot predict a second model's response to branch feedback. |
| [R010 · §III.C, p. 12](https://arxiv.org/pdf/2506.02954v8#page=12) | “relative to other LLMs is left for future work” | MUTGEN studies a Llama model with mutation feedback. Both model and feedback content matter for transfer. |
| [R064 · §5, p. 20](https://arxiv.org/pdf/2403.16218v4#page=20) | “Its ultimate performance naturally depends on the model’s ability” | CoverUp investigates GPT-4 variants. The ability to interpret the returned information is one possible source of variation. |
| [SB055 · §9, p. 10](https://arxiv.org/pdf/2508.01255v2#page=10) | “The results may vary for other LLMs.” | TestWeaver uses DeepSeek-V3-0324 on Python. A different model or language changes the scope of inference. |
| [SB056 · §6.2, p. 19](https://arxiv.org/pdf/2506.02943v7#page=19) | “Our results may be influenced by the choice of LLMs” | CANDOR combines models in different roles. Its aggregate result cannot identify the gain for either model acting alone. |

The five examples support estimating separate gains. [R096, Table V](https://www.svedbergopen.com/index.php/ijaiml/article/download/1637/1058#page=9) already compares GPT and Claude variants. The proposed extension asks whether a change in the workflow produces a different gain within each fixed model version. A model starting close to full coverage has fewer remaining branches to reach. Report baseline coverage alongside each gain.

### 2.3 Counterevidence and limits of inference

**GAP-C is an inference from study designs.** A zero-shot prompt specifies the absence of examples. A single-shot protocol limits generation to one request. R038 establishes the former for its baseline. [R103, Fig. 1](https://arxiv.org/pdf/2601.09695v2#page=4) permits error repair even for the plain method. The name of a baseline alone therefore cannot establish its call budget.

**Two designs with iterative controls.** [SB015, Table 1](https://arxiv.org/pdf/2604.01799v2#page=5) reports enough data to calculate guided-minus-blind differences of −0.03, +0.02 and +2.58 percentage points across three Python models. [Panta, Table 3](https://arxiv.org/pdf/2503.13580v2#page=8) gives −0.56 points against basic iteration in Java. The [class-level reanalysis](#25-secondary-analysis-of-panta) tests how much this average conceals. The controls differ in prompt format, number of generated tests and stopping rules. Their differences should be interpreted separately.

**Related methods outside the 44.** The [SANER TestForge benchmark](https://conf.researchr.org/details/saner-2026/saner-2026-papers/38/TestForge-A-Benchmarking-Framework-for-LLM-Based-Test-Case-Generation) already uses CodeNet for JUnit generation. It is distinct from [R134, the agent paper](https://arxiv.org/abs/2503.14713). In [R054, Seed&Steer, §§3.3–3.4](https://arxiv.org/pdf/2507.17271#page=4), the model receives branch intentions derived by static parsing. Subsequent repairs respond to compilation or execution errors. [Table 3](https://arxiv.org/pdf/2507.17271#page=7) reports 68.09% branch coverage for Steer Only and 52.78% for VanillaLLM with GPT-4o. The 15.31-point difference concerns advance guidance about branch conditions. Applying that estimate to runtime JaCoCo counts would conflate two distinct inputs. R054 remains UNSURE.

**A conflicting result requiring caution.** [R007, YATE, §3.6](https://arxiv.org/pdf/2507.18316#page=5) adds a second cycle with missed branches and repair. Removing augmentation also removes that opportunity. On [p. 8, Tables 4 and 6](https://arxiv.org/pdf/2507.18316#page=8), Table 6 is described as class-level and lists 51.06% total branch coverage for the full system versus 39.97% without augmentation. Table 4 assigns 51.06% to the method-level system and 44.27% to the class-level system. We cannot resolve that discrepancy from the displayed tables. We retain the design as counterevidence, omit its disputed numerical contrast from the main synthesis and preserve the recorded IC-T exclusion.

The [R103 Table II](https://arxiv.org/pdf/2601.09695#page=6) and R007 Table 4 comparisons also share six project labels and have identical total branch percentages for both plain baselines (21.05% and 35.33%). This overlap cautions against counting those baseline results as independent replications. The matching values alone cannot establish that identical runs were reused.

**GAP-M limits the claim.** [R004, §V.B](https://arxiv.org/pdf/2509.23812v2#page=11) explains the difficulty of distinguishing an incorrect oracle from a real failure. [R014, §9](https://doi.org/10.1111/exsy.70401), [R078, §7.5.3](https://arxiv.org/pdf/2508.00408v1#page=23) and [R109, printed p. 686](https://doi.org/10.48009/1_iis_2026_146) discuss coverage as a proxy. [SB056, §6.2](https://arxiv.org/pdf/2506.02943v7#page=20) extends that caution to mutation scores. A claim about detecting real defects would require independently verified faults and oracles.

### 2.4 Estimates and interpretation

The following analysis is proposed for review before the pilot. It preserves the [registered RQ](#11-registered-rq-and-scope).

1. **Define an eligible problem.** Fix one accepted Java submission per problem. Check for [duplicate problems](https://arxiv.org/pdf/2105.12655v2#page=6) before sampling. Use a reproducible build and score only reference classes. Exclude harness and adapter code. For each run, calculate [JaCoCo C1](https://www.jacoco.org/jacoco/trunk/doc/counters.html) as `100 × covered / (covered + missed)`. A zero denominator gives undefined coverage. Resolve eligibility before generation and log every replacement.
2. **Hold the comparison fixed.** Let S be one call and G the same initial prompt with up to two further requests informed by JaCoCo. Keep source, output format, validation, test accumulation and per-call limits consistent. Log requests, tokens, runnable tests and elapsed time. Randomise the order of conditions within each problem and model to reduce time-related bias.
3. **Account for failures.** Predefine how to validate expected answers against independent examples or a checked oracle. If no usable suite survives compilation, execution and assertion checks, the proposed workflow score is zero. Keep any earlier valid tests under a common retention rule. Record failure reasons and repeat the analysis on pairs with usable suites as a sensitivity check. Treat an API outage or broken harness as missing measurement under a documented retry policy.
4. **Estimate the gain.** For each problem and model, average the three repetitions separately for G and S. Compute `d = mean(G) − mean(S)` in percentage points. Give each problem equal weight. Report the mean, median, interquartile range, wins, ties, losses and number of complete pairs. Resample whole problem IDs with both arms and models together for a proposed 95% bootstrap interval for the mean. For the planned Wilcoxon signed-rank analysis, report the treatment of ties and zeros, check symmetry and include a paired effect size such as rank-biserial correlation. Treat each problem as the unit of analysis, with repetitions nested within it.
5. **Compare the gains directly.** Estimate `d(ChatGPT) − d(Claude)` on the same problems with a paired interval. A significant result for one model and an inconclusive result for the other cannot establish a difference between them. Define the smallest useful gain and acceptable cost before inspecting results. Discuss precision when an interval includes both meaningful gains and losses.

**Two safeguards for interpretation.** Record the initial result in G before any follow-up, then log additional branches reached by each retained test suite. Retaining earlier tests on a fixed deterministic program can make within-run coverage rise mechanically as the suite grows. A comparison of the last round with the first round in G therefore describes accumulation. Use the separately initiated S runs for the registered contrast. Specify in advance how G proceeds when no eligible test compiles and there is no valid coverage report. Keep a missing report distinct from a measured zero.

For a problem with two instrumented branches, covering one additional branch changes the score by 50 points. For a problem with 100 branches, the same event changes it by one point. Equal problem weighting estimates the gain for the average sampled task. Pooling branch counts gives more influence to larger implementations. Preserve the former as primary and report the denominator distribution. A branch-weighted sensitivity estimate may be shown separately. The planned signed-rank test concerns paired ranks. The interval for the mean addresses the magnitude of the average change. A lack of statistical significance alone cannot establish equivalence.

**Optional comparison requiring PL/GV approval.** To ask whether the information itself helps, add blind iteration B with the same previous-test context, round limit, token allowance, validation and stopping policy as G. Withhold coverage data from B. Use an arm-independent stopping rule and record actual expenditure. Report G − B separately from G − S. The former estimates the incremental value of the supplied branch counts under that policy. The latter answers the registered adoption question.

### 2.5 Secondary analysis of Panta

**Question.** How often does the advantage observed against a single pass persist when the comparator also generates tests iteratively? Gu, Nashid and Mesbah report project averages and complexity groups in [Table 3, p. 8](https://arxiv.org/pdf/2503.13580v2#page=8). We recomputed the contrasts on their released class rows. The class counts, medians, cross-tabulation and sensitivity checks below are calculations for this review. All calculations use the stored percentages before rounding the summaries. Panta is external evidence from the IEEE review. Its classes contribute no new OpenAlex records or CodeNet observations.

#### Data and reconstruction

The [replication package](https://github.com/PANTA-TestAutomation/Panta/tree/e8e0c679263b27b9e5bf590110827f4beadc52ce/evaluation) contains [coverage_statistics.csv](https://github.com/PANTA-TestAutomation/Panta/blob/e8e0c679263b27b9e5bf590110827f4beadc52ce/evaluation/data/coverage_statistics.csv) and [class_list.csv](https://github.com/PANTA-TestAutomation/Panta/blob/e8e0c679263b27b9e5bf590110827f4beadc52ce/evaluation/data/class_list.csv). All 130 project–class keys are unique and agree between files, including maximum complexity. All four branch columns contain values between 0 and 100. We retained reported zeroes without assigning a reason for them.

The [authors’ parser](https://github.com/PANTA-TestAutomation/Panta/blob/e8e0c679263b27b9e5bf590110827f4beadc52ce/evaluation/result-html-parser.py#L108-L176) resolves an unusual column name. The field spelled `lane_basic_branch` stores final branch coverage for basic iteration. The baseline and basic iteration are two stages of the same recorded run. Coverage-guided iteration comes from a separate run. This asymmetry matters when interpreting the counts.

| Table 3 condition | CSV field | What was measured | Recalculated mean | Paper |
|---|---|---|---:|---:|
| Baseline | `baseline_branch` | Last entry labelled `g_0` in the basic run | 24.8651% | 24.87% |
| Panta_basic | `lane_basic_branch` | Final entry in the basic run | 50.6369% | 50.64% |
| Panta_cov | `panta_coverage_branch` | Final entry in the run reporting uncovered locations | 50.0771% | 50.08% |
| Panta | `panta_branch` | Full method including path selection | 60.8318% | 60.83% |

#### The classes behind the averages

Each class has two differences, calculated from the same Panta_cov score. Rows compare that score with the baseline. Columns compare it with Panta_basic. A tie means equality at the precision of the archived CSV. The guided-minus-single median of 21.315 points is shown as 21.32 in the synthesis.

| Guided versus one pass | Above basic iteration | Equal to basic iteration | Below basic iteration | Total |
|---|---:|---:|---:|---:|
| Higher | 73 | 4 | 34 | 111 |
| Equal | 0 | 5 | 8 | 13 |
| Lower | 0 | 0 | 6 | 6 |
| **Total** | **73** | **9** | **48** | **130** |

Among the 111 classes where guided generation exceeded one pass, **38 (34.2%)** tied or fell below basic iteration. For 34 the direction reversed. This is a conditional count on a selected subset. It does not estimate the probability of improvement on a new program.

Across all 130 classes, the 73 positive differences sum to +953.79 points and the 48 negative differences sum to −1,026.57 points. Dividing their net sum by 130 gives −0.5598 points. The median paired difference is +1.43 points. The mean asks how much coverage changes on average. The sign count asks how often one score exceeds another. Large losses can change the former without changing the latter.

Even within [one project](https://github.com/PANTA-TestAutomation/Panta/blob/e8e0c679263b27b9e5bf590110827f4beadc52ce/evaluation/data/coverage_statistics.csv#L113-L124), Math-2f, the basic and guided scores were 0% and 79.55% for `RealMatrixFormat`, but 90.74% and 0% for `FieldLUDecomposition`. The coverage file cannot distinguish a missed input constraint from an invalid or failed generation. This motivates a separate record of compilation, execution and assertion outcomes in the CodeNet study.

#### Sensitivity and interpretation

| Check on guided minus basic iteration | Result | Interpretation |
|---|---:|---|
| Equal weight per class | −0.56 pp | Each class contributes one difference. |
| Equal weight per project | −0.48 pp | Each of the 14 project means contributes equally, irrespective of class count. |
| Omit one project at a time | −1.33 to +0.07 pp | Omitting Jsoup gives the lower endpoint and omitting Codec gives the upper endpoint. This range describes sensitivity to project composition. |
| Maximum complexity at most 20 | 104 classes, +0.0675 pp | The printed means give +0.06 pp after subtraction. Taking differences before rounding explains the small discrepancy. |
| Maximum complexity above 20 | 26 classes, −3.07 pp | The smaller group contains 9 positive, 4 tied and 13 negative differences. |

The thresholds follow the paper. These exploratory checks supply neither confidence limits nor a validated rule for selecting CodeNet problems. [Sections 3–4, pp. 5–8](https://arxiv.org/pdf/2503.13580v2#page=6) describe JUnit 4.13.2, a complexity-dependent iteration limit, early stopping, repair and one run per class. Multiple classes share a project. Recorded differences can reflect generation variability, dependencies and differing opportunities for repair. Repeated sampling of the same class would be needed to assess stability across model runs.

<details>
<summary>Reproduce the calculations with Python 3 and the two linked CSV files</summary>

Save the original files from the pinned revision in the working directory. The calculation reads the data locally and uses only the Python standard library.

```python
import csv
from collections import Counter
from decimal import Decimal as D
from pathlib import Path
from statistics import mean, median

def rows(filename):
    with Path(filename).open(encoding="utf-8-sig", newline="") as source:
        return list(csv.DictReader(source))

def key(row):
    return row["project"], row["class"]

data = rows("coverage_statistics.csv")
ref = rows("class_list.csv")
classes = {key(r): int(r["complexity"]) for r in ref}
assert len(data) == len(ref) == len(classes) == len(set(map(key, data))) == 130
assert all(classes[key(r)] == int(r["max_complexity"]) for r in data)

def column(name):
    values = [D(r[name]) for r in data]
    assert all(0 <= value <= 100 for value in values)
    return values

s, b, g, f = map(column, ("baseline_branch", "lane_basic_branch",
                         "panta_coverage_branch", "panta_branch"))
print("Branch means", [round(mean(v), 4) for v in (s, b, g, f)])

def sign(x):
    return (x > 0) - (x < 0)

def describe(label, values):
    print(label, len(values), round(mean(values), 4), median(values),
          Counter(map(sign, values)))

single = [x - y for x, y in zip(g, s)]
basic = [x - y for x, y in zip(g, b)]
describe("Guided minus single", single)
describe("Guided minus basic", basic)
print("Cross-tab", Counter((sign(x), sign(y)) for x, y in zip(single, basic)))
for direction in (1, -1):
    subset = [x for x in basic if sign(x) == direction]
    print("Direction, sum and mean", direction, sum(subset), mean(subset))

projects = sorted({r["project"] for r in data})
assert len(projects) == 14
by_project = {p: [v for r, v in zip(data, basic) if r["project"] == p]
              for p in projects}
print("Equal projects", mean(mean(v) for v in by_project.values()))
omitted = {p: (sum(basic) - sum(v)) / (len(basic) - len(v))
           for p, v in by_project.items()}
for p in (min(omitted, key=omitted.get), max(omitted, key=omitted.get)):
    print("Omitting", p, omitted[p])
for high in (False, True):
    describe("Complexity > 20 = " + str(high),
             [v for r, v in zip(data, basic) if (classes[key(r)] > 20) == high])
```

</details>

## 3. Final feasibility review (Step 3 — two gates, individual assessment for PL)

The screenshots require both (A) worth doing and testable and (B) doable with actual resources. The detailed official subitem definitions / scoring form are not supplied; the following is a transparent project-specific check, not a claim to reproduce the missing rubric. ✓ verified conceptually/documented; △ incomplete or untested; ✗ blocker until fixed.

| Gap + RQ under consideration | Gate A: worthwhile/testable | Gate B: feasible in remaining experiment window | Decision |
|---|---|---|---|
| GAP-D + registered RQ (controlled contextual replication) | ✓ measurable paired branch-coverage difference; useful even if null/negative; literature grounding | △ exact CodeNet subset, model access/budget, harness and pilot not verified | Preferred conditional option |
| GAP-T + model-specific workflow comparison | ✓ model-specific effects can be measured with fixed versions | △ access to both APIs and version pinning not demonstrated; overlaps registered RQ | Fold into registered design; not independent novelty |
| GAP-C + matched-budget blind comparator | ✓ separates extra iteration from informative feedback; SB015 precedent | △ increases calls/time and design scope | Optional only after pilot and approval |
| GAP-M + mutation / fault detection outcome | △ complementary but alters O and real bug ground truth not available | ✗ real fault oracle and runtime budget not demonstrated | Do not expand primary scope |

| Feasibility item | Status | Evidence / required action before lock |
|---|---|---|
| Dataset | △ | data/raw/README.md identifies IBM CodeNet and exact TestForge subset target. No pilot_sample.csv, verified 100 problem IDs or ground-truth records observed in repo. Verify access, licence and accepted solution IDs; exclude ambiguous/no-branch problems with predeclared rules. |
| Baseline | △ | Define one initial request per problem/model/run; no follow-up, same source/reference, output format, test extraction and validation rules. No retry disguised as single-shot. |
| Intervention | △ | Same initial request; at most 2 coverage-guided requests. JaCoCo XML reports missed/covered branch counts per line, not which true/false outcome was missed. Feed source line and counts; do not invent branch identities. If needed choose a separate instrumentation design and explicitly revise protocol. |
| Tools | △ | JDK 17, Maven, JUnit 5, JaCoCo are planned in protocol; scripts folder has only README at inspected snapshot. Validate a local build, instrument reference class only, preserve raw reports; PITest secondary only if approved. |
| Model access & cost | △ | Fixed ChatGPT/Claude API model IDs, dates and limits not verified. Subscription to chat service does not establish API credits. Use measured pilot token/call counts before approving spend. |
| Test oracle & sandbox | △ | Use accepted reference solution plus independently valid expected results / official samples; for stdin/stdout isolate process or use deterministic adapter. Reject false assertions and timeouts under same rule across arms. Restrict execution of generated code, no network/secrets, timeout. |
| Workload | △ | 100 problems × 2 models × 2 arms × 3 runs = 1,200 planned runs grouped by problem. Baseline 600 calls; feedback arm up to 1,800 calls; maximum 2,400 generation calls before any separately approved retries. Pilot 5–10 problems gives up to 120–240 calls. Optional blind third arm (same 3-call maximum) adds up to 1,800 calls. Costs/time not estimated without actual pilot measurements. |
| Outcome & statistics | △ | Paired differences per problem per model; average three runs per problem and condition as proposed in [§2.4](#24-estimates-and-interpretation). Wilcoxon signed-rank and effect size planned; report median/mean differences, uncertainty and valid pair counts. Predeclare treatment of no branches and compile/test failure (e.g., 0 coverage for failed generation as primary, successful-only sensitivity analysis). |
| Pilot & reproducibility | ✗ pending | No executed pilot or results in repository; first run 5–10 problems, both arms/models, verify JaCoCo denominator and prompt content. Log compilation/pass rate, time, tokens, cost, raw artifacts, model snapshot, failures. If pilot fails, downscope with PL/GV before lock rather than invent results. |

No execution or API access is claimed by this assessment. Pilot, cost approval and actual remaining schedule are required before Gate B is passed.

## 4. Submission status / inputs to group RQ validation

- Individual comparison table, counterevidence, gap types, supporting limitations and feasibility review: prepared.
- Provisional novelty: Replication at existing broad PICO level; contextual extension proposal with exact scope. Strongest supporting gap rationale: GAP-D. GAP-T motivates separate model estimates. GAP-C motivates an optional third arm. GAP-M limits claims about fault detection.
- Recommend **retain the registered RQ conditionally** as an explicit contextual replication / controlled extension. Do not silently change RQ, IC/EC or near_rq tags. If group rejects replication, propose a minimal C or I change (see [§2.4](#24-estimates-and-interpretation)); PL records old/new RQ, reason (pushed by prior 4/4 match or pulled by stronger gap), comparison of gaps, two-gate result and lecturer decision before lock.
- PL must merge all five members' unique INCLUDE studies by DOI/version, resolve crosscheck and 86 UNSURE, re-evaluate possible 4/4 candidates (including CANDOR and preprints), check all five evidence-table gates, and resolve whether the group will accept replication/extension.
- PL must create and finalize `team-synthesis/rq-validation.md` only after group discussion, validated full evidence, feasibility and lecturer decision. Current group map/merged table are draft and not silently updated here.
- Documented as a restricted literature review: conclusions apply only within reviewed sources, not "nobody has done this." No final RQ lock, completed pilot, group sign-off or new experimental result is claimed.
