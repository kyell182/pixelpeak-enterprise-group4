# 08 - Jellyfin met login via Authentik

> **In het kort:** we bouwden Jellyfin op media01 in drie lagen: eerst zonder login, dan achter Traefik, ten slotte met login via Authentik (OpenID Connect). Hier staat ook ons break-glassaccount, hoe OIDC werkt (redirect, code, tokens, claims) en hoe we een hangende login methodisch onderzochten.
>
> | | |
> |---|---|
> | **Voorkennis** | [06](06-docker.md), [09](09-authentik.md), [12](12-authentik-groepen-accounts.md), [18](18-rootless-docker.md), [19](19-traefik.md) |
> | **Kernbegrippen** | direct play, benoemd volume, break-glass, known proxy / `X-Forwarded-For`, OIDC (client ID/secret, redirect URI, scopes, claim `groups`), `X-Frame-Options` |
> | **Tests** | JEL-01, JEL-02 (PASS 2026-12-08), PRX-02, FAIL-01, VPN-04 |

## Wat

```mermaid
flowchart LR
    U([Mediagebruiker]) -- "http://jellyfin.pixelpeak.test" --> T["Traefik<br/>edge01"]
    T -- "10.20.27.132:8096" --> J["Jellyfin + SSO-plugin<br/>media01"]
    J -- "OIDC: wie ben je, welke groep?" --> A["Authentik<br/>media01"]
    U -. "rechtstreeks :8096<br/>dicht door firewall" .-x J
```

Drie lagen, in deze volgorde gebouwd:

| Laag | Wat | Stap |
|---|---|---|
| 1. Jellyfin zelf | container, testfilmpje, break-glassaccount, direct play | 1-4 |
| 2. Achter Traefik | naam `jellyfin.pixelpeak.test`, known proxy, `extra_hosts` | 5 |
| 3. Login via Authentik | SSO-plugin, OIDC-provider, alleen `pp-media-users` | 6-9 |

## Hoe

### 1. Testmedia (op media01)

```bash
sudo mkdir -p /srv/media/films
sudo wget -O /srv/media/films/Brementown-Musicians.mp4 "https://archive.org/download/pdcartooncollection/Brementown%20Musicians%20UB%20Iwerks%20ComiColor.mp4"
du -sh /srv/media
```

| Onderdeel | Betekenis |
|---|---|
| `mkdir -p` | maak de map, ook tussenliggende; geen fout als ze bestaat |
| `/srv/media/films` | `/srv` is in Linux bedoeld voor data die een server aanbiedt |
| `wget -O <pad>` | download en bewaar onder deze naam (zonder spaties) |
| `"https://archive.org/..."` | de publieke testvideo uit de opdracht (publiek domein); `%20` is een spatie in een URL |
| `du -sh` | totale grootte, leesbaar; moet onder 1 GB blijven |

### 2. De container in `media01/compose.yml`

| Regel | Betekenis |
|---|---|
| `image: jellyfin/jellyfin:10.11.11` | officieel image, **vaste versie**; moet passen bij de SSO-plugin (stap 6) |
| `restart: unless-stopped` | automatisch herstarten, tenzij wij hem stopten |
| `ports: "10.20.27.132:8096:8096"` | alleen op het labadres van media01 |
| `JELLYFIN_PublishedServerUrl=http://jellyfin.pixelpeak.test` | het adres waarmee Jellyfin zichzelf aankondigt: de naam via Traefik |
| `extra_hosts: "auth.pixelpeak.test:10.20.27.131"` | de container vindt `auth.pixelpeak.test` via Traefik (stap 5) |
| `jellyfin-config:/config`, `jellyfin-cache:/cache` | benoemde volumes: instellingen, database en plugins blijven bewaard |
| `/srv/media:/media:ro` | de mediamap, read-only: de container kan niets wijzigen of wissen |
| `mem_limit: 1536m` / `cpus: 1.0` | maximaal 1,5 GB geheugen en één kern |
| `healthcheck: curl -fs .../health`, `start_period: 60s` | Docker controleert `/health`; de eerste 60 s tellen mislukkingen niet |
| `networks: apps` | in het applicatienetwerk, niet bij Authentik of de database |

### 3. Starten en controleren

media01 draait rootless Docker (uitleg [18](18-rootless-docker.md)):

```bash
sudo machinectl shell dockersvc@
cd /opt/pixelpeak-enterprise-group4/media01
docker compose up -d jellyfin
docker compose ps jellyfin
docker compose logs -f jellyfin
docker stats --no-stream jellyfin
exit
```

