# pyimgtag Wiki

Tag images using a local Gemma model for searchable tags, with optional Apple Photos integration on macOS.

## Quick Links
- [macOS Setup](macOS-Setup)
- [Linux Setup](Linux-Setup)  
- [Windows Setup](Windows-Setup)
- [Platform Troubleshooting](Platform-Troubleshooting)
- [Full documentation](https://kurok.github.io/pyimgtag/)
- [GitHub repository](https://github.com/kurok/pyimgtag)

## What is pyimgtag?

pyimgtag uses a locally-running Gemma 4 model (via Ollama) to analyse images and generate 1–5 descriptive tags per photo. It can also score photos against a 13-criterion professional rubric on an integer 1–10 scale (`pyimgtag judge`). Everything runs on-device — no cloud, no data leaves your computer.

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
| Face management | ✅ | ❌ | ❌ |
| RAW support (rawpy) | ✅ | ✅ | ✅ |
