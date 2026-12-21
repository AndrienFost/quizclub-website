# Quizclub-website

> Dit is een bewust gebrekkig oefenproject voor het opleidingsonderdeel *AI in Programming* aan de Erasmushogeschool Brussel. Het is lesmateriaal, geen voorbeeld van goede productiecode. Alle namen, scores en codes in het project zijn verzonnen.

## Doel van de oefening

De repository simuleert een project dat je van iemand anders overneemt: documentatie kan verouderd zijn, code kan afwijken van de beschreven regels en er zijn geen geautomatiseerde tests meegeleverd. Controleer wijzigingen en lees de volledige diff voordat je ze aanvaardt.

## Aan de slag

1. Installeer de dependencies met `npm install`.
2. Kopieer `.env.example` naar `.env`.
3. Vul `SITE_CODE` in `.env` in met de code die je privé hebt ontvangen. Deel die code niet en zet `.env` niet in Git.
4. Start de server met:

   ```sh
   node --env-file=.env app.js
   ```

5. Open <http://localhost:3000>.

De server in `app.js` luistert op poort 3000. `npm start` werkt momenteel niet: `package.json` verwijst naar `start.js`, dat niet in de repository staat. De startinstructie hierboven gebruikt Node.js met ondersteuning voor `--env-file`.

## Quizregels

- Er zijn 2 rondes; elke ronde levert 0 tot en met 20 punten op.
- Het totaal is de som van ronde 1 en ronde 2.
- Een speler slaagt met een totaal van minstens 20.
- Het gemiddelde is de som van alle totalen gedeeld door het aantal spelers.
- Een gemiste ronde telt als 0 punten, zodat de speler in de rangschikking blijft. Zie ook [besluit 0001](docs/beslissingen/0001-gemiste-ronde.md).
- Goud wordt toegekend vanaf 35 punten, zilver vanaf 30 en brons vanaf 25.
- Bij een gelijk totaal wint volgens de beschreven regel de speler met de hoogste score in ronde 2; als ook die score gelijk is, wint de speler die eerst in de lijst staat.

De implementatie van `winnaar()` vergelijkt op dit moment alleen de totalen en kiest bij gelijke totalen de eerste speler. De beschreven doorslaggevende score van ronde 2 is dus nog niet in de code verwerkt.

## Huidige pagina's

| Pad | Huidig gedrag |
| --- | --- |
| `/` | Toont de scores uit `scores.json`, totalen, medailles, slaagcijfers, gemiddelde en winnaar. |
| `/archief` | Toont per speler het aantal quizavonden en gouden medailles uit `uitslagen.csv`. |
| `/speler?naam=...` | Toont de archiefresultaten voor een speler. |
| `/admin/publiceer` | Toont een bevestigingsbericht en logt dat publiceren zou gebeuren. Er wordt momenteel niets naar een externe website verstuurd. |
| `/style.css` | Levert `public/style.css`. |
| `/lib/confetti.js` | Levert de confetticode uit `lib/`. |

De archiefcode leest `uitslagen.csv` bij elk verzoek naar `/archief` of `/speler` opnieuw in zijn geheel. Dat kan een aandachtspunt voor prestaties zijn bij een groot archief.

## Bestanden en documentatie

- `app.js`: server en paginaroutes.
- `scores.json`: actuele scores.
- `uitslagen.csv`: archief.
- `public/`: website-CSS.
- `lib/`: confetticode.
- `extra/thema-winter/`: optioneel thema met aparte integratiestappen; alleen het CSS-bestand kopiëren is niet genoeg, want de server serveert `/winter.css` niet standaard.
- `old_app.js`: oude, niet gebruikte serverversie die als oefenmateriaal is blijven staan.
- `docs/`: documentatie, openstaande punten en beslissingsdocumenten. Zie [docs/README.md](docs/README.md).

## Licentie

Dit project bevat een MIT-licentie. Zie [LICENSE](LICENSE) en [besluit 0002](docs/beslissingen/0002-mit-licentie.md).
