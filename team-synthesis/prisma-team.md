# Team PRISMA — Group 6 · SP27-W5-05
**Snapshot: 15 December 2026 · Provisional, not a locked PRISMA.**

This file reconciles the five individual PRISMA reports with the merged evidence table and team RQ validation. Counts in the first flow are **record occurrences** across members, not unique studies. Raw hit totals, cross-source deduplication at every screening stage and final team adjudication remain incomplete. No unresolved record is counted as excluded or included.

## 1. Per-member screening ledger

| Member | Search retained | Snowball retained | Recorded local duplicates | After recorded dedup | V1 excluded (excl. EC-D) | V2 sought | V2 excluded incl. EC-A | V2 unresolved | V2 INCLUDE | Extracted evidence rows |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| [Trần Đỗ Thái Duy — Semantic Scholar](../DuyTran/SLR/prisma-flow.md) | 100 | 44 | 0 | 144 | 45 | 99 | 35 | 0 | 64 | 64 |
| [Nguyễn Minh Phúc — ACM DL stream](../NguyenMinhPhuc/SLR/prisma-flow.md) | 100 | 0 | 1 | 99 | 43 | 56 | 1 | 1 | 54 | 54 |
| [Nguyễn Thái Hải — OpenAlex](../NguyenThaiHai/SLR/prisma-flow.md) | 136 | 61 | 5 | 192 | 31 | 161 | 31 | 86 | 44 | 44 |
| [Phạm Duy Hải — IEEE Xplore](../PhamDuyHai/SLR/prisma-flow.md) | 129 | 11 | 0 | 140 | 71 | 69 | 13 | 0 | 56 | 56 |
| [Trần Bình Tâm — Google Scholar/arXiv supplement](../Tam/SLR/prisma-flow.md) | 200 | 32 | 0* | 232 | 106 | 126 | 5 | 101 | 20 | 20 |
| **Total reported** | **665** | **148** | **6*** | **807** | **296** | **511** | **85** | **188** | **238** | **238** |

*Tam's count before local dedup is unknown; zero here means no additional duplicate count recorded **within the retained 232**, not proof of zero duplicates in the original search. Snowball numbers are retained candidates after the members' earlier citation/title triage, not raw citation hits. Phúc's 100 search records include 92 ACM DL, 4 arXiv, 3 IEEE, 1 World Scientific. Do not count all 100 as native ACM DL hits. Four main streams and one supplementary stream are represented; search fields, raw hit counts and provenance are not fully reconciled.

Arithmetic from the individual reports:
- 665 + 148 = 813 retained record occurrences; 813 − 6 = 807 after recorded local EC-D.
- 807 − 296 = 511 full-text candidates (sought, not necessarily retrieved).
- 511 − 85 − 188 = 238 current INCLUDE occurrences.
- Search INCLUDE: 51 + 54 + 27 + 49 + 11 = 192; snowball INCLUDE: 13 + 0 + 17 + 7 + 9 = 46.
- V2 unresolved: 1 Phúc + 86 NTH + 101 Tâm = 188. Never convert UNSURE/PENDING to EXCLUDE just to balance a flow.

## 2. Flow of reported screening occurrences

```mermaid
flowchart TD
 A["Database-search retained records (n = 665)"] --> C["Retained occurrences (n = 813)"]
 B["Snowballing retained records (n = 148)"] --> C
 C --> D["After recorded local duplicates (n = 807)"]
 C --> E["Recorded local EC-D (n = 6)"]
 D --> F["Round 1 screened (n = 807)"]
 F --> G["Round 1 excluded (n = 296)"]
 F --> H["Full-text candidates sought (n = 511)"]
 H --> I["Round 2 exclusions incl. inaccessible reports (n = 85)"]
 H --> J["Unresolved UNSURE/PENDING (n = 188)"]
 H --> K["Current INCLUDE occurrences (n = 238)"]
 K --> L["INCLUDE evidence rows (n = 238; quality pending)"]
 L --> N["Overlapping evidence rows removed (n = 95)"]
 L --> O["Working merged study IDs (n = 143)"]
 O --> P["Four IC/EC holds: decision pending"]
```

This is an audit flow, **not** the final PRISMA 2020 unique-study flow. The 95 overlap removals apply to extracted rows after screening; they cannot be subtracted from 813 at the identification stage without a record-level join.

## 3. Round-specific exclusions and retrieval

