# macOS Setup

Step-by-step installation and first-run guide for `pyimgtag` on macOS (Apple
Silicon and Intel).

## Step 1 — Install Prerequisites

- macOS 13+ (Ventura) recommended; macOS 12 (Monterey) minimum
- Python 3.12 or later
- [Homebrew](https://brew.sh) and [Ollama](https://ollama.com)

```bash
# Install Homebrew (if needed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Ollama and exiftool
brew install ollama exiftool

# Start Ollama (or use the Ollama macOS desktop app from ollama.com/download)
brew services start ollama
```

Pull a vision model:

- **24 GB+ RAM Mac:**
  ```bash
  ollama pull gemma4:e4b
  ```
- **16 GB RAM Mac (Apple Silicon unified memory or Intel CPU, ≤ 12 GB budget):**
  ```bash
  ollama pull gemma3:4b
  ```
  > **16 GB Mac users:** On Apple Silicon, GPU and CPU share the same 16 GB
  > unified memory pool; on Intel Macs, inference runs on CPU. The default
  > `gemma4:e4b` (~9.6 GB on disk) can trigger heavy swapping. Use `gemma3:4b`
  > (or another Tier 1 model) and cap Ollama's memory limits — see the full
  > step-by-step **[16 GB RAM Model Guide](16GB-RAM-Model-Guide#step-by-step-guide-macos-16-gb-ram)**.

## Step 2 — Install `pyimgtag`

```bash
# From PyPI (recommended)
pip install "pyimgtag[all]"

# From source
git clone https://github.com/kurok/pyimgtag.git
cd pyimgtag
pip install -e ".[all,dev]"
```

The `[all]` extra includes all 11 optional runtime extras: `pillow-heif` (HEIC),
`photoscript` / `osxphotos` (Apple Photos integration), `rawpy` (RAW files),
`face-recognition` / `scikit-learn` (face management), `pyobjc-framework-Vision`
(screen OCR), `fastapi` + `uvicorn` + `jinja2` (local webapp), `pyyaml` (YAML
vocabularies), `send2trash` (`dedup --delete`), `mcp` (MCP server), and
`onnxruntime` + `tokenizers` (semantic search).

> **Face features:** `pyimgtag` downloads the dlib `.dat` model files
> automatically on first use to `~/.cache/pyimgtag/face_models/`. See
> **[Face Recognition](Face-Recognition)** for full details and air-gapped
> setup via `PYIMGTAG_FACE_MODEL_DIR`.

## Step 3 — Grant Full Disk Access *(for Apple Photos)*

Apple Photos library access requires **Full Disk Access** for your terminal app:

1. Open **System Settings** → **Privacy & Security** → **Full Disk Access**
2. Enable your terminal app (Terminal.app, iTerm2, or your IDE terminal)
3. Restart your terminal

## Step 4 — Verify Setup and Run a Dry Run

```bash
# Verify Ollama, model, exiftool, and photo source
pyimgtag preflight --input-dir ~/Pictures/exported

# Preview 5 images without writing to the DB
pyimgtag run --input-dir ~/Pictures/exported --limit 5 --dry-run

# On a 16 GB Mac:
pyimgtag run --input-dir ~/Pictures/exported \
  --model gemma3:4b --max-dim 1024 --timeout 300 --jobs 1 --no-web \
  --limit 5 --dry-run
```

## Common Use Cases

### Tag your Photos library and write back to Photos
```bash
pyimgtag run --photos-library ~/Pictures/Photos\ Library.photoslibrary \
  --write-back --limit 50
```

### Score photo quality
```bash
pyimgtag judge --photos-library ~/Pictures/Photos\ Library.photoslibrary \
  --min-score 8 --output-json ranking.json
```

The judge scale is integer 1–10 (see [Scoring Photos](Scoring-Photos)).

### Import named faces from Apple Photos
```bash
pyimgtag faces import-photos    # reads system default Photos library
# or pass --library /path/to/library.photoslibrary
```

### Process exported HEIC photos
```bash
pyimgtag run --input-dir ~/Downloads/exported --write-exif
```

## Troubleshooting

| Error | Solution |
|---|---|
| `Operation not permitted` on Photos library | Grant Full Disk Access to terminal in System Settings and restart terminal |
| `exiftool: command not found` | `brew install exiftool` |
| HEIC files not loading | `pip install pillow-heif` |
| `Ollama not running` | `brew services start ollama` or `ollama serve` |
| `model not found` | `ollama pull gemma4:e4b` (or `ollama pull gemma3:4b` on 16 GB RAM) |
| Yellow/red Memory Pressure or heavy swap on 16 GB Mac | Switch to `gemma3:4b` and set Ollama env limits — see [16 GB RAM Model Guide](16GB-RAM-Model-Guide#step-by-step-guide-macos-16-gb-ram) |
