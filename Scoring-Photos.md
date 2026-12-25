# Scoring Photos

`pyimgtag judge` scores photos with a vision model on an **integer 1–10 scale**
plus a concise 2–4 sentence natural-language `reason`. Results are ranked from
best to weakest, making it straightforward to shortlist your strongest shots
from a large shoot.

The prompt asks the model to weigh **impact / creativity / storytelling**,
**technical quality** (focus, sharpness, exposure, lighting, color), and
**composition**, returning a single integer `score` (1–10) and `reason`.

> **History:** Older versions used a 13-criterion weighted rubric (and decimal
> `1.0–5.0` before v0.7.0). Legacy DB rows remain readable and continue to
> surface in the Judge UI and JSON output.

---

## Quick Start

Score all photos in a folder:
```bash
pyimgtag judge --input-dir ~/exports/shoot-2026-04-15
```

Score up to 20 photos and save results to JSON:
```bash
pyimgtag judge --input-dir ~/exports/shoot-2026-04-15 --limit 20 --output-json results.json
```

Show only photos scoring 8 or above with the model's written reason:
```bash
pyimgtag judge --input-dir ~/exports/shoot-2026-04-15 --min-score 8 --verbose
```

Score from an Apple Photos library (macOS) and sort by name:
```bash
pyimgtag judge --photos-library ~/Pictures/Photos\ Library.photoslibrary --sort-by name
```

---

## Score Scale

| Score | Label | Meaning |
|---|---|---|
| 10 | Outstanding | Competition-level; no obvious flaws |
| 9 | Excellent | Near professional level |
| 7 – 8 | Strong | Good quality and composition |
| 4 – 6 | Average | Some strengths with noticeable issues |
| 1 – 3 | Poor | Major technical flaws or no clear subject |

---

## All Flags

| Flag | Default | Description |
|---|---|---|
| `--input-dir PATH` | — | Exported image folder to scan |
| `--photos-library PATH` | — | Apple Photos library (macOS only) |
| `--extensions EXT,...` | `jpg,jpeg,heic,png,tif,tiff,webp` | File types to include |
| `--include-video` | false | Also score video clips (scores the middle frame via `ffmpeg`/`ffprobe`) |
| `--video-extensions EXT,...` | `mp4,mov,m4v` | Video extensions when `--include-video` is set |
| `--limit N` | unlimited | Maximum number of images to score |
| `--min-score N` | — | Only show results with score ≥ N (integer 1–10) |
| `--sort-by score\|name` | `score` | Final sort order of results |
| `--output-json FILE` | — | Write ranked results to a JSON file |
| `--verbose` / `-v` | false | Show the model's `reason` for each score |
| `--no-recursive` | false | Do not scan subdirectories |
| `--backend ollama\|anthropic\|openai\|gemini` | `ollama` | Vision-model backend (same as `pyimgtag run`) |
| `--model NAME` | backend default | `gemma4:e4b` / `claude-sonnet-4-6` / `gpt-4o-mini` / `gemini-1.5-flash` |
| `--ollama-url URL` | `$OLLAMA_URL` or `http://localhost:11434` | Ollama API base URL (used when `--backend=ollama`) |
| `--api-base URL` | provider default | Override the cloud-API base URL (anthropic / openai / gemini) |
| `--api-key KEY` | env var | Cloud-API key; defaults to the provider's conventional env var |
| `--max-dim N` | `1280` | Maximum image dimension sent to model |
| `--timeout N` | `120` | Per-request timeout in seconds |
| `--jobs N` / `-j N` | `1` | Concurrent model requests (`0` = auto: 2 for Ollama, up to 8 for cloud) |
| `--max-rps RPS` | unlimited | Cap model requests per second across all workers |
| `--write-back` | false | Write `score:N` keyword back to Apple Photos (macOS only) |
| `--write-back-mode overwrite\|append` | `overwrite` | Replace all keywords or merge with existing |
| `--db PATH` | `$PYIMGTAG_DB` or `~/.cache/pyimgtag/progress.db` | Progress DB; judge scores live in the same DB as `run` |
| `--skip-judged` | false | Skip images already in `judge_scores` (resume across re-runs) |
| `--web` / `--no-web` / `--web-host` / `--web-port` / `--no-browser` | — | Live dashboard knobs (default port `8770`) |

---

## Sample Output

**Brief mode (default):**
```
[1/5] DSC_0142.jpg → 9/10 excellent
[2/5] DSC_0089.jpg → 8/10 strong
[3/5] DSC_0201.jpg → 8/10 strong
[4/5] DSC_0055.jpg → 7/10 strong
[5/5] DSC_0310.jpg → 3/10 poor
```

**Verbose mode (`--verbose`):**
```
[1/5] DSC_0142.jpg
  Score:  9/10 (excellent)
  Reason: Crisp focus on the subject with clean separation against warm golden-hour light. Balanced rule-of-thirds framing and well-controlled highlights give the shot strong visual impact.
```

---

## JSON Output

Pass `--output-json FILE` to write the full ranked list. Each entry contains:

```json
[
  {
    "file_path": "/Users/you/exports/shoot-2026-04-15/DSC_0142.jpg",
    "file_name": "DSC_0142.jpg",
    "score": 9,
    "weighted_score": 9,
    "core_score": 9,
    "visible_score": 9,
    "verdict": "",
    "reason": "Crisp focus on the subject with clean separation against warm golden-hour light. Balanced rule-of-thirds framing and well-controlled highlights give the shot strong visual impact."
  }
]
```

Fields:

| Field | Description |
|---|---|
| `file_path` | Absolute path to the image |
| `file_name` | Filename only |
| `score` | Overall score, integer 1–10 |
| `weighted_score` | Compatibility alias equal to `score` |
| `core_score` / `visible_score` | Legacy compatibility fields; both equal `score` for new runs |
| `verdict` | Legacy field — empty string for new runs; populated only for legacy 13-criterion rows |
| `reason` | 2–4 sentence explanation written by the model |

---

## Tips

- **Start small.** Use `--limit 20` on a first pass to verify the model is returning sensible scores before running over hundreds of images.
- **Shortlist quickly.** Run `--min-score 8 --output-json keepers.json` to build a candidate list; all scored photos are still saved to `judge_scores` before `--min-score` filtering so `--skip-judged` won't rescore them.
- **16 GB RAM machines.** On 16 GB RAM systems (especially CPU-only), use `--model gemma3:4b --jobs 1 --timeout 300 --no-web` — see **[16 GB RAM Model Guide](16GB-RAM-Model-Guide)**.
- **Long shoots.** Pass `--skip-judged` so interrupted runs resume cleanly.

---

See also: **[Use-Case Diagrams](Use-Case-Diagrams)** for a visual walkthrough of the judge pipeline (and every other subcommand).
