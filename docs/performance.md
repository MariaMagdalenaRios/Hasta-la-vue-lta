# Prestanda

Siffrorna kommer ur `npm run perf`: Lighthouse mot den byggda appen bakom nginx, som en mobil på långsamt 4G. Före-värdet är en mätning per sida. Efter-värdet är medianen av tre körningar per sida.

## Före

Baslinjen sparades i `perf-fore.json` innan optimeringarna började.

| Sida | LCP | CLS | JavaScript | Bilder | Totalt |
|---|---|---|---|---|---|
| Startsidan | 1,8 s | 0 | 140 kB | 0 kB | 155 kB |
| En guide | 2,1 s | 0 | 142 kB | 0 kB | 153 kB |
| Guidelistan | 2,3 s | 0 | 143 kB | 0 kB | 163 kB |

*Raderna är de som står i `perf-fore.json`. Mätt på `/`, `/guider/<första guidens slug>` och `/guides`. `/turer/1` kräver inloggning och skickar till `/login`, så guidelistan mäts i stället. Tiderna är en modell och varierar, vikterna gör det inte.*

**Vad som är LCP-elementet på startsidan:** rubriken `<h1>Hitta din nästa tur</h1>` (`div#app > div > section.hero > h1`, hämtad ur Lighthouse-rapporten). Inget annat än text, ingen bild. Innan den kan ritas måste `index.html` ha hämtats, JavaScript-bundeln (ca 140 kB) ha hämtats och körts så att Vue monterar appen, och GraphQL-frågan `Home` ha svarat: i `HomeView.vue` visas bara "Laddar…" tills `data` finns, och `<h1>` ligger först i den grenen. Servern skickar en tom `<div id="app">`, så inget av detta kan ske före JavaScriptet.

## Optimeringarna

Tre fokuserade ändringar mättes var för sig. Varje rad visar siffran som ändringen var avsedd att påverka.

| # | Vad vi ändrade | Siffran vi ville flytta | Före | Efter | PR |
|---|---|---|---|---|---|
| 1 | Startsidans `<h1>` (LCP-elementet) ritas direkt i stället för att vänta på GraphQL-frågan `Home`. Bara antalet guider väntar på datan | LCP, startsidan | ca 2 s | ca 0,8 s | [#192](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/192) |
| 2 | gzip i nginx för JavaScript, CSS, JSON och SVG (servern skickade allt okomprimerat, ingen `Content-Encoding`) | JavaScript, alla sidor | 140 / 142 / 143 kB | 51 / 53 / 55 kB (−62–64 %) | [#193](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/193) |
| 3 | GraphQL-svaren komprimeras också när klienten begär `application/graphql-response+json` med gzip | GraphQL-svarets storlek | 7 466 byte | 1 184 byte (−84 %) | [#193](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/193) |

## Efter

Mätt 2026-12-01 på den byggda klientimagen bakom nginx med `npm run perf -- --runs 3`. Tabellen visar medianen av tre Lighthouse-körningar per sida, med procenten mot `perf-fore.json`.

| Sida | LCP | CLS | JavaScript | Bilder | Totalt |
|---|---|---|---|---|---|
| Startsidan | 1,4 s (−22 %) | 0 | 51 kB (−64 %) | 0 kB | 61 kB (−61 %) |
| En guide | 1,7 s (−19 %) | 0 | 53 kB (−63 %) | 0 kB | 62 kB (−59 %) |
| Guidelistan | 1,8 s (−22 %) | 0 | 55 kB (−62 %) | 0 kB | 65 kB (−60 %) |

JavaScript över nätet minskade från 140–143 kB till 51–55 kB. Totalvikten minskade från 153–163 kB till 61–65 kB. Startsidans LCP minskade från 1,8 s till 1,4 s eftersom rubriken inte längre väntar på GraphQL och både JavaScript och data komprimeras.

## Budgeten

Fyra gränser i `lighthouserc.json`, som gäller varje mätt sida. Jobbet Prestanda kör dem på varje PR, och branch protection kräver att det är grönt.

| Gräns | Värde | Nivå | Varför |
|---|---|---|---|
| `resource-summary:script:size` | 58 000 byte JavaScript | error | Vårt största optimerade värde är 55 868 byte på guidelistan. Gränsen ligger 2 132 byte över, cirka 3,8 %, så en ny JavaScript-bundle eller en onödig dependency stoppar PR:en |
| `total-byte-weight` | 70 000 byte totalt | error | Vårt största optimerade värde är 66 791 byte på guidelistan. Gränsen ligger 3 209 byte över, cirka 4,8 %, och ger plats för små HTML/CSS-ändringar utan att tillåta en ny stor resurs |
| `cumulative-layout-shift` | 0,1 | error | Ett hopp på sidan syns för alla. Vi ligger på 0 |
| `largest-contentful-paint` | 2 500 ms | warn | Tiden är en modell som varierar med maskinen. Tre sista körningar gav 1,4–1,8 s, men en enskild CI-körning kan avvika. Som error skulle jobbet kunna bli rött utan att koden blivit långsammare |

Byte över nätet var identiska i alla nio Lighthouse-körningar; det är därför vikterna kan vara hårda `error`-gränser. LCP har däremot bara en gräns med `warn`. CLS ligger stabilt på 0 och får fortsatt vara `error`.

Innan M10 fanns ingen prestandabudget. Labbets gränser (300 000 byte totalt och 150 000 byte JavaScript) hade stoppat ungefär dubbelt så mycket som den optimerade appen använder. De första gränserna sattes strax över före-värdena och gav en verifierad röd CI-körning. Nu när optimeringarna är klara är gränserna i stället strax över den optimerade appens faktiska värden.

Det gör budgeten till en regressionsgräns: små legitima ändringar får plats, men en ny stor dependency eller ett okomprimerat JavaScript-paket syns direkt.

## Det vi lät vara

- **Bilderna:** 0 kB på alla tre sidorna (`perf-fore.json`, DevTools Network → Img visar bara `favicon.ico`). Ingen vy ritar en `<img>`, så det fanns inget att optimera där.
- **CSR i stället för SSR:** Guiderna ritas fortfarande i klienten, så JavaScript måste hämtas och köras innan sidorna är interaktiva. LCP är nu 1,4–1,8 s och budgets gränser fångar regressioner. Att införa SSR skulle kräva en annan körnings- och hostingmodell och ligger utanför M10:s tre fokuserade optimeringar.
- **LCP som `warn`:** Vi väljer att inte göra LCP till ett hårt merge-krav. Resultatet varierar mellan Lighthouse-körningar även med samma bundle; vikternas `error`-gränser fångar den vanligaste regressionsorsaken utan att slumpen stoppar en PR.
