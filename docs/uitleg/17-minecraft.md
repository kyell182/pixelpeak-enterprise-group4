# 17 - Minecraft-server op game01

## Wat

Een kleine vanilla Minecraft Java-server voor de playtesters van PixelPeak, als container op `game01` (opdracht 6.11). Lokale spelers verbinden rechtstreeks met het labadres `10.20.27.133:25565`; externe spelers later via Tailscale (fase 5). Minecraft gaat **niet** via Traefik of Authentik: het is geen HTTP.

Twee controles na elkaar:

1. **Netwerk**: wie mag TCP/25565 bereiken (labnet nu; Tailscale-policy `group:minecraft` later).
2. **Applicatie**: de Minecraft-whitelist. Ook wie de poort bereikt, komt niet binnen zonder naam op de whitelist.

### Schema

```mermaid
flowchart LR
    L["Speler in het labnet"] -- "TCP 25565" --> P["game01<br/>10.20.27.133:25565"]
    T["Playtester via Tailscale<br/>(fase 5)"] -. "TCP 25565<br/>alleen group:minecraft" .-> P
    P --> C["container minecraft<br/>itzg/minecraft-server"]
    C --> W{"whitelist?<br/>online-mode?"}
    W -- "ja" --> OK["spelen"]
    W -- "nee" --> NO["geweigerd"]
    C --- V[("volume mc-data<br/>wereld + whitelist")]
```

## Hoe

### 0. Versies vastleggen

```bash
curl -s "https://hub.docker.com/v2/repositories/itzg/minecraft-server/tags?page_size=100&ordering=last_updated" | grep -o '"name":"20[0-9][0-9]\.[0-9]*\.[0-9]*-java[0-9]*"' | sort -uV | tail -6
curl -s https://piston-meta.mojang.com/mc/game/version_manifest_v2.json | grep -o '"latest": *{[^}]*}'
```

| Onderdeel | Betekenis |
| --- | --- |
| `hub.docker.com/v2/.../tags` | tags van het image op Docker Hub, nieuwste eerst |
| `grep -o '..20XX.X.X-javaXX..'` | alleen vaste tags (image-versie + Java-versie), geen `latest` of `java21` die verschuiven |
| `sort -uV \| tail -6` | sorteer op versienummer, dubbels weg, toon de nieuwste |
| `piston-meta.mojang.com/...` | officiële versielijst van Mojang; `release` = stabiele versie, `snapshot` = testversie |

Resultaat (2026-12-08): image `itzg/minecraft-server:2026.12.0-java25`, Minecraft **26.3** (release). De 26.x-versies vragen Java 25, vandaar `-java25`.

### 1. Compose

Zie [`game01/compose.yml`](../../game01/compose.yml). De belangrijkste instellingen:

| Instelling | Waarde | Waarom (opdracht 6.11) |
| --- | --- | --- |
| `EULA` | `TRUE` | expliciete aanvaarding van de Minecraft-EULA |
| `TYPE` / `VERSION` | `VANILLA` / `26.3` | geen mods; vaste, geteste versie |
| `MAX_PLAYERS` | `5` | max. vijf spelers |
| `MAX_MEMORY` | `2G` | Java-heap max. 2 GB |
| `mem_limit` / `cpus` | `2560m` / `1.5` | containerlimiet max. 2,5 GB; laat CPU over voor Debian en de kaart |
| `VIEW_DISTANCE` / `SIMULATION_DISTANCE` | `6` / `4` | beperkt: minder RAM en CPU |
| `ONLINE_MODE` | `TRUE` | alleen echte (betaalde) Minecraft-accounts |
| `ENABLE_WHITELIST` / `ENFORCE_WHITELIST` | `TRUE` / `TRUE` | whitelist aan; wie eraf gaat, wordt gekickt |
| `WHITELIST` | uit `.env` | namen nooit in Git (sectie 10) |
| `EXISTING_WHITELIST_FILE` | `SYNCHRONIZE` | `whitelist.json` volgt bij elke start exact de lijst uit `.env` |
| `ENABLE_RCON` | `false` | RCON uit. **Het image zet RCON standaard aan**: daarom expliciet |
| `CREATE_CONSOLE_IN_PIPE` | `true` | serverconsole zonder RCON (zie stap 4) |
| `ports` | `10.20.27.133:25565:25565` | alleen het labadres; geen 25575 (RCON), geen query-poort |
| `volumes` | `mc-data:/data` | wereld en whitelist blijven bij herstart en update |
| `healthcheck` | `mc-health` | vraagt de serverstatus op via 25565; werkt zonder RCON |

### 2. Whitelist in `.env` (op game01)

```bash
cd /opt/pixelpeak-enterprise-group4/game01
sudo nano .env
sudo chmod 600 .env
ls -l .env
git status --short
```

