# Zones- en toegangsmatrix

Welke stromen zijn toegelaten of geweigerd, waarom, en **waar** dat afgedwongen wordt (opdracht 6.3). Elke stroom heeft een test. Uitleg bij de firewall: [`docs/uitleg/21-firewall.md`](../uitleg/21-firewall.md).

Laatst bijgewerkt: 2026-12-11

## Zones

| Zone | Adressen | Wie |
| --- | --- | --- |
| Lab | `10.20.0.0/16` | clients in het labnet, Proxmox-host `10.20.27.5`, labgateway `10.20.0.1` |
| School-VPN | `10.21.0.0/16`, gezien als `10.21.2.100` (NAT) | beheer-pc's en testers die via de VPN van school binnenkomen; één gedeeld adres, dus **geen identiteit** |
| Tailnet | `100.64.0.0/10` | leden van het project-tailnet (fase 5) |
| Ingang | edge01 `10.20.27.131` | Traefik (80), CoreDNS (53) |
| Backend media | media01 `10.20.27.132` | join-page, adminapp, Jellyfin, Authentik (+ PostgreSQL intern) |
| Backend game | game01 `10.20.27.133` | Minecraft, wereldkaart |

```mermaid
flowchart LR
    L["Lab / school-VPN"] -- "80, 53" --> E["edge01<br/>Traefik + CoreDNS"]
    L -- "25565" --> G["game01"]
    L -- "22 (beheer)" --> E & M & G
    E -- "8081 8082 8096 9000" --> M["media01"]
    E -- "8080" --> G
    L -. "8081-9000, 8080, 5432, 25575: DROP" .-x M & G
```

## Stromen

Enforcement point: **nft** = host-firewall `table inet pixelpeak` op de doel-VM; **bind** = poort alleen gepubliceerd op het labadres (of niet); **acl** = CoreDNS; **Traefik/Authentik** = forward auth of OIDC; **app** = de dienst zelf (whitelist, login).

