# Reference: All Flags

Complete flag reference for every pyimgtag subcommand, generated against
**v0.13.3**. The canonical source is `pyimgtag <subcommand> --help` —
this page mirrors that output for offline reference.

## Top-level

```
pyimgtag {run,status,reprocess,preflight,cleanup,review,faces,query,judge,tags}
```

`pyimgtag --version` prints the installed version. Set
`PYIMGTAG_NO_UPDATE_CHECK=1` to skip the PyPI update check on every
invocation.

## `pyimgtag run`

| Flag | Default | Description |
|---|---|---|
| `--input-dir PATH` | — | Exported image folder |
| `--photos-library PATH` | — | Apple Photos library (macOS only) |
| `--backend ollama\|anthropic\|openai\|gemini` | `ollama` (env: `PYIMGTAG_BACKEND`) | Vision-model backend |
| `--model NAME` | backend default | `gemma4:e4b` / `claude-sonnet-4-6` / `gpt-4o-mini` / `gemini-1.5-flash` |
| `--ollama-url URL` | `http://localhost:11434` (env: `OLLAMA_URL`) | Ollama base URL (used when `--backend=ollama`) |
| `--api-base URL` | provider default | Override the cloud-API base URL (anthropic / openai / gemini) |
| `--api-key KEY` | env var | Cloud-API key. Defaults to the provider's conventional env var. |
| `--max-dim N` | `1280` | Max image dimension sent to model |
| `--timeout N` | `120` | Model request timeout (seconds) |
| `--limit N` | unlimited | Max images to process |
| `--date YYYY-MM-DD` | — | Single date filter |
| `--date-from YYYY-MM-DD` | — | Start of date range |
| `--date-to YYYY-MM-DD` | — | End of date range |
| `--extensions EXT,...` | `jpg,jpeg,heic,png` | File types (e.g. add `cr2,nef,arw,dng,raf,orf,rw2` for RAW) |
| `--skip-no-gps` | false | Skip images without GPS data |
| `--dry-run` | false | Read-only, no DB writes |
| `--output-json FILE` | — | Write results to JSON |
| `--output-csv FILE` | — | Write results to CSV |
| `--jsonl-stdout` | false | JSONL output to stdout |
| `--verbose` / `-v` | false | Verbose per-file output |
| `--cache-dir PATH` | `~/.cache/pyimgtag` | Geocoding cache directory |
| `--dedup` | false | Skip duplicates via perceptual hash |
| `--dedup-threshold N` | `5` | Hamming distance threshold |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |
| `--no-cache` | false | Skip DB, reprocess all |
| `--skip-if-tagged` | false | Skip Ollama for photos already keyword-tagged in Photos (`--photos-library` only) |
| `--resume-from-db` | false | Reuse cached model results; only re-run local enrichment (EXIF, geocoding) |
| `--resume-threaded` | false | Pair with `--resume-from-db` to enrich cached items in a background thread |
| `--write-back` | false | Push tags / description to Apple Photos (macOS + `--photos-library` only) |
| `--write-back-mode overwrite\|append` | `overwrite` | Replace all keywords or merge with existing ones |
| `--write-exif` | false | Write description/keywords to EXIF (cross-platform) |
| `--sidecar-only` | false | Write to XMP sidecar instead of modifying the original |
| `--metadata-format auto\|xmp\|iptc\|exif` | `auto` | EXIF write strategy |
| `--no-recursive` | false | Do not scan subdirectories |
| `--newest-first` | false | Process most recent images first |
| `--web` | — | Force-enable the live dashboard (overrides `PYIMGTAG_NO_WEB`) |
| `--no-web` | — | Disable the dashboard (terminal-only) |
| `--web-host HOST` | `127.0.0.1` | Dashboard bind host |
| `--web-port PORT` | `8770` | Dashboard bind port |
| `--no-browser` | false | Do not auto-open the browser |

## `pyimgtag status`

| Flag | Default | Description |
|---|---|---|
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## `pyimgtag reprocess`

| Flag | Default | Description |
|---|---|---|
| `--status STATUS` | (all) | Only reset entries with this status (e.g. `error`) |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## `pyimgtag cleanup`

| Flag | Default | Description |
|---|---|---|
| `--include-review` | false | Also show `review` candidates (default: `delete` only) |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## `pyimgtag preflight`

| Flag | Default | Description |
|---|---|---|
| `--input-dir PATH` | — | Path to check |
| `--photos-library PATH` | — | Photos library to check |
| `--ollama-url URL` | `http://localhost:11434` | Ollama base URL |
| `--model NAME` | `gemma4:e4b` | Model to verify |

