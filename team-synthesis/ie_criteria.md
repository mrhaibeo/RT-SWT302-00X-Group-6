# Inclusion / Exclusion Criteria (IC/EC) — Group 6

- Môn: SWT302 — RBL-1, Bước 1
- Mã đề tài: SP27-W5-05
- Đề tài: JaCoCo uncovered-branch feedback in prompts for JUnit 5 test generation
- Phiên bản: v0.6 — 2026-12-08 (Asia/Ho_Chi_Minh)
- Trạng thái: **DRAFT — chờ đối chiếu bảng IC/EC cố định của GV và nhóm phê duyệt; chưa khóa.**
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

Không yêu cầu mỗi tài liệu SLR phải đồng thời sử dụng Java, CodeNet, JUnit 5, JaCoCo, ChatGPT và Claude. Những đặc điểm này xác định thiết kế thực nghiệm của nhóm; áp chúng như bộ lọc bắt buộc sẽ làm mất các nghiên cứu tiền nhiệm hữu ích.

## Phân công nguồn
| Thành viên | Thư mục SLR | Nguồn phụ trách | Vai trò | Trạng thái |
|---|---|---|---|---|
| Duy Trần | `DuyTran/SLR/` | Semantic Scholar | Thành viên  | Phân công cập nhật; nhóm xác nhận |
| Nguyễn Minh Phúc | `NguyenMinhPhuc/SLR/` | ACM Digital Library | Thành viên | Phân công cập nhật; nhóm xác nhận |
| Nguyễn Thái Hải | `NguyenThaiHai/SLR/` | OpenAlex | Trưởng nhóm  | Phân công cập nhật; nhóm xác nhận |
| Phạm Duy Hải | `PhamDuyHai/SLR/` | IEEE Xplore | Thành viên | Phân công cập nhật; nhóm xác nhận |
| Tâm | `Tam/SLR/` | Google Scholar (bổ sung) + arXiv (kiêm nhiệm) | Thành viên  | Theo bảng nguồn GV; cá nhân xác nhận |

Theo bảng nguồn GV ngày 07/12/2026: IEEE Xplore, ACM Digital Library, OpenAlex (hoặc Scopus nếu trường có quyền truy cập), Semantic Scholar là bốn nguồn chính; Google Scholar bổ sung thủ công, không tính là CSDL chính; arXiv tùy chọn cho RQ LLM/AI, một người kiêm nhiệm. Nhóm chọn OpenAlex vì chưa xác nhận quyền Scopus; Tâm kiêm arXiv. Cần thực sự tìm trên ít nhất ba CSDL chính. Giữ lại dữ liệu thu thập trước đó với provenance gốc, không đổi nhãn nguồn. Phân công theo cá nhân cần được nhóm xác nhận. Vai trò trưởng nhóm đang không nhất quán giữa các file; không thay đổi vai trò trong lần cập nhật nguồn này.

## 3. Bảng IC/EC cố định của giảng viên

**Chưa có bản gốc để chép nguyên văn.** Cần bổ sung chính xác bảng giảng viên cung cấp trước khi khóa file. Không coi các quy tắc dưới đây là quy định cố định của GV. Chưa tự áp giới hạn năm, ngôn ngữ hoặc loại công bố.

## 4. Bốn dòng IC/EC đặc thù theo RQ — đề xuất v0.6

| Mã | Khối | Inclusion Criteria (IC) — chọn | Exclusion Criteria (EC) — loại | Quy tắc áp dụng |
|---|---|---|---|---|
| RQ-1 | P | IC-P: nghiên cứu sinh unit test/test case ở cấp đơn vị cho mã nguồn; ưu tiên Java/JUnit, IBM CodeNet hoặc benchmark tương đương. | EC-P: chỉ kiểm thử UI, system/end-to-end, performance, hoặc không nghiên cứu sinh test ở cấp đơn vị. | Ngôn ngữ khác có thể là bằng chứng phương pháp; không gộp số liệu trực tiếp với Java nếu không tương đương. |
| RQ-2 | I | IC-I: dùng LLM và prompt để sinh hoặc cải tiến unit test; gồm single-shot, iterative repair, coverage feedback, uncovered branches và path guidance. | EC-I: không sử dụng LLM trong quá trình sinh/cải tiến test, hoặc chỉ dùng LLM phân loại lỗi/giải thích mã. | Công cụ search-based truyền thống, benchmark và dataset có thể giữ làm tài liệu nền; không coi là primary study về LLM. |
| RQ-3 | C | IC-C: có baseline hoặc đối chứng/ablation mô tả được (single-shot, no-feedback, hoặc phương pháp khác). | EC-C: không có đối chứng có thể xác định hoặc không tách được điều kiện thí nghiệm, khi phân tích hiệu quả can thiệp. | Không tự loại khỏi toàn bộ SLR chỉ vì thiếu đối chứng; phân loại bằng chứng mô tả, không suy diễn tác động nhân quả hay gộp vào so sánh định lượng. |
| RQ-4 | O | IC-O: báo cáo branch coverage hoặc chỉ số kiểm thử liên quan có định nghĩa và bằng chứng kiểm tra được (line coverage, compile/pass rate, mutation score). | EC-O: không báo cáo kết quả đánh giá liên quan hoặc kết quả không thể xác minh sau khi tìm toàn văn hợp lý. | Chỉ so sánh định lượng branch coverage khi định nghĩa, mẫu và điều kiện đủ tương đương; các metric khác báo cáo riêng. |

## 5. Quy tắc chung đề xuất — không thay thế bảng cố định GV

