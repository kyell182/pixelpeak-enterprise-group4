# 15 - Adminapp (admin.pixelpeak.test)

> **In het kort:** onze adminapp is een ongevaarlijke demo-"beheerpagina" (`traefik/whoami`) zonder eigen login. We beschermen ze met **forward auth**: Traefik vraagt Authentik bij elke aanvraag of de gebruiker binnen mag. Met deze app tonen we ook waarom identity-headers alleen van de proxy mogen komen (header-spoofing).
>
> | | |
> |---|---|
> | **Voorkennis** | [09](09-authentik.md), [12](12-authentik-groepen-accounts.md), [19](19-traefik.md) |
> | **Kernbegrippen** | forward auth, embedded outpost, identity-headers (`X-authentik-*`), header-spoofing, fail-closed, TOTP |
> | **Tests** | IAM-01, IAM-02, FAIL-01 |

## Wat

Een kleine, ongevaarlijke "beheerpagina" op **media01** die zelf **geen** login heeft. Ze toont alleen welke gegevens (headers) ze ontvangt. Later beschermt Traefik ze met **forward auth**: Authentik beslist wie binnen mag (alleen `pp-it-admins`, met TOTP), en geeft de identiteit door in headers (sectie 6.9).

We gebruiken `traefik/whoami`: een mini-webserver die elke ontvangen request terugtoont. Zo zie je meteen welke identity-headers Authentik meestuurt, en kan je aantonen dat een zelf meegestuurde header niets uithaalt (IAM-02).

```mermaid
flowchart LR
    U([IT-beheerder]) --> T["Traefik<br/>edge01"]
    T -- "1. mag deze gebruiker binnen?" --> A["Authentik outpost<br/>media01:9000"]
    A -- "2. ja + headers<br/>X-authentik-username, -groups" --> T
    T -- "3. request + headers" --> W["adminapp (whoami)<br/>media01:8082"]
    U -. "rechtstreeks :8082<br/>geblokkeerd door firewall" .-x W
```

Stand 2026-12-09: de route `admin.pixelpeak.test` van Ewoud (uitleg [19](19-traefik.md)) staat achter forward auth, en in Authentik hebben we de provider `pp-admin-forward` gemaakt, met een eigen autorisatie-flow die **altijd opnieuw TOTP** vraagt (stap 4). IAM-01 en IAM-02 zijn PASS. Sinds de firewall op media01 (Ewoud, 2026-12-11, uitleg [21](21-firewall.md)) kan niemand behalve edge01 nog rechtstreeks naar `:8082`.

## Hoe

### 1. De container in `media01/compose.yml`

| Regel | Betekenis |
|---|---|
| `image: traefik/whoami:v1.11` | klein officieel testimage van het Traefik-project, vaste versie |
| `container_name: adminapp` | vaste naam |
| `restart: unless-stopped` | automatisch herstarten |
| `command: ["--name", "pixelpeak-adminapp"]` | geeft de app een naam, die ze in haar antwoord toont |
| `ports: "10.20.27.132:8082:80"` | poort 8082 op het labadres van media01 -> poort 80 in de container |
| `read_only: true` | de container kan niets op schijf schrijven |
| `mem_limit: 32m` / `cpus: 0.1` | heel kleine limieten; meer is niet nodig |
| geen healthcheck | het image is een *scratch*-image: er zit geen shell, `curl` of `wget` in om een check mee uit te voeren |
| `networks: apps` | in het applicatienetwerk, niet bij Authentik of de database |

### 2. Starten (op media01)

media01 draait rootless Docker (uitleg [18](18-rootless-docker.md)):

```bash
git -C /opt/pixelpeak-enterprise-group4 pull
sudo machinectl shell dockersvc@ /bin/bash -lc 'cd /opt/pixelpeak-enterprise-group4/media01 && docker compose up -d adminapp && docker compose ps adminapp'
```

| Onderdeel | Betekenis |
|---|---|
| `git -C ... pull` | nieuwste `compose.yml` ophalen, met je eigen account |
| `machinectl shell dockersvc@ ...` | het commando als het dienstaccount van de rootless Docker |
| `docker compose up -d adminapp` | alleen de dienst `adminapp` starten, op de achtergrond |
| `docker compose ps adminapp` | status van alleen deze dienst |

### 3. Testen

```bash
curl -s http://10.20.27.132:8082/
```

