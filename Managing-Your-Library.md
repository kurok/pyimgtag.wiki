# Managing Your Library

Reprocess photos, find cleanup candidates, and manage tags across your database.

→ Example scripts: [`06_cleanup_candidates.sh`](https://github.com/kurok/pyimgtag/blob/main/examples/06_cleanup_candidates.sh), [`07_tag_management.sh`](https://github.com/kurok/pyimgtag/blob/main/examples/07_tag_management.sh), [`10_dedup_and_reprocess.sh`](https://github.com/kurok/pyimgtag/blob/main/examples/10_dedup_and_reprocess.sh)

## Cleanup candidates

List photos the AI flagged for deletion:

```bash
pyimgtag cleanup
```

**Real output:**
```
Cleanup candidates (delete): 1

  [delete]  /Users/yuriyr/work/pyimgtag/.worktrees/docs-wiki-guide/examples/fixtures/mountain_hike.jpg  | 2026-04-16  | tags: screenshot, text, blurry
```

```bash
# Also include 'review' (uncertain) candidates
pyimgtag cleanup --include-review
```

**Real output:**
```
Cleanup candidates (delete + review): 2

  [delete]  /Users/yuriyr/work/pyimgtag/.worktrees/docs-wiki-guide/examples/fixtures/mountain_hike.jpg  | 2026-04-16  | tags: screenshot, text, blurry
  [review]  /Users/yuriyr/work/pyimgtag/.worktrees/docs-wiki-guide/examples/fixtures/sunset_beach.jpg  | 2026-04-16  | tags: office, meeting, laptop, whiteboard
```

These are read-only listings. Delete the files manually after inspection.

## Reprocess: reset and re-tag

After improving your prompt or switching models, reset and re-tag:

```bash
# Reset only failed entries, then re-run
pyimgtag reprocess --status error
pyimgtag run --input-dir ~/Pictures/exported
```

**Real output:**
```
Reset 0 entries for reprocessing.
```

```bash
# Reset everything (full re-tag)
pyimgtag reprocess
pyimgtag run --input-dir ~/Pictures/exported
```

## Tag management

### List all tags

```bash
pyimgtag tags list
```

**Real output:**
```
TAG           COUNT
--------------------
alpine        1
architecture  1
beach         1
blurry        1
candles       1
city          1
dinner        1
family        1
food          1
golden-hour   1
hiking        1
laptop        1
meeting       1
mountain      1
ocean         1
office        1
people        1
screenshot    1
snow          1
street        1
sunset        1
text          1
trail         1
waves         1
whiteboard    1

25 unique tag(s).
```

### Rename a tag

```bash
pyimgtag tags rename golden-hour golden_hour
```

**Real output:**
```
Renamed 'golden-hour' → 'golden_hour' in 1 image(s).
```

### After rename

```bash
pyimgtag tags list
```

**Real output:**
```
TAG           COUNT
--------------------
alpine        1
architecture  1
beach         1
blurry        1
candles       1
city          1
dinner        1
family        1
food          1
golden_hour   1
hiking        1
laptop        1
meeting       1
mountain      1
ocean         1
office        1
people        1
screenshot    1
snow          1
street        1
sunset        1
text          1
trail         1
waves         1
whiteboard    1

25 unique tag(s).
```

### Merge tags

`pyimgtag tags merge` takes two positional args: `SOURCE_TAG TARGET_TAG`.
The source is removed; its photos receive the target tag.

```bash
# Move every 'street' photo onto 'urban' (and drop 'street')
pyimgtag tags merge street urban
pyimgtag tags merge city urban

# Preview without writing
pyimgtag tags merge city urban --dry-run
```

> Older drafts of this page used `--into` — that flag never shipped.
> The current syntax is two positional args.

### Delete a tag

```bash
pyimgtag tags delete screenshot
pyimgtag tags delete screenshot --dry-run    # preview
```

### Rename a tag

```bash
pyimgtag tags rename golden-hour golden_hour
pyimgtag tags rename golden-hour golden_hour --dry-run
```
