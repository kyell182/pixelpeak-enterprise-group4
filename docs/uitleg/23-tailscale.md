# 23 - Tailscale: toegang van buiten het lab

> **In het kort:** de drie VM's zitten als getagde machines in één project-tailnet. Een policy bepaalt wie wat mag: elk lid bereikt alleen Traefik (80) en DNS (53) op edge01, de Minecraft-groep bereikt 25565 op game01, IT bereikt SSH. Split DNS stuurt `pixelpeak.test` naar CoreDNS op edge01, dat tailnet-clients de Tailscale-adressen geeft. Omdat Docker rootless draait, komt verkeer via Tailscale binnen met DNAT naar het labadres.
>
> | | |
> |---|---|
> | **Voorkennis** | [18](18-rootless-docker.md), [19](19-traefik.md), [20](20-dns.md), [21](21-firewall.md) |
> | **Kernbegrippen** | tailnet, tag, grant, `autogroup:member`, Split DNS, split horizon (CoreDNS `view`), DNAT, DERP vs. direct |
> | **Tests** | VPN-01..04, DNS-01 (tailnet-deel), WEB-01 (tailnet-deel), MGT-01 |

## Wat

| VM | Tailscale-IP | Tag | Via Tailscale bereikbaar |
| --- | --- | --- | --- |
| edge01 | `100.126.178.81` | `tag:edge` | 80 (Traefik), 53 (CoreDNS), 22 |
| media01 | `100.84.254.74` | `tag:media` | alleen 22 (diensten via Traefik) |
| game01 | `100.83.233.91` | `tag:game` | 25565 (Minecraft), 22 |

- **Beheer:** Ewoud (beslist 2026-12-10), gratis plan. Het tailnet staat op een gedeeld **teamaccount** dat Ewoud en Kyell allebei gebruiken voor beheer en voor hun eigen toestel; docent en testidentiteiten krijgen een eigen account via een uitnodiging ([tailscale-policy.md](../access/tailscale-policy.md)). Geen loginnamen of e-mailadressen in Git.
- **Policy:** [docs/access/tailscale-policy.md](../access/tailscale-policy.md) (ADR-B1-07). Geen subnetrouter, geen exit node: niemand komt via Tailscale in het labnet.
- De VM's zelf gebruiken **geen** Tailscale-DNS (`--accept-dns=false`): ze blijven op `10.20.0.1`.

### Schema

```mermaid
flowchart LR
    C["Client in tailnet<br/>100.x"] -- "DNS pixelpeak.test<br/>(Split DNS)" --> E
    C -- "http://join.pixelpeak.test" --> E
    C -- "mc.pixelpeak.test:25565<br/>(group:minecraft)" --> G
    subgraph E["edge01 100.126.178.81"]
        D1["tailscale0"] -- "DNAT 80, 53" --> T["Traefik / CoreDNS<br/>op 10.20.27.131"]
    end
    subgraph G["game01 100.83.233.91"]
        D2["tailscale0"] -- "DNAT 25565" --> MC["Minecraft<br/>op 10.20.27.133"]
    end
    T -- "labnet" --> M["media01<br/>(alleen vanaf edge01)"]
```

## Hoe

### 1. Tailnet en policy

1. Tailnet aanmaken met het teamaccount.
2. Access controls -> **JSON editor**: de standaardpolicy (alles mag) volledig vervangen door de policy uit [tailscale-policy.md](../access/tailscale-policy.md), met de echte loginnaam. Bij **Save** voert Tailscale de `tests` uit; een policy die een test breekt wordt geweigerd.
3. MagicDNS aan laten.

De visuele editor ("Add rule") kan alleen naar tags verwijzen die al bestaan; de JSON-editor zet tags, groepen, grants en tests in één keer.

