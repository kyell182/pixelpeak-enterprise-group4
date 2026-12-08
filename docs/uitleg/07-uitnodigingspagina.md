# 07 - Uitnodigingspagina (join.pixelpeak.test)

> **In het kort:** een statische webpagina in een nginx-container die uitlegt hoe een kandidaat-playtester toegang krijgt. Je leert een container veilig instellen (vaste versie, read-only, limieten, healthcheck), het verschil tussen een publieke **route** en een afgeschermde **backend**, en waarom een publieke pagina geen uitnodigingslink mag bevatten.
>
> | | |
> |---|---|
> | **Voorkennis** | [06](06-docker.md), [10](10-repo-op-vm.md), [18](18-rootless-docker.md) voor de Docker-commando's |
> | **Kernbegrippen** | statische site, bind mount `:ro`, `read_only`, `tmpfs`, healthcheck, `server_tokens` |
> | **Tests** | WEB-01, WEB-02, FAIL-01 (pagina blijft werken zonder Authentik) |

## Wat

Een statische pagina (HTML + CSS) die uitlegt hoe een kandidaat-playtester toegang krijgt. Ze draait op **media01** in een nginx-container en is bereikbaar via Traefik op edge01, zonder login.

| Bestand | Inhoud |
|---|---|
| `media01/join-page/site/index.html` | uitleg playtest, voorwaarden, stappen, contactsectie |
| `media01/join-page/site/gedragsregels.html` | de gedragsregels |
| `media01/join-page/site/style.css` | opmaak |
| `media01/join-page/nginx/security.conf` | `server_tokens off;` (nginx-versie verbergen) |
| `media01/compose.yml` | de container `join-page` |

```mermaid
flowchart LR
    K([Kandidaat]) -- "http://join.pixelpeak.test<br/>(geen login)" --> T["Traefik<br/>edge01"]
    T -- "10.20.27.132:8081" --> J["join-page (nginx)<br/>media01"]
    K -. "rechtstreeks 10.20.27.132:8081<br/>dicht door firewall" .-x J
```

### Van kandidaat tot account

De pagina zelf registreert niemand. Ze vertelt **bij wie** je een uitnodiging vraagt; de uitnodiging zelf komt persoonlijk (uitleg [13](13-authentik-enrollment.md)).

```mermaid
flowchart LR
    K([Kandidaat]) -- "leest join.pixelpeak.test" --> C["mail naar it@pixelpeak.test"]
    C --> IT[IT-team]
    IT -- "maakt eenmalige uitnodiging in Authentik" --> K
    K -- "registreert via persoonlijke link" --> A["Authentik: pp-pending-players"]
```

## Hoe

### 1. De container in `media01/compose.yml`

| Regel | Betekenis |
|---|---|
| `image: nginx:1.28-alpine` | webserver nginx, **vaste versie** (geen `latest`), op het kleine Alpine Linux |
| `container_name: join-page` | vaste naam, handig in logs en commando's |
| `restart: unless-stopped` | herstart na een crash of reboot, tenzij wij hem stopten |
| `ports: "10.20.27.132:8081:80"` | `<IP van media01>:<poort op de VM>:<poort in de container>`; alleen op het labadres |
| `./join-page/site:/usr/share/nginx/html:ro` | onze HTML-map wordt de websitemap van nginx; `:ro` = de container kan niets wijzigen |
| `./join-page/nginx/security.conf:/etc/nginx/conf.d/security.conf:ro` | extra nginx-instelling; nginx laadt alles in `conf.d/` in het `http`-blok |
| `read_only: true` | het hele bestandssysteem van de container is alleen-lezen |
| `tmpfs:` | kleine mappen in het geheugen waar nginx wel moet schrijven (cache, pid-bestand) |
| `mem_limit: 64m` / `cpus: 0.25` | maximaal 64 MB geheugen en een kwart processorkern |
| `healthcheck: wget -q --spider http://127.0.0.1/` | Docker vraagt elke 30 s de pagina op zonder te downloaden; na 3 mislukkingen "unhealthy" |
| `networks: apps` | in het netwerk voor applicaties, niet bij Authentik of de database |

### 2. Starten of bijwerken

media01 draait rootless Docker (uitleg [18](18-rootless-docker.md)). Als je eigen account:

```bash
git -C /opt/pixelpeak-enterprise-group4 pull
sudo machinectl shell dockersvc@ /bin/bash -lc 'cd /opt/pixelpeak-enterprise-group4/media01 && docker compose up -d join-page && docker compose ps join-page'
```

| Onderdeel | Betekenis |
|---|---|
| `git -C ... pull` | nieuwste versie van GitHub ophalen, zonder sudo |
| `sudo machinectl shell dockersvc@` | sessie als het dienstaccount dat de rootless Docker draait |
| `/bin/bash -lc '...'` | voer alleen dit uit, in een loginshell (laadt `DOCKER_HOST`) |
| `docker compose up -d join-page` | maak of vernieuw alleen deze dienst, op de achtergrond (`-d`) |
| `docker compose ps join-page` | status; na even moet `healthy` staan |

**Alleen HTML of CSS gewijzigd?** Dan volstaat `git pull`: de map `site/` is gekoppeld, nginx toont meteen de nieuwe versie. Herlaad de browser met `Ctrl+F5`. Een **nieuwe mount** (zoals `security.conf`) vraagt wel `docker compose up -d join-page`.

### 3. Contactsectie

Onderaan `index.html` staat de sectie `Contact` (anker `#contact`) met `it@pixelpeak.test`. Stap 1 van "Hoe krijg je toegang?" linkt ernaar.

- `.test` is gereserveerd (RFC 2606): het adres kan nooit bij een vreemde mailbox uitkomen. Het labo heeft geen mailserver; het toont hoe het in productie zou werken.
- De zin "het IT-team vraagt nooit naar je wachtwoord of authenticator-code" is een kleine maatregel tegen phishing.

### 4. nginx-versie verbergen

`security.conf` bevat `server_tokens off;`. Zonder die regel staat de exacte nginx-versie in de header `Server` en op foutpagina's, en ziet een aanvaller meteen welke kwetsbaarheden mogelijk zijn.

```bash
curl -sI http://10.20.27.132:8081 | grep -i '^server'
```

| Onderdeel | Betekenis |
|---|---|
| `curl -sI` | alleen de headers ophalen (`-I`), stil (`-s`) |
| `grep -i '^server'` | de regel `Server:` |

## Waarom

- **Statisch, zonder formulier of database** (sectie 6.7): niets om aan te vallen, geen persoonsgegevens, geen secrets.
- **Geen uitnodigingslink op de pagina**: een publieke link laat iedereen registreren. Uitnodigingen zijn persoonlijk en eenmalig.
- **Draait op media01, niet op edge01**: toont het verschil tussen een publieke **route** (Traefik) en een afgeschermde **backend** (WEB-02).
- **Poort alleen op het labadres + firewall**: eindgebruikers mogen de backend niet rechtstreeks bereiken, alleen edge01.
- **Vaste versie, limieten, read-only, healthcheck**: kwaliteitsregels uit sectie 6.2.
- **Blijft werken als Authentik uitvalt** (FAIL-01): de pagina heeft Authentik niet nodig.

## Controle

| Test | Verwacht | Resultaat |
|---|---|---|
| `docker compose ps join-page` | Up, `healthy` | OK (2026-12-04, opnieuw na rootless 2026-12-08) |
| `curl -I http://10.20.27.132:8081/` op media01 | `200 OK` | OK |
| `curl -H "Host: join.pixelpeak.test" http://10.20.27.131/` | `200` via Traefik | OK (2026-12-08) |
| `ss -tlnp \| grep 8081` op media01 | alleen `10.20.27.132:8081` (sinds rootless door `slirp4netns`) | OK |
| `curl -sI ... \| grep -i '^server'` | `Server: nginx` zonder versie | OK (2026-12-08) |
| WEB-01 | `http://join.pixelpeak.test` zonder login, lokaal en via Tailscale | lokaal OK; Tailscale volgt |
| WEB-02 | backend alleen vanaf edge01 | wacht op de firewall (blok 1) |

## Valkuilen

- **Rootful Docker omzeilt de host-firewall** voor gepubliceerde poorten (`DOCKER-USER`-keten). Sinds media01 rootless draait, geldt de gewone firewall wel (uitleg [18](18-rootless-docker.md)).
- **HTML gewijzigd maar niets te zien?** Browsercache: `Ctrl+F5`.
- **`favicon.ico` geeft 404** in de logs: de pagina heeft geen icoontje. Onschuldig.
