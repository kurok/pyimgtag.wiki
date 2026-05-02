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
    C -- run --> R[cmd_run]
    C -- judge --> J[cmd_judge]
    C -- query --> Q[cmd_query]
    C -- tags --> T[cmd_tags]
    C -- review --> V[cmd_review]
    C -- faces --> F[cmd_faces]
    C -- preflight --> P[cmd_preflight]
    C -- status --> S[cmd_status]
    C -- reprocess --> RP[cmd_reprocess]
    C -- cleanup --> CL[cmd_cleanup]
    C -- none --> H[print_help and exit 1]
    R & J & Q & T & V & F & P & S & RP & CL --> X[exit_code]
    X --> END([process exit])
```

---

## Use Case 1 — `pyimgtag run` (tag images)

The workhorse path. Scan a source, dedup, tag each image with Ollama, geocode any GPS, persist in the progress DB, optionally write back to Apple Photos.

```mermaid
flowchart TD
    A([pyimgtag run]) --> B[scan_directory or scan_photos_library]
    B --> C{any files?}
    C -- no --> Z1([exit 0])
    C -- yes --> D[--newest-first sort]
    D --> E{--dedup?}
    E -- yes --> E1[compute_phash + find_duplicate_groups]
    E -- no --> F
    E1 --> F[init OllamaClient + Geocoder + ProgressDB]
    F --> G{resume mode?}
    G -- threaded --> H[partition into cached_files + fresh_files]
    G -- sequential --> H2[iterate files in order]
    G -- off --> H2
    H --> I1[worker thread: hydrate from DB]
    H --> I2[main thread: send fresh to Ollama]
    H2 --> I3[per file: Ollama tag + EXIF read + geocode]
    I1 --> J[finalize_result]
    I2 --> J
    I3 --> J
    J --> K[ProgressDB.mark_done / save]
    K --> L{--write-back and macOS?}
    L -- yes --> M[applescript_writer.write_to_photos]
    L -- no --> N
    M --> N[update session counters]
    N --> O{more files?}
    O -- yes --> H2
    O -- no --> P[output_writer.write_json / write_csv / jsonl]
    P --> Q[print stats summary]
    Q --> Z2([exit 0])
```

**Key files:** `commands/run.py`, `scanner.py`, `dedup.py`, `ollama_client.py`, `exif_reader.py`, `geocoder.py`, `progress_db.py`, `applescript_writer.py`, `output_writer.py`.

---

## Use Case 2 — `pyimgtag judge` (rate photo quality)

Send each image to Ollama with the photo-judge rubric, parse the integer 1–10 scores, compute the weighted aggregate, persist to the `judge_scores` table, optionally write a `score:N` keyword back to Apple Photos.

```mermaid
flowchart TD
    A([pyimgtag judge]) --> B[check_ollama]
    B --> C{Ollama up?}
    C -- no --> Z1([exit 1])
    C -- yes --> D[scan source]
    D --> E{any files?}
    E -- no --> Z2([exit 0 + No images])
    E -- yes --> F[--limit clamp]
    F --> G[OllamaClient.judge_image]
    G --> H[_parse_judge_response]
    H --> I{valid JSON with 13 criteria?}
    I -- no --> X[skip and increment judge_failed]
    I -- yes --> K[clamp each value to int 1..10]
    K --> L[compute_scores - rounded weighted average]
    L --> M{score >= --min-score?}
    M -- no --> X2[skip and increment skipped_min_score]
    M -- yes --> N[append to results]
    N --> O{db given?}
    O -- yes --> P[ProgressDB.save_judge_result]
    O -- no --> Q
    P --> Q{--write-back and photos library?}
    Q -- yes --> R[write keyword score:N]
    Q -- no --> S
    R --> S[print brief or verbose line]
    S --> T{more files?}
    T -- yes --> G
    T -- no --> U[--sort-by score or name]
    U --> V{--output-json?}
    V -- yes --> W[write JSON list]
    V -- no --> Z3([exit 0])
    W --> Z3
```

**Key files:** `commands/judge.py`, `ollama_client.py` (`judge_image`, `_parse_judge_response`), `judge_scorer.py`, `progress_db.py` (`save_judge_result`), `applescript_writer.py`.

---

## Use Case 3 — `pyimgtag review` (web review UI)

Read-only ranking and tag-editing UI on top of the progress DB. The unified app also serves the dashboard, faces, query, tags, and judge UIs.

```mermaid
flowchart TD
    A([pyimgtag review]) --> B[review_server.serve]
    B --> C[create_unified_app]
    C --> D[ProgressDB open at args.db]
    D --> E[mount routers: /, /review, /faces, /tags, /query, /judge]
    E --> F[uvicorn.Server.run]
    F --> G([browser: GET /])
    G --> H[/index.html via render_review_html/]
    H --> I[/JS calls GET /api/images and /api/stats/]
    I --> J[ProgressDB.get_images / get_stats]
    J --> K[render grid with thumbnails]
    K --> L{user action?}
    L -- removeTag/addTag --> M[PATCH /api/images/tags]
    L -- setCleanup --> N[PATCH /api/images/cleanup]
    L -- get thumbnail --> O[GET /thumbnail?path=]
    M --> P[ProgressDB.update_image_tags]
    N --> Q[ProgressDB.update_image_cleanup]
    O --> R{path in DB?}
    R -- no --> R1[404]
    R -- yes --> R2[_make_thumbnail PIL.thumbnail with cache]
    R2 --> R3[image/jpeg]
