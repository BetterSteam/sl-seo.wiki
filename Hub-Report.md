# RustHub SEO Audit

**Site:** https://rusthub.com (Astro SSR on Cloudflare Workers, D1, three locales: en / es / ru)
**Date:** 2026-09-20
**Scope:** Full site, technical + international + on-page + content + performance. Findings come from the source in `worker/`, live crawls of rusthub.com (pages, sitemaps, headers), and local Lighthouse 12 mobile runs. No Search Console or analytics access was available, so index coverage and query data are not included.

---

## Executive Summary

**Overall health: good foundation, several high-impact gaps.** The technical basics are solid: every page has a self-referencing canonical, hreflang with x-default, a localized `<html lang>`, one H1, a sitemap index split by content type with hreflang alternates on every URL, correct 404 status codes, Brotli compression, a 1-hour edge cache, and 40–80 ms server response times. Staging is behind Cloudflare Access with `X-Robots-Tag: noindex`. Google already indexes the site (a `site:rusthub.com` search returns the home page, category pages and item pages).

The biggest problems are on the international side, in page weight, and in how the metadata is generated at scale.

**Top priority issues**

1. **Spanish inventory scanner page returns 404 but every page's hreflang and footer link point to it.** Broken hreflang targets invalidate the whole hreflang cluster for that URL. The `src/pages/sp/inventory-scanner/` folder is a leftover from the `/sp` → `/es` rename and is unreachable (the middleware 301s `/sp/*`).
2. **Item, monument, building and skin pages in es/ru are only half translated.** Names are localized, but the meta description, on-page description and all skin page titles/descriptions are English. Google uses visible content to decide language, so es/ru pages risk being treated as near-duplicates of the English ones. 57 Spanish and 34 Russian UI keys are still English.
3. **Mobile Largest Contentful Paint is 8–10.5 s (target < 2.5 s).** The home page's LCP element is a decorative 875 KB PNG background; a 450 KB Spanish flag SVG (117 KB compressed) loads on every page; static assets are served with `max-age=0, must-revalidate`.
4. **The /skins page is a 5.3 MB HTML document with 6,325 links and 13,887 DOM nodes** because every skin (6,221) is serialized as React island props. /recycler is 1.8 MB for the same reason. Google truncates HTML at roughly 2 MB for indexing, and 6k links on one page dilutes internal PageRank flow.
5. **All 59 monument pages have no meta description**, and most item/building descriptions are 300–600 characters (truncated in SERPs). Open Graph tags use `name=` instead of `property=`, so social previews do not work.

**Quick wins** (each under an hour): fix the OG attribute, make `og:image` absolute, add `/inventory-scanner` to the sitemap, move `<meta charset>` to the top of `<head>`, add a `www` DNS record with a redirect, convert the three home PNGs to WebP/AVIF, and shrink the Spanish flag SVG.

---

## Technical SEO Findings

### T1. Broken hreflang target: `/es/inventory-scanner` returns 404

- **Impact:** High
- **Evidence:** `curl https://rusthub.com/es/inventory-scanner` → 404. Every page's `<link rel="alternate" hreflang="es">` for the scanner and the footer link in `Layout.astro` point there. `src/pages/` has `inventory-scanner/`, `ru/inventory-scanner/` and `sp/inventory-scanner/` but no `es/inventory-scanner/`. The middleware 301s all `/sp/*` to `/es/*`, so the `sp` page can never be served.
- **Fix:** Rename `worker/src/pages/sp/` to `worker/src/pages/es/`. Consider a build-time test that every route under `pages/` exists under `pages/es/` and `pages/ru/`.
- **Priority:** 1

### T2. `/inventory-scanner` is missing from the sitemap

- **Impact:** Medium
- **Evidence:** `staticPages` in `worker/src/common/sitemap.ts` lists six paths; the scanner is absent. `scripts/static-page-lastmod.mjs` has no entry for it either. It is also not linked from the home page or category navigation, only the footer.
- **Fix:** Add `/inventory-scanner` to both lists (after T1 so the es URL resolves). Add a link from the home page and the recycler page.
- **Priority:** 2

