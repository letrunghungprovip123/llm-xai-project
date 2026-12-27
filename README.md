# LLM-XAI Next

Repository nghiên cứu và vận hành pipeline giải thích dự đoán rủi ro tín dụng kết hợp **Machine Learning**, **Explainable AI (SHAP)**, **Large Language Models** và **claim-level evaluation**, đi kèm:

- **Multi-dataset replication** trên hai bộ dữ liệu: **Home Credit Default Risk** và **Freddie Mac SFLLD 2024**;
- **Analytical Dashboards (Dash / Plotly)** để xem, kiểm chứng và xuất kết quả nghiên cứu đã certify;
- **ResearchOps Platform** (FastAPI, Prefect, MLflow, MinIO, Redis, PostgreSQL, Alembic) để quản lý run, artifact, gate, approval và release;
- **Next.js Ops Portal** (`src/`) đóng vai trò giao diện quản trị cho ResearchOps control plane.

## Nguyên tắc thiết kế

1. Mỗi stage nghiên cứu có input, output và contract rõ ràng.
2. Python và TypeScript giao tiếp qua artifact/JSON schema, không import implementation của nhau.
3. Mọi kết quả truy ngược được về dữ liệu nguồn, cấu hình và producer qua manifest/SHA-256.
4. Stage tốn chi phí (huấn luyện lại, gọi LLM API, GPU batch, deployment) không tự động chạy.
5. Không chỉnh sửa thủ công các artifact/release đã được certify; thay đổi phải chạy qua producer tương ứng.

---

## 1. Kiến trúc tổng thể

Repository gồm **4 lớp tách biệt**:

```text
[1] Research Pipeline (Python + TypeScript)
    Datasets (Home Credit, Freddie Mac SFLLD 2024)
      → Audit / Feature engineering / Split / Preprocessing
      → ML training & evaluation (LR, RF, HistGB)
      → SHAP (TreeExplainer / PermutationExplainer) & XAI quality
      → Explanation IR → Evidence Packages (S0–S5)
      → LLM generation (template / DeepSeek API / vLLM)
      → Canonicalization → Contract validation
      → Atomic claim extraction → Finalization
      → Claim validation (5 statuses) → Replication / Diagnostics / Stats / Robustness
      → Visualization data (v2 / v3) & Release bundles

[2] Analytical Dashboards (research/python/dashboard/)
    Dash 4.4 + Plotly 6.9
      → app.py    (:8050) — Thesis dashboard v1
      → app_v3.py (:8051) — Multi-dataset dashboard v3 (7 pages + export + release guard)

[3] ResearchOps Platform (research/python/researchops/ + infra/researchops/)
    FastAPI control plane (9 routers)
      ├── PostgreSQL 16 + Alembic (8 migrations)
      ├── Prefect 3.7.8 (15 manual-only deployments) + Redis 7.4
      ├── MLflow 3.14.0 (tracking + model registry)
      └── MinIO (S3-compatible artifact storage)

[4] Ops Web Portal (src/)
    Next.js 16 + React 19 + Ant Design 6 + TanStack Query v5
      → `/` redirects to `/ops`
      → BFF proxy `/api/researchops/[...path]` → FastAPI control plane
```

---

## 2. Cấu trúc repository

