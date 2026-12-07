# Group 6 — kế hoạch phân công công việc

Ngày 07/12/2026. Danh sách theo ảnh; phân công là kế hoạch để nhóm duyệt, không phải bằng chứng đã thực hiện.

| Thành viên | Thư mục SLR | Nguồn phụ trách | Vai trò | Trạng thái |
|---|---|---|---|---|
| Duy Trần | `DuyTran/SLR/` | Semantic Scholar | Trưởng nhóm (theo ảnh) | Phân công cập nhật; nhóm xác nhận |
| Nguyễn Minh Phúc | `NguyenMinhPhuc/SLR/` | ACM Digital Library | Thành viên | Phân công cập nhật; nhóm xác nhận |
| Nguyễn Thái Hải | `NguyenThaiHai/SLR/` | OpenAlex | Thành viên (thư mục đã có) | Phân công cập nhật; nhóm xác nhận |
| Phạm Duy Hải | `PhamDuyHai/SLR/` | IEEE Xplore | Thành viên | Phân công cập nhật; nhóm xác nhận |
| Tâm | `Tam/SLR/` | Google Scholar (bổ sung) + arXiv (kiêm nhiệm) | Thành viên (tên hiển thị, họ tên đầy đủ chưa xác nhận) | Theo bảng nguồn GV; cá nhân xác nhận |

Theo bảng nguồn GV ngày 07/12/2026: IEEE Xplore, ACM Digital Library, OpenAlex (hoặc Scopus nếu trường có quyền truy cập), Semantic Scholar là bốn nguồn chính; Google Scholar bổ sung thủ công, không tính là CSDL chính; arXiv tùy chọn cho RQ LLM/AI, một người kiêm nhiệm. Nhóm chọn OpenAlex vì chưa xác nhận quyền Scopus; Tâm kiêm arXiv. Cần thực sự tìm trên ít nhất ba CSDL chính. Giữ lại dữ liệu thu thập trước đó với provenance gốc, không đổi nhãn nguồn. Phân công theo cá nhân cần được nhóm xác nhận. Vai trò trưởng nhóm đang không nhất quán giữa các file; không thay đổi vai trò trong lần cập nhật nguồn này.

## Phân công chuyên môn và đầu ra
| Thành viên | Công việc bổ sung ngoài SLR | Đầu ra dự kiến |
|---|---|---|
| Duy Trần | Điều phối protocol, tổng hợp PRISMA, kiểm tra trùng DOI; chủ trì duyệt RQ và proposal | review-protocol.md, prisma-team.md, rq-validation.md, proposal.md |
| Nguyễn Minh Phúc | Nghiên cứu sinh unit test và coverage; đề xuất cấu hình JDK/Maven/JUnit 5/JaCoCo và kiểm tra pipeline | scripts/, kiểm tra XML JaCoCo, log compile/test |
| Nguyễn Thái Hải | Nghiên cứu feedback/prompt; thiết kế Prompt A/B, kiểm chứng bảng coverage và tổng hợp evidence map | evidence-table.md, rq-evidence-map.md, prompt A/B và crosscheck |
| Phạm Duy Hải | Nghiên cứu thiết kế thực nghiệm và benchmark; chuẩn bị manifest CodeNet/TestForge và kiểm chứng ground truth | data/raw/README.md, pilot_sample.csv, ground_truth manifests |
| Tâm | Nghiên cứu mới, preprint và phiên bản; kiểm tra thống kê Wilcoxon, effect size và threats to validity | analysis notebooks, summary.csv, threats to validity |

## RBL-1: từng thành viên bắt buộc thực hiện
1. Dùng chung RQ, P/I/O, IC/EC đã khóa; ghi cú pháp thực thi theo nguồn vào search-log.md.
2. Xuất toàn bộ record (source, seed, DOI, title); ghi số lượng thật và bộ lọc; sàng lọc rồi ghi lý do loại.
3. Đọc toàn văn các bài đủ điều kiện, lưu PDF nếu được phép; trích bằng chứng trang/mục/bảng/hình; ghi rõ phần chưa xác minh.
4. Snowball backward/forward và lập PRISMA cá nhân. Không đặt quota bài tùy ý thay cho tiêu chí IC/EC.
5. Crosscheck độc lập theo vòng bên dưới; trưởng nhóm xử lý bất đồng và tổng hợp vào team-synthesis.

## Crosscheck vòng chéo
| Người soạn evidence | Người kiểm tra độc lập |
|---|---|
| Duy Trần | Nguyễn Minh Phúc |
| Nguyễn Minh Phúc | Nguyễn Thái Hải |
| Nguyễn Thái Hải | Phạm Duy Hải |
| Phạm Duy Hải | Tâm |
| Tâm | Duy Trần |

## Mốc công việc
| RBL | Tất cả thành viên | Điều kiện hoàn thành |
|---|---|---|
| 1 | Search, screen, extract, crosscheck | Search log thật, PRISMA, evidence và tiêu chí đã duyệt |
| 2 | Kiểm chứng RQ và gap | RQ evidence map và validation được nhóm duyệt |
| 3 | Proposal | Protocol, prompt, dataset plan, slides được duyệt |
| 4 | Pilot/full run | Ground truth xác minh, script chạy được, dữ liệu thực tế |
| 5 | Viết và bảo vệ | Paper, biểu đồ và slides từ kết quả thực tế |

Không ghi đã hoàn thành thay cho thành viên. Mỗi người commit phần mình với `[RBL-1] ...`; không commit API key, .env hay file >100 MB. Trưởng nhóm xác nhận tiến độ và đóng góp thực tế.

## Cập nhật phân công nguồn — 2026-12-07
Phạm Duy Hải — IEEE Xplore; Nguyễn Thái Hải — OpenAlex; Nguyễn Minh Phúc — ACM Digital Library; Duy Trần — Semantic Scholar; Tâm — Google Scholar + arXiv (bổ sung). Hai nguồn ACM DL và Semantic Scholar được phân bổ lại để không trùng nguồn chính; giữ nguyên vai trò và công việc chuyên môn. Không thay đổi nguồn gốc tài liệu đã thu thập.
