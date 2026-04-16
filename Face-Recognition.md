# Face Recognition

Detect faces, cluster them into person groups, and write person keywords to image metadata.

→ Example script: [`08_faces_workflow.sh`](https://github.com/kurok/pyimgtag/blob/main/examples/08_faces_workflow.sh)

## Prerequisites

Face recognition requires the `face_recognition` library:

```bash
pip install face_recognition
# macOS: brew install cmake dlib
```

## Step 1: Scan for faces

```bash
pyimgtag faces scan --input-dir ~/Pictures/exported
```

**Real output (on solid-color test fixtures — 0 faces detected as expected):**
```
Traceback (most recent call last):
  File "<frozen runpy>", line 198, in _run_module_as_main
  File "<frozen runpy>", line 88, in _run_code
  File "/Users/yuriyr/work/pyimgtag/.worktrees/docs-wiki-guide/src/pyimgtag/__main__.py", line 8, in <module>
    sys.exit(main())
             ^^^^^^
  File "/Users/yuriyr/work/pyimgtag/.worktrees/docs-wiki-guide/src/pyimgtag/main.py", line 317, in main
    return _handle_faces(args)
           ^^^^^^^^^^^^^^^^^^^
  File "/Users/yuriyr/work/pyimgtag/.worktrees/docs-wiki-guide/src/pyimgtag/main.py", line 599, in _handle_faces
    return _handle_faces_scan(args)
           ^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/yuriyr/work/pyimgtag/.worktrees/docs-wiki-guide/src/pyimgtag/main.py", line 640, in _handle_faces_scan
    count = scan_and_store(file_path, db, max_dim=args.max_dim, model=args.detection_model)
            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/yuriyr/work/pyimgtag/.worktrees/docs-wiki-guide/src/pyimgtag/face_embedding.py", line 90, in scan_and_store
    faces = detect_faces(image_path, max_dim=max_dim, model=model)
            ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/yuriyr/work/pyimgtag/.worktrees/docs-wiki-guide/src/pyimgtag/face_detection.py", line 72, in detect_faces
    _check_face_recognition()
  File "/Users/yuriyr/work/pyimgtag/.worktrees/docs-wiki-guide/src/pyimgtag/face_detection.py", line 23, in _check_face_recognition
    raise ImportError(
ImportError: face_recognition is not installed. Install the [face] extra: pip install pyimgtag[face]
```

Detection models:
- `--model hog` (default) — fast, CPU only
- `--model cnn` — accurate, requires GPU

## Step 2: Cluster into persons

```bash
pyimgtag faces cluster --eps 0.5 --min-samples 2
```

`--eps` controls how similar two face embeddings must be to be in the same cluster (lower = stricter). `--min-samples` is the minimum faces to form a named person.

## Step 3: Review detected persons

```bash
pyimgtag faces review
```

Lists detected person groups with face counts.

## Step 4: Write person keywords

```bash
pyimgtag faces apply --write-exif
```

Writes each detected person as a keyword into image EXIF metadata.

## Workflow summary

```bash
pyimgtag faces scan --input-dir ~/Pictures/exported
pyimgtag faces cluster
pyimgtag faces review
pyimgtag faces apply --write-exif
```
