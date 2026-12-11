# 19 - Traefik op edge01 (reverse proxy)

> **In het kort:** Traefik is bij ons de enige normale ingang voor alle webapplicaties: het kijkt naar de naam in de aanvraag (`Host`) en stuurt door naar de juiste backend. We tonen entrypoints, routers, services en middlewares, de centrale security headers, forward auth en waarom beveiligde routes bij ons fail-closed zijn.
>
> | | |
> |---|---|
> | **Voorkennis** | [06](06-docker.md), [10](10-repo-op-vm.md), [18](18-rootless-docker.md) |
> | **Kernbegrippen** | reverse proxy, entrypoint, router, service, middleware, file provider, forward auth, fail-closed, security headers (`X-Frame-Options`) |
> | **Tests** | PRX-01 tot PRX-03, WEB-01, IAM-02, MAP-03 |

> **Docker op edge01 is rootless** sinds 2026-12-08 (uitleg [18](18-rootless-docker.md)). Waar hieronder `sudo docker compose ...` staat (zo werd het toen uitgevoerd), gebruik je nu: `sudo machinectl shell dockersvc@`, dan `cd /opt/pixelpeak-enterprise-group4/edge01 && docker compose ...` zonder sudo.

## Wat

Traefik is de **reverse proxy** van PixelPeak: het enige normale toegangspunt voor alle webapplicaties (opdracht 6.5). Een browser vraagt bv. `http://jellyfin.pixelpeak.test`; Traefik op edge01 kijkt naar de naam in de aanvraag (de `Host`-header) en stuurt de aanvraag door naar de juiste backend op media01 of game01.

- Container `traefik` op edge01, poort `10.20.27.131:80`.
- Zes webnamen op één IP-adres. Overzicht van routes, middlewares en status: [`docs/access/reverse-proxy.md`](../access/reverse-proxy.md).
- Minecraft gaat **niet** via Traefik (geen HTTP; rechtstreeks naar game01, uitleg 17).

### Schema

```mermaid
flowchart LR
    C["Browser<br/>(lab of school-VPN)"] -- "http :80<br/>Host: jellyfin.pixelpeak.test" --> T["Traefik<br/>edge01 10.20.27.131"]
    T --> H["security-headers<br/>(op elke route)"]
    H --> R{"router<br/>op hostname"}
    R -- "join" --> J["media01:8081"]
    R -- "auth" --> A["media01:9000"]
    R -- "jellyfin" --> JF["media01:8096"]
    R -- "admin / map / traefik" --> FA{"forward auth<br/>Authentik"}
    FA -- "toegelaten" --> P["media01:8082<br/>game01:8080<br/>dashboard"]
    FA -- "niet toegelaten" --> X["geweigerd<br/>(fail-closed)"]
    R -- "onbekende naam" --> N["404"]
```

### Wat een aanvraag doorloopt

```mermaid
sequenceDiagram
    participant B as Browser
    participant T as Traefik (edge01)
    participant AK as Authentik (media01:9000)
    participant BE as Backend (bv. adminapp)
    B->>T: GET / Host: admin.pixelpeak.test
    T->>T: security-headers, X-authentik-* van de client wissen
    T->>AK: mag dit? (forwardAuth)
    alt geen sessie
        AK-->>T: 302 naar login
        T-->>B: 302 naar auth.pixelpeak.test
    else toegelaten
        AK-->>T: 200 + X-authentik-username, -groups
        T->>BE: aanvraag + X-authentik-*-headers
        BE-->>B: pagina
    else geweigerd of Authentik weg
        AK-->>T: 403 / 404 / geen antwoord
        T-->>B: geweigerd, backend krijgt niets
    end
```

## Hoe

Alle commando's op edge01, in de gedeelde map (uitleg 10, stap 7):

```bash
cd /opt/pixelpeak-enterprise-group4/edge01
```

### 0. Versie vastleggen

```bash
curl -s "https://hub.docker.com/v2/repositories/library/traefik/tags?page_size=100&ordering=last_updated" | grep -o '"name":"v3\.[0-9]*\.[0-9]*"' | sort -uV | tail -3
```

