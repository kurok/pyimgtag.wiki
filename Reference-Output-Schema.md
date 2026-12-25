# Reference: Output Schema

Fields produced by `pyimgtag run` in JSON (`--output-json`), JSONL (`--jsonl-stdout`), and CSV (`--output-csv`) output.

## Full field list

| Field | Type | Description |
|---|---|---|
| `file_path` | string | Absolute path to the media file |
| `file_name` | string | Filename only |
| `source_type` | string | `directory` or `photos_library` |
| `is_local` | bool | Whether the original file is available locally |
| `media_type` | string | `image` or `video` |
| `duration_sec` | float\|null | Clip duration in seconds (`null` for still images) |
| `image_date` | string\|null | EXIF capture date (`YYYY-MM-DD HH:MM:SS`); `null` when absent (file creation/modification time is never used) |
| `tags` | list[string] | 1–5 lowercase AI-generated descriptive tags |
| `scene_summary` | string\|null | One-sentence scene description from the model |
| `scene_category` | string\|null | `indoor_home`, `indoor_work`, `outdoor_leisure`, `outdoor_travel`, `transport`, `other` |
| `emotional_tone` | string\|null | `positive`, `neutral`, `negative`, `mixed` |
| `cleanup_class` | string\|null | `keep`, `review`, `delete` |
| `has_text` | bool | Whether the image contains readable text |
| `text_summary` | string\|null | Extracted text summary (set when `has_text` is true) |
| `event_hint` | string\|null | `outing`, `gathering`, `work`, `travel`, `daily`, `other` |
| `significance` | string\|null | `high`, `medium`, `low` |
| `gps_lat` | float\|null | EXIF GPS latitude |
| `gps_lon` | float\|null | EXIF GPS longitude |
| `nearest_place` | string\|null | Village / town / suburb from Nominatim |
| `nearest_city` | string\|null | City |
| `nearest_region` | string\|null | State / region |
| `nearest_country` | string\|null | Country |
| `nearest_country_code` | string\|null | ISO 3166-1 alpha-2 country code, lowercase (e.g. `us`, `ch`) |
| `processing_status` | string | `ok` or `error` |
| `error_message` | string\|null | Error details if `processing_status` is `error` |
| `phash` | string\|null | Perceptual hash hex (set when `--dedup` is used) |

## Example JSON entry

```json
{
  "file_path": "/Users/you/Pictures/exported/sunset_beach.jpg",
  "file_name": "sunset_beach.jpg",
  "source_type": "directory",
  "is_local": true,
  "media_type": "image",
  "duration_sec": null,
  "image_date": "2026-04-01 18:42:10",
  "tags": [
    "sunset",
    "beach",
    "ocean",
    "waves",
    "golden hour"
  ],
  "scene_summary": "Golden hour sunset over the Pacific Ocean.",
  "gps_lat": 37.7749,
  "gps_lon": -122.4194,
  "nearest_place": null,
  "nearest_city": "San Francisco",
  "nearest_region": "California",
  "nearest_country": "United States",
  "nearest_country_code": "us",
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

- `tags` are lowercased, stripped, de-duplicated, and capped at 5 per image (spaces in noun phrases are preserved).
- `image_date` comes strictly from EXIF/media metadata and is `null` when absent — filesystem creation/modification timestamps are never substituted.
- `gps_*` and `nearest_*` fields are `null` for images without GPS EXIF data.
- `phash` is populated when `--dedup` is enabled (or after `pyimgtag dedup scan`).
