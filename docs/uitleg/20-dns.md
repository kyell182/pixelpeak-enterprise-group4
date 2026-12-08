# 20 - Interne DNS op edge01 (CoreDNS)

> **In het kort:** onze eigen DNS-server (CoreDNS) voor `pixelpeak.test` op edge01. We tonen het zonebestand, het doorsturen (forward) naar de lab-DNS, de toegangsbeperking (acl) en waarom onze VM's zelf de lab-DNS blijven gebruiken.
>
> | | |
> |---|---|
> | **Voorkennis** | [19](19-traefik.md), [18](18-rootless-docker.md) |
> | **Kernbegrippen** | DNS-zone, A-record, autoritatief antwoord (`aa`), forward, acl/REFUSED, Split DNS, `.test` (RFC 6761) |
> | **Tests** | DNS-01 |

> **Docker op edge01 is rootless** sinds 2026-12-08 (uitleg [18](18-rootless-docker.md)). Waar hieronder `sudo docker compose ...` staat (zo werd het toen uitgevoerd), gebruik je nu: `sudo machinectl shell dockersvc@`, dan `cd /opt/pixelpeak-enterprise-group4/edge01 && docker compose ...` zonder sudo.

## Wat

Een eigen DNS-server voor het domein **`pixelpeak.test`** op edge01 (opdracht 6.4). Een client vraagt "welk IP-adres heeft `jellyfin.pixelpeak.test`?" en krijgt `10.20.27.131` (Traefik). Zonder deze DNS kent geen enkele computer die namen: `.test` is gereserveerd voor tests (RFC 6761) en bestaat niet op internet.

- Container `coredns` op edge01, poort `10.20.27.131:53` (UDP en TCP).
- CoreDNS beantwoordt `pixelpeak.test` zelf (uit een zonebestand) en stuurt alle andere namen door naar de lab-DNS `10.20.0.1`.
- Alleen clients uit het labnet en de school-VPN krijgen antwoord. Tailscale-clients en Split DNS volgen in fase 5.

### Schema

```mermaid
flowchart LR
    C["Client<br/>(lab of school-VPN)"] -- "UDP/TCP 53<br/>jellyfin.pixelpeak.test?" --> D["CoreDNS<br/>edge01 10.20.27.131:53"]
    D --> A{"acl:<br/>bron toegelaten?"}
    A -- "nee" --> R["REFUSED"]
    A -- "ja, pixelpeak.test" --> Z[("zonebestand<br/>db.pixelpeak.test")]
    A -- "ja, andere naam" --> F["forward naar<br/>lab-DNS 10.20.0.1"]
    Z -- "10.20.27.131 (aa)" --> C
```

### Welke namen

| Naam | Adres | Waarom dat adres |
| --- | --- | --- |
| `join`, `auth`, `jellyfin`, `admin`, `map`, `traefik` `.pixelpeak.test` | `10.20.27.131` | webdiensten: altijd via Traefik op edge01 |
| `mc.pixelpeak.test` | `10.20.27.133` | Minecraft is geen HTTP: rechtstreeks naar game01 |
| `ns1.pixelpeak.test` | `10.20.27.131` | de nameserver van de zone zelf (NS-record) |

## Hoe

Alle commando's op edge01, in `/opt/pixelpeak-enterprise-group4/edge01`.

### 0. Voorcontrole

```bash
sudo ss -tulpn
systemctl is-active systemd-resolved
V=$(curl -s "https://hub.docker.com/v2/repositories/coredns/coredns/tags?page_size=100&ordering=last_updated" | grep -o '"name":"[0-9]*\.[0-9]*\.[0-9]*"' | grep -o '[0-9][0-9.]*[0-9]' | sort -uV | tail -1); echo "nieuwste: $V"
sudo docker pull -q coredns/coredns:$V
sudo docker image inspect --format 'user={{.Config.User}} entrypoint={{.Config.Entrypoint}}' coredns/coredns:$V
```

| Onderdeel | Betekenis |
| --- | --- |
| `ss -tulpn` | luistert er al iets op poort 53? Dan kan CoreDNS die niet gebruiken |
| `systemctl is-active systemd-resolved` | die dienst bezet op sommige systemen poort 53; op Debian 13 `inactive` |
| `V=$(curl ... \| tail -1)` | nieuwste vaste versie op Docker Hub, bewaard in `$V` |
| `image inspect --format 'user=...'` | onder welke gebruiker CoreDNS in de container draait |

