# Milestone 4 — Docker, Question Feeding and Copilot Tuning

**Project:** FranchiseOps AI  
**Programme:** Infosys Springboard Internship 7.0 · Batch 4  
**Mentor:** Mohamedsipli M.  
**PPT:** Use the presentation file already prepared by the team. This package does not create or replace it.

## 1. What changed in the mentor-provided code

The original notebook architecture and business modules were preserved. The changes are targeted to the Milestone 4 requirements:

1. **Runtime selection:** `gpu.py` now supports `AI_MODE=auto|full|lite|off` and selects FULL, LITE-GPU, LITE-CPU or OFF based on available VRAM/RAM and GGUF model configuration.
2. **GPU LITE:** loads the Qwen instruction model in 4-bit NF4 via `BitsAndBytesConfig`; embeddings and reranker use CPU to leave VRAM for the LLM. NLLB translation is disabled in this mode to reduce VRAM pressure.
3. **CPU LITE:** optional `llama-cpp-python` support loads a local instruction-tuned GGUF file using `GGUF_MODEL_PATH`. Translation, embedding and reranking are disabled; BM25 remains available.
4. **OFF mode:** transformer model loaders are skipped. The SQL Copilot, taught answers and BM25 knowledge search remain enabled.
5. **RAG:** added an optional FAISS `IndexFlatIP` index over dense vectors. The app falls back to the original NumPy dense search if FAISS is unavailable.
6. **Teach Copilot:** increased the default goal from 50 to 220 and made it configurable using `COPILOT_TAUGHT_GOAL`.
7. **Container diagnostics:** Google Drive checks are skipped for ordinary local/Docker deployment; local persistent storage is checked instead.
8. **Docker support:** added Dockerfile, CPU/GPU Compose files, entrypoint mode detection, example environment file and pinned direct requirements.

The supplied CPU benchmark notebook is unchanged and kept under `../notebooks/CPU_Optimization_Reference.ipynb`.

## 2. Folder contents

```text
Milestone4/
├── Dockerfile
├── docker-compose.yml
├── docker-compose.gpu.yml
├── entrypoint.sh
├── .env.example
├── .dockerignore
├── .gitignore
├── requirements.txt
├── requirements-cpu.txt
├── taught_questions.csv
├── question_bank_topic_counts.csv
├── models/                 # add your own licensed GGUF file here if needed
├── screenshots/            # add actual screenshots from your run
└── app/                    # extracted app modules and static resources
```

## 3. Setup

### Required

- Docker Desktop / Docker Engine with Docker Compose v2.
- Python 3.11 is the baseline for the included pinned requirements.
- For FULL: NVIDIA GPU with at least 12 GB VRAM and working NVIDIA container support.
- For GPU-LITE: NVIDIA GPU with at least 4 GB VRAM.
- For CPU-LITE: at least 16 GB RAM, a compatible `.gguf` file, and the optional `llama-cpp-python` package.

### Environment file

In this folder:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Edit `.env` and set a strong `ADMIN_PASSWORD` and a long random `JWT_SECRET_KEY`. Set `DEMO_MODE=0` for a non-demo local run. The example file contains placeholders only; do not commit the real `.env`.

## 4. Run with Docker

### Automatic mode (recommended first run)

```bash
docker compose up --build -d
docker compose ps
docker compose logs -f app
```

Open `http://localhost:8000`, then review **Admin → System check** and **Admin → GPU & models**.

### GPU mode

Install NVIDIA drivers and the NVIDIA Container Toolkit (or configure Docker Desktop WSL2 GPU support). Then run:

```bash
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up --build -d
```

### Explicit modes

Set one of the following in `.env`, then rebuild/restart:

```dotenv
AI_MODE=full
# or AI_MODE=lite
# or AI_MODE=off
```

- **FULL:** at least 12 GB GPU VRAM; Qwen, NLLB, embedder and reranker use the GPU.
- **LITE-GPU:** 4–8 GB GPU VRAM; Qwen uses 4-bit NF4, embedder/reranker use CPU and translation is disabled.
- **LITE-CPU:** at least 16 GB RAM and a local GGUF model. Put the model in `models/`, set `GGUF_MODEL_PATH=/models/<your-file>.gguf` and set `INSTALL_CPU_GGUF=1` before rebuilding.
- **OFF:** no transformer models load. SQL, BM25 knowledge search and taught answers still work.

CPU-LITE build example:

```dotenv
AI_MODE=lite
INSTALL_CPU_GGUF=1
GGUF_MODEL_PATH=/models/<your-file>.gguf
```

Then rebuild:

```bash
docker compose build --no-cache
docker compose up -d
```

The team must provide its own model file and verify its licence. The provided CPU benchmark is based on Gemma 2B; the app's default GPU LLM is Qwen2.5. Use a compatible instruction-tuned GGUF model and confirm its chat template before using it for CPU-LITE.

### Operations

```bash
docker compose ps
docker compose logs -f app
docker stats
docker compose down
```

`docker compose down` preserves the named volumes. `docker compose down -v` deletes app data and the downloaded Hugging Face cache.

## 5. Question feeding — 220 rows

`taught_questions.csv` contains **220 unique question rows** in these columns: `question`, `answer`, `keywords`, `topic`. The current API importer accepts the first three fields and ignores `topic`.

