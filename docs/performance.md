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
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |

## Efter

*Tabellen från den sista `npm run perf`, med procenten mot före-värdet.*

## Budgeten

*Vad som står i `lighthouserc.json` under `assert`, i ord: vilka gränser, och varför just de. Vilka är `error` (stoppar en merge) och vilka är `warn`? Länk till en pipelinekörning där budgeten sa nej.*

## Det vi lät vara

*En eller två saker ni såg men inte lagade, och varför. En flaskhals man känner till och har valt att leva med är också ett beslut.*
