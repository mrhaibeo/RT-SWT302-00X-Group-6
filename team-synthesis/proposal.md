# RBL-3 — Research proposal · Group 6 · SP27-W5-05

| Header | Information |
|---|---|
| Tên đề tài | Đánh giá phản hồi nhánh chưa phủ của JaCoCo trong sinh JUnit 5 bằng ChatGPT và Claude trên IBM CodeNet |
| English title | Evaluating JaCoCo Uncovered-Branch Feedback for LLM-Based JUnit 5 Test Generation on IBM CodeNet |
| Group | Group 6 — SWT302 — SP27-W5-05 |
| Thành viên | Nguyễn Thái Hải; Trần Đỗ Thái Duy; Nguyễn Minh Phúc; Phạm Duy Hải; Trần Bình Tâm |
| Giảng viên hướng dẫn | Lê Thị Quỳnh Chi |
| Version/date | v0.2 working draft — 15/12/2026 ICT |
| Xung đột lợi ích | Chưa có khai báo của từng thành viên; xác nhận trước khi nộp |
| Trạng thái | Bản làm việc AI-assisted: tổ chức lại dữ kiện và kế hoạch đã ghi trong GitHub; chưa được nhóm hoặc GV duyệt. Không ký cam kết AI thay thành viên. Template yêu cầu tác giả tự chịu trách nhiệm nội dung và không dùng AI tạo nội dung nghiên cứu; nhóm phải tự viết/xác minh các mục và thống nhất cách sử dụng bản này với GV. |

## §1. Giới thiệu sơ lược nghiên cứu (working outline)

- Bối cảnh: LLM có thể sinh unit test Java nhưng một lần sinh có thể bỏ sót nhánh điều kiện; thêm feedback tiêu tốn thêm lượt gọi và thời gian.
- Vấn đề: TestART, Panta và LegaTest đã nghiên cứu workflow lặp, nhưng nhóm chưa xác minh so sánh cùng điều kiện ChatGPT/Claude với single-shot trên 100 bài CodeNet.
- RQ (nguyên văn): On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?
- Phương pháp đã đề xuất: 100 bài × 2 model × 2 điều kiện × 3 lần; đo JaCoCo branch coverage, Wilcoxon ghép cặp theo model. Chốt threshold bằng mini-pilot trước khóa.
- Kết quả mong đợi: ước lượng lợi ích, chi phí và khả năng tạo test chạy được của hai workflow, kể cả khi không bác bỏ H0; công bố manifest, prompt, script và kết quả được phép chia sẻ.
- Keywords: LLM-based unit test generation; branch coverage; coverage feedback; JaCoCo; JUnit 5; IBM CodeNet.

## §2. Problem statement — căn cứ để nhóm tự viết

Nguồn trực tiếp: [RQ validation §3–5](rq-validation.md), [merged evidence](evidence-table-merged.md), [PRISMA team](prisma-team.md). Bảng tổng có 143 working IDs từ 238 INCLUDE evidence rows sau khi loại 95 dòng trùng, chưa phải tập nghiên cứu cuối cùng.

| Căn cứ | Số liệu và giới hạn đã ghi trong RQ validation |
|---|---|
| TestART [1] | Defects4J, ChatGPT-3.5, JUnit 4/OpenClover; Table 4: 43.10% → 69.40% (+26.30 pp); repair + iteration 66.48%. Không tách riêng hiệu quả feedback. |
| Panta [2] | 130 lớp Defects4J, Llama 3.3 70B; Table 3: single pass 24.87%, coverage-guided 50.08%, blind/basic iteration 50.64%. Feedback không chắc tốt hơn lặp không feedback. |
| CogPath [3] | 130 lớp Defects4J, Qwen3-Coder-30B-A3B; Table II: 14.90% → 44.41%; có cả slicing/constraint hints. |
| LegaTest [4] | Table 4: DeepSeek 49.38% → 67.75%; GPT-5-mini 62.74% → 72.90% với tối ưu GA. Chỉ GPT-5-mini có raw zero-shot baseline theo Table 7; không suy ra tác động riêng của JaCoCo. |
| HITS [5], PALM [6], Claude prompt cost study [7] | Các nguồn độc lập ghi giới hạn chuyển kết quả giữa model (HITS p.10, PALM p.10, Claude study p.8). RQ validation §5.1 ghi tối thiểu 23 nghiên cứu có giới hạn liên quan model trong snapshot 123 ID trước khi gộp Phúc; chưa đánh giá lại toàn bộ 143 ID. |

