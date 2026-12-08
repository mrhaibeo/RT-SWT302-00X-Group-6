# Inclusion / Exclusion Criteria (IC/EC) — Group 6

- Môn: SWT302 — RBL-1, Bước 1
- Mã đề tài: SP27-W5-05
- Đề tài: JaCoCo uncovered-branch feedback in prompts for JUnit 5 test generation
- Phiên bản: v0.7 — 2026-12-08 (Asia/Ho_Chi_Minh)
- Trạng thái: **DRAFT — đã chép bảng IC/EC cố định của GV; bốn dòng đặc thù chờ nhóm phê duyệt; chưa khóa.**
- Phạm vi: tiêu chí thống nhất để sàng lọc tài liệu SLR, không phải điều kiện tuyển chọn 100 bài toán thực nghiệm.

## 1. Research Question (RQ)

**VI:** Trên 100 bài toán Java thuộc IBM CodeNet, khi ChatGPT và Claude sinh test JUnit 5, prompt có phản hồi nhánh chưa phủ từ JaCoCo có branch coverage cao hơn prompt một lần không có phản hồi không?

**EN:** On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

### PICOS

| Khối | Định nghĩa trong RQ |
|---|---|
| P — Population | 100 bài toán Java, lời giải tham chiếu đúng, cùng tập con IBM CodeNet/TestForge cố định. |
| I — Intervention | Prompt có phản hồi nhánh chưa phủ từ JaCoCo, tối đa 2 vòng phản hồi. |
| C — Comparison | Single-shot prompt không feedback, cùng bài toán, mô hình và điều kiện ban đầu. |
| O — Outcome | Branch coverage trên lời giải tham chiếu với test biên dịch được. |
| S — Study design | 3 lần lặp/cấu hình, Wilcoxon signed-rank theo cặp và effect size; pilot 5–10 bài. |

Phạm vi SLR chính theo IC-P là sinh unit test Java. Không bắt buộc đồng thời dùng CodeNet, JUnit 5, JaCoCo, ChatGPT và Claude trong mọi paper; các công cụ/benchmark tương đương được xem xét theo IC-I.

## 2. Phân công nguồn
| Thành viên | Thư mục SLR | Nguồn phụ trách | Vai trò | Trạng thái |
|---|---|---|---|---|
| Duy Trần | `DuyTran/SLR/` | Semantic Scholar | Thành viên  | Phân công cập nhật; nhóm xác nhận |
| Nguyễn Minh Phúc | `NguyenMinhPhuc/SLR/` | ACM Digital Library | Thành viên | Phân công cập nhật; nhóm xác nhận |
| Nguyễn Thái Hải | `NguyenThaiHai/SLR/` | OpenAlex | Trưởng nhóm  | Phân công cập nhật; nhóm xác nhận |
| Phạm Duy Hải | `PhamDuyHai/SLR/` | IEEE Xplore | Thành viên | Phân công cập nhật; nhóm xác nhận |
| Tâm | `Tam/SLR/` | Google Scholar (bổ sung) + arXiv (kiêm nhiệm) | Thành viên  | Theo bảng nguồn GV; cá nhân xác nhận |

Theo bảng nguồn GV ngày 07/12/2026: IEEE Xplore, ACM Digital Library, OpenAlex (hoặc Scopus nếu trường có quyền truy cập), Semantic Scholar là bốn nguồn chính; Google Scholar bổ sung thủ công, không tính là CSDL chính; arXiv tùy chọn cho RQ LLM/AI, một người kiêm nhiệm. Nhóm chọn OpenAlex vì chưa xác nhận quyền Scopus; Tâm kiêm arXiv. Cần thực sự tìm trên ít nhất ba CSDL chính. Giữ lại dữ liệu thu thập trước đó với provenance gốc, không đổi nhãn nguồn. Phân công theo cá nhân cần được nhóm xác nhận. Vai trò trưởng nhóm đang không nhất quán giữa các file; không thay đổi vai trò trong lần cập nhật nguồn này.

## 3. Bảng IC/EC cố định của giảng viên (không sửa)

