## Summary

Organic clicks have fallen about 38% in three months. The most likely fixable cause is that roughly 700 removed blog posts now 301-redirect to the homepage, which Google treats as soft 404s.

The second problem is that the money pages and reviews rank on page 2 and earn almost no clicks, despite very large impression counts.

Technical basics (HTTPS, canonicals, sitemaps, caching, affiliate link attributes) are mostly sound.

| # | Issue | Impact | Effort |
|---|---|---|---|
| 1 | ~700 pruned blog posts redirect to the homepage | High | Medium |
| 2 | Money pages and reviews rank on page 2 | High | High |
| 3 | Duplicate H1 on every review and 8 list pages | Medium | Low |
| 4 | Review schema leaks a shortcode and has a weak author | Medium | Low |
| 5 | Page weight: up to 1 MB of HTML, mostly inline SVG | Medium | Medium |

---

## Method and limits

**Sources used**

- The `seo-audit` skill framework (`.agents/skills/seo-audit/SKILL.md`)
- Search Console exports in `/seo`: Pages, Queries, Countries, Devices, Search appearance, Chart
- The theme code in this repository
- The live site: robots.txt, all four XML sitemaps, 8 pages inspected in depth, and a throttled crawl of 86 URLs (all 49 sitemap pages, the 30 highest-impression reviews, 7 author pages)
- HTTP status checks on 120 Search Console URLs that are missing from the sitemaps

**Limits**

- **No Core Web Vitals field data.** PageSpeed Insights' keyless quota was exhausted. Performance findings come from static HTML evidence only. Check the Core Web Vitals report in Search Console for real numbers.
- **Schema detection was reliable.** Yoast renders JSON-LD server-side, so curl could see it. No browser rendering was needed.
- **18 of the 120 status checks were rate-limited** by Cloudflare (HTTP 429), so the redirect finding rests on 102 confirmed responses.
- **No backlink data.** Authority and links were not assessed.
- The Search Console export is capped at 1,000 rows for pages and queries.

---

## The traffic picture

| Metric | Early period | Now |
|---|---|---|
| Clicks per day | ~215 (19 Jun – 10 Jul) | ~133 (1 – 18 Sep) |
| Average position | 13.6 (10 Jul) | 16.6 (11 Jul), not recovered |
| Impressions per day | ~25k (August) | ~15k (mid-September) |

The position drop happened overnight on 11 July.

**By device**

| Device | Clicks | Impressions | CTR | Position |
|---|---|---|---|---|
| Desktop | 11,050 | 1,391,902 | 0.79% | 15.08 |
| Mobile | 4,846 | 847,049 | 0.57% | 14.01 |
| Tablet | 32 | 43,949 | 0.07% | 16.58 |

**By section**

| Section | URLs | Impressions | Clicks | CTR |
|---|---|---|---|---|
| Blog | 811 | 666k | 6,973 | ~1.0% |
| `/review/` | 133 | 594k | 979 | 0.16% |
| Root-level list pages | 52 | 492k | 3,052 | 0.62% |
| Homepage | 1 | 666k | 4,945 | 0.74% |

The homepage sits at position 11.4.

**By topic (queries)**

| Topic | Clicks | Impressions |
|---|---|---|
| CS2 / CSGO | 2,689 | 382,522 |
| Rust | 2,240 | 110,786 |
| Other | 2,550 | 130,464 |

Rust earns almost as many clicks as CS2 from less than a third of the impressions.

**By country (top 8)**

| Country | Clicks | Impressions | CTR | Position |
|---|---|---|---|---|
| United States | 3,731 | 736,895 | 0.51% | 14.01 |
| Germany | 1,043 | 110,900 | 0.94% | 12.15 |
| Poland | 960 | 84,783 | 1.13% | 11.57 |
| United Kingdom | 896 | 147,548 | 0.61% | 12.35 |
| Sweden | 534 | 57,839 | 0.92% | 13.36 |
| Turkey | 420 | 60,115 | 0.70% | 17.94 |
| Canada | 419 | 47,151 | 0.89% | 13.64 |
| Lithuania | 395 | 18,076 | 2.19% | 9.21 |

