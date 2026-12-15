# RBL-3 — Đề cương nghiên cứu · Group 6 · SP27-W5-05

| Mục | Thông tin |
|---|---|
| Tên đề tài | Đánh giá phản hồi nhánh chưa phủ của JaCoCo trong sinh test JUnit 5 bằng ChatGPT và Claude trên IBM CodeNet |
| English title | Evaluating JaCoCo Uncovered-Branch Feedback for LLM-Based JUnit 5 Test Generation on IBM CodeNet |
| Nhóm | Group 6 — SWT302 — SP27-W5-05 |
| Thành viên | Nguyễn Thái Hải (trưởng nhóm); Trần Đỗ Thái Duy; Nguyễn Minh Phúc; Phạm Duy Hải; Trần Bình Tâm |
| Giảng viên hướng dẫn | Lê Thị Quỳnh Chi |
| Phiên bản | v0.3 — 15/12/2026. Kết quả pilot, phiên bản model chính xác và ngày cụ thể sẽ bổ sung sau pilot tuần 7–8 |
| Xung đột lợi ích | Mỗi thành viên tự khai báo trước khi ký |
| Bản tiếng Anh | [`proposal_en.docx`](proposal_en.docx) (template tiểu ban). Nếu hai bản lệch nhau, bản này là chuẩn |
| Khai báo sử dụng AI | Được sự cho phép của giảng viên, nhóm dùng Claude (Anthropic) để tổ chức ghi chú tổng quan, soạn và chỉnh sửa văn bản đề cương, định dạng tài liệu tham khảo. Mọi số liệu và trích dẫn lấy từ repo nhóm và PDF gốc; mỗi thành viên kiểm tra phần mình phụ trách trước khi ký cam kết |

## §1. Giới thiệu

LLM có thể sinh unit test rất nhanh, nhưng một lần sinh thường bỏ sót các nhánh điều kiện. Nhiều công cụ gần đây đưa thông tin coverage ngược lại cho model để sinh thêm test, nhưng mỗi nghiên cứu chỉ thử một hoặc vài model, và chính tác giả thừa nhận kết quả phụ thuộc model. Chưa nghiên cứu nào trong phạm vi nhóm đã tổng quan đo, trong cùng một điều kiện, mức thay đổi branch coverage nhờ phản hồi nhánh chưa phủ cho cả ChatGPT và Claude.

**Câu hỏi nghiên cứu (nguyên văn đã đăng ký):** *On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?*

Nhóm đề xuất thực nghiệm ghép cặp: 100 bài × 2 model × 2 quy trình (một lần; có tối đa hai vòng phản hồi) × 3 lần lặp, đo branch coverage bằng JaCoCo, kiểm định Wilcoxon ghép cặp cho từng model. Kết quả được báo cả khi không có khác biệt hoặc khác biệt âm.

**Từ khóa:** LLM-based unit test generation; branch coverage; coverage feedback; JaCoCo; JUnit 5; IBM CodeNet.

## §2. Problem statement

**Cơ sở tài liệu.** Năm thành viên dùng chung chuỗi tìm kiếm và tiêu chí IC/EC trên năm nguồn (IEEE Xplore, ACM DL, OpenAlex, Semantic Scholar, Google Scholar kèm arXiv), sau đó snowball xuôi và ngược. Tổng cộng 238 dòng evidence INCLUDE; sau khi bỏ 95 dòng trùng còn **143 nghiên cứu** ([evidence-table-merged](evidence-table-merged.md), [PRISMA nhóm](prisma-team.md)). Các con số này còn tạm thời cho đến khi xử lý xong các quyết định full-text và crosscheck còn lại.

