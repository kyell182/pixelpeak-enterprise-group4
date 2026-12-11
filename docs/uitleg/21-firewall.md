# 21 - Firewall op de drie VM's (nftables)

> **In het kort:** elke VM krijgt een host-firewall met nftables: alles dicht (`policy drop`), behalve wat nodig is. Backends op media01 en game01 zijn alleen bereikbaar vanaf Traefik op edge01. We tonen één eigen tabel `inet pixelpeak`, een vangnet tegen buitensluiten, hoe je de regels blijvend maakt en hoe je positief én negatief test.
>
> | | |
> |---|---|
> | **Voorkennis** | [05](05-ssh-sleutels.md), [18](18-rootless-docker.md), [19](19-traefik.md), [20](20-dns.md) |
> | **Kernbegrippen** | nftables, tabel/keten/regel, hook `input`, `policy drop`, `ct state established`, set, vangnet (rollback), default deny |
> | **Tests** | SEC-01, PRX-02, PRX-03, WEB-02, MGT-01, IAM-02c, MAP-03 |

## Wat

Een firewall **op elke VM zelf** (host-firewall) die bepaalt welk verkeer binnen mag (opdracht 6.1 en 6.3). Alle toegelaten stromen staan in de [zones- en toegangsmatrix](../network/zones-access-matrix.md).

| VM | Binnen mag | Van wie |
| --- | --- | --- |
| edge01 | SSH 22 | labnet + school-VPN |
| | HTTP 80 (Traefik) | iedereen die het labadres bereikt |
| | DNS 53 UDP/TCP (CoreDNS) | labnet + school-VPN |
| media01 | SSH 22 | labnet + school-VPN |
| | 8081, 8082, 8096, 9000 | **alleen edge01** (`10.20.27.131`) |
| game01 | SSH 22 | labnet + school-VPN |
| | Minecraft 25565 | iedereen die het labadres bereikt (de whitelist beslist) |
| | kaart 8080 | **alleen edge01** |
| alle | ping (ICMP), antwoorden op eigen verkeer, `lo` | - |
| alle | al de rest | **niemand** (`policy drop`, beperkt gelogd) |

Uitgaand verkeer (updates, GitHub, Mojang, Traefik naar de backends) is niet beperkt.

### Schema

```mermaid
flowchart LR
    C["Client<br/>(lab / school-VPN 10.21.2.100)"]
    E["edge01 .131<br/>22 / 80 / 53"]
    M["media01 .132<br/>8081 8082 8096 9000"]
    G["game01 .133<br/>25565 / 8080"]
    C -- "80, 53, 22" --> E
    C -- "25565, 22" --> G
    C -. "8082, 8096, 8080 ...<br/>DROP" .-x M
    C -. "8080: DROP" .-x G
    E -- "8081/8082/8096/9000" --> M
    E -- "8080" --> G
```

## Hoe

### 0. Bouw van een regelbestand

Eén bestand per VM: [`edge01/firewall/nftables.conf`](../../edge01/firewall/nftables.conf), [`media01/firewall/nftables.conf`](../../media01/firewall/nftables.conf), [`game01/firewall/nftables.conf`](../../game01/firewall/nftables.conf). Voorbeeld game01:

```text
table inet pixelpeak
delete table inet pixelpeak

table inet pixelpeak {
    set beheer_v4 {
        type ipv4_addr
        flags interval
        elements = { 10.20.0.0/16, 10.21.0.0/16 }
    }
    chain input {
        type filter hook input priority filter; policy drop;
        ct state established,related accept
        ct state invalid drop
        iif "lo" accept
        meta l4proto icmp accept
        meta l4proto ipv6-icmp accept
        ip saddr @beheer_v4 tcp dport 22 accept
        tcp dport 25565 accept
        ip saddr 10.20.27.131 tcp dport 8080 accept
        meta pkttype { broadcast, multicast } drop
        limit rate 10/minute burst 5 packets log prefix "pp-drop-in: " level info
    }
    chain forward {
        type filter hook forward priority filter; policy drop;
    }
}
```

