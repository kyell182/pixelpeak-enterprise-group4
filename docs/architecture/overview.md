# Overzicht van de architectuur

Dit is een overzicht van hoe onze opstelling in elkaar zit. We hebben drie Debian-VM's op één Proxmox-host. Al het webverkeer en DNS komt binnen op edge01. media01 en game01 zijn de backends: die laten alleen edge01 binnen, plus de Minecraft-spelers op game01. Of iemand ergens bij mag, wordt op meerdere plaatsen gecontroleerd: in het netwerk, in de proxy, in Authentik en in de app zelf.

Laatst bijgewerkt: 2026-12-11

## Het geheel

```mermaid
flowchart TB
    subgraph Buiten["Gebruikers"]
        L["Lab / school-VPN<br/>(gezien als 10.21.2.100)"]
        TS["Tailscale-toestellen<br/>(100.64.0.0/10)"]
    end

    subgraph PVE["Proxmox-host 10.20.27.5 · bridge vmbr0 · labnet 10.20.0.0/16"]
        subgraph E["edge01 · 10.20.27.131 · TS 100.126.178.81"]
            TR["Traefik :80<br/>security headers,<br/>forward auth"]
            DNS["CoreDNS :53<br/>split horizon"]
        end
        subgraph M["media01 · 10.20.27.132 · TS 100.84.254.74"]
            J["join-page :8081"]
            A["Authentik :9000<br/>+ outpost"]
            PG[("PostgreSQL<br/>geen poort")]
            JF["Jellyfin :8096"]
            AD["adminapp :8082"]
        end
        subgraph G["game01 · 10.20.27.133 · TS 100.83.233.91"]
            MC["Minecraft :25565"]
            MAP["wereldkaart :8080"]
        end
    end

    L -- "80, 53" --> E
    TS -- "80, 53 (alle leden)" --> E
    L -- "25565 + whitelist" --> MC
    TS -- "25565 (group:minecraft)" --> MC
    TR -- "alleen vanaf edge01" --> J & A & JF & AD
    TR -- "alleen vanaf edge01" --> MAP
    TR -. "mag deze gebruiker erin?" .-> A
    JF -. "OIDC-login" .-> A
    A --- PG
```

Elke VM heeft host-firewall (nftables, `policy drop`), rootless Docker (dienstaccount `dockersvc`), SSH alleen met sleutels en de QEMU guest agent met ballooning.

## Diensten en wie erin mag

| Adres | Dienst | Draait op | Wie mag erin | Hoe afgedwongen |
|---|---|---|---|---|
| `join.pixelpeak.test` | uitnodigingspagina | media01 | iedereen | geen login nodig (statisch) |
| `auth.pixelpeak.test` | Authentik | media01 | iedereen kan inloggen; registreren alleen met een uitnodiging | Authentik (flows) |
| `jellyfin.pixelpeak.test` | Jellyfin | media01 | `pp-media-users` | OIDC: Authentik + groepsbinding |
| `admin.pixelpeak.test` | adminapp | media01 | `pp-it-admins` met TOTP | forward auth: Traefik vraagt Authentik |
| `map.pixelpeak.test` | wereldkaart | game01 | `pp-map-viewers`, `pp-it-admins` | forward auth |
| `traefik.pixelpeak.test` | Traefik-dashboard | edge01 | `pp-it-admins` met TOTP | forward auth |
| Minecraft TCP/25565 | Minecraft | game01 | spelers op de whitelist (extern: ook `group:minecraft` in Tailscale) | Tailscale-policy + whitelist |
| SSH TCP/22 | beheer | alle VM's | kyell, Ewoud, docent | firewall + sleutels (extern: `group:it-admins`) |

## Beveiliging in lagen

We wilden niet dat één laag genoeg is om overal binnen te raken. Daarom controleren we op vier plaatsen:

| Laag | Wat | Voorbeeld |
|---|---|---|
| 1. Netwerk | firewall per VM, Tailscale-policy | media01 laat 8082 alleen toe van edge01; een media-user bereikt via Tailscale geen 25565 |
| 2. Proxy | Traefik: één ingang, security headers, valse headers wissen | `X-Authentik-*` van de client wordt gewist (IAM-02) |
| 3. Identiteit | Authentik: groepen, uitnodigingen, TOTP | `test-media` komt niet in de adminapp (IAM-01) |
| 4. Applicatie | rechten in de dienst zelf | Jellyfin: alleen bibliotheek Films; Minecraft: whitelist |

Als Authentik uitvalt, gaan de beschermde diensten dicht (fail-closed, getest in FAIL-01). De uitnodigingspagina blijft wel werken.

## Twee manieren om in te loggen via Authentik

| | OIDC (Jellyfin) | Forward auth (admin, kaart, dashboard) |
|---|---|---|
| Wie vraagt de login? | de app zelf, via een plugin | Traefik, vóór de app iets ziet |
| Wat krijgt de app? | een token, daarna een eigen sessie | headers `X-Authentik-Username`, `-Groups` bij elke aanvraag |
| Authentik uit? | open sessies werken verder, nieuwe logins niet | alles meteen dicht |
| Uitleg | [08](../uitleg/08-jellyfin.md) | [15](../uitleg/15-adminapp.md) |

## Waar vind je meer

| Onderwerp | Document |
|---|---|
| IP-adressen, netwerk van Proxmox | [`ip-plan.md`](../network/ip-plan.md), [`network-plan.md`](../../proxmox/network-plan.md) |
| Welke stroom mag waar | [`zones-access-matrix.md`](../network/zones-access-matrix.md) |
| Wie mag wat (identiteit) | [`identity-access-matrix.md`](../access/identity-access-matrix.md) |
| Beslissingen | [`decisions/`](decisions/README.md) (ADR's) |
| RAM, CPU, schijf | [`resource-budget.md`](resource-budget.md) |
| Tests | [`acceptance-tests.md`](../testing/acceptance-tests.md) |
| Risico's en incidenten | [`risk-register.md`](../testing/risk-register.md), [`incident-report.md`](../operations/incident-report.md) |
| Hoe alles gebouwd is | [`docs/uitleg/`](../uitleg/README.md) |
