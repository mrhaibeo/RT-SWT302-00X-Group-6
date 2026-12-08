# Search log — IEEE Xplore

- **Người phụ trách:** Phạm Duy Hải
- **RQ:** SP27-W5-05 — JaCoCo uncovered-branch feedback in prompts for JUnit 5 test generation
- **Nguồn:** IEEE Xplore (ieeexplore.ieee.org)
- **Cách chạy (cả 2 lần):** Advanced Search → Command Search, dán nguyên string; trường All Metadata; không áp bộ lọc năm/loại tài liệu

## Lần 1 — String A (string gốc trên thẻ RQ) — 2026-12-07

```
("unit test generation" OR "JUnit" OR "test case generation" OR "IBM CodeNet") AND ("large language model" OR LLM OR ChatGPT OR Claude OR "prompt strategy" OR "coverage feedback") AND ("branch coverage" OR "line coverage" OR JaCoCo)
```

- Kết quả: **37** (Conferences 31, Journals 5, Early Access 1); export đủ 37 (file `export2026.12.07-03.23.14.csv`)
- Đánh giá: 37 < ngưỡng ~50 → theo hướng dẫn Bước 2, nới string bằng cách thêm từ đồng nghĩa (giữ đủ 3 khối P/I/O)

## Lần 2 — String B (thêm đồng nghĩa) — 2026-12-07 ← **bản dùng chính thức**

```
("unit test generation" OR "unit test" OR "unit testing" OR "test generation" OR "test case generation" OR "JUnit") AND ("large language model" OR "large language models" OR LLM OR LLMs OR ChatGPT OR GPT-4 OR Claude OR "coverage feedback") AND ("branch coverage" OR "line coverage" OR "code coverage" OR "test coverage" OR JaCoCo)
```

- Thay đổi so với String A:
  - P: thêm "unit test", "unit testing", "test generation"
  - I: thêm "large language models", LLMs, GPT-4
  - O: thêm "code coverage", "test coverage"
- Kết quả: **129** (Conferences 111, Journals 15, Early Access 2, Magazines 1) — nằm trong khoảng vài chục–vài trăm → giữ nguyên, không siết
- Export: 129 bản ghi (file `export2026.12.07-04.21.58.csv`)
- Kiểm tra: cả 37 bài của String A đều nằm trong 129 bài của String B
- Trùng trong file (DOI / tiêu đề): 0 → 129 record (R001–R129)

## Kiểm 1 phút (String B)

| Cột | Số ô trống | Ghi chú |
|---|---|---|
| doi | 0 (ban đầu 2) | 2 bài thiếu DOI trong file IEEE, điền tay từ trang ACM DL (2026-12-07): HITS (ASE 2024) → 10.1145/3691620.3695501; R120 "Coverage-based Strategies for the Automated Synthesis of Test Scenarios for Conversational Agents" (AST 2024) → 10.1145/3644032.3644456 |
| abstract | 0 | |
| year | 0 | Phân bố: 2022: 1, 2023: 1, 2024: 13, 2025: 68, 2026: 46 |

## Ghi chú cho nhóm

- 2026-12-07: đã hỏi giảng viên, giảng viên đồng ý dùng String B (String A bị giới hạn bởi một số từ khóa nên chỉ ra 37 kết quả).
