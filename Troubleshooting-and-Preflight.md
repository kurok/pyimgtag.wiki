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
  [FAIL] Ollama is not reachable at http://127.0.0.1:11435: 501 Server Error: Unsupported method ('GET') for url: http://127.0.0.1:11435/api/tags
  [FAIL] Cannot check model: Ollama not reachable
  [PASS] exiftool 12.62 is installed
  [PASS] Directory accessible (7 files)
```

Preflight checks:
- Ollama is reachable at the configured URL
- The specified model is pulled and responds
- The input path exists and contains supported image files

## Common errors

### `Ollama request failed: Connection refused`

Ollama is not running. Start it:
```bash
ollama serve
# or on macOS: open the Ollama app
```

### `model not found: gemma4:e4b`

Pull the model:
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
1. A larger model: `--model gemma4:e12b`
2. Reduce `--max-dim` to send a smaller image: `--max-dim 640`
3. Increase timeout: `--timeout 300`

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