| Onderdeel | Betekenis |
| --- | --- |
| `hub.docker.com/v2/repositories/library/traefik/tags` | tags van het officiële Traefik-image (`library/` = officieel image) |
| `grep -o '"name":"v3\.X\.X"'` | alleen vaste versies `v3.x.y`, geen `latest` of `v3` die verschuiven |
| `sort -uV \| tail -3` | sorteer op versienummer, dubbels weg, toon de nieuwste |

Resultaat (2026-12-08): **`traefik:v3.8.1`**.

### 1. Compose

Zie [`edge01/compose.yml`](../../edge01/compose.yml).

| Instelling | Waarde | Waarom |
| --- | --- | --- |
| `image` | `traefik:v3.8.1` | vaste versie-tag |
| `ports` | `10.20.27.131:80:80` | alleen het labadres; verkeer via Tailscale komt binnen via DNAT in de firewall (fase 5, ADR-B1-03). Poort `8080` (intern) wordt **niet** gepubliceerd |
| `volumes` | `traefik.yml` en `dynamic/`, allebei `:ro` | de container kan zijn eigen config niet wijzigen |
| geen Docker-socket | - | de backends staan op andere VM's, labels kunnen dus niet; de file provider volstaat. Wie de socket heeft, is root op de host |
| `read_only: true` | - | het bestandssysteem van de container is alleen-lezen |
| `cap_drop: ALL` + `cap_add: NET_BIND_SERVICE` | - | geen enkel Linux-recht behalve poort 80 openen (< 1024) |
| `no-new-privileges` | - | een proces in de container kan geen extra rechten krijgen |
| `mem_limit` / `cpus` | `256m` / `0.5` | edge01 heeft maar 1,5 GB RAM en draait later ook CoreDNS en Tailscale |
| `healthcheck` | `traefik healthcheck --ping` | vraagt `/ping` op het interne entrypoint |

### 2. Static config: `traefik.yml`

Zie [`edge01/traefik/traefik.yml`](../../edge01/traefik/traefik.yml). Wordt **alleen bij het starten** gelezen.

| Sleutel | Waarde | Betekenis |
| --- | --- | --- |
| `global.checkNewVersion` / `sendAnonymousUsage` | `false` | geen verbinding naar buiten, geen telemetrie |
| `entryPoints.web-lan` | `:80` | het entrypoint voor het labnet (en de school-VPN) |
| `entryPoints.web-lan.http.middlewares` | `security-headers@file` | de security headers staan **centraal** op het entrypoint: elke route krijgt ze, ook een nieuwe die iemand vergeet |
| `providers.file` | `directory: /etc/traefik/dynamic`, `watch: true` | routes komen uit bestanden; een wijziging is meteen actief |
| `api.dashboard` / `api.insecure` | `true` / `false` | het dashboard bestaat, maar **niet** open op poort 8080; alleen via een router met forward auth |
| `ping` | `{}` | `/ping` voor de healthcheck |
| `log.level` | `INFO` | fouten en waarschuwingen in de log |
| `accessLog.fields.headers.defaultMode` | `drop` | een regel per aanvraag, maar **zonder headers**: geen cookies of `Authorization` in de log |

### 3. Dynamic config: routes en middlewares

Map [`edge01/traefik/dynamic/`](../../edge01/traefik/dynamic/), één bestand per route:

| Bestand | Router | Backend | Extra |
| --- | --- | --- | --- |
| `middlewares.yml` | - | - | `security-headers`: `nosniff`, `X-Frame-Options: SAMEORIGIN` (eerst `DENY`, aangepast 2026-12-08 voor de SSO-login van Jellyfin, zie uitleg [08](08-jellyfin.md)), `Referrer-Policy` (workshop Ch8) |
| `join.yml` | `join` | `10.20.27.132:8081` | publiek |
| `auth.yml` | `auth` | `10.20.27.132:9000` | Authentik zelf |
| `jellyfin.yml` | `jellyfin` | `10.20.27.132:8096` | `observability.accessLogs: false` |
| `admin.yml` | `admin` | `10.20.27.132:8082` | middleware `protected` |
| `map.yml` | `map` | `10.20.27.133:8080` | middleware `protected` |
| `dashboard.yml` | `dashboard` | `api@internal` | middleware `protected` |
| `forward-auth.yml` | `protected-outpost` | `10.20.27.132:9000/outpost.goauthentik.io` | middlewares voor forward auth (stap 4) |