| Onderdeel | Betekenis |
|---|---|
| `curl -s` | vraag de pagina op, zonder voortgangsbalk |
| `http://10.20.27.132:8082/` | de adminapp, rechtstreeks (tijdelijk) |

Verwachte uitvoer: regels zoals `Name: pixelpeak-adminapp`, `Hostname: ...`, `IP: ...`, en alle ontvangen headers (`Host`, `User-Agent`, ...).

Spoofing alvast zien:

```bash
curl -s -H "X-authentik-username: akadmin" http://10.20.27.132:8082/
```

| Onderdeel | Betekenis |
|---|---|
| `-H "naam: waarde"` | stuur een extra header mee |
| `X-authentik-username: akadmin` | een **valse** identity-header: we doen alsof we `akadmin` zijn |

Rechtstreeks toont whoami die valse header gewoon. Dat is precies waarom de backend **nooit rechtstreeks bereikbaar** mag zijn: alleen via Traefik, dat zelf meegestuurde `X-authentik-*`-headers vervangt door de echte van Authentik. Na forward auth en firewall wordt dit IAM-02.

### 4. Forward auth in Authentik (2026-12-09)

Ewoud deed het Traefik-deel (route + middleware `protected`). Wij deden het Authentik-deel. Volgorde: eerst de stage, dan de flow, dan de provider, dan de applicatie, en als laatste de outpost.

```mermaid
sequenceDiagram
    participant B as Browser
    participant T as Traefik (edge01)
    participant O as Outpost (Authentik)
    participant W as adminapp (whoami)
    B->>T: GET admin.pixelpeak.test
    T->>T: wis X-authentik-* van de client
    T->>O: forward auth: mag dit?
    O-->>B: nee, eerst inloggen (302 naar auth.pixelpeak.test)
    Note over B,O: login-flow: wachtwoord (+ TOTP als je een apparaat hebt)<br/>autorisatie-flow pp-admin-authorization: groep pp-it-admins? TOTP opnieuw
    B->>T: GET admin.pixelpeak.test (met cookie)
    T->>O: forward auth: mag dit?
    O-->>T: ja + X-authentik-username, -groups
    T->>W: request + echte identity-headers
    W-->>B: whoami-pagina
```

**4a. Stage** (Flows and Stages -> Stages): *Authenticator Validation Stage*

| Veld | Waarde | Waarom |
|---|---|---|
| Name | `pp-admin-totp-validation` | herkenbaar |
| Device classes | alleen **TOTP** | de opdracht vraagt TOTP; geen statische codes of e-mail als omweg |
| Not configured action | **Deny the user access** | wie geen TOTP heeft, komt er niet in. "Force to configure" zou iemand met alleen een gestolen wachtwoord zelf TOTP laten koppelen |
| Last validation threshold | `seconds=0` | elke keer opnieuw vragen (bewuste keuze, zie Valkuilen) |

We maakten een **eigen** stage. De bestaande `default-authentication-mfa-validation` hebben we niet aangepast: die zit in de gewone login, en dan zou plots iedereen (ook `test-media`) TOTP nodig hebben.

**4b. Flow** (Flows and Stages -> Flows): naam `PixelPeak admin-autorisatie (TOTP)`, slug `pp-admin-authorization`, designation **Authorization**, authentication **Require authentication**. Op de tab Fasebindingen hangt alleen `pp-admin-totp-validation`.

**4c. Provider** (Applications -> Providers -> Proxy Provider)

| Veld | Waarde | Waarom |
|---|---|---|
| Name | `pp-admin-forward` | herkenbaar |
| Authorization flow | `pp-admin-authorization` | hier zit de TOTP-step-up |
| Modus | **Doorsturen van authenticatie (enkele toepassing)** = forward auth single application | Traefik stuurt het verkeer door, Authentik beslist alleen. Niet *Proxy* (dan proxyt Authentik zelf), niet *domeinniveau* (dan één login voor alle hosts, terwijl admin en kaart elk een eigen groep hebben) |
| External host | `http://admin.pixelpeak.test` | exact het adres in de browser, met `http` (nog geen TLS) |
| Token validity | `hours=1` | na een uur opnieuw inloggen; voor beheer houden we dat kort (cookie `Max-Age=3601`) |

