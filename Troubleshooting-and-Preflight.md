# Troubleshooting & Preflight

Verify prerequisites, diagnose common errors, and recover from failures.

## Run preflight first

Always run `preflight` before a large batch to catch problems early:

```bash
pyimgtag preflight --input-dir ~/Pictures/exported
```

**Real output:**
```
Preflight checks:
  [PASS] Ollama: Ollama is running (1 models available)
  [PASS] Ollama model: Model 'gemma4:e4b' is available
  [PASS] exiftool: exiftool 12.76 is installed
  [PASS] ffmpeg (video): ffmpeg version 7.1
  [PASS] Directory: Directory accessible (6 files)
```

Preflight checks:
- **Required (`[FAIL]` exits 1):** Ollama reachability, pulled model availability, and source path accessibility (`--input-dir` / `--photos-library`)
- **Optional (`[WARN]` does not fail preflight):** `exiftool` (needed for `--write-exif` and RAW/HEIC EXIF) and `ffmpeg`/`ffprobe` (needed for `--include-video`)

## Common errors

### `Ollama request failed: Connection refused`

Ollama is not running. Start it:
```bash
ollama serve
# or on macOS: open the Ollama app
```

### `model 'gemma4:e4b' is not pulled. Run 'ollama pull gemma4:e4b'.`

Pull the model (or pull `gemma3:4b` on 16 GB RAM machines — see [16 GB RAM Model Guide](16GB-RAM-Model-Guide)):
```bash
ollama pull gemma4:e4b
```

### `Image load failed: cannot identify image file`

The file is corrupt or an unsupported format. Check:
```bash
file /path/to/image.jpg
```

For HEIC: install `pillow-heif`:
```bash
pip install pillow-heif
```

For RAW: install the raw extra:
```bash
pip install pyimgtag[raw]
```

### `Response parse failed: Could not parse JSON`

The model returned unexpected output. Try:
1. A more capable model (e.g., `--model gemma3:12b` on 24 GB+ RAM, or `--model gemma3:4b` / `--model qwen3-vl:4b` on 16 GB RAM)
2. Reduce `--max-dim` to send a smaller image: `--max-dim 768`
3. Increase timeout: `--timeout 300`
4. Inspect raw replies by setting `PYIMGTAG_PARSE_ERROR_LOG=/tmp/parse-errors.log`

### Coverage is low / many `error` entries

```bash
# Check how many errors
pyimgtag status

# Reset errors and retry
pyimgtag reprocess --status error
pyimgtag run --input-dir ~/Pictures/exported
```

### HEIC EXIF not reading GPS

Install exiftool (more reliable than Pillow for HEIC):
```bash
brew install exiftool        # macOS
sudo apt install libimage-exiftool-perl   # Linux
```

## DB path

The default DB is `~/.cache/pyimgtag/progress.db`. Pass `--db /custom/path.db` to use a different location (useful for multiple separate photo libraries).

## Reset everything

```bash
# Wipe and start fresh (keeps images, deletes all tags/progress)
rm ~/.cache/pyimgtag/progress.db
pyimgtag run --input-dir ~/Pictures/exported
```