### T3. Open Graph tags use `name=` instead of `property=`; `og:image` is relative

- **Impact:** Medium (social sharing, Discord/Twitter/Slack previews; indirect SEO via link acquisition)
- **Evidence:** Live HTML: `<meta name="og:title" ...>`, `<meta name="og:image" content="/Logo.png">`. `Layout.astro` passes OG tags through `extend.meta` rather than astro-seo's `openGraph` prop. Facebook/Discord scrapers only read `property="og:*"` and require absolute image URLs. `og:url` also includes the query string (`?tab=skins`) while the canonical strips it. `/Logo.png` is a 2.7 KB icon, far below the 1200×630 recommendation.
- **Fix:** Use `openGraph={{ basic: { title, type: "website", image: absoluteUrl, url: canonicalUrl }, optional: { description, siteName: "RustHub", locale } }}`. Add a real 1200×630 share image (per item/skin, the item icon on a branded background would work) and switch Twitter card to `summary_large_image`.
- **Priority:** 2

### T4. `www.rusthub.com` does not resolve

- **Impact:** Medium
- **Evidence:** `dig www.rusthub.com` returns no record; `curl https://www.rusthub.com/` fails to connect. Anyone typing or linking the www form gets a connection error, and any backlinks to www are lost.
- **Fix:** Add a proxied DNS record for `www` in Cloudflare and a Bulk Redirect / Redirect Rule `www.rusthub.com/* → https://rusthub.com/$1` (301).
- **Priority:** 2

### T5. Trailing-slash and locale-root duplicates both return 200

- **Impact:** Low (canonical mitigates)
- **Evidence:** `/items/weapons` and `/items/weapons/` both 200 with identical content; `/es` and `/es/` both 200. The sitemap uses `/es/` for the locale home but no trailing slash elsewhere. Astro's `trailingSlash` is unset (defaults to `ignore` in SSR).
- **Fix:** Set `trailingSlash: "never"` in `astro.config.mjs` and add a 301 in the middleware for paths ending in `/` (except `/`). Normalize `/es/` → `/es` (or the reverse) consistently in the sitemap, hreflang and canonical.
- **Priority:** 4

### T6. `<meta charset>` is not in the first 1024 bytes and Content-Type has no charset

- **Impact:** Low
- **Evidence:** Lighthouse `charset` audit fails on every page. `Layout.astro` emits the JSON-LD block and the Google Analytics snippet before `<meta charset="UTF-8">`. Response header is `content-type: text/html` with no `; charset=utf-8`.
- **Fix:** Make `<meta charset>` and `<meta viewport>` the first children of `<head>`. Set `Content-Type: text/html; charset=utf-8` in the middleware.
- **Priority:** 3

### T7. Static assets cached with `max-age=0, must-revalidate`; no HSTS

- **Impact:** Medium (performance, repeat visits)
- **Evidence:** `/_astro/Spanish.DXLUPbtx.svg`, `/BG.png`, fonts: `cache-control: public, max-age=0, must-revalidate`. Hashed `/_astro/*` files are immutable by construction. No `Strict-Transport-Security` header on any response. No `public/_headers` file exists. Lighthouse flags 16–49 resources per page for short cache TTL.
- **Fix:** Add `worker/public/_headers`:
  ```
  /_astro/*
    Cache-Control: public, max-age=31536000, immutable
  /fonts/*
    Cache-Control: public, max-age=31536000, immutable
  /*
    Strict-Transport-Security: max-age=31536000; includeSubDomains
  ```
  Or enable HSTS in the Cloudflare dashboard (SSL/TLS → Edge Certificates).
- **Priority:** 3

### T8. Favicon declared as SVG but is a PNG

