# Decision: Render Guide Pages With CSR

**Date:** 2026-12-01
**Status:** Accepted for M10

**Decision:** Keep client-side rendering (CSR) for guide pages and the rest of Utpost. nginx serves the Vue single-page application; the browser fetches guide data from GraphQL after JavaScript starts.

## Context

Guides are public editorial pages, while tours and uploads are authenticated. On staging, `/guider/stora-bjornleden-2` returned HTTP 200 with a 428-byte shell containing `<title>Vite App</title>` and `<div id="app"></div>`. It contained no guide title, body, metadata, or hydration data. A nonexistent guide also returned HTTP 200 with the same shell. JavaScript-capable crawlers can render the page, but crawlers and link-preview clients that do not execute JavaScript see only the generic shell. The optimized guide page measures 1.7 s LCP, 53 kB JavaScript, and 62 kB total transfer.

## Comparison

| Criterion | CSR (selected) | SSR (rejected for now) | SSG (rejected for now) |
|---|---|---|---|
| Rendering | Browser, after JavaScript and GraphQL | Server, per request or cache window | Build, once per known guide |
| Initial HTML | Empty shell and generic title | Guide title, heading, body, real 404 | Complete static page and 404 |
| Publishing | Immediate after API cache update | Immediate within server cache window | Only after rebuild or regeneration |
| Performance and SEO | Requires JavaScript; metadata absent initially | Content and metadata arrive first | Fastest delivery, but content may be stale |
| Deployment and maintenance | Existing Vue/nginx/API stack | Nuxt/Nitro runtime, cold starts, two rendering paths | Build-time API dependency and regeneration service |
| Login | Existing in-memory token flow | Requires integrating public pages with the SPA | Requires the same split integration |

## Spike Evidence

The lab spike at [`spike/nuxt-guider`](https://github.com/jonatanhallenberg/utpost-perf-labb/tree/main/spike/nuxt-guider) confirms the alternatives. Nuxt SSR fetches guide data with `useAsyncData`, sets a page-specific `<title>`, includes the heading in HTML, and returns a real 404 with `createError`. Its `routeRules` can switch guide routes to CSR or a 60-second server cache, and `nuxt generate` creates SSG files. The spike queries the lab API’s `bodyHtml`; our API exposes Contentful rich-text `body` blocks, so it is architectural evidence rather than drop-in code.

## Why CSR

CSR fits the current product and avoids rebuilding a working application. It preserves immediate CMS updates, the existing authentication flow, and the static nginx/API deployment. The measured 1.7 s guide LCP is inside the 2.5 s warning limit. Missing metadata and the incorrect 404 status are known rendering debt, not enough reason to operate a second runtime before search, sharing, or indexing becomes a measured requirement.

SSR would provide first-response content and correct status codes, but adds a continuously available renderer, cold-start behavior, proxying, and another implementation path. SSG would provide excellent delivery performance, but editorial changes would depend on rebuilding or regenerating pages.

## Reconsider When

We will revisit the decision if guide p75 LCP repeatedly exceeds 2.5 s, SEO or social previews become required for guide growth, the site expands beyond Sweden or to hundreds of localized guides, or editors need SEO-ready content without waiting for JavaScript. SSR becomes the first option because guides change dynamically; SSG becomes preferable if changes are infrequent and build delays are acceptable.

## Consequences

Staging keeps one static nginx client container and no extra renderer. Contentful webhooks still invalidate the API cache without rebuilding the client, and authenticated pages keep their current behavior. We accept the generic HTTP 200 shell as explicit rendering debt.