**Gap G1 (GAP-T, intervention):** trong phạm vi nguồn nhóm đã kiểm, chưa xác minh được nghiên cứu đo mức thay đổi branch coverage riêng cho cả ChatGPT và Claude từ single-shot sang workflow sử dụng JaCoCo missed-branch counts trên cùng IBM CodeNet Java/JUnit 5. **Nhãn tính mới: EXTENSION (mở rộng thực nghiệm có kiểm soát trên hai mô hình và bối cảnh CodeNet).** Theo quy tắc 4/4 PICO rộng, đây đồng thời là contextual replication; cần cô Lê Thị Quỳnh Chi xác nhận nhãn cuối. Không tuyên bố phương pháp mới hay first-ever.

**Lợi ích cần nhóm thống nhất:** người phát triển/tester cần biết có đáng thêm lượt gọi LLM và chạy coverage hay không. Nếu gain có ý nghĩa thực tiễn, ưu tiên workflow guided cho model được chứng minh; nếu nhỏ/âm hoặc không rõ, không khuyến cáo thêm lượt gọi chỉ dựa vào coverage. Branch coverage không chứng minh test bắt lỗi.

**Đóng góp dự kiến (không phải kết quả):**
1. So sánh ghép cặp trên cùng 100 bài, báo mức thay đổi và độ bất định riêng cho hai model, kể cả kết quả âm.
2. Gói tái lập gồm sample manifest, prompt, cấu hình, mã đo và log đã loại thông tin nhạy cảm/tuân thủ license.
3. Kiểm tra khả năng chuyển kết quả của các workflow trước sang standalone Java CodeNet, đồng thời báo cost và tỷ lệ suite hợp lệ.

## §3. Related work — bảng tổng hợp theo pattern (nguồn nhóm)

| Pattern | Paper tiêu biểu / nguồn thành viên | Hàm ý / hạn chế |
|---|---|---|
| Static/path-aware prompting | HITS (M015, cả 5); CogPath (M082, Phạm Duy Hải) | Chia đường đi/cắt lát, có thể cải thiện coverage; không đồng nhất với feedback-only. |
| Iterative coverage-guided unit test generation | TestART (M019, Duy/Phúc/Tâm), CoverUp (M035, PDH/NTH/Tâm), TELPA (M115, Phúc) | Khác tool, ngôn ngữ và thành phần repair; CoverUp trên Python, TELPA có Java và Python. |
| Feedback and model comparison | Panta (M094, PDH/Duy); LegaTest (M117, Phúc); LLM-Test (M093, NTH) | Các baseline chưa đồng nhất, cần đo hai model với chính baseline của chúng. |
| Benchmark and automated evaluation | CodeNet [8]; TestForge (M124, Phúc P05; chưa adjudicate); CANDOR (M043, NTH/Duy) | Chọn lời giải cố định, tự động JaCoCo; không ngoại suy kết quả project-based. |

### 3.1 Bảng khác biệt với công trình gần nhất

