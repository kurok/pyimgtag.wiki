# Windows Setup

## Prerequisites

- Windows 10 (version 1903+) or Windows 11
- Python 3.11+ from [python.org](https://python.org) — **check "Add Python to PATH"** during installation
- [Ollama for Windows](https://ollama.com/download/windows)
- Optional: `exiftool` for EXIF writing

### Install exiftool

**Option A — Chocolatey:**
```powershell
choco install exiftool
```

**Option B — winget:**
```powershell
winget install OliverBetz.ExifTool
```

**Option C — Manual:**
1. Download from [exiftool.org](https://exiftool.org)
2. Rename `exiftool(-k).exe` to `exiftool.exe`
3. Place in a folder on your `PATH` (e.g. `C:\Windows\System32`)

### Install and start Ollama

1. Download and run the Ollama installer from [ollama.com/download/windows](https://ollama.com/download/windows)
2. Ollama starts automatically as a system tray application
3. Pull the model:
```powershell
ollama pull gemma4:e4b
```

## Installation

```powershell
# From PyPI
pip install "pyimgtag[heic]"

# From source
git clone https://github.com/kurok/pyimgtag.git
cd pyimgtag
pip install -e ".[heic,dev]"
```

## Available Features

Same as Linux — all core features work on Windows. Apple Photos integration is not available.

## Use Cases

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
| `exiftool: not found` | Add exiftool to PATH (see installation options above) |
| HEIC files not loading | `pip install pillow-heif` |
| `Connection refused` (Ollama) | Start Ollama from system tray or run `ollama serve` |
| `model not found` | `ollama pull gemma4:e4b` |
| Long path errors | Run in PowerShell as admin: `Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name "LongPathsEnabled" -Value 1` |
| SSL errors on install | `pip install --trusted-host pypi.org --trusted-host files.pythonhosted.org pyimgtag` |
