# RQ validation — SP27-W5-05 (Phạm Duy Hải, nguồn IEEE Xplore)

**RQ (giữ nguyên):** *On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?*

Nguồn: 56 paper đã qua PRISMA (`evidence-table.md`). Số trang là trang của file PDF trong `papers/`. Câu trích giữ nguyên tiếng Anh.

## Tóm tắt

- **Paper gần nhất là R135 Panta.** R135 giống RQ ở **C** (prompt một lần, không feedback) và **O** (branch coverage).
- R135 khác RQ ở 2 yếu tố:
  - **P** (dataset): Defects4J, JUnit 4 → đây là **GAP-D**.
  - **I** (LLM): chỉ Llama → đây là **GAP-T**.
- Cả hai gap đều có bằng chứng từ chính các paper. Vì vậy **giữ RQ**, nhãn tính mới là **Mới (new)**.
- Paper cần nói rõ khi bảo vệ: **R027**. Bài này có chạy GPT-4 Turbo và Claude 3.5 Sonnet trên Java, nhưng không so với prompt một lần và không đưa nhánh chưa phủ vào prompt (xem §3 và §5).

---

## 3. Paper gần nhất và bảng căn hàng

**Vì sao chọn R135 Panta** (Gu, Nashid, Mesbah; ICSE 2026):
- R135 và R049 là 2 paper duy nhất **có đụng tới đủ** P, I, C, O (cột Near RQ ⚑ trong `evidence-table.md`).
- So kỹ với RQ thì R135 gần hơn:
  - Biến thể Panta_cov **chỉ** thêm "locations of uncovered lines and branches" (p.8).
  - R049 gộp feedback chung với slicing và gợi ý ràng buộc (p.3).

**Đụng tới chủ đề và giống y RQ là hai chuyện khác nhau:**

| Yếu tố | RQ nhóm | R049 CogPath | R135 Panta | R027 (multi-stage self-repair) |
|---|---|---|---|---|
| P | 100 bài Java IBM CodeNet, JUnit 5 | Một phần: Defects4J, JUnit 4.13.2 (p.5–6) | Một phần: Defects4J, JUnit 4.13.2 (p.6) | Một phần: ProjectTest, có Java, JaCoCo (p.3) |
| I | Feedback uncovered-branch JaCoCo cho ChatGPT và Claude | Một phần: nhánh chưa phủ từ JaCoCo, gộp với kỹ thuật khác; Qwen3-Coder-30B (p.3, p.6) | Một phần: chỉ feedback dòng/nhánh chưa phủ, nhưng so sánh chỉ chạy với Llama 3.3 70B (p.8) | Một phần: có GPT-4 Turbo và Claude 3.5 Sonnet (Table I, p.4), nhưng feedback là sửa lỗi theo loại lỗi + bước tối ưu điểm coverage (p.2); bài không nói có đưa nhánh chưa phủ vào prompt |
| C | Prompt một lần, không feedback | Giống: Vanilla Prompt (p.6) | Giống: single pass, không feedback (p.8) | Khác: từng model chỉ so với simple self-repair (Table I, p.4); prompt một lần (Raw) chỉ có số trung bình chung 9 model × 3 ngôn ngữ (Table II, p.4) |
| O | Branch coverage | Giống (Table II, p.7) | Giống (Table 3, p.8) | Giống (Table I, p.4) |

→ R135 giống RQ ở **2 yếu tố** (C, O), R049 cũng 2 nhưng phần I gộp nhiều kỹ thuật hơn, R027 chỉ 1 (O). Vậy **R135 là paper gần nhất**.

**Bảng căn hàng (với R135):**