- **Impact:** Low (Google now shows favicons in mobile results)
- **Evidence:** `<link rel="icon" type="image/svg+xml" href="/Logo.png">`. `public/Logo.svg` exists but is unused.
- **Fix:** `<link rel="icon" href="/Logo.svg" type="image/svg+xml">` plus a 48×48 PNG fallback and `apple-touch-icon`.
- **Priority:** 4

### T9. Sitemap `<lastmod>` values are not meaningful

- **Impact:** Low–Medium (Google ignores lastmod once it detects it is unreliable, which slows re-crawl of genuinely changed pages)
- **Evidence:** All 2,970 item URLs share the identical timestamp `2026-09-08T13:20:23Z`. 16,035 of 18,663 skin URLs carry today's date because the hourly price sync updates `updated_at`. The `updated_at` trigger in `d1/0067_updated-at.sql` fires on price/market columns.
- **Fix:** Exclude price fields from the trigger (or keep a separate `content_updated_at`). Bulk data imports should preserve the previous `updated_at` when the content hash is unchanged.
- **Priority:** 3

### T10. Sitemap size and structure

- **Impact:** Low
- **Evidence:** 22,830 URLs across 7 sitemaps. `sitemap-skins.xml` is 10.07 MB uncompressed (462 KB with gzip), under the 50 MB / 50k URL limits but the largest single file. Item URLs are ASCII slugs; Cyrillic skin slugs are percent-encoded correctly.
- **Fix:** Nothing urgent. If skins grow past ~30k URLs, shard the skins sitemap by first letter or by item type.
- **Priority:** 5

### T11. `workers_dev: true` / `preview_urls: true`

- **Impact:** Low (potential duplicate host)
- **Evidence:** Top-level `wrangler.jsonc` enables the `*.workers.dev` subdomain and preview URLs, which named environments inherit. The account subdomain could not be confirmed from outside. Canonical tags point to rusthub.com so the risk is contained.
- **Fix:** Set `workers_dev: false` and `preview_urls: false` under `env.production`, or add a middleware check that 301s any host other than `rusthub.com`/`staging.rusthub.com`.
- **Priority:** 4

### Things that are correct (no action)

- `robots.txt` allows everything except `/_actions/` and references the sitemap.
- 404 routes (`/item/unknown`, `/items/unknown`, `/skins/unknown`, `/en/`) return real 404 status codes with a proper page, not soft 404s.
- Old `/sp/*` URLs 301 to `/es/*` with the query string preserved.
- Staging redirects to Cloudflare Access and sends `X-Robots-Tag: noindex, nofollow`.
- HTTP → HTTPS 301 works.
- HTML is served with Brotli, cached at the edge for 1 h (`cf-cache-status: HIT`, `age`), TTFB 40–80 ms.
- BreadcrumbList JSON-LD is generated from the same trail as the visible breadcrumb.
- `<meta name="robots" content="index, follow">` and self-canonical on every page; canonical strips `?tab=`.

---

## International SEO Findings

### I1. Item/building/environment/monument descriptions are English in es/ru

- **Impact:** High
- **Evidence:** `/es/item/12-gauge-buckshot` and `/ru/item/12-gauge-buckshot` have localized `<title>`/H1 but the English meta description and body description. Word counts differ by <3% between locales; the difference is only the UI chrome. The D1 schema has a single `description TEXT NOT NULL` column per item; there is no translation table for descriptions.
- **Fix:** Add localized descriptions (a `item_translation` table or `description_es`/`description_ru` columns, populated via Tolgee or machine translation with review). Until then, consider not emitting hreflang for locale pages whose main content is untranslated, and keep them out of the sitemap, so they do not drag down site-wide quality signals. The skill guidance is explicit: do not create locale pages you cannot make genuinely helpful.
- **Priority:** 1

### I2. Skin pages are fully English in every locale

