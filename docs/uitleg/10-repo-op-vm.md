# 10 - De repo op de VM's (deploy keys)

## Wat

Elke VM krijgt een kopie (clone) van de hele repo en gebruikt alleen zijn eigen map (`edge01/`, `media01/`, `game01/`). De VM's lezen de private repo met een **deploy key**: een SSH-sleutel per VM met alleen leesrechten.

```
beheer-pc  --git push-->  GitHub  --git pull-->  media01 (gebruikt media01/)
                                  --git pull-->  edge01  (gebruikt edge01/)
                                  --git pull-->  game01  (gebruikt game01/)
```

Bestanden worden alleen op de beheer-pc bewerkt. Op de VM wordt niets gewijzigd behalve `.env`.

### Schema

```mermaid
flowchart LR
    PC["Beheer-pc<br/>(bewerken)"] -- "git push" --> GH[("GitHub<br/>private repo")]
    GH -- "git pull<br/>deploy key edge01 (read-only)" --> E["edge01<br/>gebruikt edge01/"]
    GH -- "git pull<br/>deploy key media01 (read-only)" --> M["media01<br/>gebruikt media01/"]
    GH -- "git pull<br/>deploy key game01 (read-only)" --> G["game01<br/>gebruikt game01/"]
```

## Hoe

Eenmalig per VM. Voorbeeld voor media01; voor andere VM's de naam aanpassen.

### 1. Git installeren

```bash
sudo apt install -y git
```

| Onderdeel        | Betekenis                                                 |
| ---------------- | --------------------------------------------------------- |
| `apt install -y` | pakket installeren, automatisch "ja" antwoorden           |
| `git`            | versiebeheer: nodig om de repo te clonen en bij te werken |

### 2. Deploy key maken (op de VM)

```bash
ssh-keygen -t ed25519 -C "deploy media01" -f ~/.ssh/deploy_pixelpeak -N ""
```

| Onderdeel                    | Betekenis                                                         |
| ---------------------------- | ----------------------------------------------------------------- |
| `ssh-keygen`                 | maakt een sleutelpaar                                             |
| `-t ed25519`                 | type sleutel: modern en veilig                                    |
| `-C "deploy media01"`        | label, zodat op GitHub zichtbaar is bij welke VM de sleutel hoort |
| `-f ~/.ssh/deploy_pixelpeak` | bestandsnaam van de sleutel, apart van andere sleutels            |
| `-N ""`                      | geen wachtwoordzin, zodat `git pull` zonder vragen werkt          |

### 3. Publieke sleutel op GitHub zetten

```bash
cat ~/.ssh/deploy_pixelpeak.pub
```

| Onderdeel | Betekenis                                    |
| --------- | -------------------------------------------- |
| `cat`     | toon de inhoud van het bestand               |
| `.pub`    | de **publieke** sleutel; die mag naar GitHub |

Op GitHub: repo -> **Settings -> Deploy keys -> Add deploy key**

- Title: `media01`
- Key: de uitvoer van hierboven
- **Allow write access: uit**

### 4. SSH vertellen welke sleutel bij GitHub hoort

```bash
nano ~/.ssh/config
```

| Onderdeel       | Betekenis                                         |
| --------------- | ------------------------------------------------- |
| `nano`          | teksteditor                                       |
| `~/.ssh/config` | persoonlijk instellingenbestand van de SSH-client |

Inhoud:

```
Host github.com
    IdentityFile ~/.ssh/deploy_pixelpeak
    IdentitiesOnly yes
```

| Regel                | Betekenis                                             |
| -------------------- | ----------------------------------------------------- |
| `Host github.com`    | deze instellingen gelden voor verbindingen met GitHub |
| `IdentityFile ...`   | gebruik deze sleutel                                  |
| `IdentitiesOnly yes` | probeer geen andere sleutels                          |

```bash
chmod 600 ~/.ssh/config
ssh -T git@github.com
```

| Onderdeel               | Betekenis                                                  |
| ----------------------- | ---------------------------------------------------------- |
| `chmod 600`             | alleen de eigenaar mag het bestand lezen en schrijven      |
| `ssh -T git@github.com` | test de verbinding met GitHub; `-T` = geen terminal openen |

