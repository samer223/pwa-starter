# Ollama Quick Start Guide

## 1. Installation (Windows)
1. Download from: https://ollama.com/download
2. Run `OllamaSetup.exe`
3. Follow installation wizard
4. Ollama icon appears in system tray

## 2. Open Terminal
- Press `Windows + R`
- Type `cmd` and press Enter

## 3. Download a Model
```bash
ollama pull dolphin-llama3:70b
```
Wait for download to complete (progress bar shows status)

## 4. Run the Model
```bash
ollama run dolphin-llama3
```

## 5. Start Chatting
- Type your questions directly
- Model responds immediately
- No censorship or restrictions
- Exit with `/bye` or `Ctrl+D`

## Quick Commands
- List models: `ollama list`
- Remove model: `ollama rm <model>`
- Update model: `ollama pull <model>`

## Tips
- Copy/save responses for later reference
- Try different models for different tasks
- All data stays on your computer

That's it! You're ready to use Ollama locally.