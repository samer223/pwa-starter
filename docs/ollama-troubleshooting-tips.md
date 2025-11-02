# Ollama Troubleshooting & Best Practices

## Common Issues and Solutions

### Installation Issues

#### Windows Defender/Antivirus Blocking
**Problem**: Installation blocked by security software
**Solution**:
1. Temporarily disable antivirus
2. Add Ollama to exclusions
3. Download from official site only
4. Check digital signature

#### Installation Fails
**Problem**: Setup crashes or fails
**Solution**:
```bash
# Run as Administrator
# Right-click installer → Run as administrator

# Check Windows version
winver
# Ensure Windows 10/11 64-bit

# Clear temp files
rmdir /s %TEMP%
```

### Command Line Issues

#### "ollama is not recognized"
**Problem**: Command not found after installation
**Solutions**:

1. **Restart Command Prompt**
   ```bash
   # Close and reopen cmd
   ```

2. **Add to PATH manually**
   ```bash
   # Check current PATH
   echo %PATH%

   # Add Ollama (default location)
   setx PATH "%PATH%;C:\Users\%USERNAME%\AppData\Local\Programs\Ollama"
   ```

3. **Use full path**
   ```bash
   "C:\Users\%USERNAME%\AppData\Local\Programs\Ollama\ollama.exe" --version
   ```

### Model Download Issues

#### Slow Download Speed
**Solutions**:
```bash
# Check download progress
ollama pull dolphin-llama3:70b

# Use smaller model first
ollama pull llama3:8b

# Download during off-peak hours
# Pause other downloads/streaming
```

#### Download Interrupted
**Problem**: Connection lost during download
**Solution**:
```bash
# Ollama automatically resumes
# Just re-run the same command
ollama pull dolphin-llama3:70b

# Force re-download
ollama rm dolphin-llama3:70b
ollama pull dolphin-llama3:70b
```

#### Insufficient Space
**Problem**: Not enough disk space
**Solution**:
```bash
# Check available space
dir C:\

# Check model sizes
ollama list

# Remove unused models
ollama rm <model-name>

# Change model location
set OLLAMA_MODELS=D:\ollama-models
```

### Performance Issues

#### Slow Response Time
**Solutions**:

1. **Use smaller models**
   ```bash
   # Instead of 70B
   ollama run llama3:8b

   # Or even smaller
   ollama run phi:2.7b
   ```

2. **Optimize settings**
   ```bash
   # Reduce context window
   set OLLAMA_NUM_CTX=2048

   # Limit parallel requests
   set OLLAMA_NUM_PARALLEL=1
   ```

3. **Check system resources**
   ```bash
   # Open Task Manager
   taskmgr

   # Check RAM usage
   # Close unnecessary programs
   ```

#### Out of Memory
**Problem**: Model fails to load
**Solutions**:
```bash
# Try quantized versions
ollama pull llama3:8b-q4_0

# Reduce batch size
set OLLAMA_NUM_BATCH=128

# Enable swap file (Windows)
# System Properties → Advanced → Performance → Virtual Memory
```

### Model Runtime Issues

#### Model Crashes
**Problem**: Model stops responding
**Solution**:
```bash
# Kill Ollama process
taskkill /F /IM ollama.exe

# Restart Ollama service
ollama serve

# Try different model
ollama run mistral
```

#### Corrupted Responses
**Problem**: Garbled or incomplete output
**Solutions**:
```bash
# Re-download model
ollama rm dolphin-llama3
ollama pull dolphin-llama3

# Clear cache
rmdir /s "%LOCALAPPDATA%\Ollama\cache"

# Use stable version
ollama pull dolphin-llama3:stable
```

## Best Practices

### Model Selection Guide

| Task Type | Recommended Model | Size | RAM Needed |
|-----------|------------------|------|------------|
| General Chat | llama3:8b | 4.5GB | 8GB |
| Coding | codellama:7b | 3.8GB | 8GB |
| Advanced Tasks | dolphin-llama3:70b | 40GB | 64GB |
| Fast Responses | mistral:7b | 4.1GB | 8GB |
| Minimal Resources | phi:2.7b | 1.6GB | 4GB |

