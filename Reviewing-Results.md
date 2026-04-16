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
| `--scene` | `indoor_home`, `indoor_work`, `outdoor_leisure`, `outdoor_travel`, `transport`, `other` | Filter by scene category |
| `--tone` | `positive`, `neutral`, `negative`, `mixed` | Filter by emotional tone |
| `--cleanup` | `keep`, `review`, `delete` | Filter by cleanup class |
| `--significance` | `high`, `medium`, `low` | Filter by significance |
| `--has-text` | (flag) | Only images with detected text |
| `--no-text` | (flag) | Only images without text |
| `--format` | `table`, `json`, `csv` | Output format |

## Web review UI: `review`

```bash
pyimgtag review
# Open http://127.0.0.1:8765 in your browser
```

The review server lets you browse tagged photos in a browser, filter by tag/scene/tone, and flag photos for deletion. Press `Ctrl-C` to stop.

```bash
# Custom host/port
pyimgtag review --host 0.0.0.0 --port 9000
```