| Nghiên cứu | Kết quả chính | Hạn chế đối với RQ |
|---|---|---|
| TestART [1] | ChatGPT-3.5, Defects4J, JUnit 4 + OpenClover; branch coverage 43.10% → 69.40% (Table 4, p.15) | Phản hồi coverage đi cùng sửa test và lặp; chỉ một model |
| Panta [2] | Llama 3.3 70B, 130 lớp Defects4J; một lần 24.87%, có phản hồi coverage 50.08%, lặp không có coverage 50.64% (Table 3, p.8) | Phần tăng chủ yếu do lặp và sửa: khác biệt giữa có và không có thông tin coverage là −0.56 điểm %, không có ý nghĩa thống kê (paired t-test, p.8). Claude chỉ chạy với Panta đầy đủ, không có so sánh với chạy một lần |
| CogPath [3] | Qwen3-Coder, 130 lớp Defects4J; 14.90% → 44.41% (Table II, p.7) | Phản hồi đi cùng slicing và gợi ý ràng buộc |
| LegaTest [4] | DeepSeek 49.38% → 67.75%; GPT-5-mini 62.74% → 72.90% (Table 4, p.19) | Có tối ưu GA; chỉ GPT-5-mini có baseline zero-shot thô (Table 7) |
| HITS [5], PALM [6], Onishi và cs. [7] | Tác giả nêu giới hạn chuyển kết quả sang model khác (HITS p.10, PALM p.10, [7] p.8) | Trong 123 nghiên cứu của bản phân tích ngày 15/12, ít nhất 23 bài nêu hạn chế này ([rq-validation §5](rq-validation.md)); 20 bài bổ sung sau đó không thay đổi kết luận |

**Gap G1 (GAP-T, yếu tố I):** trong phạm vi tài liệu đã tìm, chưa nghiên cứu nào ước lượng, cho cả ChatGPT và Claude so với baseline một lần của chính model đó, mức thay đổi branch coverage của test JUnit 5 nhờ phản hồi nhánh chưa phủ của JaCoCo trên IBM CodeNet.

**Nhãn tính mới: EXTENSION.** Kỹ thuật phản hồi coverage không mới (đã có ở TestART, Panta). Phần mở rộng là so sánh có kiểm soát trên hai model, trong bối cảnh mới (bài CodeNet độc lập, JUnit 5). Nhóm không tuyên bố phương pháp mới hay "lần đầu tiên".

**Ý nghĩa.** Kết quả giúp người phát triển và tester quyết định, với từng model, có đáng bỏ thêm lượt gọi API và lần chạy test để đổi lấy phần coverage tăng thêm hay không. Mức tăng nhỏ, bằng không hoặc âm cũng là bằng chứng hữu ích. Branch coverage không chứng minh khả năng phát hiện lỗi; đây là giới hạn được ghi rõ.

**Đóng góp dự kiến (không phải kết quả):**
1. So sánh ghép cặp trên cùng 100 bài, báo mức thay đổi và độ bất định riêng cho từng model, kể cả kết quả âm.
2. Gói tái lập: manifest mẫu, prompt, cấu hình, mã đo và log (đã loại thông tin nhạy cảm, tuân thủ license).
3. Đánh giá mức độ chuyển được của các kết quả trước sang model mới và bài Java độc lập, kèm chi phí và tỷ lệ bộ test hợp lệ.

## §3. Related work

| Nhóm phương pháp | Nghiên cứu tiêu biểu (ID gộp) | Hàm ý / hạn chế |
|---|---|---|
| Prompt dựa trên phân tích tĩnh / đường đi | HITS (M015), CogPath (M082) | Cắt lát, chia đường đi có thể tăng coverage; không phải phản hồi thuần |
| Sinh test lặp có hướng dẫn coverage | TestART (M019), CoverUp (M035), TELPA (M115) | Khác công cụ, ngôn ngữ và thành phần sửa test; CoverUp trên Python |
| Phản hồi và so sánh model | Panta (M094), LegaTest (M117), LLM-Test (M093) | Baseline không đồng nhất; chưa đo hai model với baseline của chính chúng |
| Benchmark và đánh giá tự động | CodeNet [8], TestForge (M124), CANDOR (M043) | TestForge đã dùng CodeNet + JUnit 5 + JaCoCo nhưng không có phản hồi |

### 3.1 Khác biệt với nghiên cứu gần nhất (Panta [2])

| Yếu tố | Panta | Nhóm 6 | Khác biệt |
|---|---|---|---|
| P | 130 lớp Defects4J, JUnit 4.13.2 | 100 bài Java IBM CodeNet, JUnit 5 | Đổi bối cảnh, không phải thuật toán mới |
| I | Llama 3.3 70B; biến thể coverage động / phân tích tĩnh + động | ChatGPT và Claude; chỉ đưa số nhánh phủ/chưa phủ theo dòng của JaCoCo; tối đa hai vòng phản hồi | Kiểm tra chuyển giữa model; không dùng gợi ý đường đi CFG hay GA |
| C | Sinh một lần; lặp cơ bản | Cùng model, một prompt, không phản hồi | Giữ đúng RQ đã đăng ký |
| O | Branch coverage (Table 3) | Branch coverage JaCoCo trên code tham chiếu | Giữ metric; báo theo điểm % |
| Quy mô | Một LLM cho ablation | Hai model, N = 100, K = 3 | Ước lượng mức tăng riêng từng model và so sánh mô tả |

