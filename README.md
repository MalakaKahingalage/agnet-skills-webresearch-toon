# 🔍 Agent Skills — Web Research (Toon Edition)

[![License: MIT](https://img.shields.io/badge/license-MIT-fef3c0?labelColor=1b1b1f)](LICENSE)
[![Works with: GitHub Copilot CLI](https://img.shields.io/badge/works%20with-GitHub%20Copilot%20CLI-blue)](https://docs.github.com/en/copilot/using-github-copilot/using-github-copilot-in-the-command-line)
[![Works with: Claude CLI](https://img.shields.io/badge/works%20with-Claude%20CLI-orange)](https://docs.anthropic.com/en/docs/claude-code)
[![Works with: OpenCode CLI](https://img.shields.io/badge/works%20with-OpenCode%20CLI-green)](https://opencode.ai)

A production-grade web research skill for AI coding assistants. Fetches web pages and search results using **human browser mimicry**, smart HTML extraction, multi-engine fallback strategy, and automatic bot/CAPTCHA detection — built for real-world use inside enterprise and personal environments.

**"Toon Edition"** — `SKILL.md` is kept intentionally lean (no inline scripts) to minimise tokens loaded into AI context on every invocation. Inspired by the token-efficiency principles of [TOON (Token-Oriented Object Notation)](https://github.com/toon-format/toon). Extraction logic lives in `scripts/` and is only executed when needed — not loaded into context on every call. Also informed by browser impersonation techniques from [crawl4ai](https://github.com/unclecode/crawl4ai).

---

## ✨ What it does

- 🌐 Fetches any URL with human Chrome header impersonation (avoids most bot detection)
- 🧹 Smart HTML extraction — strips nav/footer/ads/scripts, returns clean article text
- 🔍 Multi-engine search strategy: **Brave → DuckDuckGo → Mojeek** fallback chain
- 🚫 Bot/CAPTCHA detection across 3 tiers (Cloudflare, Akamai, DataDome, generic, structural)
- 🔀 Parallel search support with staggered timing to avoid rate limits
- 🔗 Link citation extraction with numbered references
- 🏢 Optional HTTP proxy support via `RESEARCH_PROXY` env var (works with or without)

---

## 📁 Repository Structure

```
.github/
└── skills/
    └── webresearch/
        ├── SKILL.md                  # Lean skill instructions (injected into AI context)
        └── scripts/
            ├── fetch.sh              # Human Chrome curl wrapper
            └── extract.py            # Smart HTML extraction pipeline
README.md                             # This file
.env.example                          # Example environment variables
.gitignore
```

> **Why `scripts/` is separate from `SKILL.md`:**
> `SKILL.md` is injected into the AI's context window on every invocation. Keeping it under ~120 lines means the model gets clear instructions without bloating its token budget. The scripts are only run when the agent executes a bash command — never loaded into context by default.
>
> This is the core idea behind the **Toon Edition** name — see [TOON](https://github.com/toon-format/toon) for the token-efficiency philosophy that inspired this design.

---

## ⚡ Quick Start

### 1. Clone the repo

```bash
git clone https://github.com/MalakaKahingalage/agnet-skills-webresearch-toon.git
cd agnet-skills-webresearch-toon
```

### 2. Install the skill (pick your CLI below)

### 3. Set proxy (optional)

```bash
export RESEARCH_PROXY="http://your-proxy-host:port"
# Or leave unset for direct internet access
```

### 4. Ask your AI assistant to research something

```
research the latest features in Python 3.13
look up the docs for GitHub Actions checkout action
search for Lenovo ThinkPad X1 Carbon Gen 13 reviews
```

The skill activates automatically — no approval prompts, no extra setup.

---

## 📦 Installation

### GitHub Copilot CLI

```bash
mkdir -p ~/.github/skills/webresearch/scripts

cp .github/skills/webresearch/SKILL.md     ~/.github/skills/webresearch/SKILL.md
cp .github/skills/webresearch/scripts/fetch.sh   ~/.github/skills/webresearch/scripts/fetch.sh
cp .github/skills/webresearch/scripts/extract.py ~/.github/skills/webresearch/scripts/extract.py
chmod +x ~/.github/skills/webresearch/scripts/fetch.sh
```

Copilot CLI auto-discovers skills in `~/.github/skills/` — no further config needed.

**Verify:**
```bash
ls ~/.github/skills/webresearch/
# SKILL.md  scripts/
```

---

### Claude CLI (`claude` / Claude Code)

```bash
mkdir -p ~/.claude/skills/webresearch/scripts

cp .github/skills/webresearch/SKILL.md     ~/.claude/skills/webresearch/SKILL.md
cp .github/skills/webresearch/scripts/fetch.sh   ~/.claude/skills/webresearch/scripts/fetch.sh
cp .github/skills/webresearch/scripts/extract.py ~/.claude/skills/webresearch/scripts/extract.py
chmod +x ~/.claude/skills/webresearch/scripts/fetch.sh
```

Then reference it in your global Claude instructions (`~/.claude/CLAUDE.md`):

```markdown
## Available Skills

- **webresearch** — See `~/.claude/skills/webresearch/SKILL.md`
  Use when asked to research, search, or look anything up online.
```

Or paste the full `SKILL.md` content directly into `CLAUDE.md` for always-on behaviour.

---

### OpenCode CLI

```bash
mkdir -p ~/.config/opencode/skills/webresearch/scripts

cp .github/skills/webresearch/SKILL.md     ~/.config/opencode/skills/webresearch/SKILL.md
cp .github/skills/webresearch/scripts/fetch.sh   ~/.config/opencode/skills/webresearch/scripts/fetch.sh
cp .github/skills/webresearch/scripts/extract.py ~/.config/opencode/skills/webresearch/scripts/extract.py
chmod +x ~/.config/opencode/skills/webresearch/scripts/fetch.sh
```

Reference in `~/.config/opencode/instructions.md`:

```markdown
## Skills

### Web Research
See: `~/.config/opencode/skills/webresearch/SKILL.md`
```

Or append SKILL.md directly:

```bash
cat .github/skills/webresearch/SKILL.md >> ~/.config/opencode/instructions.md
```

---

### Gemini CLI

```bash
mkdir -p ~/.gemini/skills/webresearch/scripts

cp .github/skills/webresearch/SKILL.md     ~/.gemini/skills/webresearch/SKILL.md
cp .github/skills/webresearch/scripts/fetch.sh   ~/.gemini/skills/webresearch/scripts/fetch.sh
cp .github/skills/webresearch/scripts/extract.py ~/.gemini/skills/webresearch/scripts/extract.py
chmod +x ~/.gemini/skills/webresearch/scripts/fetch.sh
```

Reference in `~/.gemini/GEMINI.md` or project-level `GEMINI.md`:

```markdown
## Available Skills

### Web Research
See: `~/.gemini/skills/webresearch/SKILL.md`
Use this skill whenever asked to search or research anything online.
```

---

## 🔧 Configuration

### Environment Variables

| Variable | Description | Required |
|---|---|---|
| `RESEARCH_PROXY` | Full proxy URL — e.g. `http://proxy.corp:8080` or `socks5://127.0.0.1:1080` | No |
| `RESEARCH_UA` | Custom User-Agent string override | No |

**Proxy setup:**

```bash
# Corporate HTTP proxy
export RESEARCH_PROXY="http://10.10.40.22:8443"

# SOCKS5 proxy
export RESEARCH_PROXY="socks5://127.0.0.1:1080"

# No proxy — direct internet access (default when unset)
unset RESEARCH_PROXY
```

Add to `~/.bashrc` or `~/.zshrc` for persistence. See `.env.example` for a template.

---

## 🔍 Search Engine Strategy

| Engine | Status | Notes |
|---|---|---|
| **Brave Search** | ✅ Primary | Clean English results. Max 2 per burst — PoW CAPTCHA on 3rd rapid request |
| **DuckDuckGo** | ✅ Good fallback | Works reliably with full Chrome headers |
| **Mojeek** | ✅ Secondary fallback | No CAPTCHA, fast, consistent English results |
| **Direct URL** | ✅ Best for known URLs | Bypasses search entirely — fastest option |
| **Bing** | ⚠️ Avoid via proxy | May return non-English results based on proxy geo-location |
| **Google** | ❌ Avoid | CAPTCHA/redirect — does not work via curl |

**Fallback chain:**
```
Brave Search → DuckDuckGo → Mojeek → Direct URL
```

The skill auto-switches on `BLOCKED` responses.

---

## 🚫 Bot Detection (3-Tier)

`extract.py` catches bot blocks before they waste your context window:

| Tier | What it catches |
|---|---|
| **Tier 1** | Named vendor signatures: Cloudflare, Akamai, PerimeterX, DataDome, Imperva, Kasada, Sucuri |
| **Tier 2** | Generic block phrases on short pages: "Access Denied", "Just a moment", "Checking your browser", "You have been blocked", etc. |
| **Tier 3** | Structural failures: missing `<body>` tag, or page with fewer than 50 chars of visible text |

On detection → prints `BLOCKED [Vendor] — switch search engine or use different URL` and exits 1.

---

## 🛠️ How It Works

### `fetch.sh` — Human Chrome curl wrapper

Sends requests with a full Chrome 124 header fingerprint:

- `User-Agent` — Full Chrome/Windows string
- `Sec-CH-UA` client hint headers
- `Sec-Fetch-*` navigation context headers
- Cookie jar persisted at `/tmp/research_cookies`
- HTTP/2, compressed responses, auto-redirect follow
- Pipes output directly to `extract.py`

### `extract.py` — Smart HTML extraction pipeline

1. Runs 3-tier bot detection (exit early if blocked)
2. Strips noise: `<nav>`, `<footer>`, `<header>`, `<aside>`, `<script>`, `<style>`, and elements with ad/cookie/banner class names
3. Extracts numbered link citations
4. Returns clean readable text with `--- Page Links ---` appended
5. Optional `max_chars` argument to truncate large pages

### Token Efficiency (why "Toon Edition")

`SKILL.md` is **~114 lines** with no inline Python or bash code. Scripts live in `scripts/` and are only run when the agent executes a bash command. This means:

- ✅ Low, predictable token cost per skill invocation
- ✅ Model receives clear, minimal instructions
- ✅ Script updates don't require changing the context-injected skill file

This design is directly inspired by [TOON (Token-Oriented Object Notation)](https://github.com/toon-format/toon) — a compact, human-readable encoding for LLM input that prioritises token efficiency. Applied here: give the model just enough to act, defer everything else to execution time.

---

## 📋 Requirements

| Requirement | Notes |
|---|---|
| `curl` | Standard on Linux/macOS |
| `python3` | Standard on Linux/macOS — stdlib only, no pip needed |
| Internet access | Direct or via proxy |

Zero external Python dependencies — uses only `re`, `html`, `sys` from stdlib.

---

## 🔒 Security Notes

- `RESEARCH_PROXY` is never hardcoded — always environment-sourced
- Cookie jar stored at `/tmp/research_cookies` — ephemeral, cleared on reboot
- No credentials or tokens are stored or transmitted by the skill

---

## 📝 Example Prompts

```
# Research a topic
"search for Python asyncio best practices 2025"

# Fetch a specific URL
"read the docs at https://docs.github.com/en/actions/writing-workflows"

# Compare products
"search for MacBook Pro M4 vs Lenovo X1 Carbon Gen 14 comparison"

# Look up pricing
"find the current price of Lenovo ThinkPad X1 Carbon Gen 13 in Australia"

# Technical lookup
"what is the difference between Kubernetes Deployments and StatefulSets"
```

---

## 🗂️ Related Projects

| Project | Why it's related |
|---|---|
| [TOON (Token-Oriented Object Notation)](https://github.com/toon-format/toon) | Token-efficiency philosophy behind keeping SKILL.md lean — give the model only what it needs to act |
| [crawl4ai](https://github.com/unclecode/crawl4ai) | Advanced web crawling for AI agents — browser impersonation and anti-bot techniques that informed the fetch strategy used here |

---

## 📄 Licence

MIT — use freely, adapt for your environment.