## `pyimgtag review`

Boots the unified webapp on the review port. Same UI surface as
`pyimgtag run --web`, just bound to a different default port.

| Flag | Default | Description |
|---|---|---|
| `--host HOST` | `127.0.0.1` | Bind host |
| `--port PORT` | `8765` | Bind port |
| `--no-browser` | false | Do not auto-open the browser |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## `pyimgtag query`

| Flag | Default | Description |
|---|---|---|
| `--tag TAG` | — | Case-insensitive substring match on a tag |
| `--has-text` | false | Only images with detected text (mutually exclusive with `--no-text`) |
| `--no-text` | false | Only images without detected text |
| `--cleanup CLASS` | — | Filter by `cleanup_class` (e.g. `delete`, `review`) |
| `--scene-category SCENE` | — | Filter by `scene_category` (exact match) |
| `--city CITY` | — | Substring match on `nearest_city` |
| `--country COUNTRY` | — | Substring match on `nearest_country` |
| `--status ok\|error` | — | Filter by processing status |
| `--format table\|json\|paths` | `table` | Output format |
| `--limit N` | unlimited | Max results |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## `pyimgtag judge`

| Flag | Default | Description |
|---|---|---|
| `--input-dir PATH` | — | Exported image folder |
| `--photos-library PATH` | — | Apple Photos library (macOS only) |
| `--extensions EXT,...` | `jpg,jpeg,heic,png,tiff,webp` | File types |
| `--limit N` | unlimited | Max images to score |
| `--min-score SCORE` | — | Only show results with weighted score ≥ SCORE |
| `--sort-by score\|name` | `score` | Final sort order |
| `--output-json FILE` | — | Write ranked results to JSON |
| `--verbose` | false | Per-criterion breakdown |
| `--no-recursive` | false | Do not scan subdirectories |
| `--write-back` | false | Write the score keyword back to Apple Photos *(macOS + `--photos-library` only)* |
| `--write-back-mode overwrite\|append` | `overwrite` | Whether write-back replaces or merges keywords |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database; judge scores share the same DB as `run` |
| `--backend ollama\|anthropic\|openai\|gemini` | `ollama` | Vision-model backend |
| `--model NAME` | backend default | `gemma4:e4b` / `claude-sonnet-4-6` / `gpt-4o-mini` / `gemini-1.5-flash` |
| `--ollama-url URL` | `http://localhost:11434` | Ollama base URL (used when `--backend=ollama`) |
| `--api-base URL` | provider default | Override the cloud-API base URL |
| `--api-key KEY` | env var | Cloud-API key |
| `--max-dim N` | `1280` | Max image dimension before resize |
| `--timeout N` | `120` | Per-request timeout (seconds) |
| `--skip-judged` | false | Skip images that already have a row in the `judge_scores` table |
| `--web` | — | Force-enable the live dashboard |
| `--no-web` | — | Disable the dashboard |
| `--web-host HOST` | `127.0.0.1` | Dashboard bind host |
| `--web-port PORT` | `8770` | Dashboard bind port |
| `--no-browser` | false | Do not auto-open the browser |

## `pyimgtag faces`

```
pyimgtag faces {scan,cluster,review,apply,import-photos,match-references,capture-names,ui}
```

### `pyimgtag faces scan`

| Flag | Default | Description |
|---|---|---|
| `--input-dir PATH` *or* `--photos-library PATH` | required | Source (one of the two) |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |
| `--quality fast\|balanced\|accurate` | `balanced` | Preset bundling model/upsample/jitter (`accurate` jitters 10×) |
| `--jobs N`, `-j N` | `1` | Worker processes for detection+embedding (`0` = one per CPU core; `1` = serial). Main process does all DB writes |
| `--max-dim N` | `1280` | Max image dimension for face detection |
| `--detection-model hog\|cnn` | preset | Detection backend (`hog` = fast CPU, `cnn` = accurate GPU); overrides preset |
| `--upsample N` / `--num-jitters N` / `--min-face-size N` | preset | Granular overrides for the preset |
| `--extensions EXT,...` | inherited | Comma-separated extensions |
| `--limit N` | unlimited | Max images to scan |
| `--web` / `--no-web` / `--web-host` / `--web-port` / `--no-browser` | — | Dashboard knobs (default port `8770`) |

### `pyimgtag faces cluster`

| Flag | Default | Description |
|---|---|---|
| `--eps FLOAT` | `0.5` | DBSCAN eps radius |
| `--min-samples N` | `2` | Min faces per cluster |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

### `pyimgtag faces review`

CLI-only. Lists detected persons and face counts. Takes only `--db`.

