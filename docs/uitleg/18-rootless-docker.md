# 18 - Rootless Docker (media01, edge01, game01)

> **In het kort:** onze Docker-daemon draait niet meer als root maar als het dienstaccount `dockersvc`. Breekt iemand uit een container, dan is hij geen root op de VM. We tonen hoe user namespaces werken (UID-mapping), waarom het bron-IP standaard verloren ging en hoe we dat oplosten, en hoe we onze stacks verhuisden zonder data te verliezen.
>
> | | |
> |---|---|
> | **Voorkennis** | [06](06-docker.md), [10](10-repo-op-vm.md) |
> | **Kernbegrippen** | rootless, user namespace, subuid/subgid, `machinectl`, linger, cgroup-delegatie, slirp4netns, userland-proxy, `br_netfilter` |
> | **Tests** | bron-IP (`RemoteAddr`, client-IP in Authentik), herstarttest |

## Wat

De Docker-daemon draait niet meer als **root**, maar als het dienstaccount **`dockersvc`** (rootless Docker). Breekt iemand uit een container, dan is hij alleen `dockersvc`, geen root op de VM. Proef op media01 (Kyell); edge01 en game01 beslist Ewoud.

```mermaid
flowchart LR
    subgraph Vroeger
        R1[dockerd als root] --> C1[containers]
        C1 -. "uitbraak = root op de VM" .-> H1[(host)]
    end
    subgraph Nu
        R2[dockerd als dockersvc] --> C2[containers]
        C2 -. "uitbraak = alleen dockersvc" .-> H2[(host)]
    end
```

| | Rootful (vroeger) | Rootless (nu) |
|---|---|---|
| Daemon draait als | root | `dockersvc` |
| `root` in een container is op de host | UID 0 | UID 296608 (eigen reeks van 65536) |
| Starten | `sudo docker compose ...` | `sudo machinectl shell dockersvc@`, dan `docker compose ...` |
| Firewall | Docker omzeilt de input-firewall (`DOCKER-USER`) | poorten zijn gewone sockets: de gewone firewall geldt |
| `git pull` | eigen account | ongewijzigd: eigen account |

## Fasen

| Fase | Wat | Status |
|---|---|---|
| 1 | dienstaccount + rootless Docker naast de rootful installatie | klaar (2026-12-08) |
| 2 | back-up volumes uit rootful Docker | klaar (2026-12-08) |
| 3 | volumes terugzetten in rootless, stack starten | klaar (2026-12-08); bron-IP OK na fix (zie 3b) |
| 4 | rootful Docker uitschakelen | klaar (2026-12-08); herstarttest OK |
| 5 | hardening per container | |

## Hoe

### Fase 1a - Pakketten, dienstaccount, delegatie

```bash
sudo apt install -y uidmap dbus-user-session slirp4netns systemd-container docker-ce-rootless-extras
sudo adduser --disabled-password --gecos "Rootless Docker" dockersvc
grep dockersvc /etc/subuid /etc/subgid
sudo loginctl enable-linger dockersvc
```

| Onderdeel | Betekenis |
|---|---|
| `uidmap` | `newuidmap`/`newgidmap`: een gewone gebruiker mag een reeks UID's gebruiken in containers |
| `dbus-user-session` | systemd-sessie per gebruiker, nodig voor een Docker-dienst als gebruiker |
| `slirp4netns` | netwerk voor rootless containers; port driver die het bron-IP bewaart |
| `systemd-container` | levert `machinectl`, om een echte sessie als `dockersvc` te openen |
| `docker-ce-rootless-extras` | scripts voor rootless Docker (stond er al) |
| `adduser --disabled-password` | dienstaccount zonder wachtwoord: niet rechtstreeks inloggen |
| `grep ... /etc/subuid /etc/subgid` | controle: eigen reeks UID's en GID's |
| `loginctl enable-linger` | diensten van `dockersvc` draaien ook zonder ingelogde gebruiker en starten mee bij opstarten |

Resultaat: `dockersvc:296608:65536` in `/etc/subuid` en `/etc/subgid`.

```bash
sudo mkdir -p /etc/systemd/system/user@.service.d
printf '[Service]\nDelegate=cpu cpuset io memory pids\n' | sudo tee /etc/systemd/system/user@.service.d/delegate.conf
sudo systemctl daemon-reload
sudo systemctl restart user@$(id -u dockersvc).service
```

