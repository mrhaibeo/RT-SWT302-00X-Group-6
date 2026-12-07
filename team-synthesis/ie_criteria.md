# Bước 1 — IC/EC và chia nguồn

**Trạng thái: dự thảo v0.5, ngày 07/12/2026; chưa khóa chính thức.** Đã nhận bảng chia nguồn của giảng viên; chưa có bảng IC/EC cố định. Phần dưới là đề xuất để nhóm duyệt; không thay thế bảng bắt buộc của GV.

## RQ chung
Trên 100 bài toán Java thuộc IBM CodeNet, khi ChatGPT và Claude sinh test JUnit 5, prompt có phản hồi nhánh chưa phủ từ JaCoCo có branch coverage cao hơn prompt một lần không có phản hồi không?

## Phân công nguồn
| Thành viên | Thư mục SLR | Nguồn phụ trách | Vai trò | Trạng thái |
|---|---|---|---|---|
| Duy Trần | `DuyTran/SLR/` | Semantic Scholar | Thành viên  | Phân công cập nhật; nhóm xác nhận |
| Nguyễn Minh Phúc | `NguyenMinhPhuc/SLR/` | ACM Digital Library | Thành viên | Phân công cập nhật; nhóm xác nhận |
| Nguyễn Thái Hải | `NguyenThaiHai/SLR/` | OpenAlex | Trưởng nhóm  | Phân công cập nhật; nhóm xác nhận |
| Phạm Duy Hải | `PhamDuyHai/SLR/` | IEEE Xplore | Thành viên | Phân công cập nhật; nhóm xác nhận |
| Tâm | `Tam/SLR/` | Google Scholar (bổ sung) + arXiv (kiêm nhiệm) | Thành viên  | Theo bảng nguồn GV; cá nhân xác nhận |

Theo bảng nguồn GV ngày 07/12/2026: IEEE Xplore, ACM Digital Library, OpenAlex (hoặc Scopus nếu trường có quyền truy cập), Semantic Scholar là bốn nguồn chính; Google Scholar bổ sung thủ công, không tính là CSDL chính; arXiv tùy chọn cho RQ LLM/AI, một người kiêm nhiệm. Nhóm chọn OpenAlex vì chưa xác nhận quyền Scopus; Tâm kiêm arXiv. Cần thực sự tìm trên ít nhất ba CSDL chính. Giữ lại dữ liệu thu thập trước đó với provenance gốc, không đổi nhãn nguồn. Phân công theo cá nhân cần được nhóm xác nhận. Vai trò trưởng nhóm đang không nhất quán giữa các file; không thay đổi vai trò trong lần cập nhật nguồn này.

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

## Cập nhật phân công nguồn — 2026-12-07
Phạm Duy Hải — IEEE Xplore; Nguyễn Thái Hải — OpenAlex; Nguyễn Minh Phúc — ACM Digital Library; Duy Trần — Semantic Scholar; Tâm — Google Scholar + arXiv (bổ sung). Hai nguồn ACM DL và Semantic Scholar được phân bổ lại để không trùng nguồn chính; giữ nguyên vai trò và công việc chuyên môn. Không thay đổi nguồn gốc tài liệu đã thu thập.
