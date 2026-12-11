# Plan blok 1: netwerk & game

Eigenaar: Ewoud - opgesteld: 2026-12-05
Blok 2 (identity & media): Kyell

Dit plan zet blok 1 uit "PixelPeak - wie doet wat" om in fasen met concrete stappen, bestanden, tests en afstemmingspunten met blok 2.

---

## 1. Waar staan we (2026-12-05)

### Al gedaan 

| Onderdeel | Status | Bron |
|---|---|---|
| Repo + structuur sectie 9, `.gitignore`, `.env.example` | klaar | uitleg 01 |
| IP-plan (`.131` edge01, `.132` media01, `.133` game01) | klaar | `docs/network/ip-plan.md` |
| **edge01**: VM 100, Debian 13, vast IP, DNS-fix, tijd, SSH-sleutel (kyell), Docker 29 + Compose v5, repo met deploy key | klaar | uitleg 03-06, 10 |
| media01: VM 101, baseline, Docker, repo, `.env` | klaar | uitleg 11 |
| join-page draait op media01 (`10.20.27.132:8081`) | klaar | uitleg 07 |
| Jellyfin (direct play OK), Authentik (groepen, accounts, enrollment, lifecycle: IAM-03/04/05/06 PASS), adminapp (whoami op :8082) | draait op media01 (2026-12-05) | uitleg 08, 09, 12-15 |
| Accounts Ewoud en docent op edge01 + media01 | Ewoud: eigen sleutel (2026-12-05); docent: sleutel (2026-12-07) | process-log, uitleg 05 |

### Nog volledig open voor blok 1

game01 (VM + baseline + Docker), firewall op alle drie VM's, Tailscale, DNS, Traefik, Minecraft, wereldkaart, forward auth (samen), blok-1-tests en -documentatie.

### Gevolg voor de volgorde

