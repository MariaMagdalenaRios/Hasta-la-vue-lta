# Performance

The figures come from `npm run perf`: Lighthouse measures the built application behind nginx using a mobile profile on slow 4G. Each "before" value is one measurement per page. Each "after" value is the median of three runs per page.

## Before

The baseline was saved in `perf-fore.json` before the optimizations began.

| Page | LCP | CLS | JavaScript | Images | Total |
|---|---|---|---|---|---|
| Start page | 1.8 s | 0 | 140 kB | 0 kB | 155 kB |
| Guide | 2.1 s | 0 | 142 kB | 0 kB | 153 kB |
| Guide list | 2.3 s | 0 | 143 kB | 0 kB | 163 kB |

These are the values in `perf-fore.json`, measured on `/`, `/guider/<first-guide-slug>`, and `/guides`. `/turer/1` requires authentication and redirects to `/login`, so the guide list is measured instead. The timings are modeled values and vary between runs; the byte weights do not.

**The LCP element on the start page:** the `<h1>Hitta din nästa tur</h1>` heading (`div#app > div > section.hero > h1`, identified in the Lighthouse report). It is text only; there is no image. Before it could be painted, the browser had to fetch `index.html`, download and execute the JavaScript bundle (about 140 kB), mount the Vue application, and receive the `Home` GraphQL response. In the original implementation, `HomeView.vue` displayed only “Laddar…” until `data` existed, and the `<h1>` was inside that branch. The server sends an empty `<div id="app">`, so none of that could happen before JavaScript loaded.

## Optimizations

Three focused changes were measured individually. Each row shows the metric the change was intended to improve.

| # | What changed | Metric targeted | Before | After | PR |
|---|---|---|---|---|---|
| 1 | The start page `<h1>` (the LCP element) renders immediately instead of waiting for the `Home` GraphQL query. Only the guide count waits for data | Start page LCP | about 2 s | about 0.8 s | [#192](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/192) |
| 2 | nginx serves gzip-compressed JavaScript, CSS, JSON, and SVG (the server previously sent all of these uncompressed with no `Content-Encoding`) | JavaScript on every page | 140 / 142 / 143 kB | 51 / 53 / 55 kB (−62–64%) | [#193](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/193) |
| 3 | GraphQL responses are also compressed when the client requests `application/graphql-response+json` with gzip | GraphQL response size | 7,466 bytes | 1,184 bytes (−84%) | [#193](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/193) |

## After

Measured on 2026-12-01 against the built client image behind nginx using `npm run perf -- --runs 3`. The table shows the median of three Lighthouse runs per page, with percentage changes relative to `perf-fore.json`.

| Page | LCP | CLS | JavaScript | Images | Total |
|---|---|---|---|---|---|
| Start page | 1.4 s (−22%) | 0 | 51 kB (−64%) | 0 kB | 61 kB (−61%) |
| Guide | 1.7 s (−19%) | 0 | 53 kB (−63%) | 0 kB | 62 kB (−59%) |
| Guide list | 1.8 s (−22%) | 0 | 55 kB (−62%) | 0 kB | 65 kB (−60%) |

JavaScript transferred over the network decreased from 140–143 kB to 51–55 kB. Total transfer size decreased from 153–163 kB to 61–65 kB. The start page LCP decreased from 1.8 s to 1.4 s because the heading no longer waits for GraphQL and both JavaScript and data are compressed.

## Budget

`lighthouserc.json` defines four limits that apply to every measured page. The Performance job runs them on every PR, and branch protection requires the job to pass.

| Limit | Value | Level | Rationale |
|---|---|---|---|
| `resource-summary:script:size` | 58,000 bytes of JavaScript | error | The largest optimized value is 55,868 bytes on the guide list. The limit is 2,132 bytes above it, about 3.8%, so a new JavaScript bundle or an unnecessary dependency stops the PR |
| `total-byte-weight` | 70,000 bytes total | error | The largest optimized value is 66,791 bytes on the guide list. The limit is 3,209 bytes above it, about 4.8%, leaving room for small HTML/CSS changes without allowing a new large resource |
| `cumulative-layout-shift` | 0.1 | error | A page jump is visible to every user. We currently measure 0 |
| `largest-contentful-paint` | 2,500 ms | warn | Timing is a model that varies with the CI machine. The latest three runs produced 1.4–1.8 s, but an individual CI run can differ. Making it an error could fail without a code regression |

Transferred byte sizes were identical across all nine Lighthouse runs, which is why the weight limits can be hard `error` assertions. LCP only uses a `warn` assertion. CLS remains stable at 0 and stays an `error`.

There was no performance budget before M10. The lab limits (300,000 bytes total and 150,000 bytes of JavaScript) would have allowed roughly twice what the optimized application uses. The first project limits were set just above the before values and produced a verified failing CI run. Now that the optimizations are complete, the limits sit just above the application’s actual optimized values.

This makes the budget a regression limit: small legitimate changes still fit, while a new large dependency or an uncompressed JavaScript bundle fails immediately.

## What We Left Alone

- **Images:** 0 kB on all three pages (`perf-fore.json`; DevTools Network → Img shows only `favicon.ico`). No view renders an `<img>`, so there was nothing to optimize there.
- **CSR instead of SSR:** Guides are still rendered in the client, so JavaScript must be downloaded and executed before the pages are interactive. LCP is now 1.4–1.8 s and the budget catches regressions. Adding SSR would require a different runtime and hosting model and is outside M10’s three focused optimizations.
- **LCP as `warn`:** We chose not to make LCP a hard merge requirement. Results vary between Lighthouse runs even with the same bundle; the weight-based `error` limits catch the most common source of regressions without letting run-to-run noise block a PR.