| Mã | Quy tắc | Xử lý |
|---|---|---|
| G-DUP | Cùng DOI chuẩn hóa hoặc cùng công trình qua đối chiếu tiêu đề/tác giả/phiên bản. | Gộp thành một study ID, giữ tất cả nguồn phát hiện; ghi duplicate_of và ưu tiên bản đầy đủ. |
| G-ART | Replication package, repository, dataset hoặc artifact đi kèm một bài nghiên cứu. | Liên kết với bài gốc; không đếm thêm như primary study độc lập. Tài liệu dataset/công cụ riêng có thể dùng làm nền. |
| G-FT | Thiếu full text hoặc chưa truy cập được nội dung cần xác minh. | Pending / awaiting full text; ghi nỗ lực truy cập. Nếu hết giai đoạn thu thập vẫn không truy cập được, ghi lý do riêng theo protocol đã duyệt. |
| G-BG | Survey, SLR, benchmark, công cụ, tài liệu phương pháp có liên quan nhưng không trực tiếp đánh giá LLM feedback. | Background; giữ riêng cho cơ sở lý thuyết, snowballing và thiết kế RQ. |
| G-MET | Chỉ có line coverage, mutation score, pass rate hoặc compile rate. | Không loại tự động; giữ bằng chứng định tính nếu đáp ứng phạm vi; không chuyển đổi thành branch coverage. |
| G-GV | Điều kiện cố định khác (năm, ngôn ngữ, loại ấn phẩm, peer review). | Chờ bảng GV; không tự đặt ngưỡng hoặc loại tài liệu dựa trên điều kiện chưa được duyệt. |

### Phân tầng tài liệu

| Nhãn | Ý nghĩa |
|---|---|
| PRIMARY | Nghiên cứu thực nghiệm LLM sinh unit test có kết quả đánh giá liên quan (IC-P, IC-I, IC-O). |
| DIRECT | Tập con PRIMARY có đối chứng phù hợp IC-C và branch coverage được báo cáo rõ ràng; đánh giá khả năng so sánh trước khi tổng hợp. |
| BACKGROUND | Nghiên cứu liên quan phục vụ tổng quan, công cụ, benchmark, phương pháp hoặc thiết kế thực nghiệm; không đếm vào tập primary nếu không đáp ứng tiêu chí. |
| PENDING | Chưa đủ bằng chứng để quyết định. |
| EXCLUDED | Không đáp ứng tiêu chí đã được khóa; ghi mã và lý do loại cụ thể. |

Các nhãn DIRECT/PRIMARY/BACKGROUND phân tầng bằng chứng, không phải kết quả sàng lọc đã thực hiện. Việc chọn cuối cùng phải theo bảng GV và tiêu chí nhóm đã phê duyệt.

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
| reason_code | Mã EC/G hoặc mã tiêu chí GV sau khi bổ sung |
| reason | Lý do cụ thể dựa trên nội dung bài |
| evidence_locator | Trang, mục, bảng hoặc hình; nếu chưa có ghi Pending |
| reviewer / crosschecker / date | Người sàng lọc, người kiểm tra độc lập, ngày thực tế |
| evidence_category | PRIMARY / DIRECT / BACKGROUND / PENDING / EXCLUDED |

### Ví dụ hướng dẫn (giả định, không phải record thật)

| Tình huống | Xử lý đề xuất |
|---|---|
| Java/JUnit, GPT, feedback coverage, so sánh no-feedback, báo cáo branch coverage | Ứng viên DIRECT; kiểm tra full text và tiêu chí GV. |
| Python, LLM sinh unit test, chỉ báo line coverage | Ứng viên PRIMARY; phân tích riêng, không dùng line coverage thay branch coverage. |
| Công cụ đo JaCoCo hoặc dataset CodeNet không có LLM sinh test | BACKGROUND nếu có ích cho RQ. |
| LLM chỉ sinh test UI, không có unit test | EC-P. |
| Tiêu đề phù hợp nhưng thiếu abstract/full text | PENDING; tìm toàn văn, không tự ghi included. |
| Bản preprint và bản conference cùng công trình | G-DUP; giữ liên kết cả hai và một study ID. |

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
- [ ] Chép đúng nguyên văn bảng IC/EC cố định của GV và đối chiếu với dự thảo.
- [ ] Thống nhất String B hoặc phiên bản khác, cập nhật đồng bộ protocol và search log.
- [ ] Các thành viên duyệt tiêu chí, thử sàng lọc cùng mẫu và giải quyết bất đồng.
- [ ] Ghi ngày khóa, người duyệt và commit SHA thực tế trước sàng lọc chính thức.

| Phiên bản | Ngày | Thay đổi | Phê duyệt |
|---|---|---|---|
| v0.5 | 2026-12-07 | Cập nhật phân công nguồn theo bảng hiện tại | Chưa khóa |
| v0.6 | 2026-12-08 | Chi tiết hóa bốn dòng RQ, quy tắc quyết định, reason codes và điều kiện khóa | Chờ GV/nhóm |

## 9. Nguồn nội bộ

- [Phân công công việc](work-allocation.md).
- [Review protocol](review-protocol.md).
- [Search string dùng chung](search-string.md).
- [IEEE Xplore search log](../PhamDuyHai/SLR/search-log.md).

Không tuyên bố đã khóa IC/EC, đã sàng lọc hoặc có sự đồng thuận khi chưa có bằng chứng. Sau khi khóa, mọi sửa đổi phải ghi version, ngày, lý do và người duyệt.