| Onderdeel | Betekenis |
| --- | --- |
| `table inet pixelpeak` | onze eigen tabel; `inet` = IPv4 én IPv6 samen |
| `table ...` + `delete table ...` bovenaan | eerst (leeg) aanmaken en meteen verwijderen, dan opnieuw definiëren: het bestand vervangt de tabel altijd volledig, ook als ze al bestond. Alles gebeurt in één keer (atomair) |
| geen `flush ruleset` | dat wist **alle** regels op de VM, ook die van Tailscale (fase 5) |
| `set beheer_v4 { ... flags interval }` | een lijst met netwerken waar SSH vandaan mag; `interval` laat reeksen (`/16`) toe |
| `hook input` | geldt voor verkeer **naar** deze VM |
| `policy drop` | wat geen enkele regel toelaat, wordt weggegooid (default deny) |
| `ct state established,related accept` | antwoorden op verbindingen die de VM zelf begon (bv. `apt update`, Traefik naar media01) mogen terug |
| `ct state invalid drop` | pakketten die bij geen geldige verbinding horen |
| `iif "lo" accept` | verkeer van de VM naar zichzelf |
| `meta l4proto icmp` / `ipv6-icmp` | ping en foutmeldingen; IPv6 heeft ICMPv6 nodig om buren te vinden |
| `ip saddr @beheer_v4 tcp dport 22 accept` | SSH alleen vanaf labnet en school-VPN |
| `ip saddr 10.20.27.131 tcp dport 8080 accept` | de kaart alleen vanaf edge01 (Traefik) |
| `meta pkttype { broadcast, multicast } drop` | rondzendpakketten (bv. UDP 10001 van de labgateway) stil weggooien, anders vullen ze de log |
| `limit rate 10/minute ... log prefix "pp-drop-in: "` | wat overblijft wordt gelogd in de kernellog, max. 10 per minuut |
| `chain forward ... policy drop` | de VM routeert niets door |

**Waarom dit werkt met Docker:** Docker draait rootless (uitleg 18). Een gepubliceerde poort wordt dan geopend door een gewoon proces op de host (`slirp4netns`, zie `ss -tulpn`), niet via Docker-NAT. Het verkeer loopt dus gewoon door de `input`-keten. Met Docker als root zou dat niet zo zijn (zie Waarom).

### 1. Voorcontrole

```bash
echo $SSH_CLIENT
sudo nft list ruleset
systemctl is-enabled nftables
cat /etc/nftables.conf
sudo ss -tulpn
```

| Onderdeel | Betekenis |
| --- | --- |
| `echo $SSH_CLIENT` | vanaf welk adres je nu verbonden bent (bij ons `10.21.2.100`); dat adres moet SSH blijven toelaten |
| `nft list ruleset` | welke regels nu actief zijn (bij ons: geen) |
| `systemctl is-enabled nftables` | laadt de dienst al regels bij het opstarten? (bij ons: `disabled`) |
| `cat /etc/nftables.conf` | Debian-standaard begint met `flush ruleset`: wordt vervangen |
| `ss -tulpn` | welke poorten luisteren, en op welk adres |

### 2. Laden met een vangnet

Eerst de **Proxmox-console** van de VM openen (daar kom je altijd binnen). Dan via SSH:

```bash
git -C /opt/pixelpeak-enterprise-group4 pull
F=/opt/pixelpeak-enterprise-group4/game01/firewall/nftables.conf
sudo nft -c -f $F && echo SYNTAX-OK
sudo systemd-run --on-active=300 --unit=pp-fw-rollback nft delete table inet pixelpeak
sudo nft -f $F && echo GELADEN
sudo nft list table inet pixelpeak
```

| Onderdeel | Betekenis |
| --- | --- |
| `nft -c -f $F` | `-c` = check: fouten zoeken zonder te laden |
| `systemd-run --on-active=300 --unit=pp-fw-rollback nft delete table inet pixelpeak` | **vangnet**: systemd verwijdert de tabel over 5 minuten. Sluit je jezelf buiten, dan wacht je 5 minuten |
| `nft -f $F` | regels laden (in één keer) |
| `nft list table inet pixelpeak` | de actieve regels tonen |

Testen (stap 4) **binnen** de 5 minuten, met een **nieuwe** SSH-sessie. Lukt alles:

```bash
sudo systemctl stop pp-fw-rollback.timer
sudo nft list tables
```

| Onderdeel | Betekenis |
| --- | --- |
| `systemctl stop pp-fw-rollback.timer` | het vangnet afzetten |
| `nft list tables` | `table inet pixelpeak` moet er nog staan |

### 3. Blijvend maken

```bash
sudo cp /etc/nftables.conf /etc/nftables.conf.debian-orig
sudo install -m 644 -o root -g root $F /etc/nftables.conf
sudo nft -c -f /etc/nftables.conf && echo SYNTAX-OK
sudo systemctl enable nftables
```

| Onderdeel | Betekenis |
| --- | --- |
| `cp ... .debian-orig` | het originele Debian-bestand bewaren |
| `install -m 644 -o root -g root` | kopie met eigenaar root; alleen root kan ze wijzigen |
| `systemctl enable nftables` | bij elke opstart `/etc/nftables.conf` laden. Start de dienst nu **niet** (de regels zijn al actief) |

Een **kopie** en geen verwijzing naar `/opt`: anders zou een `git pull` de firewall stilletjes veranderen bij de volgende herstart. Een wijziging pas je bewust toe: pull, dezelfde `install`-regel, `sudo nft -f /etc/nftables.conf`.

