# 10 - De repo op de VM's (deploy keys)

> **In het kort:** hoe elke VM de private repo leest met een **read-only deploy key**, en waarom de repo in de gedeelde map `/opt` staat zodat elk teamlid met zijn eigen account kan bijwerken. Stap 1-3 (sleutel maken en in GitHub zetten) blijven geldig; stap 7 is de huidige werkwijze, stap 4-6 de eerste.
>
> | | |
> |---|---|
> | **Voorkennis** | [05](05-ssh-sleutels.md), [06](06-docker.md) |
> | **Kernbegrippen** | deploy key (read-only), `~/.ssh/config`, groep `pixelpeak`, setgid, standaard-ACL, `core.sharedRepository`, `safe.directory` |

## Wat

Elke VM krijgt een kopie (clone) van de hele repo en gebruikt alleen zijn eigen map (`edge01/`, `media01/`, `game01/`). De VM's lezen de private repo met een **deploy key**: een SSH-sleutel per VM met alleen leesrechten.

```
beheer-pc  --git push-->  GitHub  --git pull-->  media01 (gebruikt media01/)
                                  --git pull-->  edge01  (gebruikt edge01/)
                                  --git pull-->  game01  (gebruikt game01/)
```

Bestanden worden alleen op de beheer-pc bewerkt. Op de VM wordt niets gewijzigd behalve `.env`.