About 77% of clicks come from outside the US.

---

## Top 5 priorities

### 1. Pruned blog posts redirect to the homepage

**Impact:** High | **Priority:** 1

**Evidence**

- Only 108 posts are live (WordPress REST API total and `post-sitemap.xml` agree).
- 711 other `/blog/` URLs appear in the Search Console export, with 447k impressions and 1,222 clicks between them. That is 18% of all impressions.
- Of 120 tested: 101 redirect with a 301 to `/`, 1 redirects to a relevant page (`/crypto-plinko/`), 1 returns 410, and 18 were rate-limited.

| Example URL | Clicks | Impressions | Now |
|---|---|---|---|
| `/blog/best-falcons-sticker-crafts/` | 22 | 686 | 301 to `/` |
| `/blog/best-cs2-hot-sauce-charm-patterns/` | 20 | 1,042 | 301 to `/` |
| `/blog/best-cs2-ak-47-aphrodite-pink-line-patterns/` | 18 | 2,375 | 301 to `/` |
| `/blog/cs2-molotov-vs-incendiary-grenade-what-is-the-difference/` | 17 | 3,639 | 301 to `/` |
| `/blog/how-to-rank-up-in-cs2-wingman-edition/` | 15 | 5,158 | 301 to `/` |

**Why it matters**

Google treats mass redirects to the homepage as soft 404s, so no link equity passes. The shrinking impression count is consistent with these URLs dropping out of the index. The timing link to the 11 July position drop is inferred, not proven.

**Where it comes from**

Not the theme. `catch_and_redirect_old_post_urls` in `functions.php:1867` only handles the old-slug to `/blog/` case. The homepage redirect comes from a plugin or a server rule.

**Fix**

- Restore the posts that had traffic. Several were earning 15–20 clicks each.
- Redirect others to a genuinely matching page.
- Return 410 for the rest. The theme already has `410.php`.

### 2. Money pages and reviews rank on page 2

**Impact:** High | **Priority:** 2

| Page | Impressions | Position | Clicks | CTR |
|---|---|---|---|---|
| `/cs2-case-opening-sites/` | 107,315 | 25.96 | 283 | 0.26% |
| `/cs2-roulette-sites/` | 91,769 | 13.40 | 139 | 0.15% |
| `/cs2-crash-sites/` | 24,440 | 9.67 | 8 | 0.03% |
| `/cs2-upgrader-sites/` | 23,756 | 13.06 | 127 | 0.53% |
| `/cs2-skin-marketplaces/` | 22,567 | 31.46 | 23 | 0.10% |
| `/cs2-case-battle-sites/` | 21,570 | 18.14 | 183 | 0.85% |
| `/cs2-coinflip-sites/` | 19,267 | 9.13 | 17 | 0.09% |
| `/crypto-casinos/` | 15,159 | 13.32 | 43 | 0.28% |

Reviews show the same pattern:

| Review | Impressions | Position | Clicks |
|---|---|---|---|
| `/review/rustmagic/` | 34,449 | 6.11 | 112 |
| `/review/csgogem/` | 33,886 | 14.97 | 24 |
| `/review/csgoempire/` | 31,947 | 14.99 | 25 |
| `/review/rustclash/` | 22,118 | 7.99 | 17 |
| `/review/csgofast/` | 12,779 | 15.19 | 0 |
| `/review/skinfans/` | 11,868 | 5.95 | 1 |

**Fix**

- Brand-name queries ("rustmagic", "csgoempire", "rustclash") are navigational. Their CTR will stay low whatever you do.
- Aim reviews at "[brand] promo code" and "is [brand] legit" queries instead.
- Deepen list page content and add internal links from blog posts to the page-2 money pages. Case opening, roulette and marketplaces are the largest.

### 3. Duplicate H1 on every review and 8 list pages

**Impact:** Medium | **Priority:** 3 (easy)

**Evidence**