### 4. Testen

**Vanaf de beheer-pc (school-VPN, `10.21.2.100`):**

```powershell
ssh game01 "echo SSH-OK"
Test-NetConnection 10.20.27.133 -Port 25565 | Select-Object TcpTestSucceeded
Test-NetConnection 10.20.27.133 -Port 8080 | Select-Object TcpTestSucceeded
Test-NetConnection 10.20.27.133 -Port 25575 | Select-Object TcpTestSucceeded
Resolve-DnsName join.pixelpeak.test -DnsOnly
curl.exe -sI http://join.pixelpeak.test/ | Select-String "HTTP/"
Test-NetConnection 10.20.27.131 -Port 8080 | Select-Object TcpTestSucceeded
```

| Onderdeel | Betekenis |
| --- | --- |
| `Test-NetConnection <ip> -Port <p>` | probeert een TCP-verbinding; `True` = gelukt, `False` = geweigerd of time-out |
| `Select-Object TcpTestSucceeded` | alleen het resultaat tonen |

**Vanaf edge01 (mag wel naar 8080 van game01):**

```bash
timeout 3 bash -c '</dev/tcp/10.20.27.133/8080'; echo "exit $?"
```

| Onderdeel | Betekenis |
| --- | --- |
| `bash -c '</dev/tcp/IP/poort'` | TCP-verbinding openen met bash zelf (niets installeren) |
| `timeout 3` | na 3 seconden opgeven |
| `Connection refused`, `exit 1` | de firewall laat door, maar er luistert (nog) niets. Een time-out zou `exit 124` geven |

**De log van wat geweigerd werd (op de VM):**

```bash
sudo journalctl -k --since "10 min ago" | grep pp-drop-in | tail -5
```

| Onderdeel | Betekenis |
| --- | --- |
| `journalctl -k` | de kernellog (daar schrijft nftables naartoe) |
| `grep pp-drop-in` | alleen onze logregels |
| in de regel | `SRC` = bron, `DPT` = doelpoort, `SYN` = begin van een TCP-verbinding |

### 5. Herstarttest

```bash
sudo reboot
# na het inloggen:
sudo nft list tables
sudo machinectl shell dockersvc@ /bin/bash -lc 'docker ps --format "{{.Names}} {{.Status}}"'
```

Verwacht: `table inet pixelpeak` staat er weer, containers draaien (`healthy`), en de tests van stap 4 slagen opnieuw.

## Waarom

- **Host-firewall op elke VM** (ADR-B1-01): de VM's staan in hetzelfde labnet `10.20.0.0/16`, er is geen router of VLAN tussen. Een poort die alleen op het labadres gebonden is, is nog steeds bereikbaar voor iedereen in het lab. Alleen een firewall op de VM zelf beperkt wie binnenkomt.
- **nftables** i.p.v. `ufw`: nftables is de standaard in Debian 13, één leesbaar bestand per VM, en we beheren alleen onze eigen tabel. `ufw` beheert de hele ruleset en botst met Docker en Tailscale.
- **Backends alleen vanaf edge01** (opdracht 6.5): elke aanvraag moet door Traefik, waar de security headers, de logging en de forward auth zitten. Zonder deze regel kon een client rechtstreeks naar de adminapp op `:8082` met een valse `X-Authentik-Username`-header (IAM-02c, Kyell).
- **Default deny** (`policy drop`): een nieuwe dienst of een vergeten poort is standaard dicht. Openzetten is een bewuste wijziging in Git.
- **SSH vanaf labnet én school-VPN**: de beheer-pc's komen via de school-VPN binnen als `10.21.2.100` (NAT, gedeeld door alle VPN-gebruikers). Alleen `10.20.0.0/16` toelaten zou ons buitensluiten. Omdat het adres gedeeld wordt, is het geen identiteit: de SSH-sleutels bepalen wie binnenkomt.
- **Minecraft en Traefik voor iedereen**: dat zijn de publieke ingangen. Wie verder mag, beslissen de whitelist (Minecraft) en Authentik (web).
- **DNS alleen voor eigen netwerken**: dubbel met de `acl` in CoreDNS (uitleg 20). Valt een van beide weg, dan is er nog geen open resolver.
- **Rootless Docker maakt het eenvoudiger**: met Docker als root gaat verkeer naar een gepubliceerde poort via NAT in de `prerouting`-keten en daarna via `forward`, **niet** via `input`. Dan was een extra keten vóór Docker nodig (ADR-B1-02 in het plan). Met rootless opent `slirp4netns` de poort op de host: de gewone `input`-keten volstaat. ADR-B1-02 vervalt daarmee.
- **Vangnet**: een fout in de SSH-regel sluit iedereen buiten, ook op afstand. Met de timer is dat hooguit 5 minuten.
- **Beperkt loggen**: genoeg om bij een incident te zien wat geweigerd werd, maar geen volle schijf bij een scan.

