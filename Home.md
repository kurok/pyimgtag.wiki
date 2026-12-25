# pyimgtag Wiki

Tag images using a local Gemma model for searchable tags, with optional Apple Photos integration on macOS.

## Quick Links
- [macOS Setup](macOS-Setup)
- [Linux Setup](Linux-Setup)
- [Windows Setup](Windows-Setup)
- [16 GB RAM Model Guide (Linux, Windows, macOS)](16GB-RAM-Model-Guide)
- [Platform Troubleshooting](Platform-Troubleshooting)
- [Full documentation](https://kurok.github.io/pyimgtag/)
- [GitHub repository](https://github.com/kurok/pyimgtag)

## What is pyimgtag?

pyimgtag analyses images with a vision model and generates 1–5 descriptive tags per photo. It can also score photos on an integer 1–10 quality scale with a model-written reason (`pyimgtag judge`).

By default the model runs **on-device** through a locally-running Gemma 4 model via [Ollama](https://ollama.ai), so your photos never leave your computer. Starting in 0.8.0 you can also point pyimgtag at:

- a **remote Ollama** server with `--ollama-url http://host:11434`
- one of three **hosted vision APIs** with `--backend anthropic | openai | gemini`

See **[Choosing a Backend](Choosing-a-Backend)** for the full matrix of provider defaults, environment variables, and trade-offs.

For a visual walkthrough of every subcommand's algorithm, see **[Use-Case Diagrams](Use-Case-Diagrams)**.

**Works on macOS, Linux, and Windows.** Apple Photos integration is macOS-only.

| Feature | macOS | Linux | Windows |
|---|---|---|---|
| Image tagging via Ollama | ✅ | ✅ | ✅ |
| EXIF reading / writing | ✅ | ✅ | ✅ |
| Reverse geocoding | ✅ | ✅ | ✅ |
| HEIC support (pillow-heif) | ✅ | ✅ | ✅ |
| HEIC via sips (fast) | ✅ | ❌ | ❌ |
| Apple Photos scanning | ✅ | ❌ | ❌ |
| Apple Photos write-back | ✅ | ❌ | ❌ |
| Face management (detect / cluster / apply) | ✅ | ✅ | ✅ |
| Parallel face scan (`--jobs`) | ✅ | ✅ | ✅ |
| Face naming: Apple Photos import / reference images / screen OCR | ✅ all three | ✅ references only | ✅ references only |
| RAW support (rawpy) | ✅ | ✅ | ✅ |
| Local webapp (Dashboard / Review / Faces / Tags / Query / Search / Events / Judge / Insights / Map / Timeline / Dedup / Edit / About) | ✅ | ✅ | ✅ |