- `aces/single-casino/style-3-without-sidebar.php` calls `render_casino_title()` twice, at lines 94 and 121: once in an `xl:hidden` wrapper for mobile, once in a `hidden xl:block` wrapper for desktop. Each call prints an `<h1>` (`new-theme-parts/casino-title.php:48`).
- 30 of 30 crawled reviews have two H1s. `/review/csgogem/` and `/review/csgonet/` have three.
- Eight list pages have the same problem: `/rust-trading-sites/`, `/rust-instant-cashout/`, `/rust-earning-sites/`, `/crypto-earning-sites/`, `/rust-markets/`, `/cs2-cashout-sites/`, `/cs-trading-sites/`, `/p2p-cs2-marketplaces/`.

**Fix**

Render the title once and reposition it with CSS, or pass a flag so the second copy prints a `<div>`.

### 4. Review schema is broken and weak

**Impact:** Medium | **Priority:** 3 (easy)
**File:** `functions/general/schema-markup.php`

**Evidence**

- The `description` leaks a raw shortcode. On `/review/csgoempire/` it reads: `Code » {{affiliate_tag text="LORDS" target="_blank" rel="nofollow" …}}`
- The `author` is Person "SkinLords" with the homepage as its URL.
- The block sits outside Yoast's `@graph` and is not linked to the page.
- Review snippets earned 2 clicks from 1,902 impressions in three months.

**Fix**

- Process or strip `{{…}}` tags in `casino_short_desc` before output.
- Use the real author name and their `/blog/author/…` URL.
- Link the Review to the WebPage with an `@id`.

### 5. Page weight and DOM size

**Impact:** Medium | **Priority:** 4

| Page | HTML size | Inline SVG | SVG count | DOM tags | Images |
|---|---|---|---|---|---|
| Homepage | 1,049 KB | 556 KB | 292 | ~4,000 | 420 |
| `/cs2-case-opening-sites/` | 918 KB | 488 KB | 257 | ~3,600 | 366 |
| `/review/stake/` | 1,051 KB | not measured | not measured | not measured | not measured |
| `/review/csgoempire/` | 637 KB | 357 KB | 166 | ~2,800 | 147 |
| `/rust-gambling-sites/` | 575 KB | 267 KB | 145 | ~2,400 | 224 |

**Evidence**

- One 14×14 icon is inlined 112 times on the homepage. That alone is 203 KB. A second icon repeated 33 times adds 91 KB.
- 327 of the homepage's 420 images have no `width`/`height`, which risks layout shift (CLS).
- The header logo has `loading="lazy"` at `header.php:168`. Above-the-fold images should not be lazy-loaded.

**Fix**

- Move repeated icons to an SVG sprite with `<use>`, or to `<img>` tags.
- Add dimensions to images.
- Remove `loading="lazy"` from the logo.

**Already good:** server response is ~100–180 ms from the Cloudflare cache, no scripts block rendering, and fonts are preloaded.

---

## Technical findings

| Issue | Impact | Evidence | Fix |
|---|---|---|---|
| Blog pagination canonicalises to page 1 | Low | `/blog/page/2/` has canonical `/blog/` and the same title and description. The blog is a Page template (`page-templates/blog.php`), so Yoast treats every page as `/blog/`. | Low risk with 108 posts in the sitemap. Self-referencing canonicals per page would be cleaner. |
| Utility pages in the sitemap | Medium | `/profile/` and `/lossback-settings/` are in `page-sitemap.xml`, indexable, with no H1 and no meta description. | Noindex and exclude them. Do the same for `/lossback/` if it requires login. |
| Two-hop redirect | Low | `http://www.skinlords.com` → `https://www.skinlords.com` → `https://skinlords.com` | Collapse to one hop. |
| No HSTS header | Low | Not present in homepage response headers. | One toggle in Cloudflare. |
| Heavy navigation | Low–Medium | Header and footer alone carry ~216 internal links on every page. | Trim, so the links that matter carry more weight. |
| Stale redirected URLs in the index | Low | `/Giveaway/` → `/`, `/review/knifex` → `/cs2-skin-marketplaces/`, `/review/csgostake` all still show impressions. | No action beyond the fix in priority 1. |

**Checked and fine**

