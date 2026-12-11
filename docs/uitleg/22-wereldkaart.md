# 22 - Wereldkaart van de labowereld (BlueMap)

> **In het kort:** de Minecraft-wereld van game01 wordt met de hand gerenderd tot een statische webkaart (BlueMap CLI) en daarna door nginx geserveerd op `10.20.27.133:8080`. Alleen Traefik op edge01 mag die poort bereiken; gebruikers gaan via `map.pixelpeak.test` en forward auth. De renderer leest de wereld alleen-lezen en draait nooit samen met de server.
>
> | | |
> |---|---|
> | **Voorkennis** | [17](17-minecraft.md), [18](18-rootless-docker.md), [19](19-traefik.md), [21](21-firewall.md) |
> | **Kernbegrippen** | statische render, Compose-profiel, named volume, read-only mount, Linux-capability `DAC_READ_SEARCH`, fail-closed |
> | **Tests** | MAP-01, MAP-02, MAP-03 |

## Wat

Een wereldkaart van de labowereld in de browser (opdracht: kaart van de playtestwereld, achter login). Twee diensten in [game01/compose.yml](../../game01/compose.yml):

| Dienst | Image | Wanneer | Wat |
| --- | --- | --- | --- |
| `map-render` | `ghcr.io/bluemap-minecraft/bluemap:v5.31` | alleen met de hand (profiel `render`) | leest de wereld (alleen-lezen), schrijft webapp + kaarttegels naar volume `map-web`, stopt dan |
| `world-map` | `nginx:1.28-alpine` | altijd (`restart: unless-stopped`) | serveert `map-web` alleen-lezen op `10.20.27.133:8080` |

De configuratie van BlueMap staat in Git onder [game01/map/bluemap/](../../game01/map/bluemap/), die van nginx in [game01/map/nginx/default.conf](../../game01/map/nginx/default.conf). De wereld en de render-uitvoer staan alleen in Docker-volumes, nooit in Git.

### Schema

```mermaid
flowchart LR
    U["Gebruiker<br/>map.pixelpeak.test"] --> T["Traefik edge01<br/>middleware protected"]
    T -- "forward auth" --> A["Authentik media01"]
    T -- "10.20.27.133:8080" --> N["world-map<br/>nginx, read-only"]
    subgraph G["game01 (rootless Docker)"]
        MC["minecraft"] -- "schrijft" --> V1[("mc-data<br/>wereld")]
        V1 -- "alleen-lezen" --> R["map-render<br/>BlueMap CLI<br/>(met de hand)"]
        R -- "schrijft" --> V2[("map-web<br/>webapp + tegels")]
        V2 -- "alleen-lezen" --> N
    end
```

## Hoe

Alle Docker-commando's als `dockersvc` (uitleg 18): eerst `sudo machinectl shell dockersvc@` **alleen**, wachten op de prompt `dockersvc@game01:~$`, dan de rest. `git pull` doe je vooraf als je eigen account (`dockersvc` zit niet in de groep `pixelpeak`).

### Stap 0 - Voorcontrole

```bash
df -h /
free -h
docker compose exec minecraft du -sh /data/world
```

| Onderdeel | Betekenis |
| --- | --- |
| `df -h /` | genoeg schijf voor de render-uitvoer (wij: 5,9 GB vrij) |
| `free -h` | genoeg RAM; de renderer krijgt max. 1 GB (wij: 2,1 GiB beschikbaar) |
| `du -sh /data/world` | grootte van de wereld (wij: 12 MB) |

### Stap 1 - Renderer kiezen

Minecraft 26.3 is nieuw; veel renderers kennen die versie (en de nieuwe mapstructuur `world/dimensions/...`) nog niet. **BlueMap** ondersteunt 26.x sinds versie 5.24, heeft een officiële CLI-image met vaste tags en maakt een statische webapp die elke webserver kan serveren. Keuze: `v5.31` (ADR-B1-09 in [plan-blok1.md](../plan-blok1.md)).

### Stap 2 - Configuratie in Git

| Bestand | Belangrijkste instellingen | Waarom |
| --- | --- | --- |
| `core.conf` | `accept-download: true`, `render-thread-count: 1`, `metrics: false`, `scan-for-mod-resources: false` | BlueMap haalt de textures uit de officiële client-jar van Mojang (alleen toegelaten als je dat expliciet aanvaardt); 1 thread = max. 1 CPU; geen telemetrie |
| `webapp.conf` | `use-cookies: false` | de kaart zet geen eigen cookies |
| `webserver.conf` | `enabled: false` | BlueMap's eigen webserver blijft uit: nginx serveert |
| `storages/file.conf` | `root: "web/maps"`, `compression: none` | tegels als gewone bestanden, nginx kan ze zonder extra modules serveren |
| `maps/overworld.conf` | `world: "mc/world"`, `dimension: "minecraft:overworld"`, `render-mask` x/z -1024..1024 | alleen de overworld en alleen een zone van 2048 x 2048 blokken: beperkt rekentijd en opslag |
| `packs/.gitkeep` | lege map | BlueMap maakt `config/packs` aan bij elke start; bestaat ze al, dan lukt dat ook op een alleen-lezen mount (zie Valkuilen) |
| `nginx/default.conf` | `server_tokens off`, ontbrekende tegel -> `204` | geen versie lekken; lege gebieden geven geen foutmeldingen in de browser |