| Onderdeel | Betekenis |
|---|---|
| `sudo machinectl shell dockersvc@` | sessie als het dienstaccount van de rootless Docker |
| `up -d jellyfin` | maak en start alleen Jellyfin, op de achtergrond |
| `ps jellyfin` | status; na ±1 minuut `healthy` |
| `logs -f` | logboek volgen (stoppen met `Ctrl+C`) |
| `stats --no-stream` | één keer CPU en geheugen tonen; `MEM USAGE / LIMIT` toont de limiet van 1,5 GiB |

Als je eigen account:

```bash
curl -s http://10.20.27.132:8096/health; echo
sudo ss -tlnp | grep 8096
```

| Onderdeel | Betekenis |
|---|---|
| `curl -s .../health` | gezondheidspagina, stil; verwacht `Healthy` (eerste keer even `Jellyfin Server is loading`) |
| `; echo` | nieuwe regel na het antwoord |
| `ss -tlnp` | luisterende TCP-poorten (`-t` TCP, `-l` luisterend, `-n` getallen, `-p` programma) |
| `\| grep 8096` | alleen poort 8096; verwacht `10.20.27.132:8096`, niet `0.0.0.0` |

### 4. Eerste configuratie en het break-glassaccount

1. Wizard: servernaam, account **`breakglass-admin`**, library **Films** op `/media/films`, externe verbindingen toegestaan (Traefik is een ander toestel).
2. **Dashboard -> Afspelen -> Transcoding**: hardware-acceleratie op **Geen**.

**Het break-glassaccount** is een lokaal beheeraccount in Jellyfin zelf, los van Authentik. Valt Authentik uit, dan kan niemand nog via SSO inloggen; met dit account kan een beheerder er toch in.

```mermaid
flowchart LR
    G["Gebruiker"] --> A["Authentik"] --> J["Jellyfin"]
    B["Beheerder in nood"] -- "lokaal account<br/>breakglass-admin" --> J
    A -. "valt uit" .-x J
```

| Regel | Waarom |
|---|---|
| sterk, uniek wachtwoord, alleen in de wachtwoordmanager | het account omzeilt Authentik en dus ook MFA |
| nooit in Git, docs, chat of screenshots | sectie 10 van de opdracht |
| herkenbare naam `breakglass-admin` | in de logs zie je meteen dat het noodaccount gebruikt werd |
| alleen gebruiken als Authentik niet werkt; elk gebruik in het proceslog | controleerbaar en verdedigbaar |
| alleen teamleden (`pp-it-admins`) | kleinste rechten |

### 5. Achter Traefik: known proxy en `extra_hosts`

| Instelling | Waarde | Waarom |
|---|---|---|
| Dashboard -> **Netwerken** -> **Bekende proxy's** | `10.20.27.131` | Jellyfin vertrouwt `X-Forwarded-For` alleen van Traefik en ziet zo het echte IP van de gebruiker. Werkt alleen omdat rootless Docker het bron-IP bewaart ([18](18-rootless-docker.md)) |
| **LAN-netwerken** | `10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 100.64.0.0/10` (sinds 2026-12-11; eerst leeg) | welke bronnen Jellyfin als **lokaal** ziet. Leeg = alleen de private reeksen; het tailnet (`100.64.0.0/10`) valt daar buiten, en externe toegang staat uit. Zie Valkuilen: "Via Tailscale terug op het loginscherm" |
| `extra_hosts` in `compose.yml` | `auth.pixelpeak.test:10.20.27.131` | de VM's gebruiken DNS `10.20.0.1`, die `pixelpeak.test` niet kent; de SSO-plugin moet Authentik vinden |

Controle als je eigen account:

```bash
sudo machinectl shell dockersvc@ /bin/bash -lc 'docker exec jellyfin getent hosts auth.pixelpeak.test'
```

| Onderdeel | Betekenis |
|---|---|
| `/bin/bash -lc '...'` | één commando als `dockersvc`, daarna terug |
| `docker exec jellyfin getent hosts ...` | zoekt de naam op **in** de container; verwacht `10.20.27.131 auth.pixelpeak.test` |

Een wijziging aan Bekende proxy's geldt pas na een herstart: `docker compose restart jellyfin` (als `dockersvc`).

### 6. De SSO-plugin kiezen en installeren

De opdracht vraagt een plugin die de docent goedkeurt, zonder er een te noemen.

