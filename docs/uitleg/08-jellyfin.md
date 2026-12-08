# 08 - Jellyfin (zonder login)

## Wat

De mediaserver Jellyfin in een container op **media01**, met één legaal testfilmpje. In deze stap nog **zonder** Authentik: eerst moet Jellyfin werken via Traefik. De koppeling met Authentik (OIDC) volgt later.

### Schema: de eindsituatie

```mermaid
flowchart LR
    U([Medewerker]) -- "Tailscale of lokaal" --> T["Traefik<br/>edge01"]
    T -- "10.20.27.132:8096" --> J["Jellyfin<br/>media01"]
    J -- "OIDC: wie ben je?" --> A["Authentik<br/>media01"]
    U -. "rechtstreeks :8096<br/>geblokkeerd" .-x J
```

In deze stap werkt Jellyfin nog zonder Traefik en zonder Authentik; die lagen komen er later bij.

## Hoe

### 1. Mediamap maken en testfilmpje downloaden (op media01)

```bash
sudo mkdir -p /srv/media/films
```

| Onderdeel          | Betekenis                                                      |
| ------------------ | -------------------------------------------------------------- |
| `mkdir`            | maak een map                                                   |
| `-p`               | maak ook de tussenliggende mappen; geen fout als ze al bestaan |
| `/srv/media/films` | `/srv` is in Linux bedoeld voor data die een server aanbiedt   |

```bash
sudo wget -O /srv/media/films/Brementown-Musicians.mp4 "https://archive.org/download/pdcartooncollection/Brementown%20Musicians%20UB%20Iwerks%20ComiColor.mp4"
```

| Onderdeel                   | Betekenis                                                                |
| --------------------------- | ------------------------------------------------------------------------ |
| `wget`                      | download een bestand                                                     |
| `-O <pad>`                  | bewaar onder deze naam (zonder spaties, makkelijker)                     |
| `"https://archive.org/..."` | de publieke testvideo uit de opdracht (Internet Archive, publiek domein) |
| `%20`                       | zo staat een spatie in een URL                                           |

```bash
du -sh /srv/media
```

| Onderdeel | Betekenis                                    |
| --------- | -------------------------------------------- |
| `du`      | disk usage: hoeveel ruimte bestanden innemen |
| `-s`      | alleen het totaal                            |
| `-h`      | leesbaar (MB/GB); moet onder 1 GB blijven    |

### 2. De container in `media01/compose.yml`

| Regel                               | Betekenis                                                                                     |
| ----------------------------------- | --------------------------------------------------------------------------------------------- |
| `image: jellyfin/jellyfin:10.11.11` | officieel image, **vaste versie** (moet passen bij de door de docent goedgekeurde SSO-plugin) |
| `restart: unless-stopped`           | automatisch herstarten, tenzij wij hem stopten                                                |
| `ports: "10.20.27.132:8096:8096"`   | poort 8096 alleen op het labadres van media01, niet op alle interfaces                        |
| `JELLYFIN_PublishedServerUrl=...`   | het adres waarmee Jellyfin zichzelf aankondigt: de naam via Traefik, niet het IP              |
| `jellyfin-config:/config`           | benoemd volume voor instellingen en database (blijft bestaan na herstart)                     |
| `jellyfin-cache:/cache`             | benoemd volume voor tijdelijke bestanden                                                      |
| `/srv/media:/media:ro`              | de mediamap van de VM in de container, `:ro` = read-only                                      |
| `mem_limit: 1536m`                  | maximaal 1,5 GB geheugen                                                                      |
| `cpus: 1.0`                         | maximaal één processorkern                                                                    |
| `healthcheck: curl -fs .../health`  | Docker vraagt regelmatig de `/health`-pagina van Jellyfin op                                  |
| `start_period: 60s`                 | geef Jellyfin 60 s om op te starten voor mislukte checks tellen                               |
| `networks: apps`                    | in het applicatienetwerk, niet bij Authentik of de database                                   |
| `volumes:` (onderaan)               | hier worden de benoemde volumes aangemaakt                                                    |

### 3. Starten

```bash
cd /opt/pixelpeak-enterprise-group4/media01
sudo docker compose up -d jellyfin
sudo docker compose ps
sudo docker compose logs -f jellyfin
```