```text
src/                       Next.js 16 Ops Portal (giao diện ResearchOps + BFF proxy)
research/
├── python/
│   ├── data_audit/        Kiểm tra dữ liệu thô, schema, missing, anomaly
│   ├── target_audit/      Kiểm tra target và leakage ban đầu
│   ├── feature_engineering/ & feature_matrix/
│   ├── data_split/ & preprocessing/
│   ├── modeling/          Huấn luyện, đánh giá, model-ready audit
│   ├── xai/               SHAP local explainer, model capabilities, XAI quality
│   ├── explanation_ir/    Xây dựng Explanation IR từ prediction + SHAP
│   ├── evidence_exposure/ Tạo Evidence Package S0–S5 và evaluation subset
│   ├── datasets/          Adapter đa dataset (home_credit, freddie_sflld)
│   ├── common_ml/ & common_xai/   Pipeline dùng chung cho multi-dataset
│   ├── baseline_comparison/, data_mart/, decision_support/, diagnostics/
│   ├── metric_engineering/, robustness/, statistical_analysis/, validator_sensitivity/
│   ├── analytical_release/, report_release/, visualization_v2/, visualization_v3/
│   ├── dashboard/         Dash/Plotly analytical dashboards (app.py, app_v3.py, v3/)
│   └── researchops/       FastAPI control plane, gates, promotion, MLflow/Prefect adapters
└── ts/
    ├── cli.ts             Unified dispatcher cho 25 stage (13 ml:* + 12 llm:*)
    ├── common/            Tiện ích dùng chung
    ├── narrative/         Prompt builder, LLM runners, generation & aggregation
    ├── canonicalization/  Lọc/chuẩn hóa cohort và index kết quả generation
    ├── contract_validation/ Kiểm tra structured output contract
    ├── claim_extraction/  Tách narrative thành atomic claims
    ├── claim_finalization/ Chuẩn hóa claim deterministic (v2 / v3 semantic)
    ├── claim_validation/  Kiểm chứng claim, calibration, release verify, testing harnesses
    ├── replication/       Luồng replication cho Freddie Mac SFLLD 2024
    └── selection/         Frozen policy & helper engine (chưa nối CLI)
contracts/                 TypeScript & JSON contracts (kể cả contracts/llm-validation/)
config/
├── research/              Dataset profiles, replication, validation policies, prompts
└── platform/              Stages/flows/gates/MLflow/Prefect specs & OpenAPI lock
alembic/                   8 database migrations cho ResearchOps PostgreSQL
prisma/                    Schema PostgreSQL legacy/app-level (hiện chưa được src/ import)
infra/
├── aws-batch/             Dockerfile, job definitions, telemetry cho batch GPU vLLM
└── researchops/           Dockerfiles & bootstrap scripts cho FastAPI, MLflow, Prefect
scripts/
├── research/              Script tiện ích cho pipeline nghiên cứu
├── multidataset/          Script audit/chuẩn bị/verify Freddie Mac & Home Credit
└── researchops/           Script chạy local stack và acceptance tests
data/                      Manifests, reports, freddie_sflld_2024/, raw/processed (.gitkeep)
release/                   Release bundles & certification metadata (multidataset_dashboard_v3...)
tests/                     Unit/regression/E2E tests (tests/research/python/, tests/research/ts/, tests/llmValidation/)
docs/                      Kiến trúc, data flow, reports, patches
artifacts/                 Placeholder thư mục artifact cục bộ (.gitkeep)
docker-compose.yml         22 service definitions theo profiles
prefect.yaml               15 manual-only Prefect deployments
```

---

## 3. Dữ liệu, ML & Explainable AI

### Bộ dữ liệu

| Dataset ID | Domain / Task | Entity ID | Target | Horizon |
| --- | --- | --- | --- | --- |
| `home_credit_default_risk` (`v1`) | `credit_risk` / binary classification | `SK_ID_CURR` | `TARGET` (`repayment_difficulty`) | — |
| `freddie_sflld_2024` (`standard_vintage_2024_v1`) | `credit_risk` / binary classification | `loan_identifier` | `serious_delinquency_within_12m` | `12_months` |

Cấu hình chi tiết nằm tại `config/research/datasets/`. Pipeline đa dataset dùng chung nằm trong `research/python/datasets/`, `common_ml/`, `common_xai/` và `scripts/multidataset/`.

### Mô hình Machine Learning

`research/python/modeling/training.py` hỗ trợ 3 mô hình trên 2 nhánh dữ liệu (`linear` và `tree`), có xử lý mất cân bằng lớp:

| Model | Nhánh dữ liệu | Chiến lược class imbalance |
| --- | --- | --- |
| `LogisticRegression` | `linear` | `class_weight="balanced"` |
| `RandomForestClassifier` | `tree` | `class_weight="balanced_subsample"` (`n_estimators=300`, `min_samples_leaf=20`) |
| `HistGradientBoostingClassifier` | `tree` | `compute_sample_weight("balanced")` |

Thứ tự metric chọn mô hình (`modeling/config.py`): `average_precision` → `roc_auc` → `brier_score`.

### Explainable AI (SHAP)

`research/python/xai/shap_explainer.py` và `model_capabilities.py` tính SHAP local values theo xác suất lớp dương (`positive_class=1`), kèm kiểm tra additivity:

- Ưu tiên **`TreeExplainer`** cho model dạng cây;
- Fallback sang **`PermutationExplainer`** cho linear model hoặc khi `TreeExplainer` lỗi.

### Explanation IR & Evidence Packages (S0–S5)

Kết quả prediction và SHAP được chuẩn hóa qua **Explanation IR** (`research/python/explanation_ir/`), sau đó đóng gói thành **6 mức bằng chứng** (`research/python/evidence_exposure/config.py`):

