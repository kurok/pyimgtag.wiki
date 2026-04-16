# Reference: Output Schema

Fields produced by `pyimgtag run` in JSON (`--output-json`) and CSV (`--output-csv`) output.

## Full field list

| Field | Type | Description |
|---|---|---|
| `file_path` | string | Absolute path to the image file |
| `file_name` | string | Filename only |
| `source_type` | string | `directory` or `photos_library` |
| `image_date` | string (ISO 8601) | EXIF date or file modification date |
| `tags` | list[string] | 1–5 AI-generated descriptive tags |
| `scene_summary` | string | Short scene description from the model |
| `scene_category` | string | `indoor_home`, `indoor_work`, `outdoor_leisure`, `outdoor_travel`, `transport`, `other` |
| `emotional_tone` | string | `positive`, `neutral`, `negative`, `mixed` |
| `cleanup_class` | string | `keep`, `review`, `delete` |
| `has_text` | bool | Whether the image contains readable text |
| `text_summary` | string\|null | Extracted text summary (set when `has_text` is true) |
| `event_hint` | string | `outing`, `gathering`, `work`, `travel`, `daily`, `other` |
| `significance` | string | `high`, `medium`, `low` |
| `gps_lat` | float\|null | EXIF GPS latitude |
| `gps_lon` | float\|null | EXIF GPS longitude |
| `nearest_place` | string\|null | Village / town / suburb from Nominatim |
| `nearest_city` | string\|null | City |
| `nearest_region` | string\|null | State / region |
| `nearest_country` | string\|null | Country |
| `processing_status` | string | `ok` or `error` |
| `error_message` | string\|null | Error details if `processing_status` is `error` |
| `phash` | string\|null | Perceptual hash hex (set when `--dedup` is used) |

## Example JSON entry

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

## Notes

- `tags` are lowercase, hyphen-separated, max 5 per image.
- `image_date` falls back to file modification time when EXIF date is absent.
- `gps_*` and `nearest_*` fields are `null` for images without GPS EXIF data.
- `phash` is only present when the run used `--dedup`.