LegaTest đã đánh giá phản hồi với nhiều model, nên riêng việc "nhiều model" không phải điểm mới. Chất lượng theo bảng gộp: Panta và CogPath High (4/4), TestART High (3/4), LegaTest chưa chấm.

**Thuật ngữ trong tài liệu:** coverage-guided LLM-based unit test generation; feedback-driven iterative test generation.

## §4. Câu hỏi nghiên cứu và giả thuyết

**RQ:** *On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?* Nhóm không thêm RQ phụ; so sánh mức tăng giữa hai model là phân tích mô tả.

| Yếu tố | Thiết kế | Căn cứ |
|---|---|---|
| Dataset | N = 100 bài Java khác nhau từ IBM CodeNet; 10 bài pilot tách riêng | RQ; `data/raw/README.md` |
| LLM / công cụ | Một model OpenAI GPT và một model Anthropic Claude; JDK 17, Maven, JUnit 5, JaCoCo | RQ; `scripts/README.md` |
| Metric | BC = 100 × covered / (covered + missed) trên code tham chiếu; d = G − S (điểm %) | Panta, TestART |
| Ngưỡng | δ (điểm %) xác định từ mini-pilot 5–10 bài (Case 3) trước khi chạy chính | Hướng dẫn RBL-3; rq-validation §6.2 |
| Baseline | S = một lần, cùng model, cùng input, không phản hồi, không sửa | RQ; Panta Table 3 |
| Quy trình | G = prompt đầu giống S + tối đa 2 vòng phản hồi số nhánh chưa phủ của JaCoCo | rq-validation §6 |
| Kiểm định | Wilcoxon signed-rank ghép cặp, hai phía, hiệu chỉnh Holm cho 2 kiểm định, rank-biserial r | Hướng dẫn RBL-3 |

**H0(m):** phân phối hiệu số ghép cặp d của model m đối xứng quanh 0. **H1(m):** khác 0. Kết luận G "cao hơn" chỉ khi d dương và p sau hiệu chỉnh Holm < .05. Không bác bỏ H0 không có nghĩa là hai quy trình tương đương. Lợi ích thực tiễn yêu cầu thêm median(d) ≥ δ.

**Ngưỡng δ.** Các nghiên cứu [1]–[4] dùng dataset, cách đo và thành phần can thiệp khác nhau, nên không lấy trung vị của chúng làm ngưỡng chắc chắn. Nhóm chạy 5–10 bài pilot tách khỏi 100 bài chính, ghi phân bố d, chi phí, tỷ lệ test hợp lệ và mức trần coverage, rồi chốt δ (công thức, giá trị, lý do) trước khi chạy chính. Nếu pilot không hỗ trợ một ngưỡng dương hợp lý, nhóm báo giảng viên thay vì tự đặt số.

**Phạm vi.** Đo mức tăng coverage và chi phí trên 100 lời giải Java đã accepted, với cùng hai model và harness. Không đo độ đúng tổng quát của model, khả năng phát hiện lỗi, ngôn ngữ khác, integration test hay người viết test.

## §5. Giao thức thực nghiệm

### 5.1 Model và công cụ

- Model dự kiến: `gpt-6.1-terra` (OpenAI Responses API) và `claude-haiku-5-5` (Anthropic Messages API); xác nhận bằng smoke test trước khi chạy. Ghi ngày truy cập, model ID trả về, request ID, lý do dừng, số token và phiên bản SDK.
- Tham số theo đúng từng hãng hỗ trợ, giữ nguyên giữa S và G. Giới hạn dự kiến 4.096 token đầu ra và 8.192 token đầu vào mỗi lượt; kiểm tra ở pilot để tránh bị cắt.
- Môi trường: JDK 17, Maven 3.9.9, JUnit Jupiter 5.11.4, JaCoCo 0.8.12, Surefire 3.5.2. Chốt bản vá JDK, Docker digest và phiên bản Python/SciPy khi chạy pilot.