Resultaat (2026-12-08): poort 53 vrij, `systemd-resolved` inactive, **`coredns/coredns:1.15.0`**, gebruiker `65532` (geen root), image zonder shell (alleen `/coredns`).

### 1. Corefile

Zie [`edge01/dns/Corefile`](../../edge01/dns/Corefile). Twee *server blocks*; CoreDNS kiest het blok met het langste passende domein.

```text
pixelpeak.test:53 {
    acl {
        allow net 10.20.0.0/16 10.21.0.0/16
        block
    }
    file /etc/coredns/db.pixelpeak.test
    log
    errors
    reload
}

. {
    acl { ... zelfde ... }
    forward . 10.20.0.1
    cache 300
    errors
}
```

| Onderdeel | Betekenis |
| --- | --- |
| `pixelpeak.test:53 { }` | dit blok geldt voor `pixelpeak.test` en alles eronder, op poort 53 |
| `. { }` | `.` = de root: alle andere namen (`debian.org`, `google.com`, ...) |
| `acl` + `allow net ...` + `block` | alleen labnet (`10.20.0.0/16`) en school-VPN (`10.21.0.0/16`, NAT-adres `10.21.2.100`) krijgen antwoord; de rest krijgt `REFUSED` |
| `file /etc/coredns/db.pixelpeak.test` | beantwoord vragen uit dit zonebestand; CoreDNS is dan *authoritative* (flag `aa`) |
| `log` | één regel per vraag: bron, naam, protocol, antwoordcode. **Alleen** in het `pixelpeak.test`-blok |
| `errors` | fouten in de log |
| `reload` | leest de Corefile opnieuw als ze verandert (controle elke ±30 s) |
| `forward . 10.20.0.1` | alle andere namen doorsturen naar de lab-DNS |
| `cache 300` | antwoorden van `10.20.0.1` max. 300 s bewaren: minder vragen naar buiten |

### 2. Zonebestand

Zie [`edge01/dns/db.pixelpeak.test`](../../edge01/dns/db.pixelpeak.test).

```text
$ORIGIN pixelpeak.test.
$TTL 300
@        IN SOA ns1.pixelpeak.test. it.pixelpeak.test. ( 2026120801 3600 600 86400 300 )
@        IN NS  ns1.pixelpeak.test.
ns1      IN A   10.20.27.131
jellyfin IN A   10.20.27.131
mc       IN A   10.20.27.133
...
```

| Onderdeel | Betekenis |
| --- | --- |
| `$ORIGIN pixelpeak.test.` | namen zonder punt op het einde worden aangevuld: `jellyfin` = `jellyfin.pixelpeak.test.` |
| `$TTL 300` | clients mogen een antwoord 5 minuten bewaren; kort, zodat een wijziging snel doorkomt |
| `@` | de zone zelf (`pixelpeak.test.`) |
| `SOA` | *Start of Authority*: wie is de baas over de zone. `it.pixelpeak.test.` = contactadres (`it@pixelpeak.test`, het eerste punt is de `@`) |
| `2026120801` | **serienummer** (`JJJJMMDDnn`). CoreDNS herlaadt de zone alleen als dit nummer stijgt |
| `3600 600 86400` | refresh, retry, expire: voor secundaire DNS-servers (hebben we niet), verplicht in een SOA |
| laatste `300` | hoe lang een client "bestaat niet" (`NXDOMAIN`) mag onthouden |
| `NS` | de nameserver van de zone |
| `A` | naam -> IPv4-adres |

### 3. Compose

Zie [`edge01/compose.yml`](../../edge01/compose.yml), dienst `coredns`.

