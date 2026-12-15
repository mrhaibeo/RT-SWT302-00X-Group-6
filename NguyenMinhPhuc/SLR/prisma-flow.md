# Individual PRISMA — Nguyễn Minh Phúc

| Stage | Actual count |
|---|---:|
| Database records identified | 100 retained in `01_all_records.csv` (ACM Digital Library: 92, arXiv: 4, IEEE: 3, worldscientific: 1; raw search hits per query: Pending / not recorded in `search-log.md`) |
| Snowball records identified | Pending / Not conducted in this 100-record dataset (`01_all_records.csv` contains `source = search` only) |
| Duplicates removed | 1 (`EC-D`: `R017` / row 18 duplicates `R011` / row 12 in `02_after_screening_v1.csv`; 99 unique records remain) |
| Titles/abstracts screened | 99 unique records in `02_after_screening_v1.csv` (43 excluded by V1 IC/EC: `IC-P=23`, `EC-O=9`, `IC-I=7`, `IC-T=4`; plus 1 `EC-D` = 44 `EXCLUDE` rows; 56 `INCLUDE` rows) |
| Full texts assessed | 55 assessed out of 56 rows in `03_final_included.csv` (1 `PENDING`: `R023` / row 24 awaiting full-text from authors) |
| Full texts excluded (reasons required) | 1 (`IC-E`: `R083` / row 84 — 3-page doctoral symposium paper with evaluation plan only, no numeric results) |
| Studies included | 54 (`v2_decision = INCLUDE` in `03_final_included.csv`; 1 `PENDING` `R023` / row 24) |
