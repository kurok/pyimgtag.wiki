# Reference: All Flags

Complete flag reference for every pyimgtag subcommand.

## `pyimgtag run`

| Flag | Default | Description |
|---|---|---|
| `--input-dir PATH` | — | Exported image folder |
| `--photos-library PATH` | — | Apple Photos library (macOS only) |
| `--limit N` | unlimited | Max images to process |
| `--date YYYY-MM-DD` | — | Single date filter |
| `--date-from YYYY-MM-DD` | — | Start of date range |
| `--date-to YYYY-MM-DD` | — | End of date range |
| `--extensions EXT,...` | `jpg,jpeg,heic,png` | File types to scan |
| `--skip-no-gps` | false | Skip images without GPS data |
| `--dry-run` | false | Verbose output, no DB writes |
| `--verbose` / `-v` | false | Per-file output |
| `--output-json FILE` | — | Write results to JSON |
| `--output-csv FILE` | — | Write results to CSV |
| `--jsonl-stdout` | false | JSONL output to stdout |
| `--write-back` | false | Push tags to Apple Photos (macOS) |
| `--write-exif` | false | Write description/keywords to EXIF |
| `--exif-fields` | `auto` | Fields to write (`auto` writes all) |
| `--dedup` | false | Skip duplicates via perceptual hash |
| `--dedup-threshold N` | `5` | Hamming distance threshold |
| `--model NAME` | `gemma4:e4b` | Ollama model |
| `--ollama-url URL` | `http://localhost:11434` | Ollama API URL |
| `--max-dim N` | `1280` | Max image dimension sent to model |
| `--timeout N` | `120` | Model request timeout (seconds) |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |
| `--no-cache` | false | Skip DB, reprocess all |

## `pyimgtag status`

| Flag | Default | Description |
|---|---|---|
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## `pyimgtag reprocess`

| Flag | Default | Description |
|---|---|---|
| `--status STATUS` | (all) | Reset only entries with this status (`ok`, `error`) |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## `pyimgtag cleanup`

| Flag | Default | Description |
|---|---|---|
| `--include-review` | false | Also show `review` candidates |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## `pyimgtag preflight`

| Flag | Default | Description |
|---|---|---|
| `--input-dir PATH` | — | Path to check |
| `--photos-library PATH` | — | Photos library to check |
| `--ollama-url URL` | `http://localhost:11434` | Ollama API URL |
| `--model NAME` | `gemma4:e4b` | Model to verify |

## `pyimgtag review`

| Flag | Default | Description |
|---|---|---|
| `--host` | `127.0.0.1` | Bind host |
| `--port` | `8765` | Bind port |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## `pyimgtag query`

| Flag | Default | Description |
|---|---|---|
| `--scene SCENE,...` | — | Filter by scene category |
| `--tone TONE` | — | Filter by emotional tone |
| `--cleanup CLASS` | — | Filter by cleanup class |
| `--significance LEVEL` | — | Filter by significance |
| `--has-text` | false | Only images with text |
| `--no-text` | false | Only images without text |
| `--format FORMAT` | `table` | Output format: `table`, `json`, `csv` |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## `pyimgtag faces scan`

| Flag | Default | Description |
|---|---|---|
| `--input-dir PATH` | — | Folder to scan |
| `--model hog\|cnn` | `hog` | Face detection model |
| `--max-dim N` | `1280` | Max image dimension |
| `--extensions EXT,...` | `jpg,jpeg,heic,png` | File types |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## `pyimgtag faces cluster`

| Flag | Default | Description |
|---|---|---|
| `--eps FLOAT` | `0.5` | DBSCAN eps radius |
| `--min-samples N` | `2` | Min faces per cluster |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## `pyimgtag faces apply`

| Flag | Default | Description |
|---|---|---|
| `--write-exif` | false | Write person keywords to EXIF |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## `pyimgtag tags list`

| Flag | Default | Description |
|---|---|---|
| `--format FORMAT` | `table` | Output format: `table`, `json` |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## `pyimgtag tags rename`

Positional: `OLD_TAG NEW_TAG`

| Flag | Default | Description |
|---|---|---|
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## `pyimgtag tags delete`

Positional: `TAG`

| Flag | Default | Description |
|---|---|---|
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## `pyimgtag tags merge`

Positional: `TAG [TAG ...]`

| Flag | Default | Description |
|---|---|---|
| `--into TAG` | required | Target tag name |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## `pyimgtag judge`

| Flag | Default | Description |
|---|---|---|
| `--input-dir PATH` | — | Exported image folder to scan |
| `--photos-library PATH` | — | Apple Photos library (macOS only) |
| `--extensions EXT,...` | `jpg,jpeg,heic,png,tiff,webp` | File types to include |
| `--limit N` | unlimited | Maximum number of images to score |
| `--min-score SCORE` | — | Only show results with weighted score ≥ SCORE |
| `--sort-by score\|name` | `score` | Final sort order of results |
| `--output-json FILE` | — | Write ranked results to a JSON file |
| `--verbose` | false | Show per-criterion score breakdown |
| `--no-recursive` | false | Do not scan subdirectories |
| `--model NAME` | `gemma4:e4b` | Ollama model to use |
| `--ollama-url URL` | `http://localhost:11434` | Ollama API base URL |
| `--max-dim N` | `1280` | Maximum image dimension sent to model |
| `--timeout N` | `120` | Per-request timeout in seconds |
