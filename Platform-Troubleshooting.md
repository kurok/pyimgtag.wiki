# Platform Troubleshooting

Quick reference for common errors across all platforms.

## Common Errors (All Platforms)

### `Connection refused` — Ollama not running
```bash
# Start Ollama
ollama serve          # Linux / Windows (PowerShell)
brew services start ollama  # macOS
sudo systemctl start ollama # Linux (systemd)
```

### `model "gemma4:e4b" not found`
```bash
ollama pull gemma4:e4b
```

### Ollama model too slow
- Ensure Ollama is using GPU acceleration (check `ollama ps`)
- Reduce image size with `--max-dim 640`
- On Apple Silicon, Ollama uses Metal automatically

### `exiftool: command not found`
EXIF writing is disabled. Install exiftool:
- macOS: `brew install exiftool`
- Ubuntu/Debian: `sudo apt-get install libimage-exiftool-perl`
- Windows: `choco install exiftool` or download from exiftool.org

### HEIC images not loading
```bash
pip install pillow-heif
```
On macOS, HEIC conversion also works via built-in `sips` without any extra package.

### RAW images not loading
```bash
pip install rawpy
# or reinstall with the raw extra:
pip install "pyimgtag[raw]"
```

## macOS-Specific

### `Operation not permitted` on Photos library
Grant **Full Disk Access** to your terminal:
System Settings → Privacy & Security → Full Disk Access → add Terminal or iTerm2

### `--write-back` not working
- Verify macOS: `python3 -c "import sys; print(sys.platform)"`  (must be `darwin`)
- Check photoscript is installed: `pip install photoscript`
- Ensure Photos app is running

### Apple Silicon vs Intel
Both architectures are supported. Ollama automatically uses:
- Apple Silicon: Metal GPU acceleration
- Intel Mac: CPU only (slower)

## Linux-Specific

### Permission denied on photo directory
```bash
ls -la /path/to/photos   # check permissions
chmod +r /path/to/photos  # fix read permission
```

### `--write-back` produces a warning
Expected behaviour. `--write-back` is macOS-only (requires AppleScript). Use `--write-exif` on Linux to write tags to EXIF metadata instead.

## Windows-Specific

### `'pyimgtag' is not recognized as a command`
Python's Scripts folder is not in PATH. Fix:
1. Reinstall Python and check **"Add Python to PATH"**
2. Or add manually: `C:\Users\<you>\AppData\Local\Programs\Python\Python311\Scripts`

### Long path errors
Enable long path support (run PowerShell as Administrator):
```powershell
Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" `
  -Name "LongPathsEnabled" -Value 1
```

### Slow performance
- Use `--max-dim 640` to resize images before sending to Ollama
- Ensure Ollama is using GPU: check NVIDIA/AMD GPU setup in Ollama docs
