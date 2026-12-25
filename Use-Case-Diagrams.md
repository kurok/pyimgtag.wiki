# Use-Case Diagrams

Visual reference for how each `pyimgtag` subcommand executes end-to-end. Each diagram is a [Mermaid](https://mermaid.js.org/) flowchart and renders directly on GitHub. Use them when learning a new code path or when planning a change that crosses module boundaries.

**Related code:**
- CLI dispatch: [`src/pyimgtag/main.py`](https://github.com/kurok/pyimgtag/blob/main/src/pyimgtag/main.py)
- Subcommand handlers: [`src/pyimgtag/commands/`](https://github.com/kurok/pyimgtag/tree/main/src/pyimgtag/commands)

---

## Top-Level Dispatch

Every invocation enters `main()`, builds the argparse tree, and routes to one subcommand handler.

```mermaid
flowchart TD
    A([CLI argv]) --> B[build_parser]
    B --> C{subcommand?}
    C -- run / watch --> R[cmd_run / cmd_watch]
    C -- judge --> J[cmd_judge]
    C -- query --> Q[cmd_query]
    C -- index / search --> SR[cmd_index / cmd_search]
    C -- events / export / immich-sync --> EV[cmd_events / cmd_export / cmd_immich_sync]
    C -- tags / dedup / insights --> T[cmd_tags / cmd_dedup / cmd_insights]
    C -- review / mcp / prompt --> V[cmd_review / cmd_mcp / cmd_prompt]
    C -- faces --> F[cmd_faces]
    C -- preflight --> P[cmd_preflight]
    C -- status --> S[cmd_status]
    C -- reprocess --> RP[cmd_reprocess]
    C -- cleanup --> CL[cmd_cleanup]
    C -- cleanup-drift --> CD[cmd_cleanup_drift]
    C -- none --> H[print_help and exit 1]
    R & J & Q & SR & EV & T & V & F & P & S & RP & CL & CD --> X[exit_code]
    X --> END([process exit])
```

---

## Use Case 1 — `pyimgtag run` (tag images)

The workhorse path. Scan a source, dedup, tag each image with the chosen backend, geocode any GPS, persist in the progress DB, optionally write back to Apple Photos or EXIF.

```mermaid
flowchart TD
    A([pyimgtag run]) --> B[scan_directory or scan_photos_library]
    B --> C{any files?}
    C -- no --> Z1([exit 0])
    C -- yes --> D[--newest-first sort]
    D --> E{--dedup?}
    E -- yes --> E1[compute_phash + find_duplicate_groups]
    E -- no --> F
    E1 --> F[init backend client + Geocoder + ProgressDB]
    F --> G{resume mode?}
    G -- threaded --> H[partition into cached_files + fresh_files]
    G -- sequential --> H2[iterate files in order]
    G -- off --> H2
    H --> I1[worker thread: hydrate cached results from DB]
    H --> I2[main thread: send fresh files to backend]
    H2 --> I3[per file: backend tag + EXIF read + geocode]
    I1 --> J[finalize_result]
    I2 --> J
    I3 --> J
    J --> K[ProgressDB.mark_done]
    K --> L{--write-back and macOS and photos-library?}
    L -- yes --> M[applescript_writer.write_to_photos]
    L -- no --> N
    M --> N{--write-exif or --sidecar-only?}
    N -- sidecar-only --> N1[exif_writer.write_xmp_sidecar]
    N -- write-exif --> N2[exif_writer.write_exif_description or fallback sidecar]
    N -- no --> O
    N1 & N2 --> O[update session counters]
    O --> P{more files?}
    P -- yes --> H2
    P -- no --> Q[output_writer.write_json / write_csv / jsonl]
    Q --> R[print stats summary]
    R --> Z2([exit 0])
```

**Backend selection:** `--backend ollama` (default) uses a local or remote Ollama server; `--backend anthropic`, `openai`, or `gemini` routes through the respective hosted API and requires an API key.

**Key files:** `commands/run.py`, `scanner.py`, `dedup.py`, `ollama_client.py`, `cloud_clients.py`, `exif_reader.py`, `exif_writer.py`, `geocoder.py`, `progress_db.py`, `applescript_writer.py`, `output_writer.py`.

---

## Use Case 2 — `pyimgtag judge` (rate photo quality)

Send each image to the chosen backend with the photo-judge rubric, parse the single integer **1–10** `score` and `reason`, persist to the `judge_scores` table (before `--min-score` filtering so `--skip-judged` won't rescore), and optionally write a `score:N` keyword back to Apple Photos.

```mermaid
flowchart TD
    A([pyimgtag judge]) --> BA{--backend?}
    BA -- ollama --> B1[check_ollama + check_ollama_model]
    B1 --> B2{Ollama & model ready?}
    B2 -- no --> Z1([exit 1])
    B2 -- yes --> D
    BA -- anthropic/openai/gemini --> D[scan source + optional --include-video]
    D --> E{any files?}
    E -- no --> Z2([exit 0 + No images])
    E -- yes --> F[--limit clamp]
    F --> G[start_dashboard_for unless --no-web]
    G --> H[for each file / -j workers]
    H --> SI{--skip-judged and row in DB?}
    SI -- yes --> H
    SI -- no --> K[backend.judge_image]
    K --> L{valid score returned?}
    L -- no --> X[increment judge_failed, next file]
    X --> H
    L -- yes --> M[ProgressDB.save_judge_result]
    M --> N{score >= --min-score?}
    N -- no --> H
    N -- yes --> O[append to results]
    O --> Q{--write-back and photos-library?}
    Q -- yes --> R[applescript_writer: write keyword score:N]
    Q -- no --> S
    R --> S[print brief or verbose line]
    S --> H
    H -- done --> T[--sort-by score or name]
    T --> V{--output-json?}
    V -- yes --> W[write JSON list]
    V -- no --> Z3([exit 0 or exit 3 if all calls failed])
    W --> Z3
```

**Key files:** `commands/judge.py`, `ollama_client.py`, `cloud_clients.py`, `judge_scorer.py`, `progress_db.py` (`save_judge_result`), `applescript_writer.py`.

---

## Use Case 3 — `pyimgtag review` (web review UI)

Read-only ranking and tag-editing UI on top of the progress DB. The unified app also serves the dashboard, faces, query, tags, and judge UIs.

```mermaid
flowchart TD
    A([pyimgtag review]) --> B[review_server.serve]
    B --> C[create_unified_app]
    C --> D[ProgressDB open at args.db]
    D --> E[mount routers: /, /review, /faces, /tags, /query, /search, /events, /judge, /insights, /map, /timeline, /dedup, /edit, /about, /static, /health]
    E --> F[uvicorn.Server.run]
    F --> G([browser: GET /review])
    G --> H[/review page via Jinja2 review.html/]
    H --> I[/JS calls GET /review/api/images and /review/api/stats/]
    I --> J[ProgressDB.get_images / get_stats]
    J --> K[render grid with thumbnails]
    K --> L{user action?}
    L -- removeTag/addTag --> M[PATCH /review/api/images/tags]
    L -- setCleanup --> N[PATCH /review/api/images/cleanup]
    L -- get thumbnail --> O[GET /review/thumbnail?path=]
    M --> P[ProgressDB.update_image_tags]
    N --> Q[ProgressDB.update_image_cleanup]
    O --> R{path in DB?}
    R -- no --> R1[404]
    R -- yes --> R2[_make_thumbnail PIL.thumbnail with cache]
    R2 --> R3[image/jpeg]
```

**Key files:** `review_server.py`, `webapp/unified_app.py`, `webapp/routes_review.py`, `progress_db.py`.

---

## Use Case 4 — `pyimgtag query` (search by tag/cleanup/scene/location)

Filter the progress DB by combinations of tag, has-text flag, cleanup class, scene category, city, country, or status and emit results to stdout, paths, or JSON.

```mermaid
flowchart TD
    A([pyimgtag query]) --> B[ProgressDB open]
    B --> C[resolve filters: tag, has_text, cleanup, scene_category, city, country, status, limit]
    C --> D[ProgressDB.query_images]
    D --> E{any matches?}
    E -- no --> Z1([print: 0 results, exit 0])
    E -- yes --> F{--format?}
    F -- paths --> G[print file_path per row]
    F -- json --> H[json.dumps + print]
    F -- table --> I[print aligned PATH / TAGS / CATEGORY / CLEANUP table]
    G & H & I --> Z2([exit 0])
```

**Key files:** `commands/query.py`, `progress_db.py` (`query_images`).

---

## Use Case 5 — `pyimgtag tags list/rename/delete/merge`

Tag management across the progress DB. All write operations honour `--dry-run` to preview impact.

```mermaid
flowchart TD
    A([pyimgtag tags ACTION]) --> B[ProgressDB open]
    B --> C{ACTION}
    C -- list --> L[get_tag_counts]
    C -- rename --> R{--dry-run?}
    C -- delete --> D{--dry-run?}
    C -- merge --> M{--dry-run?}
    L --> LP[print TAG COUNT table]
    R -- yes --> RP[print would rename N images]
    R -- no --> RX[ProgressDB.rename_tag]
    D -- yes --> DP[print would delete from N images]
    D -- no --> DX[ProgressDB.delete_tag]
    M -- yes --> MP[print would merge into N images]
    M -- no --> MX[ProgressDB.merge_tags]
    RX & DX & MX --> Z([exit 0])
    LP & RP & DP & MP --> Z
```

**Key files:** `commands/tags.py`, `progress_db.py` (`rename_tag`, `delete_tag`, `merge_tags`).

---

## Use Case 6 — `pyimgtag faces`

Detect, embed, cluster, review, apply, or import faces. Each `faces` sub-action is a discrete pipeline; the diagram below covers the canonical `faces scan` happy path.

```mermaid
flowchart TD
    A([pyimgtag faces scan]) --> B[_check_face_recognition]
    B --> C{installed?}
    C -- no --> Z1([exit 1: install pyimgtag face])
    C -- yes --> D[scan_directory or scan_photos_library]
    D --> E[ProgressDB open]
    E --> BG[start background cluster thread every 30 s]
    BG --> F[for each image]
    F --> G[face_embedding.scan_and_store]
    G --> H{faces found?}
    H -- no --> F2[next image]
    H -- yes --> I[insert face rows with embedding blob]
    I --> F
    F -- done --> J[stop cluster thread + final recluster_auto pass]
    J --> Z2([exit 0])
```

All `faces` sub-actions (11 total: `scan`, `cluster`, `review`, `apply`, `import-photos`, `match-references`, `capture-names`, `ui`, `reset`, `reset-untrusted`, `recluster`):

```mermaid
flowchart LR
    A([faces]) --> S[scan]
    A --> CL[cluster / recluster]
    A --> RV[review]
    A --> AP[apply]
    A --> IP[import-photos / match-references / capture-names]
    A --> RS[reset / reset-untrusted]
    A --> UI[ui]
    S -.detect + embed.-> DB[(faces / persons table)]
    CL -.DBSCAN cluster.-> DB
    RV -.read persons + face counts.-> DB
    AP -.write person keywords to EXIF/XMP.-> DB
    IP -.name clusters from Photos / refs / OCR.-> DB
    RS -.clear face/cluster rows.-> DB
    UI -.FastAPI face management web UI.-> DB
```

**Key files:** `commands/faces.py`, `face/detection.py`, `face/embedding.py`, `face/clustering.py`, `face/thumb.py`, `face/ocr.py`, `face/photos_importer.py`, `webapp/routes_faces.py`.

---

## Use Case 7 — `pyimgtag preflight`

Single-shot environment check. No DB writes; verifies Ollama reachability, the chosen model, optional external tools (`exiftool` and `ffmpeg`/`ffprobe` as warnings), and optional source path accessibility.

```mermaid
flowchart TD
    A([pyimgtag preflight]) --> B[check Ollama HTTP /api/tags]
    B --> C{reachable?}
    C -- no --> X1[FAIL: Ollama unreachable]
    C -- yes --> D[check_ollama_model]
    D --> E{--model present?}
    E -- no --> X2[FAIL: model not pulled]
    E -- yes --> F[check exiftool and ffmpeg/ffprobe — WARN if missing]
    F --> G[if --input-dir / --photos-library: verify readable]
    G --> H[summarise PASS/WARN/FAIL]
    H --> I{any required FAIL?}
    I -- yes --> Z1([exit 1])
    I -- no --> Z2([exit 0])
    X1 & X2 --> Z1
```

**Key files:** `commands/preflight_cmd.py`, `preflight.py`.

---

## Use Case 8 — `pyimgtag status`, `reprocess`, `cleanup`, `cleanup-drift`

These four subcommands read or rewrite the progress DB without invoking any model backend.

```mermaid
flowchart TD
    A1([pyimgtag status]) --> S1[ProgressDB.get_stats]
    S1 --> S2[print: total / ok / error / pending + pct complete]
    S2 --> SE([exit 0])

    A2([pyimgtag reprocess]) --> R1{--status filter?}
    R1 -- yes --> R2[ProgressDB.reset_by_status]
    R1 -- no --> R3{--yes flag?}
    R3 -- no --> R3X([exit 1: require --yes])
    R3 -- yes --> R3A[ProgressDB.reset_all]
    R2 & R3A --> R4[print N entries reset for reprocessing]
    R4 --> RE([exit 0])

    A3([pyimgtag cleanup]) --> CL1[ProgressDB.get_cleanup_candidates]
    CL1 --> CL2{--include-review?}
    CL2 -- yes --> CL3[include delete + review rows]
    CL2 -- no --> CL4[include delete rows only]
    CL3 & CL4 --> CL5[print path / cleanup_class / city / date / tags per row]
    CL5 --> CLE([exit 0])

    A4([pyimgtag cleanup-drift]) --> CD1[cleanup_drift.scan_drift]
    CD1 --> CD2[check disk + optional Photos.app probe]
    CD2 --> CD3[print sample of dead paths]
    CD3 --> CD4{--prune?}
    CD4 -- yes --> CD5[prune_drift: DELETE dead rows]
    CD4 -- no --> CD6[dry-run: report counts only]
    CD5 & CD6 --> CD7[print summary: N rows · K missing · L deleted/would delete]
    CD7 --> CDE([exit 0])
```

**Key files:** `commands/db.py`, `commands/cleanup_drift.py`, `cleanup_drift.py`, `progress_db.py`.

---

## Cross-Cutting: Progress DB Lifecycle

Every subcommand that persists state opens a `ProgressDB`. The DB applies versioned migrations and uses `check_same_thread=False` so the dashboard server can read while a worker writes.

```mermaid
sequenceDiagram
    participant CLI as pyimgtag <cmd>
    participant DB as ProgressDB
    participant SQLite as sqlite3
    CLI->>DB: __init__(db_path)
    DB->>SQLite: connect(check_same_thread=False)
    DB->>SQLite: PRAGMA journal_mode=WAL
    DB->>SQLite: CREATE TABLE IF NOT EXISTS processed_images
    DB->>SQLite: PRAGMA user_version
    DB->>DB: _migrate() — apply pending migrations
    DB-->>CLI: ready
    CLI->>DB: mark_done / save_judge_result / update_*
    DB->>SQLite: INSERT OR REPLACE
    CLI->>DB: close()
    DB->>SQLite: commit + close
```

---

## Cross-Cutting: Live Dashboard

The dashboard is **enabled by default** on `run`, `watch`, `judge`, and `faces scan` (unless `--no-web` or `PYIMGTAG_NO_WEB=1` is set). A tiny in-process FastAPI server runs in a background thread so the user can watch progress, pause/resume, or stop the run from a browser.

```mermaid
sequenceDiagram
    participant CLI as run/judge/faces scan
    participant Boot as start_dashboard_for
    participant Srv as DashboardServer (uvicorn)
    participant Sess as RunSession
    CLI->>Boot: start_dashboard_for(args, command)
    Boot->>Sess: RunSession(command)
    Boot->>Srv: DashboardServer(app, host, port)
    Srv-->>Boot: started (ready event set)
    Boot-->>CLI: (session, dashboard)
    loop per image
        CLI->>Sess: wait_if_paused()
        CLI->>Sess: set_current(path)
        CLI->>Sess: increment counters / record_item
    end
    CLI->>Sess: mark_completed / mark_interrupted
    CLI->>Srv: dashboard.stop()
```

**Key files:** `webapp/bootstrap.py`, `webapp/server_thread.py`, `webapp/dashboard_server.py`, `run_session.py`, `run_registry.py`.

---

## Reading the Diagrams

- **Rounded boxes** are entry / exit states.
- **Diamonds** are decisions; outgoing edges are labelled with the condition.
- **Solid edges** show the happy path; **dashed edges** in the faces sub-actions diagram show that each sub-action ultimately reads or writes the same `faces` / `persons` table.
- **Sequence diagrams** show ordered interactions across components rather than a single flow.

If a diagram drifts from the code (e.g. a new flag appears or an edge reorders), update it here — these pages are the contract for what each subcommand promises to do.
