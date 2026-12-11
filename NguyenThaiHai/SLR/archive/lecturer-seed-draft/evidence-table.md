# Evidence table — 20 mục tài liệu

Nguồn nhập: ma trận SWT302 ngày 04/12/2026. Đây là bảng trích xuất sơ bộ, không phải 20 bài đã đọc toàn văn. Các hạn chế/liên hệ RQ là phân tích của nhóm (dự thảo), không mặc định là kết luận tác giả. Không tự suy ra số trang hoặc branch coverage.

## P01 — Requirements-Based Test Generation: A Comprehensive Survey

- **Phân loại:** SLR / tổng quan
- **Năm danh sách GV:** 2025
- **Tên bài:** Requirements-Based Test Generation: A Comprehensive Survey
- **Tác giả:** Zhenzhen Yang; Rubing Huang; Chenhui Cui; Nan Niu; Dave Towey
- **Vấn đề nghiên cứu:** Tổng quan sinh test từ yêu cầu (RBTG).
- **Phương pháp / prompt / feedback:** Phân loại yêu cầu, phương pháp, test case, công cụ và đánh giá thực nghiệm.
- **Dataset:** Tài liệu RBTG; số lượng chưa trích.
- **Mô hình và công cụ:** Các công cụ RBTG (chưa trích tên).
- **Chỉ số:** Phân loại và chỉ số đánh giá trong các nghiên cứu.
- **Kết quả ghi nhận:** Cung cấp hệ thống phân loại RBTG và các hướng nghiên cứu.
- **Hạn chế và lưu ý:** Không trực tiếp kiểm định JaCoCo feedback trên Java.
- **Liên hệ RQ:** Trung bình — nền tảng tổng quan; phân biệt sinh test từ yêu cầu và từ mã.
- **Vị trí dẫn chứng:** Abstract; bản v1 2025, v3 2026.
- **Nguồn:** https://arxiv.org/abs/2505.02015
- **Mức kiểm chứng:** Abstract
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P02 — TestART: Improving LLM-based Unit Testing via Co-evolution of Automated Generation and Repair Iteration

- **Phân loại:** Nền tảng
- **Năm danh sách GV:** 2024
- **Tên bài:** TestART: Improving LLM-based Unit Testing via Co-evolution of Automated Generation and Repair Iteration
- **Tác giả:** Siqi Gu; Quanjun Zhang; Kecheng Li; Chunrong Fang; Fangyuan Tian; Liuchuan Zhu; Jianyi Zhou; Zhenyu Chen (HTML version 2025)
- **Vấn đề nghiên cứu:** Tăng chất lượng test bằng sinh–sửa lặp và coverage feedback.
- **Phương pháp / prompt / feedback:** Sinh test, sửa lỗi, lặp tăng dần; feedback điều kiện nhánh chưa phủ từ OpenClover, positive prompt injection.
- **Dataset:** Defects4J; đánh giá thêm trên HITS dataset.
- **Mô hình và công cụ:** GPT-3.5-turbo-0125; JUnit 4; Java 8; OpenClover; PIT; EvoSuite.
- **Chỉ số:** Total branch coverage (TBC), total line coverage (TLC), pass rate.
- **Kết quả ghi nhận:** Table 3: TBC 43.10% baseline, 69.40% TestART. Table 4: repair 62.13%; repair + iteration 66.48%; full 69.40% (feedback thêm 2.92 điểm % trong cấu hình này).
- **Hạn chế và lưu ý:** Hiệu quả tổng hợp gồm repair; không quy toàn bộ mức tăng cho feedback.
- **Liên hệ RQ:** Rất cao — thiết kế vòng phản hồi và ablation; dẫn chứng RQ.
- **Vị trí dẫn chứng:** HTML §3.3.2, Fig. 5, §4.4, §5.2 Table 3, §5.3 Table 4.
- **Nguồn:** https://arxiv.org/html/2408.03095
- **Mức kiểm chứng:** Đối chiếu HTML mục/bảng ngày 2026-12-07; chưa đọc toàn văn PDF
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P03 — Code-Aware Prompting: A Study of Coverage-Guided Test Generation in Regression Setting using LLM

