# prisma-flow.md – Semantic Scholar, SP27-W5-05

Every number is a count on the screening files (`v1_screening`, `v2_screening`, `Snowball_v1`, `Snowball_v2`) and on `01_all_records.csv`, `02_after_screening_v1.csv` and `03_final_included.csv` (updated 2026-12-14). All former UNSURE decisions were changed to EXCLUDE; no UNSURE is left.

```
MAIN PART (closed first, numbers do not change)
[Records from Semantic Scholar (N = 100)]          <- search-log.md, query run 2026-12-10
        |   duplicates removed (EC-D) = 0
[After dedup (N = 100)]                            <- rows of the v1_screening sheet
        |
[Excluded V1 (N = 31): EC-O = 15, IC-P = 13, IC-I = 2, IC-T = 1]   <- EXCLUDE at v1_decision
        |
[Full-text read (N = 69)]                          <- INCLUDE at v1_decision = rows of v2_screening
        |
[Excluded V2 (N = 18): IC-T = 12, EC-A = 3, IC-E = 1, IC-I = 1, EC-S = 1]
        |
[Final main part (N = 51)]                         <- INCLUDE at v2_decision, source = search

SNOWBALLING BRANCH (done after V2, 1 INCLUDE seed)
Seed = Panta (10.1145/3744916.3764553), 1 round: backward 37 screened / 9 added, forward 43 screened / 35 added
(15 duplicates removed as EC-D, 21 off-topic titles dropped)
[Snowballing (N = 44)]                             <- rows with source = snowball-back / snowball-fwd in 01
        |
[Excluded V1 (N = 14): EC-O = 10, IC-P = 4] -> [Full-text read (N = 30)] -> [Excluded V2 (N = 17): IC-T = 8, EC-A = 7, IC-I = 1, EC-O = 1]
        |
[Included from snowballing (N = 13)]               <- INCLUDE rows, source = snowball-*

TOTAL: Final included = 51 + 13 = 64               <- number of INCLUDE rows in 03
```

Check: 100 − 0 = 100 · 100 − 31 = 69 · 69 − 18 = 51 | 44 − 14 = 30 · 30 − 17 = 13 · 51 + 13 = 64
