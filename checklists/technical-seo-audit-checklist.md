# Technical SEO Audit Checklist

Work through each section in order. Mark each item Pass / Fail / Not applicable, and log every failure in `templates/issue-log.csv` with its priority.

**Priority key:** P0 = blocking (fix first) · P1 = high · P2 = medium · P3 = low / polish

## 1. Crawlability

| # | Check | How to check | Priority |
| --- | --- | --- | --- |
| 1.1 | Site returns 200 for the homepage and key pages | Screaming Frog crawl, or check status codes | P0 |
| 1.2 | No important page returns 404, 500, or 503 | Screaming Frog, GSC Pages report | P0 |
| 1.3 | No important page is blocked by robots.txt unintentionally | robots.txt + GSC "Blocked by robots.txt" | P0 |
| 1.4 | No important page has a `noindex` tag by mistake | Screaming Frog, View Source | P0 |
| 1.5 | Internal links are crawlable (real `<a href>`, not JS-only) | Screaming Frog, disable JavaScript and re-check | P1 |
| 1.6 | No orphan pages among key landing / service pages | Crawl vs. sitemap comparison | P1 |
| 1.7 | Redirect chains are short (max 1 hop) and 301, not 302 for permanent moves | Screaming Frog redirect report | P1 |
| 1.8 | No redirect loops | Screaming Frog | P0 |
| 1.9 | Crawl budget is not wasted on faceted / parameter / search URLs | Log file or GSC crawl stats, parameter handling | P2 |
| 1.10 | JavaScript-rendered content is visible in the rendered HTML | Google's Rich Results Test / View Rendered Source | P1 |

## 2. Indexability

| # | Check | How to check | Priority |
| --- | --- | --- | --- |
| 2.1 | Important pages are indexed in Google | `site:` search (rough check) + GSC Indexing report | P0 |
| 2.2 | No valuable page is excluded as "Crawled — currently not indexed" without a reason | GSC Pages report | P1 |
| 2.3 | No valuable page is excluded as "Discovered — currently not indexed" without a reason | GSC Pages report | P1 |
| 2.4 | Thin / duplicate / low-value pages are noindexed or consolidated | Crawl + GSC, content review | P1 |
| 2.5 | Pagination is handled cleanly (no duplicate indexable paginated URLs) | Crawl, canonicals | P2 |
| 2.6 | Faceted / filtered URLs are not indexed unless they have search value | Crawl + GSC | P2 |

## 3. XML Sitemaps & robots.txt

| # | Check | How to check | Priority |
| --- | --- | --- | --- |
| 3.1 | XML sitemap exists and is submitted in GSC | `/sitemap.xml`, GSC Sitemaps | P0 |
| 3.2 | Sitemap contains only 200, indexable, canonical URLs | Screaming Frog sitemap check | P1 |
| 3.3 | Sitemap is split logically (pages / posts / products) and under 50,000 URLs per file | Sitemap index | P2 |
| 3.4 | `lastmod` dates are accurate | Sitemap file | P3 |
| 3.5 | robots.txt exists, is valid, and does not block CSS / JS / important sections | `/robots.txt`, GSC robots.txt tester | P0 |
| 3.6 | Sitemap URL is declared in robots.txt | robots.txt | P3 |

## 4. Canonicalization

| # | Check | How to check | Priority |
| --- | --- | --- | --- |
| 4.1 | Every indexable page has a self-referencing canonical | Screaming Frog | P1 |
| 4.2 | Canonicals point to the correct (preferred) version — HTTPS, no trailing-slash duplicates, no www / non-www mix | Screaming Frog, manual spot-check | P1 |
| 4.3 | No canonical points to a 404, redirect, or noindex page | Screaming Frog | P1 |
| 4.4 | Duplicate content (print pages, parameters, sort orders) canonicalizes to the main version | Crawl | P2 |

## 5. Site Architecture & Internal Linking

| # | Check | How to check | Priority |
| --- | --- | --- | --- |
| 5.1 | Important pages are within 3 clicks of the homepage | Screaming Frog crawl depth | P1 |
| 5.2 | Navigation is clear and consistent on every page | Manual review | P1 |
| 5.3 | Breadcrumbs exist on deeper pages and match the URL structure | Manual review, schema check | P2 |
| 5.4 | Key pages receive internal links with descriptive anchor text | Screaming Frog inlinks report | P1 |
| 5.5 | No broken internal links | Screaming Frog | P1 |
| 5.6 | Footer / sidebar links are not stuffed with exact-match anchors | Manual review | P2 |
| 5.7 | URL structure is clean, readable, and consistent (lowercase, hyphens, no parameters for main pages) | Crawl | P2 |