| Mã | Ý nghĩa |
|---|---|
| IC-L | Paper viết bằng tiếng Anh |
| IC-T | Đăng trên conference hoặc journal (không phải blog, thesis, preprint chưa đăng) |
| IC-E | Có ít nhất 1 con số kết quả trong Table hoặc Figure |
| EC-D | Trùng với paper đã có |
| EC-A | Không tải được full-text sau khi đã thử đủ các cách ở bước 5 (ghi các cách đã thử vào `search-log.md`) |
| EC-S | Dưới 4 trang (abstract, poster) |
| EC-N | Không có thực nghiệm (vision paper, tutorial) |

Nguồn: ảnh bảng IC/EC cố định của giảng viên do thành viên cung cấp ngày 08/12/2026. Giữ nguyên mã và ý nghĩa; không thay thế bằng tiêu chí tự đặt.

## 4. Bốn dòng IC/EC điền theo RQ đã đăng ký — v0.7 (đề xuất chờ nhóm duyệt)

| Mã | Nội dung áp dụng cho SP27-W5-05 | Lấy từ đâu / lý do |
|---|---|---|
| IC-Y | Paper công bố từ năm 2020 trở đi (bao gồm năm 2020). | GPT-3 ra đời năm 2020, là mốc đề xuất để khảo sát các nghiên cứu LLM sinh mã và sinh test hiện đại. |
| IC-P | Nghiên cứu sinh unit test tự động từ mã nguồn Java, phương thức/lớp Java hoặc bài toán lập trình Java; dữ liệu là lời giải/mã nguồn Java, ví dụ IBM CodeNet, tập con TestForge hoặc benchmark Java tương đương. Nghiên cứu đa ngôn ngữ được xem xét nếu có đối tượng Java thuộc phạm vi này. | PICO.P: 100 bài toán Java từ IBM CodeNet, sinh JUnit 5 trên lời giải tham chiếu. |
| IC-I | Sử dụng LLM và prompt để sinh hoặc cải tiến unit test cho Java (ví dụ ChatGPT/GPT, Claude hoặc LLM tương đương); gồm single-shot/no-feedback, coverage-guided feedback, phản hồi nhánh chưa phủ từ JaCoCo hoặc công cụ đo coverage tương đương, iterative refinement dựa trên coverage. | PICO.I: ChatGPT/Claude với prompt phản hồi nhánh chưa phủ JaCoCo; giữ các nghiên cứu baseline có liên quan để đối chiếu. |
| EC-O | Loại nghiên cứu chỉ về debugging/bug fixing (sửa mã sản phẩm), code completion/code generation không nhằm sinh unit test, defect prediction, hoặc chỉ sinh test UI/system/end-to-end/performance mà không có sinh unit test Java. | Các task dễ nhầm với IC-P nhưng không trả lời RQ về sinh unit test Java bằng LLM. |

IC-Y là mốc đề xuất của nhóm theo ví dụ GV, không phải năm tối thiểu cố định do GV quy định. IC-P và IC-I bám sát PICO đã đăng ký, không bắt buộc đúng cả hai mô hình, đúng JaCoCo và đúng IBM CodeNet trong mọi nghiên cứu tiền nhiệm. Các nghiên cứu chỉ về ngôn ngữ khác, dataset hoặc công cụ không đáp ứng IC-P/IC-I được dùng làm tài liệu nền riêng nếu hữu ích, không tính là paper included trong SLR chính. Không tự coi preprint chưa đăng là included.

### Cách đánh giá kết quả và đối chứng (hướng dẫn trích xuất, không phải mã IC/EC bổ sung)

- Ghi rõ baseline/no-feedback, feedback, mô hình, benchmark, metric và số liệu tại Table/Figure.
- IC-E yêu cầu ít nhất một con số kết quả trong Table hoặc Figure. Branch coverage là chỉ số trọng tâm của RQ; line coverage, mutation score, compile/pass rate được ghi riêng, không quy đổi thành branch coverage.
- Thiếu đối chứng không phải một mã loại riêng của giảng viên. Không suy diễn tác động nhân quả; chỉ tổng hợp định lượng những so sánh có điều kiện đủ tương đương.
- Không dùng IC-C, IC-O hoặc EC-C, EC-P, EC-I làm mã tiêu chí chính thức: chúng không nằm trong bảng GV yêu cầu.

## 5. Quy tắc quyết định và phân tầng bằng chứng

