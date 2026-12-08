# 07 - Uitnodigingspagina (join.pixelpeak.test)

## Wat

Een statische pagina (HTML + CSS) die uitlegt hoe een kandidaat-playtester toegang krijgt. Ze draait op **media01** in een nginx-container en is bereikbaar via Traefik op edge01, zonder login.

| Bestand | Inhoud |
|---|---|
| `media01/join-page/site/index.html` | hoofdpagina: uitleg playtest, voorwaarden, stappen, actie voor wie al een uitnodiging heeft |
| `media01/join-page/site/gedragsregels.html` | de gedragsregels |
| `media01/join-page/site/style.css` | opmaak |
| `media01/compose.yml` | de container `join-page` |

### Schema

```mermaid
flowchart LR
    K([Kandidaat]) -- "http://join.pixelpeak.test<br/>(geen login)" --> T["Traefik<br/>edge01"]
    T -- "10.20.27.132:8081" --> J["join-page (nginx)<br/>media01"]
    K -. "rechtstreeks 10.20.27.132:8081<br/>geblokkeerd door firewall" .-x J
```

## Hoe

### De container in `media01/compose.yml`

| Regel | Betekenis |
|---|---|
| `services:` | lijst met containers die Compose beheert |
| `join-page:` | naam van deze dienst |
| `image: nginx:1.28-alpine` | webserver nginx, **vaste versie** (geen `latest`), op het kleine Alpine Linux |
| `container_name: join-page` | vaste naam, makkelijk in logs en commando's |
| `restart: unless-stopped` | herstart automatisch na een crash of reboot, tenzij wij hem stopten |
| `ports: "10.20.27.132:8081:80"` | `<IP van media01>:<poort op de VM>:<poort in de container>`; alleen op het labadres, niet op alle interfaces |
| `volumes: ./join-page/site:/usr/share/nginx/html:ro` | onze HTML-map wordt de websitemap van nginx; `:ro` = read-only, de container kan niets wijzigen |
| `read_only: true` | het hele bestandssysteem van de container is alleen-lezen |
| `tmpfs:` | kleine tijdelijke mappen in het geheugen waar nginx wel moet kunnen schrijven (cache, pid-bestand) |
| `mem_limit: 64m` | maximaal 64 MB geheugen |
| `cpus: 0.25` | maximaal een kwart van één processorkern |
| `healthcheck:` | Docker controleert regelmatig of de pagina antwoordt |
| `wget -q --spider http://127.0.0.1/` | vraag de pagina op zonder ze te downloaden (`--spider`), stil (`-q`) |
| `interval / timeout / retries` | elke 30 s, max. 5 s wachten, na 3 mislukkingen "unhealthy" |
| `networks: apps` | zit in het Docker-netwerk voor applicaties, niet bij Authentik of de database |

### Opstarten (zodra media01 bestaat)

```bash
cd /opt/pixelpeak-enterprise-group4/media01
sudo docker compose up -d join-page
sudo docker compose ps
```

| Onderdeel | Betekenis |
|---|---|
| `cd .../media01` | ga naar de map met `compose.yml` |
| `docker compose up` | maak en start de diensten uit `compose.yml` |
| `-d` | detached: op de achtergrond, je terminal blijft vrij |
| `join-page` | alleen deze dienst starten |
| `docker compose ps` | toon de status; na even moet `healthy` staan |

### Testen

```bash
curl -I http://10.20.27.132:8081/
```

| Onderdeel | Betekenis |
|---|---|
| `curl` | vraag een webpagina op via de terminal |
| `-I` | alleen de headers tonen; `200 OK` = de pagina werkt |

## Waarom

- **Statisch, zonder formulier of database** (sectie 6.7): niets om aan te vallen, geen persoonsgegevens, geen secrets.
- **Geen uitnodigingslink op de pagina**: een publieke link zou iedereen laten registreren. Uitnodigingen zijn persoonlijk en worden apart bezorgd.
- **Draait op media01, niet op edge01**: zo tonen we het verschil tussen een publiek bereikbare **route** (via Traefik) en een afgeschermde **backend** (WEB-02).
- **Poort alleen op het labadres + firewall**: eindgebruikers mogen de backend niet rechtstreeks bereiken, alleen edge01.
- **Vaste versie, limieten, read-only, healthcheck**: kwaliteitsregels uit sectie 6.2.
- **Blijft werken als Authentik uitvalt** (FAIL-01): de pagina heeft Authentik niet nodig.

