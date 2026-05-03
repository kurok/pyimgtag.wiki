# Linux Setup

## Prerequisites

- Python 3.11 or later
- [Ollama](https://ollama.com)
- Optional: `exiftool` for EXIF writing

### Install Python 3.11+

Most modern distros ship Python 3.11+. If not, use [pyenv](https://github.com/pyenv/pyenv).

### Install exiftool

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

### Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull gemma4:e4b
```

Start Ollama as a service or run in background:
```bash
# Systemd service (installed automatically by the script above)
sudo systemctl start ollama

# Or run manually
ollama serve &
```

## Installation

```bash
# From PyPI
pip install "pyimgtag[heic]"   # includes pillow-heif for HEIC support

# From source
git clone https://github.com/kurok/pyimgtag.git
cd pyimgtag
pip install -e ".[heic,dev]"
```

## Available Features

All core features work on Linux. Apple Photos integration is not available.

| Feature | Available |
|---|---|
| Image tagging | ✅ |
| EXIF reading/writing | ✅ (with exiftool) |
| Reverse geocoding | ✅ |
| HEIC support | ✅ (via pillow-heif) |
| RAW support | ✅ (install rawpy) |
| Photo quality scoring | ✅ |
| Deduplication | ✅ |
| JSON/CSV export | ✅ |
| Apple Photos integration | ❌ |

## Use Cases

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
| `exiftool: command not found` | Install via package manager (see above) |
| HEIC files not loading | `pip install pillow-heif` |
| `Connection refused` (Ollama) | `ollama serve` or `sudo systemctl start ollama` |
| `model not found` | `ollama pull gemma4:e4b` |
| Permission denied on photos dir | `chmod +r /path/to/photos` or fix ownership |
| `--write-back` warning | Expected — Apple Photos write-back is macOS-only; use `--write-exif` instead |
