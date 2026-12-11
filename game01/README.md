# game01

VM voor de **Minecraft-server** van de playtesters en (fase 7) de backend van de **wereldkaart**. Alle diensten draaien als containers via `compose.yml` in deze map.

> Deze map alleen gebruiken **op game01**. Controleer je prompt: `Ewoud@game01:/opt/pixelpeak-enterprise-group4/game01$`

## De VM

| Instelling | Waarde |
|---|---|
| VM-ID | 102 |
| IP | 10.20.27.133/16 |
| Gateway / DNS | 10.20.0.1 |
| Resources | 2 vCPU, 3,5 GB RAM (ballooning uit), 12 GB disk (Discard aan) |
| OS | Debian 13 (trixie), zonder desktop |
| Eigenaar blok | blok 1 (netwerk & game) |

## Diensten

| Dienst | Container | Poort op game01 | Bereikbaar als | Status |
|---|---|---|---|---|
| Minecraft 26.3 (vanilla) | `minecraft` | 10.20.27.133:25565 | rechtstreeks (lab); `mc.pixelpeak.test` via Tailscale (DNAT) | draait (2026-12-08), via Tailscale sinds 2026-12-11 |
| Wereldkaart (nginx) | `world-map` | 10.20.27.133:8080 | `map.pixelpeak.test` via Traefik + forward auth | fase 7 |

Minecraft gaat **niet** via Traefik (geen HTTP). RCON staat uit; poort 25575 bestaat niet.

## Mappen en bestanden

| Pad | Inhoud |
|---|---|
| `compose.yml` | alle diensten van game01 |
| `minecraft/` | (leeg) eventuele extra serverbestanden |
| `world-map/` | renderconfig van de wereldkaart (fase 7) |
| volume `game01_mc-data` | wereld, `whitelist.json` (namen, nooit in Git), logs |

## Eerste keer opzetten

1. VM-baseline en Docker: [16 - game01](../docs/uitleg/16-game01-vm.md)
2. Repo in `/opt` met de deploy key van de VM: [10](../docs/uitleg/10-repo-op-vm.md), stap 7
3. Starten en whitelist live beheren: [17 - Minecraft](../docs/uitleg/17-minecraft.md)

## Dagelijks gebruik

Docker draait **rootless** als `dockersvc` (uitleg 18). `git pull` als je eigen account, Docker-commando's als `dockersvc`:

```bash
git -C /opt/pixelpeak-enterprise-group4 pull          # als jezelf, zonder sudo
sudo machinectl shell dockersvc@                      # ALLEEN dit, wacht op de prompt dockersvc@game01
```

Daarna, in de `dockersvc`-shell (zonder sudo):

```bash
cd /opt/pixelpeak-enterprise-group4/game01
docker compose up -d                                  # wijzigingen toepassen
docker compose ps                                     # status (healthy?)
docker compose logs --tail 50 minecraft               # laatste logregels
docker exec --user 1000 minecraft mc-send-to-console list    # console zonder RCON
exit                                                  # terug naar je eigen account
```

Whitelist live beheren (zonder herstart), in de `dockersvc`-shell:

```bash
docker exec --user 1000 minecraft mc-send-to-console whitelist add JavaNaam
docker exec --user 1000 minecraft mc-send-to-console whitelist remove JavaNaam
docker exec --user 1000 minecraft mc-send-to-console whitelist list
docker compose logs --tail 3 minecraft                     # antwoord van de server
```

Of in één regel vanaf je eigen account:

```bash
sudo machinectl shell dockersvc@ /bin/bash -lc 'docker exec --user 1000 minecraft mc-send-to-console whitelist add JavaNaam'
```

Wereldkaart opnieuw renderen: zie [22 - Wereldkaart](../docs/uitleg/22-wereldkaart.md), stap 4.

Alleen Java-profielnamen (3-16 tekens, geen spaties). Een Bedrock-/Xbox-gamertag werkt niet.

**Nooit** `docker compose down -v`: `-v` wist het volume en dus de wereld.