- Để vào SLR chính: đáp ứng IC-L, IC-T, IC-E, IC-Y, IC-P, IC-I và không vi phạm EC-D, EC-A, EC-S, EC-N, EC-O (sau khi nhóm khóa bốn dòng đặc thù).
- Khi loại vì không đáp ứng một IC, ghi chính mã IC tương ứng cùng lý do không đạt; khi vi phạm EC, ghi mã EC. Có thể ghi nhiều lý do, chọn một lý do chính theo quy tắc đã thống nhất để đếm PRISMA một lần.
- EC-D: chuẩn hóa DOI, đối chiếu tiêu đề/tác giả/phiên bản; giữ bản công bố phù hợp và tất cả nguồn phát hiện. Artifact đi kèm không đếm như paper độc lập.
- EC-A: chỉ áp dụng sau khi đã thử đủ các cách ở bước 5 theo hướng dẫn GV và ghi các cách đã thử vào search-log.md. Chưa thử đủ hoặc chưa biết kết quả thì ghi Pending; không loại sớm.
- IC-T: preprint chưa đăng, blog, thesis không vào tập included chính. Preprint có bản conference/journal thì đối chiếu bản đã đăng; tài liệu nền giữ riêng.
- EC-S: kiểm tra độ dài bài thực tế; chưa biết số trang thì Pending, không đoán.
- IC-E/EC-N: xác minh ở full-text; không suy ra có số liệu Table/Figure chỉ từ abstract.

| Nhãn | Ý nghĩa |
|---|---|
| PRIMARY | Paper đáp ứng toàn bộ IC/EC đã khóa; là ứng viên tập included chính sau kiểm tra toàn văn. |
| DIRECT | Tập con PRIMARY có branch coverage và đối chứng phù hợp để trả lời RQ trực tiếp. |
| BACKGROUND | Tài liệu nền có liên quan nhưng không đạt phạm vi SLR chính; ghi lý do không đạt, không đếm vào included. |
| PENDING | Chưa đủ thông tin để kết luận. |
| EXCLUDED | Không đáp ứng IC hoặc vi phạm EC; ghi mã và lý do. |

Nhãn chỉ là hướng dẫn phân loại, không phải kết quả sàng lọc đã thực hiện. Các mã chính thức là 7 mã cố định và 4 mã đặc thù ở mục 3–4; không thêm mã tự đặt.

## 6. Quy trình sàng lọc thống nhất

1. **Identification:** giữ nguyên bản xuất gốc theo từng nguồn; nhập vào `01_all_records.csv` với source, seed, DOI, title và mã record duy nhất. Không sửa nhãn provenance.
2. **Deduplication:** chuẩn hóa DOI, kiểm tra tiêu đề và phiên bản; ghi rõ record trùng và study ID giữ lại.
3. **Title/abstract:** áp dụng tiêu chí đã khóa; ghi Include/Exclude/Uncertain và mã lý do; chuyển các record đủ điều kiện hoặc chưa rõ sang kiểm tra toàn văn.
4. **Full text:** đọc và đối chiếu phương pháp, dataset, mô hình, prompt, feedback, đối chứng, kết quả và locator (trang/mục/bảng/hình). Chỉ đưa nghiên cứu đủ điều kiện vào `03_final_included.csv`; không suy diễn từ abstract.
5. **Crosscheck:** người kiểm tra độc lập đánh giá; ghi quyết định, bất đồng và cách giải quyết trong `crosscheck.md`. Không tự ghi đồng thuận nếu chưa review.
6. **PRISMA và synthesis:** tổng hợp số đếm thật theo từng bước, tách background khỏi primary; không cộng trùng giữa nguồn hoặc giữa phiên bản.

### Trường tối thiểu cần lưu khi sàng lọc

| Trường | Giá trị / ý nghĩa |
|---|---|
| record_id / study_id | Mã bản ghi / công trình duy nhất |
| source / seed | Nguồn tìm thấy / bài gốc snowball nếu có |
| stage | Title-abstract / Full text |
| decision | Include / Exclude / Uncertain / Duplicate |
| reason_code | Mã IC không đạt hoặc EC vi phạm theo mục 3–4 |
| reason | Lý do cụ thể dựa trên nội dung bài |
| evidence_locator | Trang, mục, bảng hoặc hình; nếu chưa có ghi Pending |
| reviewer / crosschecker / date | Người sàng lọc, người kiểm tra độc lập, ngày thực tế |
| evidence_category | PRIMARY / DIRECT / BACKGROUND / PENDING / EXCLUDED |

