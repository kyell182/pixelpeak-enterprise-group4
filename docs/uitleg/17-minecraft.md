# 17 - Minecraft-server op game01

> **In het kort:** onze vanilla Minecraft Java-server draait als container op game01, met twee controles na elkaar: wie de poort mag bereiken (netwerk, later Tailscale) en wie op de whitelist staat (applicatie). Minecraft gaat bewust niet via Traefik of Authentik: het is geen HTTP.
>
> | | |
> |---|---|
> | **Voorkennis** | [16](16-game01-vm.md), [06](06-docker.md) |
> | **Kernbegrippen** | whitelist, `online-mode`, RCON (uit), TCP 25565, volume met de wereld |
> | **Tests** | MC-01, MC-02 (ook extern via Tailscale: PASS 2026-12-11) |

> **Docker op game01 is rootless** sinds 2026-12-08 (uitleg [18](18-rootless-docker.md)). Waar hieronder `sudo docker ...` staat (zo werd het toen uitgevoerd), gebruik je nu: `sudo machinectl shell dockersvc@`, dan `cd /opt/pixelpeak-enterprise-group4/game01 && docker ...` zonder sudo.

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
| (geen `WHITELIST`) | - | de server beheert zelf `/data/whitelist.json` in het volume; live aanpassen via de console (stap 4). Namen nooit in Git (sectie 10) |
| `ENABLE_RCON` | `false` | RCON uit. **Het image zet RCON standaard aan**: daarom expliciet |
| `CREATE_CONSOLE_IN_PIPE` | `true` | serverconsole zonder RCON (zie stap 4) |
| `ports` | `10.20.27.133:25565:25565` | alleen het labadres; geen 25575 (RCON), geen query-poort |
| `volumes` | `mc-data:/data` | wereld en whitelist blijven bij herstart en update |
| `healthcheck` | `mc-health` | vraagt de serverstatus op via 25565; werkt zonder RCON |

### 2. Geen `.env` nodig

De whitelist staat niet in de repo en niet in `.env`, maar in `/data/whitelist.json` in het volume `mc-data`. Die wordt live beheerd via de serverconsole (stap 4). Zo kan een speler toegevoegd of verwijderd worden **zonder herstart**.

### 3. Starten en controleren

```bash
sudo docker compose config --quiet && echo CONFIG-OK
sudo docker compose up -d
sudo docker compose logs -f minecraft
```

| Onderdeel | Betekenis |
| --- | --- |
| `config --quiet` | controleert de compose op fouten zonder iets te starten |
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

### 4. Serverconsole zonder RCON: whitelist live beheren

```bash
sudo docker exec --user 1000 minecraft mc-send-to-console whitelist add JavaNaam
sudo docker exec --user 1000 minecraft mc-send-to-console whitelist list
sudo docker compose logs --tail 3 minecraft
```

| Onderdeel | Betekenis |
| --- | --- |
| `docker exec minecraft` | voer een commando uit in de draaiende container |
| `--user 1000` | als gebruiker `1000`, de gebruiker waaronder de server in de container draait; zonder dit: `[ERROR] Exec needs to be run with user ID 1000` |
| `mc-send-to-console <commando>` | stuurt een commando naar de server via een named pipe in de container (`CREATE_CONSOLE_IN_PIPE`), zonder netwerkpoort en zonder RCON |
| `whitelist add JavaNaam` | de server zoekt de naam op bij Mojang en zet naam + UUID in `/data/whitelist.json`; meteen actief |
| `whitelist list` | toont wie op de whitelist staat |
| `logs --tail 3` | het antwoord van de server staat in de log: `Added … to the whitelist` of `That player does not exist` |

Offboarding van een speler (sectie 6.6):

```bash
sudo docker exec --user 1000 minecraft mc-send-to-console whitelist remove JavaNaam
sudo docker exec --user 1000 minecraft mc-send-to-console kick JavaNaam
```

| Onderdeel | Betekenis |
| --- | --- |
| `whitelist remove` | naam uit `whitelist.json`; met `enforce-whitelist=true` wordt een speler die online is meteen verwijderd |
| `kick` | extra zekerheid: verbreek een nog open verbinding |

Wie mag dit? Alleen wie `sudo` heeft op game01 (Ewoud, kyell, docent). Er zijn geen operators in het spel (`ops.json` leeg), dus niemand kan in het spel zelf `/whitelist` gebruiken.

## Waarom

