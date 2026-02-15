# Configuration

## Customizing Indexed Repositories

The list of indexed repositories is controlled by `config/repos.json` in the main repository.

### Current Repositories
```json
{
  "repos": [
    {"name": "django/django", "enabled": true},
    {"name": "psf/requests", "enabled": true},
    {"name": "pallets/flask", "enabled": true},
    {"name": "fastapi/fastapi", "enabled": true},
    {"name": "python/cpython", "enabled": true}
  ]
}
```

### Adding New Repositories

1. Fork the [semantic-code-index](https://github.com/manusiele/semantic-code-index) repository
2. Edit `config/repos.json`
3. Add your repository:
```json
{
  "name": "owner/repo-name",
  "enabled": true
}
```

4. Create a pull request

**Criteria for inclusion:**
- ✅ High-quality, well-documented code
- ✅ Active maintenance
- ✅ Popular/authoritative in its domain
- ✅ Clear, idiomatic Python
- ❌ No tutorial/example repos
- ❌ No personal projects (unless exceptional)

---

## CLI Configuration

### Cache Directory
Default: `~/.semantic-code-cli/`

To change, edit the `code-snatch` script:
```bash
CACHE_DIR="$HOME/.semantic-code-cli"  # Change this line
```

### Cache Age
Default: 24 hours

To change, edit the `code-snatch` script:
```bash
CACHE_AGE_HOURS=24  # Change to 12, 48, etc.
```

### Database URL
Points to your GitHub repository.

Default:
```bash
GITHUB_USER="manusiele"
REPO_NAME="semantic-code-index"
```

**For your own fork:**
```bash
GITHUB_USER="your-username"
REPO_NAME="semantic-code-index"
```

---

## Workflow Schedule

The GitHub Action runs nightly by default.

### Change Schedule

Edit `.github/workflows/index-repos.yml`:
```yaml
on:
  schedule:
    - cron: '0 2 * * *'  # Every day at 2 AM UTC
```

**Examples:**
```yaml
# Every 6 hours
- cron: '0 */6 * * *'

# Twice daily (6 AM and 6 PM UTC)
- cron: '0 6,18 * * *'

# Only on weekdays
- cron: '0 2 * * 1-5'

# Once per week (Sunday at 2 AM)
- cron: '0 2 * * 0'
```

---

## LLM Verification Settings

### Quality Threshold

In `scripts/verifier_groq.py`, change the threshold:
```python
if result.get('quality_score', 0) >= 7.0:  # Change 7.0 to desired threshold
    snippet['llm_verified'] = True
```

**Lower threshold (6.0):** More snippets, possibly lower quality  
**Higher threshold (8.0):** Fewer snippets, higher quality

### Batch Size
```python
batch_size = 5  # Snippets per API call
```

**Smaller (3):** Slower but more accurate verification  
**Larger (10):** Faster but may hit rate limits

---

## Indexing Settings

Edit `config/repos.json`:
```json
{
  "indexing_settings": {
    "file_extensions": [".py"],           // Languages to index
    "max_file_size_kb": 500,              // Skip large files
    "exclude_patterns": [                 // Skip these paths/files
      "test_",
      "_test.py",
      "tests/"
    ]
  }
}
```

---

**Next:** [Troubleshooting](Troubleshooting)