**Sinds 2026-12-08** staat de repo op elke VM in de gedeelde map `/opt/pixelpeak-enterprise-group4`, zodat elk teamlid met zijn eigen account kan bijwerken: zie [stap 7](#7-gedeelde-map-voor-het-team-opt---vanaf-2026-12-08). Stap 4-6 beschrijven de eerste werkwijze (repo in de thuismap).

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

| Stap | Status |
|---|---|
| 1-3: git, deploy key maken, in GitHub zetten | geldig |
| 4-6: config, clone en bijwerken in de **thuismap** | eerste werkwijze (2026-12-04), vervangen door stap 7 |
| 7: gedeelde map `/opt` | **huidige werkwijze** (2026-12-08) op de drie VM's |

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

### 6. Bijwerken na een wijziging (eerste werkwijze)

Huidige manier: zie [7d](#7d-dagelijks-gebruik).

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

### 7. Gedeelde map voor het team (`/opt`) - vanaf 2026-12-08

Stap 4-6 zetten de repo en de deploy key in de thuismap van één persoon. Dan kan alleen die persoon bijwerken: Ewoud kreeg op edge01 `Permission denied (publickey)`. Daarom staat de repo nu op elke VM in **`/opt/pixelpeak-enterprise-group4`**. Elk teamlid werkt met zijn **eigen account** via de groep `pixelpeak`; de deploy key hoort bij de **VM** en staat in `/etc/pixelpeak/deploy_key` (zelfde sleutel als in stap 2-3, in GitHub verandert niets).

```mermaid
flowchart LR
    K[kyell] --> G
    E[Ewoud] --> G
    G["groep pixelpeak"] -- "lezen + schrijven" --> R["/opt/pixelpeak-enterprise-group4"]
    G -- "mag sleutel lezen" --> S["/etc/pixelpeak/deploy_key<br/>(1 per VM)"]
    S -- "read-only deploy key" --> GH[(GitHub)]
```

| | Vroeger (uitleg 10) | Nu |
|---|---|---|
| Repo | `/home/kyell/pixelpeak-enterprise-group4` | `/opt/pixelpeak-enterprise-group4` |
| Deploy key | `/home/kyell/.ssh/deploy_pixelpeak` | `/etc/pixelpeak/deploy_key` |
| Wie kan pullen | alleen kyell | elk lid van `pixelpeak`, met eigen account |
| Sleutel in GitHub | read-only, per VM | ongewijzigd (zelfde sleutel) |

#### 7a. Groep en ACL-hulpmiddel

```bash
sudo apt install -y acl
sudo groupadd pixelpeak
sudo usermod -aG pixelpeak kyell
sudo usermod -aG pixelpeak Ewoud
```

| Onderdeel | Betekenis |
|---|---|
| `apt install -y acl` | tools voor uitgebreide rechten (`setfacl`, `getfacl`) |
| `groupadd pixelpeak` | maakt de teamgroep |
| `usermod -aG pixelpeak ...` | voegt een teamlid toe (`-a` = erbij, `-G` = groep) |

Daarna **uitloggen en opnieuw inloggen**: een nieuwe groep geldt pas in een nieuwe sessie. Controle: `id` toont `pixelpeak`.

#### 7b. Gedeelde sleutel en map

```bash
sudo install -d -m 750 -o root -g pixelpeak /etc/pixelpeak
sudo install -m 640 -o root -g pixelpeak ~/.ssh/deploy_pixelpeak /etc/pixelpeak/deploy_key
sudo install -d -m 2775 -o root -g pixelpeak /opt/pixelpeak-enterprise-group4
sudo setfacl -d -m g:pixelpeak:rwX /opt/pixelpeak-enterprise-group4
sudo git config --system --add safe.directory /opt/pixelpeak-enterprise-group4
```

| Onderdeel | Betekenis |
|---|---|
| `install -d -m 750 ... /etc/pixelpeak` | map voor de sleutel: root en de groep mogen erin, anderen niet |
| `install -m 640 ... deploy_key` | kopie van de deploy key: root schrijft, de groep leest |
| `-m 2775` | `2` = setgid (nieuwe bestanden krijgen groep `pixelpeak`), `775` = eigenaar en groep schrijven |
| `setfacl -d -m g:pixelpeak:rwX` | standaard-ACL: nieuwe bestanden en mappen blijven groep-schrijfbaar, ongeacht de umask van wie pullt (`X` = uitvoeren alleen op mappen) |
| `git config --system --add safe.directory` | Git weigert anders een repo die niet van de gebruiker is ("dubious ownership") |

SSH aanvaardt de sleutel ondanks rechten `640`: de controle op "te open" rechten geldt alleen voor sleutels die van de gebruiker zelf zijn; deze is van root.

#### 7c. Clonen (eigen account, zonder sudo)

```bash
git clone -c core.sharedRepository=group \
  -c core.sshCommand="ssh -i /etc/pixelpeak/deploy_key -o IdentitiesOnly=yes" \
  git@github.com:kyell182/pixelpeak-enterprise-group4.git /opt/pixelpeak-enterprise-group4
```

| Onderdeel | Betekenis |
|---|---|
| `-c core.sharedRepository=group` | Git maakt zijn interne bestanden (`.git`) groep-schrijfbaar |
| `-c core.sshCommand="ssh -i ..."` | deze repo gebruikt altijd de sleutel van de VM, voor wie er ook pullt |
| `-o IdentitiesOnly=yes` | probeer alleen die sleutel |
| `\` | het commando loopt door op de volgende regel |

Op media01 komt de `.env` erbij (alleen root, Compose draait met sudo):

```bash
sudo install -m 600 -o root -g root ~/pixelpeak-enterprise-group4/media01/.env /opt/pixelpeak-enterprise-group4/media01/.env
```

#### 7d. Dagelijks gebruik

```bash
git -C /opt/pixelpeak-enterprise-group4 pull
sudo machinectl shell dockersvc@ /bin/bash -lc 'cd /opt/pixelpeak-enterprise-group4/<vm> && docker compose up -d'
```

| Onderdeel | Betekenis |
|---|---|
| `git -C <map> pull` | bijwerken met je **eigen** account, **zonder** sudo (anders worden bestanden van root) |
| `machinectl shell dockersvc@ ...` | containers bijwerken via de rootless Docker (edge01, media01; uitleg [18](18-rootless-docker.md)); op game01: `cd ... && sudo docker compose up -d` |
| `docker compose up -d` | alleen wat veranderd is, wordt opnieuw gemaakt |

#### 7e. Containers overzetten (alleen media01)

Uitgevoerd toen media01 nog rootful Docker draaide (vandaar `sudo docker`); sinds uitleg [18](18-rootless-docker.md) is het rootless.

Compose noemt het project naar de **map**: zowel de oude als de nieuwe map heet `media01`, dus de volumes (`media01_authentik-db`, `media01_jellyfin-config`, ...) blijven dezelfde.

```mermaid
flowchart LR
    O["oude map<br/>~/pixelpeak-enterprise-group4/media01"] -- "1. back-up + down (zonder -v)" --> V[("volumes media01_*<br/>blijven bestaan")]
    V -- "2. up -d" --> N["nieuwe map<br/>/opt/pixelpeak-enterprise-group4/media01"]
```

```bash
cd ~/pixelpeak-enterprise-group4/media01
sudo docker compose exec -T postgresql pg_dump -U authentik authentik | gzip > ~/authentik-backup-2026-12-08.sql.gz
sudo docker compose down
cd /opt/pixelpeak-enterprise-group4/media01
sudo docker compose up -d
sudo docker volume ls
```

| Onderdeel | Betekenis |
|---|---|
| `compose exec -T postgresql pg_dump ...` | back-up van de Authentik-database vooraf (`-T` = geen terminal, nodig om door te sturen) |
| `\| gzip > ~/...sql.gz` | gecomprimeerd in de thuismap; bevat wachtwoord-hashes, **nooit in Git**, na controle verwijderen |
| `docker compose down` | stopt en verwijdert de containers, **niet** de volumes |
| `down -v` | zou ook de volumes wissen: **nooit** gebruiken bij een verhuis |
| `docker compose up -d` | start dezelfde diensten vanuit de nieuwe map |
| `docker volume ls` | moet dezelfde volumenamen tonen, geen nieuwe |

#### Resultaten gedeelde map

| VM | Datum | Resultaat |
|---|---|---|
| edge01 | 2026-12-08 | clone OK; rechten, ACL en `sharedRepository` OK; pull als kyell OK. Pull als Ewoud OK (2026-12-08, na opnieuw inloggen; eerst `FETCH_HEAD: Permission denied` omdat de sessie de groep nog niet kende). Persoonlijke sleutel Ewoud verwijderd |
| media01 | 2026-12-08 | clone OK, rechten/ACL OK, `.env` gekopieerd (root, 600, identiek); containers overgezet: `down` in de oude map (zonder `-v`), `up -d` in `/opt/.../media01`; dezelfde 4 volumes `media01_*`; alle 6 containers `healthy`; join-page `200`; mount join-page wijst naar `/opt/.../media01/join-page/site`. Pull als Ewoud OK (2026-12-08; eerste poging botste met een gelijktijdige pull van kyell: git stopte zonder iets te wijzigen) |
| game01 | 2026-12-08 | clone OK (Ewoud); `drwxrwsr-x+ root pixelpeak`, `default:group:pixelpeak:rwx`; pull als Ewoud OK; `push --dry-run` geweigerd (read only). Oude clone + sleutel in /home/Ewoud: opruimen te bevestigen. Pull als kyell: te testen |

Nog te doen na de verhuis (edge01 en media01): oude kopie `~/pixelpeak-enterprise-group4`, persoonlijke kopie van de deploy key (`~/.ssh/deploy_pixelpeak*`) en het `github.com`-blok in `~/.ssh/config` verwijderen; op media01 ook een eventuele database-back-up. Daarna `git -C /opt/pixelpeak-enterprise-group4 pull` opnieuw testen. Ewoud test pull met eigen account.

## Waarom

- **Hele repo, eigen map**: eenvoudig en overzichtelijk; elke VM heeft dezelfde versie van alles, maar start alleen zijn eigen `compose.yml`.
- **Deploy key met alleen leesrechten**: wordt een VM gehackt, dan kan de aanvaller de repo niet aanpassen.
- **Eén sleutel per VM**: de toegang van één VM kan ingetrokken worden zonder de andere te storen. GitHub laat een deploy key ook maar voor één repo toe. Sinds stap 7 hoort de sleutel bij de VM (`/etc/pixelpeak/deploy_key`), niet bij een persoon: geen tweede sleutel per teamlid nodig.
- **Geen persoonlijke sleutel of token op de VM**: de VM heeft geen toegang tot onze andere repo's of ons GitHub-account.
- **Secrets niet in Git**: `.env` wordt op de VM zelf gemaakt. Een clone bevat dus nooit wachtwoorden.
- **Alles via Git**: precies zichtbaar welke config op een VM staat; goed voor reproduceerbaarheid en het procesdossier.
- **Gedeelde map `/opt` (stap 7)**: met de repo in één thuismap kan het andere teamlid niet bijwerken. In `/opt` hoort ze bij geen enkele persoon.
- **Eigen accounts + groep**: elke actie gebeurt onder de eigen naam (sudo-log); geen gedeeld account.
- **Sleutel hoort bij de VM**: de deploy key geeft de VM leesrechten, niet een persoon; ze blijft werken als iemand vertrekt.
- **setgid + standaard-ACL**: zonder deze twee maakt een `git pull` van de ene persoon bestanden die de andere niet kan overschrijven.

## Controle

| Test                                          | Verwacht                                                                 |
| --------------------------------------------- | ------------------------------------------------------------------------ |
| `ssh -T git@github.com` op de VM              | sleutel succesvol aangemeld                                              |
| `git -C /opt/pixelpeak-enterprise-group4 status` | "working tree clean": niets lokaal gewijzigd (behalve genegeerde `.env`) |
| GitHub -> Settings -> Deploy keys             | één read-only sleutel per VM (titel = naam van de VM)                    |
| Status | edge01: clone werkt (2026-12-04); game01: clone werkt, push geweigerd (2026-12-07) |
| `ls -ld /opt/pixelpeak-enterprise-group4` | `drwxrwsr-x+ ... root pixelpeak` (`s` = setgid, `+` = ACL) |
| `getfacl -p /opt/pixelpeak-enterprise-group4 \| grep default` | `default:group:pixelpeak:rwx` |
| `git -C /opt/pixelpeak-enterprise-group4 pull` (elk teamlid, zonder sudo) | `Already up to date.` |

## Valkuilen

- `Permission denied (publickey)` bij `ssh -T git@github.com`: meestal ontbreekt `~/.ssh/config`, waardoor SSH de deploy key niet gebruikt. Overkwam ons op edge01 (2026-12-04); opgelost door het bestand aan te maken met `cat > ~/.ssh/config <<'EOF' ... EOF`.
- Op de VM bestanden wijzigen en dan `git pull`: dan krijg je conflicten. Wijzigingen altijd op de beheer-pc doen.
- Een deploy key **zonder** "Allow write access" kan niet pushen; dat is de bedoeling.
- Bij het opruimen na de opdracht: de deploy keys op GitHub verwijderen.
- Alleen een deel van de repo op een VM is mogelijk met `git sparse-checkout`, maar voor deze opdracht niet nodig.
- Stap 7: na `usermod -aG` niet opnieuw ingelogd -> `Permission denied` op `/etc/pixelpeak/deploy_key`.
- Stap 7: `git pull` met `sudo` -> bestanden worden van root. Altijd **zonder** sudo pullen.
- Stap 7: het `.env`-commando geldt alleen voor media01; op edge01 bestaat `media01/.env` niet.