- **Phân loại:** Nền tảng
- **Năm danh sách GV:** 2024
- **Tên bài:** Code-Aware Prompting: A Study of Coverage-Guided Test Generation in Regression Setting using LLM
- **Tác giả:** Gabriel Ryan; Siddhartha Jain; Mingyue Shang; Shiqi Wang; Xiaofei Ma; Murali Krishna Ramanathan; Baishakhi Ray
- **Vấn đề nghiên cứu:** Hướng prompt vào các đường thực thi cụ thể.
- **Phương pháp / prompt / feedback:** SymPrompt: phân tích tĩnh và prompt theo path constraints; so sánh baseline.
- **Dataset:** 897 focal methods thuộc 26 dự án Python.
- **Mô hình và công cụ:** TreeSitter; CodeGen2; GPT-4; Pynguin.
- **Chỉ số:** Pass@1, Correct@1, line/branch coverage.
- **Kết quả ghi nhận:** Table 1 (CodeGen2): branch coverage 0,40 → 0,44; Correct@1 0,03 → 0,15. Trên tập unseen, BC 0,45 → 0,35.
- **Hạn chế và lưu ý:** Phân tích tĩnh Python, không phải JaCoCo runtime feedback; không cải thiện mọi tập con.
- **Liên hệ RQ:** Rất cao — cơ sở hướng test theo nhánh; dẫn chứng RQ.
- **Vị trí dẫn chứng:** §4, §4.1; Table 1 (Full Benchmark / Unseen Projects).
- **Nguồn:** https://arxiv.org/html/2402.00097
- **Mức kiểm chứng:** Đối chiếu HTML mục/bảng ngày 2026-12-07; chưa đọc toàn văn PDF
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P04 — HITS: High-coverage LLM-based Unit Test Generation via Method Slicing

- **Phân loại:** Nền tảng
- **Năm danh sách GV:** 2024
- **Tên bài:** HITS: High-coverage LLM-based Unit Test Generation via Method Slicing
- **Tác giả:** Zejun Wang; Kaibo Liu; Ge Li; Zhi Jin
- **Vấn đề nghiên cứu:** Cải thiện coverage của phương thức Java phức tạp.
- **Phương pháp / prompt / feedback:** Chia phương thức thành slices, sinh test theo slice và sửa test lỗi.
- **Dataset:** 10 dự án Java; phương thức phức tạp.
- **Mô hình và công cụ:** GPT-3.5-turbo; HITS; ChatUniTest; ChatTester; SymPrompt; EvoSuite.
- **Chỉ số:** Line/branch coverage; tính thực thi; số test.
- **Kết quả ghi nhận:** Coverage tổng thể cao hơn các baseline, nhưng EvoSuite tốt hơn ở một số dự án.
- **Hạn chế và lưu ý:** Khác bài toán stdin/stdout; slicing khác phản hồi JaCoCo.
- **Liên hệ RQ:** Cao — cách giảm độ phức tạp của mục tiêu test.
- **Vị trí dẫn chứng:** §4.1 Table 2; §4.2 RQ1; Table 4–5.
- **Nguồn:** https://arxiv.org/abs/2408.11324
- **Mức kiểm chứng:** Mục/bảng
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P05 — CodeNet: A Large-Scale AI for Code Dataset for Learning a Diversity of Coding Tasks

- **Phân loại:** Nền tảng
- **Năm danh sách GV:** 2021
- **Tên bài:** CodeNet: A Large-Scale AI for Code Dataset for Learning a Diversity of Coding Tasks
- **Tác giả:** Ruchir Puri et al. (17 tác giả)
- **Vấn đề nghiên cứu:** Giới thiệu bộ dữ liệu mã nguồn quy mô lớn.
- **Phương pháp / prompt / feedback:** Thu thập bài lập trình, lời giải và metadata từ hệ thống chấm bài.
- **Dataset:** 13.916.868 submissions; 4.053 bài (5 bài rỗng theo README).
- **Mô hình và công cụ:** IBM Project CodeNet; Java và nhiều ngôn ngữ.
- **Chỉ số:** Số bài, số submissions, ngôn ngữ và metadata.
- **Kết quả ghi nhận:** Cung cấp dữ liệu bài toán và nhiều lời giải để xây dựng benchmark.
- **Hạn chế và lưu ý:** Dữ liệu công khai: nguy cơ rò rỉ dữ liệu huấn luyện; cần chọn lời giải đúng.
- **Liên hệ RQ:** Rất cao — chọn 100 bài, cố định ID và snapshot dataset.
- **Vị trí dẫn chứng:** Abstract; GitHub README mục Dataset.
- **Nguồn:** https://arxiv.org/abs/2105.12655 | https://github.com/IBM/Project_CodeNet
- **Mức kiểm chứng:** Abstract / README
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P06 — From Scenario to Code: Structured Prompting for LLM-Based Unit Test Generation

