# Final Inclusion and Exclusion Criteria (IC/EC) — SP27-W5-05

**Trạng thái:** Bản tổng hợp đề xuất để nhóm và PL xác nhận. Không hồi tố thay đổi tiêu chí đã khóa; nếu có sửa đổi, ghi phiên bản, ngày, lý do và quyết định của nhóm vào `search-log.md`, sau đó đánh giá lại nhất quán các bản ghi bị ảnh hưởng.

## 1. Research Question (RQ)

**EN:** On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

**VI:** Trên 100 bài toán Java thuộc IBM CodeNet, khi ChatGPT và Claude sinh test JUnit 5, prompt có phản hồi nhánh chưa phủ từ JaCoCo có branch coverage cao hơn prompt một lần không có phản hồi không?

| PICO | Nội dung RQ |
|---|---|
| P — Population | Sinh unit test JUnit 5 cho 100 bài toán Java từ IBM CodeNet. |
| I — Intervention | ChatGPT và Claude với prompt được bổ sung phản hồi về nhánh chưa phủ từ JaCoCo. |
| C — Comparison | Single-shot prompt không có feedback. |
| O — Outcome | Branch coverage của unit test, đo bằng JaCoCo. |

## 2. IC/EC cố định của môn (không sửa)

| Mã | Ý nghĩa |
|---|---|
| IC-L | Paper viết bằng tiếng Anh |
| IC-T | Đăng trên conference hoặc journal (không phải blog, thesis, preprint chưa đăng) |
| IC-E | Có ít nhất 1 con số kết quả trong Table hoặc Figure |
| EC-D | Trùng với paper đã có |
| EC-A | Không tải được full-text sau khi đã thử đủ các cách ở Bước 5 (ghi các cách đã thử vào `search-log.md`) |
| EC-S | Dưới 4 trang (abstract, poster) |
| EC-N | Không có thực nghiệm (vision paper, tutorial) |

**Hướng dẫn áp dụng:** Journal Early Access đã qua phản biện và có bằng chứng xuất bản chính thức có thể đạt IC-T; DOI hoặc bản arXiv đơn thuần không đủ chứng minh IC-T. Bài đúng 4 trang không dính EC-S. IC-E không bắt buộc số liệu là branch coverage, nhưng số liệu phải là kết quả thực nghiệm trong bảng hoặc hình, không chỉ là số lượng mẫu hay thông số cấu hình.

## 3. IC/EC theo RQ (FINAL)

| Mã | Nội dung | Cơ sở |
|---|---|---|
| IC-Y | Xuất bản từ năm 2020 trở đi. Chọn mốc này vì GPT-3 ra đời năm 2020, là cột mốc phù hợp cho phạm vi LLM hiện đại. | Mốc công nghệ của I |
| IC-P | Nghiên cứu tự động sinh unit test/test case ở mức đơn vị từ mã nguồn chương trình (hàm, method, class hoặc chương trình nhỏ), bao gồm sinh test mới, test prefix, assertion hoặc cải thiện test vừa sinh trong cùng quy trình. Ưu tiên Java/JUnit và IBM CodeNet hoặc bộ dữ liệu Java khác; chấp nhận ngôn ngữ khác nếu vẫn đáp ứng task sinh unit test từ mã nguồn. | PICO.P |
| IC-I | Sử dụng LLM (ChatGPT/GPT, Claude, Gemini, Llama, DeepSeek, CodeLlama, StarCoder hoặc tương đương, kể cả LLM fine-tuned) làm thành phần chính trực tiếp sinh hoặc cải thiện test vừa sinh, test prefix hoặc assertion. Chấp nhận single-shot, iterative prompting, coverage-guided feedback, feedback lỗi biên dịch/kết quả chạy và các phương pháp LLM tương đương. Không bắt buộc sử dụng đồng thời ChatGPT và Claude, JaCoCo hay JUnit 5. | PICO.I; giữ baseline để phục vụ C |
| EC-O | Task nằm ngoài phạm vi sinh unit test từ mã nguồn; cụ thể theo nhóm EC-O dưới đây. | Ranh giới PICO.P |

### Các nhóm EC-O

