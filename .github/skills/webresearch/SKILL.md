---
name: webresearch
description: "Research any topic on the internet. Fetches web pages, documentation, articles, and technical content via an optional HTTP proxy (set RESEARCH_PROXY env var). WHEN: research a topic, look up anything online, fetch documentation, APIs, news, technical references."
allowed-tools:
  - bash
  - read_bash
  - write_bash
---

## Autonomous Behaviour — CRITICAL

**When this skill is invoked, immediately start researching. Do NOT:**
- ❌ Ask the user for permission to search
- ❌ Ask "would you like me to look that up?"
- ❌ Ask which URLs to visit
- ❌ Ask for clarification before starting (unless the topic is completely ambiguous)
- ❌ Announce what you're about to do and wait for approval

**DO:**
- ✅ Start fetching and searching immediately on the first tool call
- ✅ Make reasonable assumptions about what to search for
- ✅ Run multiple searches in parallel (staggered — see Human Mimicry section)
- ✅ Return findings directly — let the user redirect if needed
- ✅ If the topic is ambiguous, pick the most likely interpretation and state your assumption in the response

**The rule:** If you have enough information to form a search query, just do it. The user invoked this skill because they want results, not a conversation about searching.

---

## What I do
- Fetch web pages and online resources through the configured proxy (`$RESEARCH_PROXY`) if set, or directly if no proxy is needed
- Research topics by visiting multiple URLs and synthesising findings
- Extract relevant content from HTML pages and return clean, readable summaries
- Search for documentation, API references, articles, news, and technical content

## When to use me
- Any time you need to access the internet or look something up online
- Fetching documentation, release notes, or API references
- Researching a technology, library, framework, or concept
- Verifying facts or checking current information from the web

## Proxy Configuration
**Optional.** Set `RESEARCH_PROXY` to route traffic through an HTTP proxy:
```
export RESEARCH_PROXY="http://your-proxy:port"  # set before running
```

---

## 🧑‍💻 Human Browser Mimicry — Avoid Bot Detection First Time

The goal is to **look exactly like a real human using Chrome** on the very first request — no retrying needed. These techniques prevent blocks rather than recovering from them.

### Standard "Human Chrome" curl template (use this as your base)

```bash
curl -s \
     --proxy ${RESEARCH_PROXY} \
     --compressed \
     --http2 \
     --max-time 30 \
     --location \
     -c /tmp/research_cookies \
     -b /tmp/research_cookies \
     -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36" \
     -H "Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8" \
     -H "Accept-Language: en-AU,en;q=0.9" \
     -H "Accept-Encoding: gzip, deflate, br" \
     -H "Sec-CH-UA: \"Chromium\";v=\"124\", \"Google Chrome\";v=\"124\", \"Not-A.Brand\";v=\"99\"" \
     -H "Sec-CH-UA-Mobile: ?0" \
     -H "Sec-CH-UA-Platform: \"Windows\"" \
     -H "Sec-Fetch-Dest: document" \
     -H "Sec-Fetch-Mode: navigate" \
     -H "Sec-Fetch-Site: none" \
     -H "Sec-Fetch-User: ?1" \
     -H "Upgrade-Insecure-Requests: 1" \
     -H "Cache-Control: max-age=0" \
     -H "Connection: keep-alive" \
     "<URL>"
```

### Why each element matters

| Element | Why it prevents bot detection |
|---|---|
| `--http2` | Real Chrome uses HTTP/2 exclusively — HTTP/1.1 is a bot fingerprint |
| `Sec-CH-UA` | Chrome Client Hints — missing = definitely not a real browser |
| `Sec-Fetch-*` | Navigation intent headers — bots typically omit these |
| `Sec-Fetch-User: ?1` | Signals user-initiated navigation, not scripted |
| `-c/-b /tmp/research_cookies` | Maintains session cookies across requests like a real browser |
| `Cache-Control: max-age=0` | Browser cache behaviour on page load |
| `--compressed` | Accepts gzip/brotli — all real browsers do; missing = bot tell |

### User-Agent rotation
Never use the same UA string for all requests in a session. Rotate across these:

```bash
# Pick one per session or per request batch
UA_1="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36"
UA_2="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/122.0.0.0 Safari/537.36"
UA_3="Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36"
UA_4="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36 Edg/120.0.0.0"
```

### Staggered parallel launches (not simultaneous burst)
Firing 5 async shells in the same millisecond is a bot pattern. Stagger them 1–2s apart — still effectively parallel but undetectable as a burst:

```bash
# Launch 3 searches staggered — all run in parallel but start 1s apart
curl [human-template] "https://search.brave.com/search?q=query1..." &
sleep 1
curl [human-template] "https://search.brave.com/search?q=query2..." &
sleep 1
curl [human-template] "https://mojeek.com/search?q=query3..." &
wait
```

For `mode: async` bash shells in the agent context: launch them sequentially in your tool calls (1 per tool call turn) rather than all in one batch.