- **Impact:** High (6,221 skins × 2 locales = 12,442 near-duplicate URLs in the index)
- **Evidence:** `src/pages/es/skins/[name].astro` and `ru/skins/[name].astro` hard-code `title={`${skin.market_hash_name} - Rusthub`}` and `description="Best buys, prices, history and more for the Rust Skin ..."`. The market hash name is Steam's English name.
- **Fix:** Localize the title/description template through `t()` and localize the visible labels on `skin.astro`. If the page body cannot be meaningfully localized (prices are the same everywhere), remove es/ru skin URLs from hreflang and the sitemap and canonicalize them to English, which cuts ~12k thin URLs.
- **Priority:** 1

### I3. Inventory scanner and other UI strings not translated

- **Impact:** Medium
- **Evidence:** `page.inventoryScannerTitle` / `page.inventoryScannerDesc` are identical English strings in en/es/ru. 57 es keys and 34 ru keys are byte-identical to English; 12 keys are missing in each. `cat.metal`, `cat.normal`, `cat.skins`, `cat.inventoryScanner` are among them.
- **Fix:** Complete the Tolgee translations; add a CI check that flags keys equal to English.
- **Priority:** 2

### I4. Breadcrumb category link is not locale-prefixed

- **Impact:** Medium (internal links from es/ru item pages point to the English category page; BreadcrumbList schema on es/ru pages references English URLs)
- **Evidence:** `src/item/item.astro` passes `{ label: category.group, href: categoryLink }` without `translatePath()`. On `/es/item/...` the breadcrumb links to `/items/ammo` instead of `/es/items/ammo`. The category label is also the raw English group slug.
- **Fix:** `href: translatePath(categoryLink)` and `label: t(groupLabelKey)`.
- **Priority:** 2

### I5. Correct international setup (no action)

- Subdirectory locale strategy, default locale unprefixed, `x-default` → English.
- Self-referencing hreflang plus reciprocal entries on every page; identical set in sitemap `<xhtml:link>`.
- Per-locale self-canonical (no cross-locale canonicals).
- `<html lang>` matches the locale; `WebSite.inLanguage` is localized.
- No IP or Accept-Language redirects.

---

## On-Page SEO Findings

### O1. Monument pages have no meta description

- **Impact:** High for that section (59 pages × 3 locales)
- **Evidence:** 12 of 12 sampled `/monument/*` pages: `desc: MISSING`. `Layout.astro` passes `item.description` through; astro-seo omits the tag when it is empty. One sampled environment page (`/environment/locked-crate`) is also missing one.
- **Fix:** Generate a fallback description template per content type, e.g. "Airfield monument in Rust: loot crates, puzzle tier, recyclers, NPCs and spawn locations." Better: write real monument descriptions, which are also the thinnest pages (185–380 words, mostly table labels).
- **Priority:** 2

### O2. Meta descriptions too long on items/buildings

- **Impact:** Medium
- **Evidence:** Sampled lengths: 351, 535, 358, 365, 388, 332, 305, 373, 445, 392, 357, 406, 605 characters. Google truncates at ~155–160. The full DB description is reused verbatim as the meta tag.
- **Fix:** Truncate to the first sentence(s) up to ~155 chars at a word boundary in `Layout.astro`, or store a dedicated `meta_description`.
- **Priority:** 3

### O3. Titles are short and do not carry the target keyword

- **Impact:** Medium
- **Evidence:** Item titles are `"{name} - Rusthub"` (16–43 chars). Skin titles `"{name} - Rusthub"`. Neither says "Rust" unless the item name does. Searchers type "rust ak47 crafting", "rust pump shotgun recycle", "{skin} price". Category titles ("All Weapons in Rust", 19 chars) are fine but waste 40 chars of SERP space.
- **Fix:** Templates such as `"{name} | Rust Item Stats, Crafting & Recycle Yields - RustHub"`, `"{skin} Skin Price & Market History | RustHub"`, `"{monument} Monument Guide: Loot, Puzzles & Recyclers | RustHub"`. Keep under 60 chars where possible. Consistent brand casing (currently "Rusthub" in titles, "RustHub" in schema).
- **Priority:** 3

### O4. Skin page descriptions are a 70-char generic template