Blok 2 **wacht op Traefik + DNS**: Authentik-setup, Jellyfin-OIDC (redirect-URI's) en de join-page-test (WEB-01/02) hebben werkende hostnames `*.pixelpeak.test` nodig. Daarom komen Traefik en DNS vroeg, vóór Tailscale en Minecraft. De volgorde wijkt dus bewust af van de checklist in "wie doet wat".

---

## 2. Doelarchitectuur blok 1

```text
                    lab-client (10.20.x.x)                 tailnet-client (100.x)
                           |                                       |
                DNS: 10.20.27.131:53                    Split DNS pixelpeak.test -> edge01 (100.x)
                           |                                       |
                           v                                       v
  edge01 10.20.27.131 ---- CoreDNS (view "lab" / view "tailnet")  --+
                      ---- Traefik  entrypoint web-lan :80   /  web-ts (Tailscale-IP):80
                               |  host-based routing, security headers, forward auth
                               |
          +--------------------+---------------------------+
          v                                                v
  media01 10.20.27.132                              game01 10.20.27.133
   :8081 join-page   (alleen vanaf .131)             :8080 wereldkaart (nginx, alleen vanaf .131)
   :8082 adminapp    (alleen vanaf .131)
   :8096 Jellyfin    (alleen vanaf .131)             :25565 Minecraft  (lab: iedereen,
   :9000 Authentik + outpost (alleen vanaf .131)             tailnet: alleen group:minecraft)
   PostgreSQL: geen poort                            RCON 25575: uit, geen poort
```

| Hostname | Lab-view (CoreDNS) | Tailnet-view | Via |
|---|---|---|---|
| `join.pixelpeak.test` | 10.20.27.131 | edge01 TS-IP | Traefik, geen login |
| `auth.pixelpeak.test` | 10.20.27.131 | edge01 TS-IP | Traefik -> media01:9000 |
| `jellyfin.pixelpeak.test` | 10.20.27.131 | edge01 TS-IP | Traefik -> media01:8096, OIDC |
| `admin.pixelpeak.test` | 10.20.27.131 | edge01 TS-IP | Traefik + forward auth + TOTP |
| `map.pixelpeak.test` | 10.20.27.131 | edge01 TS-IP | Traefik + forward auth -> game01:8080 |
| `traefik.pixelpeak.test` | 10.20.27.131 | edge01 TS-IP | dashboard, forward auth `pp-it-admins` |
| `mc.pixelpeak.test` | 10.20.27.133 | game01 TS-IP | **rechtstreeks**, niet via Traefik |

---

## 3. Ontwerpbeslissingen (elk als ADR in `docs/architecture/decisions/`)

| # | Beslissing | Voorstel | Alternatief (verworpen of reserve) |
|---|---|---|---|
| ADR-B1-01 | Firewalltool | **nftables** met één eigen tabel `inet pixelpeak` per VM, persistent via `/etc/nftables.conf` | ufw (botst met Docker, minder controle) |
| ADR-B1-02 | Backendpoorten afschermen ondanks Docker | Gepubliceerde poorten lopen via DNAT en slaan de `input`-keten over. Daarom op media01/game01 een nftables-keten `hook prerouting priority -150` (vóór Docker's DNAT op -100) die `daddr .13x` + backendpoort dropt als `saddr != 10.20.27.131`. **Eerst testen, dan vastleggen.** **Vervallen (2026-12-10):** Docker draait rootless op alle VM's; gepubliceerde poorten lopen dan via `slirp4netns` door de gewone `input`-keten (uitleg 21). | regels in de `DOCKER-USER`-keten met `conntrack --ctorigdstport` |
| ADR-B1-03 | Traefik-netwerk | Bridge-netwerk + poorten gebonden op labadres én Tailscale-adres van edge01, **twee entrypoints** (`web-lan`, `web-ts`) zodat de accesslog toont via welke weg iemand binnenkwam. **Gewijzigd (2026-12-11):** één entrypoint; verkeer via Tailscale komt binnen met DNAT op `tailscale0` naar het labadres (rootless Docker kan niet twee keer dezelfde poort publiceren). Het bronadres `100.x` in de accesslog toont de weg (uitleg 23) | `network_mode: host` (eenvoudiger firewall, minder isolatie) |
| ADR-B1-04 | Static vs dynamic config | `edge01/traefik/traefik.yml` (static: entrypoints, providers, log, api) en `edge01/traefik/dynamic/*.yml` (routers, services, middlewares) via file provider met `watch` | labels (kan niet: backends staan op andere VM's) |
| ADR-B1-05 | Interne DNS | **CoreDNS** in Docker op edge01 met de `view`-plugin (**gebouwd 2026-12-11**: view `tailnet` op `100.64.0.0/10`, zonebestand `db.pixelpeak.test.tailnet`; Split DNS in de admin): clients uit `100.64.0.0/10` krijgen Tailscale-adressen, de rest labadressen; alles buiten `pixelpeak.test` doorsturen naar `10.20.0.1` | dnsmasq (split horizon lastiger), `/etc/hosts` op elke client (geen echte DNS) |
| ADR-B1-06 | "Publieke buitenzijde" | Een testclient in het labnet (10.20.0.0/16) **zonder** Tailscale en zonder login, met DNS-server 10.20.27.131 (of hosts-bestand). Te bevestigen met docent. | - |
| ADR-B1-07 | Tailscale-policy | Tags `tag:edge`, `tag:media`, `tag:game`; groepen `group:minecraft`, `group:it-admins`; **grants** alleen: members -> edge:80,53 ; minecraft -> game:25565 ; it-admins -> alle tags:22. Geen subnetrouter, geen exit node. Ingebouwde `tests` in de policy. | brede `*:*` (verboden door opgave) |
| ADR-B1-08 | Minecraft-image | `itzg/minecraft-server` met **vaste image-tag** en vaste `VERSION`, `TYPE=VANILLA` | officiële server-jar in eigen Dockerfile (meer werk, zelfde resultaat) |
| ADR-B1-09 | Wereldkaart | **Gekozen (2026-12-10): BlueMap CLI `v5.31`** (ondersteunt Minecraft 26.x, uitleg 22). Statische render met een CLI-renderer als **Compose-profiel** dat alleen handmatig draait (`docker compose --profile render run --rm map-render`), daarna nginx:alpine serveert de uitvoer | live renderer/plugin (verboden: geen mods, te zwaar) |
| ADR-B1-10 | HTTP of HTTPS | Eerst HTTP (zoals de workshops). TLS met interne CA pas als bonus, als alle minimumtests slagen. | - |

---

## 4. Fasen en stappen

Uitlegnummers: Kyell gebruikt 12-15; blok 1 neemt telkens het **volgende vrije nummer** (NN) op het moment van schrijven.

Per stap: wat, welke bestanden, controle (test-ID). Elke afgeronde stap: uitlegbestand + regel in proceslog + commit (door Ewoud zelf).

### Fase 0 - Toegang en voorbereiding (±1 u)

- [x] Eerste login op edge01 en media01 met het tijdelijke wachtwoord, eigen wachtwoord kiezen, **eigen SSH-sleutel** plaatsen (uitleg 05). Daarna kan Kyell `PasswordAuthentication no` zetten.
- [x] Opgave + Ch5-Ch10 workshops doorlezen voor de onderdelen van blok 1 (Ch6 Split DNS/policy, Ch7 padanalyse, Ch8 Traefik, Ch10 forward auth).
- [~] ~~Takenbord (GitHub Projects of issues)~~ -> vervangen door de checklist in §9 van dit plan; ADR's als bestand in `docs/architecture/decisions/`.
- [x] Afspraken met Kyell (zie §6, §8 vragen 3 en 4): wie is Tailscale-beheerder, wie maakt de deploy key voor game01 (Kyell is repo-eigenaar).

### Fase 1 - game01: VM en baseline (±2 u)

- [x] Proxmox: VM 102 `game01`, 2 vCPU, 3,5 GB RAM (ballooning uit, zoals media01), 12 GB disk, 1x VirtIO op `vmbr0`.
- [x] Debian 13 zoals uitleg 03/11: hostname `game01`, domein `pixelpeak.test`, geen root-wachtwoord, eigen account met sudo, alleen SSH + standard utilities.
- [x] Vast IP `10.20.27.133/16`, gateway en **meteen** `/etc/resolv.conf` -> `nameserver 10.20.0.1` (les uit het edge01-incident).
- [x] Updates, tijdsync, SSH-sleutels (eigen + Kyell), accounts `kyell` en `docent` aanmaken zoals op de andere VM's, docentsleutel erbij (uitleg 05 stap 7).
- [x] Docker + Compose via de officiële repo (uitleg 06), `hello-world`-test.
- [x] Repo clonen met eigen deploy key (uitleg 10).
- [x] **Listener-inventaris vóór installatie**: `sudo ss -tulpn` op alle drie VM's -> `docs/network/listeners.md` (sectie 6.1 punt 8).
- Bestanden: `docs/uitleg/NN-game01-vm.md`, runbook aanvullen, `proxmox/vm-inventory.md` (alle 3 VM's: ID, vCPU, RAM, disk, IP, rol).
- Controle: `PVE-01` (resourcebudget: 5 vCPU, 10,5 GB RAM, 50 GB disk) -> `docs/architecture/resource-budget.md`.

### Fase 2 - Traefik op edge01, eerste route (±3 u) - **ontgrendelt blok 2**

- [x] Na de `auth`-route: Kyell zet de Base URL van Authentik van `http://10.20.27.132:9000` naar `http://auth.pixelpeak.test` (nodig voor OIDC en forward auth). Gedaan 2026-12-08 (`authentik_host` van de outpost).

- [x] `edge01/compose.yml` met `traefik:v3.x` (vaste tag), poort `10.20.27.131:80:80`, config read-only gemount, geen Docker-socket (file provider volstaat), `mem_limit`, healthcheck (`traefik healthcheck --ping`).
- [x] `edge01/traefik/traefik.yml`: entrypoint `web-lan`, file provider op `/etc/traefik/dynamic/`, `log.level: INFO`, `accessLog` aan (headers `Authorization`/`Cookie` droppen), `api.dashboard: true`, **`api.insecure: false`**, `ping`.
- [x] `edge01/traefik/dynamic/join.yml`: router ``Host(`join.pixelpeak.test`)`` -> `http://10.20.27.132:8081`, middleware `security-headers` (nosniff, frameDeny, referrer-policy).
- [x] Test eerst met `curl -H "Host: join.pixelpeak.test" http://10.20.27.131/` (geen DNS nodig), daarna via naam. *(curl OK 2026-12-08; via naam OK 2026-12-08 met CoreDNS + NRPT-regel)*
- [x] *(routes actief: auth 302, jellyfin 302 op 2026-12-08; WebSocket `101` OK 2026-12-11, Kyell)* Daarna routes `auth` -> `:9000` en `jellyfin` -> `:8096` zodra Kyell ze gestart heeft. Jellyfin: WebSockets werken standaard in Traefik; controleren met de browser-devtools (`101 Switching Protocols`).
- [~] *(optioneel; echt geval gelogd: `502` op 2026-12-08, zie proceslog en incidentrapport)* Foutroute oefenen: backend bewust fout zetten, in de logs (`docker compose logs traefik`, accesslog: `502`/`404`, `RouterName`) methodisch terugvinden -> notitie voor het incidentrapport.
- Bestanden *(geschreven 2026-12-08)*: `docs/uitleg/19-traefik.md`, `docs/access/reverse-proxy.md` (routes, entrypoints, middlewares, waarom static/dynamic gescheiden).
- Controle: `PRX-01` (deels), `WEB-01` (lokaal deel).

### Fase 3 - Interne DNS op edge01 (±2 u)

- [x] `edge01/dns/Corefile` + CoreDNS-dienst in `edge01/compose.yml` (vaste tag), poort `10.20.27.131:53:53/udp` en `/tcp`.
- [x] Zone `pixelpeak.test` met de namen uit §2 (eerst alleen view "lab"), `forward . 10.20.0.1`, `log`, `errors`.
- [x] *(OK 2026-12-08: DNS-vragen vanaf edge01 en beheer-pc; browser via NRPT-regel i.p.v. DNS van de pc wijzigen)* Testclient: `nslookup jellyfin.pixelpeak.test 10.20.27.131`, daarna DNS van de testclient op `10.20.27.131` zetten (of hosts-bestand) en surfen naar `http://join.pixelpeak.test`.
- [x] *(beslist 2026-12-08: VM's blijven op `10.20.0.1`; Jellyfin vindt `auth.pixelpeak.test` via `extra_hosts`, Kyell)* Afspreken of de VM's zelf edge01 als resolver gebruiken (voordeel: Authentik/Jellyfin kunnen elkaar via naam vinden; nadeel: edge01 = single point of failure voor apt). Voorstel: VM's blijven op `10.20.0.1`, alleen clients gebruiken edge01.
- Bestanden *(geschreven 2026-12-08)*: `docs/uitleg/20-dns.md`. Extra: `acl` (geen open resolver), `log` alleen voor `pixelpeak.test`.
- Controle: `DNS-01` (lokaal deel).

### Fase 4 - Firewall op alle drie VM's (±4 u)

- [x] Per VM `/etc/nftables.conf` met **alleen** `table inet pixelpeak` (eerst `delete table`, dan opnieuw definiëren). **Niet** `flush ruleset`: dat wist ook de regels van Docker en Tailscale.
- [x] *(edge01 + game01 2026-12-10; media01 bij Kyell)* Input-beleid per VM (`policy drop`, `ct state established,related accept`, `lo` accept, ICMP accept):

| VM | Toegelaten input op de host | Backendpoorten (rootless Docker: gewone `input`-keten) |
|---|---|---|
| edge01 | 22/tcp, 80/tcp, 53/udp+tcp, Tailscale (41641/udp) | - |
| media01 | 22/tcp, Tailscale | 8081, 8082, 8096, 9000: alleen `saddr 10.20.27.131` |
| game01 | 22/tcp, Tailscale | 25565: iedereen (lab + tailnet) ; 8080: alleen `saddr 10.20.27.131` |

- [x] *(game01 eerst, vangnet `systemd-run --on-active=300`, 2026-12-10)* Eerst op één VM met een **vangnet**: Proxmox-console open houden, of `nft -f` + automatische rollback (`sleep 120 && nft delete table inet pixelpeak` in een tweede sessie) zodat je jezelf niet buitensluit.
- [x] *(regels in `media01/firewall/nftables.conf`, Kyell past toe)* Afstemmen met Kyell vóór media01 (zijn diensten).
- [x] *(2026-12-10/11: backends dicht vanaf de pc, open vanaf edge01; 5432 niet gepubliceerd, 25575 luistert niet; zie PRX-02/03, SEC-01)* Positieve én negatieve tests vanaf edge01 en vanaf een testclient: `curl -m 3 http://10.20.27.132:8096/health` (client: timeout, edge01: `Healthy`), `nc -zv` op 5432 en 25575 (dicht).
- [x] **Listener-inventaris na installatie** bijwerken (meting 2, 2026-12-11).
- [x] SSH-hardening (samen): `PasswordAuthentication no`, `PermitRootLogin no` zodra iedereen (ook docent, zie `docs/access/docent-toegang.md`) een sleutel of console heeft. Gedaan 2026-12-11 door Kyell op de drie VM's (uitleg 05 stap 8).
- Bestanden: `edge01/firewall/nftables.conf`, `media01/firewall/nftables.conf` (na akkoord Kyell), `game01/firewall/nftables.conf`, `docs/uitleg/NN-firewall.md`, `docs/network/zones-access-matrix.md` (**minstens 12 stromen**: bron, doel, proto/poort, actie, reden, enforcement point, test-ID).
- Controle: `WEB-02`, `PRX-02`, `PRX-03`, `SEC-01`, `SEC-02`, `MGT-01`.

### Fase 5 - Tailscale (±4 u)

- [x] *(teamaccount, beheerd door Ewoud en Kyell; gratis plan volstond voor team + testaccount)* Eén project-tailnet; beheerder + reservebeheerder vastleggen. **Eerst controleren hoeveel gebruikers het gratis plan toelaat** (Ewoud, Kyell, docent + test-identiteiten).
- [x] Policy eerst (tags moeten bestaan vóór de nodes ze krijgen): `tagOwners`, `groups`, `grants` zoals ADR-B1-07, plus `tests`-blok (bv. media-only -> game:25565 = deny).
- [x] Per VM installeren via de officiële repo, aanmelden met een **getagde, eenmalige auth key** (nooit in Git/docs: `sudo tailscale up --auth-key=<AUTH-KEY> --hostname=edge01`). Geen `--advertise-routes`, geen `--advertise-exit-node`.
- [~] **Vervallen (ADR-B1-03):** rootless Docker kan dezelfde poort niet op twee hostadressen publiceren; de firewall stuurt `tailscale0`-verkeer met DNAT naar het labadres. Oorspronkelijk plan: tweede Traefik-entrypoint `web-ts` op het Tailscale-IP (zelfde routers op beide entrypoints) en CoreDNS ook laten luisteren op het Tailscale-IP. Docker moet **na** `tailscaled` starten, anders kan de poort niet aan het 100.x-adres binden (systemd-override `After=tailscaled.service`).
- [x] CoreDNS view "tailnet" (`100.64.0.0/10`) met de Tailscale-adressen; in de Tailscale-admin **Split DNS**: `pixelpeak.test` -> edge01-TS-IP.
- [x] *(2026-12-11: apart testaccount op een iPhone (4G), eerst media-only, daarna in `group:minecraft`, daarna verwijderd; Kyell testte VPN-01 met een Android-gsm)* Test-identiteiten: minstens één **playtester** (in `group:minecraft`) en één **media-only** gebruiker op aparte toestellen/accounts; documenteer welke.
- Bestanden: `docs/access/tailscale-policy.md` (policy zonder e-mailadressen: placeholders), `docs/uitleg/NN-tailscale.md`, offboardingprocedure (node + gebruiker + tijdelijke keys verwijderen).
- Controle: `VPN-01`, `VPN-03`, `VPN-04` (netwerkdeel), `DNS-01` (tailnet-deel), `WEB-01` (tailnet-deel).

### Fase 6 - Minecraft op game01 (±3 u)

- [x] `game01/compose.yml`, dienst `minecraft`:
  - `EULA=TRUE`, vaste `VERSION`, `TYPE=VANILLA`, `MAX_PLAYERS=5`
  - `MAX_MEMORY=2G` (heap), `mem_limit: 2560m`, `cpus: 1.5`
  - `VIEW_DISTANCE=6`, `SIMULATION_DISTANCE=4`
  - `ONLINE_MODE=TRUE`, `ENABLE_WHITELIST=TRUE`, `ENFORCE_WHITELIST=TRUE`
  - **`ENABLE_RCON=false`** (de itzg-image zet RCON standaard **aan**!), geen poort 25575
  - whitelistnamen via `.env` (niet in Git), named volume `mc-data` voor de wereld
  - poort `10.20.27.133:25565:25565` (Tailscale via DNAT in de firewall, zie fase 5)
- [x] De gedeelde `.env.example` (root) aanvullen met een sectie game01. Whitelist wordt live beheerd (geen `.env` nodig); `GAME_TS_IP`/`EDGE_TS_IP` **vervallen** door DNAT (ADR-B1-03).
- [x] (lokaal deel OK 2026-12-08; Tailscale-deel OK 2026-12-11: join via `mc.pixelpeak.test`, media-only geweigerd) Testen: lokaal joinen op `10.20.27.133`, extern via `mc.pixelpeak.test` over Tailscale; niet-gewhiteliste speler geweigerd; media-only Tailscale-gebruiker krijgt geen verbinding; `nc -zv 25575` dicht; `docker compose restart` -> wereld blijft.
- [x] Open vraag: wie heeft een **gelicentieerde Minecraft Java-client**? -> Ewoud (2026-12-08). Zo niet: vooraf met docent een alternatief afspreken (sectie 6.11).
- Bestanden: `game01/README.md` (naar model van `media01/README.md`), `docs/uitleg/NN-minecraft.md`.
- Controle: `VPN-02`, `VPN-03`, `MC-01`, `MC-02`.

### Fase 7 - Wereldkaart op game01 (±3 u)

- [x] Een stuk wereld verkennen (één zone volstaat).
- [x] Renderer kiezen en vastleggen (ADR-B1-09); render-dienst in `game01/compose.yml` met `profiles: [render]`, `cpus: 1`, `mem_limit: 1g`, wereldvolume **read-only**. Minecraft stoppen tijdens de render (consistente wereld, en renderer draait nooit tijdens performancetest/verdediging).
- [x] Dienst `world-map`: `nginx:1.28-alpine`, uitvoer read-only, `read_only: true`, `mem_limit: 64m` (gepland 256m), poort `10.20.27.133:8080:80`, healthcheck.
- [x] Uitvoer < 1 GB (172,4 MB), niet in Git (named volumes) (`**/world/`, render-uitvoer in `.gitignore` zetten).
- [x] Traefik-route `map.pixelpeak.test` -> `http://10.20.27.133:8080` (eerst zonder forward auth testen, dan meteen fase 8).
- Bestanden: `docs/uitleg/22-wereldkaart.md`.
- Controle: kaart toont aantoonbaar de labowereld (screenshot + coördinaten van een herkenbaar bouwwerk).

### Fase 8 - Samen: forward auth (±3 u, samen met Kyell)

| Wie | Wat |
|---|---|
| Kyell (Authentik) | proxy providers "forward auth (single application)" voor `admin.` en `map.pixelpeak.test`, applicaties met group binding (`pp-it-admins` / `pp-map-viewers` (+ evt. `pp-it-admins`)), TOTP-step-up voor admin, providers toevoegen aan de embedded outpost |
| Ewoud (Traefik) | middleware `authentik-forward` (`address: http://10.20.27.132:9000/outpost.goauthentik.io/auth/traefik`, `authResponseHeaders: X-authentik-*`), outpost-router met **hogere prioriteit** (`Host(admin|map|traefik) && PathPrefix(/outpost.goauthentik.io/)`), middleware op `admin`, `map` en dashboard-router |

- [x] Header-spoofing afdichten: extra middleware die binnenkomende `X-authentik-*`-headers leegmaakt vóór forward auth; `trustForwardHeader` niet blind aanzetten; backends (kaart game01:8080 en adminapp media01:8082) alleen bereikbaar vanaf edge01 (fase 4).
- [x] Dashboard `traefik.pixelpeak.test` -> `api@internal` achter forward auth (`pp-it-admins`).
- [x] Fail-closed testen (FAIL-01 PASS 2026-12-11): `sudo docker compose stop authentik-server` op media01 -> map/admin geven fout (geen inhoud), join blijft werken.
- Controle: `MAP-01`, `MAP-02`, `MAP-03`, `IAM-02`, `FAIL-01` (kaartdeel), `PRX-03` (dashboard).

### Fase 9 - VPN-analyse (±2 u)

- [x] *(2026-12-11, `docs/network/vpn-analyse.md`: school en 4G, overal direct)* `tailscale status`, `tailscale ping`, `tailscale netcheck` vanaf een extern toestel: direct, peer relay of DERP? Niet kunstmatig forceren (Ch7).
- [x] Zichtbaarheidstabel: wat ziet lokaal netwerk, ISP, Tailscale-coördinatieserver, DERP-relay, bestemmingsdienst.
- Bestanden: sectie in `docs/access/tailscale-policy.md` of `docs/network/vpn-analyse.md`.

### Fase 10 - Integratie, testen, dossier (doorlopend + ±4 u op het einde)

- [x] `docs/testing/acceptance-tests.md` (2026-12-11): centrale matrix met datum, uitvoerder, identiteit, actie, verwacht, werkelijk, PASS/FAIL/BLOCKED, geredigeerd bewijs. Blok 1 voert ook minstens enkele blok-2-tests uit (kruiscontrole, sectie 4).
- [x] Incidentrapport (`docs/operations/incident-report.md`) over meerdere lagen, bv. de Minecraft- of kaartketen uit sectie 6.12. Opgesteld 2026-12-11 (Kyell): OOM-keten media01 (DNS -> Traefik -> netwerk -> VM -> host) + X-Frame-Options + tabel kleinere incidenten. Ewoud: aanvullen met de NRPT/Split DNS-keten indien gewenst.
- [x] `docs/testing/risk-register.md`, `docs/architecture/overview.md` (schema), `proxmox/network-plan.md`. Opgesteld 2026-12-11 (Kyell); nalezen door Ewoud.
- [~] Bijdrage- en reflectienota Ewoud: ontwerp in `docs/reflectie/ewoud.md` (2026-12-11), eigen aanvullingen volgen.
- [ ] Demo-oefening: elk van beide moet de volledige keten kunnen uitleggen, ook het deel van de ander.

---

## 5. Blok-1-tests (wie voert uit, waar bewezen)

| Test | Wat bewijs je | Fase |
|---|---|---|
| PVE-01 | 3 VM's samen binnen 5 vCPU / 15 GB / 75 GB, met reserve | 1 |
| SEC-01 | guest-client bereikt geen backend- of managementpoort | 4 |
| SEC-02 | staff/playtester bereikt geen beheerinterface (SSH, dashboard, admin) | 4, 8 |
| MGT-01 | IT-beheerder: SSH met sleutel naar elke VM | 4 |
| VPN-01 | media-user via Tailscale -> Traefik -> moet nog via Authentik | 5 (+blok 2) |
| VPN-02 | playtester bereikt game01-TS-IP op 25565 | 5, 6 |
| VPN-03 | media-only bereikt 25565 niet | 5, 6 |
| VPN-04 | playtester bereikt proxy, Authentik weigert Jellyfin, SSH weigert | 5 (+blok 2) |
| DNS-01 | jellyfin/map/mc via Split DNS juist opgelost (lab én tailnet) | 3, 5 |
| PRX-01 | alle 5 hostnames juist gerouteerd | 2, 7, 8 |
| PRX-02 | 8096 niet rechtstreeks bereikbaar | 4 |
| PRX-03 | 5432, 8081, 8082 (admin), 8080 (kaart), dashboard niet breed bereikbaar | 4, 8 |
| WEB-01 | join zonder login, lokaal + tailnet | 2, 5 |
| WEB-02 | join draait op media01, alleen edge01 bereikt 8081 | 4 |
| MAP-01/02/03 | kaart: map-viewer ja, ander nee, backend dicht + spoofing faalt | 7, 8 |
| MC-01/02 | gewhiteliste playtester joint; niet-toegelaten extern + RCON dicht | 6 |
| FAIL-01 | IdP uit: map/admin dicht, join werkt nog | 8 |

---

## 6. Afstemming met blok 2 (de raakvlakken)

| Raakvlak | Afspraak die nodig is |
|---|---|
| Hostnames | lijst in §2 is de bron; Kyell gebruikt exact deze in Authentik (redirect-URI `http://jellyfin.pixelpeak.test/sso/OID/redirect/authentik` of wat de plugin vraagt) |
| Poorten media01 | 8081 join / 8082 adminapp (whoami) / 8096 Jellyfin / 9000 Authentik, alleen op 10.20.27.132 |
| Trusted proxy | Authentik `TRUSTED_PROXY_CIDRS=10.20.27.131/32` (staat al) en Jellyfin "known proxies" = 10.20.27.131 |
| Firewall media01 | Ewoud schrijft de regels, Kyell keurt goed en past toe |
| Outpost | embedded outpost op `:9000`, `authentik_host` = `http://auth.pixelpeak.test` |
| Tailscale-groep vs. Authentik-groep | `group:minecraft` (Tailscale) en `pp-playtesters` (Authentik) worden **afzonderlijk** toegekend (sectie 6.6 punt 6); offboarding schrapt beide + whitelist |
| Review | elke wijziging door de ander nagekeken (sectie 4) |

---

## 7. Risico's en valkuilen

| Risico | Maatregel |
|---|---|
| Jezelf buitensluiten met de firewall | Proxmox-console open, automatische rollback bij eerste test |
| Beheer-pc en testers komen via de school-VPN binnen als `10.21.2.100` (NAT, gedeeld door alle VPN-gebruikers; gemeten 2026-12-08) | firewall: beheer-SSH ook vanaf `10.21.2.100` toelaten (lockout voorkomen), maar niet als identiteit gebruiken (sleutels doen dat); CoreDNS-view: `100.64.0.0/10` blijft uniek voor Tailscale; overlap Tailscale/school-VPN (beide `100.x`) op de pc testen in fase 5 |
| `flush ruleset` wist Docker- en Tailscale-regels | alleen eigen tabel `inet pixelpeak` beheren |
| Docker-poorten omzeilen de `input`-keten | prerouting-keten of DOCKER-USER, en altijd negatief testen vanaf een client |
| Traefik/CoreDNS starten vóór Tailscale-IP bestaat | systemd-afhankelijkheid Docker na tailscaled; testen na reboot |
| itzg zet RCON standaard aan | `ENABLE_RCON=false` + `nc -zv 25575` |
| Gratis Tailscale-plan te weinig gebruikers voor test-identiteiten | vroeg nagaan; anders met docent afspreken |
| Geen Minecraft-licentie in het team | vroeg met docent afspreken (sectie 6.11) |
| RAM game01: Minecraft 2,5 GB + kaart 256 MB + render 1 GB | renderer alleen draaien als Minecraft gestopt is |
| Secrets in Git (auth keys, whitelist, e-mails) | placeholders, `.env`, `git diff` nakijken vóór elke commit |
| Compose op de verkeerde VM starten | prompt nakijken; alleen in de map met de naam van de VM |

---

## 8. Open vragen

1. Docent: welke testclient/labbereik geldt als "publieke buitenzijde" (ADR-B1-06)?
2. ~~Docent: Minecraft-client met licentie beschikbaar, of alternatief?~~ -> Ewoud heeft een Java-licentie (2026-12-08).
3. ~~Kyell: wie is Tailscale-beheerder / reservebeheerder?~~ -> Ewoud beheert het tailnet (gratis plan) en doet Tailscale + firewall op alle drie de VM's, ook media01 (2026-12-10).
4. ~~Kyell: deploy key voor game01 toevoegen (repo-eigenaar).~~ -> gedaan (2026-12-08).
5. ~~Kyell: Docker op game01 door wie?~~ -> Ewoud, volgens uitleg 06 (2026-12-07).
6. ~~Kyell: poort adminapp~~ -> beantwoord in de repo: media01:8082 (whoami).
7. ~~Samen: gebruiken de VM's zelf de interne DNS op edge01 of blijven ze op 10.20.0.1?~~ -> blijven op `10.20.0.1`; Jellyfin via `extra_hosts` (2026-12-08).
8. ~~Kyell: schakelt hij rootful Docker op media01 uit?~~ -> ja, alle drie VM's rootless (2026-12-10).
9. ~~Ewoud: edge01 en game01 ook naar rootless Docker?~~ -> ja (Kyell, 2026-12-10); gewone `input`-keten, ADR-B1-02 vervallen.

---

## 9. Checklist (stand 2026-12-11)

Wat nog open staat voor blok 1, in de volgorde van het plan. Afvinken bij afronding.

### Kleine restpunten

- [x] Deploy key `edge01-Ewoud` verwijderen op GitHub (Settings -> Deploy keys), als die ooit toegevoegd is; niet meer nodig sinds de gedeelde repo in `/opt`. Gecontroleerd 2026-12-11 (Kyell): staat er niet; alleen `edge01`, `media01` en `game01`.
- [x] edge01: `sudo apt full-upgrade` + herstarttest (kernel 6.12.121, 2026-12-11).
- [x] Jellyfin-WebSocket: `/socket` -> `101` (Jellyfin-account van Kyell nodig). OK 2026-12-11 (Kyell, `test-media`).
- [~] Optioneel: foutroute bewust oefenen (tijdelijke route naar een dode poort, `502` in de accesslog terugvinden). Het echte `502`-incident staat al in de proceslog.
- [ ] Authentik-account `ewoud`: inloggen, eigen wachtwoord en TOTP instellen (nodig om admin te testen in fase 8).
- [x] Proxmox: ballooning + guest agent op alle VM's, minimums 1/3/3 GiB, resourcebudget aangevuld (Kyell, 2026-12-11).
- [ ] Kyell laten testen: pull als `kyell` op game01.

### Fase 4 - firewall (volgende)

- [x] game01 eerst: `game01/firewall/nftables.conf`; SSH vanaf labnet en `10.21.2.100`, 25565 voor iedereen, 8080 alleen vanaf edge01.
- [x] Testen met vangnet (Proxmox-console open + automatisch weghalen na 5 minuten), dan persistent maken. Herstarttest game01 OK.
- [x] edge01 (22, 80, 53). Herstarttest OK 2026-12-11.
- [x] *(geladen + persistent 2026-12-11 door Ewoud, met medeweten van Kyell)* media01: regels schrijven, Kyell keurt goed en past toe (rootless -> gewone `input`-keten).
- [x] Negatieve tests (2026-12-11): backends (8081/8082/8096/9000/8080) niet bereikbaar vanaf de pc, wel vanaf edge01; 5432 en 25575 dicht.
- [x] Listeners opnieuw meten op alle drie VM's (meting 2, 2026-12-11).
- [x] Docs: `docs/uitleg/21-firewall.md`, `docs/network/zones-access-matrix.md` (23 stromen).
- [x] Samen: SSH-hardening (`PasswordAuthentication no`, `PermitRootLogin no`) zodra iedereen, ook de docent, een sleutel heeft. Gedaan 2026-12-11.

### Fase 5 - Tailscale

- [x] Beheerder tailnet: Ewoud, gratis plan, projectaccount (2026-12-10).
- [x] Policy eerst: tags, `group:minecraft`, grants (members -> edge:80,53; minecraft -> game:25565; IT -> 22), `tests`-blok; geen subnet routes of exit nodes.
- [x] Tailscale op de 3 VM's, getagd (`tag:edge`, `tag:media`, `tag:game`), `--accept-dns=false` (2026-12-11).
- [x] edge01: DNAT `tailscale0` 80/53 naar het labadres (i.p.v. `web-ts`; rootless kan niet dubbel publiceren), view `tailnet` in CoreDNS.
- [x] game01: Minecraft via DNAT `tailscale0:25565` -> `10.20.27.133`.
- [x] Split DNS in de Tailscale-admin: `pixelpeak.test` -> `100.126.178.81`.
- [x] NRPT-regel `.pixelpeak.test` op de beheer-pc weggehaald (2026-12-11).
- [x] Test-identiteiten: playtester + media-only (één testaccount, rol gewisseld via `group:minecraft`; 2026-12-11).
- [x] Tests: VPN-01..04, DNS-01 (tailnet), WEB-01 (tailnet), MC-02 extern: alle PASS (2026-12-11).
- [x] Docs: `docs/access/tailscale-policy.md` (zonder e-mailadressen), uitleg 23, offboarding (IAM-06, `enrollment-lifecycle.md`).

### Fase 7 - wereldkaart

- [x] Stuk wereld verkennen.
- [x] Renderer kiezen die Minecraft 26.3 aankan: BlueMap CLI v5.31, ADR-B1-09.
- [x] Render-dienst met `profiles: [render]`, wereld read-only, Minecraft gestopt tijdens het renderen.
- [x] Dienst `world-map` (nginx) op `10.20.27.133:8080`.
- [x] Uitvoer < 1 GB en niet in Git (172,4 MB in volume `map-web`).
- [x] Bewijs: coördinaten van een herkenbaar bouwwerk op de kaart (2026-12-11, uitleg 22).

### Fase 8 - forward auth (samen)

- [x] Kyell: 3 Proxy Providers (admin, map, traefik) + embedded outpost, groepen `pp-it-admins` (+ TOTP) en `pp-map-viewers`. Admin gedaan 2026-12-09 (`pp-admin-forward`, TOTP-step-up, uitleg 15); map gedaan 2026-12-11 (`pp-map-forward`, MAP-01..03 PASS); traefik gedaan 2026-12-11 (`pp-traefik-forward`, TOTP, PRX-03 dashboard PASS).
- [x] Positief: admin alleen IT met TOTP, map alleen map-viewers, dashboard alleen IT.
- [x] Negatief: andere groep geweigerd, valse header werkt niet. Admin: IAM-01 PASS, IAM-02 PASS (via Traefik 2026-12-09, rechtstreeks dicht na de firewall 2026-12-11).
- [x] Fail-closed: Authentik stoppen -> map/admin dicht, join werkt nog.
- [x] Tests: MAP-01..03, IAM-02, FAIL-01, PRX-03. Alle vijf PASS op 2026-12-11 (Kyell; uitleg 15).

### Fase 9 - VPN-analyse

- [x] `tailscale status`, `ping`, `netcheck` vanaf een extern toestel: direct, peer relay of DERP (niets forceren).
- [x] Zichtbaarheidstabel: lokaal netwerk, ISP, Tailscale, relay, dienst (`docs/network/vpn-analyse.md`).

### Fase 10 - dossier en verdediging

- [x] ADR's uitschrijven in `docs/architecture/decisions/` (ADR-B1-01..10, 2026-12-11).
- [x] `docs/testing/acceptance-tests.md` (alle 28 PASS op 2026-12-11): centrale testmatrix, ook enkele blok-2-tests als kruiscontrole.
- [x] Incidentrapport over meerdere lagen (bv. DNS -> Traefik -> Authentik -> kaart). Zie hierboven (2026-12-11).
- [x] `docs/testing/risk-register.md`, `docs/architecture/overview.md`, `proxmox/network-plan.md` (Kyell, 2026-12-11). `EDGE_TS_IP`/`GAME_TS_IP` in `.env.example` vervallen (DNAT).
- [x] Listeners: laatste meting op alle VM's (2026-12-11).
- [~] Bijdrage- en reflectienota (ontwerp `docs/reflectie/ewoud.md`).
- [ ] Demo oefenen, ook het deel van Kyell kunnen uitleggen.

### Open vragen

Zie §8: alleen vraag 1 staat nog open (docent: publieke testclient, ADR-B1-06). Nog te doen samen: docent uitnodigen in de tailnet en aan de groepen toevoegen, demo oefenen.
