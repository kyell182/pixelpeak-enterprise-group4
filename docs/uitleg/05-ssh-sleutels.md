# 05 - SSH met sleutels

> **In het kort:** we loggen in met een sleutelpaar in plaats van een wachtwoord. Hier staat ook hoe we accounts maakten voor elkaar (met een tijdelijk wachtwoord) en hoe we de publieke sleutel van de docent plaatsten.
>
> | | |
> |---|---|
> | **Voorkennis** | [04](04-edge01-netwerk-dns-tijd.md) |
> | **Kernbegrippen** | privé- en publieke sleutel, `authorized_keys`, ed25519, `chage -d 0`, groep `sudo`, vingerafdruk |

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

### 7. Publieke sleutel van iemand anders toevoegen (docent)

De docent bezorgde zijn **publieke** ed25519-sleutel. Die zet je in `authorized_keys` van het account `docent`, op elke VM (edge01, media01, later game01).

```mermaid
sequenceDiagram
    participant D as Docent (pc)
    participant V as VM (sshd)
    Note over V: /home/docent/.ssh/authorized_keys<br/>bevat publieke sleutel
    D->>V: ssh docent@VM
    V->>D: uitdaging (random data)
    D->>V: handtekening met privésleutel
    V->>V: controle met publieke sleutel
    V-->>D: ingelogd, geen wachtwoord nodig
```

Eerst controleren dat het echt een publieke sleutel is: één regel die begint met `ssh-ed25519 AAAA...`. Staat er `-----BEGIN ... PRIVATE KEY-----`, dan is het de privésleutel: niet gebruiken en de docent verwittigen.

```bash
sudo install -d -m 700 -o docent -g docent /home/docent/.ssh
echo 'ssh-ed25519 AAAA...rest...van...de...sleutel commentaar' | sudo tee -a /home/docent/.ssh/authorized_keys
sudo chown docent:docent /home/docent/.ssh/authorized_keys
sudo chmod 600 /home/docent/.ssh/authorized_keys
sudo ssh-keygen -lf /home/docent/.ssh/authorized_keys
```

| Onderdeel | Betekenis |
|---|---|
| `sudo install -d` | maak een map aan (`-d` = directory), ook als ze al bestaat |
| `-m 700` | rechten: alleen de eigenaar mag lezen/schrijven/openen; sshd weigert te open mappen |
| `-o docent -g docent` | eigenaar en groep worden `docent`, niet root |
| `echo '...'` | de publieke sleutel als tekst; tussen enkele aanhalingstekens zodat de shell niets aanpast |
| `\|` | stuurt die tekst door naar het volgende commando |
| `sudo tee -a` | schrijft de tekst als root in het bestand; `-a` = achteraan toevoegen in plaats van overschrijven |
| `chown docent:docent` | het bestand is van `docent` (door `sudo tee` werd het eerst van root) |
| `chmod 600` | alleen de eigenaar mag het lezen en schrijven |
| `ssh-keygen -lf` | toont de vingerafdruk (`-l`) van de sleutels in het bestand (`-f`): aantal bits, SHA256-hash, commentaar, type |

**Controle:** de uitvoer van `ssh-keygen -lf` toont `256 SHA256:... (ED25519)`. 256 bits is normaal voor ed25519: dat is elliptische-curvecryptografie, even sterk als RSA van ongeveer 3072 bits, met een veel kortere sleutel. Vergelijk de vingerafdruk met de docent als je zeker wil zijn dat de sleutel onderweg niet veranderd is.

**Waarom niet in Git:** een publieke sleutel is geen geheim, maar hoort niet in de repo: ze is persoonlijk en heeft daar geen functie. De documentatie vermeldt alleen *dat* ze is toegevoegd.

### 8. Inloggen met een wachtwoord uitzetten (2026-12-11, alle drie de VM's)

Zodra iedereen (kyell, Ewoud en de docent) op elke VM een sleutel had, hebben we wachtwoordlogin over SSH uitgezet. Per VM, met een tweede SSH-sessie open als vangnet:

```bash
sudo sh -c 'for f in /home/*/.ssh/authorized_keys; do echo "$f: $(grep -c "^ssh-" "$f") sleutel(s)"; done'
sudo tee /etc/ssh/sshd_config.d/10-pixelpeak-hardening.conf >/dev/null <<'EOF'
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
EOF
sudo sshd -t && sudo systemctl reload ssh
sudo sshd -T | grep -Ei '^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin)'
```

| Onderdeel | Betekenis |
|---|---|
| `for f in /home/*/.ssh/authorized_keys` | eerst tellen: heeft elke gebruiker minstens één sleutel? Zo niet, niet verder (anders buitengesloten) |
| `sshd_config.d/10-...conf` | eigen bestand; sshd leest de map alfabetisch en de **eerste** waarde wint, dus `10-` gaat vóór een eventuele `50-cloud-init.conf` |
| `PasswordAuthentication no` | geen wachtwoordlogin meer |
| `KbdInteractiveAuthentication no` | ook geen "toetsenbord-interactieve" omweg naar een wachtwoord |
| `PermitRootLogin no` | root mag nooit rechtstreeks inloggen |
| `sshd -t` | configuratie controleren; alleen als ze klopt volgt de reload |
| `systemctl reload ssh` | nieuwe instellingen laden; open sessies blijven werken |
| `sshd -T` | de instellingen die echt gelden |

Test vanaf de laptop, in een nieuw venster:

```powershell
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password kyell@edge01
ssh kyell@edge01
```

| Onderdeel | Betekenis |
|---|---|
| `-o PubkeyAuthentication=no` | doe alsof je geen sleutel hebt |
| `-o PreferredAuthentications=password` | probeer alleen een wachtwoord |

Resultaat op edge01, media01 en game01: de eerste geeft `Permission denied (publickey)` (de server biedt geen wachtwoord meer aan), de tweede werkt met de sleutel. Het wachtwoord van een account blijft nodig voor `sudo` en voor de Proxmox-console.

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
| Status                   | kyell en Ewoud met sleutel op edge01, media01 en game01; docent met ed25519-sleutel op edge01 en media01 (2026-12-07), game01 door Ewoud |

## Valkuilen

- Nooit het bestand **zonder** `.pub` doorsturen, in Git zetten of in een screenshot tonen.
- Het tijdelijke wachtwoord nooit in Git, de docs of een screenshot.
- Inloggen met wachtwoord pas uitzetten als **elk** teamlid met een sleutel binnen kan, anders sluit je iemand buiten. Houd een Proxmox-console open als reserve.