- **Impact:** Medium (6k pages with near-identical snippets)
- **Evidence:** "Best buys, prices, history and more for the Rust Skin {name}" (67–81 chars).
- **Fix:** Include real data: cheapest price, marketplace count, base item, collection, release date. e.g. "{name} Rust skin for the {item}: from ${min} on {market}, {n} marketplaces compared, price history since {year}."
- **Priority:** 3

### O5. No H2 headings on item, building, monument or environment pages

- **Impact:** Medium
- **Evidence:** Every sampled item-type page: `h2: 0`. Section titles inside `src/item/components/*.astro` are `<span class="headline...">`. The tab labels are the only structure. Only category pages and legal pages use H2.
- **Fix:** Render each table section title as an `<h2>` (Crafting, Recycling, Where to find, Damage, Skins...). Keep the existing classes.
- **Priority:** 3

### O6. Uncrawlable anchors

- **Impact:** Low–Medium
- **Evidence:** Lighthouse `crawlable-anchors` fails on every page. Sources: `Accordian.astro` renders sub-category filters as `<a href="#">` (`groups: o.slug: "#"` in `Categories.astro`), and `TextIconCell.tsx` renders `<a>` with `href={slug ?? undefined}`.
- **Fix:** Render filters as `<button>`; render the table cell as `<span>` when there is no slug.
- **Priority:** 4

### O7. Images: alt text, sizing, lazy loading

- **Impact:** Medium (CLS, LCP, image search)
- **Evidence:** Home: 40 images, 15 unsized, 15 lazy. Item page: 156 images, 0 lazy, 1 with width/height. Lighthouse `unsized-images` and `offscreen-images` fail. `Layout.astro`'s language flag, `Dropdown.tsx` and `TextIconCell.tsx` have images without `alt`. Item images use `alt="{name} Rust Item"`, which is fine; workbench icons trigger `image-redundant-alt`.
- **Fix:** Add `width`/`height` to every `<img>` (icons are fixed 32/64/256 px), `loading="lazy"` on anything below the fold (tables, related items), and `alt=""` for decorative images.
- **Priority:** 3

### O8. Viewport meta lacks `initial-scale`

- **Impact:** Low
- **Evidence:** `<meta name="viewport" content="width=device-width">`.
- **Fix:** `content="width=device-width, initial-scale=1"`.
- **Priority:** 5

### O9. Links with `target="_blank"` and marketplace links

- **Impact:** Low
- **Evidence:** Two Steam Workshop links in `skin.astro` open in a new tab without `rel="noopener"`. Marketplace price cards link to Skinport, DMarket, Tradeit, CS.Deals etc. with no `rel` attribute. If any of these are affiliate links, Google requires `rel="sponsored"`.
- **Fix:** Add `rel="noopener"` to `_blank` links; `rel="sponsored noopener"` on affiliate links.
- **Priority:** 4

---

## Content Findings

### C1. /skins listing: 6,221 skins in one 5.3 MB page

- **Impact:** High (indexing, crawl efficiency, internal link equity, mobile performance)
- **Evidence:** `src/skins/skins.astro` calls `getAllSkins()` and passes the whole array to `<SkinsSearch client:load>`; 4.6 MB of the 5.26 MB HTML is the serialized `props` attribute. 6,325 `<a>` tags, 13,887 DOM nodes, 17,453 visible words. Googlebot stops processing HTML at ~2 MB, so part of the page never reaches the index. Same pattern on `/recycler` (1.76 MB, 1.6 MB props) and `/inventory-scanner` (555 KB).
- **Fix:** Server-render a paginated or category-segmented list (`/skins/page/2`, or `/skins/{item-type}` hub pages, each with its own title/H1), and have the React island fetch results from an action instead of receiving the full catalogue as props. The skins hub pages by base item ("AK-47 skins", "Garage Door skins") are also strong keyword targets you do not currently have.
- **Priority:** 1

### C2. Thin monument and environment pages