1. Fuzzing hoặc chỉ sinh input cho symbolic/concolic execution mà không có nghiên cứu sinh mã unit test phù hợp.
2. Debugging, bug detection/localization, automated program repair: mục tiêu là tìm hoặc sửa lỗi mã nguồn thay vì sinh unit test.
3. Test maintenance, test update, test evolution: chỉ sửa/cập nhật test cũ có sẵn khi mã nguồn thay đổi, không nghiên cứu sinh test mới.
4. Integration testing, system testing, GUI testing, end-to-end testing, web/mobile UI testing hoặc kiểm thử hội thoại mà không nghiên cứu sinh unit test.
5. Sinh mã nguồn chức năng, code completion, type inference và các task sinh mã không phải test.

Nếu nghiên cứu kết hợp nhiều task nhưng có thành phần sinh unit test độc lập đáp ứng IC-P và IC-I, không loại chỉ vì có thêm task ngoài phạm vi; kiểm tra bằng chứng thực nghiệm của thành phần liên quan.

## 4. Ranh giới thống nhất khi screening

| Trường hợp | Quyết định theo tiêu chí tương ứng |
|---|---|
| Sinh test Java/JUnit với ChatGPT hoặc Claude | Đạt IC-P và IC-I nếu LLM trực tiếp sinh test |
| Sinh unit test Python/JS/C/Rust với LLM | Đạt IC-P và IC-I nếu task và vai trò LLM phù hợp; bằng chứng hỗ trợ, không phải kết quả trực tiếp trên Java |
| Sử dụng dataset khác IBM CodeNet hoặc JUnit phiên bản khác | Không loại vì dataset/framework khác |
| LLM chỉ sinh assertion hoặc test prefix | Đạt IC-P; kiểm tra IC-I và các tiêu chí khác |
| LLM sinh test rồi sửa lỗi biên dịch, runtime hoặc bổ sung test để tăng coverage trong cùng quy trình | Đạt IC-P; đạt IC-I nếu LLM là thành phần chính |
| Single-shot prompting không feedback | Có thể đạt IC-I; hữu ích làm baseline |
| Công cụ truyền thống sinh test, LLM chỉ hỗ trợ không trực tiếp sinh test | Trượt IC-I; nếu vai trò chưa rõ: IC-I? |
| Fuzzing có LLM và đo branch coverage nhưng không sinh mã unit test | EC-O |
| Chỉ sửa test cũ khi source code thay đổi | EC-O |
| Chỉ có line coverage hoặc pass rate trong Table/Figure | Đạt IC-E; không thay thế branch coverage |
| Chỉ đăng preprint, xác minh chưa xuất bản conference/journal | Trượt IC-T |
| Chưa rõ nơi xuất bản hoặc chưa rõ ngôn ngữ/task/mô hình | UNSURE theo mã chưa xác minh, nếu chưa có tiêu chí trượt rõ |

Các quyết định trong bảng chỉ đánh giá tiêu chí nêu tại từng dòng; không đồng nghĩa với INCLUDE cuối cùng.

## 5. Quy trình screening

### Deduplication

EC-D xử lý trước vòng 1. Giữ một bản ghi đại diện cho cùng một công trình (ưu tiên bản xuất bản chính thức), lưu liên kết với bản trùng; không tính lại EC-D vào số loại của vòng 1 hoặc 2.

### Vòng 1 — Title + Abstract + Metadata

Thứ tự: **IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I**.

- Ghi `v1_decision`, `v1_reason` trong hồ sơ screening; lưu quyết định của cả bài qua vòng và bài bị loại để đối chiếu PRISMA.
- Xét EC-O trước IC-P để ghi đúng mã đối với các task ngoài phạm vi đã xác minh.
- Không loại theo IC-E, EC-S, EC-N khi chưa đọc full-text.
- INCLUDE và UNSURE chuyển sang vòng 2; EXCLUDE dừng screening.

### Vòng 2 — Full-text

Thứ tự: **IC-Y → IC-L → IC-T → EC-O → IC-P → IC-I → IC-E → EC-S → EC-N**.