| Onderdeel        | Betekenis                                              |
| ---------------- | ------------------------------------------------------ |
| `up -d jellyfin` | maak en start alleen Jellyfin, op de achtergrond       |
| `ps`             | status; na een minuut moet `healthy` staan             |
| `logs`           | toon de logboeken van de container                     |
| `-f`             | follow: blijf nieuwe regels tonen (stoppen met Ctrl+C) |

### 3b. Controleren na het starten

```bash
curl -s http://10.20.27.132:8096/health; echo
```

| Onderdeel | Betekenis |
|---|---|
| `curl` | vraag een webpagina op via de terminal |
| `-s` | silent: geen voortgangsbalk tonen |
| `http://10.20.27.132:8096/health` | de gezondheidspagina van Jellyfin |
| `; echo` | voer daarna `echo` uit: zet een nieuwe regel, zodat de prompt niet achter het antwoord plakt |

Verwacht: `Healthy`. Bij de eerste start eerst een tijdje `Jellyfin Server is loading`: dan is Jellyfin zijn database nog aan het aanmaken.

```bash
sudo ss -tlnp | grep 8096
```

| Onderdeel | Betekenis |
|---|---|
| `ss` | toont netwerkverbindingen en luisterende poorten |
| `-t` | alleen TCP |
| `-l` | alleen poorten die luisteren (listening) |
| `-n` | toon getallen (IP en poort) in plaats van namen |
| `-p` | toon welk programma luistert (vandaar `sudo`) |
| `\| grep 8096` | alleen de regel met poort 8096 |

Verwacht: `10.20.27.132:8096`, **niet** `0.0.0.0:8096` (dat zou betekenen: op alle interfaces). Het programma is `docker-proxy`: Docker stuurt het verkeer door naar de container.

```bash
sudo docker stats --no-stream jellyfin
```

| Onderdeel | Betekenis |
|---|---|
| `docker stats` | toont live CPU-, geheugen-, netwerk- en schijfgebruik per container |
| `--no-stream` | één keer tonen en stoppen, in plaats van live te blijven verversen |
| `jellyfin` | alleen deze container |

Kolommen: `CPU %` (100% = één volledige kern), `MEM USAGE / LIMIT` (gebruik en de limiet van 1,5 GiB uit `compose.yml`).

```bash
ls -lh /srv/media/films
du -sh /srv/media
```

| Onderdeel | Betekenis |
|---|---|
| `ls` | toon de inhoud van een map |
| `-l` | lange weergave: rechten, eigenaar, grootte, datum |
| `-h` | grootte leesbaar (K, M, G) |
| `du -sh` | totale grootte van de map, leesbaar; moet onder 1 GB blijven |

### 4. Eerste configuratie (via de browser, tijdelijk rechtstreeks)

1. Surf naar `http://10.20.27.132:8096` (vanaf een toestel dat media01 mag bereiken).
2. Maak het **break-glass-beheeraccount** aan: een lokaal account voor als Authentik uitvalt. Wachtwoord alleen in de wachtwoordmanager, nooit in Git of de docs.
3. Voeg een library toe: type **Films**, map `/media/films`.
4. Zet onder **Dashboard -> Afspelen -> Transcoding** hardware-acceleratie op **Geen**.

Later, als Traefik werkt:

- **Dashboard -> Netwerk -> Known proxies**: `10.20.27.131` (edge01);
- poort 8096 met de firewall afschermen zodat alleen edge01 erbij kan.

### Resultaat eerste start (2026-12-05)

| Controle                        | Resultaat                                                                                                                 |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Testmedia                       | `/srv/media/films/Brementown-Musicians.mp4`, 66,3 MiB (ruim onder 1 GB)                                                   |
| `docker compose up -d jellyfin` | image 10.11.11 gedownload, container gestart                                                                              |
| Eerste opstart                  | ~1 minuut "Jellyfin Server is loading" (database aanmaken), CPU ~100% binnen limiet, 208 MB RAM                           |
| Poort                           | luistert alleen op `10.20.27.132:8096`                                                                                    |
| Wizard                          | servernaam ingesteld, account `breakglass-admin`, library Films op `/media/films`, externe verbindingen toegestaan        |
| Library                         | filmpje herkend met poster en jaar (1935)                                                                                 |
| Afspelen in browser             | **Direct afspelen**, H264/AAC in mp4, 0 verloren frames ([bewijs](../testing/bewijs/2026-12-05-jellyfin-direct-play.png)) |