- **itzg/minecraft-server** (ADR-B1-08): veelgebruikt image dat de officiële server-jar van Mojang downloadt en `server.properties` uit omgevingsvariabelen opbouwt. Alles staat dus in de compose, reproduceerbaar.
- **Vaste image-tag én vaste `VERSION`**: zonder `VERSION` neemt het image de nieuwste Minecraft-versie bij elke start; een update zou de wereld onverwacht omzetten.
- **RCON uit**: RCON is een beheerprotocol met alleen een wachtwoord, zonder versleuteling. Niet nodig: de console via de pipe werkt alleen voor wie al `sudo` heeft op game01.
- **Whitelist in `whitelist.json` (live)**: spelers toevoegen of verwijderen zonder herstart, en een foute naam geeft alleen een melding in de console in plaats van een server die niet start. De namen zijn persoonsgegevens: ze staan alleen in het volume op game01, nooit in Git. Eerst gebruikten we `WHITELIST` in `.env` met `SYNCHRONIZE` (zie Valkuilen); verlaten op 2026-12-08.
- **Geen poort voor iedereen**: alleen op het labadres; via Tailscale beslist de policy (fase 5), niet de server.
- **Fail-closed**: `white-list=true` en `enforce-whitelist=true` staan in de compose. Een lege `whitelist.json` betekent: niemand komt binnen, niet: iedereen.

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
| Console zonder RCON: `whitelist add` live | `Added … to the whitelist` in de log, zonder herstart | OK: tweede speler toegevoegd en meteen gejoind, zonder herstart (2026-12-08) |
| `whitelist remove` + speler online | speler verwijderd van de server | OK: `Removed … from the whitelist`, meteen gevolgd door `… lost connection: You are not white-listed on this server!` (door `enforce-whitelist`, zonder herstart); `kick` daarna: `No player was found` (2026-12-08) |
| Wereld blijft na `docker compose restart` | bouwwerk op dezelfde coördinaten, `whitelist.json` ongewijzigd | OK (2026-12-08) |
| Echte join met gelicentieerde client (MC-01) | binnen | OK lokaal via `10.20.27.133` (2026-12-08, Ewoud, eigen Java-licentie) |
| Naam niet op whitelist (echt Java-account, via de school-VPN: bron `10.21.2.100`) | `You are not white-listed on this server!` | OK: `Disconnecting … : You are not white-listed on this server!` in de log (2026-12-08) |
| Via Tailscale (VPN-02, VPN-03) | playtester binnen, media-only geen verbinding | fase 5 |

## Valkuilen

- **Ongeldige naam op de whitelist (2026-12-08, met de vroegere `WHITELIST` in `.env`)**: `Could not resolve user from Playerdb` en `exited with code 2 (restarting)`. Het image zoekt bij elke start de UUID van elke naam op; een onbestaande naam (typfout, of een Bedrock-/Xbox-naam in plaats van de Java-profielnaam) stopt de start. Door `restart: unless-stopped` start de container in een lus. Oplossing toen: eerst `sudo docker compose stop`, naam nakijken met `curl -s https://api.mojang.com/users/profiles/minecraft/<naam>`, juiste naam in `.env`, opnieuw `up -d`. Daarna overgestapt op live beheer via de console, waar een foute naam de server niet meer stopt.
- **Bedrock is geen Java**: een Bedrock-account (Windows-, console- of mobiele versie) kan niet verbinden met een Java-server in `online-mode`. Herkenbaar: een Java-naam is 3-16 tekens (letters, cijfers, `_`), **zonder spaties**; een naam met spaties is een Bedrock-/Xbox-gamertag (2026-12-08 opnieuw tegengekomen: zelfde herstartlus). Ook geen spatie na de komma in `WHITELIST`.
- **RCON vergeten**: zonder `ENABLE_RCON=false` luistert er een RCON-poort in de container (niet gepubliceerd, maar wel aanwezig). Controle: `enable-rcon=false` in `server.properties`.
- **`WARNING: sun.misc.Unsafe::objectFieldOffset has been called by org.joml...`** in de logs is **normaal**: Java 25 waarschuwt dat een interne functie later verdwijnt, en de bibliotheek `joml` die Minecraft meelevert gebruikt die nog. Geen fout; de server werkt. Filteren: `logs | grep -v WARNING`.
- **`[ERROR] Exec needs to be run with user ID 1000`** (2026-12-08): `docker exec` draait standaard als root, maar de console-pipe hoort bij de servergebruiker `1000`. Altijd `docker exec --user 1000 minecraft mc-send-to-console ...`. Het commando deed dan **niets**: controleer daarom altijd het antwoord in de log.
- **`Can't keep up! ... ticks behind`** vlak na `Server empty for 60 seconds, pausing`: een lege server pauzeert; bij de eerste join meldt hij de pauze als achterstand. Geen overbelasting. Alleen bij herhaling tijdens het spelen nakijken met `docker stats`.
- **`docker compose down -v`** verwijdert ook het volume = de wereld. Nooit `-v` gebruiken.
- Compose alleen starten in `/opt/pixelpeak-enterprise-group4/game01` (prompt nakijken).