- Xét lại toàn bộ tiêu chí vòng 1 và kiểm tra các tiêu chí còn lại trên full-text.
- Chỉ dùng EC-A nếu đã thử đủ cách lấy full-text ở Bước 5 và ghi nhật ký; không suy đoán tiêu chí chưa đọc được.
- Ghi `v2_decision`, `v2_reason`, dẫn chứng (trang/mục/bảng/hình) và `near_rq` nếu INCLUDE.
- Hồ sơ screening vòng 2 giữ cả quyết định loại và chưa rõ; `03_final_included.csv` chỉ chứa các bài INCLUDE cuối cùng.
- UNSURE phải bổ sung bằng chứng và trao đổi với PL trước khi chốt; không tự chuyển thành EXCLUDE.

## 6. Quy tắc ghi quyết định

| Quyết định | Điều kiện | Reason |
|---|---|---|
| INCLUDE | Vòng 1: đạt các tiêu chí áp dụng ở vòng này. Vòng 2: đạt tất cả IC, không dính EC nào và đã xác minh full-text. | Để trống |
| EXCLUDE | Có bằng chứng rõ ràng trượt một IC hoặc dính một EC. | Đúng một mã chính: mã trượt đầu tiên đã xác minh theo thứ tự quy định. |
| UNSURE | Chưa đủ thông tin và chưa xác minh được tiêu chí nào trượt. | Mã chưa rõ kèm dấu hỏi, ví dụ IC-I?; lý do chi tiết trong notes. |

Lý do phụ ghi trong notes, không cộng lại vào PRISMA. Tổng số theo mã loại chính phải bằng tổng số EXCLUDE tương ứng của từng vòng.

## 7. Đánh giá mức độ sát RQ — `near_rq`

Chỉ điền cho bài INCLUDE vòng 2. Ghi các yếu tố đã được xác minh, ví dụ `P I O`. Không dùng `near_rq` như tiêu chí loại bổ sung.

| Ký hiệu | Điều kiện ghi nhận |
|---|---|
| P | Có thực nghiệm sinh unit test trên Java; ghi rõ dataset và framework trong notes. |
| I | LLM sinh unit test có vòng phản hồi coverage; ghi rõ feedback có chỉ ra nhánh chưa phủ hay không. |
| C | Có so sánh với single-shot prompt không feedback; ghi rõ thiết lập baseline. |
| O | Báo cáo kết quả branch coverage của unit test được sinh. |

Các bằng chứng gần nhưng không trùng yếu tố (ngôn ngữ khác Java, feedback lỗi biên dịch/kết quả chạy không có coverage feedback, line coverage, statement coverage) ghi riêng trong notes; không đánh dấu P/I/O tương ứng chỉ dựa trên proxy.

### Phân nhóm bằng chứng (trong notes hoặc evidence table)

- **Direct:** có đủ P, I, C, O, với kết quả so sánh branch coverage trên Java. Nếu không sử dụng đúng IBM CodeNet, ChatGPT/Claude, JUnit 5 hoặc JaCoCo, ghi rõ khác biệt; không suy diễn thành kết quả trên 100 bài của nhóm.
- **Partial:** có bằng chứng trực tiếp về ít nhất một yếu tố P/I/C/O nhưng chưa đủ cả bốn.
- **Supporting:** đạt IC/EC nhưng chủ yếu cung cấp phương pháp hoặc kết quả gián tiếp, chẳng hạn sinh unit test ngôn ngữ khác và chỉ đo line coverage.

## 8. Nguyên tắc khóa tiêu chí

- Cả nhóm sử dụng cùng một phiên bản IC/EC. Không thay đổi tiêu chí dựa trên số bài được chọn hay kết quả mong muốn.
- Nếu bản trước đã khóa, bản tổng hợp này chỉ được dùng sau khi PL và nhóm thống nhất quy trình sửa đổi; ghi ngày, lý do, nội dung thay đổi vào `search-log.md` và rà soát lại tất cả bản ghi chịu ảnh hưởng (đặc biệt các bài từng bị loại vì không phải Java).
- Chỉ chốt INCLUDE khi đã xác minh tất cả tiêu chí; không đặt số lượng bài được chọn trước.
- Số liệu từ nghiên cứu khác không phải kết quả thực nghiệm của RQ. Câu trả lời cho RQ cần thực nghiệm đối chứng trên 100 bài Java IBM CodeNet theo thiết kế đã đăng ký.
