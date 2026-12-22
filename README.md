# Marketplace Main Image Rules — machine-readable JSON

An open, versioned snapshot of the main-image requirements for **Amazon, TikTok Shop, Shopee, Temu and AliExpress**, collected from each marketplace's own documentation.

These are the same numbers the free browser-local checker at **https://image.cookhug.ggff.net/** uses. No account, no upload, no tracking — just the rules, in JSON you can diff.

> Not affiliated with, endorsed by, or sponsored by Amazon, TikTok, Shopee, Temu or AliExpress. Marketplace rules change; every record carries a `source` URL and a `verified` date — re-check before relying on a value.

## Platform snapshot (rules version `2026.12.6`, verified 2026-12-22)

| Platform | Min edge | Ratio | Max file | Formats | Background | Source | Verified |
|---|---|---|---|---|---|---|---|
| Amazon | 1000 px | — | 10 MB | JPEG / PNG | RGB 255,255,255 | [`amazon`](https://sellercentral.amazon.com/gp/help/external/1881) | 2026-12-20 |
| TikTok Shop | 600 px | 1:1 | — | JPEG / PNG | Solid colour, white preferred | [`tiktok`](https://www.tiktokshopglobalselling.com/zh-cn/newsroom/detail/079ed796-9809-4598-94d8-039176730296) | 2026-12-20 |
| Shopee | 500 px | 1:1 | 2 MB | JPEG / PNG | Solid colour, white preferably | [`shopee`](https://deo.shopeemobile.com/shopee/seller/seller_cms/be030f113137316614579eda0aa354fe/SG%20Mall%20Guidelines%202020.pdf) | 2026-12-20 |
| Temu | 800 px | 1:1 | 3 MB | JPEG / PNG | Solid colour; pure white recommended | [`temu`](https://partner.temu.com/documentation?menu_code=38e79b35d2cb463d85619c1c786dd303&sub_menu_code=d7943785ff2e4185976170f07924256e) | 2026-12-22 |
| AliExpress | 800 px | 1:1 – 1:1.3 | 5 MB | JPEG / PNG | White or clean solid background recommended | [`aliexpress`](https://rule.aliexpress.com/rule-channels/36963666/289329595) | 2026-12-22 |

Where a marketplace does not publish a number, the field is `null` and the affected checks appear in `softChecks` — nothing is invented to fill a gap.

## Files

| File | What it is |
|---|---|
| `rules.json` | All five platforms in one JSON document, plus `version`, `verified`, `checks` |
| `platforms/<key>.json` | One platform per file (`amazon`, `tiktok`, `shopee`, `temu`, `aliexpress`) |
| `schema/platform-spec.schema.json` | JSON Schema (draft-07) describing each platform object |
| `CHANGELOG.md` | Version history |

## Quick start

```js
// Node 18+ / any modern browser
const rules = await (await fetch('./rules.json')).json();
const amazon = rules.platforms.amazon;

console.log(amazon.minEdge);      // 1000
console.log(amazon.productFill);  // 0.85
console.log(amazon.source);       // official help page
```

```python
import json, urllib.request
rules = json.load(urllib.request.urlopen("https://raw.githubusercontent.com/aiyancy777/marketplace-image-rules/main/rules.json"))
for key, spec in rules["platforms"].items():
    print(key, spec["minEdge"], spec["maxMB"], spec["source"])
```

## Fields

| Field | Meaning |
|---|---|
| `key` | Platform key (`amazon`, `tiktok`, `shopee`, `temu`, `aliexpress`) |
| `minEdge` / `maxEdge` | Minimum / maximum long edge in pixels (`null` = not published) |
| `recommended` | Size or ratio wording from the marketplace |
| `square` | `true` when the marketplace expects a 1:1 main image |
| `aspectMin` / `aspectMax` | Width ÷ height bounds when a ratio **range** is accepted (e.g. AliExpress 1:1 – 1:1.3) |
| `maxMB` | File-size cap in MB (`null` = not published) |
| `format` | Accepted MIME types |
| `background` / `backgroundMode` / `backgroundTolerance` | Background wording, mode (`pure-white` / `solid`) and RGB tolerance used when sampling corners |
| `productFill` / `fillMin` / `fillMax` | Documented product fill ratio and acceptable band (`null` = not published) |
| `softChecks` | Check ids the marketplace does **not** fix a threshold for. Reported as advisory, never as pass/fail |
| `source` / `verified` | Official documentation URL and the date it was last checked |
| `note` | Nuances (sub-categories, regional differences, exceptions) |
| `checks[]` | `id`, `title`, `requirement`, `reliability` (`reliable` / `estimate` / `review`) |

### Reading `reliability`

- `reliable` — measured exactly from the file (pixels, bytes, MIME type).
- `estimate` — derived estimate (e.g. product fill from a bounding box); never presented as an exact detection.
- `review` — cannot be detected by code (watermarks, extra props); always a manual confirmation item.

## Update policy

- `version` follows `YYYY.MM.N` and changes only when a published number changes; `verified` is the date the official page was re-read.
- Changes are append-only history in `CHANGELOG.md`; every platform file keeps its own `source` and `verified`.
- This repository is generated from the working rules of https://image.cookhug.ggff.net/ — the live site (`/rules`, `/llms.txt`) and this JSON stay in sync.

## License

MIT — see `LICENSE`. Marketplace names and rule text belong to their respective owners; this dataset records the numeric requirements with attribution links.