**4d. Applicatie** (Applications -> Applications -> **Create**, niet de wizard *Create with provider*: die maakt een tweede provider): naam `Adminapp`, slug `adminapp`, provider `pp-admin-forward`, launch URL `http://admin.pixelpeak.test`, policy engine mode `any`. Tab Koppelingen: groep **`pp-it-admins`**.

**4e. Outpost** (Applications -> Outposts -> authentik Embedded Outpost -> bewerken): `Adminapp` bij de geselecteerde applicaties. Zonder deze stap blijft Authentik `404` geven. Jellyfin hoort hier niet bij: dat gebruikt OIDC, geen forward auth.

### 5. Testen IAM-01 en IAM-02 (2026-12-09)

Elke test in een nieuw privévenster, zodat er geen oude sessie meespeelt.

| Test | Wie / wat | Verwacht | Resultaat |
|---|---|---|---|
| IAM-01 (verkeerde groep) | `test-media` | geweigerd door de binding | "Toestemming geweigerd" -> PASS |
| IAM-01 (geen TOTP) | `test-admin` zonder TOTP-apparaat | wachtwoord OK, daarna geweigerd door onze stage | "No (allowed) MFA authenticator configured" -> PASS |
| IAM-01 (positief) | `test-admin` met TOTP | 2x code, daarna whoami met `test-admin` / `pp-it-admins` | PASS |
| IAM-02a | `curl.exe -i` met valse `X-Authentik-Username: akadmin`, zonder sessie | `302` naar de login | PASS |
| IAM-02b | `curl.exe` met de sessiecookie van `test-admin` + valse `akadmin` / `superuser` | whoami toont alleen `test-admin` / `pp-it-admins` | PASS |
| IAM-02c | `curl.exe -m 5` rechtstreeks naar `10.20.27.132:8082` | na de firewall: time-out | 2026-12-09: antwoordde nog (`akadmin` kwam aan). Hertest na de firewall (Ewoud, 2026-12-11): time-out -> PASS |

Commando's (PowerShell op de laptop; `curl.exe`, want `curl` is daar een alias):

```powershell
curl.exe -s -i -H "X-Authentik-Username: akadmin" -H "X-Authentik-Groups: pp-it-admins" http://admin.pixelpeak.test/
$c = Read-Host "Plak de cookiewaarde"
curl.exe -s -H "Cookie: authentik_proxy_e795294f=$c" -H "X-Authentik-Username: akadmin" -H "X-Authentik-Groups: superuser" http://admin.pixelpeak.test/
curl.exe -s -m 5 -H "X-Authentik-Username: akadmin" http://10.20.27.132:8082/
```

| Onderdeel | Betekenis |
|---|---|
| `-i` | toon ook statuscode en response-headers (`302`, `Location`) |
| `-H "..."` | zelf een header meesturen: de valse identiteit |
| `$c = Read-Host` | de cookiewaarde in een variabele, zodat ze niet in het commando of de uitvoer staat |
| `Cookie: authentik_proxy_...=$c` | de sessie van `test-admin` meesturen, alsof we de browser zijn |
| `-m 5` | na 5 seconden opgeven (na de firewall verwachten we een time-out) |

Bewijs: `docs/testing/bewijs/2026-12-09-IAM-0*`.

### 6. Uitleg voor de demo

**Authenticatie = wie ben je, autorisatie = mag je hier in.** De gewone login vraagt TOTP aan wie een authenticator heeft. Voor de adminapp loopt daarna nog een eigen autorisatie-flow (step-up) die **altijd** opnieuw een TOTP-code vraagt. Wie geen TOTP heeft, komt er niet in, ook niet met het juiste wachtwoord en de juiste groep.

### 7. Dezelfde aanpak voor de wereldkaart (2026-12-11)

De kaart van Ewoud (uitleg [22](22-wereldkaart.md)) staat achter dezelfde middleware `protected`. In Authentik is het eenvoudiger dan bij de adminapp: **geen eigen flow en geen TOTP-stage**, want de kaart is geen beheer.

| Onderdeel | Waarde | Waarom |
|---|---|---|
| Provider | `pp-map-forward`, forward auth (enkele toepassing), `http://map.pixelpeak.test` | zelfde modus als admin |
| Authorization flow | `default-provider-authorization-implicit-consent` | gewone autorisatie, geen step-up |
| Token validity | `hours=8` | een werkdag; minder gevoelig dan beheer (1 uur) |
| Applicatie | `Wereldkaart`, slug `map` | aangemaakt met de wizard (applicatie + provider samen) |
| Bindingen | `pp-map-viewers` en `pp-it-admins`, policy engine mode `any` | volgens de identity-access-matrix; één groep volstaat |
| Outpost | `Wereldkaart` bij de embedded outpost | anders blijft het `404` |

