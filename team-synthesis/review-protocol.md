# Review protocol — Group 6 / SP27-W5-05

- Môn: SWT302 — RBL-1 (SLR)
- Phiên bản: v0.6, 08/12/2026, Asia/Ho_Chi_Minh
- Trạng thái: **DRAFT — nội dung protocol đã soạn; chưa có xác nhận khóa của cả nhóm.**
- Tài liệu áp dụng: hướng dẫn GV về review protocol, Bước 9, Bước 12, Evidence Table/Gần RQ và quy tắc sử dụng AI (ảnh cung cấp ngày 08/12/2026).
- Ngày dừng tìm dự kiến: **13/12/2026, 23:59 ICT** (đề xuất cuối tuần, chưa được nhóm/GV xác nhận; ngày dừng thực tế ghi sau khi kết thúc). Không backdate ngày khóa hoặc ngày tìm kiếm.

## 1. Research question (RQ)

**VI:** Trên 100 bài toán Java thuộc IBM CodeNet, khi ChatGPT và Claude sinh test JUnit 5, prompt có phản hồi nhánh chưa phủ từ JaCoCo có branch coverage cao hơn prompt một lần không có phản hồi không?

**EN:** On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

| Yếu tố | Giá trị trong RQ |
|---|---|
| P — Dataset | 100 bài toán Java từ tập con IBM CodeNet/TestForge; cùng lời giải tham chiếu cố định. |
| I — Can thiệp | ChatGPT/Claude sinh JUnit 5, prompt có JaCoCo uncovered-branch feedback, tối đa 2 vòng. |
| C — Đối chứng | Single-shot cùng mô hình, bài toán và prompt ban đầu, không feedback. |
| O — Thước đo | Branch coverage trên lời giải tham chiếu, test biên dịch được. |
| S — Thiết kế thực nghiệm | 3 lượt lặp mỗi cấu hình/bài toán; Wilcoxon signed-rank theo cặp, effect size; pilot 5–10 bài. |

S mô tả thiết kế thực nghiệm của đề tài, không phải yếu tố thứ năm trong cột Gần RQ (near_rq): cột này chỉ dùng P/I/C/O theo GV.

## 2. Nguồn, người phụ trách, trường tìm, khoảng năm

| Người phụ trách | Nguồn | Trường tìm dự kiến / thực tế | Nhật ký |
|---|---|---|---|
| Phạm Duy Hải | IEEE Xplore (chính) | Ưu tiên Title/Abstract/Keywords; thực tế String A/B chạy All Metadata, chưa lọc năm/loại | [search-log](../PhamDuyHai/SLR/search-log.md) |
| Nguyễn Minh Phúc | ACM Digital Library (chính) | Title/Abstract/Keywords nếu có; ghi cú pháp và collection chính xác sau khi chạy | [search-log](../NguyenMinhPhuc/SLR/search-log.md) |
| Nguyễn Thái Hải | OpenAlex (chính) | Title/Abstract/Keywords nếu nguồn hỗ trợ; trường/endpoint thực tế chưa xác nhận | [search-log](../NguyenThaiHai/SLR/search-log.md) |
| Duy Trần | Semantic Scholar (chính) | Title/Abstract/Keywords nếu có; nếu không hỗ trợ Boolean đầy đủ, ghi truy vấn con, phạm vi và hạn chế | [search-log](../DuyTran/SLR/search-log.md) |
| Tâm | Google Scholar + arXiv (bổ sung) | Tìm thủ công Title/Abstract/Keywords nếu khả dụng; ghi phạm vi kết quả, trường và phiên bản | [search-log](../Tam/SLR/search-log.md) |

- Theo bảng nguồn GV: tối thiểu 3 CSDL chính thực sự được tìm; nhóm phân công 4 CSDL chính. Google Scholar không tính là CSDL chính; arXiv bổ sung, preprint chưa đăng không được INCLUDE theo IC-T, nhưng có thể theo dõi ứng viên phản chứng.
- Khoảng năm dự kiến theo IC-Y: **2020–2026**, đến ngày dừng tìm thực tế. Nếu nguồn không lọc được năm ở bước tìm, ghi rõ trong log và áp dụng IC-Y ở bước lọc. Không tuyên bố bộ lọc đã chạy khi chưa có bằng chứng.
- Mỗi người dùng chung các khối P/I/O và đồng nghĩa sau khi chốt. Chỉ điều chỉnh cú pháp/trường theo nguồn; nếu phải tách truy vấn, ghi từng truy vấn, cách hợp nhất và phần từ khóa có thể bị thiếu. Không tuyên bố các truy vấn rút gọn tương đương Boolean đầy đủ nếu chưa chứng minh.
- Lưu ngày/giờ, nguồn, trường tìm, collection, bộ lọc, truy vấn nguyên văn, số hit, số export, file export, lý do thay đổi. Giữ nguyên Source và Abstract Source khác nhau nếu có; không đổi nguồn phát hiện thành nguồn cung cấp abstract.

