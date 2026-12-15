# Crosscheck — Nguyễn Minh Phúc

> **Ghi chú ID:** `id` đánh số liên tục `R001` đến `R100` (100 bài search). `row_no` là số dòng (`2`–`101`) trong file xlsx gốc và dùng cho tên file PDF `NN_...pdf`.

## Bảng đối chiếu độc lập (Independent Review)

| Record ID | Claim | Evidence locator | Reviewer | Verdict | Correction | Date |
|---|---|---|---|---|---|---|
| R002 (dòng 3) | V2: `INCLUDE`; `near_rq`: `P I C O` (replication); Java/Defects4J, JUnit 4, có coverage feedback | `03_final_included.csv` dòng 2; `evidence-table.md` (`R002`); arXiv/PDF (25 trang, Hình 9) | Nguyễn Thái Hải | Pending | - | - |
| R004 (dòng 5) | V2: `INCLUDE`; `near_rq`: `P C O` (extension); ASE 2024 (11 trang), Java, JUnit 5, JaCoCo branch coverage | `03_final_included.csv` dòng 4; `evidence-table.md` (`R004`); DOI `10.1145/3691620.3695501` | Nguyễn Thái Hải | Pending | - | - |
| R013 (dòng 14) | V2: `INCLUDE`; `near_rq`: `P I C O` (replication); ACM TOSEM 2026 (35 trang), Java, JUnit 5, JaCoCo | `03_final_included.csv` dòng 8; `evidence-table.md` (`R013`); DOI `10.1145/3819237` (PDF thật 35 trang, bản NotebookLM ghi 28 trang) | Nguyễn Thái Hải | Pending | - | - |
| R023 (dòng 24) | V2: `PENDING` (chờ xin full-text từ tác giả, chưa ghi `EC-A`) | `03_final_included.csv` dòng 13; `evidence-table.md` (`R023`); DOI `10.1109/ICSE55347.2025.00243` | Nguyễn Thái Hải | Pending | - | - |
| R024 (dòng 25) | V2: `INCLUDE`; `near_rq`: `I C O` (extension); ACM TOSEM 2025 (31 trang), có phản hồi coverage | `03_final_included.csv` dòng 14; `evidence-table.md` (`R024`); DOI `10.1145/3748505` | Nguyễn Thái Hải | Pending | - | - |
| R083 (dòng 84) | V2: `EXCLUDE` (`IC-E`: bài 3 trang doctoral symposium, chỉ có kế hoạch đánh giá) | `03_final_included.csv`; `evidence-table.md` (`R083`); DOI `10.1145/3639478.3639789` (NotebookLM ghi 12 trang là sai) | Nguyễn Thái Hải | Pending | - | - |

## Đối chiếu nội bộ đã thực hiện (Self-check: NotebookLM vs PDF thật)

- `R013` (dòng 14): NotebookLM ghi 28 trang → PDF thật **35 trang** (đã sửa).
- `R033` (dòng 34): NotebookLM ghi 12 trang → PDF thật **13 trang** (đã sửa).
- `R041` (dòng 42): NotebookLM ghi FSE 2025 → PDF thật **ICSE 2026, 12 trang** (đã sửa).
- `R043` (dòng 44): NotebookLM ghi 28 trang → PDF thật **55 trang** (đã sửa).
- `R083` (dòng 84): NotebookLM ghi 12 trang có bảng → PDF thật **3 trang, doctoral symposium** → đã chuyển thành `EXCLUDE (IC-E)`.
- `R024` (dòng 25): NotebookLM 31 trang ↔ PDF thật **31 trang** (khớp).
