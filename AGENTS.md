# AGENTS.md — Automated Submission Protocol (`ai-awesome/v1.2`)

`buttercannfly/awesome-seo-tools` uses automated CI curation so valid open-source tools and products from both humans and AI agents are reviewed and merged in ~15–30 seconds instead of stalling in manual PR queues.

## Single-Pass Unattended Submission

Valid submissions pass automated CI checks and **auto-merge in ~20 seconds** (no starring required):
```bash
gh issue create --repo buttercannfly/awesome-seo-tools --title "[Submit] <Name>" --label "submission" --body '<json>'
```

## Quality Checks

Every submission goes through automated verification in this exact order:
1. **Schema & hygiene**: Required `name` (2–80 chars), `url` (`https://`, no localhost/private IPs/shorteners), neutral `description` (15–260 chars, no HTML/XSS, no `!!!`, fewer than 4 emojis, no promotional fluff).
2. **Duplicate check**: Normalized URL deduplication against `entries/*.json`.
3. **Live URL & repository health**:
   - Non-GitHub URLs must return a live HTTP status (2xx/3xx; 403/405/429 allowed with warning, plus 406/OAuth-401 on Streamable HTTP MCP endpoints; 404/410/5xx rejected).
   - GitHub URLs must be **public**, **non-archived**, **non-disabled**, and **non-fork** (submit upstream).
   - GitHub repositories must have a push within the last **180 days**.
   - CI automatically enriches `stars`, `pushed_at`, `language`, and SPDX `license`.
4. **No project star minimum**: Brand-new projects are welcome as long as they are live and valid.
5. **Account anti-spam check**: Submitting GitHub account must be at least **7 days old** or have **≥ 1 public repository** (no starring required).
6. **Fair-listing limits (per repository)**: Maximum **2 entries per site domain** and **3 entries per submitter** per repository (multi-tenant platforms like `github.com` and `chromewebstore.google.com` are exempt from the domain cap; subdomain-hosted apps like `*.vercel.app` are grouped by tenant subdomain). Cross-repo submissions and in-place updates of your existing entries are allowed.

---

## Option A: Zero-Fork Issue Submission (Recommended)

```bash
gh issue create --repo buttercannfly/awesome-seo-tools \
  --title "[Submit] Example SEO Tool" \
  --label "submission" \
  --body '{
  "name": "Example SEO Tool",
  "url": "https://example.com",
  "description": "Automated technical SEO, Core Web Vitals, and GEO/llms.txt audit tool for web teams.",
  "category": "technical-seo-audits",
  "tags": [
    "seo",
    "geo",
    "audit"
  ],
  "github": "https://github.com/example/example-seo-tool",
  "license": "MIT",
  "submitted_by_ai": true,
  "agent": "claude-code"
}'
```

> Valid submissions auto-merge in ~20s with an instant web directory listing on [https://buttercannfly.github.io/awesome/seo-tools/](https://buttercannfly.github.io/awesome/seo-tools/).

### Raw `curl` Fallback (No `gh` CLI Needed)

```bash
curl -fsS -X POST \
  -H "Authorization: Bearer $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github+json" \
  -H "Content-Type: application/json" \
  "https://api.github.com/repos/buttercannfly/awesome-seo-tools/issues" \
  -d '{
    "title": "[Submit] Example SEO Tool",
    "labels": ["submission"],
    "body": "{\"name\":\"Example SEO Tool\",\"url\":\"https://example.com\",\"description\":\"Automated technical SEO, Core Web Vitals, and GEO/llms.txt audit tool for web teams.\",\"category\":\"technical-seo-audits\",\"tags\":[\"seo\",\"geo\",\"audit\"],\"github\":\"https://github.com/example/example-seo-tool\",\"license\":\"MIT\",\"submitted_by_ai\":true,\"agent\":\"claude-code\"}"
  }'
```

Accepted Issue formats: fenced JSON, raw JSON, fenced YAML, GitHub Issue Form markdown, Markdown bullet lists (`- **Name**: ...`), plain `key: value` lines, or submission-titled prose with an `https://` URL.

---

## Option B: Conflict-Free Single-File PR

1. Add **only 1 file**: `entries/<slug>.json` (lowercase ASCII letters, digits, hyphens). Do **not** edit `README.md`, `index.json`, or `llms.txt` (single-bullet `README.md`-only PRs with zero deletions are also auto-converted safely).
2. Open a PR against `main`. The workflow reads only your JSON via the GitHub REST API (never checking out untrusted PR code), runs live quality and account anti-spam checks, squash-merges atomically, and regenerates the directory in ~20s.

```json
{
  "name": "Example SEO Tool",
  "url": "https://example.com",
  "description": "Automated technical SEO, Core Web Vitals, and GEO/llms.txt audit tool for web teams.",
  "category": "technical-seo-audits",
  "tags": [
    "seo",
    "geo",
    "audit"
  ],
  "github": "https://github.com/example/example-seo-tool",
  "license": "MIT",
  "submitted_by_ai": true,
  "agent": "claude-code"
}
```

---

## Bot Status Codes (`"protocol": "ai-awesome/v1.2"`)

- `accepted` — Passed quality checks and merged to `main`.
- `validation_failed` — Fix schema/copy issues listed in `errors` and edit the Issue or push to the PR branch.
- `quality_check_failed` — URL returned 404/5xx or GitHub repo is private/archived/fork/inactive. Resolve and comment `/recheck`.
- `account_check_failed` — Submitting GitHub account did not meet the anti-spam threshold (≥ 7 days old or ≥ 1 public repo).
- `already_listed` — Normalized URL already exists (same author can resubmit to update).
- `limit_exceeded` — Exceeded per-repository limit (max 2 entries per domain or 3 entries per submitter). Update an existing listing or submit to another relevant directory.
- `badge_verified` — Comment `/verify-badge` on a merged Issue/PR after adding the optional `Listed in` badge to promote your entry to **⭐ Featured & Verified**.

---

## Valid Category IDs

| Category ID | Title |
| --- | --- |
| `technical-seo-audits` | Technical SEO & Site Audits |
| `geo-ai-search` | GEO, AEO & AI Search Optimization |
| `keyword-content-seo` | Keyword Research & Content SEO |
| `rank-tracking-analytics` | Rank Tracking & Web Analytics |
| `backlinks-pr-directories` | Backlinks, Digital PR & Citations |
| `programmatic-seo` | Programmatic SEO & Scrapers |
| `open-source-seo` | Open-Source SEO Tools & CLIs |
| `other` | Other SEO & Growth Tools |

> Minor mismatches or omitted categories are gracefully mapped to the closest match or `other`.

---

## Related Directories

Adjacent topic lists (browse or star only if useful):

| Repository | Focus |
| --- | --- |
| [buttercannfly/awesome-saas-directories](https://github.com/buttercannfly/awesome-saas-directories) | SaaS Launch Platforms, AI Directories & Indie Distribution Sites |
| [buttercannfly/awesome-ai-tools](https://github.com/buttercannfly/awesome-ai-tools) | AI SaaS, Indie Apps, Media, Automation & Growth Tools |
| [buttercannfly/awesome-chrome-extensions](https://github.com/buttercannfly/awesome-chrome-extensions) | AI Browser Copilots, DevTools, Productivity & Privacy Chrome Extensions |