Hardware-acceleratie: staat op "Geen" (gecontroleerd 2026-12-05).

Nog te doen: known proxy (edge01) instellen, Traefik-route, firewall, OIDC.

### Het break-glassaccount

**Wat:** een lokaal beheeraccount in Jellyfin zelf (`breakglass-admin`), los van Authentik. Aangemaakt als eerste beheerder in de setup-wizard.

**Waarom:** straks loggen gebruikers in via Authentik (OIDC). Valt Authentik uit (crash, kapotte database, foute update), dan kan niemand nog inloggen, ook de beheerder niet. Met het break-glassaccount kan een beheerder er toch in om het probleem op te lossen. De naam komt van "in geval van nood, glas breken".

```
Normaal:     gebruiker ---> Authentik ---> Jellyfin
Authentik X: gebruiker ---> Authentik X     (niemand raakt binnen)
Nood:        beheerder ---> lokaal account breakglass-admin ---> Jellyfin
```

**Regels:**

| Regel | Waarom |
|---|---|
| Sterk, uniek wachtwoord, alleen in de wachtwoordmanager | het account omzeilt Authentik en dus ook MFA |
| Wachtwoord nooit in Git, docs, chat of screenshots | sectie 10 van de opdracht |
| Herkenbare naam `breakglass-admin` | in de logs zie je meteen dat het noodaccount gebruikt werd |
| Alleen gebruiken als Authentik niet werkt | normaal beheer gebeurt met een persoonlijk account via Authentik |
| Elk gebruik noteren in het proceslog (wie, wanneer, waarom) | controleerbaar en verdedigbaar |
| Wie mag het gebruiken: alleen leden van `pp-it-admins` (teamleden) | least privilege |

**Wat we documenteren:** dat het account bestaat, hoe het heet, wie het mag gebruiken en waar het wachtwoord bewaard wordt (wachtwoordmanager). **Niet** het wachtwoord zelf.

**Gebruikt bij test:** FAIL-01 (Authentik uitgevallen: nieuwe OIDC-login faalt veilig, beheerder kan nog binnen via break-glass).

## Waarom

- **Eerst zonder Authentik**: werkt Jellyfin via Traefik, en faalt het later met login, dan weet je dat de fout bij OIDC/Authentik zit en niet bij de proxy. Eén laag tegelijk.
- **Vaste versie**: geen `latest` (sectie 6.2). De SSO-plugin werkt alleen met bepaalde Jellyfin-versies.
- **Media read-only**: de container kan de bestanden niet wijzigen of verwijderen (sectie 6.8).
- **Benoemde volumes**: instellingen blijven bewaard als de container opnieuw wordt aangemaakt.
- **Limieten**: verplicht voor Jellyfin; de hele Proxmox-machine heeft maar 15 GB RAM.
- **Geen transcoding of hardware-acceleratie**: niet vereist en kost veel CPU; we testen direct play.
- **Break-glassaccount**: als Authentik uitvalt, moet een beheerder er nog in kunnen (sectie 6.8); zie hierboven.
- **Known proxy**: Jellyfin moet weten dat verzoeken van edge01 via een proxy komen, anders ziet het alle gebruikers als edge01 en werken forwarded headers niet.

## Controle

| Test                | Verwacht                                                                           |
| ------------------- | ---------------------------------------------------------------------------------- |
| `docker compose ps` | jellyfin `healthy`                                                                 |
| browser via Traefik | filmpje speelt af (direct play)                                                    |
| PRX-02              | `http://10.20.27.132:8096` werkt **niet** vanaf een gewone client (na de firewall) |

## Valkuilen

- Het mediabestand hoort **niet** in Git (`.gitignore` sluit `*.mp4` uit).
- De rechtstreekse toegang op poort 8096 is alleen tijdelijk voor de eerste configuratie.

## Goedgekeurde SSO-plugin (voor OIDC, fase 5)

De opdracht vraagt een SSO-plugin die door de docent is goedgekeurd, zonder een plugin of versie te noemen.

