# Claude Code - End User Setup Guide

Connect your Claude Code (CLI and VS Code extension) to the company's LLM proxy service.

## Prerequisites

- Claude Code CLI installed ([download](https://claude.ai/download))
- VS Code with Claude Code extension (if using VS Code)
- **Your personal API key** (provided by your administrator)
- Proxy URL (provided by your administrator)

## Quick Reference

| Setting | Value |
|---------|-------|
| Proxy URL | `https://<PROXY_HOST>` |
| API Key | `sk-xxxxxxxx` (your personal key) |

> **Note:** Each developer receives a unique API key. Contact your administrator if you don't have one. Your key has individual rate limits and usage tracking.

---

## Available Models

The following Claude models are available through the proxy:

| Model | Description |
|-------|-------------|
| `claude-sonnet-4-5` | Balanced performance and speed (default) |
| `claude-opus-4-5` | Most capable, best for complex tasks |
| `claude-haiku-4-5` | Fastest, best for simple tasks |

---

## Environment Setup

Set these environment variables system-wide. This works for both CLI and VS Code extension.

### Windows

1. Search "Environment Variables" in Start Menu
2. Click "Edit the user environment variables"
3. Click "Environment Variables"
4. Under "User variables", click "New" and add:
   - `ANTHROPIC_BASE_URL` = `http://<PROXY_HOST>:4000`
   - `ANTHROPIC_API_KEY` = `<YOUR_API_KEY>`
5. Click "OK" to save
6. Restart any open terminals and VS Code (fully close and reopen)

### Linux/macOS

Add to your shell profile (`~/.bashrc`, `~/.zshrc`, or `~/.profile`):

```bash
# Claude Code Proxy Configuration
export ANTHROPIC_BASE_URL="http://<PROXY_HOST>:4000"
export ANTHROPIC_API_KEY="<YOUR_API_KEY>"
```

Then reload your shell:
```bash
source ~/.bashrc   # or ~/.zshrc
```

Restart VS Code if it was open.

---

## Verification

### Verify Environment Variables

**Windows (PowerShell):**
```powershell
echo $env:ANTHROPIC_BASE_URL
echo $env:ANTHROPIC_API_KEY
```

**Linux/macOS:**
```bash
echo $ANTHROPIC_BASE_URL
echo $ANTHROPIC_API_KEY
```

### Test CLI

```bash
claude
```

Type: "Hello, can you confirm you're working?"

### Test VS Code Extension

1. Open any file in VS Code
2. Open the Claude Code panel (click the Claude icon in the sidebar)
3. Ask: "Hello, can you confirm you're working?"

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Connection refused" | Verify proxy URL is correct and you're on the right network (VPN if required) |
| "Unauthorized" / "Invalid API Key" | Double-check your API key (no extra spaces) |
| Login prompt still appears | Restart terminal/VS Code after setting environment variables |
| VS Code not using proxy | Reload VS Code window (`Ctrl+Shift+P` > "Developer: Reload Window") |

---

## Support

If you encounter issues, contact your administrator with:
- Error message (screenshot if possible)
- Output of environment variable verification commands
- Your operating system and Claude Code version