| Onderdeel | Betekenis |
| --- | --- |
| `sudo nano .env` | één regel `WHITELIST=naam1,naam2` (Java-profielnamen, komma's, geen spaties) |
| `chmod 600` | alleen root (eigenaar) mag lezen: `-rw------- root root` |
| `git status --short` | `.env` mag hier **niet** verschijnen (staat in `.gitignore`) |

### 3. Starten en controleren

```bash
sudo docker compose config --quiet && echo CONFIG-OK
sudo docker compose up -d
sudo docker compose logs -f minecraft
```

| Onderdeel | Betekenis |
| --- | --- |
| `config --quiet` | controleert de compose; zonder `WHITELIST` in `.env` stopt dit met "WHITELIST ontbreekt in .env" |
| `up -d` | image ophalen en container op de achtergrond starten |
| `logs -f` | live meekijken tot `Done (…s)! For help, type "help"`; dan Ctrl+C (server blijft draaien) |

```bash
sudo docker compose ps
sudo ss -tlnp | grep -E '25565|25575'
sudo docker exec minecraft grep -E '^(enable-rcon|white-list|enforce-whitelist|online-mode|max-players|view-distance|simulation-distance)=' /data/server.properties
sudo docker exec minecraft mc-monitor status --host localhost
sudo docker stats --no-stream minecraft
```

| Onderdeel | Betekenis |
| --- | --- |
| `ps` | status; `(healthy)` = de healthcheck slaagt |
| `ss -tlnp \| grep` | welke van de twee poorten luistert, en op welk adres |
| `docker exec minecraft grep ... server.properties` | de echte serverinstellingen in de container nakijken |
| `mc-monitor status` | vraagt versie, spelers en MOTD op zoals een Minecraft-client dat doet |
| `docker stats --no-stream` | eenmalig CPU- en geheugengebruik t.o.v. de limiet |

### 4. Serverconsole zonder RCON

```bash
sudo docker exec minecraft mc-send-to-console list
sudo docker compose logs --tail 3 minecraft
```

| Onderdeel | Betekenis |
| --- | --- |
| `mc-send-to-console <commando>` | stuurt een commando naar de server via een named pipe in de container (`CREATE_CONSOLE_IN_PIPE`), zonder netwerkpoort |
| `logs --tail 3` | het antwoord van de server staat in de log |

Zo werkt ook de offboarding van een speler (sectie 6.6): naam uit `.env` schrappen en `sudo docker compose up -d` (de whitelist wordt gesynchroniseerd), of meteen `mc-send-to-console whitelist remove <naam>` gevolgd door `kick <naam>`.

## Waarom

- **itzg/minecraft-server** (ADR-B1-08): veelgebruikt image dat de officiële server-jar van Mojang downloadt en `server.properties` uit omgevingsvariabelen opbouwt. Alles staat dus in de compose, reproduceerbaar.
- **Vaste image-tag én vaste `VERSION`**: zonder `VERSION` neemt het image de nieuwste Minecraft-versie bij elke start; een update zou de wereld onverwacht omzetten.
- **RCON uit**: RCON is een beheerprotocol met alleen een wachtwoord, zonder versleuteling. Niet nodig: de console via de pipe werkt alleen voor wie al `sudo` heeft op game01.
- **Whitelist in `.env`**: namen van testers zijn persoonsgegevens en mogen niet in Git. `SYNCHRONIZE` maakt `.env` de enige bron van waarheid.
- **Geen poort voor iedereen**: alleen op het labadres; via Tailscale beslist de policy (fase 5), niet de server.
- **Fail-closed**: kan het image een naam van de whitelist niet opzoeken, dan start de server niet (zie Valkuilen). Liever geen server dan een server met een onvolledige whitelist.

## Controle

| Test | Verwacht | Resultaat (2026-12-08) |
| --- | --- | --- |
| `docker compose ps` | `Up … (healthy)` | OK |
| `ss -tlnp` | alleen `10.20.27.133:25565`, geen 25575 | OK |
| `server.properties` | `enable-rcon=false`, `white-list=true`, `enforce-whitelist=true`, `online-mode=true`, `max-players=5`, `view-distance=6`, `simulation-distance=4` | OK |
| `mc-monitor status` | `version=26.3 online=0 max=5` | OK |
| `docker stats` | onder 2,5 GiB | 680 MiB / 2,5 GiB (in rust) |
| `Test-NetConnection 10.20.27.133 -Port 25565` (beheer-pc) | `True` | OK (via VPN-interface `wt0` van de pc) |
| `Test-NetConnection 10.20.27.133 -Port 25575` (beheer-pc) | `False` | OK |
| Console zonder RCON (`mc-send-to-console list`) | `There are 0 of a max of 5 players online` in de log | te doen |
| Wereld blijft na `docker compose restart` (zelfde seed) | zelfde `Seed: [...]` voor en na | te doen |
| Echte join met gelicentieerde client (MC-01) | binnen | OK lokaal via `10.20.27.133` (2026-12-08, Ewoud, eigen Java-licentie) |
| Naam niet op whitelist | `You are not white-listed on this server!` | te doen |
| Via Tailscale (VPN-02, VPN-03) | playtester binnen, media-only geen verbinding | fase 5 |

## Valkuilen

- **Ongeldige naam op de whitelist (2026-12-08)**: `Could not resolve user from Playerdb` en `exited with code 2 (restarting)`. Het image zoekt bij elke start de UUID van elke naam op; een onbestaande naam (typfout, of een Bedrock-/Xbox-naam in plaats van de Java-profielnaam) stopt de start. Door `restart: unless-stopped` start de container in een lus. Oplossing: eerst `sudo docker compose stop`, naam nakijken met `curl -s https://api.mojang.com/users/profiles/minecraft/<naam>`, juiste naam in `.env`, opnieuw `up -d`.
- **Bedrock is geen Java**: een Bedrock-account (Windows-, console- of mobiele versie) kan niet verbinden met een Java-server in `online-mode`.
- **RCON vergeten**: zonder `ENABLE_RCON=false` luistert er een RCON-poort in de container (niet gepubliceerd, maar wel aanwezig). Controle: `enable-rcon=false` in `server.properties`.
- **`docker compose down -v`** verwijdert ook het volume = de wereld. Nooit `-v` gebruiken.
- Compose alleen starten in `/opt/pixelpeak-enterprise-group4/game01` (prompt nakijken).
