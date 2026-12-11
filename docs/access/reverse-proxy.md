# Reverse proxy (Traefik op edge01)

Traefik is het **enige normale toegangspunt** voor de webapplicaties (opdracht 6.5). Minecraft gaat er niet door (geen HTTP; rechtstreeks naar game01). Uitleg per stap: [`docs/uitleg/19-traefik.md`](../uitleg/19-traefik.md).

Laatst bijgewerkt: 2026-12-08

## Overzicht

```mermaid
flowchart LR
    C["Client<br/>(lab of school-VPN)"] -- ":80 Host: ..." --> T["Traefik<br/>edge01 10.20.27.131<br/>entrypoint web-lan"]
    T -- "security-headers (alle routes)" --> R{"router op hostname"}
    R -- "join / auth / jellyfin<br/>(geen forward auth)" --> M["media01<br/>8081 / 9000 / 8096"]
    R -- "admin / map / traefik" --> FA{"forward auth<br/>Authentik outpost"}
    FA -- "toegelaten" --> B["media01:8082 / game01:8080 / dashboard"]
    FA -- "geen sessie" --> L["login auth.pixelpeak.test"]
    FA -- "geweigerd of Authentik weg" --> X["403 / 404 / 500<br/>(fail-closed)"]
```

## Routes

| Hostname | Router | Backend | Beveiliging in Traefik | Beveiliging in de app | Status |
|---|---|---|---|---|---|
| `join.pixelpeak.test` | `join` | `http://10.20.27.132:8081` | security headers | geen login (publiek) | werkt (2026-12-08) |
| `auth.pixelpeak.test` | `auth` | `http://10.20.27.132:9000` | security headers | Authentik zelf (login, enrollment, beheer alleen IT) | `302` naar login (2026-12-08) |
| `jellyfin.pixelpeak.test` | `jellyfin` | `http://10.20.27.132:8096` | security headers, **geen accesslog** | Jellyfin-login, later OIDC via Authentik | `302` naar `/web/`, geen accesslogregel (2026-12-08); WebSocket `101` OK (2026-12-11, Kyell) |
| `admin.pixelpeak.test` | `admin` | `http://10.20.27.132:8082` | forward auth (`protected`) | `pp-it-admins` + TOTP (Authentik) | werkt: provider `pp-admin-forward` + TOTP-step-up, IAM-01/02 PASS (2026-12-09) |
| `map.pixelpeak.test` | `map` | `http://10.20.27.133:8080` | forward auth (`protected`) | `pp-map-viewers` (Authentik) | werkt: provider `pp-map-forward` (`pp-map-viewers` + `pp-it-admins`), MAP-01..03 PASS (2026-12-11) |
| `traefik.pixelpeak.test` | `dashboard` | `api@internal` | forward auth (`protected`) | `pp-it-admins` (Authentik) | werkt: provider `pp-traefik-forward` + TOTP-step-up, PRX-03 (dashboard) PASS (2026-12-11) |
| `admin`/`map`/`traefik` + pad `/outpost.goauthentik.io/` | `protected-outpost` (prioriteit 100) | `http://10.20.27.132:9000/outpost.goauthentik.io` | geen forward auth (anders lus) | - | actief |
| elke andere host | - | - | - | - | `404` |

## Entrypoints

| Naam | Adres | Voor wie | Status |
|---|---|---|---|
| `web-lan` | `10.20.27.131:80` | labnet en school-VPN | actief |
| `web-ts` | Tailscale-IP van edge01 `:80` | tailnet-leden; dezelfde routes | fase 5 |
| `traefik` (intern) | `:8080` in de container, **niet gepubliceerd** | alleen de healthcheck (`/ping`) | actief |

## Middlewares

| Naam | Bestand | Wat | Waarom |
|---|---|---|---|
| `security-headers` | `middlewares.yml` | `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy` | centraal op het entrypoint, dus op elke route (opdracht 6.5) |
| `strip-authentik-headers` | `forward-auth.yml` | wist `X-authentik-*` die de client meestuurt | een client mag zich niet als iemand anders voordoen (spoofing) |
| `authentik-forward` | `forward-auth.yml` | `forwardAuth` naar de embedded outpost | Authentik beslist per aanvraag |
| `protected` | `forward-auth.yml` | ketting: eerst wissen, dan controleren | één naam voor elke beveiligde route |

## Static en dynamic config

| | Bestand | Inhoud | Wanneer gelezen |
|---|---|---|---|
| static | `edge01/traefik/traefik.yml` | entrypoints, provider, API/dashboard, ping, logs | alleen bij starten (`--force-recreate`) |
| dynamic | `edge01/traefik/dynamic/*.yml` | routers, services, middlewares | live (`watch: true`): na `git pull` meteen actief |

Waarom gescheiden: de basis (poorten, logs) verandert zelden en vraagt een herstart; routes veranderen vaak en kunnen zonder onderbreking. Labels in Docker kunnen niet: de backends draaien op andere VM's.

## Logging

- Accesslog naar stdout (als `dockersvc`: `docker compose logs traefik`, uitleg 18), **zonder headers** (geen cookies of `Authorization`).
- Router `jellyfin`: **geen accesslog** (`observability.accessLogs: false`), omdat Jellyfin tokens in de URL zet (`?api_key=...`). Fouten blijven zichtbaar in de gewone Traefik-log en in de log van Jellyfin.
- Een fout opsporen: in de accesslog staan per regel bronadres, status, routernaam (`join@file`) en backend-URL. `502` + backend-URL = Traefik bereikt de backend niet (zie incident 2026-12-08 in de proceslog: containers op media01 waren aan het herstarten).

## Bronadressen

- Gebruikers van de school-VPN komen in het lab binnen als **`10.21.2.100`** (NAT, gedeeld). Docker bewaart het bronadres: Traefik ziet `10.21.2.100`, niet `172.x`.
- Backends zien altijd **`10.20.27.131`** (edge01) als bron. Daarom: Authentik vertrouwt `X-Forwarded-*` alleen van `10.20.27.131/32`, Jellyfin krijgt `10.20.27.131` als known proxy, en de firewall laat op de backendpoorten alleen `10.20.27.131` toe (fase 4).

## Te doen in Authentik (Kyell, samen in fase 8)

- Base URL van Authentik: `http://auth.pixelpeak.test`.
- Per beveiligde host een **Proxy Provider** in modus *Forward auth (single application)* met als external host `http://admin.pixelpeak.test`, `http://map.pixelpeak.test` en `http://traefik.pixelpeak.test`; applicatie + groepsbinding (`pp-it-admins` / `pp-map-viewers`); TOTP-verplichting voor admin.
- De drie applicaties toevoegen aan de **embedded outpost**.

Zolang dat niet gebeurd is, weigert Traefik deze drie hosts (fail-closed).

Bewezen op 2026-12-08: `admin`, `map` en `traefik` (ook met een valse header `X-authentik-username: akadmin`) geven `404` met `X-Powered-By: authentik`; in de accesslog staat de router (`admin@file`) maar backend `"-"`: de aanvraag is nooit bij de backend geraakt.
