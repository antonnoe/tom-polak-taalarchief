# CLAUDE.md

Repo: tom-polak-taalarchief

## Wat dit is
"La Grande Boucle de Tom": een statische, installeerbare PWA (mobile-first, offline na de eerste load) rond een Frans-Nederlands taalarchief van 12.080 uitdrukkingen uit radio en krant, 2002 en 2004 tot en met 2025 (data/taalarchief.json). Functies: gevirtualiseerde lijst, zoeken, truien (quickfilters), bron- en jaarfilter, ranglijst, tijdlijn, uitdrukking van de dag, toon origineel en Franse uitspraak via de Web Speech API.

## Live adres
Niet in de repo vastgelegd. De README beschrijft hosting op Vercel (preview-URL na de eerste deploy).

## Opbouw
- index.html: app-shell met een vast class-contract
- app.js: data laden, virtualisatie, zoeken, filters, TTS, PWA
- styles.css: baseline-stijl
- data/taalarchief.json en data/dekkingsrapport.md: gegenereerd door scripts/parse.js
- scripts/parse.js: parser van archive/source/woordenlijst_V2.html naar JSON en rapport
- scripts/make-icons.js: genereert de iconen in icons/
- manifest.json, sw.js (cache-first, offline, versie in CACHE_VERSION), vercel.json
- design/styleguide.html
- archive/: bevroren bron (source/woordenlijst_V2.html), taalarchief-slim.html en twee oude UI-varianten

## Techniek
Plain HTML, CSS en JavaScript, geen framework, geen package.json, geen build-stap. Scripts draaien met Node (node scripts/parse.js, node scripts/make-icons.js). Lokaal bekijken via een statische server (bijvoorbeeld python3 -m http.server 8000), want een service worker vereist http of https. Lettertype Oswald via Google Fonts. vercel.json zet cleanUrls en headers voor sw.js, manifest.json en data/taalarchief.json.

## Externe diensten en namen van omgevingsvariabelen
Vercel (statische hosting) en Google Fonts. Geen omgevingsvariabelen in de code.

## Hoe het live gaat
Statische site op Vercel: Framework Preset Other, build command, output directory en install command leeg (README.md). Relatieve paden, service worker op de root.

## Regels en besluiten
Uit README.md:
- Elke regel bewaart het origineel ongewijzigd in raw, tikfouten blijven staan.
- De parser bepaalt per regel welke kolom Frans is (ongeveer 24 procent staat Frans-eerst).
- Het class-contract in index.html niet aanraken, alleen styles.css en icons/ vervangen.
- Toon: levend en feestelijk, in Tour-de-France-stijl; een portret van de taal, geen woordenboek of naslagwerk.
- Bij elke data- of asset-wijziging CACHE_VERSION in sw.js ophogen (sw.js).
- Licentie CC BY-NC-ND 4.0 (LICENSE).
- Open punt in README.md: persoonlijke tekst voor de proloog-sectie in de app.

Laatst nagelopen: 5 november 2026