| Yếu tố | Paper gần nhất: R135 (2026) | RQ nhóm | Khác ở đâu, căn cứ |
|---|---|---|---|
| P | 130 class của 14 project Defects4J v2.0.1, JUnit 4.13.2 (Table 1, p.6) | 100 bài Java IBM CodeNet, JUnit 5 | **GAP-D.** 8/56 paper tự nêu kết quả chỉ đúng trên dataset đã dùng (§5.1). R049 p.9: "Our evaluation is further limited to Java projects from the Defects4J benchmark" |
| I | Feedback dòng/nhánh chưa phủ (JaCoCo 0.8.11), chỉ với Llama 3.3 70B. GPT-4o Mini và Claude 3.5 Haiku chỉ chạy Panta đầy đủ (p.7–9) | Feedback uncovered-branch JaCoCo, với ChatGPT và Claude | **GAP-T.** 4/56 paper tự nêu chỉ thử ít LLM (§5.1). So sánh có/không feedback của R135 chỉ chạy trên Llama (Table 3, p.8) |
| C | Single pass, không feedback (p.8) | Prompt một lần, không feedback | = |
| O | Branch coverage, JaCoCo (Table 3, p.8) | Branch coverage, JaCoCo | = |

**Đọc bảng:** có 2 yếu tố khác (P và I), cả hai đều có bằng chứng → nhãn **Mới (new)** → **giữ RQ**.

---

## 5. Gap và RQ lấp gap

### 5.1 Bảng gap

| Hạn chế (viết gọn) | Paper nêu (trích nguyên văn, trang) | Paper đã giải quyết | Còn lại | Kết luận |
|---|---|---|---|---|
| Chỉ thử một hoặc rất ít LLM, kết quả có thể không khái quát sang model khác | R012 p.10 "The threats to the validity of HITS are the limited dataset and generalisation to other LLMs"; R032 p.8 "may not be directly generalizable to other architectures"; R037 p.10 "Our study relies exclusively on a single LLM, GPT-4o mini"; R134 p.16 "This restricts the generalizability of our findings to other languages or models" | **Chỉ giải quyết một phần.** R027 (9 LLM), R004 (6 LLM), R022, R031, R130 (3 LLM) có thử nhiều model, nhưng không bài nào so **feedback dòng/nhánh chưa phủ** với **prompt một lần** cho từng model. 5 paper có so sánh có/không feedback coverage (R029, R046, R049, R135, R139) đều chỉ chạy so sánh đó trên **một** LLM | 4 paper | **Gap mạnh, GAP-T** |
| Kết quả giới hạn trong dataset đã chọn, có thể không khái quát sang dataset khác | R005 p.11 "may not be applicable across different datasets"; R012 p.10 (câu trên); R039 p.17 "may not be generalizable to different unit test generation datasets"; R046 p.16 "would also be confirmed by extending the across more projects or languages"; R049 p.9 "Our evaluation is further limited to Java projects from the Defects4J benchmark"; R071 p.10 "due to size of the benchmarks, we do not attempt to generalize our results and conclusions"; R118 p.10 "it could not be enough to generalize to all data points in the world"; R130 p.19 "Our findings might not generalize to other datasets" | **Chỉ giải quyết một phần.** Hai paper Java so feedback coverage với prompt một lần (R049, R135) đều chỉ dùng Defects4J. R027 dùng dataset Java khác (ProjectTest), nhưng so với simple self-repair, không so với prompt một lần cho riêng Java | 8 paper | **Gap mạnh, GAP-D** |
| Benchmark có thể đã nằm trong dữ liệu huấn luyện LLM | R049 p.9 (data contamination, Defects4J); R135 p.10 "may have encountered parts of the Defects4J codebase during pretraining"; R130 p.19 "potential data leakage" | Một phần: R005 p.11 dùng dataset "remains unseen for gpt-3.5-turbo"; R042 p.21 thêm project "not covered by the training corpus" | — | Gap yếu, không dùng |

**5 paper có so sánh có/không feedback coverage, mỗi paper chỉ một LLM:**

| Paper | Ngôn ngữ | LLM | Chỗ kiểm |
|---|---|---|---|
| R029 | Python | DeepSeek-R1-Distill-Qwen-7B | p.1; Table I p.5 |
| R046 | C++ | DeepSeek-Coder 33B (các cấu hình của cùng model) | p.1; Table 3 p.11 |
| R049 | Java | Qwen3-Coder-30B (Vanilla chỉ chạy với model này) | p.6; Table II p.7 |
| R135 | Java | Llama 3.3 70B | Table 3 p.8 |
| R139 | Python | gpt-4o ("CoverUp (ablated)") | p.14; Table 1 p.17 |

