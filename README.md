# PixelPeak Studios - Enterprise Networks

Integratieopdracht Enterprise Networks (VIVES, 3de jaar Elektronica-ICT), groep 4.

Een kleine enterprise-omgeving voor een fictieve game- en mediastudio: drie Debian-VM's in Proxmox met Tailscale, Traefik, Authentik, Jellyfin, Minecraft, een publieke uitnodigingspagina, een adminpagina en een wereldkaart. Elke dienst heeft een eigen beveiligingslaag; netwerktoegang, een reverse proxy of een geslaagde login geven nooit automatisch toegang tot alles.

## Architectuur

```mermaid
flowchart TB
    U([Gebruikers<br/>lokaal of via Tailscale])
    subgraph PVE["Proxmox-host 10.20.27.5 (vmbr0, 10.20.0.0/16)"]
        E["edge01 - 10.20.27.131<br/>Traefik, interne DNS, firewall, Tailscale"]
        M["media01 - 10.20.27.132<br/>Jellyfin, Authentik + PostgreSQL,<br/>adminapp, uitnodigingspagina"]
        G["game01 - 10.20.27.133<br/>Minecraft, wereldkaart"]
    end
    U -- "webdiensten (HTTP)" --> E
    E -- "alleen nodige backendpoorten" --> M
    E -- "kaartbackend" --> G
    U -- "Minecraft TCP/25565<br/>(Tailscale-policy + whitelist)" --> G
    M -. "OIDC / forward auth" .- E
```

| Hostname | Dienst | Beveiliging |
|---|---|---|
| `join.pixelpeak.test` | uitnodigingspagina | geen login (statisch) |
| `auth.pixelpeak.test` | Authentik | login, registratie alleen met uitnodiging |
| `jellyfin.pixelpeak.test` | Jellyfin | Authentik OIDC, `pp-media-users` |
| `admin.pixelpeak.test` | adminapp | forward auth, `pp-it-admins` + TOTP |
| `map.pixelpeak.test` | wereldkaart | forward auth, `pp-map-viewers` |
| Minecraft (TCP/25565) | Minecraft-server | Tailscale-groep + whitelist |

## Team

| Blok | Inhoud | Wie |
|---|---|---|
| Blok 1: netwerk & game | VM's, firewall, Tailscale, DNS, Traefik, Minecraft, wereldkaart | Ewoud |
| Blok 2: identity & media | Docker, Authentik, Jellyfin, adminapp, uitnodigingspagina | Kyell |
| Samen | Traefik + forward auth, testen, documentatie | beiden |

edge01 en media01 zijn opgezet door Kyell, game01 door Ewoud, in onderling overleg (zie [proceslog](docs/process-log.md)).

## Status

Laatst bijgewerkt: 2026-12-11.

| Onderdeel | Status |
|---|---|
| edge01, media01 (VM, baseline, Docker, repo in `/opt`) | ✅ klaar |
| game01 | ✅ VM 102, baseline, Docker, repo, accounts (blok 1) |
| Uitnodigingspagina | ✅ via Traefik (`join.pixelpeak.test`), contactsectie, `server_tokens off` |
| Jellyfin | ✅ via Traefik, login via Authentik (OIDC): JEL-01 en JEL-02 PASS; Quick Connect uit |
| Authentik: groepen, accounts, registratie met uitnodiging, lifecycle | ✅ IAM-03, IAM-04, IAM-05, IAM-06 (Authentik + Jellyfin-sessie) PASS; Tailscale/whitelist volgen |
| Adminapp | ✅ forward auth + TOTP-step-up: IAM-01 en IAM-02 PASS (rechtstreeks :8082 dicht sinds de firewall, 2026-12-11) |
| Uitval Authentik | ✅ FAIL-01 PASS: admin/kaart/dashboard dicht, join werkt, open Jellyfin-sessies blijven werken |
| Docker op alle VM's | ✅ rootless (`dockersvc`) op edge01, media01 en game01; bron-IP bewaard |
| Docenttoegang | ✅ SSH-sleutel op edge01, media01 en game01, Authentik-account, GitHub |
| Traefik | ✅ alle routes actief, beveiligde routes fail-closed (blok 1); admin, map en dashboard achter Authentik (dashboard alleen `pp-it-admins` + TOTP) |
| Firewall (nftables) | ✅ op edge01, media01 en game01 (blok 1, uitleg 21); media01: webpoorten alleen vanaf edge01 |
| Tailscale + Split DNS | ✅ drie VM's met tags, policy en Split DNS (blok 1, uitleg 23); accounts voor teamleden en testgebruikers volgen |
| SSH-hardening | ✅ alleen sleutels, geen root-login op de drie VM's (2026-12-11) |
| RAM per VM | ✅ guest agent + ballooning op alle VM's (min 1/3/3 GiB), met toestemming van de docent (2026-12-11) |
| Minecraft | ✅ lokaal en via Tailscale (`mc.pixelpeak.test`), whitelist live: MC-01 en MC-02 PASS (blok 1, uitleg 17) |
| Wereldkaart | ✅ BlueMap op game01 (blok 1, uitleg 22), achter forward auth: MAP-01..03 PASS |

