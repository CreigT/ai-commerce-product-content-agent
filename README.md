# Product Content Agent — Day 3

**Autonomous AI Commerce · Product Creation / Content module.** Simple, static, no keys.

Give it a product (typed in, or from the Day 2 Research Agent). It writes **titles, descriptions, bullets, SEO tags and social captions** in your browser using free templates — then lets you **copy** or **export** them (JSON / CSV / Markdown).

**Sponsored by CREIGNIFICENT LLC** · Part of CREIGNIFICENT AI OS

- Live preview (any static host): https://raw.githack.com/CreigT/ai-commerce-product-content-agent/main/index.html
- Repo: https://github.com/CreigT/ai-commerce-product-content-agent

## How to use (60 seconds)
1. Open `index.html` (double-click, or deploy it).
2. Click **Load sample research** and pick a product — or type your own.
3. Add your real features (one per line) and press **Generate content**.
4. Click **Copy** next to anything, or **Download JSON / CSV / Markdown**.
5. Review the amber flags, edit as needed, then publish yourself.

Every adjustable setting (tone phrases, templates, length limits, risky-phrase list, affiliate disclosure, defaults) is in the single `CONFIG` object at the top of the `<script>` in `index.html`.

## Deploy to Vercel
Import this repo at https://vercel.com/new — Framework: **Other**, no build command, no output directory. `vercel.json` only adds security headers.

## SECURE
- Runs 100% client-side. No API keys, no secrets, no network calls (CSP `connect-src 'none'`).
- Untrusted input is rendered with `textContent` only — no HTML injection. Links must be `http(s)`.
- CSV export neutralizes spreadsheet formulas. Uploaded JSON limited to 500 KB / 50 items.
- Data stays in your browser's `localStorage` (last 20 packages). "Clear saved" erases it.
- The agent only drafts. It never posts, emails or charges anything.
- Never commit keys. This module has none; if you add any later, use Vercel environment variables.

## VERIFY
- Open the page → **Load sample research** → **Generate content** → copy and export buttons work.
- Compare with `sample-content-output.json` (expected output shape).
- Check amber review flags and character counters before publishing.
- Test an HTML-looking product name: it must display as plain text.
- Full checklist: [`docs/OPERATIONAL_CARD.md`](docs/OPERATIONAL_CARD.md) §5.

## DOCUMENT
- [`docs/OPERATIONAL_CARD.md`](docs/OPERATIONAL_CARD.md) — purpose, trust boundaries, enforcement, non-goals, verification, next step
- [`docs/DATA_CARD.md`](docs/DATA_CARD.md) — fields, source, privacy, limits (also shown on the page)
- `sample-research-output.json` — Day 2 input sample · `sample-content-output.json` — Day 3 output sample
- `og-card.png` — 1200×630 social image (OG/Twitter meta tags are in `index.html`; swap the absolute image URL for your own domain after deploying)

## Platform
| Day | Module | Repo |
|---|---|---|
| 1 | Storefront + Paywall | [ai-commerce-daily-storefront](https://github.com/CreigT/ai-commerce-daily-storefront) |
| 2 | Product Research Agent | [ai-commerce-product-research-agent](https://github.com/CreigT/ai-commerce-product-research-agent) |
| **3** | **Product Content Agent** | this repo |
| 4 | Pricing Agent (next) | `ai-commerce-pricing-agent` |

MIT License · © 2026 CREIGNIFICENT LLC · **Sponsored by CREIGNIFICENT LLC**
