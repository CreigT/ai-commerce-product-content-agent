# OPERATIONAL CARD — Product Content Agent (Day 3)

| | |
|---|---|
| Module | Product Creation / Content Agent |
| Platform | Autonomous AI Commerce · CREIGNIFICENT AI OS |
| Repo | `ai-commerce-product-content-agent` |
| Version / status | 1.0.0 · production-ready (static) |
| Date | 2026-12-08 |
| Owner | Terrence Creig, CREIGNIFICENT LLC |
| Sponsor | **Sponsored by CREIGNIFICENT LLC** |
| License | MIT |

## 1. Purpose
Turn one product (typed in, or picked from the Day 2 Product Research Agent's `research-output.json`) into a ready-to-review content package: 5 titles, short and long descriptions, bullets, SEO fields (title tag, meta description, slug, keywords, hashtags, JSON-LD), and captions for X, LinkedIn, Facebook and Instagram. Output feeds the Day 1 storefront (`CONFIG.products`) and later modules (Pricing, Scheduler).

## 2. Trust boundaries
- **Runs only in the visitor's browser.** No backend, no database, no network calls (CSP `connect-src 'none'`).
- **Inputs are untrusted text.** Typed fields, pasted JSON and uploaded files (max 500 KB, up to 50 items) are treated as data. Output is written with `textContent`, never `innerHTML`, so product names cannot inject markup or scripts.
- **Links** are accepted only if they parse as `http(s)://` URLs.
- **Storage:** last 20 packages in the browser's `localStorage` on this device only; erasable with "Clear saved".
- **No secrets exist.** No API keys, tokens, cookies, accounts or analytics.
- **Output is a draft.** The agent never publishes, posts, emails or charges. A human decides what goes live.

## 3. Enforcement
| Rule | How it is enforced |
|---|---|
| No scripts/markup injection | DOM built with `textContent`; CSP in `vercel.json` (`default-src 'none'`, no external hosts) |
| No data leaves the device | CSP `connect-src 'none'`, `form-action 'none'`; no fetch/XHR in code |
| Length limits | `CONFIG.limits` — titles 70, title tag 60, meta 155, X 280, etc.; cut at word boundaries; counters turn amber when over |
| Risky claims caught | `CONFIG.riskyPhrases` ("guaranteed", "#1", "risk-free", "passive income", …) produce a visible "Review before publishing" flag |
| Affiliate honesty | Affiliate checkbox appends `#ad` and the disclosure text in `CONFIG.affiliateDisclosure` |
| CSV safety | Cells starting with `= + - @` are prefixed so spreadsheets do not run them as formulas |
| Bounded inputs | max lengths on fields, `maxFeatures`, `maxSaved`, 500 KB file cap |
| Single place for settings | every adjustable value is in the `CONFIG` object at the top of the `<script>` in `index.html` |

## 4. Non-goals
- Not an AI/LLM writer: it uses deterministic templates and word heuristics (free, offline, predictable).
- Does not publish to any platform, schedule posts, or fetch product pages.
- Does not verify product claims, prices, trademarks, or legal compliance.
- Does not store customer data or handle payments.
- No multi-user accounts or server-side history.

## 5. Verification
1. Open `index.html` in a browser (works from `file://`).
2. Click **Load sample research**, pick a product, add 3 features, press **Generate content** → a package appears with titles, descriptions, bullets, SEO, social, and flags.
3. Click any **Copy** button → status line says "Copied: …".
4. Click **Download JSON / CSV / Markdown** → files download.
5. Enter a product name containing `<img src=x onerror=alert(1)>` → text is shown literally; no alert.
6. Reload → saved packages are still listed; **Clear saved** empties them.
7. Automated check run on 2026-12-08 (headless Chrome via Playwright): no console/page errors, copy + 3 exports work, XSS probe inert, no horizontal scroll at 375 px.
8. Compare against `sample-content-output.json` for the expected shape.

## 6. Next step
**Day 4 — Pricing Agent** (`ai-commerce-pricing-agent`): reads this module's content packages / research items, proposes price points and tiers from cost, margin and competitor inputs, and outputs `pricing-output.json` for the storefront.

---
Sponsored by CREIGNIFICENT LLC
