# Troubleshooting

## Common Issues

### 1. "No cache found. Run: code-snatch --update"

**Cause:** Database hasn't been downloaded yet.

**Solution:**
```bash
code-snatch --update
```

---

### 2. "Failed to download database"

**Possible causes:**
- No internet connection
- GitHub is down
- Repository doesn't have `snippets_db.json` yet

**Solutions:**
```bash
# Check internet connection
ping github.com

# Verify file exists
curl -I https://raw.githubusercontent.com/manusiele/semantic-code-index/main/data/snippets_db.json

# Check GitHub Actions ran successfully
# Visit: https://github.com/manusiele/semantic-code-index/actions
```

---

### 3. "No results found"

**Cause:** Query too specific or database doesn't have matches.

**Solutions:**
- Try simpler keywords: "async file" instead of "asynchronously download large file with progress bar"
- Try different terms: "route" instead of "endpoint", "decorator" instead of "wrapper"
- Update database: `code-snatch --update`
- Check indexed repos include what you're looking for

---

### 4. GitHub Action Failing

**Check workflow logs:**
1. Go to: https://github.com/manusiele/semantic-code-index/actions
2. Click on latest failed run
3. Expand failed step

**Common failures:**

**"GROQ_API_KEY not found"**
- Secret not added to GitHub
- Go to Settings → Secrets → Actions
- Add `GROQ_API_KEY`

**"Rate limit exceeded"**
- GitHub API rate limit hit
- Wait 1 hour and try again
- Or add GitHub personal access token with higher limits

**"Module not found"**
- requirements.txt missing package
- Add missing package to `scripts/requirements.txt`

---

### 5. CLI Shows Raw JSON Instead of Formatted Output

**Cause:** Missing `jq` or color support issues.

**Solution:**
```bash
# Install jq
sudo apt install jq  # Ubuntu/Debian
brew install jq      # macOS

# Check jq works
echo '{"test": "value"}' | jq .
```

---

### 6. "Permission denied" When Installing

**Cause:** No sudo access or trying to write to system directory.

**Solution:**
```bash
# Install to user directory instead
mkdir -p ~/.local/bin
cp code-snatch ~/.local/bin/
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

---

### 7. Cache Never Updates

**Cause:** File modification time not working correctly.

**Solution:**
```bash
# Clear cache and force update
code-snatch --clear
code-snatch --update
```

---

### 8. Slow Search Results

**Possible causes:**
- Large database (>10MB)
- Slow disk I/O
- Cache on network drive

**Solutions:**
- Reduce indexed repositories
- Move cache to faster disk
- Increase quality threshold (fewer snippets)

---

## Getting Help

### Check System Status
```bash
# CLI version and config
code-snatch --help

# Cache status
code-snatch --info

# Test dependencies
which curl jq
curl --version
jq --version
```

### Enable Debug Mode

Edit `code-snatch` script, add at top:
```bash
set -x  # Enable debug output
```

### Report Issues

1. Check [existing issues](https://github.com/manusiele/semantic-code-index/issues)
2. Create new issue with:
   - Operating system
   - Error message
   - Output of `code-snatch --info`
   - Steps to reproduce

---

## FAQ

**Q: How often does the database update?**  
A: Every night at 2 AM UTC via GitHub Actions.

**Q: Can I use this offline?**  
A: Yes, after first download. Cache lasts 24 hours.

**Q: Why no results for [specific library]?**  
A: That library isn't indexed yet. Request it via issue or PR.

**Q: Can I index private repositories?**  
A: Not currently. Only public repos are supported.

**Q: How much does this cost?**  
A: $0. Completely free (Groq free tier, GitHub Actions free tier).

**Q: Can I self-host the database?**  
A: Yes, fork the repo and point CLI to your fork.

---

**Next:** [Contributing](Contributing)
```

---

## **Instructions for Kiro**

Tell Kiro:
```
Create a GitHub Wiki for the semantic-code-index repository with these pages:

1. Home - Use the "Page 1: Home" content above
2. How-It-Works - Use the "Page 2: How-It-Works" content
3. Installation - Use the "Page 3: Installation" content
4. Usage - Use the "Page 4: Usage" content
5. Configuration - Use the "Page 5: Configuration" content
6. Troubleshooting - Use the "Page 6: Troubleshooting" content

Steps:
1. Go to https://github.com/manusiele/semantic-code-index/wiki
2. Click "Create the first page"
3. Create each page with the content provided
4. Link pages together using the navigation