## 3. Search string gốc và lịch sử điều chỉnh

### String A — gốc trên thẻ RQ (theo nhật ký IEEE ngày 07/12/2026)

```text
("unit test generation" OR "JUnit" OR "test case generation" OR "IBM CodeNet") AND ("large language model" OR LLM OR ChatGPT OR Claude OR "prompt strategy" OR "coverage feedback") AND ("branch coverage" OR "line coverage" OR JaCoCo)
```

### String B — bản điều chỉnh tại IEEE, đề xuất cả nhóm dùng

```text
("unit test generation" OR "unit test" OR "unit testing" OR "test generation" OR "test case generation" OR "JUnit") AND ("large language model" OR "large language models" OR LLM OR LLMs OR ChatGPT OR GPT-4 OR Claude OR "coverage feedback") AND ("branch coverage" OR "line coverage" OR "code coverage" OR "test coverage" OR JaCoCo)
```

| Khối | Từ khóa trong String B |
|---|---|
| P | unit test generation; unit test; unit testing; test generation; test case generation; JUnit |
| I | large language model; large language models; LLM; LLMs; ChatGPT; GPT-4; Claude; coverage feedback |
| O | branch coverage; line coverage; code coverage; test coverage; JaCoCo |

OR giữa đồng nghĩa, AND giữa ba khối. So với A, B bổ sung đồng nghĩa và bỏ IBM CodeNet, prompt strategy khỏi truy vấn; không diễn giải đây chỉ là đổi cú pháp. Theo [IEEE search log](../PhamDuyHai/SLR/search-log.md), A có 37 record (dưới ngưỡng khoảng 50 theo hướng dẫn Bước 2), B có 129 record; log ghi 37 record A đều nằm trong B. Đây là kết quả do thành viên ghi nhận, không phải kiểm chứng độc lập hoặc số INCLUDE.

### Bản chuẩn bị trong protocol v0.5 — lưu nguyên văn để truy vết

```text
("unit test" OR "unit testing" OR "unit test generation" OR "test case generation" OR JUnit) AND ("large language model" OR "large language models" OR LLM OR LLMs OR ChatGPT OR Claude OR GPT OR "AI-generated tests") AND ("branch coverage" OR "code coverage" OR "test coverage" OR "coverage feedback" OR "uncovered branch" OR "uncovered branches" OR JaCoCo)
```

### Đối chiếu tình trạng tìm kiếm

| Nguồn | Quan sát từ repo | Cần làm trước khi khóa |
|---|---|---|
| IEEE | Log ngày 07/12/2026: A = 37, B = 129; All Metadata, không bộ lọc năm/loại. CSV ghi B. | Xác nhận B dùng chung, giữ nguyên nhật ký gốc và kiểm tra phạm vi trường tìm. |
| OpenAlex | CSV đã có; các dòng kiểm tra ghi A, Retrieved At 2026-12-07T09:17:33.000Z; log vẫn ghi not executed. | Đối chiếu toàn bộ export, xác minh trường/endpoint và số bản ghi, cập nhật log thực tế; chạy B nếu được nhóm duyệt. |
| ACM DL / Semantic Scholar / Google Scholar / arXiv | Nhật ký hiện ghi kế hoạch, chưa xác minh chạy chính thức. | Thử cú pháp, xác nhận trường, ghi số lượng thật và export. |

Chưa đổi search-string.md hay các search-log.md trong lần soạn này. B chỉ là đề xuất thống nhất, dù thành viên IEEE gọi là bản chính thức của nguồn mình. Sau khi nhóm đồng ý, cập nhật đồng bộ shared string và ghi mọi điều chỉnh vào search-log.md với ngày, lý do, truy vấn trước/sau, kết quả trước/sau nếu có. Không sửa lặng lẽ protocol để khớp kết quả đã thấy.

## 4. IC/EC và screening