| Topic | Minimum | CSV rows |
|---|---:|---:|
| Franchise agreements and fees | 25 | 25 |
| Staffing and labour rules | 25 | 25 |
| Food safety (FSSAI, HACCP) | 25 | 25 |
| Customer service | 20 | 20 |
| Inventory and supply chain | 25 | 25 |
| Marketing and ROI | 20 | 20 |
| Outlet audits | 20 | 20 |
| Finance and GST | 20 | 20 |
| App and KPI definitions | 20 | 20 |
| Why, what-if and compare (live data) | 20 | 20 |
| **Total** | **220** | **220** |

**Before importing:** review every answer. The 52 Milestone 3 rows were retained as supplied. New rows use bounded operational guidance; legal, labour, FSSAI and GST details explicitly require checking the current official rule or approved company SOP. Do not present these drafts as a legal or tax authority.

Import:

1. Sign in as Admin.
2. Open **Admin → Teach Copilot**.
3. Use **Import CSV** and select `taught_questions.csv`.
4. Confirm the taught count reaches at least 220 / 220.
5. Ask the questions again, including rephrased versions. Correct any weak or misleading response.
6. Export the actual database list from **Download taught questions (CSV)** and keep that exported file as proof of what the running app really contains.

The CSV is a starter bank; the number of rows in this file is not a measured answer rate. Imported rows must be tested.

## 6. Copilot tuning and evaluation log

Mentor acceptance target: at least 90% answer rate on the selected 200+ question test set, 20 spot checks passing, and no crashes in FULL, LITE and OFF. Do not invent the before/after score. Run the checks and fill this table with real outputs:

| Test | Before | Change made | After | Evidence |
|---|---:|---|---:|---|
| 220-question test set answer rate | NOT MEASURED | Teach validated answers; improve relevant intent/synonyms/RAG sources | NOT MEASURED | Admin → Copilot insights screenshot |
| Weak-match count | NOT MEASURED | Correct unrelated table / retrieval matches | NOT MEASURED | Test results export |
| 20 manual spot checks | NOT RUN | Correct answer formatting, citations and follow-ups | NOT RUN | Test checklist |
| FULL load time / peak memory / answer latency | NOT MEASURED | Test on actual GPU | NOT MEASURED | `docker stats` + System check |
| LITE-GPU load time / peak memory / answer latency | NOT MEASURED | Test NF4 + CPU retrieval models | NOT MEASURED | `docker stats` + System check |
| LITE-CPU load time / peak memory / answer latency | NOT MEASURED | Test provided GGUF model | NOT MEASURED | `docker stats` + answer trace |
| OFF response latency | NOT MEASURED | Verify SQL, BM25 and taught answers | NOT MEASURED | Answer trace |

The original `views_misc.py` goal was 50. This version uses `COPILOT_TAUGHT_GOAL` and defaults to 220; set it to another positive number only if your mentor changes the target.

## 7. Problems and fixes / important limitations

| Problem or limitation found in supplied code | Change / handling |
|---|---|
| GPU loader failed when CUDA was unavailable | Added hardware-aware mode selection and OFF/CPU-GGUF paths |
| No OFF mode to skip transformer startup | OFF marks model states as intentionally disabled; BM25 still works |
| No CPU GGUF path in the app | Added optional `llama-cpp-python` loader and chat streaming adapter |
| No explicit 4-bit model load in LITE | Added NF4 configuration for the Qwen model |
| Teach Copilot counter was fixed at 50 | Changed default goal to 220 and added environment override |
| RAG dense search did not use FAISS in the uploaded code | Added optional FAISS exact inner-product index, retaining NumPy fallback |
| Docker deployment checks expected Google Drive | Local/container path checks are used when Drive is not configured |
| CPU benchmark model differs from the app's default model | Kept CPU notebook as a benchmark; a compatible GGUF model must be supplied and tested separately |

### Known compromises

- GPU-LITE disables NLLB instead of loading a quantized translation model; this is a deliberate VRAM trade-off and must be disclosed in the demo.
- CPU-LITE disables NLLB, dense embedding and reranking; BM25 still retrieves knowledge-base passages.
- The package uses direct dependency pins, but transitive dependencies must be captured after the first successful installation with `pip freeze` and then checked into a lock file.
- Docker build, GPU pass-through, CPU GGUF model loading, and real answer-rate benchmarks have not been executed in this artifact-preparation environment. Verify them on your system before saying they are complete.

## 8. Screenshots to add

Place genuine screenshots in `screenshots/`. Use the filenames listed in `screenshots/README.md`. At minimum capture:

- Login, registration, profile and one refused (403) action.
- Home dashboard and franchise pages (Outlets, Inventory, Staff, Marketing, Audit, Feedback, Live map, Data Feeder).
- One run and Simulator tab for each of the eight agents.
- Proposed action, approval chain, four-eyes sign-off and audit log.
- Admin dashboard, System check, roles/access and GPU & models status.
- Teach Copilot 220 / 220 and Copilot insights.
- Copilot SQL answer, sourced RAG answer, taught answer, “I do not know” answer and translated query where translation mode is enabled.
- Knowledge base documents/chunks.
- Docker `compose ps`, image list, stats and System check for each mode you actually tested.

## 9. Safety and repository hygiene

- Never commit `.env`, tokens, passwords, database files, Hugging Face model caches or local GGUF weights.
- Use `DEMO_MODE=0` and a strong admin password outside local classroom demos.
- Demo account credentials visible in the original notebook are for demo use only; change them before any shared deployment.
- Do not describe simulated outlet data as live business data.
- Do not claim the question bank has achieved a 90% answer rate until measured.
