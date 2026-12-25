# Windows Setup

Step-by-step installation and first-run guide for `pyimgtag` on Windows 10/11.

## Step 1 — Install Prerequisites

### 1. Python 3.12+

Download and install Python 3.12+ from [python.org](https://www.python.org/downloads/)
and **check "Add Python to PATH"** during installation.

### 2. exiftool *(optional, needed for `--write-exif` and RAW/HEIC EXIF)*

**Option A — winget:**
```powershell
winget install OliverBetz.ExifTool
```

**Option B — Chocolatey:**
```powershell
choco install exiftool
```

**Option C — Manual:**
1. Download from [exiftool.org](https://exiftool.org)
2. Rename `exiftool(-k).exe` to `exiftool.exe`
3. Place in a folder on your `PATH` (e.g. `C:\Windows\System32`)

### 3. Ollama and a Vision Model

1. Download and run the Ollama installer from [ollama.com/download/windows](https://ollama.com/download/windows).
2. Ollama starts automatically as a system tray application.
3. Pull a vision model:

- **24 GB+ RAM or dedicated GPU (12 GB+ VRAM):**
  ```powershell
  ollama pull gemma4:e4b
  ```
- **16 GB total RAM on CPU (≤ 12 GB budget for Ollama + `pyimgtag`):**
  ```powershell
  ollama pull gemma3:4b
  ```
  > **16 GB RAM CPU users:** The default `gemma4:e4b` (~9.6 GB on disk) is too
  > tight on 16 GB Windows PCs. Set Ollama's User environment limits
  > (`OLLAMA_NUM_PARALLEL=1`, `OLLAMA_MAX_LOADED_MODELS=1`,
  > `OLLAMA_CONTEXT_LENGTH=4096`), restart Ollama from the system tray, and
  > pass `--model gemma3:4b --jobs 1 --timeout 300 --no-web`. See the full
  > step-by-step **[16 GB RAM Model Guide](16GB-RAM-Model-Guide#step-by-step-guide-windows-16-gb-ram-cpu)**
  > for all usable models, PowerShell commands, and live RAM verification.

## Step 2 — Install `pyimgtag`

```powershell
# From PyPI (recommended; includes pillow-heif for HEIC support)
pip install "pyimgtag[heic]"

# Add RAW support if needed
pip install "pyimgtag[heic,raw]"

# From source
git clone https://github.com/kurok/pyimgtag.git
cd pyimgtag
pip install -e ".[heic,dev]"
```

*(If you also want `[face]` clustering, install CMake and Visual Studio Build
Tools with C++ first so `dlib` can compile.)*

## Step 3 — Verify Setup with Preflight

```powershell
# Default model (gemma4:e4b)
pyimgtag preflight --input-dir "C:\Users\Me\Pictures\exported"

# Or with a 16 GB CPU model
pyimgtag preflight --model gemma3:4b --input-dir "C:\Users\Me\Pictures\exported"
```

## Step 4 — Run Your First Dry Run

```powershell
# Preview 5 images without writing to the DB
pyimgtag run --input-dir "C:\Users\Me\Pictures\exported" --limit 5 --dry-run

# On 16 GB CPU:
pyimgtag run --input-dir "C:\Users\Me\Pictures\exported" `
  --model gemma3:4b --max-dim 1024 --timeout 300 --jobs 1 --no-web `
  --limit 5 --dry-run
```

## Available Features

Same as Linux — all core features work on Windows. Apple Photos integration is
not available.

## Common Use Cases

### Tag photos in a folder
```powershell
pyimgtag run --input-dir "C:\Users\Me\Pictures\exported" --output-json results.json
```

### Score photo quality
```powershell
pyimgtag judge --input-dir "C:\Users\Me\Pictures\exported" --min-score 7
```

The judge scale is integer 1–10 (see [Scoring Photos](Scoring-Photos)).

### Check processing status
```powershell
pyimgtag status
```

### Export with EXIF write-back
```powershell
pyimgtag run --input-dir "C:\Users\Me\Pictures" --write-exif --output-json tags.json
```

> **Tip:** Always quote paths containing spaces.

## Troubleshooting

| Error | Solution |
|---|---|
| `'pyimgtag' is not recognized` | Python Scripts folder not in PATH; reinstall Python with "Add to PATH" |
| `exiftool: not found` | Add exiftool to PATH (see Step 1) |
| HEIC files not loading | `pip install pillow-heif` |
| `Connection refused` (Ollama) | Start Ollama from system tray or run `ollama serve` |
| `model not found` | `ollama pull gemma4:e4b` (or `ollama pull gemma3:4b` on 16 GB RAM) |
| Out of memory / disk thrashing / 120s timeout on 16 GB CPU | Switch to `gemma3:4b`, cap Ollama env vars, and raise `--timeout 300` — see [16 GB RAM Model Guide](16GB-RAM-Model-Guide#step-by-step-guide-windows-16-gb-ram-cpu) |
| Long path errors | Run in PowerShell as admin: `Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name "LongPathsEnabled" -Value 1` |
| SSL errors on install | `pip install --trusted-host pypi.org --trusted-host files.pythonhosted.org pyimgtag` |