Áp dụng [ie_criteria.md v0.7](ie_criteria.md): 7 tiêu chí cố định IC-L, IC-T, IC-E, EC-D, EC-A, EC-S, EC-N; 4 tiêu chí theo RQ IC-Y, IC-P, IC-I, EC-O chờ nhóm phê duyệt. Không thêm mã loại riêng theo chất lượng paper.

1. Thu thập toàn bộ record từ CSDL và snowballing, giữ nguồn và seed; xuất `01_all_records.csv`.
2. Dedup theo DOI/tiêu đề/phiên bản; ghi quyết định EC-D, không xóa provenance.
3. Lọc Title/Abstract theo IC/EC; ghi Include/Exclude/Uncertain + mã lý do trong `02_after_screening_v1.csv`. Chưa đủ thông tin thì chuyển kiểm tra full-text.
4. Tải và đọc full-text; thử đủ cách theo Bước 5 trước khi dùng EC-A, ghi từng cách đã thử vào search-log. Kiểm tra số trang, loại công bố, thực nghiệm, số liệu Table/Figure; không suy từ abstract.
5. Ghi kết quả full-text vào `03_final_included.csv`, gồm near_rq (các yếu tố P/I/C/O giống RQ). Ghi lý do loại rõ ràng; preprint chưa đăng bị loại IC-T nhưng ứng viên phản chứng vẫn theo dõi riêng.
6. Snowball backward/forward theo protocol; ghi seed, hướng, nguồn và quyết định. Áp dụng cùng IC/EC. Chốt cả record snowballing trước khi lập Evidence Table hoàn chỉnh.

Không tự đặt số bài để đạt quota; mốc checklist của GV ở Bước 12 (>=12 paper) là điều kiện tiến độ cần kiểm tra, không phải lý do đưa paper không đủ tiêu chí vào tập INCLUDE.

## 5. Evidence Table — Bước 9 (mỗi người, ngày 4–5)

Sau khi chốt cả record snowballing, viết một lần `SLR/evidence-table.md` cho toàn bộ paper INCLUDE, mỗi paper một dòng. Không lập bảng toàn bộ rồi làm lại sau snowballing.

Trích thử 2–3 paper đầu; người kiểm tra chéo ở Bước 10 trích độc lập đúng 2–3 paper đó; đối chiếu từng ô và thống nhất cách ghi model/version, nguồn số liệu, đơn vị metric. Sau đó mới trích phần còn lại. Gần RQ chép từ near_rq, không chấm lại khi trích. Không có số liệu ghi N/A, không tự điền.

| Cột bắt buộc (theo GV) | Cần ghi | Quy tắc |
|---|---|---|
| Paper | Tên + năm + venue + DOI | Link kiểm chứng được. |
| Tool/LLM | Tên cụ thể, phiên bản nếu paper nêu (ví dụ GPT-4o) | Không ghi AI model/công cụ chung chung; không đoán version. |
| Dataset | Tên + số lượng + domain | Dataset thực nghiệm, không phải dữ liệu huấn luyện. |
| Metric | Tên cụ thể (branch coverage, line coverage, mutation score...) | Không ghi accuracy chung chung. |
| Đối chứng | Paper so kết quả với gì (test viết tay, random testing, EvoSuite...); nếu đã đọc và không có đối chứng ghi “Không so” | “Không so” khác N/A (không tìm thấy thông tin); dùng để tìm GAP-C ở RBL-2. |
| Kết quả | Con số từ Table/Figure, kèm đơn vị, điều kiện và locator | Không có ghi N/A; không tự tính/đổi metric nếu không giải thích rõ. |
| Code | GitHub URL nếu có | Có thể tìm trên Papers with Code hoặc repo chính thức, kiểm tra link và paper tương ứng. |
| Hạn chế | Trích từ Threats to Validity của paper | Không nêu thì N/A; phân biệt nhận xét nhóm với tác giả. |
| Gần RQ | P/I/C/O giống RQ, chép từ near_rq của 03_final_included.csv | >=3 yếu tố là ứng viên phản chứng; nếu crosscheck sửa thì sửa cả hai nơi, có nhật ký. |
| Tin cậy | Cao / Vừa / Thấp theo 4 câu chất lượng | Dùng ở RBL-2 để cân độ tin của gap; không dùng để loại paper. |

Mẫu header Markdown bắt buộc:

```markdown
| Paper | Tool/LLM | Dataset | Metric | Đối chứng | Kết quả | Code | Hạn chế | Gần RQ | Tin cậy |
|---|---|---|---|---|---|---|---|---|---|
```