### 5.2 Prompt (bản nháp, chốt sau pilot và lưu hash)

Prompt đầu (dùng cho cả S và G, giống nhau từng byte):

```text
You are a Java testing assistant. Write JUnit 5 unit tests for the program below.
Problem statement: {problem_statement}
Source code (do not modify): {source_code}
Requirements: put all tests in one class named {test_class} in package {package}; use JUnit Jupiter 5 only (org.junit.jupiter.api); call the program through {entry_point}; give every test meaningful assertions on the program output; do not change the source code; return only the complete Java test file.
```

Prompt phản hồi (chỉ G, tối đa hai vòng):

```text
Your tests were compiled and run. JaCoCo reports the following branch coverage for the program under test:
{for each line with branches: line N — covered c of t branches, missed m}
Overall branch coverage: {BC}%.
Add JUnit 5 tests to the same class that execute the missed branches. Keep all existing tests unchanged and return the complete test file.
```

JaCoCo XML không cho biết cạnh true hay false nào chưa đi qua, nên prompt chỉ đưa đúng số liệu JaCoCo báo, không suy đoán thêm. Prompt không chứa oracle ẩn hay thông tin bí mật.

### 5.3 Dữ liệu và pipeline

- **Nguồn:** IBM Project CodeNet [8], dùng tập con TestForge nếu tải được và license cho phép. Kiểm tra quyền sử dụng và chia sẻ lại; lưu snapshot, problem ID, submission ID và SHA-256.
- **Quần thể:** lời giải Java accepted, chạy xác định được trên JDK 17 với harness cố định, có ít nhất 1 nhánh JaCoCo, không phụ thuộc mạng hoặc file ngoài danh sách cho phép. Mỗi bài một lời giải; loại bài không compile hoặc không có nhánh trước khi lấy mẫu; ghi lại mọi trường hợp loại.
- **Lấy mẫu:** sắp xếp theo problem_id rồi lấy ngẫu nhiên với seed 30206: 10 bài pilot trước, 100 bài chính sau. Không chọn bài dựa trên kết quả của model.
- **Harness và an toàn:** wrapper giống nhau, không đổi logic; expected output kiểm độc lập từ ví dụ chính thức. Test sinh ra chạy trong sandbox không mạng, không secret, giới hạn CPU/RAM/thời gian.
- **S:** sinh 1 lần → parse → compile/run → kiểm tra hợp lệ → JaCoCo XML.
- **G:** prompt đầu giống S → kiểm tra → phản hồi số nhánh chưa phủ → tối đa hai vòng → đánh giá bộ test cuối. Dừng khi đạt 100% hợp lệ hoặc hết lượt; ghi lý do dừng. Không thử lại model ngoài quy định, không chọn lần tốt nhất.
- **Tính coverage:** cộng counter BRANCH của các lớp tham chiếu, BC = 100 × C / (C + M), mẫu số cố định theo bài. Script đo được kiểm trên 3–5 ví dụ tính tay trước thực nghiệm.

### 5.4 Ground truth

Metric chính do JaCoCo đo tự động, không cần người gán nhãn. Nếu sau này phải gán nhãn thủ công, nhóm lập rubric, hai người gán thử, Cohen κ ≥ 0.7 và báo giảng viên trước khi triển khai.

### 5.5 Lặp và điều kiện dừng

N = 100, K = 3; 2 model × 2 quy trình → 1.200 lượt chạy điều kiện: S = 600 lượt gọi, G ≤ 1.800 lượt gọi, tổng ≤ 2.400. Dùng trung vị của 3 lần hợp lệ cho mỗi bài/model/quy trình. Dừng khi đủ N × K, không dừng hay thêm mẫu theo p-value. Dữ liệu pilot không gộp vào chạy chính.

### 5.6 Thứ tự chạy

Ngẫu nhiên hóa theo seed 30206 trong từng khối bài/model/lần lặp; xen kẽ S và G, không chạy hết S rồi mới G. Lưu run_id, thứ tự, thời điểm, hash cấu hình và hash mã nguồn; giữ log thô không chỉnh sửa.

### 5.7 Đạo đức, công bằng và xử lý lỗi

