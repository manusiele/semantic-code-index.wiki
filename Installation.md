# Installation Guide

## Prerequisites

### Required
- **curl** - For downloading files
- **jq** - For JSON processing
- **bash** - Shell (pre-installed on Linux/macOS)

### Install Dependencies

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install curl jq
```

**macOS:**
```bash
brew install curl jq
```

**Fedora/RHEL:**
```bash
sudo dnf install curl jq
```

---

## Install CLI Tool

### Option 1: Direct Install (Recommended)
```bash
# Download the script
curl -o code-snatch https://raw.githubusercontent.com/manusiele/semantic-code-cli/main/code-snatch

# Make executable
chmod +x code-snatch

# Move to PATH (choose one)
sudo mv code-snatch /usr/local/bin/          # System-wide (needs sudo)
# OR
mkdir -p ~/.local/bin && mv code-snatch ~/.local/bin/  # User-only
```

**If using ~/.local/bin, add to PATH:**
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Option 2: Clone Repository
```bash
# Clone the CLI repo
git clone https://github.com/manusiele/semantic-code-cli.git
cd semantic-code-cli

# Install
chmod +x code-snatch
sudo cp code-snatch /usr/local/bin/
```

---

## Initial Setup

### 1. Update Database
```bash
code-snatch --update
```

**Expected output:**
```
ℹ Downloading database from GitHub...
  Source: https://raw.githubusercontent.com/manusiele/semantic-code-index/main/data/snippets_db.json
✓ Database downloaded and cached
  📦 Total snippets: 500
```

### 2. Verify Installation
```bash
code-snatch --info
```

**Expected output:**
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Cache Information
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  📁 Location: /home/you/.semantic-code-cli/snippets_db.json
  📦 Snippets: 500
  💾 Size: 1.2M
  🕐 Updated: 2026-02-17 14:23:45
✓ Cache is fresh
```

### 3. Test Search
```bash
code-snatch "flask route"
```

---

## Uninstallation
```bash
# Remove CLI tool
sudo rm /usr/local/bin/code-snatch
# OR
rm ~/.local/bin/code-snatch

# Remove cache
rm -rf ~/.semantic-code-cli
```

---

## Troubleshooting

### "command not found: code-snatch"
**Solution:** PATH not set correctly
```bash
# Check if file exists
ls -la ~/.local/bin/code-snatch

# Add to PATH
export PATH="$HOME/.local/bin:$PATH"
```

### "curl: command not found"
**Solution:** Install curl
```bash
sudo apt install curl  # Ubuntu/Debian
brew install curl      # macOS
```

### "jq: command not found"
**Solution:** Install jq
```bash
sudo apt install jq    # Ubuntu/Debian
brew install jq        # macOS
```

---

**Next:** [Usage Guide](Usage)