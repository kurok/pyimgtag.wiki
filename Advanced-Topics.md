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
[1/6] blurry_screenshot.jpg -> sunset, beach, ocean, waves, golden-hour | ok
Warning: Ollama is not reachable at http://127.0.0.1:11435: 501 Server Error: Unsupported method ('GET') for url: http://127.0.0.1:11435/api/tags
Computing perceptual hashes...
Found 1 duplicate groups (5 images skipped, keeping 1 per group)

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
| `--metadata-format auto\|xmp\|iptc\|exif` | `auto` | Underlying tag set; `auto` picks the most compatible per file type |

## Reverse geocoding

pyimgtag reads GPS coordinates from EXIF and resolves them to city/country via OpenStreetMap Nominatim. Results are cached at `~/.cache/pyimgtag/` (rounded to ~1 km). Nominatim rate limit: 1 request/second.

To skip photos without GPS:

```bash
pyimgtag run --input-dir ~/Pictures/exported --skip-no-gps
```

## Cross-platform (Linux / Windows)

All features except Apple Photos write-back work on Linux and Windows:

```bash
pyimgtag run \
  --input-dir /mnt/photos \
  --output-json results.json \
  --write-exif
```

On Windows, use WSL or Git Bash. `--write-back` will warn and skip gracefully on non-macOS.

## Custom model / Ollama URL

```bash
# Remote Ollama instance
pyimgtag run \
  --input-dir ~/Pictures \
  --ollama-url http://192.168.1.10:11434 \
  --model gemma4:e12b
```