### Stap 3 - Compose-diensten

Uittreksel `map-render`:

```yaml
  map-render:
    image: ghcr.io/bluemap-minecraft/bluemap:v5.31
    profiles: ["render"]
    command: ["-g", "-r"]
    environment:
      JAVA_TOOL_OPTIONS: "-Xmx768m"
    volumes:
      - ./map/bluemap:/app/config:ro
      - mc-data:/app/mc:ro
      - map-data:/app/data
      - map-web:/app/web
    read_only: true
    cap_drop: [ALL]
    cap_add: [DAC_READ_SEARCH]
    mem_limit: 1g
    cpus: 1
    restart: "no"
```

| Onderdeel | Betekenis |
| --- | --- |
| `profiles: ["render"]` | de dienst start **niet** mee met `docker compose up -d`; alleen met `--profile render run` |
| `command: ["-g", "-r"]` | `-g` webapp in `web/` zetten, `-r` de kaart renderen; daarna stopt de container |
| `-Xmx768m` | Java-heap onder de containerlimiet van 1 GB (rest voor Java zelf) |
| `mc-data:/app/mc:ro` | hetzelfde volume als Minecraft, maar **alleen-lezen**: de renderer kan de wereld niet beschadigen |
| `map-data` | cache, gedownloade client-jar, renderstatus (voor latere, snellere renders) |
| `map-web` | uitvoer; `world-map` mount hetzelfde volume alleen-lezen |
| `cap_drop: [ALL]` + `cap_add: [DAC_READ_SEARCH]` | geen enkele bijzondere recht, behalve mappen doorzoeken en bestanden lezen zonder leesrechten. Nodig omdat `/data` van Minecraft `drwxr-x---` (eigenaar uid 1000) is |
| `restart: "no"` | eenmalige taak, nooit automatisch herstarten |

`world-map` is nginx met `read_only: true`, tmpfs voor cache en pid, `no-new-privileges`, `mem_limit: 64m`, `cpus: 0.25` en een healthcheck (`wget --spider`).

### Stap 4 - Renderen

```bash
cd /opt/pixelpeak-enterprise-group4/game01
docker exec --user 1000 minecraft mc-send-to-console list
docker compose stop minecraft
time docker compose --profile render run --rm map-render
docker compose start minecraft
docker compose up -d world-map
docker compose ps
docker compose exec world-map du -sh /usr/share/nginx/html
```

| Onderdeel | Betekenis |
| --- | --- |
| `mc-send-to-console list` | controle dat er niemand speelt (de server gaat even uit) |
| `stop minecraft` | consistente wereld (geen half geschreven regionbestanden) en RAM vrij: Minecraft (2,5 GB) en de renderer (1 GB) passen niet samen in game01 |
| `time ... run --rm map-render` | één keer renderen; `--rm` ruimt de container op; `time` meet de duur |
| `start minecraft` | server meteen terug aan |
| `up -d world-map` | nginx starten (alleen de eerste keer nodig; daarna toont hij nieuwe tegels vanzelf) |
| `du -sh` | grootte van de kaart, voor het resourcebudget |

Laat de SSH-sessie open tot de render klaar is. Een volgende render werkt alleen gewijzigde regio's bij en gaat sneller.

### Stap 5 - Route via Traefik

De route `map.pixelpeak.test` -> `http://10.20.27.133:8080` met middleware `protected` bestond al sinds fase 2 ([uitleg 19](19-traefik.md), `edge01/traefik/dynamic/map.yml`). De firewall van game01 laat 8080 alleen toe vanaf `10.20.27.131` ([uitleg 21](21-firewall.md)). Voor de toegang zelf maakte Kyell in Authentik een proxy provider (forward auth) voor `map.pixelpeak.test`: `pp-map-forward`, groepen `pp-map-viewers` en `pp-it-admins` (2026-12-11, details in [uitleg 15](15-adminapp.md), stap 7).

## Waarom

