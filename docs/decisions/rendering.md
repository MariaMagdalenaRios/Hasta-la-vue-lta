# Decision: Render Guide Pages With CSR

**Date:** 2026-12-01
**Status:** Accepted for M10

**Decision:** Keep client-side rendering (CSR) for guide pages and the rest of Utpost. nginx serves the Vue single-page application; the browser loads JavaScript and then fetches guide data from GraphQL.

## Context

Guides are public editorial pages; tours and uploads are authenticated. On staging, `/guider/stora-bjornleden-2` returned HTTP 200 with a 428-byte shell containing `<title>Vite App</title>` and `<div id="app"></div>`. It contained no guide text, metadata, or hydration data. A nonexistent guide returned the same HTTP 200 shell. JavaScript-capable crawlers can render the page, but crawlers and link-preview clients that do not run JavaScript see only the generic shell. The optimized guide page measures 1.7 s LCP, 53 kB JavaScript, and 62 kB total transfer.

## Comparison

| Strategy | Rendering | Initial response | Publishing and tradeoffs |
|---|---|---|---|
| **CSR (selected)** | Browser, after JavaScript and GraphQL | Empty shell and generic title | Updates immediately after the API cache; keeps the existing nginx/API/auth stack, but requires JavaScript and initially lacks metadata |
| **SSR** | Server, per request or cache window | Guide title, heading, body, real 404 | Updates within the server cache window; improves SEO and first paint, but adds a Nuxt/Nitro runtime, cold starts, proxying, and another rendering path |
| **SSG** | Build, once per known guide | Complete static page and 404 | Requires a rebuild or on-demand regeneration after publishing; fastest delivery and strong SEO, but risks stale editorial content and couples builds to the API |

## Spike Evidence

The lab spike at [`spike/nuxt-guider`](https://github.com/jonatanhallenberg/utpost-perf-labb/tree/main/spike/nuxt-guider) confirms the alternatives. Nuxt SSR fetches with `useAsyncData`, sets a per-guide `<title>`, includes content in HTML, and uses `createError` for a real 404. Its `routeRules` can select CSR or a 60-second SSR cache, and `nuxt generate` produces SSG files. The spike queries the lab API’s `bodyHtml`, while Utpost exposes Contentful rich-text `body` blocks, so it is architectural evidence rather than drop-in code.

## Decision Rationale

CSR fits the current product without rebuilding a working application. It preserves immediate CMS updates, the in-memory authentication flow, and the static nginx plus API deployment. The measured 1.7 s guide LCP is inside the 2.5 s warning limit. Missing first-response metadata and the incorrect 404 status are known rendering debt, not enough reason to operate another runtime until search, sharing, or indexing becomes a measured requirement.

SSR was rejected for now because it adds infrastructure and a second guide implementation for benefits not yet required. SSG was rejected because editorial changes would depend on rebuilds or a regeneration service, making stale content likely.

## Reconsider When

Revisit this decision if guide p75 LCP repeatedly exceeds 2.5 s, SEO or social previews become required, Utpost expands beyond Sweden or to hundreds of localized guides, or editors need SEO-ready content without JavaScript. SSR would be first because guides change dynamically; SSG would win if changes become infrequent and build delays are acceptable.

## Consequences

Staging keeps one static nginx client container and no extra renderer. Contentful webhooks still invalidate the API cache without rebuilding the client, and authenticated pages keep their current behavior. The generic HTTP 200 shell remains explicit rendering debt.
