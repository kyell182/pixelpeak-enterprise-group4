# 06 - Docker en Compose

> **In het kort:** Docker Engine en Compose v2 installeren uit de officiële, ondertekende Docker-repository, en waarom we gebruikers **niet** in de groep `docker` zetten.
>
> | | |
> |---|---|
> | **Voorkennis** | [05](05-ssh-sleutels.md) |
> | **Kernbegrippen** | apt-repository, GPG-sleutel (`signed-by`), Docker Engine, Compose v2, groep `docker` = root |

## Wat

Docker Engine en Docker Compose v2 geïnstalleerd op edge01 via de officiële Docker-repository. Dezelfde stappen volgen later op media01 en game01.

| VM      | Docker Engine | Compose | Datum      |
| ------- | ------------- | ------- | ---------- |
| edge01  | 29.10.1       | v5.8.1  | 2026-12-04 |
| media01 |               |         |            |
| game01  | 29.10.1       | v5.8.1  | 2026-12-07 |

## Hoe

### 1. Hulppakketten

```bash
sudo apt install -y ca-certificates curl
```

| Onderdeel         | Betekenis                                            |
| ----------------- | ---------------------------------------------------- |
| `sudo`            | als beheerder uitvoeren                              |
| `apt install -y`  | pakketten installeren, automatisch "ja" antwoorden   |
| `ca-certificates` | certificaten om HTTPS-sites te kunnen vertrouwen     |
| `curl`            | programma om bestanden te downloaden via de terminal |

### 2. Handtekeningsleutel van Docker

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
```

| Onderdeel           | Betekenis                                              |
| ------------------- | ------------------------------------------------------ |
| `install -d`        | maak een map aan (`-d` = directory)                    |
| `-m 0755`           | rechten: iedereen mag lezen, alleen root mag schrijven |
| `/etc/apt/keyrings` | map waar apt de sleutels van externe repo's bewaart    |
| `curl`              | download                                               |
| `-f`                | stop met een fout als de server een fout geeft         |
| `-s` / `-S`         | stil, maar toon wel foutmeldingen                      |
| `-L`                | volg doorverwijzingen                                  |
| `-o ...docker.asc`  | bewaar de download in dit bestand                      |

### 3. Docker-repository toevoegen

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list
```

| Onderdeel                   | Betekenis                                                                  |
| --------------------------- | -------------------------------------------------------------------------- |
| `deb <url> <versie> stable` | regel die apt vertelt waar het Docker-pakketten vindt                      |
| `$( ... )`                  | voer het commando binnen de haakjes uit en zet het resultaat op die plaats |
| `dpkg --print-architecture` | geeft de processorarchitectuur (`amd64`)                                   |
| `signed-by=...`             | alleen pakketten aanvaarden die met de Docker-sleutel ondertekend zijn     |
| `. /etc/os-release`         | lees de systeeminfo in                                                     |
| `echo "$VERSION_CODENAME"`  | geeft de Debian-versienaam (`trixie`)                                      |
| `\| sudo tee <bestand>`     | schrijf de regel als beheerder naar een apart repo-bestand                 |

### 4. Installeren

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

| Pakket                  | Wat                                                        |
| ----------------------- | ---------------------------------------------------------- |
| `apt update`            | lijst met pakketten opnieuw ophalen, nu ook die van Docker |
| `docker-ce`             | de Docker Engine (achtergronddienst)                       |
| `docker-ce-cli`         | het `docker`-commando                                      |
| `containerd.io`         | de runtime die de containers echt draait                   |
| `docker-buildx-plugin`  | om images te bouwen                                        |
| `docker-compose-plugin` | Compose v2 (`docker compose`)                              |

### 5. Controleren

```bash
sudo docker version
sudo docker compose version
sudo docker run --rm hello-world
```

| Onderdeel                | Betekenis                                                                   |
| ------------------------ | --------------------------------------------------------------------------- |
| `docker version`         | versie van client én engine; als de engine ontbreekt, draait de dienst niet |
| `docker compose version` | versie van Compose v2                                                       |
| `docker run`             | download een image (indien nodig) en start er een container van             |
| `--rm`                   | verwijder de container meteen nadat hij stopt                               |
| `hello-world`            | officieel mini-testimage dat een bericht toont en stopt                     |

### 6. Testimage opruimen

```bash
sudo docker image rm hello-world
```

| Onderdeel         | Betekenis                         |
| ----------------- | --------------------------------- |
| `docker image rm` | verwijder een image van de schijf |

## Waarom

- **Officiële Docker-repo in plaats van het Debian-pakket `docker.io`**: recentere versies en Compose v2 als plugin. De opdracht vraagt een reproduceerbare installatiemethode (sectie 6.2); deze stappen zijn exact te herhalen op elke VM.
- **Ondertekende repo (`signed-by`)**: apt installeert alleen pakketten die echt van Docker komen.
- **Compose v2**: verplicht; alle diensten draaien via `compose.yml`, niet met losse `docker run`-commando's.
- **Gebruiker niet in de groep `docker`**: wie in die groep zit, heeft in feite root-rechten. We gebruikten daarom `sudo docker`, zodat beheer via sudo blijft lopen en in de logs zichtbaar is.
- **Nog een stap verder: rootless Docker** (sinds 2026-12-08 op edge01 en media01). De daemon draait daar niet meer als root maar als het dienstaccount `dockersvc`. Docker-commando's voer je op die VM's uit via `sudo machinectl shell dockersvc@`, zonder `sudo docker`. Zie uitleg [18](18-rootless-docker.md). Deze installatie blijft wel de basis: rootless gebruikt dezelfde pakketten.

## Valkuilen

- `hello-world` gebruikt de tag `latest`. Voor een test is dat oké; in onze echte `compose.yml`-bestanden gebruiken we altijd een vaste versie.
- Docker past zelf firewallregels (iptables/nftables) aan. Een gepubliceerde containerpoort kan daardoor een host-firewall omzeilen. Bij het instellen van de firewall en het publiceren van poorten (alleen op het labadres, alleen bereikbaar vanaf edge01) moeten we hier rekening mee houden. Bij rootless Docker (uitleg [18](18-rootless-docker.md)) speelt dit niet: de poorten worden dan geopend door een gewoon proces (`slirp4netns`), en de gewone firewall van de VM geldt.
