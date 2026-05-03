# Reviewing Results

Check processing progress, query the results database, and browse photos in the web review UI.

→ Example script: [`05_query_and_review.sh`](https://github.com/kurok/pyimgtag/blob/main/examples/05_query_and_review.sh)

## Check progress: `status`

```bash
pyimgtag status
```

**Real output:**
```
Progress: 6 / 6 (100%)
  ok:      6
  error:   0
  pending: 0
```

## Query with filters: `query`

```bash
# All results as a table
pyimgtag query --format table
```

**Real output:**
```
PATH                                                TAGS                                      CATEGORY         CLEANUP 
-----------------------------------------------------------------------------------------------------------------------
wiki-guide/examples/fixtures/blurry_screenshot.jpg  sunset, beach, ocean, waves, golden-hour  outdoor_leisure  keep    
es/docs-wiki-guide/examples/fixtures/city_walk.jpg  street, architecture, city, people        outdoor_travel   keep    
/docs-wiki-guide/examples/fixtures/home_dinner.jpg  food, dinner, candles, family             indoor_home      keep    
ocs-wiki-guide/examples/fixtures/mountain_hike.jpg  screenshot, text, blurry                  other            delete  
cs-wiki-guide/examples/fixtures/office_meeting.jpg  mountain, hiking, snow, alpine, trail     outdoor_leisure  keep    
docs-wiki-guide/examples/fixtures/sunset_beach.jpg  office, meeting, laptop, whiteboard       indoor_work      review  

6 image(s) found.
```

```bash
# Only photos flagged for deletion
pyimgtag query --cleanup delete --format table
```

**Real output:**
```
PATH                                                TAGS                                      CATEGORY         CLEANUP 
-----------------------------------------------------------------------------------------------------------------------
ocs-wiki-guide/examples/fixtures/mountain_hike.jpg  screenshot, text, blurry                  other            delete  

1 image(s) found.
```

### Query filter flags

| Flag | Values | Description |
|---|---|---|
| `--tag TAG` | substring | Filter by tag (case-insensitive substring match) |
| `--scene-category SCENE` | exact match | `indoor_home`, `indoor_work`, `outdoor_leisure`, `outdoor_travel`, `transport`, `other` |
| `--cleanup CLASS` | exact match | `keep`, `review`, `delete` |
| `--city CITY` | substring | Filter by `nearest_city` |
| `--country COUNTRY` | substring | Filter by `nearest_country` |
| `--status` | `ok`, `error` | Filter by processing status |
| `--has-text` | (flag) | Only images with detected text |
| `--no-text` | (flag) | Only images without text (mutually exclusive with `--has-text`) |
| `--format` | `table`, `json`, `paths` | Output format. `paths` prints just file paths (good for shell pipelines). |
| `--limit N` | unlimited | Max results |

> Older drafts of this page documented `--scene` / `--tone` /
> `--significance` flags — those never shipped. The current schema
> exposes only the fields above; query the raw SQLite DB if you need
> filters on `emotional_tone` or `significance`.

## Web review UI: `review`

```bash
pyimgtag review
# Open http://127.0.0.1:8765 in your browser
```

`pyimgtag review` boots the **same** unified webapp that `pyimgtag run`
exposes via the live dashboard — Review, Faces, Tags, Query, Judge,
Edit, About, plus a `/health` JSON probe. It just binds to a different
default port (`8765` instead of `8770`).

| Flag | Default | Description |
|---|---|---|
| `--host HOST` | `127.0.0.1` | Bind host |
| `--port PORT` | `8765` | Bind port |
| `--no-browser` | false | Do not auto-open the browser |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

```bash
# Custom host/port
pyimgtag review --host 0.0.0.0 --port 9000
```

You can also boot the webapp standalone — useful in CI / smoke tests:

```bash
HOST=0.0.0.0 PORT=8000 PYIMGTAG_DB=~/.cache/pyimgtag/progress.db \
    python -m pyimgtag.webapp
```