Trong ô kết quả ghi Table/Figure, trang/mục nếu xác minh được, DOI/link. Có thể lưu ghi chú prompt/feedback chi tiết bên ngoài 10 cột mà không thay đổi mẫu GV. N/A là bình thường; không lấp ô trống bằng thông tin tự suy diễn. Nguồn gốc phải mở PDF đối chiếu từng ô.

## 6. Xử lý bất đồng khi lọc và trích xuất

| Người soạn | Người kiểm tra độc lập |
|---|---|
| Duy Trần | Nguyễn Minh Phúc |
| Nguyễn Minh Phúc | Nguyễn Thái Hải |
| Nguyễn Thái Hải | Phạm Duy Hải |
| Phạm Duy Hải | Tâm |
| Tâm | Duy Trần |

- Khi lọc: ghi quyết định độc lập (Include/Exclude/Uncertain), mã IC/EC, lý do và đoạn chứng minh trước khi thảo luận; không sao chép quyết định của nhau.
- Khi trích xuất: so từng ô, ưu tiên full-text gốc và Table/Figure; kiểm tra tên/phiên bản model, dataset/cỡ mẫu, baseline, metric/đơn vị, số liệu, hạn chế, near_rq và điểm tin cậy.
- Nếu khác nhau, mở lại paper và đối chiếu tiêu chí đã khóa; thống nhất cách hiểu, ghi quyết định ban đầu, locator, nội dung sửa, ngày, người kiểm tra trong crosscheck.md. Nếu chưa thống nhất, chuyển người thứ ba không trực tiếp tranh luận hoặc xin GV; ghi Pending cho tới khi giải quyết.
- Không tự ghi đồng thuận, kappa hoặc số mẫu crosscheck khi chưa làm. Nếu cần sửa near_rq, sửa cả Evidence Table và 03_final_included.csv; lưu lý do. Sau hiệu chỉnh dùng cùng quy tắc cho tất cả record liên quan.

## 7. Đánh giá chất lượng nghiên cứu — Bước 9

Sau khi đọc full-text, trả lời bốn câu Có/Không:

| Câu | Câu hỏi theo hướng dẫn GV |
|---|---|
| Q1 | Nêu rõ thiết kế (so cái gì với cái gì, chạy bao nhiêu lần)? |
| Q2 | Nêu rõ dataset và cỡ mẫu? |
| Q3 | Có baseline hoặc đối chứng? |
| Q4 | Metric có định nghĩa và cách đo? |

| Số câu Có | Tin cậy |
|---|---|
| 3–4 | Cao |
| 2 | Vừa |
| 0–1 | Thấp |

Ghi Có = 1, Không = 0; paper sơ sài đến mức không trả lời được thì tính Không theo quy ước môn; nếu chưa đọc full-text thì Pending, không chấm giả. Lưu dẫn chứng từng câu và tổng điểm trong ghi chú/crosscheck, chỉ ghi Cao/Vừa/Thấp ở cột Tin cậy. Chấm chất lượng nghiên cứu, không chấm cách viết.

Chất lượng không là tiêu chí loại paper vì IC/EC đã khóa; dùng để cân mức quan trọng của paper khi tổng hợp, xem gap đáng tin đến đâu và phân tích nguyên nhân khi kết quả mâu thuẫn. Hướng dẫn GV dẫn Wohlin et al. (2024), mục 4.3, tr.55–56; chưa đối chiếu độc lập sách gốc.

## 8. Tổng hợp và bản đồ bằng chứng — Bước 12

- Gộp bảng cá nhân vào `team-synthesis/evidence-table-merged.md`, một paper đã dedup một dòng; giữ link gốc và người trích/crosscheck. Đối chiếu số INCLUDE với `team-synthesis/prisma-team.md`.
- Cả nhóm đọc bảng gộp rồi viết `team-synthesis/rq-evidence-map.md` theo P/I/C/O (không dùng S trong near_rq). Mỗi yếu tố chỉ ra paper làm nền, số liệu cụ thể và còn thiếu/cần kiểm gì.
- Không gộp kết quả thành một con số chung nếu dataset hoặc metric khác nhau. Đặt kết quả cạnh nhau, giải thích khác biệt về dataset, thiết kế, metric, baseline, model. Meta-analysis chỉ hợp lý khi cùng loại thiết kế, giả thuyết, thước đo; RBL không yêu cầu meta-analysis.