- **Phân loại:** Mới, trực tiếp
- **Năm danh sách GV:** 2025
- **Tên bài:** From Scenario to Code: Structured Prompting for LLM-Based Unit Test Generation
- **Tác giả:** Aminata Diop; Fadel Touré; Mourad Badri
- **Vấn đề nghiên cứu:** Đánh giá prompt có cấu trúc để sinh unit test.
- **Phương pháp / prompt / feedback:** Hai bước: tạo kịch bản rồi tạo mã test; nghiên cứu Java.
- **Dataset:** Chưa trích được quy mô dataset.
- **Mô hình và công cụ:** Mistral 7B; SPOON (được đề cập).
- **Chỉ số:** Chưa xác minh đầy đủ chỉ số và bảng.
- **Kết quả ghi nhận:** Mô tả phương pháp hướng theo kịch bản giúp sinh test rõ nghĩa; chưa xác minh số liệu định lượng.
- **Hạn chế và lưu ý:** Không có toàn văn truy cập trực tiếp; chưa thể kết luận hiệu quả coverage.
- **Liên hệ RQ:** Rất cao — thiết kế prompt A/B; dẫn chứng RQ.
- **Vị trí dẫn chứng:** DBLP metadata; trích đoạn ACM; chưa xác minh số mục/bảng.
- **Nguồn:** https://doi.org/10.1145/3779657.3779658 | https://dblp.org/rec/conf/wsse/DiopTB25
- **Mức kiểm chứng:** Trích đoạn
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P07 — TestForge: Benchmarking LLM-Based Test Case Generation

- **Phân loại:** Mới, trực tiếp
- **Năm danh sách GV:** 2026
- **Tên bài:** TestForge: Benchmarking LLM-Based Test Case Generation
- **Tác giả:** Marco Vieira; Bhavain Shah; Priyam Ashish Shah; Vineet Khadloya (trang hội nghị)
- **Vấn đề nghiên cứu:** Xây dựng benchmark sinh test từ đặc tả tự nhiên.
- **Phương pháp / prompt / feedback:** So sánh zero-shot, few-shot, chain-of-thought.
- **Dataset:** Tập con IBM CodeNet, lời giải đúng/sai và test tham chiếu.
- **Mô hình và công cụ:** TestForge; JUnit; LLM.
- **Chỉ số:** Compile success, runtime reliability, semantic validity (dashboard).
- **Kết quả ghi nhận:** Test hữu ích với bài mô tả rõ; test đầy đủ cho bài phức tạp vẫn khó.
- **Hạn chế và lưu ý:** Không xác nhận cỡ mẫu/phiên bản JUnit/JaCoCo từ abstract.
- **Liên hệ RQ:** Rất cao — cơ sở benchmark, chọn dataset; dẫn chứng RQ.
- **Vị trí dẫn chứng:** SANER 2026 Abstract; TestForge Dashboard.
- **Nguồn:** https://conf.researchr.org/details/saner-2026/saner-2026-papers/38/TestForge-A-Benchmarking-Framework-for-LLM-Based-Test-Case-Generation | https://testforge-dashboard.vercel.app/
- **Mức kiểm chứng:** Đối chiếu abstract hội nghị 2026-12-07
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P08 — Impact of Code Context and Prompting Strategies on Automated Unit Test Generation with Modern General-Purpose Large Language Models