## Controle

| Test | Verwacht |
|---|---|
| WEB-01 | `http://join.pixelpeak.test` werkt zonder login, lokaal en via Tailscale |
| WEB-02 | container draait op media01; `curl http://10.20.27.132:8081` lukt alleen vanaf edge01 |

### Resultaat eerste start (2026-12-04)

| Controle | Resultaat |
|---|---|
| `docker compose ps` | `join-page` Up, healthcheck actief |
| `curl -I http://10.20.27.132:8081/` op media01 | `HTTP/1.1 200 OK` |
| `curl -s http://10.20.27.132:8081/` vanaf edge01 | HTML van de pagina |
| `ss -tlnp \| grep 8081` op media01 | luistert alleen op `10.20.27.132:8081` |

Nog niet klaar voor WEB-02: zonder firewall kan voorlopig elk toestel in het labnetwerk poort 8081 bereiken, niet alleen edge01.

## Valkuilen

- Docker omzeilt de host-firewall voor gepubliceerde poorten; de afscherming moet in de `DOCKER-USER`-keten of op het juiste IP gebeuren.
- Bestanden in `site/` wijzigen? Geen herstart nodig, nginx toont meteen de nieuwe versie.

## Aanvulling: contactsectie

**Wat:** onderaan `index.html` staat een sectie `Contact` (anker `#contact`) met het adres `it@pixelpeak.test`. Stap 1 van "Hoe krijg je toegang?" linkt ernaar.

**Waarom:**
- Een kandidaat-speler moet weten **bij wie** hij een uitnodiging vraagt; zonder contact loopt de flow vast bij stap 1.
- `.test` is een gereserveerd domein (RFC 2606): het kan nooit naar een echte, vreemde mailbox gaan. In het labo is er geen mailserver, dus het adres is een voorbeeld van hoe het in productie zou werken.
- De zin "het IT-team vraagt nooit naar je wachtwoord of authenticator-code" is een kleine maatregel tegen phishing.

```mermaid
flowchart LR
    K([Kandidaat]) -- "mail naar it@pixelpeak.test" --> IT[IT-team]
    IT -- "maakt uitnodiging in Authentik" --> K
    K -- "registreert via persoonlijke link" --> A[Authentik: pp-pending-players]
```

**Uitrollen op media01:**

```bash
cd /opt/pixelpeak-enterprise-group4 && git pull
```

| Onderdeel | Betekenis |
|---|---|
| `cd /opt/pixelpeak-enterprise-group4` | ga naar de repo op de VM |
| `&&` | voer het volgende commando alleen uit als het vorige gelukt is |
| `git pull` | haal de nieuwste versie van GitHub op |

Een herstart van de container is niet nodig: de map `site/` is als volume gekoppeld, dus nginx toont de nieuwe pagina meteen. Herlaad in de browser met `Ctrl+F5` om de cache te omzeilen.

## Aanvulling: nginx-versie verbergen (`server_tokens off`)

**Wat:** `media01/join-page/nginx/security.conf` met `server_tokens off;`, read-only gemount in `/etc/nginx/conf.d/security.conf`. nginx laadt alle bestanden in `conf.d/` in het `http`-blok.

**Waarom:** zonder deze regel staat de exacte nginx-versie in de `Server`-header en op foutpagina's. Een aanvaller ziet dan meteen welke kwetsbaarheden mogelijk zijn. Gevraagd door Ewoud na de Traefik-tests.

```bash
git -C /opt/pixelpeak-enterprise-group4 pull
sudo machinectl shell dockersvc@
cd /opt/pixelpeak-enterprise-group4/media01 && docker compose up -d join-page
exit
curl -sI http://10.20.27.132:8081 | grep -i '^server'
```

| Onderdeel | Betekenis |
|---|---|
| `docker compose up -d join-page` | maakt alleen de join-page opnieuw aan met de extra mount (sinds uitleg 18 als `dockersvc`) |
| `curl -sI` | alleen de headers ophalen (`-I`), stil (`-s`) |
| `grep -i '^server'` | de regel `Server:` |

Verwacht: `Server: nginx` zonder versienummer.

Resultaat (2026-12-08): `Server: nginx` (geen versie) -> OK.
