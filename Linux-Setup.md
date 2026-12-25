# Linux Setup

Step-by-step installation and first-run guide for `pyimgtag` on Linux.

## Step 1 — Install Prerequisites

### 1. Python 3.12+

Check your Python version (`python3 --version`). Most current distros ship
Python 3.12+; if yours is older, install 3.12+ via your distro packages or
[pyenv](https://github.com/pyenv/pyenv).

### 2. exiftool *(optional, needed for `--write-exif` and RAW/HEIC EXIF)*

```bash
# Ubuntu / Debian
sudo apt-get install libimage-exiftool-perl

# Fedora / RHEL / CentOS
sudo dnf install perl-Image-ExifTool

# Arch Linux
sudo pacman -S perl-image-exiftool

# openSUSE
sudo zypper install perl-Image-ExifTool
```

### 3. Ollama and a Vision Model

```bash
curl -fsSL https://ollama.com/install.sh | sh

# Start Ollama as a systemd service (installed automatically by the script above)
sudo systemctl enable --now ollama

# Or run manually in a terminal:
# ollama serve
```

Pull a vision model:

- **24 GB+ RAM or dedicated GPU (12 GB+ VRAM):**
  ```bash
  ollama pull gemma4:e4b
  ```
- **16 GB total RAM on CPU (≤ 12 GB budget for Ollama + `pyimgtag`):**
  ```bash
  ollama pull gemma3:4b
  ```
  > **16 GB RAM CPU users:** Configure Ollama's systemd memory limits
  > (`OLLAMA_NUM_PARALLEL=1`, `OLLAMA_MAX_LOADED_MODELS=1`,
  > `OLLAMA_CONTEXT_LENGTH=4096`) and pass `--model gemma3:4b --jobs 1 --timeout 300 --no-web`.
  > See the full step-by-step **[16 GB RAM Model Guide](16GB-RAM-Model-Guide#step-by-step-guide-linux-16-gb-ram-cpu)**
  > for all usable models, systemd override commands, and live RAM verification.

## Step 2 — Install `pyimgtag`

```bash
# From PyPI (recommended; includes pillow-heif for HEIC support)
pip install "pyimgtag[heic]"

# Add RAW support if needed
pip install "pyimgtag[heic,raw]"

# From source
git clone https://github.com/kurok/pyimgtag.git
cd pyimgtag
pip install -e ".[heic,dev]"
```

*(If you also want `[face]` clustering, install CMake and a C++ compiler first
so `dlib` can build, e.g., `sudo apt-get install build-essential cmake`.)*

## Step 3 — Verify Setup with Preflight

```bash
# Default model (gemma4:e4b)
pyimgtag preflight --input-dir ~/Pictures/exported

# Or with a 16 GB CPU model
pyimgtag preflight --model gemma3:4b --input-dir ~/Pictures/exported
```

## Step 4 — Run Your First Dry Run

```bash
# Preview 5 images without writing to the DB
pyimgtag run --input-dir ~/Pictures/exported --limit 5 --dry-run

# On 16 GB CPU:
pyimgtag run --input-dir ~/Pictures/exported \
  --model gemma3:4b --max-dim 1024 --timeout 300 --jobs 1 --no-web \
  --limit 5 --dry-run
```

## Available Features

All core features work on Linux. Apple Photos integration is not available.

| Feature | Available |
|---|---|
| Image tagging | ✅ |
| EXIF reading/writing | ✅ (with exiftool) |
| Reverse geocoding | ✅ |
| HEIC support | ✅ (via pillow-heif) |
| RAW support | ✅ (`[raw]` extra / `rawpy`) |
| Photo quality scoring (`judge`) | ✅ |
| Deduplication (`dedup`) | ✅ |
| Semantic search (`index` / `search`) | ✅ (`[search]` extra) |
| JSON/CSV export | ✅ |
| Apple Photos integration | ❌ |

## Common Use Cases

### Tag an exported photo directory
```bash
pyimgtag run --input-dir ~/Pictures/exported --output-json results.json
```

### Tag with EXIF write-back
```bash
pyimgtag run --input-dir ~/Pictures/exported --write-exif
```

### Score photo quality and export ranking
```bash
pyimgtag judge --input-dir ~/Pictures/exported \
  --min-score 7 --output-json ranking.json
```

The judge scale is integer 1–10 (see [Scoring Photos](Scoring-Photos)).

### Process a specific date range
```bash
pyimgtag run --input-dir ~/Pictures/exported \
  --date-from 2026-01-01 --date-to 2026-03-31 \
  --output-json q1_results.json
```

## Troubleshooting

| Error | Solution |
|---|---|
| `exiftool: command not found` | Install via package manager (see Step 1) |
| HEIC files not loading | `pip install pillow-heif` |
| `Connection refused` (Ollama) | `ollama serve` or `sudo systemctl start ollama` |
| `model not found` | `ollama pull gemma4:e4b` (or `ollama pull gemma3:4b` on 16 GB RAM) |
| Out of memory / heavy swap on 16 GB RAM | Switch to `gemma3:4b` and set systemd limits — see [16 GB RAM Model Guide](16GB-RAM-Model-Guide#step-by-step-guide-linux-16-gb-ram-cpu) |
| Permission denied on photos dir | `chmod +r /path/to/photos` or fix ownership |
| `--write-back` warning | Expected — Apple Photos write-back is macOS-only; use `--write-exif` instead |