**Các paper thử nhiều LLM nhưng không giải quyết gap này:**
- R027: so multi-stage feedback với simple self-repair (Table I, p.4). Prompt một lần chỉ có số trung bình chung (Table II, p.4). Feedback là sửa lỗi + tối ưu điểm coverage (p.2).
- R004: báo coverage cuối cùng của ASTER cho 6 LLM, không tách trước/sau bước bổ sung coverage (Fig. 5, p.7).
- R022: so các tool khác nhau (CoverUp, HITS…) với LLM-Plain (có sửa lỗi), không so cùng một quy trình có/không feedback (Table II, p.6).
- R031: Rust; so cả framework với model gốc trên 3 LLM (p.2), không tách riêng feedback coverage.
- R130: feedback là lỗi biên dịch/chạy, không phải coverage (p.17).

### 5.2 Phát biểu gap

**GAP-T (yếu tố I, LLM):**
Trong 56 paper đã xem xét, 4 paper (R012, R032, R037, R134) cùng nêu hạn chế chỉ thử một hoặc rất ít LLM nên kết quả có thể không khái quát sang model khác. Ở 5 paper so sánh có và không có feedback coverage (R029, R046, R049, R135, R139), so sánh đó chỉ chạy trên một LLM. Các paper thử nhiều LLM (R004, R022, R027, R031, R130) không so feedback dòng/nhánh chưa phủ với prompt một lần cho từng model. Không paper nào trong bảng so sánh tác dụng của feedback coverage trên hai LLM khác nhau (trong phạm vi tài liệu đã tìm).

**GAP-D (yếu tố P, dataset):**
Trong 56 paper đã xem xét, 8 paper (R005, R012, R039, R046, R049, R071, R118, R130) cùng nêu hạn chế kết quả chỉ được đánh giá trên dataset đã chọn và có thể không khái quát sang dataset khác. Hai paper Java so sánh feedback coverage với prompt một lần (R049, R135) đều chỉ dùng Defects4J. Không paper nào trong bảng làm so sánh này trên một dataset Java khác Defects4J (trong phạm vi tài liệu đã tìm).

Kiểm tra 5 điều kiện (cho cả hai gap):

| Điều kiện | GAP-T | GAP-D |
|---|---|---|
| 1. Có mẫu số và tên paper | 4/56, kèm tên | 8/56, kèm tên |
| 2. Một gap, một loại | GAP-T, yếu tố I | GAP-D, yếu tố P |
| 3. Có căn cứ | Trích nguyên văn + trang (5.1) | Trích nguyên văn + trang (5.1) |
| 4. Chỉ trong phạm vi tài liệu đã tìm | ✔ | ✔ |
| 5. Không nêu giải pháp, không báo trước kết quả | ✔ | ✔ |

### 5.3 RQ lấp gap

| Gap | RQ lấp gap | Khác RQ ban đầu |
|---|---|---|
| GAP-T và GAP-D | On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback? | Không khác (RQ ban đầu, giữ nguyên) |

O đo được bằng số: branch coverage do JaCoCo tính.

### 5.4 Câu lợi ích

Nhóm muốn biết feedback uncovered-branch từ JaCoCo có giúp ChatGPT và Claude đạt branch coverage cao hơn prompt một lần hay không. Kết quả giúp đội kiểm thử dự án Java đang dùng ChatGPT hoặc Claude để sinh JUnit test quyết định có thêm bước chạy JaCoCo và gửi lại nhánh chưa phủ cho model không. Hiện họ chưa có căn cứ: tác dụng của feedback mới chỉ được đo trên Defects4J, và mỗi lần chỉ trên một model (Qwen, Llama, GPT-4o…).
- **Cả hai model đều tăng rõ:** thêm bước JaCoCo vào quy trình, dù dùng model nào.
- **Chỉ một model tăng:** chỉ thêm bước này khi dùng model đó.
- **Chưa thấy khác biệt:** giữ prompt một lần để đỡ tốn lượt gọi và thời gian, và báo khoảng tin cậy để biết có cần mẫu lớn hơn không.