| | |
|---|---|
| Plugin | `K0lin/jellyfin-plugin-sso` (fork van de gearchiveerde `9p4/jellyfin-plugin-sso`) |
| Versie | **5.0.0.0** (geïnstalleerd 2026-12-08). 5.1 en hoger vereist Jellyfin 12.0, past dus niet bij 10.11.11. Geen automatische updates |
| Vereist | Jellyfin 10.11.x (`targetAbi 10.11.11.0`), past bij onze `jellyfin/jellyfin:10.11.11` |
| Goedgekeurd | docent, 2026-12-08: vrije keuze van plugin, zolang het werkt |
| Bron | https://github.com/K0lin/jellyfin-plugin-sso |

**Waarom een fork:** de originele 9p4-plugin is gearchiveerd en ondersteunt Jellyfin 10.11 niet officieel. Er bestaan meerdere forks; we kozen er één die gebouwd is voor exact onze Jellyfin-versie, en lieten die goedkeuren.

**Waarom een vaste versie:** een plugin draait binnen Jellyfin met volledige rechten. Met een vaste versie weet je welke code er draait en is de installatie reproduceerbaar (sectie 6.2). De gekozen versie noteren we hier en in het proceslog.

```mermaid
flowchart LR
    U([Gebruiker]) -->|1. Inloggen via SSO| J[Jellyfin + SSO-plugin]
    J -->|2. redirect| A[Authentik OIDC-provider]
    A -->|3. login + TOTP, groep pp-media-users?| A
    A -->|4. code via redirect URI| J
    J -->|5. code inwisselen voor tokens| A
    J -->|6. sessie| U
```

### Installatie van de plugin (2026-12-08)

1. Dashboard -> **Plugins** -> **Repositories** -> **+**: naam `SSO-Auth (K0lin)`, URL `https://raw.githubusercontent.com/k0lin/jellyfin-plugin-sso/manifest-release/manifest.json`.
2. **Catalog** -> **SSO Authentication** -> versie **5.0.0.0** -> Install.
3. Jellyfin herstarten (een plugin laadt pas na een herstart):

```bash
cd /opt/pixelpeak-enterprise-group4/media01
sudo docker compose restart jellyfin
```

| Onderdeel | Betekenis |
|---|---|
| `docker compose restart jellyfin` | herstart alleen de Jellyfin-container; de andere diensten blijven draaien |

De plugin staat in het volume `jellyfin-config` (`/config/plugins`) en blijft dus bewaard bij een herstart of nieuwe container.

**Resultaat:** My Plugins toont `SSO Authentication`, status **Active**, versie **5.0.0.0**, ontwikkelaar k0lin, repository `SSO-Auth (K0lin)`. Bewijs: `docs/testing/bewijs/2026-12-08-jellyfin-sso-plugin.png`.

**Nog niet ingevuld:** OIDC-endpoint, client ID en secret volgen als `auth.pixelpeak.test` via Traefik werkt. Zolang de plugin niet ingevuld is, verandert er niets aan de gewone Jellyfin-login (break-glass blijft werken).

**Terugdraaien:** My Plugins -> Deïnstalleren, daarna Jellyfin herstarten.

### Jellyfin achter Traefik: known proxy en `extra_hosts` (2026-12-08)

| Instelling | Waarde | Waarom |
|---|---|---|
| Dashboard -> Networking -> **Known proxies** | `10.20.27.131` | Jellyfin vertrouwt `X-Forwarded-For` alleen van Traefik; zo ziet Jellyfin het echte IP van de gebruiker (logs, sessies). Werkt alleen omdat rootless Docker het bron-IP bewaart (uitleg 18, fase 3b) |
| `extra_hosts: auth.pixelpeak.test:10.20.27.131` in `compose.yml` | via Traefik | de VM's gebruiken `10.20.0.1` als DNS, die `pixelpeak.test` niet kent; de SSO-plugin moet `auth.pixelpeak.test` vinden voor OIDC (discovery, tokens) |

Na de wijziging aan `compose.yml` (als `dockersvc`):

```bash
cd /opt/pixelpeak-enterprise-group4/media01 && docker compose up -d jellyfin
docker exec jellyfin getent hosts auth.pixelpeak.test
```

| Onderdeel | Betekenis |
|---|---|
| `docker compose up -d jellyfin` | maakt Jellyfin opnieuw aan met de `extra_hosts`-regel (volume `jellyfin-config` blijft) |
| `docker exec jellyfin getent hosts ...` | zoekt de naam op **in** de container; verwacht `10.20.27.131 auth.pixelpeak.test` |