- **Phân loại:** Mới, trực tiếp
- **Năm danh sách GV:** 2025
- **Tên bài:** Impact of Code Context and Prompting Strategies on Automated Unit Test Generation with Modern General-Purpose Large Language Models
- **Tác giả:** Jakub Walczak; Piotr Tomalak; Artur Laskowski
- **Vấn đề nghiên cứu:** Đánh giá tác động của code context và prompting.
- **Phương pháp / prompt / feedback:** 6 LLM × 3 mức code context × 2 chiến lược prompt.
- **Dataset:** 12 phương thức Python tự xây dựng (bản tạp chí).
- **Mô hình và công cụ:** GPT-4.5; o3; o4-mini-high; Claude 3.7; Gemini 2.5 Pro; DeepSeek-V3; unittest.
- **Chỉ số:** CSR, BC, MC, mutation score, test uniqueness, thời gian.
- **Kết quả ghi nhận:** Preprint báo cáo BC đến 96,3% và mutation score trung bình 57% cho chiến lược CoT (abstract).
- **Hạn chế và lưu ý:** Python; CoT không đồng nhất JaCoCo feedback; bản tạp chí 2026 có thể khác preprint.
- **Liên hệ RQ:** Rất cao — kiểm soát context và model; dẫn chứng RQ.
- **Vị trí dẫn chứng:** Preprint §III-B–F; §IV Table III–IV; Abstract.
- **Nguồn:** https://arxiv.org/abs/2507.14256 | https://doi.org/10.1016/j.jss.2026.112834
- **Mức kiểm chứng:** Mục/bảng
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P09 — DeepMOSA: Genetic-Based Unit Test Generation for Python Projects

- **Phân loại:** Mới, trực tiếp
- **Năm danh sách GV:** 2026
- **Tên bài:** DeepMOSA: Genetic-Based Unit Test Generation for Python Projects
- **Tác giả:** Le-Bao-Minh Dao; Hong-Quang Dau; Hoang-Viet Tran; Duc-Anh Nguyen; Pham Ngoc Hung
- **Vấn đề nghiên cứu:** Tăng branch coverage khi thuật toán di truyền bế tắc.
- **Phương pháp / prompt / feedback:** Kết hợp GA và LLM nhắm vào uncovered branches.
- **Dataset:** 10 dự án Python GitHub; loại module mọi phương pháp đạt 100%.
- **Mô hình và công cụ:** DeepSeek; Devstral; Gemma; DynaMOSA; CodaMOSA.
- **Chỉ số:** Branch coverage, coverage theo thời gian.
- **Kết quả ghi nhận:** DeepSeek: 60,1% so với DynaMOSA 48,3% và CodaMOSA 52,4% trên module còn lại.
- **Hạn chế và lưu ý:** Python; GA + LLM; tập con loại module 100%, không so trực tiếp với RQ.
- **Liên hệ RQ:** Cao — nhắm nhánh chưa phủ khi coverage không tăng.
- **Vị trí dẫn chứng:** Scilit, Abstract; DOI publisher; chưa trích bảng.
- **Nguồn:** https://www.scilit.com/publications/ecfcf82756391f51a01d28e4f6f33a2b | https://doi.org/10.1142/S0219622026500975
- **Mức kiểm chứng:** Abstract
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P10 — Replication Package for "Do Coverage and Mutation Scores of LLM-Generated Test Suites Correlate With Their Effectiveness? (Replicability Study)"