| Onderdeel | Betekenis |
|---|---|
| `user@.service.d/delegate.conf` | extra instelling voor alle gebruikerssessies van systemd |
| `Delegate=cpu cpuset io memory pids` | een gebruiker mag zelf CPU, geheugen, I/O en processen begrenzen: nodig voor `mem_limit`, `cpus`, `pids_limit` |
| `daemon-reload` | systemd leest de instellingen opnieuw |
| `restart user@<uid>.service` | de sessie van `dockersvc` liep al (linger) vóór het delegatiebestand; herstarten zodat het geldt |

### Fase 1b - Rootless Docker installeren (als `dockersvc`)

```bash
sudo machinectl shell dockersvc@
```

| Onderdeel | Betekenis |
|---|---|
| `machinectl shell dockersvc@` | volwaardige loginsessie als `dockersvc` (met `XDG_RUNTIME_DIR` en eigen systemd); `sudo -u` geeft die niet |

In die sessie:

```bash
dockerd-rootless-setuptool.sh install --force
mkdir -p ~/.config/systemd/user/docker.service.d
printf '[Service]\nEnvironment="DOCKERD_ROOTLESS_ROOTLESSKIT_NET=slirp4netns"\nEnvironment="DOCKERD_ROOTLESS_ROOTLESSKIT_PORT_DRIVER=slirp4netns"\n' > ~/.config/systemd/user/docker.service.d/override.conf
systemctl --user daemon-reload
systemctl --user enable --now docker
echo 'export DOCKER_HOST=unix:///run/user/$(id -u)/docker.sock' >> ~/.bashrc
export DOCKER_HOST=unix:///run/user/$(id -u)/docker.sock
```

| Onderdeel | Betekenis |
|---|---|
| `dockerd-rootless-setuptool.sh install` | installeert de daemon als dienst van deze gebruiker |
| `--force` | nodig zolang de rootful Docker nog draait (fase 4) |
| `ROOTLESSKIT_NET=slirp4netns` | netwerk van de containers via slirp4netns |
| `ROOTLESSKIT_PORT_DRIVER=slirp4netns` | poorten doorsturen met behoud van het **echte bron-IP** (trusted proxy `10.20.27.131` in Authentik, audit-logs) |
| `systemctl --user enable --now docker` | start de daemon nu en bij elke opstart (`--user` = dienst van deze gebruiker) |
| `DOCKER_HOST=unix:///run/user/<uid>/docker.sock` | het `docker`-commando praat met de rootless daemon |
| `>> ~/.bashrc` | variabele vast voor elke sessie van `dockersvc` |

### Controle fase 1

| Test | Resultaat (2026-12-08) |
|---|---|
| `docker info --format '{{.SecurityOptions}} {{.CgroupVersion}}'` | `[name=seccomp,profile=builtin name=rootless name=cgroupns] 2` |
| `docker run --rm hello-world` | "Hello from Docker!" |
| `docker run --rm --memory 64m --cpus 0.5 --pids-limit 50 alpine echo limieten-ok` | `limieten-ok`: limieten werken (delegatie OK) |

### Fase 2 - Back-up uit rootful Docker (als `kyell`)

```bash
cd /opt/pixelpeak-enterprise-group4/media01
sudo docker compose down
sudo install -d -m 700 -o dockersvc -g dockersvc /var/tmp/pp-migratie
for v in authentik-db authentik-data jellyfin-config; do
  sudo docker run --rm -v media01_$v:/v:ro alpine tar -C /v -czf - . | sudo -u dockersvc tee /var/tmp/pp-migratie/$v.tar.gz > /dev/null
done
sudo chown dockersvc:dockersvc .env
```

| Onderdeel | Betekenis |
|---|---|
| `docker compose down` | stopt de rootful stack, **zonder `-v`**: de oude volumes blijven als vangnet |
| `install -d -m 700 -o dockersvc` | tijdelijke map die alleen `dockersvc` leest (back-ups bevatten wachtwoord-hashes) |
| `docker run --rm -v media01_$v:/v:ro alpine` | tijdelijke container die het volume read-only koppelt |
| `tar -C /v -czf - .` | inpakken (`-c`), comprimeren (`-z`), naar de uitvoer (`-f -`) |
| `\| sudo -u dockersvc tee ...` | als `dockersvc` naar een bestand schrijven |
| `chown dockersvc:dockersvc .env` | Compose draait als `dockersvc` en moet `.env` lezen (rechten blijven `600`) |

