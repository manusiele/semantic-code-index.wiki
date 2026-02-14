# How It Works

## System Architecture
```
┌─────────────────────────────────────────────┐
│         GitHub Actions (Nightly)            │
│  ┌───────────────────────────────────────┐  │
│  │ 1. Index repos (indexer.py)           │  │
│  │ 2. Generate embeddings (embedder.py)  │  │
│  │ 3. Verify with LLM (verifier_groq.py) │  │
│  │ 4. Commit snippets_db.json            │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
                    ↓
         (Available via raw.githubusercontent.com)
                    ↓
┌─────────────────────────────────────────────┐
│           CLI Tool (code-snatch)            │
│  ┌───────────────────────────────────────┐  │
│  │ 1. Download database (cached 24h)     │  │
│  │ 2. Semantic search with vectors       │  │
│  │ 3. Display formatted results          │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

---

## Pipeline Details

### 1. **Indexing Phase** (scripts/indexer.py)
- Connects to GitHub API
- Fetches Python files from curated repositories
- Extracts functions and their docstrings
- Filters out test files and low-quality code
- Outputs: `data/raw_snippets.json`

### 2. **Embedding Phase** (scripts/embedder.py)
- Loads Sentence-Transformers model (`all-MiniLM-L6-v2`)
- Generates vector embeddings for each docstring
- Enables semantic search (not just keyword matching)
- Outputs: `data/snippets_with_embeddings.json`

### 3. **Verification Phase** (scripts/verifier_groq.py)
- Calls Groq API (FREE tier, llama-3.1-70b model)
- Analyzes code for:
  - Correctness (bugs, logic errors)
  - Security (vulnerabilities)
  - Best practices (modern patterns)
  - Quality (maintainability)
- Only keeps snippets with quality_score >= 7.0
- Outputs: `data/snippets_db.json`

### 4. **Search Phase** (CLI)
- User enters natural language query
- CLI generates query embedding
- Performs cosine similarity search
- Returns top 5 most relevant snippets
- Displays with syntax highlighting

---

## Why This Approach?

### ✅ Better than keyword search
- Understands **intent**, not just words
- "download file" matches "fetch remote resource"

### ✅ Better than pure LLM
- Shows **real code** from production repos
- Can't hallucinate non-existent APIs

### ✅ Better than Google/StackOverflow
- **Pre-vetted** for quality by LLM
- **Curated** from authoritative sources
- **Instant** local search

---

## Technology Stack

- **Python 3.11** - Core language
- **PyGithub** - GitHub API client
- **Sentence-Transformers** - Semantic embeddings
- **Groq API** - LLM verification (free tier)
- **Bash** - CLI tool
- **jq** - JSON processing in CLI
- **GitHub Actions** - Automation

---

## Performance

- **Indexing:** ~5-10 minutes (nightly)
- **First search of day:** ~2-3 seconds (downloads cache)
- **Subsequent searches:** ~0.1 seconds (uses cache)
- **Database size:** ~1-2 MB (compressed JSON)
- **Cache location:** `~/.semantic-code-cli/`

---

**Next:** [Installation Guide](Installation)