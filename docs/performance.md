# Prestanda

*Skrivs i M10. Siffrorna kommer ur `npm run perf`: Lighthouse mot den körande appen, som en mobil på långsamt 4G. En mätning per rad, avrundad. Ni ska kunna säga vad ni ändrade, vilken siffra det flyttade och hur mycket – inte mäta samma sak fem gånger.*

## Före

*Klistra in tabellen från `npm run perf -- --fore`, körd innan ni ändrade något. Filen `perf-fore.json` committas.*

| Sida | LCP | CLS | JavaScript | Bilder | Totalt |
|---|---|---|---|---|---|
| Startsidan | 1,8 s | 0 | 140 kB | 0 kB | 155 kB |
| En guide | 2,1 s | 0 | 142 kB | 0 kB | 153 kB |
| Guidelistan | 2,3 s | 0 | 143 kB | 0 kB | 163 kB |

*Raderna är de som står i `perf-fore.json`. Mätt på `/`, `/guider/<första guidens slug>` och `/guides`. `/turer/1` kräver inloggning och skickar till `/login`, så guidelistan mäts i stället. Tiderna är en modell och varierar, vikterna gör det inte.*

**Vad som är LCP-elementet på startsidan:** rubriken `<h1>Hitta din nästa tur</h1>` (`div#app > div > section.hero > h1`, hämtad ur Lighthouse-rapporten). Inget annat än text, ingen bild. Innan den kan ritas måste `index.html` ha hämtats, JavaScript-bundeln (ca 140 kB) ha hämtats och körts så att Vue monterar appen, och GraphQL-frågan `Home` ha svarat: i `HomeView.vue` visas bara "Laddar…" tills `data` finns, och `<h1>` ligger först i den grenen. Servern skickar en tom `<div id="app">`, så inget av detta kan ske före JavaScriptet.

## Optimeringarna

*Minst tre. En rad per ändring, mätt direkt efter den. "Siffran" är den ni ville flytta, inte alla.*

| # | Vad vi ändrade | Siffran vi ville flytta | Före | Efter | PR |
|---|---|---|---|---|---|
| 1 | Startsidans `<h1>` (LCP-elementet) ritas direkt i stället för att vänta på GraphQL-frågan `Home`. Bara antalet guider väntar på datan | LCP, startsidan | ca 2 s | ca 0,8 s | [#192](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/192) |
| 2 | gzip i nginx för JavaScript, CSS, JSON och SVG (servern skickade allt okomprimerat, ingen `Content-Encoding`) | JavaScript, alla sidor | 140 / 142 / 143 kB | 51 / 53 / 55 kB (−62–64 %) | [#193](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/193) |
| 3 | | | | | |

## Efter

*Tabellen från den sista `npm run perf`, med procenten mot före-värdet.*

## Budgeten

Fyra gränser i `lighthouserc.json`, som gäller varje mätt sida. Jobbet Prestanda kör dem på varje PR, och branch protection kräver att det är grönt.

| Gräns | Värde | Nivå | Varför |
|---|---|---|---|
| `resource-summary:script:size` | 150 000 byte JavaScript | error | Strax över vårt största före-värde, 146 776 byte (guidelistan). Samma som labbets gräns. Byte är samma i varje körning, så en ökning betyder att någon lagt till kod |
| `total-byte-weight` | 180 000 byte totalt | error | Strax över vårt största före-värde, ca 173 000 byte (guidelistan). Labbets 300 000 var nästan dubbelt så mycket och hade släppt igenom en stor ökning |
| `cumulative-layout-shift` | 0,1 | error | Ett hopp på sidan syns för alla. Vi ligger på 0 |
| `largest-contentful-paint` | 2 500 ms | warn | Tiden är en modell som beror på maskinen jobbet får: guidelistan gav 2,3 s och 2,6 s med samma kod. Som error skulle jobbet bli rött av slumpen |

Labbets gränser (300 000 byte totalt, 150 000 byte JavaScript) stoppade inte vårt Utpost: labbappen var tung av bilder, vår har inga. För att se budgeten säga nej satte vi JavaScript-gränsen tillfälligt till 100 000 byte, under vår faktiska storlek.

Budgeten sa nej: [röd körning av jobbet Prestanda](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/actions/runs/46302093341) (`a967fc7`). JavaScript-gränsen bröts på alla tre sidorna: startsidan 142 872 byte, en guide 145 173 byte, guidelistan 146 776 byte.

Budgeten sa ja: med gränserna strax över före-värdena är jobbet grönt.

## Det vi lät vara

*En eller två saker ni såg men inte lagade, och varför. En flaskhals man känner till och har valt att leva med är också ett beslut.*

- **Bilderna:** 0 kB på alla tre sidorna (`perf-fore.json`, DevTools Network → Img visar bara `favicon.ico`). Ingen vy ritar en `<img>`, så det fanns inget att optimera där.