| Mức | File output | Đặc điểm |
| --- | --- | --- |
| `S0` | `prediction_only.jsonl` | Chỉ thông tin dự đoán, không lộ feature evidence |
| `S1` | `raw_shap_fixed_topk.jsonl` | Raw SHAP cố định top `k = 10` |
| `S2` | `semantic_shap_fixed_topk.jsonl` | SHAP kèm semantic labels, cố định top `k = 10` |
| `S3` | `adaptive_coverage_constraints.jsonl` | Adaptive theo coverage `0.60`, giới hạn `k = 3..10` |
| `S4` | `adaptive_entropy_concept_quality.jsonl` | Adaptive theo entropy/concept quality, coverage `0.70`, `k = 5..20` |
| `S5` | `backend_overguided.jsonl` | Gói bằng chứng có hướng dẫn cấu trúc đầy đủ hơn từ backend |

Các trường rò rỉ nhãn/metadata nội bộ (`true_label`, `case_type`, `selection_stratum`, `prediction_outcome`, `row_index`, `SK_ID_CURR`, `customer_id`, ...) bị chặn qua `FORBIDDEN_PROMPT_KEYS`.

---

## 4. Pipeline LLM & Claim-level Evaluation (TypeScript)

### Model registry (`research/ts/narrative/modelRegistry.ts`)

Runners hiện có: `templateRunner.ts`, `deepseekRunner.ts`, `vllmRunner.ts`.

| Model ID | Provider / Runtime | Remote Model | Constraint mode | Trạng thái |
| --- | --- | --- | --- | --- |
| `template_baseline` | `template` | — | `none` | Bật (baseline deterministic) |
| `deepseek_v4_flash` (alias: `deepseek_chat`) | `deepseek` / API | `deepseek-v4-flash` | `json_object` | Bật |
| `qwen3_8b` | `huggingface` / vLLM | `Qwen/Qwen3-8B` | `json_schema` | Bật |
| `gemma3_4b_it` | `huggingface` / vLLM | `google/gemma-3-4b-it` | `json_schema` | Bật |
| `mistral_7b_instruct_v03` | `huggingface` / vLLM | `mistralai/Mistral-7B-Instruct-v0.3` | `json_schema` | Bật |
| `phi4_mini_instruct` | `huggingface` / vLLM | `microsoft/Phi-4-mini-instruct` | `json_schema` | Bật |
| `llama31_8b_instruct` | `huggingface` / vLLM | `meta-llama/Llama-3.1-8B-Instruct` | `json_schema` | Tắt mặc định (`ENABLE_LLAMA31_8B=true`) |

Cấu hình sinh batch GPU với vLLM trên AWS Batch nằm tại `infra/aws-batch/`.

### Canonicalization, Contract & Atomic Claims

- `canonicalization/`: hợp nhất kết quả theo cohort chuẩn, phát hiện missing/duplicate và lọc bản ghi lỗi mà không làm lệch denominator.
- `contract_validation/`: kiểm tra JSON/schema/enum/dependency (tách biệt với tính đúng nội dung).
- `claim_extraction/`: tách narrative thành các atomic claim kèm source span, semantic signature và deterministic ID.
- `claim_finalization/`: chuẩn hóa claim deterministic trước khi validate (có cả bản semantic v3 qua `llm:claims-finalize-v3`).

### Claim Validation (`config/research/ts-validation/claim_validation_policy_v1.json`)

Kiểm chứng 13 loại claim (`prediction`, `feature_presence`, `feature_direction`, `concept_presence`, `concept_direction`, `magnitude`, `ranking`, `numeric`, `causal`, `uncertainty`, `distributed_evidence`, `recommendation`, ...) chỉ dựa trên **canonical evidence package** (`hidden_IR_prohibited: true`).

5 trạng thái đầu ra hợp lệ:

- `SUPPORTED`
- `CONTRADICTED`
- `UNSUPPORTED`
- `NOT_VERIFIABLE`
- `NOT_APPLICABLE`

> **Lưu ý:** `research/ts/selection/` hiện mới chứa frozen policy (`selection_policy_v1.json`) và helper engine; chưa có lệnh `llm:selection` trong CLI chính thức.

---

## 5. Analytical Dashboards (Dash / Plotly)

Đây là giao diện **hiển thị và phân tích kết quả nghiên cứu** (khác với Next.js Ops Portal):

- **Thesis Dashboard v1:** `python3 -m research.python.dashboard.app` → mặc định `http://127.0.0.1:8050`
- **Multi-dataset Dashboard v3:** `python3 -m research.python.dashboard.app_v3` → mặc định `http://127.0.0.1:8051`

