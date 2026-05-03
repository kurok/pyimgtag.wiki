# Face Recognition

Detect faces, cluster them into person groups, name the clusters (manually
or by importing from Apple Photos), and write person keywords to image
metadata. macOS-only for the Apple Photos import path; the rest works
cross-platform if you can install `face_recognition`.

→ Example script: [`08_faces_workflow.sh`](https://github.com/kurok/pyimgtag/blob/main/examples/08_faces_workflow.sh)

## Prerequisites

`face_recognition` needs a companion package, `face_recognition_models`,
which only lives on git — it was never published to PyPI. **You always
need to install it as a separate step**, regardless of whether you got
pyimgtag from PyPI or source: PyPI rejects packages whose metadata
declares direct-URL dependencies.

```bash
pip install 'pyimgtag[face]'      # or .[all]; models package NOT included
python -m pip install \
    "face_recognition_models @ git+https://github.com/ageitgey/face_recognition_models"
```

If `pyimgtag faces scan` exits with a "Please install
`face_recognition_models`" message and no traceback, you skipped that
second command.

If `pip show face_recognition_models` says it's installed but pyimgtag
still complains, the likely culprit is a missing `pkg_resources` —
setuptools 81 removed it. Pin below 81:

```bash
python -m pip install 'setuptools<81'
```

The `[face]` and `[all]` extras pin `setuptools>=68.0,<81` automatically.

## The `pyimgtag faces` family

```
pyimgtag faces {scan,cluster,review,apply,import-photos,ui}
```

A typical workflow chains six sub-subcommands.

## Step 1: Scan for faces

```bash
pyimgtag faces scan --input-dir ~/Pictures/exported
# or
pyimgtag faces scan --photos-library ~/Pictures/Photos\ Library.photoslibrary
```

| Flag | Default | Description |
|---|---|---|
| `--detection-model hog\|cnn` | `hog` | `hog` = fast CPU; `cnn` = accurate GPU |
| `--max-dim N` | `1280` | Max image dimension for detection |
| `--extensions EXT,...` | inherited | File types |
| `--limit N` | unlimited | Cap images scanned |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |
| `--web` / `--no-web` / `--web-host` / `--web-port` / `--no-browser` | — | Live dashboard knobs (default port `8770`) |

> Older releases used `--model` for the detection model; from v0.13.x
> onwards the flag is `--detection-model` so it doesn't collide with
> the vision-model `--model` flag on `run` / `judge`.

## Step 2: Cluster into persons

```bash
pyimgtag faces cluster --eps 0.5 --min-samples 2
```

| Flag | Default | Description |
|---|---|---|
| `--eps FLOAT` | `0.5` | DBSCAN eps radius — lower = stricter cluster membership |
| `--min-samples N` | `2` | Minimum faces required to form a named person |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## Step 3: Review detected persons

```bash
pyimgtag faces review     # CLI listing
pyimgtag faces ui         # interactive UI on http://127.0.0.1:8766
```

`pyimgtag faces ui` boots the unified webapp with the Faces page in
focus — rename clusters, merge, delete, and inspect representative
thumbnails. `--host`, `--port`, `--db` available.

## Step 4 (optional): Import named persons from Apple Photos

```bash
pyimgtag faces import-photos
```

Reads named persons from the macOS Apple Photos library (system default
library by default; pass `--photos-library` to point at another). This
uses a bulk AppleScript walk over Photos' `people` collection — see
the [v0.13.3 changelog](https://github.com/kurok/pyimgtag/blob/main/CHANGELOG.md)
for the fallback path that handles libraries where per-photo
`person`/`persons` accessors are empty.

Set `PYIMGTAG_USE_PHOTOSCRIPT=1` to use the in-process `photoscript`
path instead of the default `osascript` subprocess.

## Step 5: Write person keywords

```bash
pyimgtag faces apply --write-exif          # modify originals via exiftool
pyimgtag faces apply --sidecar-only --dry-run    # preview to XMP sidecar
```

| Flag | Default | Description |
|---|---|---|
| `--write-exif` | false | Write keywords to image EXIF |
| `--sidecar-only` | false | Write to XMP sidecar instead of modifying the original |
| `--dry-run` | false | Preview without writing |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |

## End-to-end workflow

```bash
pyimgtag faces scan --photos-library ~/Pictures/Photos\ Library.photoslibrary
pyimgtag faces cluster
pyimgtag faces import-photos      # macOS, optional — names clusters from Photos
pyimgtag faces review             # or `pyimgtag faces ui` for the web UI
pyimgtag faces apply --write-exif
```