## Controle

| Test | VM | Verwacht | Resultaat (2026-12-10) |
| --- | --- | --- | --- |
| voorcontrole | game01, edge01 | geen regels, `nftables` disabled, poorten alleen op het labadres | OK; poorten via `slirp4netns` (rootless) |
| SSH vanaf de beheer-pc | game01, edge01 | `SSH-OK` | OK |
| Minecraft 25565 vanaf de pc | game01 | `True` | OK |
| kaart 8080 vanaf de pc | game01 | `False` (time-out) | OK; log: `SRC=10.21.2.100 ... DPT=8080 ... SYN` |
| RCON 25575 vanaf de pc | game01 | `False` | OK |
| kaart 8080 vanaf edge01 | game01 | doorgelaten (`Connection refused`, `exit 1`: er luistert nog niets) | OK |
| DNS vanaf de pc | edge01 | `join.pixelpeak.test` -> `10.20.27.131` | OK |
| join via Traefik | edge01 | `200` | OK |
| jellyfin via Traefik | edge01 | `302` (edge01 bereikt media01) | OK |
| admin via Traefik | edge01 | `302` naar de login (forward auth bereikt Authentik) | OK |
| 8080 op edge01 vanaf de pc | edge01 | `False` | OK |
| blijvend na herstart | game01 | tabel er weer, `minecraft` `healthy`, 25565 `True` | OK |
| blijvend na herstart | edge01 | tabel er weer, Traefik + CoreDNS draaien | OK 2026-12-11 (twee keer: herstart door Kyell en na `apt full-upgrade`, kernel `6.12.121`): `nftables` `active`, 2 DNAT-regels, `traefik` `healthy`, `coredns` `Up`, join `200`, auth `302` |
| voorcontrole + laden (2026-12-11, Ewoud) | media01 | geen regels, `nftables` disabled; poorten via `slirp4netns` | OK; geladen met vangnet, blijvend (`.debian-orig`, `install`, `enable`) |
| backends rechtstreeks vanaf de pc (PRX-02) | media01 | 8082 en 8096 `False` | OK 2026-12-11 |
| IAM-02c: `:8082` met valse `X-Authentik-Username` | media01 | geen antwoord | OK 2026-12-11 (`curl` exit 28, time-out) |
| backends vanaf edge01 | media01 | 8081 `200`, 9000 `302` | OK 2026-12-11 |
| join / admin via Traefik na firewall media01 | edge01 -> media01 | `200` / `302` naar Authentik | OK 2026-12-11 |
| Tailscale (`tailscale0`, DNAT, 41641/udp) | alle | zie uitleg 23 | OK 2026-12-11 |

## Valkuilen

- **`systemctl stop` of `systemctl restart nftables`**: de Debian-dienst voert bij het stoppen `flush ruleset` uit en wist dan **alle** regels (ook die van Tailscale). Wijzigingen laden met `sudo nft -f /etc/nftables.conf`, nooit met stop/restart.
- **De Debian-standaard `/etc/nftables.conf` laten staan**: die begint met `flush ruleset`. Altijd vervangen door ons bestand.
- **Testen in de bestaande SSH-sessie**: die blijft werken door `ct state established`, ook als de SSH-regel fout is. Altijd met een **nieuwe** sessie testen.
- **Vangnet vergeten af te zetten**: na 5 minuten verdwijnt de tabel en is de VM weer open. Controle: `sudo nft list tables`.
- **Log vol rondzendpakketten**: de labgateway stuurt om de paar seconden een broadcast (UDP 10001). Zonder de regel `meta pkttype { broadcast, multicast } drop` gebruikten die het hele logbudget en zag je de echte pogingen niet (2026-12-10).
- **UDP 137 in de log** na een `Test-NetConnection`: Windows vraagt de naam van de VM op via NetBIOS. Onschuldig, terecht geweigerd.
- **Firewall met Docker als root**: dan gaan gepubliceerde poorten langs de `input`-keten heen (NAT). Deze regels beschermen dan **niet**. Bij ons draait Docker rootless; controle: `ss -tulpn` toont `slirp4netns` bij de poorten.
- **Rechtstreeks naar Authentik of Jellyfin op het IP** (`10.20.27.132:9000`) werkt na de firewall niet meer, ook niet voor beheer. Via `auth.pixelpeak.test` en `jellyfin.pixelpeak.test`.
- **Een nieuwe dienst werkt niet**: eerst `journalctl -k | grep pp-drop-in` bekijken. Staat de poort erin, dan moet er een regel bij (in Git, dan pull + `install` + `nft -f`).
