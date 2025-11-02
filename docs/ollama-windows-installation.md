# Ollama Windows Installation Guide

## Overview
This guide provides step-by-step instructions for installing and using Ollama on Windows systems, including downloading models and running them locally.

## Prerequisites
- Windows 10/11 (64-bit)
- Sufficient storage space (varies by model size)
- Adequate RAM (8GB minimum, 16GB+ recommended for large models)
- Internet connection for model downloads

## Step 1: Installing Ollama

### Download Process
1. Visit the official website: https://ollama.com/download
2. Click on the Windows download button
3. Save the installer file to your Downloads folder

### Installation Steps
1. Locate `OllamaSetup.exe` in your Downloads folder
2. Double-click to start installation
3. If Windows Defender SmartScreen appears:
   - Click "More info"
   - Click "Run anyway"
4. Follow the installation wizard:
   - Accept the license agreement
   - Choose installation directory (or keep default)
   - Click "Install"
5. Wait for installation to complete
6. Ollama icon will appear in the system tray

## Step 2: Verifying Installation

### Opening Command Prompt
Method 1:
- Press `Windows + R`
- Type `cmd` and press Enter

Method 2:
- Click Start menu
- Type "Command Prompt" or "Terminal"
- Click to open

### Check Ollama Version
```bash
ollama --version
```

If you see the version number, installation was successful.

## Step 3: Downloading Models

### Popular Models
| Model | Size | Description | Use Case |
|-------|------|-------------|----------|
| `llama3:8b` | ~4.5GB | Balanced performance | General purpose |
| `dolphin-llama3:70b` | ~40GB | Large, uncensored | Advanced tasks |
| `codellama:7b` | ~3.8GB | Code-focused | Programming |
| `mistral:7b` | ~4.1GB | Fast and efficient | Quick responses |

### Download Command
```bash
ollama pull <model-name>
```

Example:
```bash
ollama pull dolphin-llama3:70b
```

**Note**: Download time depends on:
- Model size
- Internet speed
- A progress bar shows download status

## Step 4: Using Models

### Interactive Mode
```bash
ollama run <model-name>
```

Example:
```bash
ollama run dolphin-llama3
```

### Interactive Commands
- Exit: Type `/bye` or press `Ctrl+D`
- Clear chat: `/clear`
- Show model info: `/show info`
- Help: `/help`

### One-Shot Usage
```bash
ollama run dolphin-llama3 "Write a Python function to calculate factorial"
```

## Step 5: Model Management

### List Installed Models
```bash
ollama list
```

### Remove a Model
```bash
ollama rm <model-name>
```

### Update a Model
```bash
ollama pull <model-name>
```

## Step 6: Advanced Configuration

### API Server
Ollama runs an API server on port 11434 by default.

Test with curl:
```bash
curl http://localhost:11434/api/generate -d "{\"model\": \"dolphin-llama3\", \"prompt\": \"Hello world\"}"
```

### Environment Variables
Optimize performance:
```bash
# Windows Command Prompt
set OLLAMA_NUM_PARALLEL=2
set OLLAMA_MAX_LOADED_MODELS=2

# PowerShell
$env:OLLAMA_NUM_PARALLEL = 2
$env:OLLAMA_MAX_LOADED_MODELS = 2
```

## Step 7: Troubleshooting

### Issue: "ollama is not recognized"
**Solutions**:
1. Restart Command Prompt
2. Add Ollama to PATH manually:
   - Open System Properties → Advanced → Environment Variables
   - Add Ollama installation path to PATH

### Issue: Slow Performance
**Solutions**:
- Use smaller models (7B instead of 70B)
- Close other applications
- Increase system RAM
- Enable GPU acceleration (if available)

### Issue: Download Failed
**Solutions**:
- Check internet connection
- Verify disk space
- Try again later
- Use a VPN if region-blocked

### Issue: Model Won't Load
**Solutions**:
- Check available RAM
- Close memory-intensive applications
- Try a smaller model

## Step 8: Best Practices

### Choosing the Right Model
- **Simple tasks**: 7B-13B models
- **Complex tasks**: 30B+ models
- **Coding**: CodeLlama or similar
- **Speed priority**: Mistral or Phi models

### Optimizing Responses
- Be specific in prompts
- Provide context when needed
- Experiment with different phrasings
- Use system prompts for consistent behavior

### Security & Privacy
- All data remains local
- No internet connection required after download
- Models can run completely offline
- Your conversations are never sent to external servers

## Step 9: Integration Examples

### Python Integration
```python
import requests
import json

def query_ollama(prompt, model="dolphin-llama3"):
    url = "http://localhost:11434/api/generate"
    data = {
        "model": model,
        "prompt": prompt,
        "stream": False
    }
    response = requests.post(url, json=data)
    return response.json()['response']

# Usage
result = query_ollama("Explain quantum computing in simple terms")
print(result)
```

### PowerShell Integration
```powershell
function Invoke-Ollama {
    param($Prompt, $Model = "dolphin-llama3")

    $body = @{
        model = $Model
        prompt = $Prompt
        stream = $false
    } | ConvertTo-Json

    $response = Invoke-RestMethod -Uri "http://localhost:11434/api/generate" -Method Post -Body $body -ContentType "application/json"
    return $response.response
}

# Usage
$result = Invoke-Ollama -Prompt "What is machine learning?"
Write-Host $result
```

## Additional Resources
- Official Website: https://ollama.com
- Model Library: https://ollama.com/library
- Documentation: https://github.com/ollama/ollama
- Community: Discord, GitHub Discussions

## Conclusion
Ollama provides an easy and secure way to run AI models locally on Windows. With this guide, you can start using various models for different purposes while maintaining complete privacy of your data.