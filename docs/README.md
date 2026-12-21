# Documentatie en projectstructuur

## Bronnen van waarheid

- `../README.md` is de gebruikersgids: quizregels, installatie en zichtbare websitefuncties.
- `beslissingen/` legt vast waarom een belangrijke keuze is gemaakt. Een beslissingsdocument vervangt de actuele gebruikersinstructies niet.
- `openstaande-punten.md` bevat onbevestigde aandachtspunten en werk dat nog onderzocht of besloten moet worden.
- `../AGENTS.md` bevat werkinstructies voor agents; het is geen plek voor quizregels of productuitleg.

Vermeld in beslissingsdocumenten alleen bekende datums, verantwoordelijken en afgewogen alternatieven. Schrijf onbekende gegevens expliciet als onbekend.

## Huidige onderdelen

| Onderdeel | Rol |
| --- | --- |
| `../app.js` | Eén Node.js-bestand met server, routes, HTML-opbouw en berekeningen. |
| `../scores.json` | Invoer voor de actuele uitslag. |
| `../uitslagen.csv` | Archief dat door de archief- en spelerpagina wordt gelezen. |
| `../public/` | Statische CSS; momenteel wordt `style.css` via een expliciete route aangeboden. |
| `../lib/` | Confetticode; momenteel wordt `confetti.js` via een expliciete route aangeboden. |
| `../extra/thema-winter/` | Optioneel thema en installatie-uitleg. De huidige server ondersteunt `/winter.css` niet zonder aanpassing. |
| `../old_app.js` | Oude serverversie; staat los van de actieve app en wordt niet als startbestand gebruikt. |

De server luistert momenteel op poort 3000. `package.json` verwijst voor `npm start` naar het ontbrekende `start.js`. De actuele startinstructie en dit bekende verschil staan in de hoofd-README.

De route `/admin/publiceer` is op dit moment een placeholder: die meldt succes, maar verstuurt geen uitslag naar een externe website.
