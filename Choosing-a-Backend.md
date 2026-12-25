# Choosing a Backend

Starting in **0.8.0**, `pyimgtag run` and `pyimgtag judge` support four interchangeable vision-model backends. They all use the same prompt and JSON schema — switching backends does not change the shape of your output, only which engine produced it. You pick a backend with `--backend BACKEND`.

## Provider matrix

| Backend     | Default model         | Auth env var                          | Cost model            | Image leaves device? |
|-------------|-----------------------|---------------------------------------|-----------------------|----------------------|
| `ollama`    | `gemma4:e4b`          | none (uses `--ollama-url`)            | local compute only    | **No**               |
| `anthropic` | `claude-sonnet-4-6`   | `ANTHROPIC_API_KEY`                   | per-token billing     | Yes (to Anthropic)   |
| `openai`    | `gpt-4o-mini`         | `OPENAI_API_KEY`                      | per-token billing     | Yes (to OpenAI)      |
| `gemini`    | `gemini-1.5-flash`    | `GOOGLE_API_KEY` (or `GEMINI_API_KEY`)| per-token billing     | Yes (to Google)      |

> EXIF GPS handling is unaffected by your backend choice. pyimgtag still resolves coordinates locally with the OpenStreetMap Nominatim cache; your image bytes never leave the machine just because you have GPS in EXIF.

## When to use which

- **Local Ollama (default)** — privacy-first, no per-image cost, works offline. Quality depends on the model you have pulled (`gemma4:e4b` is the default on 24 GB+ RAM / 12 GB+ VRAM systems; on **16 GB RAM** Linux, Windows, or macOS machines keeping Ollama + `pyimgtag` ≤ 12 GB, use `gemma3:4b` or another lighter vision model — see **[16 GB RAM Model Guide](16GB-RAM-Model-Guide)**).
- **Remote Ollama** — same model surface as local, but offload compute to a GPU host on your LAN. Use `--ollama-url http://gpu-host:11434`. The `--backend` flag stays `ollama`.
- **Anthropic Claude** — strongest multi-image scene description and detailed judge reasons; good when you need scoring feedback to read like an editor's notes. The default `claude-sonnet-4-6` balances quality and cost; use `--model claude-opus-4-7` for the highest-quality runs.
- **OpenAI** — fast and cheap with `gpt-4o-mini`, very accurate tagging. `gpt-4o` is the higher-quality option. Native JSON-mode keeps response parsing reliable.
- **Gemini** — strong image understanding and the cheapest of the three hosted options at the `gemini-1.5-flash` tier. Switch to `gemini-1.5-pro` for higher fidelity.

## Quick start

```bash
# Default — local Ollama, no auth needed
pyimgtag run --input-dir ~/photos

# Remote Ollama (still --backend=ollama)
pyimgtag run --input-dir ~/photos --ollama-url http://gpu-host:11434

# Anthropic Claude
ANTHROPIC_API_KEY=sk-ant-... pyimgtag run --input-dir ~/photos --backend anthropic

# OpenAI with a custom model
OPENAI_API_KEY=sk-... pyimgtag run --input-dir ~/photos \
  --backend openai --model gpt-4o

# Gemini
GOOGLE_API_KEY=... pyimgtag run --input-dir ~/photos --backend gemini

# pyimgtag judge accepts the same flags
ANTHROPIC_API_KEY=sk-ant-... pyimgtag judge --input-dir ~/photos \
  --backend anthropic --min-score 8 --output-json keepers.json
```

## Common flags

| Flag                  | Applies to                         | What it does                                                                 |
|-----------------------|------------------------------------|------------------------------------------------------------------------------|
| `--backend BACKEND`   | `run`, `watch`, `judge`, `events name` | Selects the provider. Values: `ollama`, `anthropic`, `openai`, `gemini` (`events name` supports `ollama` only). |
| `--model NAME`        | `run`, `watch`, `judge`, `events name` | Overrides the per-backend default model.                                     |
| `--ollama-url URL`    | `run`, `watch`, `judge`, `events name`, `preflight` | Used when `--backend=ollama`. Points at any Ollama-compatible HTTP server.   |
| `--api-base URL`      | `run`, `watch`, `judge`            | Override the cloud-API endpoint root (for self-hosted gateways or proxies).  |
| `--api-key KEY`       | `run`, `watch`, `judge`            | Pass the cloud key on the command line instead of via an env var.            |
| `PYIMGTAG_BACKEND`    | environment                        | Sets the default `--backend` value.                                          |

## How a request is built

1. **Image preprocessing is identical across backends.** HEIC and RAW inputs are routed through `sips` / `exiftool` / `rawpy` first; the result is resized to `--max-dim` (default 1280 longest edge), encoded as JPEG quality 85, and base64-encoded. The same bytes are sent to whichever backend you picked.
2. **The prompt is identical across backends.** For `run` it asks for the strict JSON tag/scene/cleanup schema; for `judge` it asks for a single integer 1–10 `score` plus a 2–4 sentence `reason`.
3. **Each backend translates the image + prompt into its native API shape.** The response text is parsed with the same JSON parser, so scores and tags are directly comparable across providers.

## Failure modes

| Symptom                                                                                  | Likely cause / fix                                                                                                              |
|------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| `Error: No API key for backend 'anthropic'. Set the ANTHROPIC_API_KEY environment variable or pass --api-key.` | The env var is unset (or contains only whitespace). Export it or pass `--api-key`.                                              |
| `Error: No API key for backend 'gemini'.`                                                | Set `GOOGLE_API_KEY` or `GEMINI_API_KEY`.                                                                                       |
| `judge failed (<reason>), skipping` for every image                                      | Provider returned an HTTP error or non-JSON text. Run with `--verbose`; check rate limits and account credits.                  |
| `Ollama not available` warning when `--backend` is a cloud one                           | Cosmetic only — preflight no longer probes Ollama for cloud backends as of 0.8.0. Make sure you're on the latest pyimgtag.      |
| Long latency on first call                                                               | Cold start on the provider side, or you're hitting `gpt-4o` / `claude-opus` instead of the lighter default. Pass `--limit 5` to verify. |

## Mermaid: backend dispatch

The `run` and `judge` handlers route each image through whichever client `--backend` selected, but everything before and after is shared:

```mermaid
flowchart TD
    A([per image]) --> B[prepare_image_b64<br/>HEIC / RAW / resize / JPEG / base64]
    B --> C{--backend?}
    C -- ollama --> O[OllamaClient<br/>POST /api/chat]
    C -- anthropic --> AN[AnthropicClient<br/>POST /v1/messages]
    C -- openai --> OA[OpenAIClient<br/>POST /v1/chat/completions]
    C -- gemini --> GE[GeminiClient<br/>POST /v1beta/models/...:generateContent]
    O & AN & OA & GE --> P[parse JSON response]
    P --> Q[TagResult / JudgeScores]
    Q --> R[finalize: DB write,<br/>write-back, JSON output]
```

See **[Use-Case Diagrams](Use-Case-Diagrams)** for the full per-subcommand pipelines this fits into.
