# Listenerinventaris

Sectie 6.1, punt 8 van de opdracht: "inventariseer je luisterpoorten voor en na de installatie". Een **listener** is een proces dat op een poort wacht op binnenkomende verbindingen. Elke listener is een mogelijke ingang; wat niet luistert, kan ook niet aangevallen worden.

## Hoe

```bash
sudo ss -tulpn
```

| Onderdeel | Betekenis                                                                 |
| --------- | ------------------------------------------------------------------------- |
| `ss`      | "socket statistics": toont netwerkverbindingen en luisterende poorten     |
| `-t`      | TCP                                                                       |
| `-u`      | UDP                                                                       |
| `-l`      | alleen luisterende sockets (geen bestaande verbindingen)                  |
| `-p`      | toon het proces (naam en PID); daarvoor is `sudo` nodig                   |
| `-n`      | poortnummers en adressen als cijfers, niet als namen (`22` i.p.v. `ssh`)  |

Hoe lees je de kolom **Local Address:Port**:

| Waarde              | Betekenis                                                                |
| ------------------- | ------------------------------------------------------------------------ |
| `0.0.0.0:22`        | luistert op **alle** IPv4-adressen van de VM                             |
| `[::]:22`           | luistert op alle IPv6-adressen                                           |
| `10.20.27.132:8081` | luistert **alleen** op het labadres; niet op localhost, niet op een later Tailscale-adres |

## Meting 1: vóór de diensten van blok 1 (2026-12-08)

Uitgevoerd door Ewoud. edge01 en game01: Debian + Docker, nog geen containers. media01: diensten van blok 2 draaien al.

### edge01 (10.20.27.131)

| Proto | Adres:poort  | Proces | Beoordeling                          |
| ----- | ------------ | ------ | ------------------------------------ |
| TCP   | `0.0.0.0:22` | sshd   | beheer; nodig                        |
| TCP   | `[::]:22`    | sshd   | idem via IPv6                        |

### media01 (10.20.27.132)

| Proto | Adres:poort         | Proces       | Dienst            | Beoordeling                                 |
| ----- | ------------------- | ------------ | ----------------- | ------------------------------------------- |
| TCP   | `0.0.0.0:22`        | sshd         | SSH               | beheer; nodig                               |
| TCP   | `[::]:22`           | sshd         | SSH               | idem via IPv6                               |
| TCP   | `10.20.27.132:8081` | docker-proxy | join-page         | alleen labadres; later alleen vanaf edge01  |
| TCP   | `10.20.27.132:8082` | docker-proxy | adminapp          | alleen labadres; later alleen vanaf edge01  |
| TCP   | `10.20.27.132:8096` | docker-proxy | Jellyfin          | alleen labadres; later alleen vanaf edge01  |
| TCP   | `10.20.27.132:9000` | docker-proxy | Authentik         | alleen labadres; later alleen vanaf edge01  |

### game01 (10.20.27.133)

| Proto | Adres:poort  | Proces | Beoordeling                          |
| ----- | ------------ | ------ | ------------------------------------ |
| TCP   | `0.0.0.0:22` | sshd   | beheer; nodig                        |
| TCP   | `[::]:22`    | sshd   | idem via IPv6                        |

### Bevindingen

- **Minimale baseline:** op alle drie VM's luistert alleen `sshd`. Geen mailserver, geen `rpcbind`, geen desktopdiensten, geen open UDP-poorten. Dat bevestigt de keuze "alleen SSH server + standard system utilities" bij de installatie.
- **Tijdsynchronisatie luistert niet:** `systemd-timesyncd` is alleen een client; die opent geen poort.
- **Docker-poorten op media01 correct gebonden:** alle vier op `10.20.27.132`, niet op `0.0.0.0`. Geen databasepoort (PostgreSQL van Authentik blijft in het interne Docker-netwerk), geen Jellyfin-discovery (`7359/udp`) of DLNA (`1900/udp`).
- **`sshd` luistert op alle adressen** (`0.0.0.0` en `[::]`). Na de installatie van Tailscale luistert SSH dus ook op het Tailscale-adres. Beperken gebeurt met de firewall (fase 4) en de Tailscale-policy (fase 5), niet door `sshd` te binden.
- **Let op met Docker en de firewall:** een gepubliceerde Docker-poort wordt al in `prerouting` omgeleid (DNAT) naar de container. Een gewone regel in de `input`-keten ziet dat verkeer niet. Daarom filteren we die poorten in een eigen keten vóór Docker (ADR-B1-01, `docs/plan-blok1.md`). Binden op het labadres alleen is dus nog geen toegangscontrole: iedereen in `10.20.0.0/16` kan nu nog rechtstreeks naar `:8081`, `:8082`, `:8096` en `:9000`.

## Verwachte toestand na blok 1

Ter controle bij meting 2. Afwijkingen moeten verklaard worden.

| VM      | Poort                                  | Proces / dienst      | Gebonden op                    | Bereikbaar voor (firewall)              |
| ------- | -------------------------------------- | -------------------- | ------------------------------ | --------------------------------------- |
| alle    | 22/tcp                                 | sshd                 | alle adressen                  | beheer (lab) + `group:it-admins` (tailnet) |
| alle    | 41641/udp                              | tailscaled           | alle adressen                  | Tailscale (WireGuard)                   |
| edge01  | 80/tcp                                 | Traefik `web-lan`    | `10.20.27.131`                 | iedereen in het lab                     |
| edge01  | 80/tcp                                 | Traefik `web-ts`     | Tailscale-IP edge01            | tailnet-leden                           |
| edge01  | 53/udp + 53/tcp                        | CoreDNS              | `10.20.27.131` + Tailscale-IP  | lab + tailnet                           |
| media01 | 8081, 8082, 8096, 9000/tcp             | docker-proxy         | `10.20.27.132`                 | alleen `10.20.27.131` (edge01)          |
| game01  | 8080/tcp                               | nginx (wereldkaart)  | `10.20.27.133`                 | alleen `10.20.27.131` (edge01)          |
| game01  | 25565/tcp                              | Minecraft            | `10.20.27.133` + Tailscale-IP  | lab + `group:minecraft`                 |
| game01  | 25575/tcp (RCON)                       | -                    | **luistert niet** (RCON uit)   | -                                       |

## Meting 2: na de installatie

Nog uit te voeren (fase 10), met dezelfde opdracht op alle drie VM's.
