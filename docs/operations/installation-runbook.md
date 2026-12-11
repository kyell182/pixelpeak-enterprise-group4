# Installatie-runbook

## edge01

Datum: 2026-12-03 - uitgevoerd door: Kyell

### Proxmox-VM

- VM-ID 100, naam edge01
- 1 vCPU, 1,5 GB RAM, 10 GB disk
- 1 netwerkkaart: VirtIO, bridge vmbr0 (geen extra bridge/VLAN)

### Debian-installatie

- ISO: Debian 13 (trixie), tekstinstaller ("Install")
- Hostname: edge01 - domein: pixelpeak.test
- Root-wachtwoord leeg, gebruiker krijgt sudo
- Gebruiker: kyell (eigen account, niet gedeeld)
- Software: alleen "SSH server" + "standard system utilities", geen desktop

### Netwerk (/etc/network/interfaces)

    auto ens18
    iface ens18 inet static
        address 10.20.27.131/16
        gateway 10.20.0.1
        dns-nameservers 10.20.0.1

### Controle

- `ip -br a`: ens18 10.20.27.131/16
- SSH vanaf beheer-pc naar 10.20.27.131: werkt (2026-12-03)

### Docker (2026-12-04)

- Installatie via officiële Docker-repo, zie `docs/uitleg/06-docker.md`.
- Docker Engine 29.10.1, Compose v5.8.1.
- Test: `docker run --rm hello-world` OK.

### Traefik (2026-12-08, Ewoud)

Uitleg per stap: `docs/uitleg/19-traefik.md`; routes en status: `docs/access/reverse-proxy.md`.

- Repo in `/opt/pixelpeak-enterprise-group4` (groep `pixelpeak`, uitleg 10 stap 7); `git pull` zonder `sudo`, compose met `sudo` vanuit `edge01/`.
- `edge01/compose.yml`: `traefik:v3.8.1`, poort alleen `10.20.27.131:80`, config read-only, geen Docker-socket, `read_only`, `cap_drop: ALL` + `NET_BIND_SERVICE`, 256 MB / 0,5 CPU, healthcheck `traefik healthcheck --ping`.
- Static config `edge01/traefik/traefik.yml` (entrypoint `web-lan`, file provider met `watch`, dashboard niet `insecure`, accesslog zonder headers).
- Dynamic config `edge01/traefik/dynamic/`: routes join, auth, jellyfin (geen accesslog), admin, map, dashboard; forward auth naar Authentik op media01.
- Starten: `cd /opt/pixelpeak-enterprise-group4/edge01 && sudo docker compose up -d`.
- Route wijzigen: `git pull` volstaat (live herladen). Wijziging in `traefik.yml`: `sudo docker compose up -d --force-recreate traefik`.

Controle (2026-12-08):

- `sudo docker compose ps`: `traefik` `(healthy)`; `ss -tlnp`: alleen `10.20.27.131:80`.
- `curl -sI -H "Host: join.pixelpeak.test" http://10.20.27.131/`: `200` + security headers; onbekende host `404`; `:8080` niet bereikbaar.
- auth `302`, jellyfin `302`; admin/map/traefik geweigerd door Authentik zolang er geen provider is (fail-closed).

### CoreDNS (2026-12-08, Ewoud)

Uitleg per stap: `docs/uitleg/20-dns.md`.

- `bind9-dnsutils` geïnstalleerd (`dig`, `nslookup`).
- `edge01/compose.yml`, dienst `coredns`: `coredns/coredns:1.15.0` (gebruiker 65532), poort alleen `10.20.27.131:53` UDP + TCP, map `edge01/dns` read-only gemount, `read_only`, `cap_drop: ALL` + `NET_BIND_SERVICE`, 128 MB / 0,25 CPU, eigen netwerk `dns`, geen healthcheck (image zonder tools).
- `edge01/dns/Corefile`: zone `pixelpeak.test` uit `db.pixelpeak.test` (met `log`), andere namen naar `10.20.0.1` (zonder `log`, `cache 300`); `acl` alleen `10.20.0.0/16` en `10.21.0.0/16`.
- Starten: `cd /opt/pixelpeak-enterprise-group4/edge01 && sudo docker compose up -d coredns`.
- Naam wijzigen: zonebestand aanpassen + serienummer verhogen, `git pull`; CoreDNS herlaadt zelf.
- De VM's zelf blijven `10.20.0.1` als DNS gebruiken.

