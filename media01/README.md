# media01

VM voor de **mediadiensten en centrale identiteit**: Jellyfin, Authentik, de adminapp en de uitnodigingspagina. Alle diensten draaien als containers via `compose.yml` in deze map.

> Deze map alleen gebruiken **op media01**. Controleer je prompt: `kyell@media01:/opt/pixelpeak-enterprise-group4/media01$`

## De VM

| Instelling | Waarde |
|---|---|
| VM-ID | 101 |
| IP | 10.20.27.132/16 |
| Gateway / DNS | 10.20.0.1 |
| Resources | 2 vCPU, 5,5 GB RAM (ballooning uit), 28 GB disk |
| OS | Debian 13 (trixie), zonder desktop |
| Eigenaar blok | blok 2 (identity & media) |

## Diensten

| Dienst | Container | Poort op media01 | Bereikbaar als | Status |
|---|---|---|---|---|
| Uitnodigingspagina | `join-page` | 10.20.27.132:8081 | `join.pixelpeak.test` (geen login) | klaar in repo |
| Jellyfin | `jellyfin` | 10.20.27.132:8096 | `jellyfin.pixelpeak.test` (OIDC volgt) | klaar in repo |
| Authentik server | `authentik-server` | 10.20.27.132:9000 | `auth.pixelpeak.test` | klaar in repo |
| Authentik worker | `authentik-worker` | geen | - | klaar in repo |
| PostgreSQL | `authentik-db` | **geen** | alleen voor Authentik | klaar in repo |
| Adminapp | `adminapp` (traefik/whoami) | 10.20.27.132:8082 | `admin.pixelpeak.test` (forward auth + TOTP volgt) | klaar in repo |

Alle poorten staan alleen op het labadres van media01. Eindgebruikers komen altijd via Traefik op edge01 (`10.20.27.131`); de firewall laat alleen edge01 toe op deze poorten.

## Docker-netwerken

| Netwerk | Containers | Doel |
|---|---|---|
| `apps` | join-page, jellyfin | applicaties |
| `authentik` | authentik-server, authentik-worker | Authentik-componenten onder elkaar |
| `db` (internal) | authentik-db, authentik-server, authentik-worker | database; geen verbinding naar buiten |

## Mappen

| Pad | Inhoud |
|---|---|
| `compose.yml` | alle diensten van media01 |
| `join-page/site/` | HTML/CSS van de uitnodigingspagina |
| `authentik/custom-templates/` | eigen aanpassingen aan Authentik (leeg) |
| `adminapp/` | adminapp (volgt) |
| `.env` | secrets, **alleen op de VM**, nooit in Git |
| `/srv/media/films/` (op de VM) | testmedia voor Jellyfin, niet in Git |

## Eerste keer opzetten

1. VM-baseline: vast IP, DNS, updates, tijd, SSH-sleutels ([04](../docs/uitleg/04-edge01-netwerk-dns-tijd.md), [05](../docs/uitleg/05-ssh-sleutels.md))
2. Docker installeren ([06](../docs/uitleg/06-docker.md))
3. Repo clonen naar de gedeelde map `/opt/pixelpeak-enterprise-group4` met de deploy key van de VM ([10, stap 7](../docs/uitleg/10-repo-op-vm.md))
4. Secrets aanmaken:

   ```bash
   cd /opt/pixelpeak-enterprise-group4/media01
   sudo install -m 600 -o root -g root ../.env.example .env
   openssl rand -base64 36 | tr -d '\n'   # -> PG_PASS
   openssl rand -base64 60 | tr -d '\n'   # -> AUTHENTIK_SECRET_KEY
   sudo nano .env
   ```

5. Testmedia klaarzetten ([08](../docs/uitleg/08-jellyfin.md)):

   ```bash
   sudo mkdir -p /srv/media/films
   sudo wget -O /srv/media/films/Brementown-Musicians.mp4 "https://archive.org/download/pdcartooncollection/Brementown%20Musicians%20UB%20Iwerks%20ComiColor.mp4"
   ```

6. Controleren en starten:

   ```bash
   sudo docker compose config --quiet
   sudo docker compose up -d
   sudo docker compose ps
   ```

## Dagelijks gebruik

| Commando | Wat |
|---|---|
| `git -C /opt/pixelpeak-enterprise-group4 pull` | nieuwste config ophalen |
| `sudo docker compose up -d` | starten / wijzigingen toepassen |
| `sudo docker compose ps` | status van alle diensten |
| `sudo docker compose logs -f <dienst>` | logs volgen (Ctrl+C om te stoppen) |
| `sudo docker compose restart <dienst>` | één dienst herstarten |
| `sudo docker compose stop <dienst>` | één dienst stoppen (bv. voor FAIL-01) |
| `sudo docker compose down` | alles stoppen (volumes blijven bewaard) |
| `sudo docker stats --no-stream` | CPU- en RAM-gebruik per container |

**Nooit** `docker compose down -v` op media01, tenzij je bewust alle data (Authentik-database, Jellyfin-instellingen) wil wissen.

## Controles

| Test | Commando | Verwacht |
|---|---|---|
| Containers gezond | `sudo docker compose ps` | alles `healthy` / `running` |
| Geen databasepoort | `sudo ss -tulpn \| grep 5432` | geen uitvoer |
| Poorten alleen op labadres | `sudo ss -tulpn \| grep -E '8081\|8096\|9000'` | alleen `10.20.27.132:...` |
| Join-page | `curl -I http://10.20.27.132:8081/` (vanaf edge01) | `200 OK` |
| Jellyfin | `curl -s http://10.20.27.132:8096/health` (vanaf edge01) | `Healthy` |

Relevante acceptatietests: WEB-01, WEB-02, PRX-02, PRX-03, JEL-01, JEL-02, IAM-01 t/m IAM-06, FAIL-01.

## Uitleg per onderdeel

- [07 - Uitnodigingspagina](../docs/uitleg/07-uitnodigingspagina.md)
- [08 - Jellyfin](../docs/uitleg/08-jellyfin.md)
- [09 - Authentik](../docs/uitleg/09-authentik.md)
