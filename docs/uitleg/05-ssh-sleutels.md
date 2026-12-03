# 05 - SSH met sleutels

## Wat

Inloggen op edge01 met een SSH-sleutel in plaats van een wachtwoord. Elk teamlid heeft een eigen sleutel en een eigen account.

## Hoe

Alles hieronder gebeurt in PowerShell op de **eigen pc**, niet op de VM.

### 1. Kijken of er al een sleutel is

```powershell
Test-Path $env:USERPROFILE\.ssh\id_ed25519.pub
```

| Onderdeel              | Betekenis                                             |
| ---------------------- | ----------------------------------------------------- |
| `Test-Path`            | kijkt of een bestand bestaat; geeft `True` of `False` |
| `$env:USERPROFILE`     | je gebruikersmap, bv. `C:\Users\kyell`                |
| `\.ssh\id_ed25519.pub` | standaardplaats van de publieke sleutel               |

### 2. Een sleutelpaar maken (alleen als er nog geen is)

```powershell
ssh-keygen -t ed25519 -C "kyell pixelpeak"
```

| Onderdeel    | Betekenis                                                       |
| ------------ | --------------------------------------------------------------- |
| `ssh-keygen` | maakt een sleutelpaar: een privésleutel en een publieke sleutel |
| `-t ed25519` | type sleutel: Ed25519, modern, kort en veilig                   |
| `-C "..."`   | commentaar: label om te zien van wie de sleutel is              |

Standaardlocatie bevestigen met Enter en een wachtwoordzin kiezen (bewaard in de wachtwoordmanager).

| Bestand          | Wat              | Delen?                                |
| ---------------- | ---------------- | ------------------------------------- |
| `id_ed25519`     | privésleutel     | **nooit**, blijft op de eigen pc      |
| `id_ed25519.pub` | publieke sleutel | mag gedeeld worden, komt op de server |

### 3. Publieke sleutel op edge01 zetten

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | ssh kyell@10.20.27.131 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

| Onderdeel                       | Betekenis                                                                      |
| ------------------------------- | ------------------------------------------------------------------------------ |
| `Get-Content ...pub`            | lees de **publieke** sleutel                                                   |
| `\|`                            | stuur die tekst door naar het volgende commando                                |
| `ssh kyell@10.20.27.131 "..."`  | log in op edge01 en voer daar uit wat tussen aanhalingstekens staat            |
| `mkdir -p ~/.ssh`               | maak de map `.ssh` in de thuismap; `-p` = geen fout als ze al bestaat          |
| `&&`                            | volgende stap alleen als de vorige lukte                                       |
| `chmod 700 ~/.ssh`              | alleen de eigenaar mag de map lezen, schrijven en openen                       |
| `cat >> ~/.ssh/authorized_keys` | voeg de ontvangen sleutel toe aan het einde van het bestand (`>>` = toevoegen) |
| `chmod 600 ...`                 | alleen de eigenaar mag het bestand lezen en schrijven                          |

Hierbij wordt nog één keer het wachtwoord van de VM gevraagd.

### 4. Testen

```powershell
ssh kyell@10.20.27.131
```

Er wordt geen VM-wachtwoord meer gevraagd (hoogstens de wachtwoordzin van de sleutel).

## Waarom

- **De opdracht vraagt SSH-sleutels voor beheer** (sectie 6.1).
- **Veiliger dan wachtwoorden**: een sleutel kan niet geraden of gebruteforced worden, en de privésleutel verlaat de eigen pc nooit. De server krijgt alleen het publieke deel.
- **Eigen sleutel per persoon**: zo is zichtbaar wie inlogde, en kan één persoon toegang verliezen zonder dat de anderen iets moeten aanpassen.
- **Strikte rechten (700/600)**: SSH weigert een sleutel als anderen het bestand kunnen lezen of wijzigen.
- **SSH valt niet onder Authentik**: Authentik beveiligt de webdiensten; SSH blijft beveiligd met Linux-accounts en sleutels (sectie 6.4).

## Controle

| Test                     | Verwacht                      |
| ------------------------ | ----------------------------- |
| `ssh kyell@10.20.27.131` | inloggen zonder VM-wachtwoord |
| Status                   | werkt voor kyell (2026-12-03) |

## Valkuilen

- Nooit het bestand **zonder** `.pub` doorsturen, in Git zetten of in een screenshot tonen.
- Inloggen met wachtwoord pas uitzetten als **elk** teamlid met een sleutel binnen kan, anders sluit je iemand buiten. Houd een Proxmox-console open als reserve.
