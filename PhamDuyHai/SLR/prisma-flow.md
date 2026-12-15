# prisma-flow.md – IEEE Xplore, SP27-W5-05 (Phạm Duy Hải)

Every number is a count on `01_all_records.csv`, `02_after_screening_v1.xlsx` and `03_final_included.xlsx` (updated 2026-12-11).

```
PHỄU CHÍNH (chốt trước, số không đổi)
[Paper từ IEEE Xplore (N = 129)]                  ← search-log.md, String B, 2026-12-07
        ↓   bỏ trùng EC-D = 0
[Sau dedup (N = 129)]                             ← số dòng source = search trong 01_all_records.csv
        ↓
[Loại V1 (N = 68): EC-O = 49, IC-P = 17, IC-I = 2] ← EXCLUDE ở v1_decision (dòng search)
        ↓
[Tìm full-text (N = 61)]                          ← INCLUDE 44 + Unsure 17 = dòng search trong 03
        (4 không lấy được full-text, EC-A: R010, R057, R073, R101 → 57 đọc full-text)
        ↓
[Loại V2 (N = 12): EC-A = 4, IC-P = 3, IC-E = 2, IC-I = 2, EC-O = 1]
        ↓
[Final phễu chính (N = 49)]                       ← dòng INCLUDE, source = search

NHÁNH SNOWBALLING (làm sau V2, 1 seed INCLUDE)
Seed = R049 CogPath (P I C O): lùi 36 lướt / 11 thêm, tiến 0 (chưa có bài trích dẫn)
[Snowballing (N = 11)]                            ← số dòng snowball-back trong 01 (R130–R140)
        ↓
[Loại V1 (N = 3): IC-T = 3] → [Full-text đọc (N = 8)] → [Loại V2 (N = 1): IC-I = 1]
        ↓
[Included từ snowballing (N = 7)]                 ← dòng INCLUDE, source = snowball-back

TỔNG: Final included = 49 + 7 = 56                ← số dòng INCLUDE trong 03
```

Kiểm: 129 − 0 = 129 · 129 − 68 = 61 · 61 − 12 = 49 | 11 − 3 = 8 · 8 − 1 = 7 · 49 + 7 = 56

Cập nhật 2026-12-15 (theo crosscheck của Trần Bình Tâm): đổi nhãn "Full-text đọc" thành "Tìm full-text" (full-text sought), vì 4 bài EC-A không lấy được full-text. Số liệu không đổi.
