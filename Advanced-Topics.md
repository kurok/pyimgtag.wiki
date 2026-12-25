# Advanced Topics

RAW files, HEIC, deduplication, geocoding, EXIF writing, and cross-platform usage.

→ Example scripts: [`04_linux_windows.sh`](https://github.com/kurok/pyimgtag/blob/main/examples/04_linux_windows.sh), [`09_raw_heic.sh`](https://github.com/kurok/pyimgtag/blob/main/examples/09_raw_heic.sh), [`10_dedup_and_reprocess.sh`](https://github.com/kurok/pyimgtag/blob/main/examples/10_dedup_and_reprocess.sh)

## RAW files (CR2, NEF, ARW, DNG)

```bash
pip install pyimgtag[raw]   # installs rawpy

pyimgtag run \
  --input-dir ~/Pictures/raw \
  --extensions cr2,nef,arw,dng \
  --verbose
```

RAW files are converted to JPEG in memory before being sent to the model. The original file is never modified.

## HEIC (iPhone photos)

```bash
pip install pillow-heif      # HEIC decoding
brew install exiftool        # reliable HEIC EXIF (macOS)

pyimgtag run \
  --input-dir ~/Pictures/iphone \
  --extensions heic
```

`exiftool` is used as the primary EXIF reader for HEIC; Pillow is the fallback.

## Perceptual deduplication

Skip visually similar images:

```bash
pyimgtag run \
  --input-dir ~/Pictures/exported \
  --dedup \
  --dedup-threshold 5   # Hamming distance (lower = stricter)
```

**Real output:**
```
Computing perceptual hashes...
Found 1 duplicate group (5 images skipped, keeping 1 per group)
[1/1] blurry_screenshot.jpg -> screenshot, text, blurry | ok

--- Summary ---
  Scanned:          6
  Processed:        1
  Skipped (date):   0
  Skipped (no GPS): 0
  Skipped (no file):0
  Skipped (cached): 0
  Skipped (dedup):  5
  Model failures:   0
  Geocode failures: 0
```

## EXIF writing

Embed AI-generated tags and descriptions back into image files:

```bash
pyimgtag run \
  --input-dir ~/Pictures/exported \
  --write-exif
```

Requires `exiftool` installed. Writes `Description`, `Keywords`, and other
fields.

| Flag | Default | Description |
|---|---|---|
| `--write-exif` | false | Write keywords and description to EXIF |
| `--sidecar-only` | false | Write to an XMP sidecar instead of modifying the original |
| `--hierarchical-keywords` | false | Also write Lightroom / digiKam hierarchical XMP trees (`Places\|...`, `Tags\|...`, `People\|...`, `Events\|...`) |
| `--write-rating` | false | Map any stored 1–10 judge score onto XMP 1–5 star ratings |
| `--metadata-format auto\|xmp\|iptc\|exif` | `auto` | Underlying tag set; `auto` picks the most compatible per file type |

## Reverse geocoding

pyimgtag reads GPS coordinates from EXIF and resolves them to city/country via OpenStreetMap Nominatim. Results are cached at `~/.cache/pyimgtag/` (rounded to ~1 km). Nominatim rate limit: 1 request/second.

To skip photos without GPS:

```bash
pyimgtag run --input-dir ~/Pictures/exported --skip-no-gps
```

## Cross-platform (Linux / Windows)

All core features — tagging, EXIF write-back, geocoding, judge, dedup, semantic
search, face clustering/reference matching, events, and the local webapp — work
on Linux and Windows. Only Apple Photos integration (`--photos-library`,
`--write-back`, `faces import-photos`, `events apply --photos-albums`, `/edit`)
and Apple Vision screen OCR (`faces capture-names`) are macOS-only:

```bash
pyimgtag run \
  --input-dir /mnt/photos \
  --output-json results.json \
  --write-exif
```

On Windows, use PowerShell, WSL, or Git Bash. `--write-back` warns and skips
gracefully on non-macOS. See [16 GB RAM Model Guide](16GB-RAM-Model-Guide) if
running on CPU with 16 GB total RAM.

## Custom model / Ollama URL

```bash
# Remote Ollama instance (e.g. a GPU server on your LAN)
pyimgtag run \
  --input-dir ~/Pictures \
  --ollama-url http://192.168.1.10:11434 \
  --model gemma3:12b
```