```

**Key files:** `review_server.py`, `webapp/unified_app.py`, `webapp/routes_review.py`, `progress_db.py`.

---

## Use Case 4 — `pyimgtag query` (search by tag/score/cleanup)

Filter the progress DB by combinations of tag, cleanup class, score range, or scene category and emit a list to stdout or JSON.

```mermaid
flowchart TD
    A([pyimgtag query]) --> B[ProgressDB open]
    B --> C[parse filter args: tag, cleanup, min/max score, scene, ...]
    C --> D[ProgressDB.search_images]
    D --> E{any matches?}
    E -- no --> Z1([print: 0 results, exit 0])
    E -- yes --> F{--output-json?}
    F -- yes --> G[json.dumps + write]
    F -- no --> H[print one line per row]
    G --> Z2([exit 0])
    H --> Z2
```

**Key files:** `commands/query.py`, `progress_db.py` (search helpers).

---

## Use Case 5 — `pyimgtag tags list/rename/delete/merge`

Tag management across the progress DB. All operations honour `--dry-run` to preview impact.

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

Detect, embed, cluster, review, or import faces. Each `faces` sub-action is a discrete pipeline; the diagram below is for the canonical `faces scan` happy path.

```mermaid
flowchart TD
    A([pyimgtag faces scan]) --> B[_check_face_recognition]
    B --> C{installed?}
    C -- no --> Z1([exit 1: install [face]])
    C -- yes --> D[scan_directory]
    D --> E[ProgressDB open]
    E --> F[for each image]
    F --> G[face_detection.detect_faces]
    G --> H{any faces?}
    H -- no --> F2[next image]
    H -- yes --> I[face_embedding.compute_embeddings]
    I --> J[insert face rows with embedding blob]
    J --> F
    F --> K[after all files: face_clustering.cluster_unassigned]
    K --> L[update faces.person_id and persons table]
    L --> Z2([exit 0])
```

Sub-actions:

```mermaid
flowchart LR
    A([faces]) --> S[scan]
    A --> R[recluster]
    A --> U[ui]
    A --> I[import-photos]
    A --> L[label]
    S -.scan + cluster.-> DB[(faces table)]
    R -.re-run DBSCAN.-> DB
    U -.FastAPI on faces_review_server.-> DB
    I -.read Apple Photos persons.-> DB
    L -.set persons.label.-> DB
```

**Key files:** `commands/faces.py`, `face_detection.py`, `face_embedding.py`, `face_clustering.py`, `face_thumb.py`, `photos_faces_importer.py`, `faces_review_server.py`.

---

## Use Case 7 — `pyimgtag preflight`

Single-shot environment check. No DB writes; just verifies that Ollama, the chosen model, optional extras, and Photos access are usable on the current machine.

```mermaid
flowchart TD
    A([pyimgtag preflight]) --> B[check Ollama HTTP]
    B --> C{reachable?}
    C -- no --> X1[print: Ollama down]
    C -- yes --> D[list models]
    D --> E{--model present?}
    E -- no --> X2[print: missing model]
    E -- yes --> F[probe extras: pillow-heif, photoscript, face-recognition, rawpy]
    F --> G[macOS only: probe Photos library access]
    G --> H[summarise pass/fail per check]
    H --> I{any failures?}
    I -- yes --> Z1([exit 1])
    I -- no --> Z2([exit 0])
    X1 & X2 --> Z1
```

**Key files:** `commands/preflight_cmd.py`, `preflight.py`.

---

## Use Case 8 — `pyimgtag status` and `reprocess`

Both read or rewrite the progress DB without touching Ollama.

```mermaid
flowchart TD
    A1([pyimgtag status]) --> S1[ProgressDB.get_stats]
    S1 --> S2[print: total / ok / error / skipped / dedup / scored]
    S2 --> SE([exit 0])

    A2([pyimgtag reprocess]) --> R1[parse filters: --status, --before, --after, ...]
    R1 --> R2[ProgressDB.delete_rows matching filter]
    R2 --> R3[print N rows removed - next run will retag]
    R3 --> RE([exit 0])
```

**Key files:** `commands/db.py`, `progress_db.py`.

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

## Cross-Cutting: Optional Dashboard

When `--web` is set on `run` or `judge`, a tiny in-process FastAPI server is started in a background thread so the user can watch progress, pause/resume, or stop the run from a browser.

```mermaid
sequenceDiagram
    participant CLI as run/judge
    participant Boot as start_dashboard_for
    participant Srv as ServerThread (uvicorn)
    participant Sess as RunSession
    CLI->>Boot: start_dashboard_for(args)
    Boot->>Sess: RunSession(command, run_id)
    Boot->>Srv: ServerThread(host, port, app)
    Srv-->>Boot: started Event set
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
- **Solid edges** show the happy path; **dashed edges** in the faces sub-actions diagram show that each sub-action ultimately reads or writes the same `faces` table.
- **Sequence diagrams** show ordered interactions across components rather than a single flow.

If a diagram drifts from the code (e.g. a new flag appears or an edge reorders), update it here — these pages are the contract for what each subcommand promises to do.