- **Phân loại:** Mới, trực tiếp
- **Năm danh sách GV:** 2026
- **Tên bài:** Replication Package for "Do Coverage and Mutation Scores of LLM-Generated Test Suites Correlate With Their Effectiveness? (Replicability Study)"
- **Tác giả:** Junda Zhao; Shurui Zhou; Eldan Cohen (bài báo)
- **Vấn đề nghiên cứu:** Tái lập thực nghiệm về tương quan độ phủ, mutation và phát hiện lỗi.
- **Phương pháp / prompt / feedback:** Pipeline sinh test; đánh giá tương quan theo bối cảnh regression và faulty code.
- **Dataset:** Defects4J; dữ liệu per-test-suite.
- **Mô hình và công cụ:** JaCoCo; PIT; CodeCover; notebooks.
- **Chỉ số:** Coverage, mutation score, MC/DC, real-bug detection.
- **Kết quả ghi nhận:** Bài báo: coverage/mutation hữu ích hơn khi mã tham chiếu đúng; không đáng tin như chỉ báo trong bối cảnh mã có lỗi.
- **Hạn chế và lưu ý:** Đây là replication package, không phải một bài độc lập; coverage không bảo đảm phát hiện lỗi.
- **Liên hệ RQ:** Cao — tham khảo pipeline JaCoCo/PIT; giới hạn diễn giải BC.
- **Vị trí dẫn chứng:** Zenodo Description; Abstract bài báo ISSTA 2026.
- **Nguồn:** https://zenodo.org/records/21437945 | https://arxiv.org/abs/2607.22880
- **Mức kiểm chứng:** Abstract / README
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P11 — Measuring the Influence of Incorrect Code on Test Generation

- **Phân loại:** Mới, trực tiếp
- **Năm danh sách GV:** 2026
- **Tên bài:** Measuring the Influence of Incorrect Code on Test Generation
- **Tác giả:** Dong Huang; Jie M. Zhang; Mark Harman; Mingzhe Du; Heming Cui
- **Vấn đề nghiên cứu:** Đo tác động của mã sai đến test do LLM sinh.
- **Phương pháp / prompt / feedback:** So sánh prompt mã đúng và sai; bổ sung mô tả tự nhiên.
- **Dataset:** 3 benchmark; 41 ví dụ repo-level từ 2 dataset.
- **Mô hình và công cụ:** 5 LLM mở + 6 LLM đóng.
- **Chỉ số:** Test accuracy, code coverage, bug detection.
- **Kết quả ghi nhận:** Mã đúng cải thiện lần lượt 57%, 12%, 24% theo abstract; thêm mô tả cải thiện +18%, +4%, +34%.
- **Hạn chế và lưu ý:** Các tỷ lệ do tác giả báo cáo, không mặc định là điểm phần trăm. Trùng công trình P18.
- **Liên hệ RQ:** Cao — chọn lời giải tham chiếu đúng và cung cấp problem statement nhất quán.
- **Vị trí dẫn chứng:** ICSE 2026 Abstract.
- **Nguồn:** https://conf.researchr.org/details/icse-2026/icse-2026-research-track/15/Measuring-the-Influence-of-Incorrect-Code-on-Test-Generation
- **Mức kiểm chứng:** Abstract
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P12 — Large Language Models for Automated Software Test Generation

- **Phân loại:** Mới, trực tiếp
- **Năm danh sách GV:** 2026
- **Tên bài:** Large Language Models for Automated Software Test Generation
- **Tác giả:** Juby George (tên tìm thấy; chưa xác minh đủ tác giả)
- **Vấn đề nghiên cứu:** Đề xuất sinh test bằng LLM và coverage feedback.
- **Phương pháp / prompt / feedback:** LLM-Test kết hợp prompt engineering và vòng feedback.
- **Dataset:** Chưa xác minh dataset.
- **Mô hình và công cụ:** LLM-Test; công cụ cụ thể chưa xác minh.
- **Chỉ số:** Coverage; các metric khác chưa xác minh.
- **Kết quả ghi nhận:** Nguồn mô tả đề xuất framework; chưa đủ bằng chứng để ghi kết quả định lượng.
- **Hạn chế và lưu ý:** Không mở được toàn văn qua DOI; cần kiểm tra chất lượng nguồn và số liệu.
- **Liên hệ RQ:** Cao — tham khảo mô hình feedback, chưa dùng làm chứng cứ định lượng.
- **Vị trí dẫn chứng:** Trích đoạn trang DOI; chưa xác minh mục/bảng.
- **Nguồn:** https://doi.org/10.63090/ijitrs/3139.3209.0022
- **Mức kiểm chứng:** Trích đoạn
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P13 — TestForge: Feedback-Driven, Agentic Test Suite Generation