| Member | V1 primary reason counts | V2 primary reason counts | Known not retrieved |
|---|---|---|---:|
| Duy | EC-O 25; IC-P 17; IC-I 2; IC-T 1 | IC-T 20; EC-A 10; IC-E 1; IC-I 2; EC-S 1; EC-O 1 | 10 |
| Phúc | IC-P 23; EC-O 9; IC-I 7; IC-T 4 | IC-E 1 | 0 confirmed EC-A; 1 pending |
| Nguyễn Thái Hải | EC-O 15; IC-T 11; IC-P 3; IC-I 2 | IC-T 22; IC-P 4; IC-L 1; EC-S 3; IC-E 1 | 0 EC-A recorded; retrieval status incomplete |
| Phạm Duy Hải | EC-O 49; IC-P 17; IC-I 2; IC-T 3 | EC-A 4; IC-P 3; IC-E 2; IC-I 3; EC-O 1 | 4 |
| Tâm | 106 total; breakdown not stated in individual PRISMA | 5 total; breakdown not stated in individual PRISMA | Not established |
| **Total** | **296** | **85** | **At least 14 confirmed EC-A** |

For the four streams with breakdowns: V1 EC-O 98, IC-P 60, IC-I 13, IC-T 19 (=190); Tâm 106 not allocated here. V2 IC-T 42, EC-A 14, IC-E 5, IC-I 5, EC-S 4, EC-O 2, IC-P 7, IC-L 1 (=80); Tâm 5 not allocated here. Do not label 511 as full texts assessed: the exact retrieved/assessed count remains unknown.

## 4. Cross-member deduplication and evidence coverage

Source: [team RQ validation §1](rq-validation.md#1-evidence-base), [merged evidence table](evidence-table-merged.md), [RQ evidence map](rq-evidence-map.md).

| Extraction reconciliation | Count |
|---|---:|
| Current individual INCLUDE occurrences | 238 |
| Evidence rows for V2 INCLUDE | 238 |
| Overlapping rows removed | 95 |
| Working IDs M001–M143 | 143 |
| Phúc evidence entries | 55 (54 INCLUDE + 1 PENDING) |
| Phúc INCLUDE matching earlier M-IDs | 34 (10 previously credited, 24 newly credited) |
| Phúc INCLUDE assigned new IDs | 20 |
| Original IC/EC holds | 4 (M042, M078, M119, M122) |

Multiplicity: 82 IDs occur once, 38 twice, 15 three times, 5 four times, 3 five times; 82+38+15+5+3=143; 82+76+45+20+15=238. See [Phúc merge ledger](phuc-merge-audit.md). The additional 20 are provisional, not newly certified eligible full texts. The updated Phúc file states that 32 of its 55 entries are screening-based or incompletely extracted; P12 IntUT remains PENDING, and the earlier PDF identity issues require resolution. This flow does not certify a final unique-study count.

## 5. Source audit and remaining blockers

The screening ledger above is **a reconciliation of reported individual flows**, not a claim that every CSV/XLSX agrees with it. GitHub checks on 15 Dec exposed a material discrepancy: Duy's accessible `01_all_records.csv` returned 63 data records (IDs R001–R063), `02_after_screening_v1.csv` returned 99 records with 85 INCLUDE and 14 UNSURE, and `03_final_included.csv` returned 64 records with 62 INCLUDE and 2 UNSURE inferred from quoted decision tokens (requires field-level validation), whereas the individual PRISMA reports 144/144/99 with 64 INCLUDE and zero UNSURE. Confirm that the exported files are the current full version and reconcile the actual decisions; do not overwrite Duy's original data. The other individual sources use mixed CSV/TSV/XLSX formats; their reported totals are used pending a full all-record audit. The archived RQ-validation snapshot documents the earlier 194→123 merge. The current 238→143 reconciliation is based on the new Phúc table and its V2 decisions; full identification-stage deduplication is not yet established.

Before producing a final PRISMA:
1. Restore/reconcile complete V1/V2 exports, including explicit IDs and source flags; validate row counts against each individual flow.
2. Build a team ledger with member+record_id, DOI, normalized title, version, source, V1/V2 decisions, primary reason, evidence locator. Dedup by DOI, then normalized title and manual version/author matching. Retain conflicting decisions for adjudication.
3. Resolve 188 pending occurrences, incomplete Phúc extraction and three PDF identity issues, four existing IC/EC holds, and any cross-member screening disagreements; recompute unique records at each stage.
4. Record raw hits where available, actual retrieval outcomes, and primary exclusion reasons for every excluded full text; confirm dates and sign-off. Only then replace the provisional counts with a locked unique-study PRISMA.

## 6. Limitations of the review

- Search coverage: different database syntax and retained versus raw hit counts; Google Scholar/arXiv supplementary, possible indexing gaps.
- Publication and language bias: English and published-work criteria can omit negative or unpublished findings.
- Retrieval bias: inaccessible reports and pending full texts; log actual retrieval attempts before EC-A.
- Screening/extraction bias: inconsistent IDs, export versions and PICO coding; use independent crosscheck and adjudicate rather than treating disagreements as duplicates to discard.
- Time and scope: 15 Dec working snapshot, not proof of exhaustive literature or novelty. The team has not yet recorded final approval.

**Status: prepared for group review. No final team PRISMA or lecturer approval claimed.** See [RBL-3 proposal](proposal.md).