- **Impact:** Medium
- **Evidence:** Monuments: 185–380 words, almost all from table headers; no description. Several environment and clothing item pages are ~170–260 words.
- **Fix:** Add short editorial descriptions (2–4 sentences) for monuments and low-content items, and a "Related items" block to add internal links and topical context.
- **Priority:** 3

### C3. Home page is light on text and does not link to key tools

- **Impact:** Medium
- **Evidence:** 308 visible words; H1 "RUST Skins & Items Wiki". No link to `/inventory-scanner` or `/how-pricing-works` outside the footer. The LCP element is a decorative background image.
- **Fix:** Add a short intro paragraph with the core keywords (Rust item database, crafting recipes, recycle yields, skin prices), and feature cards for the Recycler Calculator and Inventory Scanner.
- **Priority:** 3

### C4. Category sub-groups have no landing pages

- **Impact:** Medium (missed keyword coverage)
- **Evidence:** Sub-groups such as `attachments`, `automatic`, `shotgun`, `head-protection`, `tea`, `wooden`/`stone`/`metal`/`armored` are client-side filters (`href="#"`), so "rust shotgun list", "rust armored building costs", "rust teas" have no dedicated URL.
- **Fix:** Give sub-groups real routes (`/items/weapons/shotgun`) with their own H1, description and sitemap entry. The `CategoryList` structure already has the data.
- **Priority:** 3

### C5. E-E-A-T and trust signals

- **Impact:** Low–Medium
- **Evidence:** Privacy policy, terms and "How pricing works" pages exist (good). No About or Contact page, no author or "last updated" signal on content pages, social links are empty, Organization `sameAs` is a placeholder.
- **Fix:** Add `/about` (who runs RustHub, data sources, update cadence) and a contact method; show "Prices updated {time}" on skin pages; fix `sameAs` (T4).
- **Priority:** 4

---

## Performance / Core Web Vitals (Lighthouse 12, mobile, simulated throttling)

| Page | Perf | LCP | FCP | TBT | CLS | Transfer | DOM nodes |
| :-- | --: | --: | --: | --: | --: | --: | --: |
| `/` | 72 | 10.5 s | 2.4 s | 10 ms | 0.003 | 2.5 MB | 1,009 |
| `/item/12-gauge-buckshot` | 67 | 8.0 s | 3.7 s | 0 ms | 0 | 731 KB | 3,021 |
| `/skins` | 64 | 8.3 s | 4.3 s | 140 ms | 0 | 1.75 MB | 13,887 |

Field (CrUX) data was not available (PageSpeed Insights API quota was exhausted); these are lab numbers. TTFB is excellent (40–80 ms) so the whole problem is payload.

### P1. Home page images

- **Evidence:** `/BG.png` 875 KB (LCP element, decorative, `alt=""`), `/CharRight.png` 445 KB, `/CharLeft.png` 316 KB. Lighthouse: modern-image-formats saves 1,560 KB; responsive images 531 KB. Skin thumbnails come from `files.facepunch.com` at full size.
- **Fix:** Convert to AVIF/WebP with `srcset`; `fetchpriority="high"` + `<link rel="preload">` on the hero image, or make it a CSS background so the LCP becomes the H1 text. Request smaller Facepunch icons or proxy through Cloudflare Images.
- **Priority:** 2

### P2. Spanish flag SVG is 450 KB (117 KB compressed) and loads on every page

- **Evidence:** `src/assets/icons/Spanish.svg` is 450,852 bytes; the other flags are a few KB. It is the second-largest asset on every page after gtag.
- **Fix:** Replace with a simplified flag (the coat of arms is what inflates it) or a 24×24 PNG/WebP. Under 2 KB is realistic.
- **Priority:** 2

### P3. Inline SVG and class bloat in item pages

- **Evidence:** Item page HTML 120–940 KB uncompressed: 78 inline `<svg>` (84 KB), 141 KB of `class` attributes, 5 islands with 17 KB props. Compression brings it to ~41 KB so it is acceptable, but the DOM (3k nodes) and the 156 images are the cost.
- **Fix:** Use an SVG sprite (`<use href="#icon">`) for repeated icons; lazy-load table images.
- **Priority:** 4