Resultaat (2026-12-08): `10.20.27.131    auth.pixelpeak.test` -> OK. Uitgevoerd in één regel vanuit het eigen account:

```bash
sudo machinectl shell dockersvc@ /bin/bash -lc 'cd /opt/pixelpeak-enterprise-group4/media01 && docker compose up -d join-page jellyfin && docker exec jellyfin getent hosts auth.pixelpeak.test'
```

Resultaat Known proxies (2026-12-08): `10.20.27.131` ingesteld via `http://jellyfin.pixelpeak.test` (eerste toegang via Traefik, met tijdelijke hosts-regel op de laptop). Bewijs: `2026-12-08-jellyfin-known-proxies.png`. LAN-netwerken leeg gelaten: Jellyfin behandelt dan alle RFC1918-adressen als lokaal.

### OIDC via Authentik instellen (2026-12-08)

```mermaid
sequenceDiagram
    participant B as Browser
    participant J as Jellyfin + SSO-plugin
    participant A as Authentik (pp-jellyfin-oidc)
    B->>J: /sso/OID/start/authentik
    J-->>B: doorsturen naar Authentik (authorize)
    B->>A: inloggen (+ TOTP indien ingesteld)
    A->>A: binding: lid van pp-media-users?
    A-->>B: redirect naar /sso/OID/redirect/authentik met code
    B->>J: code
    J->>A: code + client secret -> tokens (via extra_hosts naar Traefik)
    J->>J: claim groups bevat pp-media-users? -> account + map Films
    J-->>B: ingelogd
```

**Authentik** (Applications -> New Application):

| Veld | Waarde | Waarom |
|---|---|---|
| Application | `jellyfin`, slug `jellyfin`, Launch URL `http://jellyfin.pixelpeak.test` | slug komt in de OIDC-adressen |
| Provider | OAuth2/OpenID, `pp-jellyfin-oidc` | |
| Authorization flow | `default-provider-authorization-implicit-consent` | interne app, geen toestemmingsscherm |
| Client type | Confidential | Jellyfin is een server en kan een secret bewaren |
| Redirect URI | **strict** `http://jellyfin.pixelpeak.test/sso/OID/redirect/authentik` (één keer) | geen wildcard |
| Signing key | authentik Self-signed Certificate | ondertekende tokens |
| Binding | alleen groep `pp-media-users` | eerste controle: wie mag de app gebruiken |

**Jellyfin** (Plug-ins -> SSO Authentication -> provider `authentik`):

| Veld | Waarde | Waarom |
|---|---|---|
| Name | `authentik` | moet gelijk zijn aan het einde van de redirect URI |
| OpenID Endpoint | `http://auth.pixelpeak.test/application/o/jellyfin/` | plugin haalt daar `.well-known/openid-configuration` |
| Client ID / secret | uit Authentik | **secret nooit in Git/docs/screenshots** |
| Enabled, Enable Authorization by Plugin | aan | |
| Enabled Folders | alleen **Films** (niet All Folders) | kleinste rechten |
| Roles | `pp-media-users` | tweede controle, in Jellyfin zelf |
| Admin Roles | leeg | niemand wordt beheerder via SSO; beheer via break-glass |
| Role Claim | `groups` | daarin zet Authentik de groepen |
| Disable OpenID HTTPS Discovery | **aan** | labo draait op http; zonder dit weigert de plugin |
| Do Not Validate OpenID Endpoints | **uit** | niet nodig (alles op `auth.pixelpeak.test`); minder uitzonderingen = veiliger |
| Scheme Override | `http` | terug-URL met http, gelijk aan de redirect URI |

Daarna Jellyfin herstarten (de plugin leest de instellingen bij het opstarten). Bewijs: `2026-12-08-authentik-jellyfin-binding.png`, `2026-12-08-jellyfin-sso-config.png`.

**Waarom twee controles (Authentik-binding én Roles in Jellyfin):** defense in depth. Wordt de binding in Authentik per ongeluk verwijderd, dan houdt Jellyfin nog steeds iedereen zonder `pp-media-users` buiten.

### Probleem: login bleef hangen op "Logging in..." (opgelost 2026-12-08)

