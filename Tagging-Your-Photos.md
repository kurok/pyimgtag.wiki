# Tagging Your Photos

Run the AI tagger against a folder of exported images or an Apple Photos library.

→ Example scripts: [`01_basic_run.sh`](https://github.com/kurok/pyimgtag/blob/main/examples/01_basic_run.sh), [`02_date_range_export.sh`](https://github.com/kurok/pyimgtag/blob/main/examples/02_date_range_export.sh), [`03_photos_library.sh`](https://github.com/kurok/pyimgtag/blob/main/examples/03_photos_library.sh)

## Dry-run first

Always start with `--dry-run` to verify input and model response without writing to the DB.

```bash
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

## Real run (writes to DB)

```bash
pyimgtag run --input-dir ~/Pictures/exported
```

**Real output:**
```
[1/6] mountain_hike.jpg -> screenshot, text, blurry | Sachseln, Schweiz/Suisse/Svizzera/Svizra | ok
[2/6] office_meeting.jpg -> mountain, hiking, snow, alpine, trail | New York, United States | ok
[3/6] sunset_beach.jpg -> office, meeting, laptop, whiteboard | San Francisco, United States | ok
Warning: Ollama is not reachable at http://127.0.0.1:11435: 501 Server Error: Unsupported method ('GET') for url: http://127.0.0.1:11435/api/tags

--- Summary ---
  Scanned:          6
  Processed:        3
  Skipped (date):   0
  Skipped (no GPS): 0
  Skipped (no file):0
  Skipped (cached): 3
  Skipped (dedup):  0
  Model failures:   0
  Geocode failures: 0
```

## Date range filter

```bash
pyimgtag run \
  --input-dir ~/Pictures/exported \
  --date-from 2026-01-01 \
  --date-to 2026-03-31
```

## Export to JSON / CSV

```bash
pyimgtag run \
  --input-dir ~/Pictures/exported \
  --output-json results.json \
  --output-csv results.csv
```

**JSON output (first entry):**
```json
# results.json (first entry)
{
  "file_path": "/Users/yuriyr/work/pyimgtag/.worktrees/docs-wiki-guide/examples/fixtures/blurry_screenshot.jpg",
  "file_name": "blurry_screenshot.jpg",
  "source_type": "directory",
  "is_local": true,
  "image_date": null,
  "tags": [
    "sunset",
    "beach",
    "ocean",
    "waves",
    "golden-hour"
  ],
  "scene_summary": "golden hour sunset over the Pacific Ocean",
  "gps_lat": null,
  "gps_lon": null,
  "nearest_place": null,
  "nearest_city": null,
  "nearest_region": null,
  "nearest_country": null,
  "processing_status": "ok",
  "error_message": null,
  "phash": null,
  "scene_category": "outdoor_leisure",
  "emotional_tone": "positive",
  "cleanup_class": "keep",
  "has_text": false,
  "text_summary": null,
  "event_hint": "outing",
  "significance": "high"
}
```

## Apple Photos library (macOS only)

```bash
pyimgtag run \
  --photos-library ~/Pictures/Photos\ Library.photoslibrary \
  --write-back \
  --limit 50
```

`--write-back` pushes AI tags and descriptions back as Photos keywords and captions via AppleScript.

## Key flags

| Flag | Description |
|---|---|
| `--limit N` | Process at most N images |
| `--date YYYY-MM-DD` | Single date |
| `--date-from / --date-to` | Date range |
| `--dry-run` | Verbose output, no DB writes |
| `--verbose` / `-v` | Per-file details |
| `--output-json FILE` | Write results to JSON |
| `--output-csv FILE` | Write results to CSV |
| `--write-back` | Push tags to Apple Photos (macOS) |
| `--write-exif` | Embed tags in image EXIF |
| `--model NAME` | Ollama model (default: `gemma4:e4b`) |
| `--no-cache` | Skip DB, reprocess all |

→ Full flag reference: [Reference: All Flags](Reference-All-Flags)