`jellyfin-cache` gaat niet mee: cache, wordt opnieuw opgebouwd.

### Fase 3 - Terugzetten en starten (als `dockersvc`)

```bash
sudo machinectl shell dockersvc@
cd /opt/pixelpeak-enterprise-group4/media01
docker compose create
for v in authentik-db authentik-data jellyfin-config; do
  docker run --rm -i -v media01_$v:/v alpine tar -C /v -xzf - < /var/tmp/pp-migratie/$v.tar.gz
done
docker compose up -d
```

| Onderdeel | Betekenis |
|---|---|
| `docker compose create` | images ophalen, volumes en containers aanmaken zonder te starten (volumes krijgen de Compose-labels) |
| `docker run --rm -i ... tar -xzf -` | back-up uitpakken in het nieuwe volume; `-i` = lezen van de invoer |
| eigenaars | `tar` draait als root **in** de container; dat wordt automatisch gemapt naar de UID-reeks van `dockersvc` |

Controle (2026-12-08):

| Test | Resultaat |
|---|---|
| `sudo docker ps` (rootful) | leeg |
| `docker compose ps` als `dockersvc` | 6 containers, allemaal up, 5 met healthcheck `healthy` |
| `docker volume ls` als `dockersvc` | `media01_authentik-data`, `media01_authentik-db`, `media01_jellyfin-cache`, `media01_jellyfin-config` |
| `curl ... http://10.20.27.132:8081` | `200` |

Terugdraaien: als `dockersvc` `docker compose down`; als `kyell` `sudo chown root:root .env` en `sudo docker compose up -d` (de rootful volumes bestaan nog tot fase 4).

### Fase 3b - Bron-IP behouden (bevinding en fix)

Test vanaf edge01 (alleen vanaf een **ander** toestel zinvol; vanaf media01 zelf zie je altijd de gateway):

```bash
curl -s http://10.20.27.132:8082 | grep -i remoteaddr
```

| Onderdeel | Betekenis |
|---|---|
| `curl http://10.20.27.132:8082` | de adminapp (whoami) toont wat ze van de aanvraag ziet |
| `grep -i remoteaddr` | alleen de regel met het IP van de afzender |

Eerste resultaat: `RemoteAddr: 172.18.0.1` (gateway van het Docker-netwerk) in plaats van `10.20.27.131`. Gevolg zou zijn: trusted proxy van Authentik werkt niet, verkeerde IP's in audit-logs.

Oorzaken (twee):

1. **Override niet actief**: `ps -eo args | grep -o 'port-driver=[a-z0-9]*'` gaf `builtin`. `dockerd-rootless-setuptool.sh install` had de daemon al gestart; `systemctl --user enable --now` herstart een draaiende dienst niet, dus de override werd nooit gelezen.
2. **userland-proxy**: ook met slirp4netns vervangt de userland-proxy van Docker het bron-IP door de gateway. Zonder userland-proxy gebruikt Docker NAT-regels; daarvoor is de kernelmodule `br_netfilter` nodig.

Fix:

```bash
# als kyell
sudo modprobe br_netfilter
echo br_netfilter | sudo tee /etc/modules-load.d/br_netfilter.conf
# als dockersvc (sudo machinectl shell dockersvc@)
mkdir -p ~/.config/docker
echo '{"userland-proxy": false}' > ~/.config/docker/daemon.json
systemctl --user daemon-reload
systemctl --user restart docker
cd /opt/pixelpeak-enterprise-group4/media01
docker compose up -d --force-recreate
```

| Onderdeel | Betekenis |
|---|---|
| `modprobe br_netfilter` | verkeer over een netwerkbrug gaat door netfilter; nodig zonder userland-proxy |
| `/etc/modules-load.d/br_netfilter.conf` | module automatisch laden bij opstarten |
| `~/.config/docker/daemon.json` | configuratie van de **rootless** daemon (die van root staat in `/etc/docker/`) |
| `"userland-proxy": false` | poorten via NAT-regels in plaats van een proxyproces: bron-IP blijft |
| `daemon-reload` + `restart docker` | override en `daemon.json` effectief inlezen |
| `up -d --force-recreate` | containers opnieuw aanmaken met de nieuwe poortinstelling; volumes blijven |