| | |
|---|---|
| Plugin | `K0lin/jellyfin-plugin-sso`, fork van de gearchiveerde `9p4/jellyfin-plugin-sso` |
| Versie | **5.0.0.0**: 5.0.x hoort bij Jellyfin 10.8-10.11; 5.1 en hoger vereist Jellyfin 12 |
| Goedgekeurd | docent, 2026-12-08: vrije keuze, zolang het werkt |
| Bron | https://github.com/K0lin/jellyfin-plugin-sso |

1. Dashboard -> **Plug-ins** -> **Repositories** -> **+**: `SSO-Auth (K0lin)`, `https://raw.githubusercontent.com/k0lin/jellyfin-plugin-sso/manifest-release/manifest.json`.
2. **Catalog** -> **SSO Authentication** -> versie **5.0.0.0** -> Install.
3. Jellyfin herstarten. Controle: **My Plugins** toont `SSO Authentication`, Active, 5.0.0.0.

Een plugin draait binnen Jellyfin met volledige rechten: daarom een **vaste versie** en geen automatische updates.

### 7. OIDC-provider in Authentik

Authentik -> **Applicaties** -> **New Application** (wizard):

| Veld | Waarde | Waarom |
|---|---|---|
| Application, slug | `jellyfin`, `jellyfin` | de slug komt in de OIDC-adressen: `/application/o/jellyfin/` |
| Launch URL | `http://jellyfin.pixelpeak.test` | knop in de bibliotheek van de gebruiker |
| Provider | OAuth2/OpenID, naam `pp-jellyfin-oidc` | |
| Authorization flow | `default-provider-authorization-implicit-consent` | interne app: geen extra toestemmingsscherm |
| Client type | Confidential | Jellyfin is een server en kan een secret bewaren |
| Redirect URI | **strict** `http://jellyfin.pixelpeak.test/sso/OID/redirect/authentik` (één keer) | geen wildcard: tokens kunnen nergens anders heen |
| Signing key | authentik Self-signed Certificate | ondertekende tokens |
| Scopes | standaard (`openid`, `email`, `profile`) | `profile` bevat in Authentik de claim `groups` |
| Binding | alleen groep **`pp-media-users`** | eerste controle: wie mag de app gebruiken |

De **client ID** is geen geheim; het **client secret** wel: nooit in Git, docs of screenshots.

### 8. De plugin invullen in Jellyfin

Plug-ins -> SSO Authentication -> Instellingen -> provider `authentik`:

| Veld | Waarde | Waarom |
|---|---|---|
| Name of OpenID Provider | `authentik` | moet gelijk zijn aan het einde van de redirect URI |
| OpenID Endpoint | `http://auth.pixelpeak.test/application/o/jellyfin/` | de plugin haalt daar `.well-known/openid-configuration` |
| Client ID / secret | uit Authentik | |
| Enabled, Enable Authorization by Plugin | aan | |
| Enabled Folders | alleen **Films** (niet All Folders) | kleinste rechten |
| Roles | `pp-media-users` | tweede controle, in Jellyfin zelf |
| Admin Roles | leeg | niemand wordt beheerder via SSO; beheer via break-glass |
| Role Claim | `groups` | daarin zet Authentik de groepen |
| Disable OpenID HTTPS Discovery | **aan** | het labo draait op http; anders weigert de plugin |
| Do Not Validate OpenID Endpoints | **uit** | niet nodig (alles op `auth.pixelpeak.test`); minder uitzonderingen = veiliger |
| Scheme Override | `http` | terug-URL met http, gelijk aan de redirect URI |

Save en Jellyfin herstarten.

```mermaid
sequenceDiagram
    participant B as Browser
    participant J as Jellyfin + plugin
    participant A as Authentik
    B->>J: /sso/OID/start/authentik
    J-->>B: doorsturen naar Authentik
    B->>A: inloggen
    A->>A: binding: lid van pp-media-users?
    A-->>B: redirect naar /sso/OID/redirect/authentik?code=...
    B->>J: code
    J->>A: code + client secret -> tokens (via extra_hosts naar Traefik)
    J->>J: claim groups bevat pp-media-users? -> account + map Films
    J-->>B: "Logging in..." slaat de sessie op (iframe) -> startscherm
```

**Twee controles** (binding in Authentik én Roles in Jellyfin) is defense in depth: verdwijnt de binding per ongeluk, dan houdt Jellyfin nog iedereen zonder `pp-media-users` buiten.