- **Statisch en met de hand:** een live renderer (plugin of mod) is niet toegelaten op een vanilla server en kost permanent CPU en RAM. Een statische render draait alleen wanneer wij dat willen, nooit tijdens de performancetest of de verdediging.
- **Wereld alleen-lezen:** de renderer heeft geen enkele reden om de wereld te wijzigen. `:ro` maakt dat technisch onmogelijk, ook bij een fout in BlueMap.
- **Eén capability i.p.v. `user: 1000`:** met `DAC_READ_SEARCH` blijft de wereld ongewijzigd (geen `chmod`) en kan de renderer toch alleen lezen. Draaien als uid 1000 zou de kaartvolumes (eigenaar root) onbeschrijfbaar maken.
- **nginx apart:** de webserver is klein (64 MB), alleen-lezen en kan het volume niet wijzigen. BlueMap's eigen webserver blijft uit, zodat er geen Java-proces altijd draait.
- **Achter Traefik + forward auth:** de kaart toont de bouwwerken van de studio en is dus niet publiek (opdracht: alleen voor map-viewers).

## Controle

Resultaten 2026-12-10 (Ewoud):

| Test | Hoe | Verwacht | Resultaat |
| --- | --- | --- | --- |
| Config geldig | `docker compose --profile render config --services` | `map-render`, `minecraft`, `world-map` | OK |
| Render | `run --rm map-render` | "Start updating 1 maps", voortgang | OK: start 17:06, klaar binnen ±5 min (ETA zei eerst 1 uur) |
| Uitvoer | `du -sh` in `world-map` | < 1 GB | 172,4 MB (waarvan 6,4 MB webapp) |
| `world-map` | `docker compose ps` | `healthy` | OK |
| Minecraft na render | `docker compose ps` | `healthy` | herstart OK |
| Backend vanaf edge01 | `curl -sI http://10.20.27.133:8080/` | `200`, `Server: nginx` zonder versie | OK |
| Juiste webapp | `curl -s .../settings.json` | `"version":"5.31"`, `"useCookies":false` | OK |
| MAP-03 backend dicht | 8080 vanaf de pc (`Test-NetConnection`) | `False` | OK (uitleg 21) |
| Route fail-closed | `curl -sI -H "Host: map.pixelpeak.test" http://10.20.27.131/` | geen kaart zonder login | `404`, `X-Powered-By: authentik`: provider bestaat nog niet, niemand komt binnen |
| MAP-01 / MAP-02 | browser met map-viewer / met ander account | kaart / geweigerd | 2026-12-11 (Kyell): `test-map` ziet de kaart; `test-playtester` en `test-media` krijgen "Toestemming geweigerd" -> PASS |
| Coördinatenbewijs | herkenbaar bouwwerk op de kaart vs. F3 in het spel | zelfde x/z | 2026-12-11 (Ewoud): bouwwerk van hout op een besneeuwde berg, F3 `X -60.6 / Y 162 / Z -162.4`. Na een nieuwe render staat het op de kaart op `-60 / -163` (URL `#overworld:-60:118:-163`); op de render ervóór is dezelfde plek leeg -> PASS |

## Valkuilen

| Symptoom | Oorzaak | Oplossing |
| --- | --- | --- |
| `FileSystemException: /app/config/packs: Read-only file system`, render stopt na 3 s | BlueMap CLI maakt bij elke start de map `config/packs` aan; de config is alleen-lezen gemount. Git bewaart geen lege mappen | lege map met `.gitkeep` in de repo: bestaat de map al, dan lukt "aanmaken" ook op een alleen-lezen mount |
| `'/app/mc/world' does not exist or is no directory!`, "Start updating 0 maps" | de map bestaat wel, maar `/data` is `drwxr-x---` (uid 1000). De renderer is root in de container maar zonder capabilities, dus mag hij er niet in; Java meldt dat als "bestaat niet" | `cap_add: [DAC_READ_SEARCH]` |
| `/data/world/region` bestaat niet | vanaf Minecraft 26.x staat de overworld in `world/dimensions/minecraft/overworld/region` | niets aanpassen: `world: "mc/world"` + `dimension: "minecraft:overworld"`; BlueMap (>= 5.24) kent de nieuwe structuur |
| BlueMap downloadt `client-26.4.jar` terwijl de server 26.3 draait | bij de eerste, mislukte run kon BlueMap `level.dat` niet lezen en nam het de nieuwste versie die het kent; de jar blijft in `map-data` | textures van 26.3 en 26.4 zijn (bijna) gelijk; wil je exact 26.3: `map-data` leegmaken en opnieuw renderen |
| ETA "1.0 hours" | de schatting van de eerste seconden; lege of weinig gegenereerde regio's gaan veel sneller | gewoon laten lopen, SSH-sessie open houden |
| `docker compose --profile render config --services` toont alleen `minecraft` | de nieuwe bestanden zijn nog niet gepusht, of `git pull` gebeurde niet | eerst pushen, dan als eigen account `git pull` (niet als `dockersvc`) |
| Commando's na `sudo machinectl shell dockersvc@` lopen in de oude shell | alles in één keer geplakt | `machinectl` alleen uitvoeren, wachten op de nieuwe prompt, dan de rest |
| `map.pixelpeak.test` geeft `404` van Authentik | de proxy provider voor de kaart bestaat nog niet | geen fout: fail-closed. Provider aanmaken in Authentik (Kyell) |