### Firewall (2026-12-10, Ewoud)

Uitleg: `docs/uitleg/21-firewall.md`; stromen: `docs/network/zones-access-matrix.md`.

- `edge01/firewall/nftables.conf`: tabel `inet pixelpeak`, `policy drop`; SSH 22 en DNS 53 vanaf `10.20.0.0/16` en `10.21.0.0/16`, HTTP 80 voor iedereen; broadcast/multicast stil weg, rest gelogd (`pp-drop-in:`).
- Geladen met vangnet (`systemd-run --on-active=300 ... nft delete table inet pixelpeak`), getest, blijvend: kopie naar `/etc/nftables.conf` (origineel: `/etc/nftables.conf.debian-orig`), `systemctl enable nftables`.
- Wijzigen: `git pull`, `sudo install -m 644 -o root -g root /opt/pixelpeak-enterprise-group4/edge01/firewall/nftables.conf /etc/nftables.conf`, `sudo nft -f /etc/nftables.conf`. **Nooit** `systemctl stop/restart nftables` (= `flush ruleset`).
- Controle: SSH-OK, DNS vanaf de pc OK, join `200`, jellyfin `302`, admin `302` (login), `:8080` vanaf de pc dicht.

Controle (2026-12-08):

- `ss -tulpn`: `10.20.27.131:53` UDP en TCP (docker-proxy), naast `:80` en `:22`.
- `dig @10.20.27.131`: webnamen -> `10.20.27.131`, `mc` -> `10.20.27.133`, flag `aa`, onbestaande naam `NXDOMAIN`, TCP OK, `debian.org` doorgestuurd.
- Vanaf de beheer-pc (`Resolve-DnsName -Server 10.20.27.131 -DnsOnly`): OK, bron `10.21.2.100` in de log.
- Vanaf een niet-toegelaten bron (`dig -b 172.18.0.1`): `REFUSED`.

### Tailscale (2026-12-11, Ewoud)

Uitleg: `docs/uitleg/23-tailscale.md`.

- `install.sh` (officiële repo), `tailscale up --hostname=edge01 --accept-dns=false`, tag `tag:edge` (admin). Tailscale-IP `100.126.178.81`.
- Firewall: DNAT `tailscale0` 80 en 53 -> `10.20.27.131`; input `tailscale0` 22 en 53; UDP 41641.
- CoreDNS: view `tailnet` (`100.64.0.0/10`) met `db.pixelpeak.test.tailnet`; Split DNS in de admin naar `100.126.178.81`.
- Controle: split horizon OK (`join` -> `100.126.178.81` via TS, `10.20.27.131` via lab), `curl http://join.pixelpeak.test/` `200` via tailnet, 22 `True`, 8080 `False`.

## media01

Datum: 2026-12-04 - uitgevoerd door: Kyell. Details: `docs/uitleg/11-media01-vm.md`.

### Proxmox-VM

- VM-ID 101, naam media01
- 2 vCPU, 5,5 GB RAM (ballooning uit), 28 GB disk
- 1 netwerkkaart: VirtIO, bridge vmbr0

### Debian-installatie en netwerk

- Zoals edge01: Debian 13, hostname media01, domein pixelpeak.test, alleen SSH server + standard system utilities
- `address 10.20.27.132/16`, `gateway 10.20.0.1`, `nameserver 10.20.0.1` in `/etc/resolv.conf`

### Diensten