| Instelling | Waarde | Waarom |
| --- | --- | --- |
| `image` | `coredns/coredns:1.15.0` | vaste versie-tag |
| `command` | `-conf /etc/coredns/Corefile` | waar de config staat |
| `ports` | `10.20.27.131:53:53/udp` en `/tcp` | alleen op het labadres. UDP voor gewone vragen, TCP voor grote antwoorden (en clients die TCP vragen) |
| `volumes` | `./dns:/etc/coredns:ro` | **de map**, niet de losse bestanden (zie Valkuilen) |
| `read_only`, `no-new-privileges`, `cap_drop: ALL` + `NET_BIND_SERVICE` | - | zelfde rechten als in het officiële Kubernetes-manifest van CoreDNS: alleen poort 53 mogen openen |
| `mem_limit` / `cpus` | `128m` / `0.25` | CoreDNS is klein; edge01 heeft maar 1,5 GB RAM |
| geen `healthcheck` | - | het image bevat alleen `/coredns`: geen shell, geen `dig`. Controle van buitenaf (stap 5) |
| `networks: dns` | eigen netwerk | CoreDNS hoeft niet bij Traefik te kunnen |

### 4. Starten

```bash
sudo apt install -y bind9-dnsutils
git -C /opt/pixelpeak-enterprise-group4 pull
sudo docker compose config --quiet && echo CONFIG-OK
sudo docker compose up -d coredns
sudo docker compose ps
sudo docker compose logs coredns
sudo ss -tulpn | grep ':53 '
```

| Onderdeel | Betekenis |
| --- | --- |
| `apt install bind9-dnsutils` | installeert `dig` en `nslookup` (niet standaard op Debian) |
| `up -d coredns` | alleen CoreDNS starten; Traefik blijft draaien |
| `logs coredns` | verwacht: `CoreDNS-1.15.0`, de blokken `.:53` en `pixelpeak.test.:53`, geen `Error` |
| `ss -tulpn \| grep ':53 '` | `udp` en `tcp` op `10.20.27.131:53`, niet op `0.0.0.0` |

`maxprocs: Updating GOMAXPROCS=1` in de log is normaal: CoreDNS past zich aan de CPU-limiet aan.

### 5. Testen op edge01

```bash
dig @10.20.27.131 jellyfin.pixelpeak.test +short
dig @10.20.27.131 mc.pixelpeak.test +short
dig @10.20.27.131 join.pixelpeak.test | grep -E 'status|flags'
dig @10.20.27.131 bestaatniet.pixelpeak.test | grep status
dig @10.20.27.131 +tcp auth.pixelpeak.test +short
dig @10.20.27.131 debian.org +short | head -2
sudo docker compose logs --tail 6 coredns
```

| Onderdeel | Betekenis |
| --- | --- |
| `dig @10.20.27.131` | vraag rechtstreeks aan CoreDNS (niet aan de DNS van edge01 zelf, `10.20.0.1`) |
| `+short` | alleen het antwoord |
| `grep -E 'status\|flags'` | antwoordcode en flags; `aa` = *authoritative answer* |
| `bestaatniet...` | onbestaande naam -> `NXDOMAIN` |
| `+tcp` | dezelfde vraag via TCP |
| `debian.org` | test van `forward` naar `10.20.0.1` |

### 6. Negatieve test: geen open resolver

```bash
GW=$(sudo docker network inspect proxy -f '{{(index .IPAM.Config 0).Gateway}}'); echo "bron: $GW"
dig -b $GW @10.20.27.131 join.pixelpeak.test | grep status
dig -b $GW @10.20.27.131 debian.org | grep status
sudo docker compose logs --tail 2 coredns
```

| Onderdeel | Betekenis |
| --- | --- |
| `docker network inspect proxy -f '...Gateway'` | het adres van edge01 op het Docker-netwerk `proxy`: een `172.x`-adres, buiten de toegelaten reeksen |
| `dig -b $GW` | stuur de vraag **vanaf** dat adres: zo doen we ons voor als een niet-toegelaten client |
| verwacht | twee keer `REFUSED`: ook geen doorsturen naar internet voor vreemde bronnen |

In de log staat bron `172.19.0.1` i.p.v. `172.18.0.1`: Docker vertaalt (NAT) het bronadres naar het adres van het netwerk `dns` waar CoreDNS in zit. Allebei buiten de acl, dus `REFUSED`.

### 7. Testen vanaf de beheer-pc (Windows)