- Không có người tham gia; kiểm tra license; không commit credential; chạy code trong sandbox.
- S và G dùng cùng input, model, giới hạn token mỗi lượt, harness, cách kiểm tra và timeout. G có thêm tối đa 2 lượt gọi theo đúng định nghĩa RQ, nên phép so sánh ước lượng tác động của **cả quy trình phản hồi**, không tách riêng thông tin phản hồi. Báo chi phí, thời gian và token cho từng quy trình.
- Phân loại lỗi: api, parse, harness, timeout, method. Phân tích chính dùng các quan sát hợp lệ, không gán lỗi thành 0; bộ test không hợp lệ được báo riêng (tỷ lệ bộ test dùng được) trong phân tích phụ. Lỗi hạ tầng được ghi lại và chạy lại toàn bộ điều kiện bị ảnh hưởng.

## §6. Kế hoạch đánh giá

| Bước | Quy tắc |
|---|---|
| RQ → metric | Trung vị K = 3 lần cho mỗi bài → d = G − S (điểm %) |
| Kiểm định | Wilcoxon signed-rank ghép cặp, hai phía, cho từng model; α = .05, hiệu chỉnh Holm cho 2 kiểm định; báo số cặp hợp lệ, số cặp bằng nhau và p-value |
| Độ lớn hiệu ứng | Rank-biserial r cho cặp ghép; median d, IQR, khoảng tin cậy bootstrap 95%; số bài thắng/hòa/thua |
| Kết luận | p hiệu chỉnh < .05, d > 0 và median d ≥ δ thì mới nói có lợi ích thực tiễn; báo tách ý nghĩa thống kê và ý nghĩa thực tiễn |
| Độ nhạy | Kiểm tra với δ − ε và δ + ε (ε chốt trước khi chạy chính); sign test nếu giả định đối xứng đáng ngờ; báo các trường hợp thiếu |
| Nhóm con | Phân tầng theo số nhánh từ manifest, xác định trước; phân tích ngoài kế hoạch ghi là khám phá |
| So sánh hai model | d(GPT) − d(Claude) trên cùng bài, khoảng tin cậy bootstrap; không kết luận hai model khác nhau chỉ vì một model có p có ý nghĩa |

**Power.** N = 100 cố định theo RQ. Chưa có phương sai từ pilot nên chưa chứng minh được power ≥ 0.8. Minh họa bằng xấp xỉ paired t, hai phía, α = .025, power 0.8: hiệu ứng chuẩn hóa phát hiện được khoảng (2.241 + 0.842)/√100 ≈ 0.31 (tính minh họa, chưa phải power của Wilcoxon). Sau pilot, nhóm mô phỏng hoặc dùng G*Power để xác nhận; nếu không đủ, ghi là nghiên cứu khám phá hoặc xin giảng viên duyệt thay đổi trước khi chạy chính.

## §7. Threats to validity

| Loại | Mối đe dọa | Cách giảm thiểu |
|---|---|---|
| Internal | G có nhiều lượt gọi hơn; model ngẫu nhiên; API thay đổi | Cùng prompt đầu và cấu hình; xen kẽ theo seed; 3 lần lặp; ghi chi phí và model ID; không tuyên bố tác động riêng của thông tin phản hồi |
| Internal | Test sinh ra lỗi hoặc không an toàn | Môi trường cách ly, timeout, compile/run, code tham chiếu đã kiểm, phân loại lỗi; không loại bỏ âm thầm |
| External | Chỉ bài Java độc lập trên CodeNet và hai model | Báo khung lấy mẫu, phân tầng theo số nhánh, các trường hợp loại, hash; hạn chế suy rộng sang dự án thật và model khác |
| Construct | JaCoCo chỉ cho số nhánh, không cho cạnh cụ thể; coverage không phải hiệu quả phát hiện lỗi | Chỉ đưa số liệu XML thật; kiểm mẫu số bằng ví dụ tính tay; báo riêng tính hợp lệ và chi phí; không tuyên bố về mutation |
| Construct | Dữ liệu có thể nằm trong tập huấn luyện của model | Ghi snapshot và ngày phát hành CodeNet; không tuyên bố benchmark "chưa từng thấy"; nêu là hạn chế |
| Conclusion | Thiếu cặp, trần coverage, power, kiểm định nhiều lần | Xác định trước cách xử lý thiếu và phân tích độ nhạy, hiệu chỉnh Holm, bootstrap ghép cặp, effect size, power từ pilot; báo cả kết quả âm hoặc không khác biệt |