- Docker Engine + Compose via officiële repo (uitleg 06), repo met eigen deploy key (uitleg 10)
- `media01/compose.yml`: join-page, Jellyfin 10.11.11, Authentik 2026.8.3 + PostgreSQL 17, adminapp; `.env` alleen op de VM
- Docker rootless als `dockersvc` (uitleg 18), repo in `/opt/pixelpeak-enterprise-group4` (uitleg 10)
- Authentik-configuratie (in de webinterface, niet in Git):
  - groepen, testidentiteiten, registratie met uitnodiging, lifecycle (uitleg 12-14)
  - Jellyfin: OIDC-provider `pp-jellyfin-oidc`, binding `pp-media-users` (uitleg 08)
  - adminapp: proxy provider `pp-admin-forward` (forward auth), flow `pp-admin-authorization` met stage `pp-admin-totp-validation` (alleen TOTP, weigeren zonder TOTP), binding `pp-it-admins`, embedded outpost (uitleg 15)
  - wereldkaart: proxy provider `pp-map-forward` (forward auth, implicit consent, 8 uur), bindingen `pp-map-viewers` + `pp-it-admins`, embedded outpost (uitleg 15, stap 7)
  - Traefik-dashboard: proxy provider `pp-traefik-forward` (forward auth, flow `pp-admin-authorization`, 1 uur), binding `pp-it-admins`, embedded outpost (uitleg 15, stap 8)

### Controle

- `ip -br a`: ens18 10.20.27.132/16; SSH werkt (kyell, Ewoud, docent met sleutel)
- `sudo docker compose ps`: alle diensten up, Authentik healthy (2026-12-05); na rootless: `sudo machinectl shell dockersvc@ /bin/bash -lc 'cd /opt/pixelpeak-enterprise-group4/media01 && docker compose ps'`
- JEL-01/02 PASS (2026-12-08), IAM-01 en IAM-02 PASS (2026-12-09; IAM-02c na de firewall 2026-12-11)

### Firewall en Tailscale (2026-12-11, Ewoud)

- `media01/firewall/nftables.conf`: SSH vanaf labnet/school-VPN en `tailscale0`, 8081/8082/8096/9000 alleen vanaf `10.20.27.131`, UDP 41641. Geladen met vangnet, blijvend (`/etc/nftables.conf.debian-orig`, `install`, `enable`).
- Tailscale: `tailscale up --hostname=media01 --accept-dns=false --advertise-tags=tag:media`, IP `100.84.254.74`.
- Controle: 8082/8096 vanaf de pc `False`, IAM-02c time-out, vanaf edge01 8081 `200` en 9000 `302`, join/admin via Traefik `200`/`302`, TS 22 `True`, TS 8096 `False`.

## game01

Datum: 2026-12-07 - uitgevoerd door: Ewoud. Uitleg per stap: `docs/uitleg/16-game01-vm.md`.

### Proxmox-VM

- VM-ID 102, naam game01
- 2 vCPU, 3584 MB RAM (ballooning uit), 12 GB disk op `local-zfs` met Discard aan
- 1 netwerkkaart: VirtIO, bridge vmbr0 (geen extra bridge/VLAN)

### Debian-installatie

- ISO: Debian 13 netinst (13.7), na updates 13.8, tekstinstaller ("Install")
- Hostname: game01 - domein: pixelpeak.test
- Root-wachtwoord leeg, gebruiker krijgt sudo
- Installeraccount: `admintmp` (tijdelijk, installer weigert hoofdletters); daarna `Ewoud` aangemaakt en `admintmp` verwijderd
- Software: alleen "SSH server" + "standard system utilities"; desktop en GNOME uitgevinkt (standaard aangevinkt)

### Netwerk (/etc/network/interfaces)

    auto ens18
    iface ens18 inet static
        address 10.20.27.133/16
        gateway 10.20.0.1

DNS: `/etc/resolv.conf` met `nameserver 10.20.0.1`, pas ingesteld nadat de interface statisch was (zie incident in `docs/process-log.md`, 2026-12-07).

### Accounts

- `Ewoud` (uid 1001, sudo, SSH-sleutel)
- `kyell` (sudo, tijdelijk wachtwoord met `chage -d 0`; door Kyell gewijzigd en eigen sleutel geplaatst op 2026-12-08)
- `docent` (sudo, wachtwoord volgens afspraak docent, publieke sleutel docent) - 2026-12-08

