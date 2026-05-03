# Scoring Photos

`pyimgtag judge` scores photos using an Ollama vision model against a 13-criterion professional photography rubric. Each photo receives a weighted **integer** score on a **1–10 scale** with no decimal component. Results are ranked from best to weakest, making it straightforward to shortlist your best shots from a large set.

Scoring works by sending each image to the model with a structured prompt. The model returns a whole-number rating per criterion; pyimgtag multiplies each by its weight, sums them, normalises, and rounds to a whole number 1–10.

> **Breaking change:** the rating scale moved from decimal `1.0–5.0` to integer `1–10` in version 0.7.0. Old judge results stored on the previous scale are still readable but round to integers.

---

## Quick Start

Score all photos in a folder:
```
pyimgtag judge --input-dir ~/exports/shoot-2026-04-15
```

Score up to 20 photos and save results to JSON:
```
pyimgtag judge --input-dir ~/exports/shoot-2026-04-15 --limit 20 --output-json results.json
```

Show only photos scoring 8 or above with per-criterion breakdown:
```
pyimgtag judge --input-dir ~/exports/shoot-2026-04-15 --min-score 8 --verbose
```

Score from an Apple Photos library (macOS) and sort by name:
```
pyimgtag judge --photos-library ~/Pictures/Photos\ Library.photoslibrary --sort-by name
```

---

## The 13 Criteria

| Criterion | Weight | What is assessed |
|---|---|---|
| `impact` | 10 | Emotional pull and memorability — does the image stop you? |
| `composition_center` | 10 | Visual flow, balance, and a clear centre of interest |
| `technical_excellence` | 9 | Exposure quality, retouching, and overall finish |
| `story_subject` | 8 | Clear subject and discernible meaning or narrative |
| `lighting` | 8 | Quality, control, and mood support of the light |
| `focus_sharpness` | 8 | Critical detail is sharp where it needs to be |
| `creativity_style` | 6 | Originality of treatment and personal style |
| `exposure_tonal` | 6 | Highlights and shadows held under control |
| `color_mood` | 5 | Colour balance and fit with the intended mood |
| `presentation_crop` | 4 | Crop choice, framing, and aspect ratio |
| `noise_cleanliness` | 4 | Clean detail with no distracting grain or noise |
| `edit_integrity` | 4 | Absence of halos, overprocessing, and clone artefacts |
| `subject_separation` | 3 | Subject stands out clearly from the background |

Total weight: 85. Each criterion is rated 1–10 by the model; the final `weighted_score` is the rounded weighted average over the same 1–10 range.

---

## Score Scale

| Score | Label | Meaning |
|---|---|---|
| 10 | Outstanding | Near-perfect; portfolio or publication quality |
| 9 | Outstanding | Technically and artistically excellent |
| 8 | Strong | High quality; only minor weaknesses |
| 7 | Solid | Good image; a few areas to improve |
| 5 – 6 | Acceptable | Usable but has notable flaws |
| ≤ 4 | Weak | Significant technical or artistic problems |

---

## All Flags

| Flag | Default | Description |
|---|---|---|
| `--input-dir PATH` | — | Exported image folder to scan |
| `--photos-library PATH` | — | Apple Photos library (macOS only) |
| `--extensions EXT,...` | `jpg,jpeg,heic,png,tiff,webp` | File types to include |
| `--limit N` | unlimited | Maximum number of images to score |
| `--min-score N` | — | Only show results with weighted score ≥ N (integer 1–10) |
| `--sort-by score\|name` | `score` | Final sort order of results |
| `--output-json FILE` | — | Write ranked results to a JSON file |
| `--verbose` | false | Show per-criterion score breakdown |
| `--no-recursive` | false | Do not scan subdirectories |
| `--backend ollama\|anthropic\|openai\|gemini` | `ollama` | Vision-model backend (same as `pyimgtag run`) |
| `--model NAME` | backend default | `gemma4:e4b` / `claude-sonnet-4-6` / `gpt-4o-mini` / `gemini-1.5-flash` |
| `--ollama-url URL` | `http://localhost:11434` | Ollama API base URL (used when `--backend=ollama`) |
| `--api-base URL` | provider default | Override the cloud-API base URL (anthropic / openai / gemini) |
| `--api-key KEY` | env var | Cloud-API key; defaults to the provider's conventional env var |
| `--max-dim N` | `1280` | Maximum image dimension sent to model |
| `--timeout N` | `120` | Per-request timeout in seconds |
| `--write-back` | false | Write `score:N` keyword back to Apple Photos (macOS only) |
| `--write-back-mode overwrite\|append` | `overwrite` | Replace all keywords or merge with existing |
| `--db PATH` | `~/.cache/pyimgtag/progress.db` | Progress DB; judge scores live in the same DB as `run` |
| `--skip-judged` | false | Skip images already in `judge_scores` (resume across re-runs) |
| `--web` / `--no-web` / `--web-host` / `--web-port` / `--no-browser` | — | Live dashboard knobs (default port `8770`) |