| Test | Wie | Verwacht | Resultaat |
|---|---|---|---|
| MAP-01 | `test-map` (`pp-map-viewers`) | de kaart | BlueMap van de labowereld -> PASS |
| MAP-02 | `test-playtester` (`pp-playtesters`) | geweigerd | "Toestemming geweigerd" -> PASS |
| MAP-02 (extra) | `test-media` (`pp-media-users`) | geweigerd | "Toestemming geweigerd" -> PASS |
| MAP-03 | 8080 rechtstreeks vanaf de pc | dicht | `False` (Ewoud, uitleg 21) -> PASS |

Bewijs: `docs/testing/bewijs/2026-12-11-MAP-*`.

### 8. Het Traefik-dashboard (2026-12-11)

Het dashboard toont alle routes, services en middlewares: dat is beheer. Daarom dezelfde regel als de adminapp: **alleen `pp-it-admins`, met TOTP-step-up**. De route van Ewoud (`dashboard.yml`, `api@internal`) zat al achter `protected`.

| Onderdeel | Waarde |
|---|---|
| Provider | `pp-traefik-forward`, forward auth (enkele toepassing), `http://traefik.pixelpeak.test` |
| Authorization flow | `pp-admin-authorization` (dezelfde TOTP-step-up als de adminapp) |
| Token validity | `hours=1` |
| Applicatie | `Traefik-dashboard`, slug `traefik`, binding alleen `pp-it-admins` |
| Outpost | `Traefik-dashboard` bij de embedded outpost |

Het dashboard zelf staat op `/dashboard/` (met `/` op het einde); `/` geeft een `404` van Traefik.

| Test | Wie | Verwacht | Resultaat |
|---|---|---|---|
| PRX-03 (dashboard, negatief) | `test-media` | geweigerd | "Toestemming geweigerd" -> PASS |
| PRX-03 (dashboard, positief) | `test-admin` (wachtwoord + TOTP) | dashboard | HTTP Routers (8 routers, alle groen) -> PASS |

Bewijs: `docs/testing/bewijs/2026-12-11-PRX-03-*`.

### 9. FAIL-01: wat als Authentik uitvalt? (2026-12-11)

We stopten alleen `authentik-server` (daarin draait ook de embedded outpost); database en worker bleven draaien. Op een rustig moment, want ook de Jellyfin-login gaat dan even plat.

```bash
sudo machinectl shell dockersvc@ /bin/bash -lc 'cd /opt/pixelpeak-enterprise-group4/media01 && docker compose stop authentik-server && docker compose ps'
```

```powershell
foreach ($h in "join","auth","jellyfin","admin","map","traefik") { $c = curl.exe -s -m 10 -o NUL -w "%{http_code}" "http://$h.pixelpeak.test/"; "$h -> $c" }
```

| Onderdeel | Betekenis |
|---|---|
| `docker compose stop authentik-server` | alleen deze container stilzetten (`down` zou hem verwijderen) |
| `foreach ($h in ...)` | elke hostnaam na elkaar testen |
| `-o NUL -w "%{http_code}"` | de pagina weggooien, alleen de statuscode tonen |
| `-m 10` | na 10 seconden opgeven |

| Host | Normaal | Authentik uit | Betekenis |
|---|---|---|---|
| join | 200 | **200** | uitnodigingspagina blijft werken |
| auth | 302 | 502 | Authentik zelf is weg |
| admin, map, traefik | 302 | **500** | forward auth kan niet beslissen -> Traefik laat niemand door (fail-closed) |
| jellyfin | 302 | 302 | Jellyfin draait; zie hieronder |

**Jellyfin:** een al **open** sessie bleef werken (Jellyfin heeft na de OIDC-login een eigen sessietoken), een **nieuwe** login via de knop gaf "Error processing request.". Gevolg voor offboarding (IAM-06): deactiveren in Authentik sluit een open Jellyfin-sessie niet; die moet ook in Jellyfin ingetrokken worden.