| # | Bron | Doel | Proto/poort | Actie | Reden | Enforcement point | Test | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | lab, school-VPN | edge01 | TCP 80 | toelaten | Traefik is de enige normale ingang voor web | nft edge01 | WEB-01, PRX-01 | OK 2026-12-10 |
| 2 | lab, school-VPN | edge01 | UDP/TCP 53 | toelaten | interne namen `*.pixelpeak.test` | nft edge01 + acl | DNS-01 | OK 2026-12-10 |
| 3 | andere bron | edge01 | UDP/TCP 53 | weigeren | geen open resolver (misbruik, amplificatie) | nft edge01 + acl (`REFUSED`) | DNS-acl (uitleg 20) | OK 2026-12-08 (acl) |
| 4 | lab, school-VPN | edge01, media01, game01 | TCP 22 | toelaten | beheer; identiteit via SSH-sleutels | nft + sshd (sleutels) | MGT-01 | OK edge01/game01 2026-12-10, media01 2026-12-11 |
| 5 | lab, school-VPN | media01 | TCP 8081, 8082, 8096, 9000 | weigeren | alles via Traefik (headers, logging, forward auth); geen spoofing rechtstreeks op de backend | nft media01 | PRX-02, WEB-02, IAM-02c | OK 2026-12-11 (8082/8096 `False`, IAM-02c time-out) |
| 6 | edge01 | media01 | TCP 8081 | toelaten | join-page achter Traefik | nft media01 | WEB-02 | OK 2026-12-11 (`200` vanaf edge01) |
| 7 | edge01 | media01 | TCP 8082 | toelaten | adminapp, alleen na forward auth (`pp-it-admins` + TOTP) | nft media01 + Traefik/Authentik | IAM-01, IAM-02 | IAM-01/02 via Traefik PASS 2026-12-09 |
| 8 | edge01 | media01 | TCP 8096 | toelaten | Jellyfin achter Traefik, login via OIDC | nft media01 + Authentik (OIDC) | JEL-01, JEL-02 | PASS 2026-12-08 (Kyell) |
| 9 | edge01 | media01 | TCP 9000 | toelaten | Authentik (login) en de outpost voor forward auth | nft media01 | IAM-02, FAIL-01 | OK 2026-12-10 (admin `302` na firewall edge01) |
| 10 | lab, school-VPN | media01 | TCP 5432 | weigeren | database nooit bereikbaar | bind (niet gepubliceerd) + nft | PRX-03 | OK (listeners + nft media01 2026-12-11) |
| 11 | lab, school-VPN | game01 | TCP 25565 | toelaten | Minecraft lokaal; de whitelist beslist wie speelt | nft game01 + app (whitelist, online-mode) | MC-01 | OK 2026-12-10 |
| 12 | lab, school-VPN | game01 | TCP 25575 | weigeren | RCON uit, geen beheer via het netwerk | app (RCON uit) + nft | MC-02 | OK 2026-12-10 |
| 13 | lab, school-VPN | game01 | TCP 8080 | weigeren | kaart alleen via Traefik + forward auth | nft game01 | MAP-03 | OK 2026-12-10 (log `DPT=8080` gedropt) |
| 14 | edge01 | game01 | TCP 8080 | toelaten | kaart achter Traefik (`pp-map-viewers`) | nft game01 + Traefik/Authentik | MAP-01, MAP-02 | firewall + kaart OK 2026-12-10 (`200` vanaf edge01); route fail-closed tot provider bestaat |
| 15 | lab, school-VPN | edge01 | TCP 8080 | weigeren | intern entrypoint/API van Traefik nooit open | bind (niet gepubliceerd) + nft | PRX-03 | OK 2026-12-10 |
| 16 | lab, school-VPN | `traefik.pixelpeak.test` | TCP 80 (HTTP) | alleen `pp-it-admins` | dashboard toont alle routes | Traefik (forward auth) + Authentik | PRX-03 | fail-closed OK 2026-12-08; provider + TOTP 2026-12-11: `test-media` geweigerd, `test-admin` binnen |
| 17 | media01 (Jellyfin) | edge01 | TCP 80 (`auth.pixelpeak.test`) | toelaten | OIDC: Jellyfin praat met Authentik via de naam | nft edge01 (80 open), `extra_hosts` | JEL-01 | PASS 2026-12-08 |
| 18 | alle VM's | internet, `10.20.0.1` | uitgaand (apt, GitHub, Mojang, DNS) | toelaten | updates, deploy, Minecraft-login | geen output-filter | - | OK |
| 19 | alle | alle VM's | forward (doorsturen) | weigeren | geen enkele VM is router | nft `forward` policy drop | - | OK alle drie |
| 20 | tailnet (gewone leden) | edge01 | TCP 80, UDP/TCP 53 | toelaten | web en DNS via Tailscale, zonder app-rechten | Tailscale-policy + DNAT/nft edge01 + acl/view | VPN-01, DNS-01 | OK 2026-12-11 (Split DNS, join `200`; VPN-01 PASS met testaccount op 4G) |
| 21 | tailnet `group:minecraft` | game01 | TCP 25565 | toelaten | externe playtesters | Tailscale-policy + DNAT/nft game01 + whitelist | VPN-02 | OK 2026-12-11 (beheer-pc en testaccount in `group:minecraft`) |
| 22 | tailnet (media-only) | game01 | TCP 25565 | weigeren | alleen de Minecraft-groep | Tailscale-policy | VPN-03 | OK 2026-12-11 (policy-test en testaccount zonder groep: 25565 dicht) |
| 23 | tailnet `group:it-admins` | alle VM's | TCP 22 | toelaten | beheer van buiten het lab | Tailscale-policy + nft (`tailscale0`) + sleutels | MGT-01 | OK 2026-12-11 (3 VM's) |
| 24 | tailnet (alle leden) | media01, game01 8080 | backendpoorten | weigeren | diensten alleen via Traefik | Tailscale-policy (geen grant) + nft | PRX-02 | OK 2026-12-11 (`False`) |
| 25 | internet (Tailscale-peers) | alle VM's | UDP 41641 | toelaten | directe WireGuard-verbinding i.p.v. DERP-relay; versleuteld en geauthenticeerd | nft | fase 9 | OK 2026-12-11 (`tailscale ping` direct) |

## Opmerkingen

- **Binden is geen toegangscontrole.** Een poort op `10.20.27.13x` is bereikbaar voor het hele labnet. Pas de host-firewall beperkt de bron.
- **Twee lagen waar het kan**: netwerk (nft, Tailscale-policy) én applicatie (Authentik, whitelist, CoreDNS-acl). Valt één laag weg, dan houdt de andere nog tegen.
- **`10.21.2.100` is gedeeld** door alle gebruikers van de school-VPN. Een regel op dat adres laat dus iedereen op de school-VPN toe; daarom vertrouwen we het nooit als identiteit.
