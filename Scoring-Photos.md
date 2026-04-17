# Scoring Photos

`pyimgtag judge` scores photos using an Ollama vision model against a 13-criterion professional photography rubric. Each photo receives a weighted score on a 1–5 scale. Results are ranked from best to weakest, making it straightforward to shortlist your best shots from a large set.

Scoring works by sending each image to the model with a structured prompt. The model returns a rating per criterion; pyimgtag multiplies each by its weight, sums them, and normalises to a 1–5 weighted score.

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

Show only photos scoring 4.0 or above with per-criterion breakdown:
```
pyimgtag judge --input-dir ~/exports/shoot-2026-04-15 --min-score 4.0 --verbose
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

Total weight: 85. Each criterion is rated 1–5 by the model; the final `weighted_score` is normalised to the same 1–5 range.

---

## Score Scale

| Score | Label | Meaning |
|---|---|---|
| 5.0 | Exceptional | Near-perfect; portfolio or publication quality |
| 4.5 + | Outstanding | Technically and artistically excellent |
| 4.0 + | Strong | High quality; only minor weaknesses |
| 3.5 + | Solid | Good image; a few areas to improve |
| 3.0 + | Acceptable | Usable but has notable flaws |
| < 3.0 | Weak | Significant technical or artistic problems |

---

## All Flags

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

---

## Sample Output

**Brief mode (default):**
```
Rank  Score  Verdict      File
   1   4.72  outstanding  DSC_0142.jpg
   2   4.31  strong       DSC_0089.jpg
   3   3.95  strong       DSC_0201.jpg
   4   3.48  solid        DSC_0055.jpg
   5   2.81  weak         DSC_0310.jpg
```

**Verbose mode (`--verbose`):**
```
DSC_0142.jpg — weighted: 4.72  verdict: outstanding
  impact               5  (w=10)
  composition_center   5  (w=10)
  technical_excellence 5  (w=9)
  story_subject        4  (w=8)
  lighting             5  (w=8)
  focus_sharpness      5  (w=8)
  creativity_style     4  (w=6)
  exposure_tonal       5  (w=6)
  color_mood           4  (w=5)
  presentation_crop    5  (w=4)
  noise_cleanliness    5  (w=4)
  edit_integrity       5  (w=4)
  subject_separation   4  (w=3)
```

---

## JSON Output

Pass `--output-json FILE` to write the full ranked list. Each entry contains:

```json
[
  {
    "file_path": "/Users/you/exports/shoot-2026-04-15/DSC_0142.jpg",
    "file_name": "DSC_0142.jpg",
    "weighted_score": 4.72,
    "core_score": 4.85,
    "visible_score": 4.72,
    "verdict": "outstanding",
    "scores": {
      "impact": 5,
      "composition_center": 5,
      "technical_excellence": 5,
      "story_subject": 4,
      "lighting": 5,
      "focus_sharpness": 5,
      "creativity_style": 4,
      "exposure_tonal": 5,
      "color_mood": 4,
      "presentation_crop": 5,
      "noise_cleanliness": 5,
      "edit_integrity": 5,
      "subject_separation": 4
    }
  }
]
```

Fields:

| Field | Description |
|---|---|
| `file_path` | Absolute path to the image |
| `file_name` | Filename only |
| `weighted_score` | Final normalised score, 1–5 |
| `core_score` | Score from highest-weight criteria |
| `visible_score` | Score used for display and filtering |
| `verdict` | Label string (exceptional / outstanding / strong / solid / acceptable / weak) |
| `scores.*` | Raw 1–5 model rating for each of the 13 criteria |

---

## Tips

**Start small.** Use `--limit 20` on a first pass to verify the model is returning sensible scores before running over hundreds of images.

**Shortlist quickly.** Pipe a session to `--min-score 4.0 --output-json keepers.json` to build a candidate file for your edit or client delivery workflow.

**Combine with tagging.** Run `pyimgtag run` first to tag images, then `pyimgtag judge` to rank them. Both write to separate outputs and can be combined downstream.

**Inspect borderline shots.** Use `--verbose` together with `--min-score 3.5` to see which criteria are dragging an otherwise good image below your cutoff — often a single fixable issue.

**Adjust the model.** The default `gemma4:e4b` is a good balance of speed and quality. Larger models (e.g. `llava:34b`) may give more nuanced ratings for fine-art or commercial work but are slower.

**Long shoots.** For 500+ images, set `--timeout 180` and run overnight. Use `--output-json` so results survive if the run is interrupted; re-run with `--limit` to top up.