```powershell
Resolve-DnsName jellyfin.pixelpeak.test -Server 10.20.27.131 -DnsOnly
Resolve-DnsName mc.pixelpeak.test -Server 10.20.27.131 -DnsOnly
Resolve-DnsName map.pixelpeak.test -Server 10.20.27.131 -DnsOnly -TcpOnly
```

| Onderdeel | Betekenis |
| --- | --- |
| `Resolve-DnsName` | PowerShell-versie van `nslookup` |
| `-Server 10.20.27.131` | vraag rechtstreeks aan CoreDNS |
| `-DnsOnly` | het hosts-bestand overslaan: echt de DNS testen |
| `-TcpOnly` | via TCP |

### 8. De browser de namen laten vinden (NRPT-regel op Windows)

Om in de browser `http://join.pixelpeak.test` te kunnen openen, moet Windows weten dat `.pixelpeak.test` naar edge01 moet, zonder de DNS voor al de rest te veranderen. Dat kan met een regel in de **NRPT** (*Name Resolution Policy Table*): split DNS op de pc zelf. PowerShell **als administrator**:

```powershell
Add-DnsClientNrptRule -Namespace ".pixelpeak.test" -NameServers "10.20.27.131" -Comment "PixelPeak CoreDNS edge01"
Get-DnsClientNrptRule | Where-Object Namespace -eq ".pixelpeak.test"
ipconfig /flushdns
Resolve-DnsName jellyfin.pixelpeak.test
```

| Onderdeel | Betekenis |
| --- | --- |
| `Add-DnsClientNrptRule -Namespace ".pixelpeak.test"` | regel voor alle namen die eindigen op `.pixelpeak.test` |
| `-NameServers "10.20.27.131"` | die vragen gaan naar CoreDNS; al de rest blijft bij de gewone DNS |
| `Get-DnsClientNrptRule` | controle: de regel staat erin |
| `ipconfig /flushdns` | oude (mislukte) antwoorden uit de cache van Windows wissen |
| `Resolve-DnsName ...` (zonder `-Server`) | Windows moet nu zelf via de regel bij CoreDNS uitkomen |

Weghalen (verplicht vóór de Tailscale-tests van fase 5, want Tailscale maakt zelf NRPT-regels voor Split DNS):

```powershell
Get-DnsClientNrptRule | Where-Object Namespace -eq ".pixelpeak.test" | Remove-DnsClientNrptRule -Force
```

### 9. Een naam toevoegen of wijzigen

1. Regel toevoegen in `edge01/dns/db.pixelpeak.test` **en het serienummer verhogen** (bv. `2026120801` -> `2026120802`).
2. Committen, pushen; op edge01 `git -C /opt/pixelpeak-enterprise-group4 pull`.
3. CoreDNS herlaadt de zone zelf (plugin `file`, controle elke minuut). Geen herstart nodig.
4. Controle: `dig @10.20.27.131 pixelpeak.test SOA +short` toont het nieuwe serienummer; daarna de nieuwe naam opvragen.

## Waarom