- **Phân loại:** Mới, trực tiếp
- **Năm danh sách GV:** 2025
- **Tên bài:** TestForge: Feedback-Driven, Agentic Test Suite Generation
- **Tác giả:** Kush Jain; Claire Le Goues
- **Vấn đề nghiên cứu:** Sinh test có chất lượng với chi phí hợp lý.
- **Phương pháp / prompt / feedback:** Zero-shot ban đầu; lặp dựa trên kết quả chạy và báo cáo coverage.
- **Dataset:** TestGenEval: 11 kho mã nguồn; 1.210 chương trình trong đánh giá đầy đủ.
- **Mô hình và công cụ:** TestForge; GPT-4o; OpenHands; Pynguin; CodaMosa.
- **Chỉ số:** Pass@1, line coverage, mutation score, chi phí.
- **Kết quả ghi nhận:** Table 1: GPT-4o zero-shot 64.0% pass@1, 34.8% line coverage, 18.4% mutation; agentic 84.3%, 44.4%, 33.8%. Không phải branch coverage.
- **Hạn chế và lưu ý:** Python; line coverage không phải branch coverage; phản hồi cả lỗi chạy và coverage.
- **Liên hệ RQ:** Rất cao — thiết kế baseline single-shot và feedback loop.
- **Vị trí dẫn chứng:** Abstract; Table 1 (Runtime results).
- **Nguồn:** https://arxiv.org/html/2503.14713
- **Mức kiểm chứng:** Đối chiếu HTML mục/bảng ngày 2026-12-07; chưa đọc toàn văn PDF
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P14 — Fusing LLMs and Genetic Algorithm for High-Quality Unit Test Generation

- **Phân loại:** Mới, trực tiếp
- **Năm danh sách GV:** 2026
- **Tên bài:** Fusing LLMs and Genetic Algorithm for High-Quality Unit Test Generation
- **Tác giả:** Yiwen Fu; Xiang Gao; Binhang Qi; Yuan Yuan; Hailong Sun
- **Vấn đề nghiên cứu:** Tăng chất lượng unit test bằng LLM kết hợp GA.
- **Phương pháp / prompt / feedback:** LegaTest: Generation–Repair–Optimization.
- **Dataset:** Chưa xác minh dataset.
- **Mô hình và công cụ:** LegaTest; LLM; genetic algorithm.
- **Chỉ số:** Chưa trích chính xác bảng metric.
- **Kết quả ghi nhận:** Đề xuất kết hợp sinh, sửa và tối ưu test; chưa trích số liệu định lượng.
- **Hạn chế và lưu ý:** Nguồn bản sao ghi copyright 2025; giữ năm 2026 theo danh sách GV. Không tách riêng tác động feedback.
- **Liên hệ RQ:** Cao — tham khảo sửa test và tối ưu, không thêm GA vào can thiệp chính.
- **Vị trí dẫn chứng:** Abstract / trích đoạn bản sao; DOI.
- **Nguồn:** https://doi.org/10.1145/3819237 | https://paperity.org/p/379724133/fusing-llms-and-genetic-algorithm-for-high-quality-unit-test-generation
- **Mức kiểm chứng:** Trích đoạn
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P15 — PALM: Synergizing Program Analysis and LLMs to Enhance Rust Unit Test Coverage

- **Phân loại:** Mới, trực tiếp
- **Năm danh sách GV:** 2025
- **Tên bài:** PALM: Synergizing Program Analysis and LLMs to Enhance Rust Unit Test Coverage
- **Tác giả:** Bei Chu; Yang Feng; Kui Liu; Hange Shi; Zifan Nan; Zhaoqiang Guo; Baowen Xu
- **Vấn đề nghiên cứu:** Tạo unit test Rust có coverage cao.
- **Phương pháp / prompt / feedback:** Phân tích nhánh, xây dựng path constraints và đưa vào prompt.
- **Dataset:** 10 Rust crates mã nguồn mở.
- **Mô hình và công cụ:** PALM; LLM; program analysis.
- **Chỉ số:** Coverage; số test được chấp nhận.
- **Kết quả ghi nhận:** Coverage trung bình 75,77% so với human effort 71,30%; 80/91 test gửi được chấp nhận (abstract).
- **Hạn chế và lưu ý:** Rust; không dùng JaCoCo/Java; không diễn giải coverage chung thành BC.
- **Liên hệ RQ:** Cao — cách cung cấp ràng buộc nhánh cho LLM.
- **Vị trí dẫn chứng:** Preprint Abstract (tên khác bản ASE); trang hội nghị.
- **Nguồn:** https://arxiv.org/abs/2506.09002 | https://doi.org/10.1109/ASE63991.2025.00223
- **Mức kiểm chứng:** Abstract
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P16 — Call-Chain-Aware LLM-Based Test Generation for Java Projects