Resultaat (2026-12-08): `port-driver=slirp4netns`; vanaf edge01 `RemoteAddr: 10.20.27.131:37272` en `10.20.27.131:59788` -> bron-IP behouden.

**Eindtest via Traefik (vraag van Ewoud):** inloggen in Authentik via `http://auth.pixelpeak.test`. In Gebeurtenissen -> Logs toont het login-event als Client-IP **`10.21.2.100`**, het IP van de laptop. De keten werkt dus volledig: rootless bewaart het bron-IP (Authentik ziet edge01 als afzender), Authentik vertrouwt edge01 als proxy en neemt het echte IP uit `X-Forwarded-For`. Bewijs: `2026-12-08-authentik-client-ip-via-traefik.png`.

```mermaid
sequenceDiagram
    participant L as Laptop 10.21.2.100
    participant T as Traefik (edge01) 10.20.27.131
    participant A as Authentik (media01, rootless)
    L->>T: GET auth.pixelpeak.test
    T->>A: + X-Forwarded-For: 10.21.2.100 (bron-IP 10.20.27.131 blijft)
    A->>A: bron 10.20.27.131 = trusted proxy -> client = 10.21.2.100
    A-->>L: login, event met Client-IP 10.21.2.100
```

**Open bevinding:** rechtstreeks `http://10.20.27.132:8096` vanaf de laptop via de VPN-interface `wt0` (bronadres `100.78.17.0`) geeft wel een TCP-verbinding maar geen HTTP-antwoord; vanaf edge01 werkt het (`200`). Niet verder onderzocht: rechtstreekse toegang tot de backendpoorten gaat toch dicht (firewall, alleen edge01). De bedoelde weg via Traefik werkt.

### Fase 4 - Rootful Docker uitschakelen (als `kyell`)

```bash
sudo systemctl disable --now docker.service docker.socket containerd.service
sudo rm -rf /var/tmp/pp-migratie
sudo reboot
```

| Onderdeel | Betekenis |
|---|---|
| `disable --now` | stopt de dienst nu en start ze niet meer bij het opstarten |
| `docker.socket` | anders start de root-daemon vanzelf terug bij `sudo docker ...` |
| `containerd.service` | runtime van de root-Docker; rootless heeft een eigen containerd |
| `rm -rf /var/tmp/pp-migratie` | tar-back-ups weg (bevatten wachtwoord-hashes); oude volumes in `/var/lib/docker` blijven als vangnet (opruimplan) |
| `reboot` | bewijzen dat alles vanzelf rootless opstart |

Controle na de herstart (2026-12-08):

| Test | Resultaat |
|---|---|
| `sudo passwd -S dockersvc` | `dockersvc L ...`: wachtwoord vergrendeld, niet rechtstreeks inloggen |
| `systemctl is-enabled docker.service docker.socket containerd.service` | 3x `disabled` |
| `docker compose ps` als `dockersvc` | 6 containers up; Jellyfin eerst `unhealthy` tijdens opstarten (healthcheck sneller dan opstarttijd), na ±1 minuut alles `healthy` |
| bron-IP vanaf edge01 | `RemoteAddr: 10.20.27.131` |
| browser: Authentik en Jellyfin | gebruikers, groepen, flows, bibliotheek en SSO-plugin aanwezig: data volledig meegekomen |

**Waarom geen wachtwoord voor `dockersvc`:** een dienstaccount is geen persoon. Zonder wachtwoord (en zonder `authorized_keys`) kan niemand er rechtstreeks op inloggen; de enige weg is `sudo machinectl shell dockersvc@` vanaf een eigen account, dus met naam in de sudo-log.

## edge01 (2026-12-08)

Zelfde aanpak als media01, met twee verschillen: **geen data te migreren** (Traefik en CoreDNS hebben alleen config uit de repo, read-only, geen volumes, geen `.env`) en **poorten onder 1024** (80 voor Traefik, 53 voor CoreDNS).

```mermaid
flowchart LR
    C["Laptop / tailnet"] -- ":80 HTTP<br/>:53 DNS" --> S["slirp4netns<br/>(proces van dockersvc)"]
    S -- "bron-IP bewaard" --> T["Traefik / CoreDNS<br/>in rootless containers"]
    T -- "X-Forwarded-For: echt IP" --> M["media01 / game01"]
```