- **Eigen DNS i.p.v. hosts-bestanden** (ADR-B1-05): één plaats voor alle namen; elke client (lab, school-VPN, later tailnet) krijgt hetzelfde antwoord. Een hosts-bestand moet op elke pc apart en wordt snel vergeten of verouderd.
- **CoreDNS**: klein (één programma, limiet 128 MB), config in één leesbaar bestand, en de plugin `view` laat in fase 5 toe om tailnet-clients andere adressen (Tailscale-IP's) te geven dan lab-clients, met één server.
- **Zonebestand (`file`) i.p.v. de plugin `hosts`**: een echte zone met SOA en NS. CoreDNS antwoordt *authoritative* (`aa`) en geeft correct `NXDOMAIN` voor onbestaande namen in de zone. Zo werkt DNS ook bij echte bedrijven.
- **`acl` (geen open resolver)**: een DNS-server die iedereen antwoordt en doorstuurt, kan misbruikt worden (bv. voor DNS-amplificatie: een kleine vraag met een vervalst bronadres levert een groot antwoord naar het slachtoffer). Alleen de eigen netwerken krijgen antwoord.
- **`log` alleen voor `pixelpeak.test`**: zo zien we wie welke interne dienst opzoekt (nuttig bij een incident). Voor internetnamen loggen we niet: dat zou de surfgeschiedenis van elke client bewaren (privacy, sectie 10).
- **Doorsturen naar `10.20.0.1`**: een client met alleen edge01 als DNS kan zo ook gewoon op internet.
- **VM's blijven `10.20.0.1` gebruiken** (plan, fase 3): valt edge01 uit, dan blijven updates en Docker-pulls op media01 en game01 werken. Jellyfin vindt `auth.pixelpeak.test` voor OIDC via `extra_hosts` in `media01/compose.yml` (Kyell, uitleg 08).
- **Geen `healthcheck`**: het image heeft geen tools om zichzelf te testen. Een healthcheck toevoegen zou een ander image vragen (meer software = meer aanvalsoppervlak). `restart: unless-stopped` herstart CoreDNS als het proces stopt.

## Controle

| Test | Verwacht | Resultaat (2026-12-08) |
| --- | --- | --- |
| `docker compose ps` | `coredns` `Up` | OK |
| `ss -tulpn` | `udp` + `tcp` alleen op `10.20.27.131:53` | OK |
| `jellyfin.pixelpeak.test` (edge01) | `10.20.27.131` | OK |
| `mc.pixelpeak.test` (edge01) | `10.20.27.133` | OK |
| `join.pixelpeak.test` flags | `NOERROR`, `aa` | OK: `flags: qr aa rd` |
| `bestaatniet.pixelpeak.test` | `NXDOMAIN` | OK |
| via TCP (`auth`) | `10.20.27.131` | OK |
| `debian.org` (forward) | IP-adressen, **geen** regel in de log | OK |
| vanaf de beheer-pc (school-VPN) | juiste adressen; bron `10.21.2.100` in de log | OK: jellyfin, mc, map (TCP) |
| bron `172.x` (niet toegelaten) | `REFUSED`, ook voor `debian.org` | OK: 2x `REFUSED`; log `172.19.0.1 ... REFUSED` |
| via NRPT-regel, zonder `-Server` | `join` -> `10.20.27.131`, `mc` -> `10.20.27.133`, `bestaatniet` -> `DNS-naam bestaat niet`; browser laadt join, auth, jellyfin | OK (2026-12-08); CoreDNS-log: vragen van `10.21.2.100` |
| Split DNS via Tailscale (DNS-01) | tailnet-client krijgt de namen | fase 5 |

## Valkuilen

- **`AAAA`-vragen in de log**: Windows vraagt bij elke naam ook het IPv6-adres (`AAAA`). Het antwoord is `NOERROR` zonder adres (er is geen IPv6 in het lab); de client gebruikt dan het IPv4-adres. Geen fout.
- **Losse bestanden mounten** (`./dns/Corefile:/etc/coredns/Corefile`): `git pull` schrijft een nieuw bestand (nieuwe inode); de container blijft het oude zien tot een herstart. Daarom de map mounten.
- **Serienummer vergeten** na een wijziging in het zonebestand: CoreDNS blijft de oude zone geven. Controle: `dig @10.20.27.131 pixelpeak.test SOA +short`.
- **Punt vergeten** in het zonebestand: `ns1.pixelpeak.test` (zonder punt) wordt `ns1.pixelpeak.test.pixelpeak.test.`. Volledige namen eindigen altijd op een `.`.
- **Test via het hosts-bestand in plaats van de DNS**: een vergeten regel in `C:\Windows\System32\drivers\etc\hosts` geeft altijd antwoord, ook als CoreDNS stuk is. Testen met `-DnsOnly` of `nslookup` (die lezen het hosts-bestand niet).
- **`dig` op edge01 zonder `@10.20.27.131`** vraagt aan `10.20.0.1` (de DNS van edge01 zelf) en geeft voor `pixelpeak.test` niets. Dat is geen fout: de VM's gebruiken bewust `10.20.0.1`.
- **`REFUSED` voor een client die wel mag**: bronadres nakijken in de log. Een nieuwe reeks (bv. Tailscale `100.64.0.0/10` in fase 5) moet eerst in de `acl` van **beide** blokken.
- **NRPT-regel laten staan in fase 5**: dan botst ze met de regel die Tailscale zelf maakt voor Split DNS. Eerst weghalen.