- **Phân loại:** Mới, trực tiếp
- **Năm danh sách GV:** 2026
- **Tên bài:** Call-Chain-Aware LLM-Based Test Generation for Java Projects
- **Tác giả:** Guancheng Wang; Qinghua Xu; Lionel C. Briand; Zhaoqiang Guo; Kui Liu
- **Vấn đề nghiên cứu:** Sinh test Java có ngữ cảnh chuỗi gọi và phụ thuộc.
- **Phương pháp / prompt / feedback:** CAT: phân tích tĩnh caller/callee, constructor, dependency; sửa test lặp.
- **Dataset:** Defects4J và 4 dự án GitHub sau cutoff.
- **Mô hình và công cụ:** CAT; LLM; PANTA (baseline).
- **Chỉ số:** Line coverage, branch coverage; ablation.
- **Kết quả ghi nhận:** So với PANTA, tác giả báo cáo cải thiện line coverage 18,04% và branch coverage 21,74% trên Defects4J.
- **Hạn chế và lưu ý:** Preprint; bài toán dự án có phụ thuộc khác CodeNet Main; không quy mức tăng cho feedback.
- **Liên hệ RQ:** Cao — kiểm soát context Java và lỗi khởi tạo.
- **Vị trí dẫn chứng:** Abstract; phần ablation (chưa trích số bảng).
- **Nguồn:** https://arxiv.org/abs/2604.22046
- **Mức kiểm chứng:** Abstract
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P17 — TOGBench: A Developer-Written Multi-variant Dataset and Benchmark Suite for Test Oracle Generation

- **Phân loại:** Mới, trực tiếp
- **Năm danh sách GV:** 2026
- **Tên bài:** TOGBench: A Developer-Written Multi-variant Dataset and Benchmark Suite for Test Oracle Generation
- **Tác giả:** Tasfia Tasnim; Matthew B. Dwyer; Soneya Binta Hossain
- **Vấn đề nghiên cứu:** Benchmark sinh test oracle thực tế.
- **Phương pháp / prompt / feedback:** Ẩn oracle, sinh lại oracle, biên dịch/chạy và đánh giá mutation.
- **Dataset:** OE25dev: 25 dự án Java, 56 modules, 6 loại oracle.
- **Mô hình và công cụ:** TOGBench; Java 8.
- **Chỉ số:** Compile/execution validation; mutation adequacy.
- **Kết quả ghi nhận:** 77.299 single-oracle instances theo README; giữ ngữ cảnh test do developer viết.
- **Hạn chế và lưu ý:** Tập trung oracle, không phải sinh toàn bộ test; Java 8 khác môi trường JDK 17.
- **Liên hệ RQ:** Cao — yêu cầu expected output đúng; tránh assertion vô nghĩa.
- **Vị trí dẫn chứng:** GitHub README: Overview, Features; DOI bài báo.
- **Nguồn:** https://github.com/assert-lab/TOGBench | https://doi.org/10.1145/3805760.3814927
- **Mức kiểm chứng:** Abstract / README
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P18 — Measuring the Influence of Incorrect Code on Test Generation