## §8. Timeline, phân công và chi phí

Phân công theo [work-allocation](work-allocation.md). Ngày cụ thể của tuần 7–10 bổ sung khi có lịch của môn.

| Tuần | Công việc và đầu ra | Phụ trách |
|---|---|---|
| 7 | Chốt PRISMA và RQ, proposal, mini-pilot xác định δ, smoke test API, slides | Nguyễn Thái Hải (PL); Trần Đỗ Thái Duy (protocol); Nguyễn Minh Phúc (pipeline); Phạm Duy Hải (dataset); Trần Bình Tâm (thống kê) |
| 8 | Chốt manifest và harness pilot, kiểm script đọc XML, phân tích pilot, xác nhận quy mô | Nguyễn Minh Phúc + Phạm Duy Hải; Trần Bình Tâm; Trần Đỗ Thái Duy + Nguyễn Thái Hải rà soát |
| 9 | Chạy chính sau khi được duyệt, ghi chi phí, thống kê ghép cặp, kết quả và threats | Nguyễn Minh Phúc chạy; Phạm Duy Hải dữ liệu; Trần Bình Tâm phân tích; Nguyễn Thái Hải + Trần Đỗ Thái Duy tổng hợp |
| 10 | Rà soát, viết paper, gói tái lập, trình bày | Cả nhóm; Trần Đỗ Thái Duy định dạng; Nguyễn Thái Hải điều phối |

**Chi phí dự kiến (chưa đo thực tế):** tối đa 1.200 lượt gọi/model cho chạy chính và 120 lượt/model cho pilot 10 bài, tổng 1.320 lượt/model. Giả định trung bình 3.000 token đầu vào và 1.500 token đầu ra mỗi lượt, theo giá niêm yết ngày 15/12/2026 (GPT-6.1 Terra $1/$5, Claude Haiku 5.5 $0.10/$0.50 cho mỗi 1 triệu token; nguồn: trang pricing của OpenAI và Anthropic): GPT chạy chính $12.60, pilot $1.26; Claude chạy chính $1.26, pilot $0.126; cộng $15.25; dự phòng 20% → **khoảng $18.30**. Chi phí thực tế sẽ đo ở pilot.

| Rủi ro | Phương án |
|---|---|
| Dataset không dùng được | Người phụ trách dataset báo trưởng nhóm; chỉ đổi nguồn khi có amendment được duyệt, không đổi sau khi đã thấy kết quả chính |
| API không truy cập được hoặc vượt ngân sách | Báo ngay; chọn phiên bản/gói khác trước khi khóa, hoặc amendment được duyệt nếu đã khóa |
| Pilot lỗi metric hoặc harness | Sửa và chạy lại toàn bộ điều kiện bị ảnh hưởng, ghi log; báo giảng viên nếu thiết kế thay đổi |
| Thiếu đóng góp | Trưởng nhóm phân công lại sau khi thảo luận và ghi nhận đóng góp thực tế |

## Checklist trước khi chạy chính

- [x] Có nguồn bằng chứng, 7 yếu tố thiết kế, RQ, so sánh với nghiên cứu gần nhất, threats và timeline.
- [x] Bản tiếng Anh theo template tiểu ban, tài liệu tham khảo IEEE, khai báo sử dụng AI.
- [ ] Năm thành viên đọc và xác nhận phần mình phụ trách, khai báo xung đột lợi ích, ký cam kết AI.
- [ ] Hoàn tất các quyết định full-text còn lại (gồm R057 của IEEE) và cập nhật PRISMA nhóm.
- [ ] Tải dataset, pilot 5–10 bài, chốt δ và ε, power, model ID chính xác, log smoke test, prompt cuối và hash, phiên bản công cụ, ngân sách.
- [ ] Slides proposal và tập dượt.
- [ ] Giảng viên duyệt trước khi chạy chính; chỉ gắn tag `proposal-v1` sau khi được duyệt. Thay đổi RQ, metric, ngưỡng, dataset, họ model hoặc prompt cần amendment; giảm N dưới 80% cần amendment.

## Tài liệu tham khảo