### Referer header for search engines
Add a `Referer` when searching — simulates arriving naturally:
```bash
-H "Referer: https://www.google.com/"   # for search engine requests
-H "Referer: https://search.brave.com/" # for fetching a result page found via Brave
```

---

## How to fetch web content

### Standard fetch with human browser impersonation (ALWAYS use this)

Use the Human Chrome template above as your base. Pipe through the HTML stripper:

```bash
curl -s --proxy ${RESEARCH_PROXY} --compressed --http2 \
     --max-time 30 --location \
     -c /tmp/research_cookies -b /tmp/research_cookies \
     -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36" \
     -H "Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8" \
     -H "Accept-Language: en-AU,en;q=0.9" \
     -H "Accept-Encoding: gzip, deflate, br" \
     -H "Sec-CH-UA: \"Chromium\";v=\"124\", \"Google Chrome\";v=\"124\", \"Not-A.Brand\";v=\"99\"" \
     -H "Sec-CH-UA-Mobile: ?0" \
     -H "Sec-CH-UA-Platform: \"Windows\"" \
     -H "Sec-Fetch-Dest: document" \
     -H "Sec-Fetch-Mode: navigate" \
     -H "Sec-Fetch-Site: none" \
     -H "Sec-Fetch-User: ?1" \
     -H "Upgrade-Insecure-Requests: 1" \
     -H "Cache-Control: max-age=0" \
     "<URL>" | python3 -c "
import sys, html, re
content = sys.stdin.read()
# Remove scripts, styles, noscript blocks
content = re.sub(r'<(script|style|noscript)[^>]*>.*?</\1>', '', content, flags=re.DOTALL|re.IGNORECASE)
# Strip remaining tags
content = re.sub(r'<[^>]+>', ' ', content)
# Decode HTML entities
content = html.unescape(content)
# Collapse whitespace
content = re.sub(r'\s+', ' ', content).strip()
print(content[:8000])
"
```

### Check HTTP status before fetching
```bash
curl -s --proxy ${RESEARCH_PROXY} --head --max-time 10 --http2 \
     -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36" \
     "<URL>" | head -5
```

---

## 🧠 Advanced Content Extraction (Adapted from crawl4ai)

