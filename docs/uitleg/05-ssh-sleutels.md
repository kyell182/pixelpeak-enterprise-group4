# 05 - SSH met sleutels

## Wat

Inloggen op edge01 met een SSH-sleutel in plaats van een wachtwoord. Elk teamlid heeft een eigen sleutel en een eigen account.

### Schema

```mermaid
flowchart LR
    subgraph PC["Beheer-pc (blijft hier)"]
        PRIV["id_ed25519<br/>privésleutel"]
        PUB["id_ed25519.pub<br/>publieke sleutel"]
    end
    subgraph VM["VM (edge01, media01, ...)"]
        AK["~/.ssh/authorized_keys"]
    end
    PUB -- "één keer kopiëren" --> AK
    PRIV -. "bewijst bij elke login<br/>dat jij de eigenaar bent" .-> AK
```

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

### 5. Account voor een teamlid aanmaken (tijdelijk wachtwoord)

Zo kan een teamlid zelf zijn sleutel toevoegen, zonder dat iemand anders zijn publieke sleutel moet doorgeven. Uitvoeren op elke VM (edge01, media01, game01) door iemand die al beheerder is.

```bash
sudo adduser collega
```

| Onderdeel | Betekenis                                                     |
| --------- | ------------------------------------------------------------- |
| `adduser` | maakt een nieuwe gebruiker aan, met thuismap en wachtwoord    |
| `collega` | gebruikersnaam van het teamlid (kleine letters, geen spaties) |

Kies een **tijdelijk** wachtwoord. Naam, telefoon enzovoort mogen leeg blijven (Enter).

```bash
sudo usermod -aG sudo collega
```

| Onderdeel | Betekenis                                                        |
| --------- | ---------------------------------------------------------------- |
| `usermod` | wijzigt een bestaande gebruiker                                  |
| `-a`      | append: toevoegen, zonder de andere groepen te verwijderen       |
| `-G sudo` | aan de groep `sudo`, zodat de gebruiker beheerderstaken mag doen |

```bash
sudo chage -d 0 collega
```

| Onderdeel | Betekenis                                                                |
| --------- | ------------------------------------------------------------------------ |
| `chage`   | beheert wanneer een wachtwoord verloopt                                  |
| `-d 0`    | zet "laatst gewijzigd" op dag 0, zodat het wachtwoord meteen verlopen is |

Gevolg: bij de eerste login **moet** het teamlid een eigen nieuw wachtwoord kiezen. De beheerder die het account maakte, kent het definitieve wachtwoord dus niet.

```bash
id collega
sudo chage -l collega
```

| Onderdeel    | Betekenis                                                                                    |
| ------------ | -------------------------------------------------------------------------------------------- |
| `id collega` | toont de groepen van de gebruiker; `sudo` moet erbij staan                                   |
| `chage -l`   | toont de wachtwoordinstellingen; "Last password change" moet "password must be changed" zijn |

**Daarna doet het teamlid zelf:**

1. `ssh collega@<IP van de VM>` met het tijdelijke wachtwoord;
2. een eigen nieuw wachtwoord kiezen (wordt automatisch gevraagd);
3. de eigen publieke sleutel toevoegen met stap 3 hierboven (met de eigen gebruikersnaam);
4. testen dat inloggen zonder wachtwoord werkt.

**Het tijdelijke wachtwoord veilig bezorgen:** niet via gewone chat of mail, maar bv. met een Bitwarden Send met vervaldatum en maximaal één keer bekijken.

### 6. Accounts en beheerders controleren

Handig om na te kijken wie toegang heeft, bv. na het aanmaken of verwijderen van een account. Uitvoeren op elke VM.

**Alle gewone gebruikers:**

```bash
awk -F: '$3 >= 1000 && $3 < 65534 {print $1}' /etc/passwd
```

| Onderdeel                  | Betekenis                                                                                                                |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `/etc/passwd`              | bestand met alle accounts op het systeem, één per regel                                                                  |
| `awk`                      | programma om tekst per regel en per kolom te verwerken                                                                   |
| `-F:`                      | de kolommen worden gescheiden door `:`                                                                                   |
| `$3 >= 1000 && $3 < 65534` | kolom 3 is het gebruikers-ID (UID); gewone gebruikers krijgen een UID vanaf 1000, 65534 is het speciale account `nobody` |
| `{print $1}`               | toon kolom 1: de gebruikersnaam                                                                                          |

Verwacht: alleen de accounts van teamleden (en eventueel `docent`), geen gedeelde accounts.

**Wie beheerder mag zijn (sudo):**

```bash
getent group sudo
```

| Onderdeel      | Betekenis                                                                                           |
| -------------- | --------------------------------------------------------------------------------------------------- |
| `getent group` | toon de gegevens van een groep                                                                      |
| `sudo`         | de groep waarvan de leden `sudo` mogen gebruiken; de leden staan achteraan, gescheiden door komma's |

Voorbeelduitvoer: `sudo:x:27:kyell,collega` (27 is het groeps-ID).

Verwacht: alleen IT-beheerders. Gewone media-users en playtesters hebben geen account op de VM's (sectie 6.1).

## Waarom

- **De opdracht vraagt SSH-sleutels voor beheer** (sectie 6.1).
- **Veiliger dan wachtwoorden**: een sleutel kan niet geraden of gebruteforced worden, en de privésleutel verlaat de eigen pc nooit. De server krijgt alleen het publieke deel.
- **Eigen sleutel per persoon**: zo is zichtbaar wie inlogde, en kan één persoon toegang verliezen zonder dat de anderen iets moeten aanpassen.
- **Strikte rechten (700/600)**: SSH weigert een sleutel als anderen het bestand kunnen lezen of wijzigen.
- **Tijdelijk wachtwoord dat meteen verloopt**: zo kan het teamlid zelfstandig verder, en blijft zijn definitieve wachtwoord van hem alleen. Er wordt nooit een account gedeeld.
- **SSH valt niet onder Authentik**: Authentik beveiligt de webdiensten; SSH blijft beveiligd met Linux-accounts en sleutels (sectie 6.4).

## Controle

| Test                     | Verwacht                      |
| ------------------------ | ----------------------------- |
| `ssh kyell@10.20.27.131` | inloggen zonder VM-wachtwoord |
| Status                   | werkt voor kyell (2026-12-03) |

## Valkuilen

- Nooit het bestand **zonder** `.pub` doorsturen, in Git zetten of in een screenshot tonen.
- Het tijdelijke wachtwoord nooit in Git, de docs of een screenshot.
- Inloggen met wachtwoord pas uitzetten als **elk** teamlid met een sleutel binnen kan, anders sluit je iemand buiten. Houd een Proxmox-console open als reserve.
