# pyimgtag Wiki

**Tag images locally with a Gemma AI model — no cloud, no data leaves your computer.**

## Quick Start

```bash
# 1. Install Ollama and pull the model
brew install ollama          # macOS
ollama pull gemma4:e4b

# 2. Install pyimgtag
pip install pyimgtag

# 3. Verify everything is ready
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

```bash
# 4. Tag your first 20 photos (dry-run — no writes)
pyimgtag run --input-dir ~/Pictures/exported --limit 20 --dry-run --verbose
```

**Real output:**
```
[1/3] blurry_screenshot.jpg
  Path:     /Users/yuriyr/work/pyimgtag/.worktrees/docs-wiki-guide/examples/fixtures/blurry_screenshot.jpg
  Date:     (unknown)
  Tags:     sunset, beach, ocean, waves, golden-hour
  Summary:  golden hour sunset over the Pacific Ocean
  Scene:    outdoor_leisure
  Tone:     positive
  Cleanup:  keep
  Event:    outing
  Signif.:  high
  GPS:      (none)
  Location: (none)
  Status:   ok

[2/3] city_walk.jpg
  Path:     /Users/yuriyr/work/pyimgtag/.worktrees/docs-wiki-guide/examples/fixtures/city_walk.jpg
  Date:     (unknown)
  Tags:     street, architecture, city, people
  Summary:  busy Paris street with classic Haussmann buildings
  Scene:    outdoor_travel
  Tone:     neutral
  Cleanup:  keep
  Event:    travel
  Signif.:  medium
  GPS:      48.8566, 2.35219722222222
  Location: Paris, Paris, Île-de-France, France
  Status:   ok

[3/3] home_dinner.jpg
  Path:     /Users/yuriyr/work/pyimgtag/.worktrees/docs-wiki-guide/examples/fixtures/home_dinner.jpg
  Date:     (unknown)
  Tags:     food, dinner, candles, family
  Summary:  family dinner with candles on a wooden table
  Scene:    indoor_home
  Tone:     positive
  Cleanup:  keep
  Event:    gathering
  Signif.:  high
  GPS:      51.5073972222222, -0.1278
  Location: City of Westminster, England, United Kingdom
  Status:   ok

Warning: Ollama is not reachable at http://127.0.0.1:11435: 501 Server Error: Unsupported method ('GET') for url: http://127.0.0.1:11435/api/tags

--- Summary ---
  Scanned:          6
  Processed:        3
  Skipped (date):   0
  Skipped (no GPS): 0
  Skipped (no file):0
  Skipped (cached): 0
  Skipped (dedup):  0
  Model failures:   0
  Geocode failures: 0
```

## Prerequisites

| Requirement | Install |
|---|---|
| Python 3.11+ | `pyenv install 3.12` |
| Ollama | https://ollama.ai |
| Gemma model | `ollama pull gemma4:e4b` |
| exiftool *(optional)* | `brew install exiftool` |
| pillow-heif *(optional, HEIC)* | `pip install pillow-heif` |
| rawpy *(optional, RAW)* | `pip install pyimgtag[raw]` |

## Pages

- [Tagging Your Photos](Tagging-Your-Photos) — `run` in all its forms
- [Reviewing Results](Reviewing-Results) — `status`, `query`, `review` web UI
- [Managing Your Library](Managing-Your-Library) — `reprocess`, `cleanup`, `tags`
- [Face Recognition](Face-Recognition) — `faces scan/cluster/review/apply`
- [Advanced Topics](Advanced-Topics) — RAW, HEIC, dedup, geocoding, EXIF write
- [Reference: All Flags](Reference-All-Flags) — complete flag reference
- [Reference: Output Schema](Reference-Output-Schema) — all JSON/CSV fields
- [Troubleshooting & Preflight](Troubleshooting-and-Preflight) — `preflight`, common errors

## Example Scripts

Runnable scripts for every use case live in [`examples/`](https://github.com/kurok/pyimgtag/tree/main/examples).
