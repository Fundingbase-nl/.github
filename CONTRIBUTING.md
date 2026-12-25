# Bijdragen

Deze afspraken gelden voor alle repositories van FundingBase, tenzij een repository een eigen `CONTRIBUTING.md` heeft.

## Werkwijze

1. Begin met een issue als de wijziging uitleg of overleg nodig heeft. Voor een kleine correctie hoeft dat niet.
2. Maak een branch vanaf `main`.
3. Houd de wijziging klein en bij één onderwerp.
4. Draai de tests en probeer de wijziging zelf uit.
5. Open een pull request en vul het sjabloon in.
6. Voeg samen met **Squash and merge** en verwijder daarna de branch.

## Branches

Gebruik een korte naam met een voorvoegsel:

| Voorvoegsel | Voor | Voorbeeld |
| --- | --- | --- |
| `feature/` | Nieuwe functie | `feature/export-naar-excel` |
| `fix/` | Oplossing voor een fout | `fix/dubbele-melding` |
| `docs/` | Documentatie | `docs/installatie` |
| `chore/` | Onderhoud | `chore/update-node` |

## Commits

Schrijf in het Nederlands wat de commit doet, in één korte regel. Zet de reden eronder als die niet vanzelf spreekt.

```text
Voorkom dubbele meldingen na een herstart

De laatst verwerkte mail werd pas na het versturen opgeslagen.
```

## Geheimen en persoonsgegevens

We werken met financiële en persoonlijke gegevens. Daarom:

- Zet nooit wachtwoorden, API-sleutels of tokens in Git. Gebruik een `.env`-bestand dat in `.gitignore` staat, en een `.env.example` zonder echte waarden.
- Gebruik geen echte klantgegevens in code, tests, issues, schermafbeeldingen of logbestanden. Verzin voorbeelddata.
- Staat er toch een geheim in Git? Trek het direct in en maak een nieuw aan. Alleen de commit verwijderen is niet genoeg.

## Een nieuwe repository

- [ ] Privé, tenzij er een reden is om hem openbaar te maken
- [ ] Een beschrijving van één zin en een paar topics
- [ ] Een README die uitlegt wat het is, hoe je het start en hoe het online staat
- [ ] Een `.gitignore`, en een `.env.example` als er instellingen nodig zijn
- [ ] Een workflow die de tests draait