### 2. Tailscale op elke VM

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --hostname=media01 --accept-dns=false --advertise-tags=tag:media
tailscale ip -4
grep nameserver /etc/resolv.conf
```

| Onderdeel | Betekenis |
| --- | --- |
| `install.sh` | voegt de officiële repo van Tailscale toe (met `signed-by`-sleutel) en installeert het pakket; updates via `apt` |
| `--hostname` | de naam in het tailnet |
| `--accept-dns=false` | Tailscale mag `/etc/resolv.conf` niet wijzigen; de VM blijft `10.20.0.1` gebruiken |
| `--advertise-tags=tag:media` | de VM wordt getagd: ze hoort bij het tailnet, niet bij een persoon (geen key-expiry, grants op tag) |
| `grep nameserver` | moet `10.20.0.1` blijven |

Een VM die zonder tag werd aangemeld, krijgt de tag in de admin: Machines -> `⋯` -> **Edit ACL tags**. Een verkeerde naam (bv. `game01-1`) -> **Edit machine name**.

### 3. Firewall: `tailscale0` en DNAT

Uitbreiding van [uitleg 21](21-firewall.md), per VM in `<vm>/firewall/nftables.conf`:

```nft
chain input {
    ...
    iifname "tailscale0" tcp dport 22 accept
    udp dport 41641 accept
    ...
}
chain prerouting {
    type nat hook prerouting priority dstnat; policy accept;
    iifname "tailscale0" tcp dport 25565 dnat ip to 10.20.27.133
}
```

| Onderdeel | Betekenis |
| --- | --- |
| `iifname "tailscale0" tcp dport 22` | SSH via Tailscale (de policy laat alleen `group:it-admins` toe; dit is de tweede laag) |
| `iifname` i.p.v. `iif` | vergelijkt de naam als tekst: werkt ook als `tailscale0` nog niet bestaat bij het laden (opstarten) |
| `udp dport 41641` | WireGuard-poort van Tailscale: maakt een **directe** verbinding mogelijk i.p.v. via een DERP-relay |
| `chain prerouting`, `type nat` | wordt uitgevoerd vóór de routeringsbeslissing: hier kan het doeladres nog veranderen |
| `dnat ip to 10.20.27.133` | doeladres `100.83.233.91` wordt het labadres waar de container luistert; het **bronadres (100.x) blijft**, het antwoord wordt via conntrack teruggezet |

| VM | DNAT via `tailscale0` | Extra input via `tailscale0` |
| --- | --- | --- |
| edge01 | 80, 53 (TCP/UDP) -> `10.20.27.131` | 22, 53 |
| media01 | geen | 22 |
| game01 | 25565 -> `10.20.27.133` | 22 |

Laden zoals in uitleg 21: `nft -c`, vangnet, `nft -f`, **nieuwe** SSH-sessie, timer stoppen, `install` naar `/etc/nftables.conf`.

### 4. Split horizon in CoreDNS

In [edge01/dns/Corefile](../../edge01/dns/Corefile) staat `pixelpeak.test` twee keer; het eerste block heeft een **view**:

```
pixelpeak.test:53 {
    view tailnet {
        expr incidr(client_ip(), '100.64.0.0/10')
    }
    file /etc/coredns/db.pixelpeak.test.tailnet
    ...
}
pixelpeak.test:53 {
    acl { allow net 10.20.0.0/16 10.21.0.0/16; block }
    file /etc/coredns/db.pixelpeak.test
    ...
}
```

| Onderdeel | Betekenis |
| --- | --- |
| `view tailnet` + `incidr(client_ip(), '100.64.0.0/10')` | dit block geldt alleen voor clients met een Tailscale-adres (dankzij DNAT ziet CoreDNS dat adres) |
| `db.pixelpeak.test.tailnet` | zelfde namen, maar webnamen -> `100.126.178.81`, `mc` -> `100.83.233.91` |
| volgorde | het block met de view moet eerst staan; het block zonder view is de standaard |

### 5. Split DNS in de admin

DNS -> Nameservers -> **Add nameserver** -> Custom: `100.126.178.81`, **Restrict to domain** `pixelpeak.test`. Tailnet-clients vragen dan alleen `*.pixelpeak.test` aan CoreDNS; al de rest blijft bij hun eigen DNS.

Op de beheer-pc eerst de NRPT-regel van fase 3 weghalen (PowerShell als admin):

```powershell
Get-DnsClientNrptRule | Where-Object Namespace -eq ".pixelpeak.test" | Remove-DnsClientNrptRule -Force
Clear-DnsClientCache
```

## Waarom

- **Tailscale i.p.v. poorten openzetten:** het lab is niet bereikbaar van buitenaf; Tailscale geeft een versleuteld netwerk met identiteit per gebruiker en toestel, zonder router- of firewallwijziging op school.
- **Grants per tag, niets breed:** de opdracht verbiedt `*:*`. Wie lid is, ziet alleen de ingang (Traefik + DNS); daarna beslist Authentik per dienst. Minecraft en SSH zijn aparte groepen.
- **Tags op de VM's:** een server mag niet verdwijnen als iemand het project verlaat; getagde nodes horen bij het tailnet, hebben geen key-expiry en zijn het doel in de grants.
- **DNAT i.p.v. tweede publicatie:** rootless Docker (slirp4netns) kan dezelfde poort niet op twee host-adressen publiceren (zie Valkuilen). DNAT in onze eigen tabel houdt de container op het labadres, behoudt het bronadres (nodig voor de CoreDNS-view en de Traefik-accesslog) en vermijdt `0.0.0.0`.
- **Geen apart Traefik-entrypoint `web-ts`** (wijziging t.o.v. ADR-B1-03): door DNAT blijft het bronadres `100.x` in de accesslog; dat toont al langs welke weg iemand binnenkwam.
- **Split horizon:** dezelfde naam werkt in het lab én in het tailnet, telkens met het adres dat daar bereikbaar is.

## Controle

Resultaten 2026-12-11 (Ewoud, beheer-pc in het tailnet):

| Test | Hoe | Verwacht | Resultaat |
| --- | --- | --- | --- |
| policy-tests | Save in de admin | opgeslagen | OK (accept + deny) |
| VM's niet getagd | `Test-NetConnection` naar game01-TS | alles dicht | OK: zonder tag geen grant |
| game01 25565 via TS | `Test-NetConnection 100.83.233.91 -Port 25565` | `True` | OK (DNAT) |
| game01 22 via TS | idem `-Port 22` | `True` | OK |
| game01 8080 via TS | idem `-Port 8080` | `False` | OK (policy) |
| game01 25565 via lab | `Test-NetConnection 10.20.27.133 -Port 25565` | `True` | OK |
| pad | `tailscale ping game01` | - | eerst `via DERP(fra)`; na de regel voor UDP 41641 **direct** |
| edge01 22 / 8080 via TS | `Test-NetConnection` | `True` / `False` | OK |
| split horizon | `nslookup join.pixelpeak.test 100.126.178.81` / `10.20.27.131` | `100.126.178.81` / `10.20.27.131` | OK; `mc` -> `100.83.233.91` |
| Split DNS (DNS-01, tailnet) | `Resolve-DnsName join.pixelpeak.test` zonder `-Server` | `100.126.178.81` | OK |
| web via tailnet (WEB-01) | `curl -I http://join.pixelpeak.test/` | `200` | OK |
| media01 22 / 8096 via TS | `Test-NetConnection 100.84.254.74` | `True` / `False` | OK |
| VPN-01..04 | playtester- en media-only-account op een ander toestel | zie testmatrix | PASS 2026-12-11 (iPhone op 4G, apart testaccount; [vpn-analyse](../network/vpn-analyse.md)) |