| Yếu tố | Giá trị RQ | Paper làm nền (từ bảng gộp đã kiểm) | Còn thiếu / cần kiểm |
|---|---|---|---|
| P — dataset | 100 Java problems, IBM CodeNet/TestForge | Chờ trích xuất paper INCLUDE | Xác minh tập con, cỡ mẫu. |
| I — can thiệp | JaCoCo uncovered-branch feedback, ChatGPT/Claude, JUnit 5 | Chờ trích xuất | Kiểm tra feedback thực tế, công cụ, model/version. |
| C — đối chứng | Single-shot/no-feedback | Chờ trích xuất | Kiểm tra baseline và điều kiện so sánh. |
| O — thước đo | Branch coverage | Chờ trích xuất | Ghi số liệu đúng Table/Figure, nguồn ngưỡng dự kiến Case 1/2/3 theo yêu cầu RBL-2 (chưa xác định). |

Mẫu trên là kế hoạch, không phải kết quả nghiên cứu đã hoàn tất. Ô trống có nghĩa paper khác RQ ở yếu tố đó; cột ít nền ghi “cần kiểm” hoặc “chưa có”. Bản đồ trả lời RQ đứng trên nền paper nào, không phải danh sách đề tài mới.

### Gần RQ và ứng viên phản chứng

- Ghi near_rq khi đọc full-text, trước khi lập Evidence Table; chép các yếu tố P/I/C/O thực sự giống RQ, không tự gán nếu chưa có bằng chứng.
- Mỗi paper có >=3 yếu tố giống RQ là ứng viên phản chứng; liệt kê cuối rq-evidence-map.md, bao gồm preprint bị loại IC-T, ghi người tìm và nguồn.
- Theo quy ước môn: 4/4 là replication, 3/4 là extension, chưa tìm thấy paper >=3/4 thì là ứng viên new (kết luận sơ bộ trong phạm vi tìm kiếm, không chứng minh tuyệt đối tính mới). Nếu thấy khoảng trống hoặc paper 3/4, kiểm tra RBL-2 trước khi kết luận và báo GV nếu cần; không tự đổi hướng.
- Mỗi người kiểm phản chứng cho ứng viên từ nguồn mình, cộng một lớp tìm bổ sung L1/L2/L3 theo RBL-2; có thể thêm truy vấn tool AI, ghi nguồn = tên tool đối với ứng viên bổ sung và xác minh paper thật. Không tự ghi đã hoàn thành.
- Checklist trước Tuần 7: prisma-team.md khớp số dòng evidence-table-merged.md (mốc GV >=12 paper); mỗi P/I/C/O có ít nhất một paper làm nền hoặc ghi “chưa có”; mọi ứng viên phản chứng có người phụ trách kiểm. Không ép đủ số bằng paper sai IC/EC.

## 9. Hạn chế của chính review — Bước 11

Ghi mục “Hạn chế của review này” trong prisma-team.md khi tổng hợp, phân biệt dự kiến với hạn chế đã quan sát:

| Threat | Tác động có thể xảy ra | Biện pháp giảm |
|---|---|---|
| Độ phủ nguồn / search field / cú pháp | Bỏ sót paper vì chỉ mục, trường tìm hoặc Boolean khác nhau; A và B chưa đồng nhất. | Tìm đủ nguồn chính, thống nhất P/I/O, ghi query thực tế; snowballing, kiểm seed và phản chứng. |
| Ngôn ngữ | IC-L loại paper ngoài tiếng Anh. | Báo cáo giới hạn, không khái quát toàn bộ literature. |
| Thiên lệch công bố | IC-T loại preprint chưa đăng, thesis, báo cáo kỹ thuật; kết quả âm có thể ít được công bố. | Ghi ứng viên phản chứng riêng; không tính chúng vào INCLUDE trái tiêu chí GV. |
| Full-text không tiếp cận | Có thể mất nghiên cứu đủ điều kiện. | Thử đủ cách ở Bước 5, ghi log trước EC-A, báo số lượng thật. |
| Chủ quan khi lọc/trích xuất | Reviewer hiểu tiêu chí hoặc số liệu khác nhau. | Trích thử độc lập, crosscheck và giải quyết bất đồng có bằng chứng. |
| Giới hạn thời gian | Nghiên cứu sau ngày dừng tìm không được bao phủ. | Ghi ngày dừng thực tế, báo giới hạn thời điểm. |