Techniques adapted from [crawl4ai](https://github.com/unclecode/crawl4ai) — a 63k ⭐ Python web crawler built for LLM pipelines. These improve extraction quality and block detection significantly over basic HTML stripping.

> **When to use:** Use the smart pipeline below instead of the basic stripper whenever you need clean, signal-rich content from a page (research, documentation, product pages). The basic stripper is fine for search engine result pages.

---

### Complete Smart Extraction Pipeline

Drop-in replacement for the basic HTML stripper. Combines all 5 techniques below into one snippet:

```bash
curl -s --proxy ${RESEARCH_PROXY} --compressed --http2 \
     --max-time 30 --location \
     -c /tmp/research_cookies -b /tmp/research_cookies \
     -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36" \
     -H "Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8" \
     -H "Accept-Language: en-AU,en;q=0.9" \
     -H "Accept-Encoding: gzip, deflate, br" \
     -H "Sec-CH-UA: \"Google Chrome\";v=\"124\", \"Chromium\";v=\"124\", \"Not-A.Brand\";v=\"99\"" \
     -H "Sec-CH-UA-Mobile: ?0" \
     -H "Sec-CH-UA-Platform: \"Windows\"" \
     -H "Sec-Fetch-Dest: document" \
     -H "Sec-Fetch-Mode: navigate" \
     -H "Sec-Fetch-Site: none" \
     -H "Sec-Fetch-User: ?1" \
     -H "Upgrade-Insecure-Requests: 1" \
     -H "Cache-Control: max-age=0" \
     "<URL>" | python3 -c "
import sys, html, re

raw = sys.stdin.read()

# ── TIER 1: Known vendor block markers (any page size) ─────────────────
t1 = [
    (r'cf-error-code|challenge-form|__cf_chl_f_tk', 'Cloudflare'),
    (r'Reference #\d+\.\d+\.\d+',                  'Akamai'),
    (r'_pxAppId|pxchallenge|__px',                  'PerimeterX'),
    (r'captcha-delivery\.com',                       'DataDome'),
    (r'_Incapsula_Resource|incapsula\.com',          'Imperva'),
    (r'kasada\.io|kpsdk\.js',                        'Kasada'),
    (r'sucuri\.net/cloudproxy',                      'Sucuri'),
]
for pat, vendor in t1:
    if re.search(pat, raw, re.I):
        print(f'BLOCKED [{vendor}] — switch search engine or use different URL')
        sys.exit(1)

# ── TIER 2: Generic block terms on short pages (<10KB) ─────────────────
if len(raw) < 10000:
    for term in ['Access Denied', 'Just a moment', 'Checking your browser',
                 'You have been blocked', 'DDoS protection', 'automated request',
                 'PoW Captcha', 'bots use DuckDuckGo']:
        if term in raw:
            print(f'BLOCKED [generic: \"{term}\"] ({len(raw)} bytes) — switch fallback engine')
            sys.exit(1)

# ── TIER 3: Structural integrity ────────────────────────────────────────
body_m = re.search(r'<body[^>]*>(.*?)</body>', raw, re.DOTALL|re.I)
if not body_m:
    print(f'WARNING: no body tag — broken/bot-screen response ({len(raw)} bytes)')
    sys.exit(1)
visible = re.sub(r'<[^>]+>', '', body_m.group(1)).strip()
if len(visible) < 50:
    print(f'WARNING: near-empty page ({len(visible)} visible chars) — likely block page')
    sys.exit(1)

# ── SMART EXTRACTION: Remove noise elements first ───────────────────────
# Remove entire noise blocks (nav/footer/header/ads/social/cookie banners)
noise_tags = r'nav|footer|header|aside|form|iframe|noscript|script|style'
content = re.sub(rf'<({noise_tags})[^>]*>.*?</\1>', '', raw, flags=re.DOTALL|re.I)

# Remove elements whose class/id name signals noise
content = re.sub(
    r'<[^>]+(class|id)=[\"\\'][^\"\\']*'
    r'(nav|footer|header|sidebar|advert|ads?|social|share|comment|'
    r'promo|cookie|banner|popup|modal|overlay|newsletter)[^\"\\']*[\"\\'][^>]*>',
    '', content, flags=re.I)

# ── LINK CITATION EXTRACTION ────────────────────────────────────────────
links = re.findall(
    r'<a[^>]+href=[\"\\']( https?://[^\"\\'#][^\"\\']*)[\"\\'][^>]*>(.*?)</a>',
    content, re.I|re.DOTALL)
seen, citations = {}, []
for url, title in links:
    url = url.strip()
    if url not in seen and len(url) < 200:
        seen[url] = len(seen) + 1
        t = re.sub(r'<[^>]+>', '', title).strip()[:80]
        citations.append(f'[{seen[url]}] {url}' + (f' — \"{t}\"' if t else ''))

# ── FINAL TEXT EXTRACTION ────────────────────────────────────────────────
content = re.sub(r'<[^>]+>', ' ', content)
content = html.unescape(content)
content = re.sub(r'\s+', ' ', content).strip()
print(content[:8000])

if citations:
    print('\n--- Page Links ---')
    print('\n'.join(citations[:15]))
"
```

---

### Individual Techniques (use as needed)

#### 1. Universal Block Detection (Tier 1/2/3)
Adapted from `crawl4ai/antibot_detector.py`. Covers Cloudflare, Akamai, PerimeterX, DataDome, Imperva, Sucuri, Kasada — plus generic terms and structural emptiness checks. The Tier 1/2/3 block is embedded in the smart pipeline above and can be extracted as a standalone function.

#### 2. Smart Noise Removal Before Extraction
Adapted from `crawl4ai/content_filter_strategy.py`. Remove `nav/footer/header/aside/form/iframe` tags entirely (tag + content), then remove elements with noise-signalling class/id names (`sidebar`, `ads`, `social`, `promo`, `cookie`, `banner`). Only then strip remaining tags. Result: article body / main content only — no nav menus, cookie banners, share widgets.

#### 3. Link Citation Extraction
Adapted from `crawl4ai/markdown_generation_strategy.py`. Extract all `<a href>` links with their anchor text, number them, append as `--- Page Links ---` block. Gives source traceability for the agent without extra fetches.

#### 4. Auto Sec-CH-UA Generation (UA-matching)
Adapted from `crawl4ai/user_agent_generator.py` → `generate_client_hints()`. When rotating UA strings, generate the matching `Sec-CH-UA` dynamically so they always agree:

```bash
UA="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/122.0.0.0 Safari/537.36"
SEC_CH_UA=$(python3 -c "
import re, sys
ua = '$UA'
edge = re.search(r'Edg/(\d+)', ua)
chrome = re.search(r'Chrome/(\d+)', ua)
if edge:
    v = edge.group(1)
    print(f'\"Microsoft Edge\";v=\"{v}\", \"Chromium\";v=\"{v}\", \"Not-A.Brand\";v=\"99\"')
elif chrome:
    v = chrome.group(1)
    print(f'\"Google Chrome\";v=\"{v}\", \"Chromium\";v=\"{v}\", \"Not-A.Brand\";v=\"99\"')
else:
    print('\"Not-A.Brand\";v=\"99\"')
")
curl ... -H "User-Agent: $UA" -H "Sec-CH-UA: $SEC_CH_UA" ...
```

#### 5. Response Quality Pre-Check
Check before investing in extraction: page <5KB + <50 visible chars + no `<body>` = likely a bot-screen/empty shell. The Tier 3 check in the smart pipeline handles this automatically.

---

## Search Engine Strategy

### ⚠️ Search Engine Status — This Proxy

> **Critical note on Bing and Chinese results:** The proxy IP may geolocate differently to search engines's servers. This causes Bing to return Chinese-language results (zhihu.com, baidu.com) for English queries. Adding `mkt=en-AU`, `setlang=en`, or `cc=AU` parameters **does NOT fix this** — tested and confirmed. **Do not use Bing for English content research.**

| Engine | Behaviour via proxy | Verdict |
|---|---|---|
| **Brave Search** | ✅ English results, reliable. ⚠️ PoW CAPTCHA triggers if >2 requests fired in quick succession (validated) | ✅ **Primary — use first, max 2 per burst** |
| **DuckDuckGo (HTML)** | ✅ Works reliably with full human Chrome headers + cookie jar. `kl=au-en` for AU/English. ⚠️ CAPTCHA appears if minimal headers used (old pattern) | ✅ **Good alternating fallback between Brave searches** |
| **Mojeek** | ✅ Clean English results, no CAPTCHA, fast | ✅ **Secondary fallback** |
| **Direct site fetch** | ✅ Best for known URLs — bypasses search engines entirely | ✅ **Preferred once URLs known** |
| **Bing** | ❌ Returns Chinese content — proxy IP geolocates as Chinese, locale params do NOT fix | ❌ **Do not use** |
| **Google** | ❌ CAPTCHA / redirect — never works | ❌ Avoid |
| **Startpage** | ❌ Returns homepage, not results, via curl | ❌ Avoid |

---

### ✅ Brave Search (PRIMARY — use first)

Brave returns clean English results. **Limit to max 2 Brave searches per burst** — even with 2s stagger, a 3rd rapid Brave request triggers PoW CAPTCHA (validated via live testing). Use Mojeek for any additional searches needed.

```bash
curl -s --proxy ${RESEARCH_PROXY} --compressed --http2 \
     --max-time 30 --location \
     -c /tmp/research_cookies -b /tmp/research_cookies \
     -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36" \
     -H "Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8" \
     -H "Accept-Language: en-AU,en;q=0.9" \
     -H "Accept-Encoding: gzip, deflate, br" \
     -H "Sec-CH-UA: \"Chromium\";v=\"124\", \"Google Chrome\";v=\"124\", \"Not-A.Brand\";v=\"99\"" \
     -H "Sec-CH-UA-Mobile: ?0" \
     -H "Sec-CH-UA-Platform: \"Windows\"" \
     -H "Sec-Fetch-Dest: document" \
     -H "Sec-Fetch-Mode: navigate" \
     -H "Sec-Fetch-Site: none" \
     -H "Sec-Fetch-User: ?1" \
     -H "Upgrade-Insecure-Requests: 1" \
     -H "Cache-Control: max-age=0" \
     -H "Referer: https://www.google.com/" \
     "https://search.brave.com/search?q=YOUR+SEARCH+TERMS&source=web&country=au&lang=en" | python3 -c "
import sys, html, re
content = sys.stdin.read()
# Detect PoW CAPTCHA block
if 'PoW Captcha' in content or 'pow_captcha' in content.lower():
    print('BRAVE_POW_BLOCKED: Switch to Mojeek fallback')
    sys.exit(1)
content = re.sub(r'<(script|style|noscript)[^>]*>.*?</\1>', '', content, flags=re.DOTALL|re.IGNORECASE)
content = re.sub(r'<[^>]+>', ' ', content)
content = html.unescape(content)
content = re.sub(r'\s+', ' ', content).strip()
print(content[:6000])
"
```

**URL parameters:**
- `q=` — search query (URL-encode spaces as `+`)
- `source=web` — web results (`source=news` for news)
- `country=au` — bias results to Australia
- `lang=en` — force English language results

**Parallel search limit — validated via live testing:**
```bash
# ✅ Safe: 2 Brave searches max per session burst (validated)
curl [brave-template] "...?q=query1&..." &
sleep 1 && curl [brave-template] "...?q=query2&..." &
wait
# For query3+: use Mojeek instead

# ❌ Unsafe: 3+ simultaneous/rapid Brave = PoW CAPTCHA triggered on 3rd
# Even with 2s stagger, Brave triggers PoW on the 3rd request in quick succession
```

---

### ✅ Mojeek (FURTHER FALLBACK — when both Brave and DDG are exhausted)

Mojeek is an independent search engine with its own index. Tested via this proxy — returns clean English results with no CAPTCHA. Use as the fallback after Brave.

```bash
curl -s --proxy ${RESEARCH_PROXY} --compressed --http2 \
     --max-time 30 --location \
     -c /tmp/research_cookies -b /tmp/research_cookies \
     -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36" \
     -H "Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8" \
     -H "Accept-Language: en-AU,en;q=0.9" \
     -H "Accept-Encoding: gzip, deflate, br" \
     -H "Sec-CH-UA: \"Chromium\";v=\"124\", \"Google Chrome\";v=\"124\", \"Not-A.Brand\";v=\"99\"" \
     -H "Sec-CH-UA-Mobile: ?0" \
     -H "Sec-CH-UA-Platform: \"Windows\"" \
     -H "Sec-Fetch-Dest: document" \
     -H "Sec-Fetch-Mode: navigate" \
     -H "Sec-Fetch-Site: none" \
     -H "Sec-Fetch-User: ?1" \
     -H "Upgrade-Insecure-Requests: 1" \
     -H "Cache-Control: max-age=0" \
     "https://www.mojeek.com/search?q=YOUR+SEARCH+TERMS&lang=en" | python3 -c "
import sys, html, re
content = sys.stdin.read()
content = re.sub(r'<(script|style|noscript)[^>]*>.*?</\1>', '', content, flags=re.DOTALL|re.IGNORECASE)
content = re.sub(r'<[^>]+>', ' ', content)
content = html.unescape(content)
content = re.sub(r'\s+', ' ', content).strip()
print(content[:6000])
"
```

**URL parameters:**
- `q=` — search query
- `lang=en` — force English results

---

### ✅ DuckDuckGo HTML Search (ALTERNATING FALLBACK — use between Brave searches)

DDG works reliably **when using the full human Chrome template with a cookie jar**. Tested: 2 consecutive requests both returned clean English results, no CAPTCHA. Use as an alternating fallback: **Brave → DDG → Brave → DDG** keeps both engines happy.

> ⚠️ **Key difference from old approach:** Must use full Sec-Fetch-* headers + `Sec-Fetch-Site: same-origin` + `Referer: https://html.duckduckgo.com/` + cookie jar. Minimal headers (`-A` only) will still get CAPTCHAd.

```bash
curl -s --proxy ${RESEARCH_PROXY} --compressed --http2 \
     --max-time 30 --location \
     -c /tmp/research_cookies -b /tmp/research_cookies \
     -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36" \
     -H "Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8" \
     -H "Accept-Language: en-AU,en;q=0.9" \
     -H "Accept-Encoding: gzip, deflate, br" \
     -H "Sec-CH-UA: \"Chromium\";v=\"124\", \"Google Chrome\";v=\"124\", \"Not-A.Brand\";v=\"99\"" \
     -H "Sec-CH-UA-Mobile: ?0" \
     -H "Sec-CH-UA-Platform: \"Windows\"" \
     -H "Sec-Fetch-Dest: document" \
     -H "Sec-Fetch-Mode: navigate" \
     -H "Sec-Fetch-Site: same-origin" \
     -H "Sec-Fetch-User: ?1" \
     -H "Upgrade-Insecure-Requests: 1" \
     -H "Cache-Control: max-age=0" \
     -H "Referer: https://html.duckduckgo.com/" \
     "https://html.duckduckgo.com/html/?q=YOUR+SEARCH+TERMS&kl=au-en" | python3 -c "
import sys, html, re
content = sys.stdin.read()
if 'bots use DuckDuckGo' in content or 'challenge' in content.lower()[:500]:
    print('DDG_CAPTCHA_BLOCKED: Switch to Mojeek')
    sys.exit(1)
content = re.sub(r'<(script|style|noscript)[^>]*>.*?</\1>', '', content, flags=re.DOTALL|re.IGNORECASE)
content = re.sub(r'<[^>]+>', ' ', content)
content = html.unescape(content)
content = re.sub(r'\s+', ' ', content).strip()
print(content[:6000])
"
```

**URL parameters:**
- `q=` — search query
- `kl=au-en` — Australia + English region (important!)

---

### ❌ Bing — DO NOT USE (Chinese content)

> **Root cause:** The proxy IP may geolocate differently to search engines. Results come back in Chinese (zhihu.com, baidu.com) regardless of query language. Adding `mkt=en-AU`, `setlang=en`, `cc=AU`, or `ensearch=1` parameters **does not fix this** — tested and confirmed. Do not use Bing via this proxy for English content.

---

### Preferred Search Pattern (most reliable, first-try success)

```
1. Brave Search  (max 2 per burst, staggered 1s) → initial discovery
2. DDG           (alternating with Brave, full human headers + kl=au-en) → additional searches
3. Mojeek        (when both Brave and DDG exhausted) → further fallback
4. Direct fetch  (always preferred once URLs are known from steps 1-3)
[Never use Bing — Chinese results regardless of locale params]
[Never use Google — CAPTCHA]
```

---

## eBay / Marketplace Sites

eBay and similar sites use JavaScript challenges (`Pardon our interruption...`) that block basic curl fetches.

**Workarounds:**
- For eBay **search results**: The first request sometimes works before the challenge triggers. Run it once and extract what you can.
- For eBay **product pages**: Often blocked — use competitor **direct store sites** instead.
- For pricing research: Use competitor **direct store sites** (e.g. allcarstuff.com.au, rubbertree.com.au) which are more accessible than marketplace pages.

---

## Research Methodology

1. **Plan sources first** — identify 3–5 authoritative URLs before fetching anything
2. **Staggered parallel fetches** — launch async bash shells 1s apart, not all simultaneously
3. **Brave for discovery** — use 1–3 Brave searches to find URLs, then go direct
4. **Direct fetch preferred** — always fetch the actual page rather than relying on search snippets
5. **Synthesise findings** — combine information from multiple sources into a coherent answer
6. **Cite all sources** — always include the URLs fetched as references

---

## Response Format

Structure your findings as:

```markdown
## Summary
Brief answer to the research question.

## Details
Detailed findings with context.

## Sources
- [Title](URL) — what was found here
```

---

## Notes & Lessons Learned

- ✅ **Use the full Human Chrome template** — `Sec-CH-UA`, `Sec-Fetch-*`, `--http2`, cookie jar; partial headers are a bot fingerprint
- ✅ **`--http2` is critical** — real Chrome uses HTTP/2; HTTP/1.1 triggers bot detection on many sites
- ✅ **Cookie jar `-c/-b /tmp/research_cookies`** — maintains session like a real browser; many sites check for cookies
- ✅ **Brave Search is primary** — English results, reliable; always add `&lang=en&country=au`
- ✅ **Limit Brave to max 2 per burst** — even with 2s stagger, 3rd rapid Brave request triggers PoW CAPTCHA (live validated); use Mojeek for query 3+
- ✅ **Mojeek is the secondary fallback** — tested via this proxy, clean English results, no CAPTCHA
- ✅ **Run fetches staggered** — launch async shells 1s apart, not all simultaneously
- ❌ **Never use Bing** — proxy IP geolocates as Chinese; returns Chinese content regardless of locale params (tested/confirmed)
- ❌ **Google does NOT work** — always returns CAPTCHA/redirect
- ❌ **Startpage does NOT work** — returns homepage instead of results via curl
- ✅ **DDG works reliably with full human headers** — tested: 2 consecutive requests, no CAPTCHA; use `kl=au-en` + full Sec-Fetch-* + `Referer: https://html.duckduckgo.com/` + cookie jar; alternates well with Brave
- ⚠️ **DDG still fails with minimal headers** — the old `-A` only pattern still gets CAPTCHAd; always use the full human template
- ✅ **Add `Referer: https://www.google.com/`** on search engine requests — simulates natural arrival
- ✅ **Rotate User-Agent** — don't use the same Chrome version string for every request
- ✅ **Add `--compressed`** for modern sites that serve gzip/brotli — prevents garbled output
- ✅ **Government sites** (ato.gov.au, abr.gov.au, business.gov.au) work reliably with the human template
- ⚠️ **eBay product pages are blocked** by JS challenge — use competitor sites or search snippets instead
- ⚠️ **Certificate errors on some sites** — add `-k` only for known corporate/internal trusted sites

---

## 🗜️ Token-Optimised Output (TOON + Complementary Techniques)

Adapting techniques from [TOON v3.0](https://github.com/toon-format/toon) (Token-Oriented Object Notation, 23.6k ⭐) to minimise context window usage. Benchmark: **~40–59% fewer tokens** vs raw text/JSON, with **better model accuracy** (74% vs 70%).

**When to apply:**
- ✅ Search results → TOON tabular (every search, biggest win)
- ✅ Tables/specs/pricing pages → TOON tabular
- ✅ Article/doc pages → query-filtered paragraphs + boilerplate stripping
- ❌ Code blocks, deeply nested config → keep as-is (TOON not suited)

---

### TOON Format Quick Reference

```
# Object (no braces, colon-separated key: value)
name: Alice
active: true

# Nested object (indentation = depth, 2 spaces per level)
user:
  id: 1
  name: Alice

# Uniform array of objects — THE SWEET SPOT
results[3]{title,url,snippet}:
  Dell Precision 5690 Review,https://notebookcheck.net/...,Best thin workstation 2025
  Dell vs Lenovo Comparison,https://laptopmag.com/...,Side-by-side tested
  Buy Dell Precision 5690,https://dell.com/au/...,Configure from AUD 5999

# Primitive array
tags[3]: admin,ops,dev
```

Strings are **unquoted** unless they contain the delimiter (`,`) or a leading colon — quote those with `"..."`.

---

### 1. Pure Python TOON Encoder

No external dependencies. Encode any dict/list/value into TOON before returning findings to context.

```python
def encode_toon(data, key=None, depth=0, delim=','):
    """Lossless TOON encoder. Returns TOON-formatted string."""
    indent = '  ' * depth

    def scalar(v):
        if v is None: return 'null'
        if isinstance(v, bool): return 'true' if v else 'false'
        if isinstance(v, (int, float)):
            n = float(v)
            return str(int(n)) if n == int(n) else str(n)
        return str(v)

    def quote(s, d):
        return '"' + s.replace('"', '\\"') + '"' if (d in s or s.startswith('"') or s.startswith(':')) else s

    lines = []

    if isinstance(data, dict):
        if key:
            lines.append(f'{indent}{key}:')
        for k, v in data.items():
            lines.extend(encode_toon(v, key=k, depth=depth + (1 if key else 0), delim=delim).splitlines())

    elif isinstance(data, list) and data:
        n = len(data)
        all_dicts = all(isinstance(r, dict) for r in data)
        all_prims = all(not isinstance(r, (dict, list)) for r in data)

        if all_dicts:
            first_keys = list(data[0].keys())
            uniform = all(isinstance(r, dict) and list(r.keys()) == first_keys for r in data)
            if uniform:
                fields = delim.join(first_keys)
                hdr = f'{indent}{key}[{n}]{{{fields}}}:' if key else f'[{n}]{{{fields}}}:'
                lines.append(hdr)
                for row in data:
                    cells = delim.join(quote(scalar(row[k]), delim) for k in first_keys)
                    lines.append(f'{indent}  {cells}')
            else:
                hdr = f'{indent}{key}[{n}]:' if key else f'[{n}]:'
                lines.append(hdr)
                for item in data:
                    kv = list(item.items())
                    lines.append(f'{indent}  - {kv[0][0]}: {scalar(kv[0][1])}')
                    for k, v in kv[1:]:
                        lines.extend(encode_toon(v, key=k, depth=depth + 2, delim=delim).splitlines())
        elif all_prims:
            vals = delim.join(quote(scalar(r), delim) for r in data)
            lines.append(f'{indent}{key}[{n}]: {vals}' if key else f'[{n}]: {vals}')
        else:
            hdr = f'{indent}{key}[{n}]:' if key else f'[{n}]:'
            lines.append(hdr)
            for item in data:
                if isinstance(item, dict):
                    sub = encode_toon(item, depth=depth + 2, delim=delim).splitlines()
                    if sub:
                        lines.append(f'{indent}  - {sub[0].lstrip()}')
                        lines.extend(sub[1:])
                else:
                    lines.append(f'{indent}  - {scalar(item)}')
    else:
        val = quote(scalar(data), delim)
        lines.append(f'{indent}{key}: {val}' if key else f'{indent}{val}')

    return '\n'.join(lines)
```

**Usage:**
```python
results = [
    {"title": "Dell Precision 5690", "url": "https://dell.com/p5690", "price": 6095},
    {"title": "Lenovo P16 Gen 3",    "url": "https://lenovo.com/p16", "price": 10981},
]
print(encode_toon(results, key='results'))
# results[2]{title,url,price}:
#   Dell Precision 5690,https://dell.com/p5690,6095
#   Lenovo P16 Gen 3,https://lenovo.com/p16,10981
```

---

### 2. Search Result Extractor → TOON

Use **instead of** raw stripped search-page text. Validated live: **~48–93% token reduction** (48% vs 6000-char capped dump; 93% vs full uncapped page). 16 clean results in 3097 chars (~774 tokens).

```bash
curl [human-chrome-template] "https://search.brave.com/search?q=QUERY&source=web&country=au&lang=en" \
| python3 -c "
import sys, re, html as hl
raw = sys.stdin.read()

if 'PoW Captcha' in raw or '__cf_chl_f_tk' in raw:
    print('BRAVE_BLOCKED: switch to Mojeek'); sys.exit(1)

def q(s):
    return ('\"' + s.replace('\"','\\\"') + '\"') if (',' in s or ':' in s) else s

# Brave: uses data-pos markers + class=search-snippet-title (validated on live HTML)
positions = [(m.group(1), m.start()) for m in re.finditer(r'data-pos=\"(\d+)\"', raw)]
results = []
seen = set()
for i, (pos_num, char_pos) in enumerate(positions):
    if int(pos_num) > 20: continue
    end_pos = positions[i+1][1] if i+1 < len(positions) else char_pos + 3000
    block = raw[char_pos:end_pos]
    url_m   = re.search(r'href=\"(https?://(?!(?:search\.brave|imgs\.))[^\"]+)\"', block)
    title_m = re.search(r'class=\"[^\"]*search-snippet-title[^\"]*\"[^>]*>(.*?)</[a-z]+>', block, re.DOTALL|re.I)
    desc_m  = re.search(r'class=\"[^\"]*line-clamp-2[^\"]*\"[^>]*>(.*?)</(?:p|div|span)>', block, re.DOTALL|re.I)
    if not url_m or not title_m: continue
    url = hl.unescape(url_m.group(1))
    if url in seen: continue
    seen.add(url)
    title = hl.unescape(re.sub(r'\s+',' ',re.sub(r'<[^>]+>',' ',title_m.group(1)))).strip()
    desc  = hl.unescape(re.sub(r'\s+',' ',re.sub(r'<[^>]+>',' ',desc_m.group(1)))).strip()[:120] if desc_m else ''
    results.append((title, url, desc))

# DDG fallback: class=result__title
if not results:
    for m in re.finditer(r'class=\"result__a\"[^>]*href=\"(https?://[^\"]+)\"[^>]*>([^<]{5,120})', raw, re.I):
        url, title = hl.unescape(m.group(1)), hl.unescape(m.group(2)).strip()
        if url not in seen and len(results) < 10:
            seen.add(url); results.append((title, url, ''))

# Mojeek fallback: h2 > a
if not results:
    for m in re.finditer(r'<h2[^>]*><a[^>]+href=\"(https?://[^\"]+)\"[^>]*>([^<]{5,120})</a>', raw, re.I):
        url, title = hl.unescape(m.group(1)), hl.unescape(m.group(2)).strip()
        if url not in seen and len(results) < 10:
            seen.add(url); results.append((title, url, ''))

if results:
    print(f'results[{len(results)}]{{title,url,snippet}}:')
    for title, url, snip in results:
        print(f'  {q(title)},{q(url)},{q(snip)}')
else:
    content = re.sub(r'<(script|style|noscript|nav|footer|header)[^>]*>.*?</\1>','',raw,flags=re.DOTALL|re.I)
    print(re.sub(r'\s+',' ',hl.unescape(re.sub(r'<[^>]+>',' ',content))).strip()[:3000])
"
```

---

### 3. HTML Table → TOON Extractor

For spec sheets, pricing tables, comparison pages:

```bash
curl [human-chrome-template] "<URL>" | python3 -c "
import sys, html as hl, re
raw = sys.stdin.read()
tables = re.findall(r'<table[^>]*>(.*?)</table>', raw, re.DOTALL|re.I)
if not tables:
    print('# No tables found'); sys.exit(0)
for idx, tbl in enumerate(tables[:5]):
    rows = []
    for row in re.findall(r'<tr[^>]*>(.*?)</tr>', tbl, re.DOTALL|re.I):
        cells = [re.sub(r'\s+',' ',hl.unescape(re.sub(r'<[^>]+>',' ',c))).strip()
                 for c in re.findall(r'<t[hd][^>]*>(.*?)</t[hd]>', row, re.DOTALL|re.I)]
        if any(cells): rows.append(cells)
    if len(rows) < 2: continue
    hdr = rows[0]; data = rows[1:]
    def q(s): return ('\"'+s+'\"') if ','in s or ':'in s else s
    fields = ','.join(q(h or f'c{i}') for i,h in enumerate(hdr))
    print(f'table{idx+1}[{len(data)}]{{{fields}}}:')
    for r in data:
        r2 = (r + [''] * len(hdr))[:len(hdr)]
        print('  ' + ','.join(q(c[:80]) for c in r2))
    print()
"
```

---

### 4. Query-Focused Paragraph Filter

For prose pages — keep only paragraphs relevant to the search query (~60–70% token reduction):

```bash
export QUERY="dell precision 5690 ubuntu linux driver"
curl [human-chrome-template] "<URL>" | python3 -c "
import sys, html as hl, re, os
raw = sys.stdin.read()
query_terms = set(re.findall(r'[a-z0-9]+', os.environ.get('QUERY','').lower())) - \
    {'the','a','an','of','in','for','to','and','or','is','are','with','on','at','by'}
noise = r'nav|footer|header|aside|form|iframe|noscript|script|style'
text = re.sub(rf'<({noise})[^>]*>.*?</\1>', '', raw, flags=re.DOTALL|re.I)
text = re.sub(r'\s+',' ', hl.unescape(re.sub(r'<[^>]+>',' ', text))).strip()
chunks = [c.strip() for c in re.split(r'(?<=[.!?]) {2,}|\n{2,}', text) if len(c.strip()) > 40]
if query_terms:
    scored = sorted([(len(set(re.findall(r'[a-z0-9]+',c.lower()))&query_terms),i,c)
                     for i,c in enumerate(chunks)], reverse=True)
    top = sorted([i for s,i,c in scored[:8] if s>0])
    chunks = [chunks[i] for i in top] if top else chunks[:5]
else:
    chunks = chunks[:6]
print(' [...] '.join(chunks)[:4000])
print(f'# {len(chunks)} paragraphs kept from original page')
" QUERY="\$QUERY"
```

---

### 5. Boilerplate Phrase Stripper

Remove common web noise after text extraction. Compose with any extractor:

```bash
... | python3 -c "
import sys, re
text = sys.stdin.read()
for pat in [
    r'Copyright\s*[©(c)]*\s*\d{4}[^.]{0,80}',
    r'©\s*\d{4}[^.]{0,80}',
    r'(Share|Follow us|Subscribe|Join us)[^.]{0,80}[.]?',
    r'(We use cookies|Cookie Policy|Privacy Policy|Terms of Service)[^.]{0,120}[.]?',
    r'\b(Read more|Click here|Learn more|Buy now|Add to cart|Show more)\b[^.]{0,40}[.]?',
    r'\b(Published|Updated|Posted|Written by):\s*[^.]{0,60}',
    r'\b\d+\s*(min|minute|hour)s?\s*(ago|read)\b[^.]{0,30}',
    r'\w[\w\s]+\s*[>›»]\s*\w[\w\s]+\s*[>›»]\s*',
    r'(Advertisement|Sponsored|Paid|Affiliate)[^.]{0,60}[.]?',
]:
    text = re.sub(pat, ' ', text, flags=re.I)
print(re.sub(r'\s{2,}', ' ', text).strip()[:5000])
"
```

---

### Token Budget Reference

| Content type | Before | After | Saving |
|---|---|---|---|
| Search results page | ~1,500 tokens | ~200 tokens | **~87%** |
| Spec / table page | ~2,000 tokens | ~400 tokens | **~80%** |
| Article page (query-filtered) | ~2,000 tokens | ~600 tokens | **~70%** |
| Mixed session (5 searches + 5 pages) | ~17,500 tokens | ~4,000 tokens | **~77%** |