Een route ziet er zo uit (`join.yml`):

```yaml
http:
  routers:
    join:
      rule: "Host(`join.pixelpeak.test`)"
      entryPoints:
        - web-lan
      service: join
  services:
    join:
      loadBalancer:
        servers:
          - url: "http://10.20.27.132:8081"
```

| Onderdeel | Betekenis |
| --- | --- |
| `routers.join` | naam van de router; staat in de accesslog als `join@file` (`@file` = uit de file provider) |
| `rule: Host(...)` | deze router neemt alleen aanvragen voor die naam |
| `entryPoints: web-lan` | alleen via poort 80 op het labadres |
| `service` / `loadBalancer.servers.url` | waar de aanvraag naartoe gaat: labadres + poort van de backend |

**Jellyfin zonder accesslog**: Jellyfin zet tokens in de URL (`?api_key=...`). De accesslog bewaart het volledige pad, dus zou die tokens opslaan (opdracht 6.5: geen gevoelige URL's of tokens onnodig bewaren). Daarom `observability.accessLogs: false` op die ene router (kan sinds Traefik v3.3). Fouten blijven zichtbaar in de gewone Traefik-log en in de log van Jellyfin.

### 4. Forward auth (`forward-auth.yml`)

Gebaseerd op workshop Ch10 (modeloplossing), aangepast voor backends op andere VM's.

| Onderdeel | Wat | Waarom |
| --- | --- | --- |
| `strip-authentik-headers` | zet `X-authentik-username`, `-groups`, `-email`, ... op leeg | een client die zelf `X-authentik-username: akadmin` meestuurt, mag zich niet als iemand anders voordoen. Een lege waarde in `customRequestHeaders` **verwijdert** de header |
| `authentik-forward` | `forwardAuth` naar `http://10.20.27.132:9000/outpost.goauthentik.io/auth/traefik` | Traefik vraagt bij elke aanvraag aan de embedded outpost van Authentik: mag dit? |
| `trustForwardHeader: true` | Traefik geeft `X-Forwarded-Host`/`-Uri` door aan Authentik | Authentik moet weten welke site gevraagd wordt. Veilig hier: `web-lan` vertrouwt geen `X-Forwarded-*` van clients (geen `forwardedHeaders.trustedIPs`), dus die headers komen altijd van Traefik zelf |
| `maxResponseBodySize: 1048576` | Traefik leest max. 1 MiB van het antwoord van Authentik | zonder limiet geeft Traefik een waarschuwing; een weigerpagina is ±6 KB |
| `authResponseHeaders` | de 7 `X-authentik-*`-headers | na een toelating geeft Traefik de identiteit door aan de backend (bv. de adminapp toont de gebruiker) |
| `protected` (chain) | eerst wissen, dan controleren | één naam voor elke beveiligde route; de volgorde is belangrijk |
| router `protected-outpost`, `priority: 100` | het pad `/outpost.goauthentik.io/` op admin/map/traefik gaat naar Authentik, **zonder** forward auth | dat pad is de login-callback; met forward auth erop ontstaat een lus. Hogere prioriteit dan de gewone router van dezelfde host |

**Fail-closed**: geeft Authentik geen `2xx` (weigering, geen provider, of Authentik onbereikbaar), dan stuurt Traefik de aanvraag **niet** door. De backend krijgt niets.

Wat in Authentik moet gebeuren (provider per host, outpost, groepsbindingen): zie [`docs/access/reverse-proxy.md`](../access/reverse-proxy.md), "Te doen in Authentik".

### 5. Starten en controleren

```bash
git -C /opt/pixelpeak-enterprise-group4 pull
sudo docker compose config --quiet && echo CONFIG-OK
sudo docker compose up -d
sudo docker compose ps
sudo ss -tlnp | grep -E ':80 |:8080 '
```

| Onderdeel | Betekenis |
| --- | --- |
| `git -C <map> pull` | nieuwste versie ophalen zonder eerst naar de map te gaan; **zonder** `sudo` (groep `pixelpeak`) |
| `config --quiet` | controleert de compose op fouten zonder iets te starten |
| `up -d` | image ophalen en container op de achtergrond starten |
| `ps` | status; `(healthy)` = `/ping` antwoordt |
| `ss -tlnp \| grep` | alleen `10.20.27.131:80` mag luisteren, geen `8080` |

### 6. Testen zonder DNS (`curl -H "Host: ..."`)

Er is nog geen DNS voor `pixelpeak.test` (fase 3). Met `-H "Host: ..."` doet curl alsof de browser die naam vraagt, terwijl de verbinding naar het IP gaat.

```bash
curl -sI -H "Host: join.pixelpeak.test" http://10.20.27.131/
curl -s -o /dev/null -w '%{http_code}\n' -H "Host: bestaatniet.pixelpeak.test" http://10.20.27.131/
curl -m 3 http://10.20.27.131:8080/ping; echo "exit $?"
curl -sI -H "Host: admin.pixelpeak.test" http://10.20.27.131/ | grep -iE "^HTTP|X-Powered-By"
curl -sI -H "Host: admin.pixelpeak.test" -H "X-authentik-username: akadmin" http://10.20.27.131/ | grep -iE "^HTTP|X-Powered-By"
sudo docker compose logs --tail 10 traefik
```

| Onderdeel | Betekenis |
| --- | --- |
| `curl -sI` | alleen de headers van het antwoord tonen (`-s` = geen voortgangsbalk) |
| `-H "Host: ..."` | de naam waarop Traefik de router kiest |
| `-o /dev/null -w '%{http_code}\n'` | de pagina weggooien, alleen de statuscode tonen |
| `-m 3` | na 3 seconden opgeven |
| `echo "exit $?"` | foutcode van curl: `7` = verbinding geweigerd (poort niet bereikbaar) |
| `X-authentik-username: akadmin` | spoof-test: doen alsof we de beheerder zijn |
| `grep -iE "^HTTP\|X-Powered-By"` | statusregel + wie antwoordde (`authentik` = Authentik, niet Traefik of de backend) |
| `logs --tail 10` | accesslog: bronadres, status, router (`join@file`), backend-URL |

Vanaf de beheer-pc (PowerShell) hetzelfde met `curl.exe -I -H "Host: join.pixelpeak.test" http://10.20.27.131/` (`curl.exe`, want `curl` is in PowerShell een andere opdracht).

### 7. Testen via de naam in de browser (tijdelijk hosts-bestand)

Een browser vraagt eerst aan de DNS-server welk IP bij `jellyfin.pixelpeak.test` hoort. `.test` is gereserveerd voor tests (RFC 6761): geen enkele DNS-server buiten het lab kent die naam. Tot CoreDNS draait (fase 3) zet je de namen zelf in het hosts-bestand van de pc; Windows leest dat bestand vóór het een DNS-server vraagt.

Kladblok **als administrator**, bestand `C:\Windows\System32\drivers\etc\hosts`, regel toevoegen:

```
10.20.27.131 join.pixelpeak.test auth.pixelpeak.test jellyfin.pixelpeak.test admin.pixelpeak.test map.pixelpeak.test traefik.pixelpeak.test
```

```powershell
ipconfig /flushdns
Resolve-DnsName jellyfin.pixelpeak.test
```

| Onderdeel | Betekenis |
| --- | --- |
| `ipconfig /flushdns` | oude (mislukte) DNS-antwoorden uit de cache van Windows wissen |
| `Resolve-DnsName` | toont welk IP Windows nu gebruikt; moet `10.20.27.131` zijn |

Surf dan naar `http://join.pixelpeak.test` (met `http://` erbij, anders zoekt de browser de naam op internet). Jellyfin WebSocket: aanmelden, F12 -> Network -> filter **WS** -> pagina herladen -> `/socket` moet `101 Switching Protocols` geven.

**Regel weer verwijderen zodra CoreDNS draait**, anders test je in fase 3 het hosts-bestand in plaats van de DNS.

Sinds CoreDNS draait (2026-12-08) is het hosts-bestand niet meer nodig: gebruik de NRPT-regel uit [uitleg 20](20-dns.md), stap 8.

### 8. Een route toevoegen of wijzigen

1. Bestand in `edge01/traefik/dynamic/` aanpassen op de pc, committen, pushen.
2. Op edge01: `git -C /opt/pixelpeak-enterprise-group4 pull`.
3. Traefik ziet de wijziging zelf (`watch: true`), geen herstart nodig.
4. Controle: `sudo docker compose logs --since 2m traefik | grep -iE "error|WRN"` moet leeg zijn, daarna de curl-test van de route.

Alleen bij een wijziging in `traefik.yml` of `compose.yml`: `sudo docker compose up -d --force-recreate traefik`.

## Waarom

- **Eén toegangspunt** (opdracht 6.5): de backends publiceren hun poort alleen op hun labadres; de firewall (fase 4) laat daar alleen edge01 toe. Wie een webapp wil, moet langs Traefik: daar staan de security headers, de logging en de forward auth.
- **Traefik**: gezien in workshop Ch8 en Ch10, forward auth met Authentik is gedocumenteerd, en de file provider laat routes live wijzigen.
- **Bridge-netwerk, poort alleen op het labadres** (ADR-B1-03): later een tweede entrypoint `web-ts` op het Tailscale-adres (fase 5), zodat de accesslog toont via welke weg iemand binnenkwam.
- **File provider in plaats van Docker-labels** (ADR-B1-04): labels werken alleen voor containers op dezelfde host. Onze backends staan op media01 en game01. Bijkomend voordeel: geen Docker-socket in de container.
- **Static en dynamic gescheiden** (ADR-B1-04): de basis (poorten, logs) verandert zelden en vraagt een herstart; routes veranderen vaak en gaan live zonder onderbreking.
- **Security headers op het entrypoint**: centraal (opdracht 6.5), zodat een nieuwe route ze niet kan vergeten.
- **Header-spoofing voorkomen**: een backend vertrouwt `X-authentik-username`. Wist Traefik die header niet eerst, dan kan een client zichzelf beheerder maken zodra de backend rechtstreeks of via een route zonder forward auth bereikbaar is.
- **Eerst HTTP, geen TLS**: `.test` is geen echt domein, een publieke CA geeft er geen certificaat voor. HTTPS met een eigen CA is een mogelijke uitbreiding (ADR).
- **Geen open dashboard**: `api.insecure: true` zou het dashboard zonder login op poort 8080 zetten. Het dashboard toont alle routes en backends: nuttige informatie voor een aanvaller.

## Controle

| Test | Verwacht | Resultaat (2026-12-08) |
| --- | --- | --- |
| `docker compose ps` | `Up ... (healthy)` | OK |
| `ss -tlnp` | alleen `10.20.27.131:80`, geen `8080` | OK |
| `join` via `curl -H Host` | `200` + `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy` | OK (ook vanaf de beheer-pc); sinds 2026-12-08 `SAMEORIGIN` |
| onbekende host | `404` | OK |
| `:8080/ping` van buitenaf | geen verbinding (`exit 7`) | OK |
| accesslog | bronadres, status, `join@file`, backend-URL, geen headers | OK; bron van de pc = `10.21.2.100` (school-VPN, zie [`reverse-proxy.md`](../access/reverse-proxy.md)) |
| `auth` | `302` naar de login van Authentik | OK |
| `jellyfin` | `302` naar `/web/`, **geen** regel in de accesslog | OK |
| `admin`, `map`, `traefik` zonder provider in Authentik | geweigerd; backend krijgt niets | OK: `404` met `X-Powered-By: authentik`, accesslog router `admin@file`, backend `"-"` |
| spoof `X-authentik-username: akadmin` | geweigerd | OK: zelfde `404` van Authentik |
| waarschuwing `maxResponseBodySize` | weg na `git pull` | OK |
| via naam vanaf de beheer-pc (DNS van CoreDNS via NRPT-regel, uitleg 20) | join `200`, auth en jellyfin `302`, admin `404` van Authentik; pagina's laden in de browser | OK (2026-12-08): `curl.exe -sI http://join.pixelpeak.test/` -> `200` + 3 security headers en `Server: nginx` **zonder versie** (`server_tokens off`, Kyell); auth `302` naar `/flows/-/default/authentication/`; jellyfin `302` naar `web/`; admin `404` + `X-Powered-By: authentik`; browser OK |
| WebSocket door Traefik | verbinding blijft open | OK voor Authentik: `GET /ws/client/` via `auth@file`, open gebleven tot de pagina sloot (accesslog: status `0`, 26 s) |
| Jellyfin WebSocket | `/socket` -> `101 Switching Protocols` | OK 2026-12-11 (Kyell, `test-media` via OIDC): `101`, type websocket; console: "web socket connection opened", `KeepAlive`-berichten (bewijs `2026-12-11-jellyfin-websocket-*`, api_key weggewerkt) |
| forward auth positief (login, groep, TOTP) | admin alleen `pp-it-admins` + TOTP, map alleen `pp-map-viewers` | fase 8, na de providers in Authentik (Kyell) |
| backends niet rechtstreeks bereikbaar | `curl 10.20.27.132:8096` vanaf de pc faalt | fase 4 (firewall) |
| via Tailscale (`web-ts`) | zelfde routes via het tailnet | fase 5 |

## Valkuilen

- **`502 Bad Gateway`** = Traefik bereikt de backend niet; meestal geen Traefik-probleem. In de accesslog staat de router en de backend-URL: test die backend dan rechtstreeks vanaf edge01 (`curl -m 3 -sI http://10.20.27.132:9000/`). Op 2026-12-08 gaven `auth` en `jellyfin` `502` omdat de containers op media01 aan het herstarten waren (zie proceslog).
- **Van wie komt de `404`?** Traefik zelf (geen router voor die naam): body `404 page not found`, router `"-"` in de accesslog. Authentik (forward auth weigert): `X-Powered-By: authentik`, router ingevuld (`admin@file`) maar backend `"-"`. Kijk altijd naar de headers en de accesslog, niet alleen naar de code.
- **`git pull` geeft `.git/FETCH_HEAD: Permission denied`**: je zit in de groep `pixelpeak`, maar de SSH-sessie is ouder dan het lidmaatschap. Opnieuw inloggen (controle: `id` toont `pixelpeak`).
- **`maxResponseBodySize is set to -1`** (WRN in de log bij elke beveiligde aanvraag): standaard leest Traefik het antwoord van Authentik zonder limiet. Opgelost met `maxResponseBodySize: 1048576` in `forward-auth.yml`.
- **Foutpagina van Authentik zonder opmaak** op `admin`/`map`/`traefik`: de browser vraagt ook de CSS en afbeeldingen van die pagina op via dezelfde host, en die zitten ook achter forward auth -> ook `404`. Normaal zolang er geen provider is.
- **Status `0` in de accesslog** bij `/ws/client/` (Authentik) of `/socket` (Jellyfin): dat is een WebSocket. Traefik schrijft de regel pas als de verbinding sluit; de duur (bv. `25989ms`) is hoelang ze openstond. Geen fout.
- **Tikfout in een bestand in `dynamic/`**: Traefik laadt de rest wel, maar de routes uit dat bestand verdwijnen (die host geeft dan `404`). Na elke `git pull`: `logs --since 2m traefik | grep -iE "error|WRN"`.
- **Wijziging in `traefik.yml` werkt niet**: de static config wordt alleen bij het starten gelezen -> `up -d --force-recreate traefik`.
- **Accesslog tijdelijk aanzetten voor Jellyfin om te debuggen**: dan staan er tokens in de log. Na het debuggen weer uitzetten en de logs niet bewaren.
- **Browser zoekt op internet in plaats van te surfen**: typ `http://` voor de naam. Na een wijziging in het hosts-bestand: `ipconfig /flushdns`.
- **Hosts-regel vergeten na fase 3**: dan test je de DNS niet echt. Regel verwijderen en opnieuw testen met `Resolve-DnsName`.
- Compose alleen starten in `/opt/pixelpeak-enterprise-group4/edge01` (prompt nakijken).