### Fase 1 - zoals media01, plus poorten

Fase 1a en 1b zoals hierboven, met `br_netfilter` en `{"userland-proxy": false}` meteen erbij en **expliciet** `systemctl --user restart docker` na de override (les van media01). Extra:

```bash
echo 'net.ipv4.ip_unprivileged_port_start=53' | sudo tee /etc/sysctl.d/99-rootless-poorten.conf
sudo sysctl --system | grep unprivileged
```

| Onderdeel | Betekenis |
|---|---|
| `net.ipv4.ip_unprivileged_port_start=53` | vanaf poort 53 mag een gewone gebruiker een poort openen (standaard pas vanaf 1024); nodig voor 53 en 80 |
| `/etc/sysctl.d/99-rootless-poorten.conf` | blijft na herstart |
| `sysctl --system` | alle sysctl-bestanden nu inlezen |

**Afweging:** elke gebruiker op edge01 kan nu poorten 53-1023 openen (SSH 22 blijft beschermd). Op edge01 staan alleen teamaccounts, de docent en `dockersvc`; dat risico is kleiner dan een Docker-daemon als root.

Controle fase 1 (2026-12-08): `port-driver=slirp4netns` meteen goed; `name=rootless`, cgroup v2; `limieten-ok`.

### Fase 2 - Overschakelen

```bash
git -C /opt/pixelpeak-enterprise-group4 pull
cd /opt/pixelpeak-enterprise-group4/edge01
sudo docker compose down
sudo machinectl shell dockersvc@ /bin/bash -lc 'cd /opt/pixelpeak-enterprise-group4/edge01 && docker compose up -d && docker compose ps'
```

| Onderdeel | Betekenis |
|---|---|
| `sudo docker compose down` | stopt Traefik en CoreDNS in de root-Docker (geen volumes: niets te verliezen) |
| `machinectl shell ... docker compose up -d` | start dezelfde stack in de rootless Docker |

Controle (2026-12-08):

| Test | Resultaat |
|---|---|
| `curl -H "Host: join.pixelpeak.test" http://10.20.27.131/` | `200` |
| `sudo ss -tulnp \| grep -E '10.20.27.131:(80\|53)'` | 80/tcp, 53/tcp en 53/udp door `slirp4netns` |
| `Resolve-DnsName join.pixelpeak.test -Server 10.20.27.131` (laptop) | `10.20.27.131`: DNS over UDP werkt via slirp4netns |
| `docker logs traefik --tail 5` na bezoek vanaf laptop | client `10.21.2.100` (laptop) in het toegangslog: Traefik ziet het echte IP |

### Fase 4 - Root-Docker uitschakelen en herstarttest

```bash
sudo systemctl disable --now docker.service docker.socket containerd.service
sudo reboot
```

Na de herstart (2026-12-08): `traefik` Up (healthy) en `coredns` Up, vanzelf gestart via linger en `restart: unless-stopped`.

| Test na herstart | Resultaat |
|---|---|
| `systemctl is-enabled docker.service docker.socket containerd.service` | 3x `disabled` |
| `sudo passwd -S dockersvc` | `dockersvc L ...` (vergrendeld) |
| `curl -H "Host: join.pixelpeak.test" http://10.20.27.131/` | eerst `504`, ook edge01 -> media01:8081 rechtstreeks gaf geen antwoord; enkele minuten later `200` |

**Oorzaak `504`:** media01 lag op dat moment af (oorzaak nog te achterhalen, zie proceslog). Niet veroorzaakt door rootless op edge01: ook rechtstreeks vanaf de host edge01 kwam er geen antwoord. Toen media01 terug was: `200`. Stabiliteit controleren met een herhaalde test:

```bash
for i in $(seq 20); do curl -s -o /dev/null -w "%{http_code} " --max-time 5 -H "Host: join.pixelpeak.test" http://10.20.27.131/; done; echo
```

| Onderdeel | Betekenis |
|---|---|
| `for i in $(seq 20); do ...; done` | 20 keer na elkaar |
| `-w "%{http_code} "` | alleen de statuscode, met een spatie ertussen |
| `--max-time 5` | elke poging stopt na 5 seconden |

