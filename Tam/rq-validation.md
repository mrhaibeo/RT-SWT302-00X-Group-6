# RQ validation — TranBinhTam — SP27-W5-05

**RQ (kept):** On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

## Summary
20 provisional INCLUDE studies; 101 UNSURE remain. R101 TestART is the provisional closest candidate because it alone carries all four archived broad PICO codes. R210 CoverUp is another relevant candidate. No exact match or final novelty established.

## Closest paper and alignment
| Element | RQ | R101 TestART | R210 CoverUp |
|---|---|---|---|
| P | 100 Java CodeNet, JUnit 5 | Java Defects4J; JUnit version not established | Python |
| I | ChatGPT and Claude, JaCoCo uncovered branches | GPT-3.5, OpenClover uncovered true/false branches; repair also differs | GPT-4o, uncovered lines/branches and execution feedback |
| C | Single-shot without feedback | Initial generation baseline; isolation not established | Ablated single prompt; multiple components differ |
| O | JaCoCo branch coverage | OpenClover branch coverage 43.10% vs 69.40% | Overall branch 19% vs 49%; median per-module 7% vs 67% |

Locators: R101 §§3.3.2, 4.4 Tables 3–4 (https://arxiv.org/html/2408.03095); R210 §§3.2–3.3, 4.3 Fig.16 (https://arxiv.org/html/2403.16218). Archived evidence, not independently checked. Do not pool different aggregation units.

## Gaps and RQ
| Gap | Evidence in current archive | Remaining question | Status |
|---|---|---|---|
| GAP-D (P) | R101 uses Defects4J; R210 Python; R198 uses HumanEval/SF110 | Transfer to 100 Java CodeNet problems with JUnit 5 | Candidate; author limitation quotes/pages not established |
| GAP-T (I) | R101 GPT-3.5/OpenClover; R210 GPT-4o; R198 JaCoCo but no feedback | Compare ChatGPT and Claude with JaCoCo uncovered-branch feedback | Candidate; full corpus review pending |
| Comparator isolation (C) | R101 repair and iteration differ; R210 ablation changes multiple components | Separate feedback effect from iteration and repair | Methodological caveat |

Denominator: 20 provisional INCLUDE, not 56. Counts of papers explicitly stating each limitation are not established. No claim of first-ever method. Novelty: provisional extension; final label pending. RQ retained without modification.

## Benefit statement
The experiment would help Java testing teams decide whether the extra JaCoCo feedback step is worthwhile for each model. If improvement is demonstrated, assess it against cost; if not, report uncertainty rather than assume equivalence.

## Existing evidence and proposed design


RQ có cơ sở phương pháp để kiểm nghiệm, nhưng chưa được trả lời bằng thực nghiệm của nhóm. R101 TestART (Defects4J, OpenClover, Tables 3–4) ghi 43.10% so với 69.40% branch coverage (+26.30 điểm %); repair và iteration cũng thay đổi. R210 CoverUp (Python, Figure 16) ghi overall 19% so với 49% (+30 điểm %), median per-module 7% so với 67% (+60 điểm %); ablation thay đổi nhiều thành phần. Không gộp các giá trị khác đơn vị tổng hợp. R216 UTGen (Table V) ghi 18.68% so với 17.87% (-0.81 điểm %), không phải đối chứng coverage feedback. R117/R184 là Python, không có đối chứng single-shot cô lập. Không meta-analysis hoặc khẳng định quan hệ nhân quả từ các kết quả này.

Nguồn lưu trong Evidence Table: https://arxiv.org/html/2408.03095 ; https://arxiv.org/html/2403.16218 ; https://arxiv.org/html/2408.11710 ; https://arxiv.org/html/2503.14000 ; https://arxiv.org/html/2503.07358

## Thiết kế kiểm nghiệm đề xuất (chưa thực hiện, cần PL xác nhận)

- Khóa 100 bài Java IBM CodeNet, phiên bản JDK/JUnit 5/JaCoCo, mã nguồn và tiêu chí hợp lệ trước khi chạy.
- Với mỗi bài và mỗi model ChatGPT/Claude, so sánh single-shot không feedback với prompt có uncovered-branch feedback; lưu model/version, prompt, seed nếu hỗ trợ, số vòng và ngân sách token. Giữ môi trường chạy giống nhau. Ghi rõ ngân sách khác nhau; nếu muốn cô lập tác động feedback, bổ sung đối chứng lặp không feedback với ngân sách tương đương.
- Đo branch coverage JaCoCo trên cùng mã production, ghi covered/missed branches; quy định trước cách xử lý không có branch, lỗi compile, timeout và test fail. Không âm thầm bỏ bài thất bại.
- Phân tích chênh lệch ghép cặp theo bài và model, báo cáo trung bình/trung vị, khoảng tin cậy và số bài hợp lệ; đề xuất bootstrap ghép cặp hoặc kiểm định phù hợp sau khi khóa kế hoạch. Không coi các lần lặp là bài độc lập.
- Lưu raw results, test code, coverage XML và log; không ghi kết quả giả.

**Trạng thái:** chưa có dữ liệu thực nghiệm nhóm; không kết luận ChatGPT/Claude với feedback tốt hơn single-shot trên CodeNet.

