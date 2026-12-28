# De site aanpassen

Je past de site aan in je browser, op GitHub. Je hoeft niets te installeren. Je hebt wel een gratis GitHub-account nodig dat toegang heeft tot deze repo.

## Waar staat wat

| Pagina | Bestand |
|---|---|
| 4 vwo | [Natuurkunde/4vwo.html](Natuurkunde/4vwo.html) |
| 5 havo | [Natuurkunde/5havo.html](Natuurkunde/5havo.html) |
| 6 vwo | [Natuurkunde/6vwo.html](Natuurkunde/6vwo.html) |
| Homepage | [index.html](index.html) |
| Naam bovenaan elke pagina | [_includes/site-header-nk.html](_includes/site-header-nk.html) |

## Een les in de planning veranderen

1. Open het bestand van de klas en klik rechtsboven op het potlood.
2. Zoek de week met Ctrl+F. Elke week is één regel. Week 3 van 5 havo begint zo:

   ```html
   <th class="week" scope="row">3</th><td>18 jan</td><td>11.3 Bewegen in de ruimte</td>
   ```

3. Verander alleen de tekst tussen `<td>` en `</td>`. Laat de codes zelf staan.
4. Klik op **Commit changes** en daarna nog een keer op **Commit changes**.

Na één à twee minuten staat het op de site. Zie je het nog niet, ververs dan met Ctrl+F5.

### 4 vwo: twee lesgroepen

Op de pagina van 4 vwo kan een les per groep verschillen. Dan staat de tekst in `data-nat1` en `data-nat2`:

```html
<td data-les="1" data-nat1="Tekst voor nat1" data-nat2="Tekst voor nat2">Tekst voor nat1</td>
```

Pas in dat geval de tekst tussen de aanhalingstekens aan. Staan `data-nat1` en `data-nat2` er niet, dan geldt de tekst voor beide groepen.

De lesdagen en lesuren boven de tabel staan onderaan hetzelfde bestand, bij `var labels`.

## Een knop met een link toevoegen

Kopieer een bestaande knop en verander het adres en de tekst:

```html
<a class="btn" href="https://drive.google.com/..." target="_blank" rel="noopener">Oefentoets H4</a>
```

Zet het bestand in Drive op "iedereen binnen Northgo College met de link", anders kunnen leerlingen het niet openen.

## Iets ging mis

- **Staat je wijziging er niet?** Kijk bij [Actions](https://github.com/servaaswinder/Website/actions). Een rood kruis bij de bovenste regel betekent dat er iets niet klopt. Bij een fout in het bouwen blijft de vorige versie van de site staan.
- **Terugdraaien:** open het bestand, klik op **History** en open de versie van vóór je wijziging. Kopieer de tekst en plak die terug.

## Let op

- Iedereen kan deze repo lezen, ook de oude versies. Zet er dus geen namen of cijfers van leerlingen in, en ook geen toetsen die je nog moet afnemen.
- De practicumpagina's hebben een knop "Printbare versie". Die pdf verandert niet mee als je de pagina aanpast.
