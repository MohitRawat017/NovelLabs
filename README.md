# NovelLabs

> **Turn web novels and local text chapters into audiobooks with synchronized karaoke highlighting.**

A local-first web novel reader and audiobook studio built with FastAPI, SQLite, Kokoro TTS, and React. Chapter text stays on local disk (`data/output/`), metadata and chunk timings live in SQLite (`data/app.db`), and generated `.wav` narration streams from `audio/` to a floating browser player with chunk-by-chunk synchronized highlighting.

![NovelLabs chapter reader with synchronized audio playback](demos/dark_chapterview+%20audio%20playback.png)
*Chapter reader in dark mode with synchronized text highlighting and the floating audio player.*

---

## Key Capabilities

- **Local-First Reading & Storage:** Imports folders of `.txt` chapters directly from the UI ([`Library.jsx`](web/src/pages/Library.jsx) → `POST /api/novels/import-folder`) into `data/output/` and tracks reading progress in local SQLite without duplicating full chapter text in database rows.
- **Synchronized Karaoke Playback:** Backend chunking ([`split_text_into_chunks`](src/api/routes/audio.py)) writes per-chunk start/end timestamps alongside each `.wav` file so [`ChapterReader.jsx`](web/src/pages/ChapterReader.jsx) highlights and auto-scrolls the spoken paragraph in real time.
- **Built-In Kokoro Neural TTS (Default):** Runs in-process with 28 English voices (`af_heart` default), automatic CUDA/CPU selection, pause/resume/cancel job controls, and per-chunk progress tracking.
- **Optional Zero-Shot Voice Cloning (Qwen3):** Connects to an optional local [`faster-qwen3-tts`](https://github.com/andimarafioti/faster-qwen3-tts) sidecar on port `8000` for per-novel `.wav` reference voice profiles (CUDA GPU required).
- **Light & Dark Glassmorphism UI:** React + Vite + Tailwind reader with customizable typography, theme switching, and a batch generation queue in [`NovelDetail.jsx`](web/src/pages/NovelDetail.jsx).

---

## Quickstart (Kokoro TTS — Simplest Local Setup)

Kokoro runs directly inside the FastAPI backend with no external TTS server or API keys required. First synthesis downloads [`hexgrad/Kokoro-82M`](https://huggingface.co/hexgrad/Kokoro-82M) from Hugging Face into your local cache.

### Prerequisites

- **Python 3.11 or 3.12** (`kokoro` / `spacy` / `misaki` dependencies are not supported on Python 3.13+)
- **Node.js 20.19+ on the 20.x line, or 22.12+** (required by the locked Vite version)
- **NVIDIA GPU with CUDA** recommended (`TTS_DEVICE=auto` falls back to CPU when CUDA is unavailable)

### 1. Configure and start the backend (`http://localhost:8001`)

```bash
git clone https://github.com/MohitRawat017/NovelLabs.git
cd NovelLabs

python -m venv .venv
```

Activate the virtual environment with `.\.venv\Scripts\Activate.ps1` in Windows PowerShell or `source .venv/bin/activate` on macOS or Linux. Then install the dependencies.

```bash
pip install -r requirements.txt
```

Copy [`.env.example`](.env.example) to `.env` in the repository root for local-first SQLite + Kokoro defaults (`SCRAPER_ENABLED=false`, `TTS_PROVIDER=kokoro`, `TTS_VOICE=af_heart`):

```bash
cp .env.example .env
# Windows (PowerShell): Copy-Item .env.example .env
```

Start the FastAPI server on port `8001`:

```bash
python -m uvicorn src.api.main:app --reload --port 8001
```

Verify the backend and Kokoro TTS are ready:
- API health: `http://localhost:8001/api/health` → `{"status": "healthy"}`
- TTS health: `http://localhost:8001/api/audio/health` → `"tts_available": true, "provider": "kokoro"`
- Rotating backend logs are written to `logs/backend/app.log`, `logs/backend/audio_progress.log`, and `logs/backend/errors.log`.

### 2. Start the frontend (`http://localhost:5173`)

Open a second terminal and navigate to the `NovelLabs` repository root before running these commands.

```bash
cd web
npm ci
npm run dev
```

Open **http://localhost:5173** in your browser. Both [`web/src/services/api.js`](web/src/services/api.js) and [`web/.env.example`](web/.env.example) default to `http://localhost:8001/api`, so `web/.env.local` is optional for local development.

---

## Reproducible First Demo (Import → Generate → Playback)

With `SCRAPER_ENABLED=false` in `.env`, you can verify the complete reading-to-audio pipeline locally by importing a short public-domain chapter:

### 1. Create a short public-domain sample chapter

```bash
mkdir -p sample-novel
cat > sample-novel/Chapter_0001.txt <<'EOF'
Chapter 1: Down the Rabbit-Hole
============================================================

Alice was beginning to get very tired of sitting by her sister on the bank, and of having nothing to do.

Once or twice she had peeped into the book her sister was reading, but it had no pictures or conversations in it.
EOF
```
*(Excerpt from Lewis Carroll, *Alice's Adventures in Wonderland*, 1865 — public domain.)*

### 2. Import and open in the reader

1. Open **http://localhost:5173/library** and click **Import**.
2. Select the `sample-novel` folder. The UI uploads `.txt` files to `POST /api/novels/import-folder`, stores `data/output/sample-novel/Chapter_0001.txt`, and indexes it in `data/app.db`.
3. Confirm the success banner shows `Imported 1 chapters from local folder`, then open the novel card and click **Start Reading**.

*(CLI equivalent for API verification:)*

```bash
curl -sS -X POST http://localhost:8001/api/novels/import-folder \
  -F "folder_name=sample-novel" \
  -F "title=Sample Novel" \
  -F "files=@sample-novel/Chapter_0001.txt;filename=Chapter_0001.txt"
```

### 3. Generate audio and verify synchronized playback

1. In the chapter reader (`/novel/sample-novel/chapter/1`), click the **Headphones** icon to open the floating audio player, then start generation (`POST /api/audio/generate/sample-novel/1`).
2. A successful run produces:
   - `audio/sample-novel/Chapter_0001.wav`
   - `audio/sample-novel/Chapter_0001_timing.json`
   - `GET /api/audio/status/sample-novel/1` returning `"status": "completed"` and `"timing_exists": true`
   - `GET /api/audio/timings/sample-novel/1` returning chunk start/end timestamps
3. Press **Play** in the floating player. Each paragraph highlights in sequence (`.chunk-active`) and scrolls smoothly as audio plays.

---

## How It Works

### Component Map

| Layer | Code Paths | Responsibility |
| --- | --- | --- |
| **API & Lifecycle** | [`src/api/main.py`](src/api/main.py), [`src/api/config.py`](src/api/config.py), [`src/api/database.py`](src/api/database.py) | Loads `.env`, mounts `/audio` and `/covers`, initializes SQLite tables, resets interrupted jobs on startup, and syncs `data/output/`. |
| **Import & Reader Data** | [`src/api/routes/novels.py`](src/api/routes/novels.py), [`src/api/routes/chapters.py`](src/api/routes/chapters.py) | Handles folder import (`POST /api/novels/import-folder`), library queries, and reading chapter text from `content_path`. |
| **TTS & Chunk Timing** | [`src/api/routes/audio.py`](src/api/routes/audio.py), [`src/api/services/tts_provider.py`](src/api/services/tts_provider.py) | Splits chapters into chunks (`max_length=500`), runs Kokoro/Qwen3/ElevenLabs synthesis with 0.3s inter-chunk silence, writes `.wav` + `_timing.json`, and serves `/api/audio/stream` and `/api/audio/timings`. |
| **Frontend Reader & Player** | [`web/src/pages/Library.jsx`](web/src/pages/Library.jsx), [`web/src/pages/NovelDetail.jsx`](web/src/pages/NovelDetail.jsx), [`web/src/pages/ChapterReader.jsx`](web/src/pages/ChapterReader.jsx), [`web/src/components/ui/AudioPlayer.jsx`](web/src/components/ui/AudioPlayer.jsx) | Folder import UI, batch audio queue, chapter text view with synchronized `.chunk-active` highlighting, and polling audio controls. |
| **Optional Scraper & Cloud** | [`src/api/routes/scraper.py`](src/api/routes/scraper.py), [`src/api/adapters/scraper_adapter.py`](src/api/adapters/scraper_adapter.py), [`src/api/r2_client.py`](src/api/r2_client.py) | Optional web novel adapter (`SCRAPER_ENABLED=false` by default in `.env.example`) and optional PostgreSQL + Cloudflare R2 storage. |

### Known Issue: Unpopulated Scraper Submodule (`src/SCRAPER`)

On a fresh clone, `src/SCRAPER` is tracked as an unpopulated gitlink (`160000`) without a `.gitmodules` file, so the `src/SCRAPER/` directory is empty (`src.SCRAPER.scraper` and `src/SCRAPER/requirements.txt` are missing). Local `.txt` folder imports and Kokoro/Qwen3 audiobook generation do not depend on it while `SCRAPER_ENABLED=false`; if scraping is enabled, `POST /api/scraper/*` returns HTTP `503` until `src/SCRAPER` is populated separately.

### Local File & Audio Handling

- **Chapter text:** Local imports write normalized `Chapter_NNNN.txt` files under `NOVEL_OUTPUT_DIR` (`data/output/` by default). SQLite stores `data_path` / `content_path` rather than copying chapter bodies into database rows.
- **Generated audio & timings:** Each chapter writes `Chapter_NNNN.wav` and `Chapter_NNNN_timing.json` under `AUDIO_DIR/<novel_slug>/` (`audio/<novel_slug>/`), served statically at `/audio/...` and via `/api/audio/stream/{slug}/{chapter}`, with timing rows persisted in SQLite `audio_timings`.
- **Voice profiles:** Qwen3 reference `.wav` uploads are saved locally under `TTS_VOICE_PROFILE_DIR` (`data/tts_profiles/`).

---

## Optional: Qwen3 Zero-Shot Voice Cloning

Qwen3 runs out-of-process via the sibling [`faster-qwen3-tts`](https://github.com/andimarafioti/faster-qwen3-tts) repository so the main NovelLabs environment stays lightweight.

### Runtime & Hardware Requirements

- **NVIDIA GPU with CUDA required** (PyTorch CUDA build; CPU-only PyTorch fails on CUDA graphs; ~8 GB VRAM class hardware recommended — `web/.env.example` notes ~15 min/chapter on 8 GB VRAM depending on chapter length, or ~1–3+ min on faster GPUs).
- Separate Python environment in a **sibling directory** (`../faster-qwen3-tts`), **not** inside `NovelLabs/`.

### Setup Steps

1. Clone and install `faster-qwen3-tts` next to `NovelLabs/`:

```bash
cd ..
git clone https://github.com/andimarafioti/faster-qwen3-tts.git
cd faster-qwen3-tts
python -m venv .venv
```

Activate the virtual environment with `.\.venv\Scripts\Activate.ps1` in Windows PowerShell or `source .venv/bin/activate` on macOS or Linux. Install CUDA PyTorch if needed, then install the demo dependencies.

```bash
pip install ".[demo]"
```

2. Start the Qwen3 server on port `8000`:

- **Voice cloning (`demo` mode — required for uploaded reference `.wav` profiles):**

```bash
python demo/server.py --model Qwen/Qwen3-TTS-12Hz-0.6B-Base --port 8000
```

- **Standard synthesis (`openai` mode — no custom voice cloning):**

```bash
python -m faster_qwen3_tts.examples.openai_server --model Qwen/Qwen3-TTS-12Hz-0.6B-Base --language English --port 8000
```

> Use a `Base` model (`Qwen/Qwen3-TTS-12Hz-0.6B-Base`), not a `CustomVoice` model, for reference-audio cloning in NovelLabs.

3. Update the root `NovelLabs/.env` and restart `uvicorn`:

```env
TTS_PROVIDER=qwen3
QWEN_TTS_BASE_URL=http://127.0.0.1:8000
QWEN_TTS_API_STYLE=demo   # or 'openai'
QWEN_TTS_MODEL=Qwen/Qwen3-TTS-12Hz-0.6B-Base
```

---

## Troubleshooting & Pitfalls

- **PyTorch `2.16+` / `torch.jit.script` & spaCy model errors:** [`requirements.txt`](requirements.txt) pins `torch>=2.5.0,<2.16.0` because PyTorch `2.16.0` removed `torch.jit.script` (needed by `curated-transformers`, loaded by `spacy` via `misaki`/`kokoro`). Keep your Python virtual environment activated so `misaki` can download `en_core_web_sm` on first synthesis (or install the `en_core_web_sm` wheel directly).
- **Kokoro install errors (`misaki`, `spacy`, `soundfile`):** Usually caused by running Python 3.13 or 3.14. Recreate `.venv` with **Python 3.11 or 3.12**.
- **Changed `.env` without effect:** TTS providers are loaded and cached (`@lru_cache`) in the backend. Restart `uvicorn` (or call `POST /api/audio/reset-provider`) and hard-refresh the browser (`Ctrl/Cmd + Shift + R`).
- **Qwen3 connection refused or `demo/server.py` not found:** Ensure port `8000` is running from the sibling `faster-qwen3-tts` directory, not inside `NovelLabs/`.
- **CUDA graphs require CUDA device:** Reinstall PyTorch in `faster-qwen3-tts` with the matching CUDA wheel (`--index-url`) instead of CPU-only PyTorch.
- **Corrupted Hugging Face download (`Safetensor` invalid JSON):** Remove the partial model folder under `~/.cache/huggingface/hub` and restart the server.
- **SoX warning on Windows:** Safe to ignore unless audio loading fails.

---

## UI Gallery & Voice Samples

### Light & Dark Themes

![Dark Mode Home](demos/dark_homepage.png)
![Light Mode Home](demos/light_homepage.png)

### Library, Novel Workflow & Job Queue

![Personal Library](demos/light_library.png)
![Novel Detail and Voice Workflow](demos/light_novelscrapper.png)
![Generation Job Viewer](demos/light_download_job%20viewer.png)

### Kokoro Voice Samples

- **`af_heart`** (American English Female):<br>
  <audio controls src="demos/audio_readme/kokoro/Chapter_0028.wav"></audio>
- **`bm_george`** (British English Male):<br>
  <audio controls src="demos/audio_readme/kokoro/Chapter_1497.wav"></audio>

### Qwen3 Voice Cloning Samples (`.wav` reference input → generated output)

**Demo 1**
- Reference audio:<br>
  <audio controls src="demos/audio_readme/qwen3-tts/audio1/qwen3_reference.wav"></audio>
- Generated narration:<br>
  <audio controls src="demos/audio_readme/qwen3-tts/audio1/Chapter_0023.wav"></audio>

**Demo 2**
- Reference audio:<br>
  <audio controls src="demos/audio_readme/qwen3-tts/audio2/reference2.wav"></audio>
- Generated narration:<br>
  <audio controls src="demos/audio_readme/qwen3-tts/audio2/Chapter_0079.wav"></audio>

---

## Tests

Run the offline backend test suites (`unittest` / `pytest`):

```bash
python -m unittest tests/test_backend_imports.py tests/test_local_sqlite.py tests/test_local_audio_pipeline.py tests/test_route_regressions.py tests/test_qwen_service_integration.py tests/test_elevenlabs_integration.py
```

Build the frontend bundle:

```bash
cd web && npm run build
```

*(Note: [`SETUP.md`](SETUP.md) documents an earlier standalone CLI/scraper workflow and is superseded by the web-app quickstart above.)*

## License

Licensed under the MIT License — see [`LICENSE`](LICENSE).
