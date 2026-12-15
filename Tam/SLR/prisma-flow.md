# PRISMA – Google Scholar · TranBinhTam

**Trạng thái: PROVISIONAL – V62**

## PHỄU CHÍNH (chốt trước, số không đổi)

```text
[Paper từ Google Scholar (N = 200 bản ghi lưu)]
        ↓
[Sau dedup (N = 200)]
        ↓
[Loại V1 (N = 102)]
        ↓
[Chuyển sang full-text (N = 98)]
        ↓
[Loại V2 (N = 3)]
[Chờ PL quyết định (N = 84)]
        ↓
[Final phễu chính (N = 11)]
```

= Số dòng INCLUDE, source = search.

## NHÁNH SNOWBALLING (làm sau V2, từ seed INCLUDE)

Seed: R101 — TestART (P I C O). DOI: 10.1145/3844945.

```text
[Snowballing (N = 32)]
        ↓
[Loại V1 (N = 4)]
        ↓
[Chuyển sang full-text (N = 28)]
        ↓
[Loại V2 (N = 2)]
[Chờ PL quyết định (N = 17)]
        ↓
[Included từ snowballing (N = 9)]
```

= Số dòng INCLUDE, source = snowball-*.

## TỔNG

**Final included hiện tại = 11 + 9 = 20**

= Số dòng INCLUDE trong 03 của cả hai nhánh.

## Kiểm tra số liệu

- 200 − 102 = 98.
- 98 − 3 − 84 = 11.
- 32 − 4 = 28.
- 28 − 2 − 17 = 9.
- 11 + 9 = 20.
- 200 + 32 = 232.
- 232 − 106 − 5 − 101 = 20.

Nguồn số liệu: báo cáo V62 trước đó, dựa trên 01_all_records.csv, 02_after_screening_v1.xlsx và 03_final_included.xlsx. Đã đối chiếu số lượng với CSV V62 khi đóng gói.

Lưu ý: Số lượng trước dedup và số full-text thực tế đã đọc chưa được xác nhận đầy đủ. 101 bài chờ PL không được tính là EXCLUDE. Danh mục forward snowballing chưa đầy đủ.