Hướng dẫn GV dẫn Wohlin et al. (2024), mục 4.3, tr.54–56 và Ampatzoglou et al. trong Felderer & Travassos (2020), tr.421–422; các dẫn chiếu là theo ảnh, chưa xác minh sách gốc. Không nhầm hạn chế của review với Threats to Validity của mỗi paper hoặc thí nghiệm nhóm.

## 10. Sử dụng AI hỗ trợ theo hướng dẫn GV

- AI có thể gợi ý từ khóa, tìm paper/ứng viên phản chứng, sắp xếp thứ tự đọc và hỗ trợ trích nháp (Elicit, SciSpace, NotebookLM), nhưng con người quyết định IC/EC và mở PDF đối chiếu mọi ô.
- Kiểm DOI/title/tác giả/venue từ nguồn gốc; kiểm lại mỗi con số Table/Figure, đơn vị và baseline. Không để AI bịa paper, kết quả, trích dẫn hoặc đánh giá tin cậy. N/A nếu không có.
- Bài AI gợi ý chỉ nhập tập record chính khi có provenance hợp lệ theo quy trình; nếu ngoài tập tìm kiếm đã ghi, xem xét bổ sung nguồn/truy vấn theo protocol và log, hoặc giữ riêng làm ứng viên phản chứng. Không sửa PRISMA cho khớp gợi ý AI.
- Ghi tool, ngày, câu hỏi/truy vấn, paper tìm được, giữ/loại và lý do trong search-log.md; lưu bằng chứng người kiểm tra. Không đưa dữ liệu cá nhân, API key hoặc tài liệu không được phép chia sẻ vào công cụ AI.

## 11. Ngày dừng tìm, khóa protocol và quản lý thay đổi

Ngày dừng tìm dự kiến 13/12/2026, 23:59 ICT; xác nhận lại lịch GV và nhóm. Nếu thay đổi, ghi ngày/lý do và ngày dừng thực tế trong protocol/log. Không xác nhận đã hoàn thành tìm kiếm khi chưa có export/nhật ký.

- [x] RQ, nguồn/người phụ trách, trường tìm dự kiến, khoảng năm, string gốc, IC/EC đã được ghi.
- [x] Có đủ 10 cột Evidence Table, cách xử lý bất đồng, bốn câu chất lượng, tổng hợp PICO, hạn chế review và ngày dừng dự kiến.
- [ ] Nhóm duyệt bốn tiêu chí theo RQ và thống nhất String B hoặc bản khác.
- [ ] Xác minh cú pháp/trường tìm và nhật ký từng nguồn; xử lý khác biệt String A/B giữa export.
- [ ] Nhóm xác nhận ngày dừng, ghi người duyệt, ngày khóa, commit SHA thực tế.
- [ ] Sàng lọc, trích xuất, đánh giá chất lượng và tổng hợp thực tế.

Bất kỳ thay đổi nào sau khóa (thêm/bỏ từ khóa, đổi bộ lọc năm/trường, thêm nguồn) phải ghi search-log.md kèm ngày, lý do, truy vấn trước/sau, người duyệt, ảnh hưởng số lượng và rerun nếu cần. Không sửa lặng lẽ protocol để khớp kết quả đã thấy. Tìm kiếm ngày 07/12 trước khi xác nhận khóa giữ đúng chronology; phân loại sơ bộ nếu chưa có phê duyệt, không backdate.

## 12. Lịch sử phiên bản

| Version | Ngày | Thay đổi | Phê duyệt |
|---|---|---|---|
| 0.2 | 2026-12-07 | Common RQ, P/I/O, dự thảo 3 nguồn và IC/EC | Pending |
| 0.3 | 2026-12-07 | Thêm 5 thành viên, SLR và crosscheck | Pending |
| 0.4 | 2026-12-07 | Căn chỉnh nguồn theo bảng GV | Pending |
| 0.5 | 2026-12-07 | Phân công lại CSDL, giữ 4 nguồn chính | Pending |
| 0.6 | 2026-12-08 | Bổ sung yêu cầu protocol theo ảnh GV (Bước 9/11/12), ghi A/B và khác biệt với export, liên kết IC/EC v0.7, đề xuất ngày dừng | Pending |

Liên kết: [IC/EC](ie_criteria.md) · [Phân công](work-allocation.md) · [Shared search string](search-string.md) · [PRISMA team](prisma-team.md) · [Evidence merged](evidence-table-merged.md) · [RQ evidence map](rq-evidence-map.md).