**Herstel:** `docker compose start authentik-server`, na ±1 minuut `healthy`, alle statuscodes terug zoals ervoor, zonder verdere ingreep. FAIL-01 PASS. Bewijs: `docs/testing/bewijs/2026-12-11-FAIL-01-*`.

### Wat de uitvoer van whoami betekent

| Regel | Betekenis |
|---|---|
| `Name` | de naam uit `--name` |
| `Hostname` | ID van de container |
| `IP: 172.18.0.4` | IP van de container in het Docker-netwerk `apps` |
| `RemoteAddr` | **van waar het verzoek komt**. Vanaf edge01: `10.20.27.131` (getest 2026-12-08, na de fix van het bron-IP in rootless, uitleg [18](18-rootless-docker.md)). Vanaf media01 zelf zie je de gateway van het Docker-netwerk (`172.18.0.1`): dat zegt niets. |
| `GET / HTTP/1.1` + headers | het ontvangen verzoek, met alle headers |

## Waarom

- **Geen eigen login in de app**: de opdracht wil tonen hoe een eenvoudige app zonder OIDC toch met Authentik beschermd wordt (forward auth).
- **whoami**: ongevaarlijk (toont alleen requestgegevens, geen data, geen acties) en ideaal om headers zichtbaar te maken voor de spoofingtest.
- **Poort alleen op het labadres, later firewall**: identity-headers mogen alleen van Traefik komen. Kan een gebruiker de app rechtstreeks bereiken, dan kan hij zelf headers verzinnen.

## Controle

| Test | Verwacht | Resultaat |
|---|---|---|
| `docker compose ps adminapp` | Up | OK, 2026-12-05 (tag `v1.11` bestaat) |
| `curl http://10.20.27.132:8082/` | antwoord met `Name: pixelpeak-adminapp` | OK, 2026-12-05 |
| `curl -H "X-authentik-username: akadmin" ...` rechtstreeks | valse header wordt getoond (nog geen bescherming) | bevestigd 2026-12-05: `X-Authentik-Username: akadmin` zichtbaar -> reden waarom de backend alleen via Traefik bereikbaar mag zijn |
| `curl -s http://10.20.27.132:8082 \| grep -i remoteaddr` vanaf edge01 | `10.20.27.131` | OK, 2026-12-08 |
| `http://admin.pixelpeak.test` zonder provider | dicht (fail-closed) | OK, 2026-12-08 (test Ewoud) |
| IAM-01 | alleen `pp-it-admins` met TOTP | PASS, 2026-12-09 (3 scenario's, stap 5) |
| FAIL-01 | Authentik uit: admin/kaart/dashboard dicht, join werkt | PASS, 2026-12-11 (stap 9) |
| IAM-02 | valse header omzeilt niets | PASS: via Traefik 2026-12-09, rechtstreeks dicht na de firewall 2026-12-11 |

## Valkuilen

- Controleer of de tag `v1.11` bestaat op Docker Hub (`traefik/whoami`); zo niet, de recentste `v1.x`-tag gebruiken.
- Nooit echte beheerfuncties in deze container; ze is bedoeld als demonstratie.
- **Twee keer TOTP** voor wie al een authenticator heeft: één keer in de login, één keer in onze step-up. Bewust zo gelaten (`seconds=0`). Met `minutes=5` zou de tweede vraag wegvallen als je net met TOTP inlogde; we kozen voor elke keer vers bevestigen.
- **De wizard "Create with provider"** maakt een eigen provider. Bestaat de provider al, gebruik dan de gewone knop Create, anders heb je er twee.
- **Een testaccount kan al TOTP hebben**: `test-admin` had al een apparaat (niet genoteerd). Voor de test zonder TOTP hebben we het apparaat verwijderd en daarna opnieuw gekoppeld (via Imiteren, gelogd als `impersonation_started`). Imiteren gebruiken we niet om tests zelf te doen: dat slaat de echte login over.
- **Tikfout in de externe host** (`treafik` i.p.v. `traefik`): Authentik toont gewoon "Not Found" (fail-closed), zonder te zeggen waarom. De outpost kent dan geen provider voor die hostnaam. Eerst de externe host letter per letter nakijken.
- **De whoami-pagina toont de sessiecookie** (`authentik_proxy_*`). Werk die weg in screenshots; staat ze toch ergens, beëindig dan de sessies van die gebruiker.
