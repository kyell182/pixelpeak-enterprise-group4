# Netwerkplan Proxmox

Alle drie de VM's hangen met **één virtuele netwerkkaart** aan de bridge **`vmbr0`** van de Proxmox-host, in het gedeelde labnet `10.20.0.0/16`. Er zijn **geen VLAN's en geen extra bridges**: de scheiding tussen de VM's maken we met de host-firewall op elke VM en met Tailscale-policy, niet met netwerksegmenten. De Proxmox-host zelf is van de docent; daar veranderen we niets aan het netwerk.

Laatst bijgewerkt: 2026-12-11

```mermaid
flowchart TB
    GW["Labgateway 10.20.0.1<br/>(ook DNS voor de VM's)"]
    subgraph PVE["Proxmox-host EnterpriseNetworking · 10.20.27.5"]
        BR["Bridge vmbr0"]
        E["VM 100 edge01<br/>ens18 10.20.27.131/16"]
        M["VM 101 media01<br/>ens18 10.20.27.132/16"]
        G["VM 102 game01<br/>ens18 10.20.27.133/16"]
        BR --- E & M & G
    end
    GW --- BR
    TSN(["Tailscale (overlay)<br/>tailscale0 op elke VM"]) -. "100.x" .- E & M & G
```

## Adressen

| VM | ID | Labadres | Tailscale | Gateway / DNS van de VM | Rol |
|---|---|---|---|---|---|
| edge01 | 100 | `10.20.27.131/16` | `100.126.178.81` (`tag:edge`) | `10.20.0.1` | Traefik, CoreDNS |
| media01 | 101 | `10.20.27.132/16` | `100.84.254.74` (`tag:media`) | `10.20.0.1` | Authentik, Jellyfin, adminapp, join |
| game01 | 102 | `10.20.27.133/16` | `100.83.233.91` (`tag:game`) | `10.20.0.1` | Minecraft, kaart |
| reserve | - | `10.20.27.130`, `.134-.139` | - | - | testclients |

- Vaste adressen in `/etc/network/interfaces` (`auto ens18`, `iface ens18 inet static`), `nameserver 10.20.0.1` in `/etc/resolv.conf`. Geen DHCP-client meer (zie de incidenten met `dhcpcd`).
- De VM's gebruiken zelf **niet** onze CoreDNS en ook geen Tailscale-DNS (`--accept-dns=false`): ze blijven op `10.20.0.1`. Alleen Jellyfin kent `auth.pixelpeak.test` via `extra_hosts`.
- Geen enkele VM is router: `forward` staat op `drop`, geen subnetrouter of exit node in Tailscale.

## Wat luistert waar

| VM | Poort | Op welk adres | Wie mag erbij (firewall) |
|---|---|---|---|
| alle | TCP 22 (SSH) | alle adressen | lab, school-VPN, `group:it-admins` via Tailscale |
| edge01 | TCP 80 (Traefik) | `10.20.27.131`; via Tailscale met DNAT | iedereen (lab, school-VPN, tailnet) |
| edge01 | UDP/TCP 53 (CoreDNS) | `10.20.27.131`; via Tailscale met DNAT | lab, school-VPN, tailnet (acl in CoreDNS) |
| media01 | TCP 8081, 8082, 8096, 9000 | `10.20.27.132` | alleen edge01 |
| media01 | TCP 5432 (PostgreSQL) | niet gepubliceerd | niemand |
| game01 | TCP 25565 (Minecraft) | `10.20.27.133`; via Tailscale met DNAT | lab, school-VPN, `group:minecraft` |
| game01 | TCP 8080 (kaart) | `10.20.27.133` | alleen edge01 |
| alle | UDP 41641 | alle adressen | Tailscale-peers (directe WireGuard-verbinding) |

**Waarom DNAT voor Tailscale?** Docker draait rootless; het kan een poort niet tegelijk op het lab- en het Tailscale-adres publiceren. De firewall stuurt verkeer dat op `tailscale0` binnenkomt daarom door naar het labadres (ADR-B1-03, uitleg 23).

## Meer details

- [`docs/network/ip-plan.md`](../docs/network/ip-plan.md): adresplan en controle op conflicten
- [`docs/network/listeners.md`](../docs/network/listeners.md): metingen met `ss -tulpn`
- [`docs/network/zones-access-matrix.md`](../docs/network/zones-access-matrix.md): alle 25 stromen met test
- [`vm-inventory.md`](vm-inventory.md): vCPU, RAM, schijf per VM
