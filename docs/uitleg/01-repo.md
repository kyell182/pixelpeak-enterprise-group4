# 01 - Git-repository

> **In het kort:** we zetten de repo op volgens de mappenstructuur uit de opdracht (sectie 9). Lege mappen bewaren we met `.gitkeep`, secrets houden we buiten Git met `.gitignore`, en we werken altijd `add` -> `commit` -> `push`.
>
> | | |
> |---|---|
> | **Voorkennis** | geen: dit is het begin |
> | **Kernbegrippen** | repository, commit, push, `.gitkeep`, `.gitignore`, `.env.example` |

## Wat

Een private GitHub-repo `pixelpeak-enterprise-group4` met de mappenstructuur uit sectie 9 van de opdracht.

## Hoe

Op Windows in PowerShell. Let op: bash-commando's zoals `mkdir -p` met `\` werken daar niet.

### Lijst met mappen maken

```powershell
$dirs = @("docs/network", "edge01/traefik", "...")
```

| Onderdeel        | Betekenis                                                 |
| ---------------- | --------------------------------------------------------- |
| `$dirs`          | een variabele (naam begint in PowerShell altijd met `$`)  |
| `=`              | geef de variabele een waarde                              |
| `@( ... )`       | een lijst (array) van waarden                             |
| `"docs/network"` | één element: de naam van een map, tussen aanhalingstekens |

### Voor elke map een map en een `.gitkeep` aanmaken

```powershell
foreach ($d in $dirs) {
  New-Item -ItemType Directory -Force -Path $d | Out-Null
  New-Item -ItemType File -Force -Path "$d/.gitkeep" | Out-Null
}
```

| Onderdeel                       | Betekenis                                                                                  |
| ------------------------------- | ------------------------------------------------------------------------------------------ |
| `foreach ($d in $dirs) { ... }` | herhaal wat tussen `{ }` staat voor elk element uit `$dirs`; het huidige element heet `$d` |
| `New-Item`                      | maak iets nieuws aan (map of bestand)                                                      |
| `-ItemType Directory`           | het nieuwe item is een map                                                                 |
| `-ItemType File`                | het nieuwe item is een bestand                                                             |
| `-Force`                        | geen fout als het al bestaat, en maak tussenliggende mappen mee aan                        |
| `-Path $d`                      | waar het moet komen: de naam van de huidige map                                            |
| `"$d/.gitkeep"`                 | pad naar een bestand `.gitkeep` in die map                                                 |
| `\|`                            | pipe: geef de uitvoer door aan het volgende commando                                       |
| `Out-Null`                      | gooi die uitvoer weg, zodat het scherm niet volloopt                                       |

### Een bestand met tekst schrijven

```powershell
@'
tekst
'@ | Set-Content -Encoding utf8 .gitignore
```

| Onderdeel        | Betekenis                                                                  |
| ---------------- | -------------------------------------------------------------------------- |
| `@' ... '@`      | here-string: tekst over meerdere regels, letterlijk (geen speciale tekens) |
| `\|`             | stuur die tekst door                                                       |
| `Set-Content`    | schrijf tekst naar een bestand (overschrijft de inhoud)                    |
| `-Encoding utf8` | tekenset UTF-8, zodat é en ë goed blijven                                  |
| `.gitignore`     | naam van het bestand                                                       |

### Git-commando's

```powershell
git status
git add docs
git commit -m "Uitleg toegevoegd"
git push
git log --oneline
```

| Onderdeel           | Betekenis                                                                       |
| ------------------- | ------------------------------------------------------------------------------- |
| `git status`        | toon welke bestanden nieuw of gewijzigd zijn; `.env` mag hier **niet** in staan |
| `git add docs`      | zet alles in de map `docs` klaar voor de volgende commit                        |
| `git commit`        | sla de klaargezette wijzigingen op als één stap in de geschiedenis              |
| `-m "..."`          | message: korte beschrijving van wat er veranderde                               |
| `git push`          | stuur je lokale commits naar GitHub                                             |
| `git log --oneline` | toon de geschiedenis, één commit per regel                                      |

## Waarom

- De opdracht vraagt Git **vanaf week 1**; de repo is het bewijs van ons proces.
- Git bewaart geen lege mappen; het lege bestand `.gitkeep` zorgt dat de structuur toch zichtbaar is.
- Secrets mogen nooit in Git (sectie 10). `.gitignore` voorkomt dat `.env` mee gaat; `.env.example` toont welke variabelen nodig zijn, zonder waarden.
- Iedereen werkt met een eigen GitHub-account, zodat zichtbaar is wie wat bijdroeg.

## Valkuilen

- PowerShell 5 zet met `Set-Content -Encoding utf8` een onzichtbaar BOM-teken vooraan een bestand. Voor Markdown geen probleem, voor `compose.yml`, scripts en Linux-configbestanden wel. Maak die in VS Code.
- Staat er toch een secret in Git: niet alleen verwijderen, maar het secret intrekken en vervangen (sectie 10).