### Ví dụ hướng dẫn (giả định, không phải record thật)

| Tình huống | Xử lý đề xuất |
|---|---|
| Java/JUnit, GPT, feedback coverage, so sánh no-feedback, báo cáo branch coverage | Ứng viên DIRECT; kiểm tra full text và tiêu chí GV. |
| Python-only, LLM sinh unit test, chỉ báo line coverage | Không đạt IC-P; có thể giữ BACKGROUND riêng, không đếm vào included. |
| Công cụ đo JaCoCo hoặc dataset CodeNet không có LLM sinh test | BACKGROUND nếu có ích cho RQ. |
| LLM chỉ sinh test UI, không có unit test Java | EC-O; đồng thời không đạt IC-P. |
| Tiêu đề phù hợp nhưng thiếu abstract/full text | PENDING; tìm toàn văn, không tự ghi included. |
| Bản preprint và bản conference cùng công trình | EC-D; ưu tiên bản đã đăng phù hợp IC-T, giữ liên kết cả hai và một study ID. |

## 7. Liên kết search string và kiểm soát phiên bản

- [Review protocol](review-protocol.md) và [shared search string](search-string.md) hiện vẫn lưu bộ từ khóa trước đó.
- [IEEE Xplore search log](../PhamDuyHai/SLR/search-log.md) ngày 2026-12-07 ghi String A: 37 bản ghi; String B: 129 bản ghi và đề xuất dùng chung String B. Các số là số bản ghi tìm kiếm theo nhật ký, không phải số nghiên cứu đã chọn. Không tự xác nhận các số này là kết quả sàng lọc.
- [OpenAlex search log](../NguyenThaiHai/SLR/search-log.md) còn ghi trạng thái chuẩn bị; cần đối chiếu với file xuất thực tế trước khi cập nhật nhật ký.
- String B trong IEEE log thay đổi cả tập từ khóa (bổ sung và bỏ một số thuật ngữ), không chỉ cú pháp. Cần nhóm duyệt chung một phiên bản P/I/O và cập nhật đồng bộ protocol, shared search string, nhật ký nguồn trước khi khóa. Không sửa ngược lịch sử tìm kiếm.
- Chưa coi tìm kiếm trước khi phê duyệt protocol là lần tìm kiếm chính thức sau khóa. Giữ timestamp thực và ghi rõ sơ bộ; nếu cần thì thực hiện lại sau khi duyệt.

## 8. Điều kiện khóa IC/EC

- [x] Xác định RQ/PICOS và bốn dòng IC/EC đặc thù dự thảo.
- [x] Ghi phân công nguồn theo bảng hiện tại trong repository.
- [x] Soạn quy tắc sàng lọc, reason codes, phân tầng bằng chứng.
- [x] Chép nguyên văn bảng IC/EC cố định của GV; chỉnh bốn dòng đúng mã IC-Y, IC-P, IC-I, EC-O.
- [ ] Thống nhất String B hoặc phiên bản khác, cập nhật đồng bộ protocol và search log.
- [ ] Các thành viên duyệt tiêu chí, thử sàng lọc cùng mẫu và giải quyết bất đồng.
- [ ] Ghi ngày khóa, người duyệt và commit SHA thực tế trước sàng lọc chính thức.

| Phiên bản | Ngày | Thay đổi | Phê duyệt |
|---|---|---|---|
| v0.5 | 2026-12-07 | Cập nhật phân công nguồn theo bảng hiện tại | Chưa khóa |
| v0.6 | 2026-12-08 | Chi tiết hóa bản dự thảo trước khi có bảng GV | Chưa khóa |
| v0.7 | 2026-12-08 | Chép nguyên văn 7 mã cố định, điền đúng 4 mã theo RQ; loại bỏ mã tự đặt và sửa quy tắc sàng lọc | Chờ nhóm phê duyệt |

## 9. Nguồn nội bộ

- [Phân công công việc](work-allocation.md).
- [Review protocol](review-protocol.md).
- [Search string dùng chung](search-string.md).
- [IEEE Xplore search log](../PhamDuyHai/SLR/search-log.md).

Không tuyên bố đã khóa IC/EC, đã sàng lọc hoặc có sự đồng thuận khi chưa có bằng chứng. Sau khi khóa, mọi sửa đổi phải ghi version, ngày, lý do và người duyệt.