## 6. On-Page Basics (Technical Side)

| # | Check | How to check | Priority |
| --- | --- | --- | --- |
| 6.1 | Every indexable page has a unique title tag (50–60 characters) | Screaming Frog | P1 |
| 6.2 | Every indexable page has a unique meta description (120–160 characters) | Screaming Frog | P2 |
| 6.3 | One H1 per page, and H2/H3 hierarchy is logical | Screaming Frog, manual spot-check | P2 |
| 6.4 | Images have descriptive alt text and sensible file names | Screaming Frog images report | P2 |
| 6.5 | Images are compressed and served in modern formats where possible | PageSpeed Insights | P2 |
| 6.6 | Open Graph and Twitter Card tags exist on key pages | View Source, social debugger | P3 |

## 7. Structured Data (Schema Markup)

| # | Check | How to check | Priority |
| --- | --- | --- | --- |
| 7.1 | Relevant schema exists (Organization, LocalBusiness, Product, Article, FAQ, BreadcrumbList, etc.) | Rich Results Test, Schema Validator | P1 |
| 7.2 | Schema is valid JSON-LD with no errors or warnings that matter | Rich Results Test | P1 |
| 7.3 | Schema data matches the visible page content | Manual comparison | P1 |
| 7.4 | No schema is used for content that does not exist on the page | Manual review | P1 |

## 8. Core Web Vitals & Performance

| # | Check | How to check | Priority |
| --- | --- | --- | --- |
| 8.1 | LCP under 2.5s on key pages (mobile) | PageSpeed Insights, GSC Core Web Vitals | P1 |
| 8.2 | INP under 200ms on key pages | PageSpeed Insights, GSC | P1 |
| 8.3 | CLS under 0.1 on key pages | PageSpeed Insights, GSC | P1 |
| 8.4 | Images are lazy-loaded below the fold and sized correctly | PageSpeed Insights, DevTools | P2 |
| 8.5 | Unused CSS / JS is reduced on key pages | PageSpeed Insights, DevTools Coverage | P2 |
| 8.6 | Server response time (TTFB) is reasonable | PageSpeed Insights, WebPageTest | P2 |
| 8.7 | Caching and compression (gzip / Brotli) are enabled | DevTools Network, securityheaders / checkers | P2 |

## 9. Mobile

| # | Check | How to check | Priority |
| --- | --- | --- | --- |
| 9.1 | Site is mobile-friendly — no horizontal scrolling, readable text, tappable elements | Mobile-Friendly Test, real device | P0 |
| 9.2 | Mobile and desktop show the same main content | Compare rendered HTML, mobile vs desktop | P1 |
| 9.3 | Viewport meta tag is correct | View Source | P0 |
| 9.4 | No intrusive interstitials on mobile | Manual review | P2 |

## 10. Security, HTTPS & International

| # | Check | How to check | Priority |
| --- | --- | --- | --- |
| 10.1 | Site loads over HTTPS everywhere, with no mixed content | Browser padlock, Screaming Frog | P0 |
| 10.2 | HTTP redirects to HTTPS (301) and www / non-www is consistent | Screaming Frog, manual check | P0 |
| 10.3 | HSTS is enabled where appropriate | Security headers check | P3 |
| 10.4 | hreflang is correct where multiple languages / regions exist (self-referencing, return tags, correct language-region codes) | Screaming Frog hreflang report | P1 |
| 10.5 | No hreflang points to a 404, redirect, or non-canonical URL | Screaming Frog | P1 |
| 10.6 | Correct language / region targeting in GSC where applicable | GSC International Targeting | P3 |

## 11. Analytics & Tracking

| # | Check | How to check | Priority |
| --- | --- | --- | --- |
| 11.1 | Google Analytics 4 is installed on every page and collecting data | GA4 Realtime, Tag Assistant | P1 |
| 11.2 | Google Tag Manager (if used) fires correctly and has no broken tags | GTM Preview mode | P2 |
| 11.3 | Google Search Console is verified and sitemaps are submitted | GSC | P0 |
| 11.4 | No duplicate GA / GTM tags | Tag Assistant, View Source | P1 |

## How to score

- Count Pass items per section, or use `tools/seo-audit-scorer.html` to calculate it automatically.
- **90–100%:** Strong — fix the remaining P0/P1 items, then re-audit in 3 months.
- **70–89%:** Good foundation — work through P0 and P1 items in priority order.
- **50–69%:** Needs work — start with crawlability, indexability, and HTTPS.
- **Below 50%:** Major technical issues — fix P0 items first before any content or link work.