Verwacht: een melding dat de sleutel succesvol is aangemeld. De eerste keer `yes` antwoorden op de vraag over de vingerafdruk van GitHub.

### 5. Clonen

```bash
cd ~
git clone git@github.com:kyell182/pixelpeak-enterprise-group4.git
cd pixelpeak-enterprise-group4/media01
```

| Onderdeel            | Betekenis                                                      |
| -------------------- | -------------------------------------------------------------- |
| `cd ~`               | ga naar de eigen thuismap                                      |
| `git clone <adres>`  | haal een volledige kopie van de repo binnen                    |
| `git@github.com:...` | via SSH, dus met de deploy key; geen wachtwoord of token nodig |
| `cd .../media01`     | ga naar de map van deze VM                                     |

### 6. Bijwerken na een wijziging

Op de beheer-pc:

```powershell
git push
```

| Onderdeel  | Betekenis                           |
| ---------- | ----------------------------------- |
| `git push` | stuur de lokale commits naar GitHub |

Op de VM:

```bash
cd ~/pixelpeak-enterprise-group4
git pull
cd media01
sudo docker compose up -d
```

| Onderdeel              | Betekenis                                                             |
| ---------------------- | --------------------------------------------------------------------- |
| `git pull`             | haal de nieuwste versie van GitHub binnen                             |
| `docker compose up -d` | pas de containers aan; alleen wat veranderd is, wordt opnieuw gemaakt |

## Waarom

- **Hele repo, eigen map**: eenvoudig en overzichtelijk; elke VM heeft dezelfde versie van alles, maar start alleen zijn eigen `compose.yml`.
- **Deploy key met alleen leesrechten**: wordt een VM gehackt, dan kan de aanvaller de repo niet aanpassen.
- **Eén sleutel per VM per beheerder**: de toegang van één VM (of één beheerder op een VM) kan ingetrokken worden zonder de andere te storen. GitHub laat een deploy key ook maar voor één repo toe. Op edge01 hebben Kyell (`edge01`) en Ewoud (`edge01-Ewoud`, 2026-12-08) elk een eigen clone met een eigen sleutel: een privésleutel wordt nooit gedeeld. Afspraak: de stack van edge01 start alleen vanuit de clone van Ewoud (zelfde Compose-projectnaam `edge01` in beide clones).
- **Geen persoonlijke sleutel of token op de VM**: de VM heeft geen toegang tot onze andere repo's of ons GitHub-account.
- **Secrets niet in Git**: `.env` wordt op de VM zelf gemaakt. Een clone bevat dus nooit wachtwoorden.
- **Alles via Git**: precies zichtbaar welke config op een VM staat; goed voor reproduceerbaarheid en het procesdossier.

## Controle

| Test                                          | Verwacht                                                                 |
| --------------------------------------------- | ------------------------------------------------------------------------ |
| `ssh -T git@github.com` op de VM              | sleutel succesvol aangemeld                                              |
| `git -C ~/pixelpeak-enterprise-group4 status` | "working tree clean": niets lokaal gewijzigd (behalve genegeerde `.env`) |
| GitHub -> Settings -> Deploy keys             | één read-only sleutel per VM per beheerder (titel = VM, eventueel `-naam`) |
| Status | edge01: clone werkt (2026-12-04); game01: clone werkt, push geweigerd (2026-12-07) |

## Valkuilen

- `Permission denied (publickey)` bij `ssh -T git@github.com`: meestal ontbreekt `~/.ssh/config`, waardoor SSH de deploy key niet gebruikt. Overkwam ons op edge01 (2026-12-04); opgelost door het bestand aan te maken met `cat > ~/.ssh/config <<'EOF' ... EOF`.
- Op de VM bestanden wijzigen en dan `git pull`: dan krijg je conflicten. Wijzigingen altijd op de beheer-pc doen.
- Een deploy key **zonder** "Allow write access" kan niet pushen; dat is de bedoeling.
- Bij het opruimen na de opdracht: de deploy keys op GitHub verwijderen.
- Alleen een deel van de repo op een VM is mogelijk met `git sparse-checkout`, maar voor deze opdracht niet nodig.