### P4. Third-party scripts

- **Evidence:** Google Analytics gtag is 172 KB, loaded from `<head>` on every page; Cloudflare Insights beacon 10 KB.
- **Fix:** Defer gtag until after load or `requestIdleCallback`; consider Cloudflare Web Analytics only (already present) if GA is not essential.
- **Priority:** 4

### P5. Accessibility items that overlap with SEO

- **Evidence:** `color-contrast` fails on the orange tag text and 10 px captions on every page; `image-redundant-alt` on workbench icons.
- **Fix:** Bump the orange/grey contrast; use `alt=""` for icons whose label is already visible text.
- **Priority:** 4

---

## Prioritized Action Plan

### 1. Critical fixes (blocking indexation or wasting crawl budget)

1. Rename `src/pages/sp/` → `src/pages/es/` so `/es/inventory-scanner` resolves (T1).
2. Decide the locale strategy for untranslated content (I1, I2): either translate descriptions and skin metadata, or drop es/ru skin pages (and untranslated item locales) from hreflang and the sitemap and canonicalize them to English.
3. Paginate or segment `/skins` and stop passing the full catalogue as island props; same for `/recycler` (C1).

### 2. High-impact improvements

4. Home page image pipeline: AVIF/WebP, `srcset`, hero preload, shrink `Spanish.svg` (P1, P2).
5. `_headers` file with immutable caching for `/_astro/*` and fonts, plus HSTS (T8).
6. Meta description fallback for monuments/environments and 155-char truncation for items (O1, O2).
7. Title templates with target keywords for items, skins, monuments (O3, O4).
8. Localized breadcrumb links and labels (I4); finish Tolgee translations (I3).

### 3. Quick wins

9. OG tags via `openGraph` prop, absolute `og:image`, real share image, `summary_large_image` (T3).
10. Replace `sameAs` placeholder and link the footer Twitter icon (T4).
11. `www` DNS record + 301 (T5).
12. `<meta charset>` first in `<head>`, `charset=utf-8` in Content-Type (T7).
13. Add `/inventory-scanner` to the sitemap and home page (T2).
14. Fix favicon type (T9), viewport `initial-scale=1` (O8), `rel="noopener"`/`sponsored` on external links (O9).

### 4. Long-term

15. H2 headings for item page sections (O5); width/height + lazy loading on all images (O7).
16. Real sub-category landing pages instead of `#` filters (C4); skin hub pages per base item (C1).
17. Editorial content for monuments and thin items; About/Contact page; "last updated" signals (C2, C3, C5).
18. Make `<lastmod>` reflect content changes, not price syncs (T10); `trailingSlash: "never"` + redirects (T6).
19. Verify the site in Google Search Console and Bing Webmaster Tools, submit `sitemap.xml`, and review the Page Indexing and Core Web Vitals reports to validate the above with field data.

---

## Appendix: crawl inventory

| Sitemap | URLs (all locales) | Per locale |
| :-- | --: | --: |
| pages | 18 | 6 |
| categories | 156 | 52 |
| items | 2,970 | 990 |
| buildings | 300 | 100 |
| monuments | 177 | 59 |
| environments | 546 | 182 |
| skins | 18,663 | 6,221 |
| **Total** | **22,830** | **7,610** |

Indexation spot check: a web search for `site:rusthub.com` returned the home page, `/monuments/all` and several `/environment/*` pages, confirming Google is crawling and indexing the site. Sources: [rusthub.com](https://rusthub.com/), [All Rust Monuments](https://rusthub.com/monuments/all), [Hot Air Balloon](https://rusthub.com/environment/hotairballoon), [Safezone Recycler](https://rusthub.com/environment/recycler-safezone).

Tools used: source review of `worker/`, `curl` against production, local Lighthouse 12 (mobile, simulated throttling), sitemap download and analysis. Schema was read from server-rendered HTML (RustHub renders JSON-LD server-side, so no JS-injected schema is missed).
