# 15 - Adminapp (admin.pixelpeak.test)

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

Stap 1 en 2 komen pas als Traefik op edge01 draait. In deze stap zetten we alleen de container klaar.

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

```bash
cd /opt/pixelpeak-enterprise-group4
git pull
cd media01
sudo docker compose up -d adminapp
sudo docker compose ps adminapp
```

| Onderdeel | Betekenis |
|---|---|
| `git pull` | nieuwste `compose.yml` ophalen |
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

### Wat de uitvoer van whoami betekent

| Regel | Betekenis |
|---|---|
| `Name` | de naam uit `--name` |
| `Hostname` | ID van de container |
| `IP: 172.18.0.4` | IP van de container in het Docker-netwerk `apps` |
| `RemoteAddr: 10.20.27.132:...` | **van waar het verzoek komt**. Vanaf media01 zelf is dat 10.20.27.132; via Traefik moet hier 10.20.27.131 (edge01) staan. Zo kan je straks aantonen dat alleen edge01 de app bereikt. |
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
| IAM-01 | alleen `pp-it-admins` met TOTP | na forward auth |
| IAM-02 | valse header omzeilt niets | na forward auth + firewall |

## Valkuilen

- Controleer of de tag `v1.11` bestaat op Docker Hub (`traefik/whoami`); zo niet, de recentste `v1.x`-tag gebruiken.
- Nooit echte beheerfuncties in deze container; ze is bedoeld als demonstratie.
