# macOS Setup

## Prerequisites

- macOS 13+ (Ventura) recommended; macOS 12 (Monterey) minimum
- Python 3.11 or later
- [Ollama](https://ollama.com) installed

```bash
# Install Homebrew (if needed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Ollama and exiftool
brew install ollama exiftool

# Pull the Gemma model
ollama pull gemma4:e4b
```

## Installation

```bash
# From PyPI (recommended)
pip install "pyimgtag[all]"

# From source
git clone https://github.com/kurok/pyimgtag.git
cd pyimgtag
pip install -e ".[all,dev]"
```

The `[all]` extra includes: `pillow-heif` (HEIC), `photoscript` (Photos
integration), `rawpy` (RAW files), `face-recognition` (face management),
`fastapi` + `uvicorn` (review / faces UI).

> **Face features need a second install step.** `face_recognition_models`
> only lives on git, so the `[face]` and `[all]` extras can't pull it in
> automatically:
>
> ```bash
> python -m pip install \
>     "face_recognition_models @ git+https://github.com/ageitgey/face_recognition_models"
> ```
>
> The `[face]` / `[all]` extras pin `setuptools>=68.0,<81` so
> `pkg_resources` keeps working. See **[Face Recognition](Face-Recognition)**
> for full details.

## Permissions

Apple Photos library access requires **Full Disk Access** for your terminal app:

1. Open **System Settings** → **Privacy & Security** → **Full Disk Access**
2. Add your terminal app (Terminal.app or iTerm2)
3. Re-run pyimgtag

## Use Cases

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
# or pass --photos-library /path/to/library.photoslibrary
```

### Process exported HEIC photos
```bash
pyimgtag run --input-dir ~/Downloads/exported --write-exif
```

## Troubleshooting

| Error | Solution |
|---|---|
| `Operation not permitted` on Photos library | Grant Full Disk Access to terminal in System Settings |
| `exiftool: command not found` | `brew install exiftool` |
| HEIC files not loading | `pip install pillow-heif` |
| `Ollama not running` | `brew services start ollama` or `ollama serve` |
| `model not found` | `ollama pull gemma4:e4b` |
