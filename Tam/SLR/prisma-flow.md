# prisma-flow.md – Google Scholar, SP27-W5-05 (Trần Bình Tâm)

Counts are based on `01_all_records.csv`, `02_after_screening_v1.xlsx` and `03_final_included.xlsx` (2026-12-15; provisional).

```
PHỄU CHÍNH (số liệu hiện tại)
[Paper từ Google Scholar (N = 200)]              ← search-log.md
        ↓   số trước dedup chưa xác định
[Sau dedup (N = 200)]                            ← số dòng source = search trong 01_all_records.csv
        ↓
[Loại V1 (N = 102)]                              ← EXCLUDE ở v1_decision (dòng search)
        ↓
[Chuyển full-text (N = 98)]                      ← dòng search trong 03
        ↓
[Loại V2 (N = 3), UNSURE = 84]
        ↓
[Included phễu chính (N = 11)]                   ← dòng INCLUDE, source = search

NHÁNH SNOWBALLING (làm sau V2, 1 seed INCLUDE)
Seed = R101 TestART (P I C O): DOI 10.1145/3844945
[Snowballing (N = 32)]                           ← số dòng snowball-* trong 01
        ↓
[Loại V1 (N = 4)] → [Chuyển full-text (N = 28)] → [Loại V2 (N = 2), UNSURE = 17]
        ↓
[Included từ snowballing (N = 9)]                ← dòng INCLUDE, source = snowball-*

TỔNG: Current included = 11 + 9 = 20             ← số dòng INCLUDE trong 03
```

Kiểm: 200 − 102 = 98 · 98 − 3 − 84 = 11 | 32 − 4 = 28 · 28 − 2 − 17 = 9 · 11 + 9 = 20.

Lưu ý: 200 là số bản ghi giữ lại, chưa xác định số trước dedup. Số full-text thực tế đã đọc và mã loại theo từng nhánh chưa được xác minh. Còn 101 UNSURE; kết quả chưa chốt.