### Controle

- `ip -br a`: ens18 10.20.27.133/16
- `/etc/resolv.conf` na reboot: `nameserver 10.20.0.1`; `ping debian.org` OK
- SSH vanaf beheer-pc als `Ewoud`: werkt (2026-12-07)

### Docker (2026-12-07)

- Installatie via officiële Docker-repo, zie `docs/uitleg/06-docker.md`.
- Docker Engine 29.10.1, Compose v5.8.1.
- Test: `docker run --rm hello-world` OK.

### Repo (2026-12-07)

- Deploy key `game01` (read-only), eerst clone in `~/pixelpeak-enterprise-group4`; op 2026-12-08 verhuisd naar de gedeelde map `/opt/pixelpeak-enterprise-group4` (sleutel `/etc/pixelpeak/deploy_key`, groep `pixelpeak`, uitleg 10 stap 7).
- `git push --dry-run` geweigerd: "marked as read only" (negatieve test OK).

### Firewall (2026-12-10, Ewoud)

Uitleg: `docs/uitleg/21-firewall.md`.

- `game01/firewall/nftables.conf`: tabel `inet pixelpeak`, `policy drop`; SSH 22 vanaf `10.20.0.0/16` en `10.21.0.0/16`, Minecraft 25565 voor iedereen, kaart 8080 alleen vanaf `10.20.27.131`; broadcast/multicast stil weg, rest gelogd (`pp-drop-in:`).
- Geladen met vangnet, getest, blijvend: kopie naar `/etc/nftables.conf` (origineel: `/etc/nftables.conf.debian-orig`), `systemctl enable nftables`.
- Controle: SSH-OK, 25565 `True`, 8080 en 25575 vanaf de pc `False`, 8080 vanaf edge01 doorgelaten (`Connection refused`). Herstarttest: tabel terug, `minecraft` `healthy`, 25565 `True`.

### Wereldkaart (2026-12-10, Ewoud)

Uitleg: `docs/uitleg/22-wereldkaart.md`.

- Config in Git: `game01/map/bluemap/` (BlueMap CLI v5.31, zone x/z -1024..1024, eigen webserver uit) en `game01/map/nginx/default.conf`.
- Diensten in `game01/compose.yml`: `map-render` (profiel `render`, wereld `:ro`, `cap_drop ALL` + `DAC_READ_SEARCH`, 1 GB/1 CPU) en `world-map` (nginx, `10.20.27.133:8080`, read-only, 64 MB).
- Renderen (als `dockersvc`, in `/opt/pixelpeak-enterprise-group4/game01`): `docker compose stop minecraft`, `docker compose --profile render run --rm map-render`, `docker compose start minecraft`.
- Controle: render ±5 min, uitvoer 172,4 MB, `world-map` `healthy`, `curl -sI http://10.20.27.133:8080/` vanaf edge01 `200`.

### Tailscale (2026-12-11, Ewoud)

- `tailscale up --hostname=game01 --accept-dns=false`, tag `tag:game`, IP `100.83.233.91`.
- Firewall: DNAT `tailscale0:25565` -> `10.20.27.133`; input `tailscale0` 22; UDP 41641. Minecraft blijft alleen op het labadres gepubliceerd.
- Controle: TS 25565 en 22 `True`, TS 8080 `False`, lab 25565 `True`, `tailscale ping` direct.

## Alle VM's

- 2026-12-11 (Kyell): SSH alleen met sleutels: `/etc/ssh/sshd_config.d/10-pixelpeak-hardening.conf` met `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, `PermitRootLogin no` (uitleg 05 stap 8). Controle: wachtwoordpoging geeft `Permission denied (publickey)`.
- 2026-12-11 (Kyell, toestemming docent): `qemu-guest-agent` + ballooning met minimum (edge01 1 GiB, media01 3 GiB, game01 3 GiB; game01 eerst 2 GiB, dezelfde dag verhoogd), Shutdown + Start (`resource-budget.md`).
