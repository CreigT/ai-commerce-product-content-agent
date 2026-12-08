# DATA CARD — Product Content Agent (Day 3)

**Sponsored by CREIGNIFICENT LLC** · License: MIT · Version 1.0.0 · 2026-12-08

## Inputs
| Field | Type | Notes |
|---|---|---|
| name | string (≤120) | required |
| niche, audience, benefit, format | string | optional; defaults in `CONFIG.defaults` |
| price | string | e.g. `$19`; parsed to a number for JSON-LD |
| tone | `friendly` / `professional` / `bold` | from `CONFIG.tones` |
| link | URL | `http(s)` only |
| features | list (≤8) | one per line |
| keywords | list | comma separated |
| affiliate | boolean | adds `#ad` + disclosure |

Day 2 `research-output.json` items: `{name, description, price, score, source}`. The niche and focus keyword are parsed from `description`.

## Outputs (`sample-content-output.json`)
`id, generatedAt, module, sponsor, status, product{…}, titles[5], description{short,long}, bullets[], seo{titleTag, metaDescription, slug, keywords[], hashtags[], jsonLd}, social{x, linkedin, facebook, instagram}, flags[]`

## Source
All text is produced by template filling and word-frequency heuristics defined in `CONFIG`. Sample data is synthetic (Day 2 demo output). No scraped, purchased or personal data.

## Privacy
No personal data is collected. Nothing is transmitted. Packages are kept only in the user's browser `localStorage` (key `aic-content-agent-v1`, max 20).

## Known limits / bias
Template language is generic English and can sound repetitive; it may mis-capitalize brand names; keyword extraction is frequency-based. Claims in output reflect only what the user typed. Always review before publishing.

## License
MIT (see `LICENSE`). Generated content belongs to the user.
