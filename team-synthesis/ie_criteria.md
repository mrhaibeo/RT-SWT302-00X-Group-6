# Bước 1 — IC/EC và chia nguồn

**Trạng thái: dự thảo v0.2, ngày 07/12/2026; chưa khóa chính thức.** Chưa có bảng IC/EC cố định và bảng chia nguồn đầy đủ của giảng viên. Phần dưới là đề xuất để nhóm duyệt; không thay thế bảng bắt buộc của GV.

## RQ chung
Trên 100 bài toán Java thuộc IBM CodeNet, khi ChatGPT và Claude sinh test JUnit 5, prompt có phản hồi nhánh chưa phủ từ JaCoCo có branch coverage cao hơn prompt một lần không có phản hồi không?

## Phân công nguồn
| Thành viên | Nguồn phụ trách | Trạng thái |
|---|---|---|
| Nguyen Thai Hai | ACM Digital Library | Đề xuất, chờ nhóm xác nhận |
| Thành viên 2 (chưa xác nhận tên) | IEEE Xplore | Chưa phân công chính thức |
| Thành viên 3 (chưa xác nhận tên) | Scopus | Chưa phân công chính thức; kiểm tra quyền truy cập |

Cần tối thiểu 3 cơ sở dữ liệu thực sự được tìm kiếm, mỗi người một nguồn theo bảng GV. Bảng nguồn của GV chưa được cung cấp; phân công trên chỉ là dự thảo, không phải xác nhận thành viên. Nếu có nhiều thành viên hơn, thêm nguồn theo bảng GV; nếu Scopus không truy cập được, xin xác nhận nguồn thay thế trước khi thay đổi protocol.

## Bảng IC/EC cố định của GV
Chờ chép nguyên văn bảng do GV cung cấp. Không tự nhận các tiêu chí đề xuất dưới đây là tiêu chí cố định.

## Bốn dòng theo RQ — đề xuất
| Mã | Khối | Inclusion (IC) | Exclusion (EC) | Quy tắc quyết định |
|---|---|---|---|---|
| RQ-1 | P — đối tượng | Nghiên cứu sinh unit test tự động cho mã nguồn; ưu tiên Java/JUnit/CodeNet. | Chỉ kiểm thử UI, hệ thống, tải, hoặc không liên quan sinh unit test. | Python và ngôn ngữ khác vẫn có thể dùng làm bằng chứng phương pháp, không gộp trực tiếp với Java. |
| RQ-2 | I — can thiệp | LLM sinh unit test bằng prompt; có hoặc không có feedback; ưu tiên feedback coverage, uncovered branches, iterative repair. | Không có LLM/prompt trong sinh test; nghiên cứu AI chỉ phân loại lỗi. | Các nghiên cứu search-based không LLM chỉ giữ làm nền nếu cần, không tính là nghiên cứu can thiệp chính. |
| RQ-3 | C — đối chứng | Có single-shot/no-feedback hoặc baseline/ablation mô tả rõ; nghiên cứu không có đối chứng có thể giữ ở nhóm nền. | Không xác định được phương pháp so sánh đối với phân tích hiệu quả can thiệp. | Không suy diễn quan hệ nhân quả từ kết quả không có đối chứng. |
| RQ-4 | O — kết quả | Báo cáo branch coverage hoặc metric liên quan (line coverage, pass rate, mutation score) có định nghĩa/nguồn kiểm tra được. | Không có kết quả đánh giá liên quan, không thể kiểm chứng kết quả định lượng. | Chỉ branch coverage đủ điều kiện mới dùng để so sánh định lượng BC; metric khác trình bày riêng. |

## Quy tắc chung đề xuất (chờ đối chiếu GV)
- Gộp trùng DOI/tựa bài/phiên bản, ưu tiên bản đầy đủ; liên kết replication package với bài gốc.
- Sàng lọc title/abstract rồi full text; ghi lý do loại cụ thể. Chưa có full text: pending, không tự đánh dấu included.
- SLR, dataset, công cụ và tài liệu nền: giữ riêng, không coi là primary study về hiệu quả feedback.
- Ngôn ngữ, thời gian, loại công bố: chờ tiêu chí cố định của GV; chưa áp bộ lọc ngày hoặc loại công bố tùy ý.
- Khóa tiêu chí sau khi nhóm đối chiếu bảng GV, xác nhận roster, nguồn và query chạy thử. Mọi thay đổi sau khóa phải có version và lý do.