## Waar vind je wat

| Map / bestand | Inhoud |
|---|---|
| [`docs/architecture/overview.md`](docs/architecture/overview.md) | **overzicht** van het geheel: schema, diensten, lagen van beveiliging |
| [`docs/uitleg/`](docs/uitleg/README.md) | **start hier** om te leren: elke stap met wat, hoe, waarom, controle en valkuilen; uitleg per commando en schema's |
| [`docs/testing/acceptance-tests.md`](docs/testing/acceptance-tests.md) | **testmatrix**: alle tests met wie, identiteit, verwacht, werkelijk, resultaat en bewijs |
| [`docs/process-log.md`](docs/process-log.md) | chronologisch proceslog: wat er gebeurde, ook fouten en oplossingen |
| [`docs/operations/incident-report.md`](docs/operations/incident-report.md) | incidentrapporten, laag per laag (o.a. OOM-kill van media01) |
| [`docs/testing/risk-register.md`](docs/testing/risk-register.md) | risicoregister: kans, impact, maatregel, rest-risico |
| [`docs/architecture/decisions/`](docs/architecture/decisions/README.md) | beslissingen (ADR's) |
| [`docs/architecture/resource-budget.md`](docs/architecture/resource-budget.md) | CPU, RAM en schijf (PVE-01) |
| [`docs/reflectie/`](docs/reflectie/) | bijdrage- en reflectienota per teamlid |
| [`docs/network/ip-plan.md`](docs/network/ip-plan.md), [`proxmox/network-plan.md`](proxmox/network-plan.md) | IP-adressen, adrescontrole en het netwerk van Proxmox |
| [`docs/network/zones-access-matrix.md`](docs/network/zones-access-matrix.md) | welke netwerkstroom mag waar, met test |
| [`docs/access/identity-access-matrix.md`](docs/access/identity-access-matrix.md) | wie mag wat, enforcement point en test per dienst |
| [`docs/access/enrollment-lifecycle.md`](docs/access/enrollment-lifecycle.md) | registratie, goedkeuring en offboarding |
| [`docs/access/docent-toegang.md`](docs/access/docent-toegang.md) | toegang voor de docent (zonder wachtwoorden) |
| [`docs/access/opruimplan.md`](docs/access/opruimplan.md) | wat na de beoordeling verwijderd wordt |
| [`docs/operations/installation-runbook.md`](docs/operations/installation-runbook.md) | installatie per VM |
| [`docs/testing/bewijs/`](docs/testing/bewijs/README.md) | screenshots met testcontext |
| [`edge01/`](edge01/) | Traefik en DNS (blok 1) |
| [`media01/`](media01/README.md) | `compose.yml` en configuratie van media01 |
| [`game01/`](game01/) | Minecraft en wereldkaart (blok 1) |

## Werken met deze repo

```mermaid
flowchart LR
    PC["Beheer-pc<br/>bewerken + commit"] -- "git push" --> GH[("GitHub")]
    GH -- "git pull (read-only deploy key)" --> VM["VM<br/>alleen eigen map"]
```

- Wijzigingen altijd op de beheer-pc, nooit op de VM (behalve `.env`).
- Op elke VM staat de repo in de gedeelde map `/opt/pixelpeak-enterprise-group4` (groep `pixelpeak`, elk teamlid met eigen account; deploy key van de VM in `/etc/pixelpeak/`).
- Op een VM alleen de `compose.yml` van die VM starten: `cd /opt/pixelpeak-enterprise-group4/<vm>` en de prompt nakijken.
- Bijwerken **zonder** sudo: `git -C /opt/pixelpeak-enterprise-group4 pull`; containers met sudo: `sudo docker compose up -d`.
- Volgorde: `git add` -> `git commit` -> `git push`; op de VM `git pull` -> `sudo docker compose up -d`.
- Uitleg: [`docs/uitleg/10-repo-op-vm.md`](docs/uitleg/10-repo-op-vm.md) (stap 7: gedeelde map).

## Regels

- **Geen secrets in Git**: geen wachtwoorden, tokens, sleutels, uitnodigingslinks, TOTP-codes of QR-codes. `.env` staat in `.gitignore`; `.env.example` toont alleen de variabelen.
- De map `private/` wordt door Git genegeerd (lokale, vertrouwelijke bestanden).
- Screenshots zonder tokens of persoonlijke gegevens; elk bewijs krijgt context in [`docs/testing/bewijs/README.md`](docs/testing/bewijs/README.md).