### 9. Knop op het loginscherm

Dashboard -> **Huisstijl** -> **Aanmeldingsdisclaimer** (in 10.11 niet meer onder Algemeen):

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
| `<form action="/sso/OID/start/authentik">` | klik = naar het startadres van de plugin, provider `authentik` |
| `class="raised block emby-button button-submit"` | zelfde stijl als de gewone knop van Jellyfin |
| link naar `join.pixelpeak.test` | wie geen account heeft, weet waar een uitnodiging te vragen |

Het gewone loginformulier blijft: dat is de weg voor `breakglass-admin`. SSO-gebruikers hebben geen lokaal wachtwoord.

## Waarom

- **Eén laag tegelijk**: werkt Jellyfin eerst zonder login, dan ligt een latere fout bij OIDC en niet bij de container of de proxy.
- **Vaste versies** (Jellyfin 10.11.11, plugin 5.0.0.0): reproduceerbaar (sectie 6.2), en de plugin moet bij de Jellyfin-versie passen.
- **Media read-only, benoemde volumes, limieten**: sectie 6.8 en 6.2; de Proxmox-host heeft weinig RAM.
- **Geen transcoding**: niet vereist en zwaar; we testen direct play.
- **Break-glass**: een beheerder moet erin kunnen als Authentik uitvalt (sectie 6.8, FAIL-01).
- **Known proxy**: zonder ziet Jellyfin elke gebruiker als edge01.
- **OIDC in plaats van forward auth**: Jellyfin heeft eigen apps en sessies; met OIDC weet Jellyfin zelf wie de gebruiker is.
- **Strikte redirect URI, alleen Films, geen Admin Roles**: kleinste rechten.

## Controle

| Test | Verwacht | Resultaat |
|---|---|---|
| eerste start (2026-12-05) | `healthy`, poort alleen op `10.20.27.132` | OK; ~1 min "loading", 208 MB RAM |
| afspelen | **direct play**, geen transcoding | OK: H264/AAC, 0 verloren frames ([bewijs](../testing/bewijs/2026-12-05-jellyfin-direct-play.png)) |
| `getent hosts auth.pixelpeak.test` in de container | `10.20.27.131` | OK (2026-12-08) |
| Bekende proxy's | `10.20.27.131` | OK ([bewijs](../testing/bewijs/2026-12-08-jellyfin-known-proxies.png)) |
| plugin | Active, 5.0.0.0 | OK ([bewijs](../testing/bewijs/2026-12-08-jellyfin-sso-plugin.png)) |
| **JEL-01** | `test-media` logt in via Authentik, ziet alleen Films, speelt af | **PASS** 2026-12-08 ([bewijs](../testing/bewijs/2026-12-08-JEL-01-test-media-sso.png)) |
| **JEL-02** | `test-playtester` wordt geweigerd | **PASS** 2026-12-08: Authentik "Toestemming geweigerd" ([bewijs](../testing/bewijs/2026-12-08-JEL-02-playtester-geweigerd.png)) |
| gebruikers in Jellyfin | alleen `breakglass-admin` en `test-media` | OK ([bewijs](../testing/bewijs/2026-12-08-jellyfin-gebruikers-na-sso.png)) |
| loginknop | knop zichtbaar, login via knop werkt | OK ([bewijs](../testing/bewijs/2026-12-08-jellyfin-login-knop.png)) |
| PRX-02 | `http://10.20.27.132:8096` niet bereikbaar vanaf een gewone client | wacht op de firewall (blok 1) |
| FAIL-01 | Authentik gestopt (2026-12-11) | open sessie blijft werken; nieuwe SSO-login: "Error processing request." (uitleg 15, stap 9) |
| WebSocket via Traefik | `test-media`, F12 -> Network -> Socket (2026-12-11) | `socket?...` -> `101 Switching Protocols`, `KeepAlive`-berichten; de `api_key` in de URL is een sessietoken: weggewerkt in het bewijs, daarna uitgelogd |
| IAM-06 (open sessie) | `test-media` gedeactiveerd in Authentik (2026-12-11) | open sessie blijft werken; eindigt pas na "Deze gebruiker uitschakelen" in Jellyfin (uitleg 14) |
| VPN-01 | gsm via Tailscale, `test-media` via SSO (2026-12-11) | PASS: afspelen werkt, na `100.64.0.0/10` bij de LAN-netwerken |
| VPN-04 | | volgt |

## Valkuilen