**Symptoom:** na de login in Authentik kwam de browser terug op `/sso/OID/redirect/authentik?code=...` met de tekst "Logging in...", en daar bleef het. In Jellyfin werd geen gebruiker aangemaakt. Na F5: `invalid_grant` (dezelfde eenmalige code een tweede keer gebruikt; dat Authentik dat weigert is correct).

**Diagnose:**

| Stap | Resultaat |
|---|---|
| Jellyfin-logs | `OidcClient: Processing response`, `Is request linking: False`, geen fout: code ingewisseld |
| Dashboard -> Gebruikers | `test-media` niet aangemaakt: de laatste stap (in de browser) liep mis |
| Browser F12 -> Console (filter leeg, Preserve log aan) | `Refused to display 'http://jellyfin.pixelpeak.test/' in a frame because it set 'X-Frame-Options' to 'deny'.` |

**Oorzaak:** de pagina "Logging in..." van de SSO-plugin laadt Jellyfin in een **iframe van hetzelfde domein** om de sessie op te slaan. Traefik zette op elke route `X-Frame-Options: DENY` (middleware `security-headers`, centraal op entrypoint `web-lan`). `DENY` verbiedt alle iframes, ook van de eigen site.

```mermaid
sequenceDiagram
    participant B as Browser
    participant J as Jellyfin (via Traefik)
    B->>J: /sso/OID/redirect/authentik?code=...
    J-->>B: "Logging in..." met iframe naar jellyfin.pixelpeak.test
    B->>J: iframe laden
    J-->>B: X-Frame-Options: DENY (Traefik)
    B->>B: iframe geweigerd -> sessie niet opgeslagen
```

**Oplossing:** in `edge01/traefik/dynamic/middlewares.yml` `frameDeny: true` vervangen door `customFrameOptionsValue: "SAMEORIGIN"`.

| | `DENY` | `SAMEORIGIN` |
|---|---|---|
| andere site laadt onze pagina in een iframe (clickjacking) | geblokkeerd | geblokkeerd |
| eigen site laadt zichzelf in een iframe (SSO-plugin) | geblokkeerd | toegelaten |

Uitrollen: `git -C /opt/pixelpeak-enterprise-group4 pull` op edge01; Traefik laadt `dynamic/` live (`watch: true`), geen herstart. Controle: `curl -sI -H "Host: jellyfin.pixelpeak.test" http://10.20.27.131/ | grep -i x-frame` -> `X-Frame-Options: SAMEORIGIN` (na enkele seconden).

**Resultaat:** login via `http://jellyfin.pixelpeak.test/sso/OID/start/authentik` als `test-media` werkt; gebruiker aangemaakt door de plugin.

### Knop op het loginscherm (2026-12-08)

Dashboard -> **Huisstijl** -> **Aanmeldingsdisclaimer** (in Jellyfin 10.11 niet meer onder Algemeen):

```html
<form action="/sso/OID/start/authentik">
  <button class="raised block emby-button button-submit">
    Inloggen met PixelPeak-account
  </button>
</form>
<p>Geen account? Vraag een uitnodiging via <a href="http://join.pixelpeak.test">join.pixelpeak.test</a>.</p>
```

| Onderdeel | Betekenis |
|---|---|
| `<form action="/sso/OID/start/authentik">` | klik = naar het startadres van de SSO-plugin, provider `authentik` |
| `class="raised block emby-button button-submit"` | zelfde stijl en breedte als de gewone knop van Jellyfin |
| link naar `join.pixelpeak.test` | wie geen account heeft, weet waar een uitnodiging te vragen |

Het gewone loginformulier blijft bewust: dat is de weg voor de **break-glass**-account als Authentik uitvalt. SSO-gebruikers hebben geen lokaal wachtwoord, dus voor hen werkt dat formulier niet.

Resultaat: knop zichtbaar, login via de knop als `test-media` werkt. Bewijs: `2026-12-08-jellyfin-login-knop.png`.

| Test | Resultaat (2026-12-08) |
|---|---|
| JEL-01 mediagebruiker via OIDC, alleen Films, afspelen | PASS |
| JEL-02 playtester geweigerd door Authentik | PASS |
| Gebruikers in Jellyfin na de tests | alleen `breakglass-admin` en `test-media` |

Mogelijke verbetering: **Quick Connect** uitzetten (Dashboard -> Algemeen) als het niet gebruikt wordt; minder manieren om in te loggen.
