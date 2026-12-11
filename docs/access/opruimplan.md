# Opruimplan na de beoordeling

Wat na de opdracht verwijderd of ingetrokken wordt, door wie, en hoe je controleert dat het weg is. De opdracht vraagt dit expliciet voor Tailscale-nodes, testdevices en tijdelijke rechten (sectie 6.4).

**Pas uitvoeren na de verdediging en na bevestiging van de docent.** Tot dan blijven test- en docentaccounts nodig voor tests en demo.

```mermaid
flowchart TD
    S([Beoordeling afgerond]) --> A["1. Toegang van anderen intrekken<br/>docent, testaccounts, kandidaten"]
    A --> B["2. Netwerktoegang<br/>Tailscale-toestellen en -gebruikers"]
    B --> C["3. Sleutels en secrets<br/>deploy keys, SSH-sleutels, .env"]
    C --> D["4. Infrastructuur<br/>VM's, snapshots (in overleg)"]
    D --> E["5. Repo<br/>archiveren, collaborators weg"]
    E --> F([Controle + notitie in proceslog])
```

## 1. Accounts

| Wat | Waar | Hoe | Controle |
|---|---|---|---|
| `docent` | Authentik | Map -> Gebruikers -> deactiveren, daarna verwijderen | niet meer in gebruikerslijst |
| `docent` | edge01, media01, game01 | `sudo deluser --remove-home docent` | `getent passwd docent` geeft niets |
| `test-pending`, `test-playtester`, `test-media`, `test-map`, `test-admin` | Authentik | verwijderen | gebruikerslijst |
| `kandidaat1`, `kandidaat2`, latere kandidaten | Authentik | verwijderen | gebruikerslijst |
| Openstaande uitnodigingen | Authentik -> Map -> Uitnodigingen | allemaal verwijderen | lijst leeg |
| Lokale Jellyfin-gebruikers (buiten break-glass) | Jellyfin -> Dashboard -> Gebruikers | verwijderen | - |
| Minecraft-whitelist (testspelers) | game01 | `sudo machinectl shell dockersvc@ /bin/bash -lc 'docker exec --user 1000 minecraft mc-send-to-console whitelist remove JavaNaam'` per speler | `... whitelist list`: leeg of alleen team |

## 2. Netwerk (Tailscale)

| Wat | Hoe | Controle |
|---|---|---|
| Testtoestellen en tijdelijke gebruikers | Tailscale-beheer -> Machines / Users -> verwijderen | niet meer in de lijst |
| VM-nodes edge01, media01, game01 | uit het tailnet verwijderen als de VM's weg gaan | - |
| Docent | uit het tailnet verwijderen | - |
| Teamtoestellen (laptops Ewoud en Kyell, teamaccount) | Machines -> verwijderen; daarna het tailnet zelf verwijderen of het wachtwoord van het teamaccount wijzigen | `tailscale status` op een VM toont geen teamtoestellen meer |

## 3. Sleutels en secrets

| Wat | Waar | Hoe |
|---|---|---|
| Deploy keys `edge01`, `media01`, `game01` | GitHub -> repo -> Settings -> Deploy keys | verwijderen |
| SSH-sleutels van teamleden | `~/.ssh/authorized_keys` op de VM's | verwijderen (of VM's weg) |
| `.env` met database-wachtwoord en secret key | media01 | mee weg met de VM; nooit in Git geweest |
| `private/docent-inloggegevens.md` | eigen pc | verwijderen |
| Wachtwoorden in Bitwarden | wachtwoordmanager | archiveren of verwijderen |
| TOTP-items "PixelPeak ..." | authenticator-app | verwijderen |

## 4. Infrastructuur (in overleg met de docent)

| Wat | Hoe |
|---|---|
| Snapshots | Proxmox -> VM -> Snapshots -> verwijderen |
| Oude rootful Docker-data op media01 (volumes van vóór rootless, `/var/lib/docker`) | na enkele dagen zonder problemen: `sudo rm -rf /var/lib/docker /var/lib/containerd`; controle: rootless stack draait nog (`docker compose ps` als `dockersvc`) |
| VM's | alleen als de docent dat vraagt; Proxmox-host zelf niet aanpassen |

## 5. Repository

| Wat | Hoe |
|---|---|
| Docent als collaborator | GitHub -> Settings -> Collaborators -> verwijderen (of laten tot punten bekend zijn) |
| Repo | archiveren (alleen-lezen), niet verwijderen: bewijs van het proces |

## Afsluiten

- Datum en uitvoerder noteren in `docs/process-log.md`.
- Controleren dat er geen secrets in de Git-geschiedenis staan (`git log -p` doorzoeken op wachtwoorden/tokens).
