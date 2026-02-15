# Usage Guide

## Basic Commands

### Search for Code
```bash
code-snatch "your search query"
```

**Examples:**
```bash
code-snatch "async file download"
code-snatch "flask route with error handling"
code-snatch "decorator for timing functions"
code-snatch "websocket connection"
code-snatch "database migration"
```

---

### Update Database
```bash
code-snatch --update
```

Force download the latest database from GitHub (even if cache is fresh).

---

### Show Cache Info
```bash
code-snatch --info
```

Display cache location, size, age, and freshness status.

---

### Clear Cache
```bash
code-snatch --clear
```

Delete local cache. Next search will re-download.

---

### Get Help
```bash
code-snatch --help
```

---

## Search Tips

### ✅ DO: Use descriptive, action-oriented queries
```bash
code-snatch "send email with attachment"
code-snatch "parse JSON from API response"
code-snatch "validate user input form"
```

### ❌ DON'T: Use overly generic or vague terms
```bash
code-snatch "python"           # Too vague
code-snatch "web"              # Too broad
code-snatch "function"         # Not specific
```

### 💡 Best Practices
- **Be specific but concise:** "async database query" not "how do I query a database asynchronously in Python"
- **Use technical terms:** "decorator", "context manager", "middleware"
- **Describe the action:** "download", "parse", "validate", "connect"
- **Include framework if relevant:** "flask route", "django model", "fastapi endpoint"

---

## Understanding Results

### Result Format
```
━━━ Match 1 ━━━
Function: download_file_async
Source: aio-libs/aiohttp - aiohttp/client.py

Description:
  Asynchronously download a file from a URL to local path...

Code:
async def download_file_async(url, dest_path):
    async with aiohttp.ClientSession() as session:
        ...

🔗 https://github.com/aio-libs/aiohttp/blob/main/aiohttp/client.py
✓ LLM Verified (Quality: 8.5/10)
```

### Result Components

**Function Name:** The actual function/method name  
**Source:** Repository and file path  
**Description:** The docstring explaining what it does  
**Code:** The full implementation  
**Link:** Direct link to source on GitHub  
**Verification:** LLM quality score (if verified)

---

## Advanced Usage

### Copy Result to Clipboard

**macOS:**
```bash
code-snatch "async file" | pbcopy
```

**Linux (with xclip):**
```bash
code-snatch "async file" | xclip -selection clipboard
```

### Save Result to File
```bash
code-snatch "flask blueprint" > flask_example.txt
```

### Pipe to Editor
```bash
code-snatch "logging setup" | vim -
```

### Chain with grep
```bash
code-snatch "error handling" | grep -A 10 "try:"
```

---

## Workflow Examples

### Example 1: Learning a New Pattern
```bash
# Search for the pattern
code-snatch "context manager for file"

# View the code, understand it
# Copy to your project
# Modify for your needs
```

### Example 2: Quick Reference
```bash
# Mid-coding, forgot syntax
code-snatch "argparse subcommands"

# Copy the snippet
# Adapt to your use case
```

### Example 3: Code Review
```bash
# Someone used a pattern you're unfamiliar with
code-snatch "async generator"

# Compare with authoritative implementation
# Verify best practices
```

---

## Cache Behavior

### Automatic Updates
- Cache refreshes every 24 hours automatically
- First search of the day downloads fresh copy
- Subsequent searches use cache (instant)

### Manual Control
```bash
# Force fresh download
code-snatch --update

# Check cache status
code-snatch --info

# Clear and re-download
code-snatch --clear
code-snatch --update
```

---

**Next:** [Configuration](Configuration)