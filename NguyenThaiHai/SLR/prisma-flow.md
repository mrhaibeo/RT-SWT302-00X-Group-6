# prisma-flow.md – OpenAlex, SP27-W5-05 (Nguyễn Thái Hải)

Every number is a count on `01_all_records.csv`, `02_after_screening_v1.csv` and `03_final_included.csv`, as reconciled in `search-log.md` (screening decisions as of 2026-12-11, re-checked 2026-12-14).

```
PHỄU CHÍNH (tạm thời, chưa khoá: còn 70 UNSURE)
[Paper từ OpenAlex (N = 136)]                     ← search-log.md, String A, 2026-12-07
        ↓   bỏ trùng EC-D = 5 (R041, R077, R079, R121, R123)
[Sau dedup (N = 131)]                             ← dòng source = search trong 01_all_records.csv, trừ 5 dòng EC-D
        ↓
[Loại V1 (N = 27): EC-O = 15, IC-T = 11, IC-I = 1] ← EXCLUDE ở v1_decision (dòng search)
        ↓
[Vào V2, cần full-text (N = 104)]                 ← INCLUDE 49 + Unsure 55 = dòng search trong 03
        ↓   EC-A = 0; số bài đã đọc được toàn văn chưa ghi đủ
[Loại V2 (N = 7): IC-T = 3, IC-P = 2, IC-L = 1, EC-S = 1] ← EXCLUDE ở v2_decision (dòng search)
        ↓
[Chờ V2 – UNSURE (N = 70): IC-T? = 37, IC-E? = 26, IC-P? = 3, IC-I? = 3, IC-L? = 1]
        ↓
[Final phễu chính (N = 27)]                       ← dòng INCLUDE, source = search

NHÁNH SNOWBALLING (làm sau V2, 2 seed INCLUDE, 1 vòng)
Seed 1 = R064 CoverUp (I C O): lùi 44 lướt / 6 thêm, tiến 149 lướt / 52 thêm
Seed 2 = R038 LLM-Test (P I C O): lùi 21 lướt / 3 thêm, tiến 1 lướt / 0 thêm (trùng R082)
         R038 dưới 10 trích dẫn: ngoại lệ theo yêu cầu giảng viên (ghi trong workbook), chưa xác nhận độc lập
Tổng lướt 215 = 44 + 149 + 21 + 1 → bỏ 28 trùng, 126 không liên quan → thêm 61
[Snowballing (N = 61)]                            ← dòng snowball-back (9) + snowball-fwd (52) trong 01 (SB001–SB063, đã bỏ SB034, SB041)
        ↓
[Loại V1 (N = 4): IC-P = 3, IC-I = 1] → [Vào V2 (N = 57)] ← INCLUDE 21 + Unsure 36 = dòng snowball trong 03
        ↓
[Loại V2 (N = 24): IC-T = 19, IC-P = 2, EC-S = 2, IC-E = 1] ← EXCLUDE ở v2_decision (dòng snowball)
        ↓
[Chờ V2 – UNSURE (N = 16): IC-E? = 9, IC-P? = 4, IC-I? = 3]
        ↓
[Included từ snowballing (N = 17)]                ← dòng INCLUDE, source = snowball-back (5) + snowball-fwd (12)

TỔNG: Final included = 27 + 17 = 44               ← số dòng INCLUDE trong 03, khớp papers/manifest.csv
      Còn UNSURE = 70 + 16 = 86                   ← chưa khoá; crosscheck độc lập chưa làm
Danh sách seed của giảng viên ghi riêng, không tính vào phễu này.
```

Kiểm: 136 − 5 = 131 · 131 − 27 = 104 · 104 − 7 − 70 = 27 | 215 − 28 − 126 = 61 · 61 − 4 = 57 · 57 − 24 − 16 = 17 · 27 + 17 = 44 · 70 + 16 = 86 · 197 − 5 − 31 − 31 − 86 = 44
