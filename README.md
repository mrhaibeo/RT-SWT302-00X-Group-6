# RT-SWT302-00X-Group-6

## SP27-W5-05 — JaCoCo uncovered-branch feedback in prompts for JUnit 5 test generation

RQ: On 100 Java problems from IBM CodeNet, does prompting ChatGPT and Claude with JaCoCo uncovered-branch feedback yield higher branch coverage of JUnit 5 tests than a single-shot prompt without feedback?

## Repository map
- `DuyTran/SLR/`: Duy Trần — Semantic Scholar, individual SLR RBL-1/2.
- `NguyenMinhPhuc/SLR/`: Nguyễn Minh Phúc — ACM Digital Library (proposed), individual SLR RBL-1/2.
- `NguyenThaiHai/SLR/`: Nguyễn Thái Hải — OpenAlex (proposed), individual SLR RBL-1/2.
- `PhamDuyHai/SLR/`: Phạm Duy Hải — IEEE Xplore, individual SLR RBL-1/2.
- `Tam/SLR/`: Tâm — Google Scholar (manual supplement), arXiv (optional supplement), individual SLR RBL-1/2.
- `team-synthesis/`: team review, RQ validation and proposal (RBL-1/2/3).
- `data/`, `scripts/`, `results/`, `figures/`: experiment (RBL-4).
- `paper/`, `presentation/`: proposal and final scientific paper (RBL-3/5).
- `notes.md`: technical decisions and errors.

## Status
Research scaffold and draft evidence; full-text review, verified dataset and experiment remain pending. Never treat empty CSVs as results. Five member directories created or retained. DuyTran and Tam use screenshot display names until full names are confirmed. See [work allocation](team-synthesis/work-allocation.md).

## Security
Private repository. Invite lecturer and verified teammates only. Store API keys in environment variables or Colab/Kaggle Secrets; never commit credentials, .env, or files over 100 MB. Preserve raw data and source/license metadata. Overleaf: email invitation or read-only link.

Commit format: `[RBL-n] description`. Record actual work only. The `00X` portion of repository name still needs confirmation against official group code.

## Source coverage
Four primary databases (IEEE Xplore, ACM DL, OpenAlex, Semantic Scholar); at least three must actually be searched. Google Scholar and arXiv are supplementary. See team-synthesis/ie_criteria.md.