| Yếu tố | Panta [2] | Nhóm 6 (đề xuất) | Khác biệt/căn cứ |
|---|---|---|---|
| P / dataset | 130 Defects4J classes, JUnit 4.13.2 | 100 IBM CodeNet Java problems, JUnit 5 | Đổi bối cảnh, không phải thuật toán mới |
| I | Llama 3.3 70B, dynamic coverage variant / static + dynamic full method | ChatGPT/Claude, chỉ cung cấp số nhánh phủ/chưa phủ theo dòng JaCoCo, tối đa hai follow-ups | Kiểm tra chuyển giữa model; không dùng CFG path hints/GA |
| C | Single generation pass; basic iteration | Cùng model, một prompt, không feedback | Giữ RQ đã đăng ký; không kết luận hiệu ứng riêng feedback |
| O | Branch coverage, Table 3 | Branch coverage JaCoCo trên reference code | Giữ metric; báo pp |
| S / quy mô | Một LLM cho ablation; Claude chỉ feedback ở RQ3 | Hai model, N=100, K=3, Wilcoxon ghép cặp | Ước lượng gain riêng và contrast thăm dò |

LegaTest là kiểm tra phản chứng cho lập luận nhiều model (khác GA, dataset, baseline). TestART là precedent cho OpenAI. Tin cậy theo bảng gộp: Panta/CogPath High 4/4, TestART High 3/4, LegaTest chưa chấm; không coi các nhãn này là độc lập sign-off.

### 3.2 Tên chuẩn và kiểm tra tìm kiếm bổ sung

Tên dùng trong literature: coverage-guided LLM-based unit test generation / feedback-driven iterative test generation / coverage-guided iterative test generation. Nguồn: TestART https://arxiv.org/abs/2408.03095; Panta https://arxiv.org/abs/2503.13580; CGTest https://www.sciencedirect.com/science/article/pii/S0164121226002888. Kiểm tra tìm web bổ sung ngày 15/12/2026, truy vấn: `coverage-guided LLM unit test generation uncovered branch feedback single-shot iterative Java Panta TestART HITS TestDecision`. Kết quả có TATG (https://arxiv.org/abs/2607.03194) và Seed&Steer, cần đối chiếu DOI/IC/EC và full text, backward/forward citation theo protocol. Không tự thêm paper vào số PRISMA và không tuyên bố đã thực hiện snowball mới. Nhóm tự ghi log sau xác minh.

## §4. Research questions — đề xuất chốt

**RQ1:** On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

**RQ2:** không thêm câu phụ chính thức; contrast giữa gain hai model là phân tích phụ mô tả.

| 7 yếu tố RBL-3 | Thiết kế đề xuất | Căn cứ |
|---|---|---|
| Dataset | N=100 distinct IBM CodeNet Java problems; 5–10 pilot tách biệt | RQ, RQ validation §6, data/raw/README.md |
| LLM/tool | OpenAI GPT và Anthropic Claude; model candidates bên dưới; JDK 17, Maven, JUnit 5, JaCoCo | RQ; scripts/README.md |
| Metric | 100 × covered/(covered+missed), chỉ code tham chiếu; d=G−S (pp) | Panta, TestART, RQ validation |
| Threshold | δ pp, Case 3 mini-pilot; chưa có δ thực nghiệm | RBL-3 guidance; RQ validation §6.2 |
| Baseline | S = single-shot cùng model, cùng input, không feedback/repair | RQ, Panta Table 3 |
| Pipeline | G = initial prompt + tối đa 2 follow-ups dùng JaCoCo missed counts | RQ validation §6 |
| Statistical test | Paired Wilcoxon signed-rank, two-sided, Holm 2 tests, rank-biserial r | Hướng dẫn RBL-3 §4/6 |

**H0(m):** phân phối hiệu số ghép cặp d của model m đối xứng quanh 0. **H1(m):** khác 0. Mặc định hai phía theo hướng dẫn GV; kết luận “higher” chỉ khi d có hướng dương và p Holm-adjusted < .05. Không bác bỏ H0 ≠ tương đương. Acceptance thực tiễn riêng: median(d) ≥ δ; δ cần được nhóm/GV khóa trước full experiment.

