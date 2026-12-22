# Changelog

Version numbers follow `YYYY.MM.N` and change only when a published requirement changes.
`verified` is the date the official documentation page was last re-read.

## 2026.12.6 — 2026-12-22

- First public snapshot: Amazon, TikTok Shop, Shopee, Temu and AliExpress main-image requirements, each with its official `source` URL and `verified` date.
- Temu: non-apparel 1:1 (≥ 800 × 800 px), apparel 3:4 (≥ 1340 × 1785 px), ≤ 3 MB. Background and product fill are not fixed by Temu's listing documentation → listed in `softChecks`, reported as advisory.
- AliExpress: ≥ 800 × 800 px, ratio 1:1 – 1:1.3 (`aspectMin` 0.75, `aspectMax` 1.02), ≤ 5 MB; background and product fill are advisory → `softChecks`.
- Amazon / TikTok Shop / Shopee: unchanged numeric requirements; `checks[]` trimmed to `id`, `title`, `requirement`, `reliability`.
