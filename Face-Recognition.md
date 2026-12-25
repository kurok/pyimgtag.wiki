# Face Recognition

Detect faces, cluster them into person groups, name the clusters (manually,
from the Apple Photos library, from labeled reference images, or by OCR of a
People-view screenshot), and write person keywords to image metadata. The
Apple Photos paths are macOS-only; the rest works cross-platform if you can
install `face_recognition`.

→ Example script: [`08_faces_workflow.sh`](https://github.com/kurok/pyimgtag/blob/main/examples/08_faces_workflow.sh)

## Prerequisites

```bash
pip install 'pyimgtag[face]'      # or 'pyimgtag[all]'
```

`face_recognition` requires dlib `.dat` model files (`face_recognition_models`,
which was never published to PyPI). **`pyimgtag` downloads those four files
automatically on first use** to `~/.cache/pyimgtag/face_models/` (~130 MB,
one-time) — no separate `git+https://...` install is needed.

For air-gapped or shared-cache installs, pre-place the `.dat` files and point
`PYIMGTAG_FACE_MODEL_DIR` at that directory:

```bash
export PYIMGTAG_FACE_MODEL_DIR=/path/to/face_models
```

On Linux and Windows, installing `face-recognition` compiles `dlib` from
source, so install CMake and a C++ compiler first (`build-essential cmake` on
Debian/Ubuntu; CMake + Visual Studio C++ Build Tools on Windows).

## The `pyimgtag faces` family

```
pyimgtag faces {scan,cluster,review,apply,import-photos,match-references,capture-names,ui,reset,reset-untrusted,recluster}
```

A typical workflow chains a handful of sub-subcommands: scan → cluster →
**name** (any of `import-photos` / `match-references` / `capture-names`, or the
`ui`) → apply.

## Step 1: Scan for faces

```bash
pyimgtag faces scan --input-dir ~/Pictures/exported
# or
pyimgtag faces scan --photos-library ~/Pictures/Photos\ Library.photoslibrary

# Faster on multi-core machines — fan detection + embedding across processes:
pyimgtag faces scan --photos-library ~/Pictures/Photos\ Library.photoslibrary \
  --quality accurate -j 8        # -j 0 = one worker per CPU core
```

| Flag | Default | Description |
|---|---|---|
| `--quality fast\|balanced\|accurate` | `balanced` | Preset bundling model/upsample/jitter. `accurate` jitters each face 10× (slow) |
| `--jobs N`, `-j N` | `1` | Worker processes for detection+embedding. `0` = one per CPU core; `1` = serial. The main process does all DB writes (single writer) |
| `--detection-model hog\|cnn` | preset | `hog` = fast CPU; `cnn` = accurate GPU (overrides the preset) |
| `--upsample N` / `--num-jitters N` / `--min-face-size N` | preset | Granular overrides for the preset |
| `--max-dim N` | `1280` | Max image dimension for detection |
| `--extensions EXT,...` | `jpg,jpeg,heic,png` | File types to scan for faces |
| `--limit N` | unlimited | Cap images scanned |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress database |
| `--web` / `--no-web` / `--web-host` / `--web-port` / `--no-browser` | — | Live dashboard knobs (default port `8770`) |

> Already-scanned images are skipped, so a re-run resumes where it left off.
> Combine `--quality accurate` with `-j N` on a large library — the 10× jitter
> is the slow part and parallelizes near-linearly across cores.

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
pyimgtag faces review                 # CLI listing (--format table|json)
pyimgtag faces ui                     # interactive UI on http://127.0.0.1:8766
```

`pyimgtag faces ui` boots the unified webapp with the Faces page in
focus — rename clusters, merge, delete, and inspect representative
thumbnails. `--host`, `--port`, `--no-browser`, and `--db` are available.

## Step 4 (optional): Name the clusters

Turn `Person 7` into real names. Three options — all conservative (they leave
trusted/named people untouched) and share the same embedding matcher. Pick the
one that fits your library:

### a) From the Apple Photos library — `import-photos`

```bash
pyimgtag faces import-photos          # system default library; --library to point elsewhere
```

With the `[photos-db]` extra (`pip install 'pyimgtag[photos-db]'`) it reads each
person's exact name and photo UUIDs straight from the Photos library database
via **osxphotos** — names come through verbatim (Cyrillic etc.) and it works
even on Photos builds where AppleScript can't enumerate people (the `-2741`
"Expected class name" error that returned 0 people). AppleScript / `photoscript`
remain as fallbacks; set `PYIMGTAG_USE_PHOTOSCRIPT=1` to prefer the in-process
photoscript path.

### b) From labeled reference images — `match-references`

```bash
pyimgtag faces match-references ~/faces/refs            # dry-run preview
pyimgtag faces match-references ~/faces/refs --apply    # write the names
```

Drop one labeled image (or a sub-folder of images) per person into the folder
(`Alice.jpg` or `Alice/01.jpg`); each cluster is matched to the nearest
reference by face embedding. `--threshold` tunes strictness. Cross-platform
(needs `[face]`).

### c) From a People-view screenshot (screen OCR) — `capture-names`

```bash
# Open Apple Photos → People, then capture + OCR it live:
pyimgtag faces capture-names --live --apply

# ...or process a screenshot you already have, with language hints:
pyimgtag faces capture-names --screenshot ~/Desktop/people.png \
  --languages ru-RU,en-US --apply
```

Detects + embeds the face under each People tile, reads the caption beneath it
with Apple's **Vision OCR**, and applies the recognized name to the matching
cluster. macOS-only; install with `pip install 'pyimgtag[ocr]'`. Dry-run by
default (`--apply` to write); `--threshold` tunes match strictness;
`--languages` steers OCR for non-Latin names (verified: Cyrillic reads
verbatim); `--save-screenshot PATH` keeps a `--live` capture.

> **`--live` needs Screen Recording permission.** Any programmatic window
> capture does — grant it to your terminal under *System Settings → Privacy &
> Security → Screen Recording*, then retry. `--live` captures the Photos window
> by its window id, so it works even when the window is on a secondary display
> (at negative coordinates). If you'd rather not grant the permission, take the
> screenshot yourself (Cmd-Shift-4 → Space → click the Photos window) and pass
> `--screenshot PATH` — no permission required.

| Naming command | Reads names from | Extra |
|---|---|---|
| `import-photos` | Apple Photos library DB (osxphotos) | `[photos-db]`, macOS |
| `match-references <dir>` | labeled image folder | `[face]` |
| `capture-names` | OCR of a People-grid screenshot | `[ocr]` + `[face]`, macOS |

## Step 5: Write person keywords

```bash
pyimgtag faces apply --write-exif          # modify originals via exiftool
pyimgtag faces apply --sidecar-only --dry-run    # preview to XMP sidecar
```

| Flag | Default | Description |
|---|---|---|
| `--write-exif` | false | Write keywords to image EXIF |
| `--sidecar-only` | false | Write to XMP sidecar instead of modifying the original |
| `--hierarchical-keywords` | false | Also write `People|<name>` hierarchical XMP keywords for Lightroom / digiKam |
| `--dry-run` | false | Preview without writing |
| `--db PATH` | `$PYIMGTAG_DB` or `~/.cache/pyimgtag/progress.db` | Progress database |

## End-to-end workflow

```bash
pyimgtag faces scan --photos-library ~/Pictures/Photos\ Library.photoslibrary -j 8
pyimgtag faces cluster
pyimgtag faces import-photos      # name clusters — or match-references <dir> / capture-names --live
pyimgtag faces review             # or `pyimgtag faces ui` for the web UI
pyimgtag faces apply --write-exif
```