## Valkuilen

| Symptoom | Oorzaak | Oplossing |
| --- | --- | --- |
| `failed to bind host port 10.0.2.100:25565/tcp: address already in use`, container start niet | rootless Docker (slirp4netns) bindt elke publicatie intern op `10.0.2.100:<hostpoort>`; twee publicaties met dezelfde poort botsen | geen tweede publicatie; DNAT op `tailscale0` naar het labadres |
| `ip_nonlocal_bind` lijkt nodig om op het TS-IP te binden | alleen bij een tweede publicatie; met DNAT niet | niet gebruiken (weer op `0`, bestand weg) |
| alles naar een VM geblokkeerd, ook toegelaten poorten | VM zonder tag: de grants gelden alleen voor tags | Edit ACL tags |
| twee machines `game01` en `game01-1` | `tailscale up --hostname=game01` op edge01 | Edit machine name -> `edge01` |
| `Resolve-DnsName -Server <TS-IP>` geeft labadressen | de NRPT-regel voor `.pixelpeak.test` stuurt de vraag toch naar `10.20.27.131` via de school-VPN (log: bron `10.21.2.100`) | NRPT-regel weghalen; testen met `nslookup naam server` (negeert NRPT) |
| `*.pixelpeak.test` geeft weer "DNS-naam bestaat niet" (NXDOMAIN), terwijl `nslookup naam 100.100.100.100` werkt (2026-12-11) | een **oude** NRPT-regel van een vorige tailnet (`.tail71d51.ts.net`) was de effectieve regel; de nieuwe regel met `.pixelpeak.test` stond wel opgeslagen maar werd niet toegepast | effectief vs. opgeslagen vergelijken: `Get-DnsClientNrptPolicy` en `Get-DnsClientNrptRule`; oude regel weg met `Remove-DnsClientNrptRule -Name "{GUID}"`, dan `tailscale set --accept-dns=false` / `=true` en `Clear-DnsClientCache` |
| `502 Bad Gateway` op `auth.pixelpeak.test` vlak na een herstart | Authentik op media01 is nog aan het opstarten | een minuut wachten; Traefik en DNS zijn in orde |
| `ssh game01` op edge01 vraagt een onbekende host key, IP `10.20.234.157` | geen alias op edge01; de lab-DNS kent een `game01` van **een andere groep** | altijd het IP of `mc.pixelpeak.test` gebruiken; host key nooit blind aanvaarden |
| tabel `inet pixelpeak` na 5 minuten weg | vangnet-timer niet gestopt | `systemctl stop pp-fw-rollback.timer`; zo nodig `nft -f /etc/nftables.conf` |
| tabellen `ip filter`, `ip nat`, `ip mangle` erbij | die maakt `tailscaled` zelf (ketens `ts-*`) | laten staan; daarom nooit `flush ruleset` |
| `Unit pp-fw-rollback.timer not loaded` | timer al gestopt of afgegaan | `sudo nft list tables` toont of de tabel er nog is |
| Docker-commando's als Ewoud of met `sudo` geven `/var/run/docker.sock` | Docker draait rootless als `dockersvc` | eerst `sudo machinectl shell dockersvc@` (alleen), wachten op de prompt |
| na een herstart: `failed to connect to the docker API at unix:///run/user/1004/docker.sock` | de rootless daemon van `dockersvc` start pas ±1 minuut na het opstarten (gebruikersdienst via linger) | even wachten; controle `systemctl --user is-active docker` als `dockersvc`, `loginctl show-user dockersvc -p Linger` = `yes` |
| login-URL van `tailscale up` in de terminal | eenmalige aanmeldlink | nooit in docs of proceslog zetten |
