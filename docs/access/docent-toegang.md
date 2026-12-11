# Toegang voor de docent

Dit document beschrijft **waar** de docent kan inloggen, **met welk account** en **hoe** hij de inloggegevens krijgt.

> Er staan bewust **geen wachtwoorden, sleutels, tokens of uitnodigingslinks** in dit bestand. Volgens sectie 10 van de opdracht horen die niet in Git of in het dossier. Inloggegevens worden apart en eenmalig bezorgd (zie onderaan).

Laatst bijgewerkt: 2026-12-11

## Overzicht

| Onderdeel              | Adres                                                   | Account voor docent                                     | Gegevens via                                      | Status                  |
| ---------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------- | ----------------------- |
| GitHub-repo            | https://github.com/kyell182/pixelpeak-enterprise-group4 | eigen GitHub-account docent (collaborator, leesrechten) | uitnodiging via GitHub                            | gedaan            |
| Proxmox                | https://10.20.27.5:8006                                 | bestaand docentaccount                                  | -                                                 | door docent beheerd     |
| edge01 (SSH)           | `ssh <gebruiker>@10.20.27.131`                          | `docent` (sudo)                                         | publieke ed25519-sleutel docent (SSH met wachtwoord uit sinds 2026-12-11; wachtwoord voor `sudo` en console via Toledo) | aangemaakt (2026-12-04) |
| media01 (SSH)          | `ssh <gebruiker>@10.20.27.132`                          | `docent` (sudo)                                         | idem                                              | aangemaakt (2026-12-05) |
| game01 (SSH)           | `ssh <gebruiker>@10.20.27.133`                          | `docent` (sudo)                                         | idem                                              | account `docent` + sleutel aangemaakt (2026-12-08) |
| Authentik (beheer) | http://auth.pixelpeak.test (voorlopig http://10.20.27.132:9000) | `docent`, lid van `pp-it-admins` | wachtwoord apart via Toledo, eigen TOTP bij eerste login | aangemaakt (2026-12-05) |
| Jellyfin (break-glass) | http://jellyfin.pixelpeak.test                          | lokaal noodaccount                                      | alleen op vraag                                   | nog te doen             |
| Traefik-dashboard      | (beveiligd, zie `docs/access/reverse-proxy.md`)         | via Authentik, `pp-it-admins`                           | -                                                 | nog te doen             |
| Tailscale (tailnet)    | https://login.tailscale.com                             | uitnodiging voor eigen Tailscale-account                | uitnodiging via Tailscale                         | nog te doen             |
| Jellyfin (gebruiker) | http://jellyfin.pixelpeak.test | login via Authentik (OIDC); docent tijdelijk ook in `pp-media-users` of via `test-media` | - | werkt via Authentik (OIDC), JEL-01/02 PASS (2026-12-08) |
| Wereldkaart | http://map.pixelpeak.test | via Authentik; `pp-it-admins` mag de kaart zien (zie matrix) | - | wacht op wereldkaart + Traefik |
| Minecraft (game01) | `game01` via Tailscale, TCP/25565 | eigen Minecraft-account (Java) op de whitelist **en** Tailscale-toestel in de Minecraft-groep | docent bezorgt Minecraft-gebruikersnaam | wacht op Minecraft + Tailscale (blok 1) |

## Testidentiteiten in Authentik

Voor de demonstratie en de acceptatietests (sectie 6.6):

| Gebruiker         | Groep(en)            | Doel                                            |
| ----------------- | -------------------- | ----------------------------------------------- |
| `test-pending`    | `pp-pending-players` | pending zonder rechten (IAM-05)                 |
| `test-playtester` | `pp-playtesters`     | Minecraft, geen Jellyfin/kaart (JEL-02, MAP-02) |
| `test-media`      | `pp-media-users`     | Jellyfin (JEL-01)                               |
| `test-map`        | `pp-map-viewers`     | wereldkaart (MAP-01)                            |
| `test-admin`      | `pp-it-admins`       | adminapp met TOTP (IAM-01)                      |

Wachtwoorden van testaccounts: op vraag, op dezelfde manier als hieronder.

## Hoe de docent de inloggegevens krijgt

De concrete inloggegevens worden **apart ingediend via Toledo**, in een afzonderlijk bestand dat niet in deze repo staat (lokaal in de genegeerde map `private/`).

1. **SSH:** bij voorkeur stuurt de docent zijn **publieke** SSH-sleutel (`.pub`). Dan is er geen wachtwoord nodig. Anders: een tijdelijk wachtwoord dat bij de eerste login meteen verloopt (`chage -d 0`).
2. **Wachtwoorden** (Authentik, testaccounts, break-glass): via een **Bitwarden Send** met vervaldatum en maximaal één keer bekijken. Nooit via gewone mail, chat of in dit bestand.
3. **TOTP:** de docent stelt zijn eigen TOTP in bij de eerste login. Er worden geen QR-codes of seeds gedeeld.

## Afspraak met de docent (2026-12-04)

- De docent krijgt een account `docent` (met sudo) op de VM's.
- Op vraag van de docent: een **eenvoudig wachtwoord**, zonder verplichte wijziging bij de eerste login (geen `chage -d 0`).
- Het wachtwoord staat niet in deze repo; het wordt apart bezorgd bij de indiening via Toledo.
- Bewust aanvaard risico: zwakker wachtwoord op een beheeraccount. Beperkt doordat SSH-login met wachtwoord wordt uitgeschakeld zodra alle teamleden met een sleutel werken; dan heeft de docent een SSH-sleutel nodig of logt hij in via de Proxmox-console.
- **Sinds 2026-12-11 uitgevoerd** op alle drie de VM's (`PasswordAuthentication no`, uitleg 05 stap 8). De docent logt in met zijn ed25519-sleutel; het wachtwoord werkt nog voor `sudo` en de Proxmox-console.

## Intrekken na de beoordeling

Volledig overzicht: [`opruimplan.md`](opruimplan.md).

| Onderdeel | Actie                                            |
| --------- | ------------------------------------------------ |
| SSH       | `sudo deluser --remove-home docent` op elke VM   |
| Authentik | account deactiveren, sessies beëindigen          |
| Tailscale | toestel en gebruiker uit het tailnet verwijderen |
| Minecraft | `sudo machinectl shell dockersvc@ /bin/bash -lc 'docker exec --user 1000 minecraft mc-send-to-console whitelist remove JavaNaam'` op game01 (rootless) |
| GitHub    | collaborator verwijderen (of repo archiveren)    |

## Open vragen aan de docent

- Heeft u toegang nodig tot de VM's en Authentik, of volstaan de repo en de live demo?
- Op welk GitHub-account mogen we u toevoegen?
- ~~Wilt u een publieke SSH-sleutel bezorgen?~~ Ontvangen (ed25519, 2026-12-07), toegevoegd op edge01, media01 en game01.
- Heeft u een Minecraft Java-account, en wat is de gebruikersnaam (voor de whitelist)? Zo niet: demonstratie met het account van een teamlid.