**Threshold:** Các paper [1–4] báo chênh lệch workflow trong các dataset, metric implementation và thành phần can thiệp khác nhau; không có ngưỡng được đề xuất dành cho chính RQ. Không lấy trung vị các giá trị không tương đương như ngưỡng chắc chắn. Case 3: chạy 5–10 bài pilot tách khỏi N=100, ghi phân bố d, chi phí, tỷ lệ hợp lệ và trần coverage. Nhóm xác định mức gain nhỏ nhất đáng công sức dựa vào số liệu pilot và nhu cầu sử dụng; ghi công thức/giá trị, lý do, ký duyệt trước main run. Nếu pilot không hỗ trợ ngưỡng dương, báo GV thay vì chế số. §6 kiểm tra δ và hai giá trị lân cận.

**Mục tiêu/phạm vi:** đánh giá gain coverage và chi phí trên 100 lời giải Java đã accepted, trong cùng hai model/version và harness. Không đo correctness của model nói chung, fault detection, ngôn ngữ khác, integration tests hoặc người viết test.

## §5. Experiment protocol

### 5.1 Model/tool — cấu hình ứng viên, chưa smoke test

- Candidate OpenAI: `gpt-6.1-terra` qua `POST https://api.openai.com/v1/responses`; candidate Claude: `claude-haiku-5-5` qua `POST https://api.anthropic.com/v1/messages`. Đây là đề xuất mới, không phải model đã chốt trong repo. Tài liệu model công khai kiểm ngày 15/12/2026: https://developers.openai.com/api/docs/models/gpt-6.1-terra và https://platform.claude.com/docs/en/models/haiku-5-5/overview. Các model GPT cũ có thông báo deprecation: https://developers.openai.com/api/docs/deprecations.
- PL/LR phải thử quyền API, xác nhận model ID/snapshot trả về, reasoning/effort thấp được hỗ trợ, tham số hợp lệ theo từng hãng (Claude Haiku 5.5 bỏ temperature/top_p; không ép hai hãng cùng tham số không hỗ trợ). Giữ nguyên cấu hình từng model giữa S/G. Đề xuất giới hạn 4,096 output tokens/request, 8,192 input tokens/request; kiểm pilot để tránh cắt cụt. Ghi date, model ID, request ID, finish/stop reason, token counts và phiên bản SDK. Chưa có ngày truy cập API thực tế.
- Candidate môi trường: JDK 17, Maven 3.9.9, JUnit Jupiter 5.11.4, JaCoCo 0.8.12, Surefire 3.5.2; pin exact JDK patch, Docker digest, Python/SciPy version khi chạy pilot. Không ghi đã cài hoặc test khi chưa làm.

### 5.2 Prompt — chỗ làm việc để nhóm tự viết, không phải prompt đã khóa

Cấu trúc phải có: cùng source code và problem statement, class/package/harness contract, yêu cầu JUnit 5, assertions và không thay source; S/G initial prompt giống từng byte. Follow-up G cung cấp suite trước, số dòng cùng missed/covered branch counts và yêu cầu bổ sung/điều chỉnh test. JaCoCo XML không xác định edge true/false nào chưa đi qua; không bịa nhánh. Không tiết lộ hidden oracle, đáp án mẫu của nhóm, API secrets. **Nhóm phải tự soạn và chèn nguyên văn prompt A/B ở đây trước nộp**, lưu hash. Không có prompt nguyên văn được duyệt trong repo.

### 5.3 Dataset và pipeline