### Prompt Engineering

#### Effective Prompting
```bash
# Be specific
"Write a Python function that sorts a list of dictionaries by a specific key"

# Provide context
"As a security expert, explain the OWASP Top 10 vulnerabilities"

# Set format
"List 5 pros and cons in bullet points"
```

#### System Prompts
```bash
# Create custom behavior
ollama run dolphin-llama3 --system "You are a helpful coding assistant. Always provide working code examples."
```

### Security Best Practices

#### Data Privacy
- All processing is local
- No data sent to external servers
- Models work offline after download
- Conversations aren't logged by default

#### Network Security
```bash
# Restrict API access
set OLLAMA_HOST=127.0.0.1:11434

# Disable external access
# Windows Firewall → Block port 11434
```

#### Model Integrity
```bash
# Verify model source
ollama list

# Only use official models
# Check https://ollama.com/library
```

### Performance Optimization

#### Windows-Specific Optimizations
```bash
# Disable Windows Search indexing for model folder
# Right-click folder → Properties → Advanced → Uncheck indexing

# Set high priority
start /high ollama serve

# Disable GPU if causing issues
set OLLAMA_GPU_LAYERS=0
```

#### Memory Management
```bash
# Pre-load models
ollama run llama3:8b --keep-alive 10m

# Unload models when not needed
ollama run llama3:8b --keep-alive 0
```

### Advanced Tips

#### Running Multiple Models
```bash
# Terminal 1
ollama run llama3

# Terminal 2
set OLLAMA_HOST=127.0.0.1:11435
ollama serve
ollama run codellama
```

#### Batch Processing
```python
# process_files.py
import subprocess
import json

def batch_process(prompts, model="dolphin-llama3"):
    results = []
    for prompt in prompts:
        cmd = f'ollama run {model} "{prompt}"'
        result = subprocess.run(cmd, shell=True, capture_output=True, text=True)
        results.append(result.stdout)
    return results

# Usage
prompts = [
    "Summarize this text: ...",
    "Translate to Spanish: ...",
    "Extract key points: ..."
]
results = batch_process(prompts)
```

#### Model Comparison
```bash
# Compare responses
$models = @("llama3:8b", "mistral:7b", "dolphin-llama3")
$prompt = "Explain quantum computing"

foreach ($model in $models) {
    Write-Host "Model: $model"
    ollama run $model "$prompt" | Out-File "$model-response.txt"
}
```

## Quick Reference Card

### Essential Commands
```bash
# Installation check
ollama --version

# Model management
ollama list              # Show installed models
ollama pull <model>      # Download model
ollama rm <model>        # Remove model
ollama show <model>      # Model details

# Running models
ollama run <model>       # Interactive mode
ollama run <model> "prompt"  # One-shot

# Service control
ollama serve            # Start API server
taskkill /F /IM ollama.exe  # Force stop
```

### Environment Variables
```bash
# Model storage location
set OLLAMA_MODELS=D:\models

# API configuration
set OLLAMA_HOST=0.0.0.0:11434

# Performance tuning
set OLLAMA_NUM_PARALLEL=2
set OLLAMA_MAX_LOADED_MODELS=2
set OLLAMA_GPU_LAYERS=35

# Memory settings
set OLLAMA_NUM_CTX=4096
set OLLAMA_NUM_BATCH=512
```

## Getting Help

### Resources
- Official Docs: https://github.com/ollama/ollama
- Model Library: https://ollama.com/library
- Discord Community: https://discord.gg/ollama
- GitHub Issues: https://github.com/ollama/ollama/issues

### Diagnostic Commands
```bash
# System info
systeminfo

# Check Ollama logs
type %LOCALAPPDATA%\Ollama\logs\server.log

# Network test
curl http://localhost:11434/api/tags
```

Remember: Most issues can be resolved by:
1. Restarting Ollama
2. Re-downloading the model
3. Using a smaller model
4. Checking system resources