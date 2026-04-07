# 🔍 Agent Skills — Web Research (Toon Edition)

A production-grade web research skill for AI coding assistants. Uses human browser mimicry, smart HTML extraction, multi-engine fallback strategy, and bot detection — built for real-world use inside enterprise and personal environments.

Adapted from real-world testing with [crawl4ai](https://github.com/unclecode/crawl4ai) techniques.

---

## What it does

- Fetches web pages and search results using human Chrome impersonation (avoids bot detection)
- Smart HTML extraction — strips nav/footer/ads/scripts, returns clean article body
- Multi-engine search strategy (Brave → DuckDuckGo → Mojeek fallback chain)
- Bot/CAPTCHA detection with automatic fallback engine switching
- Optional HTTP proxy support via `RESEARCH_PROXY` environment variable
- Works with or without a proxy — direct internet access or corporate proxy

---

## Quick Start

### 1. Set the proxy (optional)

If you're behind a corporate proxy or want to route traffic through one:

```bash
export RESEARCH_PROXY="http://your-proxy-host:port"
```

If no proxy is needed, just leave this unset — the skill works without it.

### 2. Install the skill

#### GitHub Copilot CLI
```bash
# Copy to your global skills directory
mkdir -p ~/.github/skills/webresearch
cp .github/skills/webresearch/SKILL.md ~/.github/skills/webresearch/SKILL.md
```

Or add the repo as a skill directory in Copilot CLI:
```
/skills add /path/to/agnet-skills-webresearch-toon
```

#### Claude CLI (claude.ai/code or claude CLI)
Place the skill in your project or global instructions:
```bash
mkdir -p ~/.claude/skills/webresearch
cp .github/skills/webresearch/SKILL.md ~/.claude/skills/webresearch/SKILL.md
```
Then reference it in your `CLAUDE.md` or `~/.claude/CLAUDE.md`:
```markdown
## Available Skills
- webresearch: See ~/.claude/skills/webresearch/SKILL.md
```
Or simply paste the SKILL.md content directly into your `CLAUDE.md` global instructions.

#### OpenCode CLI
Add the skill content to your OpenCode instructions file (`.opencode/instructions.md` or `~/.config/opencode/instructions.md`):
```bash
cat .github/skills/webresearch/SKILL.md >> ~/.config/opencode/instructions.md
```
Or add it as a dedicated skill in `.opencode/skills/webresearch/SKILL.md`.

#### Gemini CLI
Add the skill to your Gemini CLI system prompt or instructions file:
```bash
# Append to global Gemini instructions
cat .github/skills/webresearch/SKILL.md >> ~/.gemini/instructions.md
```
Or include it in a `GEMINI.md` file in your project root:
```bash
cp .github/skills/webresearch/SKILL.md GEMINI.md
```

---

## Proxy Configuration

The skill uses a single environment variable:

| Variable | Description | Required |
|---|---|---|
| `RESEARCH_PROXY` | Full proxy URL e.g. `http://proxy.corp:8080` | No — omit for direct access |

All `curl` commands in the skill use `${RESEARCH_PROXY}` — if unset, remove the `--proxy ${RESEARCH_PROXY}` flag from the curl command, or set it to an empty string:

```bash
# With proxy
export RESEARCH_PROXY="http://10.10.0.1:8080"

# Without proxy (direct internet)
unset RESEARCH_PROXY
# Then in curl commands, remove: --proxy ${RESEARCH_PROXY}
```

> **Tip:** You can add `export RESEARCH_PROXY=...` to your `~/.bashrc` or `~/.zshrc` so it's always available.

---

## Search Engine Strategy

| Engine | Status | Notes |
|---|---|---|
| **Brave Search** | ✅ Primary | Clean English results. Max 2 per burst — PoW CAPTCHA triggers on 3rd rapid request |
| **DuckDuckGo** | ✅ Good fallback | Works with full Chrome headers. Use `kl=au-en` for English |
| **Mojeek** | ✅ Secondary fallback | No CAPTCHA, fast, clean English results |
| **Direct URL fetch** | ✅ Preferred for known URLs | Bypasses search engines entirely |
| **Bing** | ⚠️ Avoid via proxy | May return non-English results depending on proxy geolocation |
| **Google** | ❌ Avoid | CAPTCHA / redirect — does not work via curl |

---

## File Structure

```
.github/
└── skills/
    └── webresearch/
        └── SKILL.md        # The skill instructions (inject into AI context)
README.md                   # This file
.env.example                # Example environment variables
```

---

## Requirements

- `curl` (standard on Linux/macOS)
- `python3` (standard on Linux/macOS) — used for HTML extraction pipeline
- Internet access (direct or via proxy)
- No Python packages required — uses only stdlib (`re`, `html`, `sys`)

---

## Licence

MIT — use freely, adapt for your environment.