### `pyimgtag faces apply`

| Flag | Default | Description |
|---|---|---|
| `--write-exif` | false | Write person keywords to image EXIF via exiftool |
| `--sidecar-only` | false | Write to XMP sidecar instead of modifying the original |
| `--dry-run` | false | Preview keyword changes without writing |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

### `pyimgtag faces import-photos`

Imports named persons from the Apple Photos library (macOS only). Prefers the
osxphotos library-DB reader (`[photos-db]` extra); falls back to AppleScript /
photoscript. `--library PATH` points at a non-default library. Set
`PYIMGTAG_USE_PHOTOSCRIPT=1` to use the in-process `photoscript` path instead of
the default `osascript` subprocess.

### `pyimgtag faces match-references`

Names auto clusters from a folder of labeled reference images (`Alice.jpg` or
`Alice/01.jpg`). `[face]` extra; cross-platform.

| Flag | Default | Description |
|---|---|---|
| `reference_dir` (positional) | required | Folder of labeled face images |
| `--threshold FLOAT` | `0.5` | Max embedding distance for a match (lower = stricter) |
| `--apply` | false | Write the names (otherwise preview only) |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

### `pyimgtag faces capture-names`

Names auto clusters by OCR'ing a screenshot of the Apple Photos People grid
(macOS; `[ocr]` + `[face]` extras). `--screenshot` and `--live` are mutually
exclusive and one is required.

| Flag | Default | Description |
|---|---|---|
| `--screenshot PATH` | — | Process an existing People-grid screenshot |
| `--live` | — | Capture the Apple Photos window now (open the People album first) |
| `--save-screenshot PATH` | — | With `--live`, also keep the capture at this path |
| `--languages CODES` | — | Comma-separated Vision OCR language hints, e.g. `ru-RU,en-US` |
| `--threshold FLOAT` | `0.5` | Max embedding distance for a match (lower = stricter) |
| `--apply` | false | Write the names (otherwise preview only) |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

### `pyimgtag faces ui`

Launches the unified webapp (Faces page front-and-centre).

| Flag | Default | Description |
|---|---|---|
| `--host HOST` | `127.0.0.1` | Bind address |
| `--port PORT` | `8766` | Port |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## `pyimgtag tags`

```
pyimgtag tags {list,rename,delete,merge}
```

### `pyimgtag tags list`

| Flag | Default | Description |
|---|---|---|
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

### `pyimgtag tags rename`

Positional: `OLD_TAG NEW_TAG`

| Flag | Default | Description |
|---|---|---|
| `--dry-run` | false | Preview without writing |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

### `pyimgtag tags delete`

Positional: `TAG`

| Flag | Default | Description |
|---|---|---|
| `--dry-run` | false | Preview without writing |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

### `pyimgtag tags merge`

Positional: `SOURCE_TAG TARGET_TAG` — source is removed, target receives
its photos. **Note:** prior versions used `--into TARGET`; current syntax
is two positional args.

| Flag | Default | Description |
|---|---|---|
| `--dry-run` | false | Preview without writing |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## Environment variables

| Variable | Used by | Effect |
|---|---|---|
| `PYIMGTAG_BACKEND` | `run` / `judge` | Default `--backend` |
| `OLLAMA_URL` | `run` / `judge` / `preflight` | Default `--ollama-url` |
| `ANTHROPIC_API_KEY` | `--backend anthropic` | Auth for Claude |
| `OPENAI_API_KEY` | `--backend openai` | Auth for OpenAI |
| `GOOGLE_API_KEY` / `GEMINI_API_KEY` | `--backend gemini` | Auth for Gemini |
| `PYIMGTAG_NO_WEB` | dashboard-spawning commands | `1`/`true`/`yes` disables dashboard by default |
| `PYIMGTAG_NO_UPDATE_CHECK` | all `pyimgtag` invocations | Skip PyPI update check |
| `PYIMGTAG_USE_PHOTOSCRIPT` | `--write-back` / faces import | Use in-process photoscript instead of osascript |
| `PYIMGTAG_PARSE_ERROR_LOG` | `pyimgtag run` | Override Ollama JSON parse-error log path |
| `PYIMGTAG_DB` / `HOST` / `PORT` / `PYIMGTAG_LOG_LEVEL` | `python -m pyimgtag.webapp` | Standalone webapp launcher |
| `PYIMGTAG_SCREENSHOT_DB` | screenshot test suite | Use existing DB instead of sandbox |
| `BASE_URL` / `PYIMGTAG_E2E_HEADLESS` | `tests/e2e/` Playwright suite | Smoke-test target / visible browser |