- robots.txt: `/link/`, `/go/` and filter parameters disallowed, sitemap referenced
- All four sitemaps resolve, and every URL in them returns 200
- No noindexed or non-canonical URLs in the sitemaps
- Self-referencing canonicals on all 86 crawled URLs
- HTTPS redirect, trailing-slash redirect and 404 status all behave correctly
- `/blog/page/N/?filter=` URLs redirect and are blocked in robots.txt
- Viewport is set and the design is responsive
- Affiliate links carry `rel="sponsored nofollow"`

**International**

The site is English only with no hreflang, so that section of the skill does not apply. See [Keyword opportunities](#keyword-opportunities) for the localisation angle.

---

## On-page findings

**Titles**

| Issue | Pages |
|---|---|
| Over 60 characters (20 pages) | `/rust-trading-sites/` is 82, `/rust-markets/` and `/crypto-crash-game/` are 70, `/best-mystery-box-opening-sites/` is 69. Yoast appending " - SkinLords" causes most of these. |
| Stale year | CSGOGem, HotPizzaGG and ClashGG review titles still say "2025". |
| Generic | `/blog/` is "Our Blog - SkinLords", on a page with 14k impressions. |
| Inconsistent format | Reviews mix "in 2026 -", "in 2026 \|", "(2026) -" and "2026 -". |
| Title and `og:title` differ | Homepage and `/cs2-case-opening-sites/`. Minor. |

No duplicate titles or descriptions across the 86 crawled URLs.

**Meta descriptions**

Missing on: `/terms-of-use/`, `/privacy-policy/`, `/markets/`, `/contact-us/`, `/authors/`, `/lossback/`, `/profile/`, `/lossback-settings/`.

**Thin pages**

`/markets/` has about 50 words of real content once the ~630 words of header and footer are removed.

**Schema**

| Page type | Present | Missing |
|---|---|---|
| Homepage and list pages | WebPage, BreadcrumbList, WebSite, Organization | `ItemList` for the ranked sites, `FAQPage` |
| Reviews | Above, plus Review (see priority 4) | Correct author, `@id` link |
| Blog posts | Article, Person, BreadcrumbList | Nothing significant |
| `/blog/page/2/` | WebPage | BreadcrumbList |

FAQ content exists on the homepage and `sl_faq_schema()` exists in the theme, but no `FAQPage` output appeared. Check that it is wired up.

**Images**

The 12 images without alt text that appear on every page are decorative login-modal assets with `alt=""`, which is correct. Content images on the sampled post all had alt text. Most images are lazy-loaded.

---

## Content and E-E-A-T findings

Gambling is a "your money or your life" topic for Google, so trust signals carry more weight here than on most sites.

| Issue | Evidence | Fix |
|---|---|---|
| No visible byline or date on blog posts | The sampled post has no author link, no `<time>` element and no "updated" text in the body. Author bios exist in the schema only. The author box is off via the `mercury_author_info_block` setting (`theme-parts/single/style-1.php:57`, `style-3.php:63`). | Turn it on and link to the author pages. |
| No author or "tested by" on reviews | No author links or reviewer text found on `/review/csgoempire/`. | Add a reviewer line linked to an author page. |
| Short post bodies | The top post has ~300 words. | This works for pattern guides, which are the best performers. It would not work for informational guides. |

**What performs best**

Pattern guides and loot-table posts rank at positions 4–10 with 3–13% CTR:

| Post | Clicks | CTR | Position |
|---|---|---|---|
| `best-cs2-mac-10-snow-splash-white-patterns` | 397 | 5.45% | 5.25 |
| `best-cs2-galil-ar-sky-mandala-patterns` | 384 | 5.43% | 5.65 |
| `best-cs2-knives-for-the-driver-gloves-garden` | 230 | 7.17% | 6.79 |
| `rust-low-quality-bag-odds-loot-pool-review` | 226 | 12.94% | 7.52 |
| `best-items-in-the-rust-weapon-barrel` | 213 | 6.13% | 9.73 |

Write more of these.

---

## Keyword opportunities

**Striking distance (positions 4–15, high impressions)**

| Query | Impressions | Position | Clicks |
|---|---|---|---|
| csgo gambling | 14,844 | 10.85 | 110 |
| csgo betting | 12,585 | 14.03 | 2 |
| cs2 gambling | 11,389 | 10.75 | 369 |
| csgo gambling sites | 11,204 | 9.74 | 233 |
| csgo betting sites | 9,829 | 9.36 | 16 |
| cs2 gambling sites | 8,045 | 10.37 | 132 |
| csgo roulette | 7,485 | 11.49 | 5 |
| rust case battle | 6,961 | 8.62 | 4 |
| cs2 roulette | 6,742 | 8.65 | 15 |
| cs2 jackpot | 5,454 | 5.27 | 12 |
| csgo jackpot site | 4,613 | 5.47 | 2 |
| cs2 jackpot site | 4,513 | 4.77 | 1 |

"Betting" terms get almost no clicks. The pages are written around "gambling", so betting intent is not being served.

**Strong already**

| Query | Clicks | CTR | Position |
|---|---|---|---|
| rust gambling sites | 461 | 9.47% | 5.35 |
| csgo sites | 218 | 9.71% | 9.81 |
| rust gamble | 78 | 8.67% | 9.32 |

**Brand**

"skinlords" and "skinlord" earn 648 clicks at 61–66% CTR. Brand demand is small but healthy.

**Noise to ignore**

"stake casino skinlords" shows 23,024 impressions at position 1.07 with 1.29% CTR. That pattern is almost certainly automated. Exclude it when judging CTR for `/review/stake/`.

**Localisation**

| Country | CTR | Position |
|---|---|---|
| Lithuania | 2.19% | 9.21 |
| Romania | 1.90% | 10.91 |
| Czechia | 1.51% | 11.38 |
| Poland | 1.13% | 11.57 |
| Germany | 0.94% | 12.15 |
| United States | 0.51% | 14.01 |

European markets convert impressions to clicks at two to four times the US rate. Treat Polish and German versions as a later test, not a fault to fix.

---

## Action plan

### 1. Critical

- [ ] Go through the 711 removed blog URLs and restore, redirect or 410 each one, ranked by clicks
- [ ] Find and remove the plugin or server rule that redirects missing posts to the homepage

### 2. Quick wins

- [ ] Fix the double H1 (`aces/single-casino/style-3-without-sidebar.php`, plus the 8 list pages)
- [ ] Fix the shortcode leak and the author in the Review schema (`functions/general/schema-markup.php`)
- [ ] Remove `loading="lazy"` from the header logo (`header.php:168`)
- [ ] Noindex `/profile/` and `/lossback-settings/` and remove them from the sitemap
- [ ] Update the three "2025" review titles
- [ ] Trim the titles over 60 characters and standardise the review title format
- [ ] Rewrite the `/blog/` title
- [ ] Add meta descriptions to the 6 public pages that lack them
- [ ] Enable bylines and dates on posts, and add a reviewer line to reviews
- [ ] Turn on HSTS and collapse the www redirect to one hop

### 3. High impact

- [ ] Move inline SVG icons to a sprite
- [ ] Add `width` and `height` to images
- [ ] Add `ItemList` schema to list pages and confirm `FAQPage` schema outputs
- [ ] Deepen content on the page-2 money pages, starting with case opening, roulette and marketplaces
- [ ] Add internal links from blog posts to those money pages
- [ ] Serve "betting" intent, either on the existing pages or a dedicated one
- [ ] Reposition reviews around "promo code" and "is it legit" queries

### 4. Long term

- [ ] Publish more pattern guides and loot-table posts
- [ ] Test localisation for Poland and Germany
- [ ] Earn links for the hub pages
- [ ] Trim header and footer navigation
- [ ] Expand or remove `/markets/`

---

## What is working

- Fast server response from the Cloudflare edge cache
- Clean robots.txt and sitemaps, with no noindexed or redirecting URLs listed
- Correct self-referencing canonicals
- Affiliate links correctly marked `sponsored nofollow`
- No render-blocking scripts, and fonts are preloaded
- Unique titles and descriptions across all crawled pages
- Yoast schema graph is present and valid on every template
- Rust content punches well above its impression share
- Pattern guides and loot-table posts rank and convert well