- IBM Project CodeNet [8], dự kiến dùng đúng subset TestForge nếu tải và license phù hợp; repo raw chỉ có README, chưa có manifest hoặc mẫu đã chạy. Kiểm quyền sử dụng/redistribution của data, lưu snapshot, problem ID, submission ID và SHA-256.
- Population: Java solutions accepted, có thể chạy xác định trong JDK 17 với harness cố định, ít nhất 1 branch JaCoCo, không network/file dependency ngoài whitelist; không chọn theo kết quả model. Một solution/problem, loại zero-branch và không compile trước sampling; lưu mọi exclusion. Đề xuất random seed 30206 sau sort problem_id; 10 pilot tách biệt rồi 100 main. Nếu không đủ, báo GV trước khóa.
- Tạo wrapper/harness giống nhau, không thay logic. Kiểm independent expected outputs từ official examples/verified oracle; chỉ prompt context đã quy định, không cấp oracle chấm riêng. Dùng sandbox không network/secrets, giới hạn CPU/RAM/time, không chạy test sinh ra trên host chính.
- S: generate 1 lần → parse → compile/run → validate → JaCoCo XML. G: initial giống S → validate → feedback missed branch counts → tối đa hai follow-ups → evaluate final suite; nếu compile fail không có coverage hợp lệ, ghi failure, không giả tạo coverage. Không retry model vì kết quả xấu ngoài policy. Điều kiện dừng: coverage 100% hợp lệ hoặc hết lượt; nếu dừng sớm log reason. Không chọn best-of-N không đối xứng.
- JaCoCo XML: tổng counter BRANCH chỉ classes tham chiếu, BC=100*C/(C+M); denominator fixed theo problem. Ghi cả branch counts và pp; script test trên ≥3–5 ví dụ có đáp án coverage tính tay trước experiment.

### 5.4 Ground truth và IAA

Không gán nhãn người cho metric chính (JaCoCo tự đo); reference expected outputs từ nguồn đã kiểm, kiểm harness và oracle độc lập. Nếu phải gán nhãn test correctness thủ công, lập rubric, hai người gán thử, Cohen κ≥0.7, giải quyết bất đồng rồi báo GV trước triển khai; không bịa IAA. Chưa có người tham gia.

### 5.5 Repetition / stopping

N=100, K=3; 2 model × 2 arms → 1,200 condition-runs, S=600 calls, G≤1,800 calls, total≤2,400. Dùng median 3 runs hợp lệ cho mỗi problem/model/arm theo hướng dẫn RBL-3; đây là đề xuất chỉnh từ mean trong RQ validation §6.1, cần nhóm đồng ý đồng bộ trước lock. Không chọn best run, không thêm mẫu hay dừng vì p-value đẹp. Pilot không nhập main.

### 5.6 Thứ tự chạy

Randomize theo seed 30206 trong block problem/model/replicate; interleave S/G, lưu run_id, thứ tự, timestamp, config hash, source hash. Không chạy hết S rồi mới G. Có log thô không chỉnh sửa và manifest niêm phong.

### 5.7–5.10 Đạo đức, fairness, metric và failures

- Không có người tham gia trong thiết kế hiện tại; kiểm license, không commit credential, sandbox code.
- S và G dùng cùng input/model, per-call token cap, harness, validation và timeout. G có thêm 2 calls theo định nghĩa RQ, không thể khẳng định equal total effort. Báo cost/time/token và giới hạn conclusion; nếu cần isolate feedback, thêm blind iteration chỉ sau khi nhóm/GV duyệt amendment (không tự thêm RQ2).
- Coverage từ JaCoCo không tự xác nhận bằng model; denominator và report chỉ target class. Không suy từ coverage sang mutation/fault detection.
- fail_type = api, parse, harness, timeout, method. Tách timeout do infrastructure khỏi test sai. Primary continuous analysis: không gán lỗi thành 0; chỉ problem có đủ K valid observations ở mọi arm/model, ghi missing và sensitivity theo matched available medians nếu cần. Secondary: tỷ lệ usable suite và tỷ lệ đạt threshold, method failures không đạt; hạ tầng missing, báo rerun theo policy toàn điều kiện bị ảnh hưởng. Đây là chỉnh từ gợi ý zero-score trong validation §6 để phù hợp hướng dẫn GV; nhóm phải xác nhận trước lock.

## §6. Evaluation plan

