# Crosscheck — pending (2026-12-11)

Pilot extractions R038, R064 and SB056: independent reviewer must extract 10 cells separately before viewing first extraction; compare each cell, record agreement/disagreement, source locator, resolution, date. Source workbook sheet 6b contains the template. 44 INCLUDE rows have extraction entries in supplied workbook, 3 pilots await crosscheck, no independent agreement claimed. Remaining 41 entries are provisional until pilot procedure and crosscheck confirmed. Pham Duy Hai is assigned independent reviewer per prior allocation; no reviewer sign-off recorded.

## Independent crosscheck — reviewer: Phạm Duy Hải (2026-12-15)

**Phạm vi.** 3 paper pilot R038, R064, SB056; mỗi paper 10 ô theo mẫu GV (review-protocol §5). Đối chiếu với PDF trong `NguyenThaiHai/SLR/papers/`. Trang là trang của file PDF.

**Cách làm và giới hạn (ghi trung thực).**
- Không hoàn toàn mù: reviewer đã đọc bảng gộp `team-synthesis/evidence-table-merged.md` trước khi kiểm.
- Bản so sánh nháp từng ô được chuẩn bị với hỗ trợ của Claude (tìm số liệu và vị trí trong PDF), theo review-protocol §10. Reviewer mở PDF tại từng vị trí để xác nhận trước khi chốt.
- Không tính kappa hay tỷ lệ đồng thuận chính thức.