Dashboard v3 (`research/python/dashboard/v3/`) đọc dữ liệu tại `data/reports/llm_validation/multidataset_replication_v1/visualization_v3` qua release guard, gồm các trang `overview`, `effectiveness`, `mechanisms`, `decision`, `robustness`, `cases`, `methods` và chức năng export. Trạng thái bundle hiện tại trong `release/multidataset_dashboard_v3/dashboard_release_manifest.json` là `FINAL_CERTIFIED` (`llm-xai-multidataset-dashboard-v3`).

---

## 6. ResearchOps Platform & Next.js Ops Portal

### ResearchOps Control Plane (`research/python/researchops/`)

- **FastAPI API** (`control_plane/app.py`): 9 routers (`system`, `runs`, `artifacts`, `gates`, `approvals`, `releases`, `models`, `operations`, `mutations`), Swagger UI tại `/docs` khi bật `RESEARCHOPS_API_DOCS_ENABLED`.
- **Prefect 3.7.8** (`prefect.yaml`): 15 deployment `manual-only` trên work pool `researchops-local-process` (`verification`, `cpu-heavy`, `release`, `provider-llm`).
- **MLflow 3.14.0**: tracking server và model registry.
- **Database & Storage**: PostgreSQL 16 (`llm_xai_ops`) quản lý bằng **Alembic** (`alembic/versions/0001..0008`), Redis 7.4 (Prefect messaging/docket) và MinIO (S3 artifact store).

### Next.js Ops Portal (`src/`)

- Chạy trên Next.js 16 / React 19 / Ant Design 6 / TanStack Query v5.
- `/` redirect sang `/ops`. Các route chính: `/ops`, `/runs`, `/artifacts`, `/registry`, `/quality` (`gates`, `approvals`, `evaluations`), `/delivery` (`models`, `releases`), `/operations`, `/system`.
- BFF proxy `src/app/api/researchops/[...path]/route.ts` forward tới FastAPI control plane (`RESEARCHOPS_FASTAPI_BASE_URL`), hỗ trợ cả thao tác đọc lẫn **11 mutation `POST`** (trigger/cancel/retry run, approve/reject, grant/revoke waiver, verify/reevaluate artifact, promote release/model).

### Dịch vụ & cổng Docker Compose (`docker-compose.yml`)

Gồm 22 service definitions chia theo profile:

| Service | Profile | Cổng host | Ghi chú |
| --- | --- | --- | --- |
| `postgres` | *(mặc định)* | `5432` | DB `llm_xai` |
| `chroma` | *(mặc định)* | `8000` | Vector DB (được giữ trong compose) |
| `researchops-postgres` | `researchops-db`, `researchops-mlflow`, `researchops-mlflow-fresh`, `researchops-prefect` | `5433` | DB `llm_xai_ops`, `mlflow`, `prefect` |
| `researchops-minio` | `researchops-storage`, `researchops-mlflow`, `researchops-mlflow-fresh`, `researchops-prefect` | `9000` (API), `9001` (Console) | Object storage |
| `researchops-mlflow` | `researchops-mlflow` | `127.0.0.1:5000` | Kèm 3 container init/migrate |
| `researchops-mlflow-fresh` | `researchops-mlflow-fresh` | `127.0.0.1:5001` | Fresh acceptance stack (+3 init/migrate) |
| `researchops-prefect-server` | `researchops-prefect` | `127.0.0.1:4200` | Kèm `services`, `redis`, init/migrate/bootstrap/deploy |
| `researchops-prefect-worker` | `researchops-prefect` | `127.0.0.1:9090` → `8080` | Worker webserver |
| `researchops-api` | `researchops-prefect` | `127.0.0.1:8001` → `8000` | FastAPI control plane trong Docker |

> **Lưu ý port FastAPI:** Khi chạy trực tiếp bằng `python3 -m research.python.researchops.control_plane`, FastAPI nghe ở `8000` (khớp `.env.researchops.example`). Khi chạy bằng Docker Compose (`researchops-api`), cổng host được map sang `8001` để tránh đụng `chroma` (`8000`) — cần đặt `RESEARCHOPS_FASTAPI_BASE_URL=http://127.0.0.1:8001`.

---

## 7. Cài đặt môi trường

### Node.js / TypeScript

```bash
npm ci
```

### Python

Cài file requirements tương ứng với phần cần chạy (nằm tại `research/python/`):