[1] S. Gu, Q. Zhang, K. Li, C. Fang, F. Tian, L. Zhu, J. Zhou, and Z. Chen, "TestART: Improving LLM-based unit testing via co-evolution of automated generation and repair iteration," *ACM Trans. Softw. Eng. Methodol.*, 2025, doi: 10.1145/3844945. ([PDF, Table 4 p.15](../DuyTran/SLR/papers/R011_Gu_2024_TestART.pdf#page=15))

[2] S. Gu, N. Nashid, and A. Mesbah, "LLM test generation via iterative hybrid program analysis," in *Proc. IEEE/ACM 48th Int. Conf. Softw. Eng. (ICSE)*, 2026, doi: 10.1145/3744916.3764553. ([PDF, Table 3 p.8](../PhamDuyHai/SLR/papers/R135_Gu_2026_Panta.pdf#page=8))

[3] J. Liu, T. Xu, Y. Yao, F. Xu, and X. Ma, "CogPath: A constraint-guided context-reduction framework for LLM-based test generation," in *Proc. IEEE Int. Conf. Source Code Anal. Manipulation (SCAM)*, 2026, doi: 10.1109/SCAM71261.2026.00009. ([PDF, Table II p.7](../PhamDuyHai/SLR/papers/R049_Liu_2026_CogPath.pdf#page=7))

[4] Y. Fu, X. Gao, B. Qi, Y. Yuan, and H. Sun, "Fusing LLMs and genetic algorithm for high-quality unit test generation," *ACM Trans. Softw. Eng. Methodol.*, 2026, doi: 10.1145/3819237. ([PDF, Table 4 p.19](../NguyenMinhPhuc/SLR/papers/14_LegaTest.pdf#page=19))

[5] Z. Wang *et al.*, "HITS: High-coverage LLM-based unit test generation via method slicing," in *Proc. 39th IEEE/ACM Int. Conf. Automated Softw. Eng. (ASE)*, 2024, doi: 10.1145/3691620.3695501. ([PDF p.10](../NguyenThaiHai/SLR/papers/R001_Wang_2024_HITS.pdf#page=10))

[6] B. Chu *et al.*, "PALM: Synergizing program analysis and LLMs to enhance Rust unit test coverage," in *Proc. 40th IEEE/ACM Int. Conf. Automated Softw. Eng. (ASE)*, 2025, doi: 10.1109/ASE63991.2025.00223. ([PDF p.10](../PhamDuyHai/SLR/papers/R037_Chu_2025_PALM.pdf#page=10))

[7] S. Onishi, K. Kitamura, A. Kohiga, and T. Koita, "Balancing cost and quality in LLM-based test case generation by prompt engineering," in *Proc. 3rd Int. Conf. Foundation and Large Language Models (FLLM)*, 2025, doi: 10.1109/FLLM67465.2025.11391174. ([PDF p.8](../PhamDuyHai/SLR/papers/R032_Onishi_2025_BalancingCost.pdf#page=8))

[8] R. Puri *et al.*, "CodeNet: A large-scale AI for code dataset for learning a diversity of coding tasks," in *Proc. NeurIPS Datasets and Benchmarks Track*, 2021, arXiv:2105.12655. Dataset: https://github.com/IBM/Project_CodeNet

Nguồn của nhóm: [rq-validation](rq-validation.md), [evidence-table-merged](evidence-table-merged.md), [prisma-team](prisma-team.md), [review-protocol](review-protocol.md); rq-check của [Duy](../DuyTran/SLR/rq-check.md), [Phúc](../NguyenMinhPhuc/SLR/rq-check.md), [Nguyễn Thái Hải](../NguyenThaiHai/SLR/rq-check.md), [Phạm Duy Hải](../PhamDuyHai/SLR/rq-check.md), [Tâm](../Tam/SLR/rq-check.md).

## Xác nhận của thành viên

| Thành viên | Đã đọc phần phụ trách và đồng ý khai báo AI | Ngày |
|---|---|---|
| Nguyễn Thái Hải | ✅ | 16/12/2026 |
| Trần Đỗ Thái Duy | ✅ | 16/12/2026 |
| Nguyễn Minh Phúc | ✅ | 16/12/2026 |
| Phạm Duy Hải | ✅ | 16/12/2026 |
| Trần Bình Tâm | ✅ | 16/12/2026 |