| Record ID | Ô | Giá trị NTH | Evidence locator (PDF) | Reviewer | Verdict | Correction | Date |
|---|---|---|---|---|---|---|---|
| R038 | Paper | Large Language Models for Automated Software Test Generation (2026), IJITRS 2(2):52–58, DOI 10.63090/IJITRS/3139.3209.0022 | p.1 (tên bài, Volume 2 Issue 2, DOI); số trang in 52–58 ở đầu/cuối 7 trang PDF | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| R038 | Tool/LLM | LLM-Test; GPT-4, temperature 0.4; CodeLlama-34B, StarCoder là backend khác; JaCoCo + PIT; 10 vòng/lớp | p.3 (temperature 0.4); p.4 (10 iterative refinement rounds per target class); p.6 §V.D (CodeLlama-34B ~7% thấp hơn) | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| R038 | Dataset | 4 dự án Java, 954 lớp (CLI 45, Gson 98, JFreeChart 524, FastJSON 287) | p.4 Table 1 (45+98+524+287 = 954, our calc.) | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| R038 | Metric | Branch coverage (JaCoCo), mutation (PIT), unique bugs, compilation rate, readability (3 người, 1–100) | p.4 §IV.A | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| R038 | Đối chứng | Randoop 120 s, EvoSuite 120 s, GPT-4 zero-shot, GPT-4 few-shot; lặp 5 lần | p.4 §IV.B ("repeated five times") | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| R038 | Kết quả | Branch 81.5 / 77.2 / 74.4 / 66.9 / 53.7; mutation 72.8 / 65.8 / 61.5 / 58.2 / 38.4; bugs 65/43/25/15/8; compile 94.1/87.6/82.3/100/100 | p.5 Table 2 | Phạm Duy Hải | Khớp (số liệu) | Ghi chú của NTH "Fig. 2–4 không có trong PDF": bản PDF trong repo có ảnh ở p.4, p.5, p.6 (pdfimages) và có chú thích Fig. 3 (p.5) và Fig. 4 (p.5–6) → xem lại và sửa ghi chú nếu hình có trong PDF | 2026-12-15 |
| R038 | Code | N/A | Không thấy link repository trong PDF | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| R038 | Hạn chế | 4 dự án Java; chi phí GPT-4; readability chủ quan; rò rỉ dữ liệu | p.6 §V.D Threats to Validity | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| R038 | Gần RQ | P I C O ⚑ | C = GPT-4 zero-shot (p.5 Table 2); I = nhánh chưa phủ + mutant còn sống (p.3) | Phạm Duy Hải | Khớp | Giữ ⚑: I khác RQ vì phản hồi gồm cả mutant (NTH đã ghi) | 2026-12-15 |
| R038 | Tin cậy | High 4/4 | Q1 p.4 (5 lần); Q2 p.4 Table 1; Q3 p.4 §IV.B; Q4 p.4 §IV.A | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| R064 | Paper | CoverUp, Proc. ACM Softw. Eng. 2(FSE), DOI 10.1145/3729398; NTH đọc arXiv v4 | p.1 (Article FSE128, 23 pages, July 2025, DOI 10.1145/3729398) | Phạm Duy Hải | Lệch nhẹ | PDF trong repo là bản FSE đã xuất bản, không phải arXiv v4. PDF ghi "Article FSE128", không ghi trang 2897–2919 → ghi rõ bản đã dùng và bỏ hoặc kiểm lại số trang | 2026-12-15 |
| R064 | Tool/LLM | gpt-4o-2024-05-13, temperature 0; SlipCover; 3 lượt nối tiếp | p.14 §4.1 ("run it twice more"); SlipCover p.5 | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| R064 | Dataset | CM 425 module / 35 dự án; PY 84 module; MT 163 hàm | p.13 §4.1 (35 open-source projects, 425 Python modules, 84 Python modules, 163 functions) | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| R064 | Metric | Line, branch, line+branch; tổng thể và trung vị/module | p.17 Table 1 | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| R064 | Đối chứng | CodaMosa (codex, gpt4o), MuTAP, CoverUp (ablated), ablation từng phần | p.17 Table 1; p.18 Table 2; p.19 Table 4, Fig. 17 | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| R064 | Kết quả | Table 1 line+branch: 60.3 / 48.6 / 45.2 / 34.0; trung vị 79.6 / 56.2 / 47.2 / 38.5; branch 49.2 / 33.6 / 28.6 / 19.0; Table 2 MT 89.7 vs 79.3; Table 5: no-coverage −1.6 branch | p.17 Table 1; p.18 Table 2; p.19 Fig. 17 | Phạm Duy Hải | **Lệch** | Theo PDF trong repo: CodaMosa (codex) line+branch **48.7%** (không phải 48.6); trung vị line+branch CodaMosa (codex) **55.1%** (không phải 56.2). Table 2 MT line+branch: CoverUp **89.0%** vs MuTAP (codex few-shot) **77.7%** (không phải 89.7 vs 79.3). Bản này không có Table 5; ablation ở Fig. 17 (p.19) không ghi số → bỏ số −1.6 hoặc đính kèm PDF arXiv v4 nếu lấy từ đó. Branch 49.2 / 33.6 / 28.6 / 19.0 khớp | 2026-12-15 |
| R064 | Code | github.com/plasma-umass/coverup | p.21 §7 Data Availability | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| R064 | Hạn chế | Phụ thuộc benchmark; module thiếu; chỉ họ GPT-4; timeout youtube_dl | p.20 §5 Threats to Validity; p.16 (youtube_dl) | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| R064 | Gần RQ | I C O ⚑ | p.17 §4.3 (ablated = chỉ prompt LLM) | Phạm Duy Hải | Khớp | Giữ ⚑: ablated bỏ nhiều thành phần cùng lúc, không phải chỉ bỏ coverage (NTH đã ghi) | 2026-12-15 |
| R064 | Tin cậy | High 4/4 | Q1 p.14; Q2 p.13; Q3 p.17–18; Q4 p.17 | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| SB056 | Paper | Hallucination to Consensus, TOSEM 35(12), DOI 10.1145/3803418 | p.1 (ACM TOSEM, DOI 10.1145/3803418) | Phạm Duy Hải | Lệch nhẹ | PDF ghi "ACM Trans. Softw. Eng. Methodol. 1, 1 (January 2026)" và "Manuscript submitted to ACM"; không thấy 35(12) → ghi nguồn của số tập/số hoặc ghi theo PDF | 2026-12-15 |
| SB056 | Tool/LLM | CANDOR; Llama 3.1 70B + DeepSeek R1 distilled 70B (2000 token); 3 pipeline; max_attempt = 3; JUnit 5; JaCoCo | p.14 §4.4; JUnit 5 p.6; Jacoco p.7 | Phạm Duy Hải | Khớp, thiếu 1 ý | Bổ sung: tác giả có thử CodeLlama 70B và Mistral 22B làm basic LLM, kết quả ở Appendix (p.14) | 2026-12-15 |
| SB056 | Dataset | HumanEvalJava 160; LeetCodeJava 100 (50 medium, 50 hard) | p.11 §4.1 | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| SB056 | Metric | Line, branch, mutation score, oracle correctness; Wilcoxon; A12 | p.13 §4.3 | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| SB056 | Đối chứng | EvoSuite, LLM-Empirical (GPT-3.5-Turbo, có thành phần sửa test), TOGLL, EVO-CANDOR, ablation | p.12 (LLM-Empirical dùng GPT-3.5-Turbo, có component fixes test cases) | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| SB056 | Kết quả | Table 1 HumanEvalJava: CANDOR 0.991/0.950/0.980; EvoSuite 0.961/0.942/0.858; LLM-Empirical 0.704/0.688/0.823 (và 2 bộ LeetCode) | p.14 Table 1 | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| SB056 | Code | github.com/qiqiguana/candor | p.14 chú thích 1 | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| SB056 | Hạn chế | Không có lỗi thật; phụ thuộc LLM; ngẫu nhiên; 2 bộ dữ liệu; so TOGLL bất lợi | p.19 §6.2 Threats to validity | Phạm Duy Hải | Khớp | — | 2026-12-15 |
| SB056 | Gần RQ | P I O ⚑ | JaCoCo uncovered lines (p.7); baseline không phải single-shot (p.12) | Phạm Duy Hải | Khớp | Giữ ⚑: phản hồi là dòng chưa phủ, không nêu rõ nhánh | 2026-12-15 |
| SB056 | Tin cậy | High 4/4 | Q1 p.11 (3 lần); Q2 p.11; Q3 p.12; Q4 p.13 | Phạm Duy Hải | Khớp | — | 2026-12-15 |

**Tóm tắt.** 30 ô: 27 khớp (2 trong đó cần bổ sung/sửa ghi chú nhỏ), 1 ô lệch số liệu (R064 Kết quả), 2 ô lệch nhẹ về thông tin xuất bản (R064, SB056 Paper).

**Việc NTH cần làm:** sửa ô Kết quả của R064 theo bản PDF trong repo (hoặc đính kèm PDF arXiv v4 nếu giữ số cũ); ghi rõ phiên bản PDF đã dùng cho R064 và SB056; bổ sung CodeLlama 70B / Mistral 22B vào SB056; xem lại ghi chú Fig. 2–4 của R038. Sau khi sửa, cập nhật Status trong evidence-table.md và ghi ngày sửa ở đây.

**Kết luận pilot:** R038 và SB056 dùng được như đã trích; R064 dùng được sau khi sửa số. 41 dòng còn lại vẫn là provisional theo quy trình.