- **Phân loại:** Liên quan
- **Năm danh sách GV:** 2024
- **Tên bài:** Measuring the Influence of Incorrect Code on Test Generation
- **Tác giả:** Dong Huang; Jie M. Zhang; Mark Harman; Mingzhe Du; Heming Cui
- **Vấn đề nghiên cứu:** Bản preprint của công trình P11.
- **Phương pháp / prompt / feedback:** So sánh test khi LLM nhận mã đúng/sai.
- **Dataset:** 3 benchmark; 41 ví dụ repo-level (abstract phiên bản hiện hành).
- **Mô hình và công cụ:** 11 LLM.
- **Chỉ số:** Accuracy, coverage, bug detection.
- **Kết quả ghi nhận:** Abstract phiên bản hiện hành: cải thiện 57%, 12%, 24% khi cung cấp mã đúng.
- **Hạn chế và lưu ý:** Trùng nghiên cứu P11; cần đối chiếu v1 nếu trích số liệu năm 2024.
- **Liên hệ RQ:** Cao — giữ đúng danh sách GV, chỉ tính một nghiên cứu khi tổng hợp.
- **Vị trí dẫn chứng:** arXiv Abstract; lịch sử phiên bản.
- **Nguồn:** https://arxiv.org/abs/2409.09464
- **Mức kiểm chứng:** Abstract
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P19 — Productive Coverage: Improving the Actionability of Code Coverage

- **Phân loại:** Liên quan
- **Năm danh sách GV:** 2024
- **Tên bài:** Productive Coverage: Improving the Actionability of Code Coverage
- **Tác giả:** Goran Petrovic; Gordon; Luka Kalinovcic; Marko Ivanković; Mateusz Lewko; Rene Just; Yana Kulizhskaya (metadata Google)
- **Vấn đề nghiên cứu:** Giúp developer ưu tiên vùng chưa phủ có ích.
- **Phương pháp / prompt / feedback:** Xác định mã chưa phủ tương tự mã đã test/được chạy thường xuyên.
- **Dataset:** Codebase Google; C++, Java, Go, Python.
- **Mô hình và công cụ:** Productive Coverage.
- **Chỉ số:** Coverage; developer sentiment; hiệu suất review/authoring.
- **Kết quả ghi nhận:** Tăng coverage trên baseline mạnh; không giảm hiệu suất viết mã theo abstract.
- **Hạn chế và lưu ý:** Không nghiên cứu LLM; không phải mọi nhánh chưa phủ đều đáng test.
- **Liên hệ RQ:** Trung bình — lý giải giá trị và giới hạn của coverage feedback.
- **Vị trí dẫn chứng:** Google Research Abstract; ICSE-SEIP 2024.
- **Nguồn:** https://research.google/pubs/productive-coverage-improving-the-actionability-of-code-coverage/
- **Mức kiểm chứng:** Abstract
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

## P20 — A Study of Flaky Failure De-Duplication to Identify Unreliably Killed Mutants

- **Phân loại:** Liên quan
- **Năm danh sách GV:** 2024
- **Tên bài:** A Study of Flaky Failure De-Duplication to Identify Unreliably Killed Mutants
- **Tác giả:** Abdulrahman Alshammari; Paul Ammann; Michael Hilton; Jonathan Bell
- **Vấn đề nghiên cứu:** Xác định mutant bị kill không đáng tin do flaky tests.
- **Phương pháp / prompt / feedback:** Phân tích flaky tests; so sánh failure de-duplication với chạy lặp.
- **Dataset:** 22 dự án Java.
- **Mô hình và công cụ:** Mutation testing; failure de-duplication.
- **Chỉ số:** Unreliably killed mutants; chi phí tính toán.
- **Kết quả ghi nhận:** 19% mutant bị kill bởi flaky tests là do flakiness của ít nhất một test.
- **Hạn chế và lưu ý:** Chỉ liên quan gián tiếp tới BC; mutation không phải outcome chính của RQ.
- **Liên hệ RQ:** Trung bình — kiểm soát nondeterminism, ghi lại lỗi và lặp chạy.
- **Vị trí dẫn chứng:** ICST Mutation 2024 Abstract.
- **Nguồn:** https://conf.researchr.org/details/icst-2024/mutation-2024-papers/5/A-Study-of-Flaky-Failure-De-Duplication-to-Identify-Unreliably-Killed-Mutants
- **Mức kiểm chứng:** Abstract
- **Đọc toàn văn:** Chưa xác nhận đọc toàn văn

Current assigned database (protocol v0.5): OpenAlex. Existing evidence retains original source and reviewer.
