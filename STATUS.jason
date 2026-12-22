## Status til widgetten på min telefon

Hold filen `STATUS.json` i roden af repoet opdateret på branch `main`. Min widget læser den.

- Skriv den, når du går i gang med en opgave og har delt den op i trin.
- Opdater den, hver gang et trin er færdigt, eller du går i gang med noget nyt.
- Commit kun `STATUS.json` (`Status: trin X af N`), og push til `main` med det samme. Arbejder du på en anden branch, så sørg for, at filen alligevel kommer på `main`.
- Repoet er offentligt: skriv aldrig adgangskoder, nøgler, navne på personer eller andet privat i filen.

Format:

```json
{
  "title": "Mission 1: Havnen",
  "now": "Bygger fjendernes patruljer",
  "steps": [
    { "name": "Spillerstyring", "done": true },
    { "name": "Fjende-AI", "done": false },
    { "name": "Test", "done": false }
  ]
}
```

- `title`: opgavens titel, højst 24 tegn.
- `now`: hvad du laver lige nu, på dansk, højst 45 tegn.
- `steps`: 3-10 trin i rækkefølge, navne på højst 20 tegn og korte ord. Det første trin med `"done": false` er det aktuelle.
- Når alt er færdigt, har alle trin `"done": true`.