| Chuỗi đánh giá | Quy tắc |
|---|---|
| RQ1 → metric | Per problem median of K=3 → d=G−S in pp |
| Kiểm định | Wilcoxon signed-rank ghép cặp 2 phía mỗi model; α=.05, Holm hiệu chỉnh 2 tests; báo n valid pairs, zero differences, ties và p-value |
| Effect | Matched-pairs rank-biserial r; median d, IQR, bootstrap 95% CI trên problem, wins/ties/losses |
| Acceptance | p_adj<.05, hướng d>0 và median d≥δ để nói có lợi ích thực tiễn; report riêng statistical vs practical |
| Sensitivity | δ−ε và δ+ε (chốt ε trước main, gắn với độ phân giải/mini-pilot); sign test nếu symmetry đáng ngờ; báo missing cases |
| Subgroups | Prespecify complexity strata theo branch count từ manifest; model-specific; phân tích ngoài plan gắn exploratory |
| Contrast phụ | d(GPT)−d(Claude) trên cùng problem, bootstrap CI; không suy ra khác nhau chỉ vì một p có ý nghĩa |

Power: N=100 theo RQ, chưa có pilot variance nên chưa chứng minh power≥.8. Với paired t approximation two-sided α=.025 (conservative for two tests), power .8, standardized paired effect approx (2.241+0.842)/sqrt(100)=0.308; đây chỉ là minh họa sensitivity, không phải power Wilcoxon đã xác minh. Sau pilot chạy mô phỏng paired differences/Wilcoxon hoặc G*Power và ghi N tối thiểu cùng δ; nếu không đủ, ghi exploratory hoặc xin GV duyệt thay đổi trước main. Không tuyên bố equivalence từ p≥.05.

## §7. Threats to validity

| Type | Threat | Mitigation cụ thể |
|---|---|---|
| Internal | Feedback arm nhiều calls; model stochastic; API drift | Giữ same initial prompt và config; interleave seeded; 3 repeats; log costs and IDs; không causal claim feedback-only. |
| Internal | Generated tests fail / unsafe | Isolated environment, timeouts, compile/run, validated reference, failure taxonomy; no silent exclusion. |
| External | Chỉ standalone Java CodeNet, hai model | Report sampling frame, branch strata, exclusions, reference hashes; hạn chế suy rộng sang project/other LLM. |
| Construct | JaCoCo missed counts không chỉ edge identity; coverage không phải effectiveness | Feed only real XML counts; verify denominator bằng hand-worked cases; report validity/cost separately; no mutation claims. |
| Construct | Data contamination | Log CodeNet snapshot and known release dates; no claim unseen benchmark; interpret limitation. |
| Conclusion | Missing pairs, ceiling, power, multiple testing | Prespecify complete-case and sensitivity, Holm correction, paired bootstrap and effect size; pilot power; report negative/null results. |

## §8. Timeline, phân công và chi phí

Phân công dưới đây là đề xuất dựa trên [work-allocation](work-allocation.md), không xác nhận vai trò PL/DG/LR/MS/RW đã được nhóm ký. PL Nguyễn Thái Hải theo authorship; vai trò khác cần nhóm xác nhận. Ngày lịch cụ thể của tuần 7–10 chờ GV.

| Week | Task & output | Proposed owner |
|---|---|---|
| 7 | PRISMA/RQ closure, proposal, threshold mini-pilot, model/API smoke test, slide/rehearsal | Nguyễn Thái Hải (PL); Duy (protocol/RW); Phúc (pipeline/LR); PDH (dataset/DG); Tâm (MS) |
| 8 | Freeze pilot manifest/harness, test XML counter, pilot analysis, confirm scale | Phúc + PDH; Tâm; Duy + NTH review |
| 9 | Full run after approval, log cost, paired statistics, results and threats | Phúc run; PDH data; Tâm analysis; NTH/Duy synthesis |
| 10 | Review, paper, reproducibility package, presentation | All five; Duy draft format, NTH coordinate |