---

## Sample Output

**Brief mode (default):**
```
[1/5] DSC_0142.jpg → 9/10 outstanding  | + impact, composition_center | - subject_separation, presentation_crop
[2/5] DSC_0089.jpg → 8/10 strong       | + lighting, focus_sharpness  | - color_mood, creativity_style
[3/5] DSC_0201.jpg → 8/10 strong       | + impact, technical_excellence | - noise_cleanliness, edit_integrity
[4/5] DSC_0055.jpg → 7/10 solid        | + story_subject, focus_sharpness | - subject_separation, color_mood
[5/5] DSC_0310.jpg → 4/10 weak         | + presentation_crop          | - focus_sharpness, exposure_tonal
```

**Verbose mode (`--verbose`):**
```
[1/5] DSC_0142.jpg
  Score:   9/10  (core: 9, visible: 9)
  Best:    impact=10, composition_center=10, technical_excellence=10
  Weakest: subject_separation=7, presentation_crop=8, color_mood=8
  Verdict: Strong storytelling and composition; could push subject separation further.
```

---

## JSON Output

Pass `--output-json FILE` to write the full ranked list. Each entry contains:

```json
[
  {
    "file_path": "/Users/you/exports/shoot-2026-04-15/DSC_0142.jpg",
    "file_name": "DSC_0142.jpg",
    "weighted_score": 9,
    "core_score": 9,
    "visible_score": 9,
    "verdict": "Strong storytelling and composition; could push subject separation further.",
    "scores": {
      "impact": 10,
      "composition_center": 10,
      "technical_excellence": 10,
      "story_subject": 9,
      "lighting": 9,
      "focus_sharpness": 10,
      "creativity_style": 8,
      "exposure_tonal": 9,
      "color_mood": 8,
      "presentation_crop": 8,
      "noise_cleanliness": 9,
      "edit_integrity": 9,
      "subject_separation": 7
    }
  }
]
```

Fields:

| Field | Description |
|---|---|
| `file_path` | Absolute path to the image |
| `file_name` | Filename only |
| `weighted_score` | Final weighted score, integer 1–10 |
| `core_score` | Average over highest-weight artistic criteria, integer 1–10 |
| `visible_score` | Average over technical criteria, integer 1–10 |
| `verdict` | One-sentence summary from the model |
| `scores.*` | Raw 1–10 integer rating for each of the 13 criteria |

---

## Tips

**Start small.** Use `--limit 20` on a first pass to verify the model is returning sensible scores before running over hundreds of images.

**Shortlist quickly.** Pipe a session to `--min-score 8 --output-json keepers.json` to build a candidate file for your edit or client delivery workflow.

**Combine with tagging.** Run `pyimgtag run` first to tag images, then `pyimgtag judge` to rank them. Both write to separate outputs and can be combined downstream.

**Inspect borderline shots.** Use `--verbose` together with `--min-score 7` to see which criteria are dragging an otherwise good image below your cutoff — often a single fixable issue.

**Adjust the model.** The default `gemma4:e4b` is a good balance of speed and quality. Larger models (e.g. `llava:34b`) may give more nuanced ratings for fine-art or commercial work but are slower.

**Long shoots.** For 500+ images, set `--timeout 180` and run overnight. Use `--output-json` so results survive if the run is interrupted; re-run with `--limit` to top up.

---

See also: **[Use-Case Diagrams](Use-Case-Diagrams)** for a visual walkthrough of the judge pipeline (and every other subcommand).