## Waarom

- **Kleinste rechten**: de daemon heeft geen root meer; een uitbraak uit een container geeft alleen de rechten van `dockersvc`.
- **UID-mapping**: root in een container is op de host een gewone, ongebruikte UID (vanaf 296608).
- **Firewall**: rootless poorten zijn gewone sockets op de host, dus de gewone input-firewall geldt; rootful Docker omzeilt die.
- **slirp4netns als port driver**: de standaard (builtin) toont niet het echte bron-IP; dan klopt de trusted proxy van Authentik niet meer.
- **Dienstaccount, geen persoonlijk account**: de containers horen bij de VM. Teamleden starten ze via `sudo machinectl shell dockersvc@`: met hun eigen naam in de sudo-log.

## Valkuilen

- `sudo -u dockersvc docker ...` werkt niet: geen `XDG_RUNTIME_DIR`. Altijd `machinectl shell`.
- Zonder `Delegate=` weigert Docker `mem_limit`/`cpus`.
- De delegatie geldt pas na een herstart van `user@<uid>.service` als de sessie al liep.
- Na `dockerd-rootless-setuptool.sh install` een override toevoegen: daarna **`systemctl --user restart docker`**, `enable --now` herstart niet. Controle: `ps -eo args | grep -o 'port-driver=[a-z0-9]*'`.
- slirp4netns alleen is niet genoeg voor het bron-IP: ook `"userland-proxy": false` (+ `br_netfilter`).
- Bron-IP testen vanaf een ander toestel, niet vanaf media01 zelf.
- Tailscale op edge01 (fase 5 van blok 1): Traefik moet op het Tailscale-IP luisteren. De rootless Docker is een **gebruikersdienst** en kan niet zomaar `After=tailscaled.service` krijgen. Mogelijke oplossing: luisteren op `0.0.0.0` met firewallregels, of de rootless dienst laten wachten tot het Tailscale-IP bestaat. Uitwerken met Ewoud.

## game01 (2026-12-08)

Zelfde aanpak als media01 (fase 1-4). Verschillen: poort 25565 ligt boven 1024 (geen sysctl nodig), geen `.env`, en één volume `game01_mc-data` met de wereld, `whitelist.json`, `ops.json` en de logs. We deden dit in afspraak met Ewoud (game01 is zijn VM), op een moment dat niemand speelde.

```bash
# fase 2, als kyell
cd /opt/pixelpeak-enterprise-group4/game01
sudo docker compose down
sudo install -d -m 700 -o dockersvc -g dockersvc /var/tmp/pp-migratie
sudo docker run --rm -v game01_mc-data:/v:ro alpine tar -C /v -czf - . | sudo -u dockersvc tee /var/tmp/pp-migratie/mc-data.tar.gz > /dev/null
# fase 3, als dockersvc
docker compose create
docker run --rm -i -v game01_mc-data:/v alpine tar -C /v -xzf - < /var/tmp/pp-migratie/mc-data.tar.gz
docker compose up -d
```

| Onderdeel | Betekenis |
|---|---|
| `docker compose down` | stopt Minecraft netjes: `stop_grace_period: 60s` geeft de server tijd om de wereld op te slaan. Nooit de VM hard afzetten |
| `tar` van `game01_mc-data` | wereld + whitelist + logs; het volume heet `<map>_<volume>` = `game01_mc-data` |
| `docker compose create` + `tar -xzf` | nieuw volume in de rootless Docker, back-up erin, eigenaars vanzelf gemapt |

Controle (2026-12-08/09):

| Test | Resultaat |
|---|---|
| `docker compose ps` na herstart (als `dockersvc`) | `minecraft` Up, `healthy` |
| `sudo ss -tlnp \| grep 25565` | `10.20.27.133:25565` door `slirp4netns` |
| `systemctl is-enabled docker.service docker.socket containerd.service` | 3x `disabled` |
| `whitelist list` via de console | "There are 2 whitelisted player(s)": whitelist en wereld zijn meegekomen |

Gevolg voor uitleg 17: Docker-commando's op game01 (whitelist, logs) voortaan als `dockersvc`, bv. `sudo machinectl shell dockersvc@ /bin/bash -lc 'docker exec --user 1000 minecraft mc-send-to-console whitelist list'`.