**Via Tailscale terug op het loginscherm** (2026-12-11, gsm via Tailscale)

| Stap | Wat we zagen |
|---|---|
| Symptoom | op de gsm (Tailscale): knop "Inloggen met PixelPeak-account" -> inloggen als `test-media` lukt in Authentik -> terug op het loginscherm van Jellyfin, zonder foutmelding |
| Authentik | event "Geautoriseerde applicatie" `jellyfin` voor `test-media`, Android: Authentik deed zijn werk |
| Jellyfin-log | `Authentication request for "test-media" forbidden: remote access disabled and user not in local network (IP: "100.65.197.88")` en bij de SSO-poging `CustomAuthentication was forbidden` |
| Oorzaak | Traefik geeft het echte IP door (`X-Forwarded-For`), Jellyfin vertrouwt dat (known proxy) en ziet een **Tailscale-adres**. Dat valt niet in de standaard LAN-netwerken van Jellyfin -> "op afstand" -> geweigerd. Vanaf de pc werkte het wel: via de school-VPN komt die binnen als `10.21.2.100` (in `10.0.0.0/8`) |
| Oplossing | Dashboard -> Netwerken -> **LAN-netwerken**: `10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 100.64.0.0/10` (de standaard + het tailnet; een ingevuld veld vervangt de standaard), opslaan, eventueel `docker compose restart jellyfin` als `dockersvc` |
| Bewust niet in Traefik | het echte IP niet doorgeven zou iedereen "lokaal" maken, de logs waardeloos maken en het werk rond het bron-IP (uitleg 18) ongedaan maken |

Eerder die middag gaf dezelfde gsm `User account has been disabled`: `test-media` stond nog uitgeschakeld in Jellyfin van de IAM-06-test. Wie een gebruiker terug toelaat, zet hem in **Authentik én Jellyfin** weer aan.


**Login blijft hangen op "Logging in..."** (2026-12-08, opgelost)

| Stap | Wat we zagen |
|---|---|
| Jellyfin-logs | `Processing response`, geen fout: de code werd ingewisseld |
| Dashboard -> Gebruikers | gebruiker niet aangemaakt: de laatste stap in de browser liep mis |
| Browser F12 -> Console (filter leeg, "Preserve log" aan) | `Refused to display ... in a frame because it set 'X-Frame-Options' to 'deny'` |

De pagina "Logging in..." laadt Jellyfin in een **iframe van hetzelfde domein** om de sessie op te slaan. Traefik zette op elke route `X-Frame-Options: DENY`. Oplossing in `edge01/traefik/dynamic/middlewares.yml`: `customFrameOptionsValue: "SAMEORIGIN"`.

| | `DENY` | `SAMEORIGIN` |
|---|---|---|
| andere site laadt onze pagina in een iframe (clickjacking) | geblokkeerd | geblokkeerd |
| eigen site laadt zichzelf in een iframe (SSO-plugin) | geblokkeerd | toegelaten |

Traefik herlaadt `dynamic/` live; na `git pull` op edge01 enkele seconden wachten. Controle: `curl -sI -H "Host: jellyfin.pixelpeak.test" http://10.20.27.131/ | grep -i x-frame`.

**Andere valkuilen**

- **F5 op "Logging in..." geeft `invalid_grant`**: de code werkt maar één keer; Authentik weigert hergebruik terecht. Begin opnieuw in een nieuw incognitovenster.
- **Velden heten anders dan in handleidingen**: Huisstijl in plaats van Algemeen, Bekende proxy's in plaats van Known proxies.
- **Rechtstreeks `10.20.27.132:8096` vanaf een laptop via VPN** (`wt0`, bron `100.78.x`) gaf sinds rootless geen HTTP-antwoord; vanaf edge01 wel. Niet verder onderzocht: rechtstreekse toegang gaat toch dicht. Gebruik `http://jellyfin.pixelpeak.test`.
- **Het mediabestand hoort niet in Git** (`.gitignore` sluit `*.mp4` uit).
- **Screenshots** zonder client secret en zonder `code=` of `api_key=` in de adresbalk.
- **Quick Connect uit** (2026-12-11, Dashboard -> Algemeen -> "Quick Connect inschakelen op deze server" uitgevinkt): daarmee kon een ingelogde gebruiker met een code van 6 tekens een ander toestel aanmelden, buiten Authentik om. Een extra sessie die je bij offboarding makkelijk vergeet. Bewijs `2026-12-11-jellyfin-quick-connect-uit.png`.