```bash
pip install -r research/python/requirements.txt                 # ML / SHAP / scientific core
pip install -r research/python/requirements-researchops.txt     # ResearchOps, MLflow, Prefect, Alembic
pip install -r research/python/requirements-control-plane.txt   # FastAPI control plane (extends researchops)
pip install -r research/python/requirements-dashboard.txt       # Dash / Plotly / Playwright E2E
```

### Biến môi trường mẫu

- `.env.example` — app & artifact paths
- `.env.researchops.example` — BFF Next.js trỏ tới FastAPI & Dash v3 (`NEXT_PUBLIC_RESEARCH_DASHBOARD_URL=http://127.0.0.1:8051`)
- `config/platform/*.env.example` — env riêng cho ResearchOps DB, MLflow, Prefect, API (các script `scripts/researchops/*_local.sh` đọc từ file `.env.researchops-*.local`)

Không commit API key, credential AWS hoặc secret vào repository.

---

## 8. Giao diện chạy lệnh chính thức

### Research pipeline CLI (`research/ts/cli.ts`)

Xem danh sách trực tiếp từ dispatcher:

```bash
npm run research -- --help
```

25 stage active hiện có:

| Nhóm | Stages |
| --- | --- |
| **Python ML / XAI (`ml:*` — 13)** | `ml:data-audit`, `ml:target-audit`, `ml:features`, `ml:matrix`, `ml:split`, `ml:preprocess`, `ml:model-ready-audit`, `ml:train`, `ml:xai`, `ml:xai-quality`, `ml:ir`, `ml:evidence`, `ml:evidence-subset` |
| **TypeScript LLM / Claims (`llm:*` — 12)** | `llm:generate`, `llm:aggregate`, `llm:filter-deepseek`, `llm:canonicalize`, `llm:contract`, `llm:claims`, `llm:claims-finalize`, `llm:claims-finalize-v3`, `llm:validate`, `llm:prepare-validation-calibration`, `llm:evaluate-validation-calibration`, `llm:verify-validation-release` |

Repository **cố ý không có lệnh `run-all`** để tránh chạy nhầm stage tốn chi phí hoặc ghi đè artifact chính thức.

### Kiểm tra contract & stage registry

```bash
python3 -m research.python.researchops.contracts validate
python3 -m research.python.researchops.stage_registry validate
```

### Web Portal & Dashboards

```bash
npm run dev                                  # Next.js Ops Portal
npm run build                                # Production build
python3 -m research.python.dashboard.app     # Dash v1 (127.0.0.1:8050)
python3 -m research.python.dashboard.app_v3  # Dash v3 (127.0.0.1:8051)
```

### Local ResearchOps stack

```bash
./scripts/researchops/mlflow_local.sh up
./scripts/researchops/prefect_local.sh up
./scripts/researchops/control_plane_local.sh start
```

### Typecheck, kiểm thử & quality gates

```bash
npm run typecheck:research
npm run test:research:ts
npm run coverage:claim-validation
npm run mutation:claim-validation
npm run regression:claim-validation
npm run determinism:claim-validation
npm run lint
pytest                                       # testpaths: tests/research/python (pyproject.toml)
```

---

## 9. Source of truth & tái lập

Không dùng README để lấy con số kết quả mới nhất của thí nghiệm. Thứ tự nguồn chính xác:

```text
Artifact manifest (data/manifests/, release/)
  → Versioned report (data/reports/)
  → Active CLI & config (research/ts/cli.ts, config/research/, config/platform/)
  → Module README
  → Root README
```

Khi phát triển hoặc chạy regression, ghi output tạm vào `.tmp/`, `.refactor-validation/` hoặc thư mục scratch bị Git ignore thay vì ghi đè `data/manifests/`, `data/reports/` hay `release/`.

---

## 10. Ghi chú hiện trạng kỹ thuật

- **`artifacts/`**, **`data/raw/`**, **`data/processed/`**, **`data/rag-docs/`** trong Git chỉ chứa `.gitkeep` (dữ liệu lớn và model binary không commit vào repo).
- **`research/ts/selection/`** chưa được nối vào `cli.ts`.
- Một số dependency/schema còn giữ lại từ kiến trúc trước nhưng chưa được import bởi active source (`@aws-sdk/client-bedrock-runtime`, `axios`, `recharts`, `@prisma/client`, `pg`, `chroma`, `xgboost`, `lightgbm`, `lime`, `dice-ml`).
- Chưa có `research/python/README.md`; tài liệu chi tiết từng phần nằm trong `docs/` và README của các submodule.