**Budget scenario (not measured):** 1,200 maximum requests/model main + 120 maximum requests/model for 10-problem pilot = 1,320/model. Assume average 3,000 input + 1,500 output tokens/request including any billable reasoning; standard listed pricing 15/12/2026: GPT-6.1 Terra $1/$5 per 1M tokens, Claude Haiku 5.5 $0.10/$0.50 (<100k input). Sources: https://developers.openai.com/api/docs/pricing and https://platform.claude.com/docs/en/about-claude/pricing. GPT main $12.60, pilot $1.26; Claude main $1.26, pilot $0.126; subtotal $15.246; 20% buffer ≈ $18.30. This is a planning scenario, not confirmed spend or budget cap; 4,096 max output and 8,192 input may cost more. Confirm model prices, actual token totals, API access/funding and hard budget before lock.

| Risk | Contingency |
|---|---|
| Dataset unusable | DG reports to PL; alternate only with approved change/amendment, not after seeing main results |
| API unavailable or cost exceeds budget | LR reports immediately; choose other accessible versions/tier before lock or approved amendment after lock |
| Pilot fails metric/harness | Fix and re-run all affected conditions, log; notify GV if design changes |
| Missing contribution | PL reassigns after group discussion and records actual contribution |

## Approval gate / checklist (RBL-3)

- [x] Named evidence sources, seven design elements, RQ, closest comparison, threats and timeline outline.
- [ ] Five members confirm 143 working IDs and current evidence/PRISMA, resolve conflicting decisions and RQ validation.
- [ ] Actual dataset downloaded, verified 5–10 pilot, δ and sensitivity, power rationale, exact model IDs and API smoke logs, prompt full text, tool versions and final budgets.
- [ ] Names/COI confirmed; mentor Lê Thị Quỳnh Chi recorded, hypotheses and analysis rules reconciled with RQ validation, final Vietnamese and English texts authored/checked by team.
- [ ] English Word matches official template, IEEE references verified, authentic AI disclosure and signatures; slide PPTX/PDF and rehearsal.
- [ ] Lecturer approval before main experiment; tag approved commit proposal-v1 only after approval. RQ/metric/threshold/dataset/model family/prompt changes require amendment as instructed; reduction N below 80% requires amendment, otherwise deviation + report; minor version consult GV; script formatting fixes log in notes.md. Never backdate.

## References / evidence locators to verify before submission

[1] TestART, DOI 10.1145/3844945, [M019 Table 4 p.15](../DuyTran/SLR/papers/R011_Gu_2024_TestART.pdf#page=15).  
[2] Panta, DOI 10.1145/3744916.3764553, [M094 Table 3 p.8](../PhamDuyHai/SLR/papers/R135_Gu_2026_Panta.pdf#page=8).  
[3] CogPath, DOI 10.1109/SCAM71261.2026.00009, [M082 Table II p.7](../PhamDuyHai/SLR/papers/R049_Liu_2026_CogPath.pdf#page=7).  
[4] LegaTest, DOI 10.1145/3819237, [M117 Table 4 p.19](../NguyenMinhPhuc/SLR/papers/14_LegaTest.pdf#page=19).  
[5] HITS, DOI 10.1145/3691620.3695501, [M015 p.10](../NguyenThaiHai/SLR/papers/R001_Wang_2024_HITS.pdf#page=10).  
[6] PALM, [M056 p.10](../PhamDuyHai/SLR/papers/R037_Chu_2025_PALM.pdf#page=10).  
[7] Claude prompt cost study, [M031 p.8](../PhamDuyHai/SLR/papers/R032_Onishi_2025_BalancingCost.pdf#page=8).  
[8] R. Puri et al., Project CodeNet, https://arxiv.org/abs/2105.12655; dataset https://github.com/IBM/Project_CodeNet.  
Group sources: [Duy](../DuyTran/SLR/rq-check.md), [Phúc](../NguyenMinhPhuc/SLR/rq-check.md), [Nguyễn Thái Hải](../NguyenThaiHai/SLR/rq-check.md), [Phạm Duy Hải](../PhamDuyHai/SLR/rq-check.md), [Tâm](../Tam/SLR/rq-check.md); [team validation](rq-validation.md), [protocol](review-protocol.md), [PRISMA](prisma-team.md). Verify complete IEEE bibliographic details from original papers, not from this outline alone.
