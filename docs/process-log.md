# Proceslog

## 2026-12-03

- Repo aangemaakt met structuur uit de opdracht (Kyell).
  - Probleem: bash-commando's werkten niet in PowerShell, PowerShell-versie gebruikt.
- Proxmox-host staat op 10.20.27.5/24, buiten ons blok. Nagevraagd bij docent: blijft zo.
- IP-plan opgesteld, adressen .130-.133 gepingd: allemaal vrij.
- Gateway en DNS zijn allebei 10.20.0.1.
- edge01: Debian 13 geinstalleerd (tekstinstaller, geen desktop).
- Beslissing: edge01 is geen router. media01 en game01 gebruiken ook 10.20.0.1 als gateway.

- edge01: vast IP 10.20.27.131/16 ingesteld, SSH vanaf beheer-pc werkt.
- Incident: `apt update` faalde met "Temporary failure resolving".
  - Controle: ping 10.20.0.1 en 1.1.1.1 OK → netwerk werkt, probleem ligt bij DNS.
  - `/etc/resolv.conf` bevatte geen nameserver (restant van DHCP bij installatie).
  - Oorzaak: `dns-nameservers` in /etc/network/interfaces werkt alleen met het pakket resolvconf, dat niet geïnstalleerd is.
  - Oplossing: `nameserver 10.20.0.1` rechtstreeks in /etc/resolv.conf gezet.
  - Postcheck: ping debian.org OK, apt update OK, tijd gesynchroniseerd, blijft na reboot.
  - Les voor media01/game01: na het vaste IP meteen /etc/resolv.conf controleren.

## 2026-12-04

- edge01: Docker Engine 29.10.1 + Compose v5.8.1 geinstalleerd via officiele Docker-repo (uitleg 06).
- Uitnodigingspagina (HTML/CSS + gedragsregels) en compose-dienst `join-page` gemaakt (uitleg 07).
- Compose-diensten voorbereid voor Jellyfin 10.11.11 (uitleg 08) en Authentik 2026.8.3 + PostgreSQL 17 (uitleg 09).
  - Beslissing: geen Redis (niet meer nodig sinds Authentik 2025.10), geen Docker-socket bij de worker, database in intern netwerk zonder poort.
- Repo op de VM's met een read-only deploy key per VM (uitleg 10).
  - Probleem: `Permission denied (publickey)` op edge01. Oorzaak: `~/.ssh/config` ontbrak. Opgelost en als valkuil gedocumenteerd.
- Fout: `docker compose up` van media01 per ongeluk op edge01 gestart.
  - Resultaat: "cannot assign requested address" voor 10.20.27.132, er startte niets.
  - Opgeruimd met `docker compose down -v` en `docker image prune -a`.
  - Les: compose alleen starten in de map met de naam van de VM (prompt nakijken).
- Accounts voor collega en docent aangemaakt. Afspraak met docent over zijn account vastgelegd (docs/access/docent-toegang.md).
- media01 aangemaakt (VM 101, 10.20.27.132/16), baseline zoals edge01 (uitleg 11), repo gecloned, `.env` aangemaakt (niet in Git).
- `join-page` draait op media01: 200 OK op media01 en vanaf edge01, poort alleen op het labadres.
  - Nog open: Traefik-route en firewall (WEB-01, WEB-02).

## 2026-12-05

- Ewoud: eerste login op edge01 en media01, eigen wachtwoord gekozen (tijdelijk wachtwoord verplicht gewijzigd), eigen Ed25519-sleutel geplaatst.
  - Controle: `ssh edge01 "hostname; id"` en idem media01: inloggen zonder VM-wachtwoord, lid van `sudo`.
  - Opgemerkt: gebruikersnaam `Ewoud` met hoofdletter. De Debian-installer weigert dat. Bij game01 het account achteraf aanmaken zodat het op alle VM's gelijk is.
- Plan blok 1 opgesteld (`docs/plan-blok1.md`).
  - Beslissing: Traefik en DNS komen vroeg (na game01), omdat blok 2 de hostnames `*.pixelpeak.test` nodig heeft voor Authentik en Jellyfin-OIDC.

## Nog te doen

- SSH-login met wachtwoord uitschakelen (alle teamleden werken nu met een sleutel. Wacht nog op de docent).
- ~~Docent: vragen of hij een SSH-sleutel bezorgt of de Proxmox-console gebruikt.~~ Opgelost 2026-12-07: ed25519-sleutel ontvangen en geplaatst.
- game01 (VM + netwerk klaar op 2026-12-07. Baseline, accounts, Docker en repo nog te doen), Traefik, DNS, firewall en Tailscale (Ewoud, zie `docs/plan-blok1.md`).

## 2026-12-05

- Jellyfin 10.11.11 gestart op media01. Testmedia (66,3 MiB) in `/srv/media/films`.
  - Eerste opstart duurde ~1 minuut ("Server is loading"). Geen fout, database werd aangemaakt.
- Wizard: break-glassaccount `breakglass-admin` (wachtwoord in wachtwoordmanager), library Films, externe verbindingen toegestaan (nodig omdat Traefik op edge01 een ander toestel is).
- Afspelen in de browser: direct play, geen transcoding. Bewijs in `docs/testing/bewijs/`.
- Authentik 2026.8.3 gestart (server, worker, PostgreSQL 17): alle drie healthy, database niet gepubliceerd (geen 5432 op de host).
- Initial setup: rechtstreeks `/if/flow/initial-setup/` gaf "Aanvraag is geweigerd". Via het hoofdadres `http://10.20.27.132:9000/` lukte het wel.
  - `akadmin` ingesteld (fictief e-mailadres, sterk wachtwoord in wachtwoordmanager) als break-glassaccount van Authentik.
  - Beslissing: Base URL voorlopig `http://10.20.27.132:9000`, omdat `auth.pixelpeak.test` pas werkt met Traefik + DNS.
  - To-do: Base URL naar `http://auth.pixelpeak.test` zodra Traefik werkt, voor OIDC.
- Authentik: 5 `pp-`groepen (alleen `pp-it-admins` superuser), beheeraccounts `kyell` (met TOTP), `ewoud` en `docent` in `pp-it-admins`, en 5 testgebruikers (elk in één groep).
  - Geen herstellinks mogelijk: geen recovery flow (vraagt e-mail). Daarom tijdelijk wachtwoord + zelf wijzigen.
- Enrollment flow `pp-enrollment` gebouwd: pp-invitations (10), pp-enrollment-prompt (20), pp-enrollment-write met groep pp-pending-players (30), pp-enrollment-login (40).
  - Geen "Example"-blueprints in deze versie. Flow zelf opgebouwd. Eigen prompts voor username/name/email (de default-user-settings-prompts vullen zich met de ingelogde gebruiker).
  - Valkuil: bij de promptfase eerst alle 15 velden geselecteerd met », gecorrigeerd naar 5.
- IAM-03 PASS: `kandidaat1` via eenmalige uitnodiging geregistreerd, komt in `pp-pending-players`. Uitnodiging daarna verdwenen.
- IAM-05 (deel 1) PASS: `kandidaat1` (pending) ziet geen toepassingen en geen beheer.
- Bevinding bij IAM-04: flow `pp-enrollment` stond op Authenticatie "Geen vereiste" i.p.v. "Require no authentication". Een ingelogde gebruiker kon de flow nog starten. Aangepast. IAM-04 opnieuw te testen in een schone sessie.
- IAM-04 PASS in schone sessie: geen uitnodiging, ongeldig token en hergebruik worden geweigerd. Verlopen-test volgt later bewust.
  - Open punt: ingelogde gebruiker krijgt de uitnodigingsweigering i.p.v. "flow niet van toepassing". Geen account aangemaakt, verder te onderzoeken.
- Open punt opgelost: oorzaak = authenticatievereiste niet bewaard ("Geen vereiste"). Na correct bewaren: ingelogde gebruiker krijgt "Flow is niet van toepassing op de huidige gebruiker". Les: wijzigingen controleren en negatieve tests herhalen.
  - Postcheck: niet-ingelogd zonder token en met ongeldig token nog steeds geweigerd (ongeldige uitnodiging).
- IAM-06 (Authentik-deel) PASS: goedkeuren (pending -> playtesters) en offboarden (groepen weg + deactiveren) met audit-events. Deactiveren beëindigt de bestaande Authentik-sessie automatisch, nieuwe login geweigerd.
  - Beheerder-e-mail in Authentik veranderd naar fictief `kyell@pixelpeak.test` (privacy in audit-screenshots).
  - Bevinding: prompt `pp-enrollment-field-email` had veldnaam `Email` (hoofdletter) -> e-mailadres niet opgeslagen. Aangepast naar `email`. Bevestigd met `kandidaat2` (e-mail correct opgeslagen).
  - Nog te doen: Tailscale-groep + whitelist (blok 1), bestaande Jellyfin-sessie na deactivatie (na OIDC).
- IAM-04 verlopen uitnodiging PASS: geopend na vervaltijd -> geweigerd. IAM-04 nu volledig (geen, ongeldig, hergebruikt, verlopen, ingelogd).

### 2026-12-05 - Contactsectie op de uitnodigingspagina

- De uitnodigingspagina zei "vraag een uitnodiging aan bij je contactpersoon", maar gaf geen manier om dat te doen.
- Toegevoegd: sectie `#contact` met het fictieve adres `it@pixelpeak.test` (het domein `.test` is gereserveerd en bestaat niet echt. De labo-omgeving heeft geen mailserver).
- De pagina vraagt om naam en gewenste toegang, en waarschuwt dat het IT-team nooit om een wachtwoord of TOTP-code vraagt (tegen phishing).
- Hoofd-README herschreven als startpagina van de repo.

### 2026-12-07 - SSH-sleutel docent

- De docent bezorgde zijn publieke ed25519-sleutel.
- Toegevoegd aan `/home/docent/.ssh/authorized_keys` op edge01 en media01 (game01 volgt bij aanmaak). Uitleg: `docs/uitleg/05-ssh-sleutels.md`, stap 7.
- De sleutel zelf staat niet in de repo.

### 2026-12-07 - game01: VM, Debian en netwerk (Ewoud)

- Proxmox-precheck vooraf (2026-12-05): VM-ID 102 vrij, 14 GiB RAM zonder swap, ZFS-pool ±65 GB (niet 75 GB) met 55,6 GB vrij. Na game01: 10 + 28 + 12 = 50 GB virtuele disk. Als alle disks volledig vol zouden staan, blijft er ±14,5 GB vrij. Daarom Discard aan op de disk van game01 (vrijgegeven blokken gaan terug naar ZFS). Uitwerken in `docs/architecture/resource-budget.md` (PVE-01).
- game01 aangemaakt: VM 102, 2 vCPU, 3584 MB (ballooning uit), 12 GB op `local-zfs`, VirtIO op `vmbr0`. Debian 13.8 (netinst 13.7, bijgewerkt tijdens installatie), alleen SSH server + standard system utilities.
  - Installeraccount `admintmp` (tijdelijk): de Debian-installer weigert hoofdletters, en het teamaccount heet `Ewoud`. `admintmp` wordt verwijderd zodra `Ewoud` werkt.
  - Bij de softwarekeuze stonden "Debian desktop environment" en "GNOME" standaard aangevinkt. Uitgevinkt. Controle: `dpkg -l task-desktop task-gnome-desktop gdm3 gnome-shell | grep ^ii` gaf niets, `gdm3` inactive.
  - Bevinding: `systemctl get-default` geeft `graphical.target`, ook op edge01. Dat is de Debian-standaard en betekent niet dat er een desktop is. Uitleg 03 verduidelijkt.
- Vast IP: `10.20.27.133/16`, gateway `10.20.0.1` in `/etc/network/interfaces` (`auto` i.p.v. `allow-hotplug`). Vooraf gepingd: adres vrij.
- Incident: na de reboot werkte DNS niet (`Temporary failure in name resolution`), ping naar 10.20.0.1 wel.
  - `/etc/resolv.conf` bevatte alleen de kop `# Generated by dhcpcd`, geen nameserver, hoewel `nameserver 10.20.0.1` vóór de reboot was ingesteld.
  - Hypothese: de nameserver was geschreven terwijl de DHCP-client nog actief was. Bij de reboot gaf `dhcpcd` het DHCP-adres vrij en herschreef `resolv.conf` zonder nameserver.
  - Controle: `pgrep -a dhcpcd` na de reboot gaf niets (geen DHCP-client meer, interface is statisch).
  - Oplossing: `nameserver 10.20.0.1` opnieuw in `/etc/resolv.conf`.
  - Postcheck: tweede reboot -> bestand ongewijzigd, `ping debian.org` OK.
  - Les (aanvulling op het edge01-incident): eerst de interface statisch maken en herstarten, daarna `resolv.conf` instellen, en altijd controleren na een reboot.

### 2026-12-08 - Account kyell op game01

- Account `kyell` aangemaakt door Ewoud. Eerste login met tijdelijk wachtwoord, verplicht gewijzigd.
- Controle (Kyell): `hostname; whoami; id` -> game01, kyell, groep `sudo`. `sudo -l` -> `(ALL : ALL) ALL`. `chage -l` -> wachtwoord gewijzigd op 2026-12-08. Thuismap `drwx------`, shell `/bin/bash`.
- Eigen ed25519-sleutel geplaatst (uitleg 05, stap 3).
- Deploy key `game01` (read-only): sleutel gemaakt door Ewoud op game01, in GitHub gezet door Kyell (repo-eigenaar).
- Account `docent` bestaat nog niet op game01 (`getent passwd docent` gaf niets).

### 2026-12-08 - Listener-inventaris media01 en incident DHCP-client

- `sudo ss -tulpn` op media01 -> `docs/network/listeners.md`. Docker-poorten (8081, 8082, 8096, 9000) alleen op `10.20.27.132`, geen 5432: zoals ontworpen.
- Incident: `dhcpcd` luisterde nog op UDP 68/546. `ens18` had een tweede adres `10.20.247.103/16` (niet in het IP-plan).
  - Diagnose: `/etc/network/interfaces` correct (static). Geen `dhcpcd.service`. `/etc/resolv.conf` "Generated by dhcpcd from ens18.dhcp".
  - Oorzaak: achtergebleven DHCP-proces van de installatie. media01 niet herstart sinds het vaste IP.
  - Oplossing: `sudo dhcpcd -k ens18`, `/etc/resolv.conf` opnieuw geschreven. Volledig opgelost pas na een herstart van media01 (ifupdown start dan alleen de statische config).
  - Postcheck na herstart: alleen `10.20.27.132/16`, default route OK, geen dhcpcd, `ping debian.org` OK.
  - Les: na het vaste IP altijd herstarten en `pgrep -a dhcpcd` + `ip -br a` controleren. Zelfde oorzaak als het DNS-incident op game01. edge01 nakijken.
  - edge01 nagekeken: geen `dhcpcd`, alleen `10.20.27.131/16` (+ link-local), `resolv.conf` alleen `nameserver 10.20.0.1` -> OK.

### 2026-12-08 - SSO-plugin Jellyfin goedgekeurd

- Opdracht noemt geen plugin of versie, alleen "goedgekeurd door de docent".
- Onderzoek: 9p4/jellyfin-plugin-sso is gearchiveerd. Meerdere forks voor Jellyfin 10.11.
- Voorstel per mail aan de docent: `K0lin/jellyfin-plugin-sso` (gebouwd voor Jellyfin 10.11.11). Antwoord docent: vrije keuze, zolang het werkt.
- Beslissing: `K0lin/jellyfin-plugin-sso`, nieuwste 5.0.x-versie (5.1+ vereist Jellyfin 12.0), vastgezet bij de installatie (fase 5). Uitleg 08.

### 2026-12-08 - game01 afgewerkt, listeners en resourcebudget (Ewoud)

- game01: deploy key (read-only) + clone OK. Negatieve test `git push --dry-run` geweigerd ("marked as read only"). Account `docent` met de publieke sleutel van de docent: sudo, wachtwoord volgens afspraak (niet in Git), vingerafdruk gecontroleerd.
- Listenerinventaris meting 1 (`sudo ss -tulpn`, alle drie VM's): edge01 en game01 alleen `sshd`. media01 daarnaast 8081/8082/8096/9000 via `docker-proxy`, alleen op `10.20.27.132` (gemeten na de herstart van media01: geen `dhcpcd` meer, zie incident hierboven). Zie `docs/network/listeners.md`.
- Resourcebudget (PVE-01) gemeten op de host: 13 GiB RAM, 5,5 GiB beschikbaar met alle VM's actief, geen swap. ZFS ARC max 1,32 GiB. Pool 45,3 GiB vrij. Zie `docs/architecture/resource-budget.md`.
  - Correctie op 2026-12-07: de ZFS-pool is niet ±65 GB maar ±72 GiB (±77 GB). `pvesm status` toont voor `local-zfs` alleen `rpool/data` (61,5 GiB). Het besturingssysteem van Proxmox (`rpool/ROOT`, 9,4 GiB) zit er niet in. Gevonden met `zfs list`.
  - Risico's gedocumenteerd: RAM krap als alle VM's hun geheugen volledig gebruiken (geen swap -> OOM-killer op de host). Opslag onder 15 GB vrij als alle virtuele disks vol zouden lopen (thin provisioning). Maatregelen en drempels in het budgetdocument. Meting onder last volgt bij de Jellyfin- en Minecrafttests.

### 2026-12-08 - Repo naar gedeelde map op de VM's

- Probleem: Ewoud kon op edge01 niet pullen (`Permission denied (publickey)`). De repo en de deploy key stonden in `/home/kyell`, dus alleen kyell kon bijwerken.
- Beslissing: repo in `/opt/pixelpeak-enterprise-group4`, groep `pixelpeak` (kyell, Ewoud), eigen accounts. Deploy key van de VM in `/etc/pixelpeak/deploy_key` (root:pixelpeak, 640). Setgid + standaard-ACL. `core.sharedRepository=group`. Uitleg 10, stap 7.
- edge01: clone OK, rechten/ACL OK, pull als kyell OK.
- media01: groep `pixelpeak`, sleutel in `/etc/pixelpeak/`, clone in `/opt`, `.env` gekopieerd (root, 600, identiek met `diff`).
  - Containers overgezet: `docker compose down` in de oude map (zonder `-v`), `up -d` vanuit `/opt/pixelpeak-enterprise-group4/media01`. Compose-project blijft `media01` (naam van de map), dus dezelfde 4 volumes.
  - Postcheck: 6 containers `healthy`, join-page `200`, mount wijst naar `/opt`, geen nieuwe volumes.
- Commando's in de uitleg (07, 08, 09, 11, 15), `media01/README.md` en de hoofd-README aangepast naar `/opt/pixelpeak-enterprise-group4`. `.env` voortaan met `sudo` (root, 600).
- edge01: geen containers van ons (Traefik/DNS volgen door Ewoud, meteen vanuit `/opt`).
- Nog te doen: oude kopieën en persoonlijke kopie van de deploy key opruimen (edge01, media01). Ewoud: pull testen met eigen account. game01 verhuizen naar `/opt`.

### 2026-12-08 - SSO-plugin in Jellyfin geïnstalleerd

- Repository `SSO-Auth (K0lin)` toegevoegd, `SSO Authentication` 5.0.0.0 geïnstalleerd (5.1+ vereist Jellyfin 12), Jellyfin herstart.
- Controle: My Plugins -> status Active, versie 5.0.0.0. Bewijs: `2026-12-08-jellyfin-sso-plugin.png`.
- Configuratie (OIDC) volgt na Traefik + DNS. Uitleg 08.

### 2026-12-08 - Minecraft op game01 (Ewoud)

- Repo op game01 verhuisd naar de gedeelde map `/opt/pixelpeak-enterprise-group4` volgens uitleg 10 stap 7 (groep `pixelpeak`, sleutel `/etc/pixelpeak/deploy_key`). Controle: `drwxrwsr-x+ root pixelpeak`, `default:group:pixelpeak:rwx`, pull als Ewoud OK, push geweigerd.
- Versies vastgelegd: `itzg/minecraft-server:2026.12.0-java25`, Minecraft 26.3 (nieuwste release volgens Mojang). Compose: vanilla, max. 5 spelers, heap 2 GB, `mem_limit` 2,5 GB, view/simulation distance 6/4, online-mode, whitelist (uit `.env`, `SYNCHRONIZE`), RCON uit, console via pipe, poort alleen `10.20.27.133:25565`. Uitleg: `docs/uitleg/17-minecraft.md`.
- Incident: eerste start mislukte met `Could not resolve user from Playerdb` en `exited with code 2 (restarting)`.
  - Oorzaak: de naam in `WHITELIST` was geen bestaand Java-profiel. Het image zoekt bij elke start de UUID van elke naam op en stopt als dat niet lukt (fail-closed). `restart: unless-stopped` gaf een herstartlus.
  - Oplossing: container gestopt, juiste Java-profielnaam in `.env`, opnieuw gestart.
  - Postcheck: `(healthy)`, alleen `10.20.27.133:25565` luistert (geen 25575), `server.properties` correct (`enable-rcon=false`, whitelist + enforce, online-mode, 5 spelers, 6/4), `mc-monitor`: `version=26.3 online=0 max=5`, 680 MiB / 2,5 GiB.
  - Les: whitelistnamen vooraf controleren (`api.mojang.com/users/profiles/minecraft/<naam>`). Namen zelf staan niet in Git of in deze log.

- Beslissing (2026-12-08): whitelist niet meer via `WHITELIST` in `.env` + `SYNCHRONIZE`, maar live in `/data/whitelist.json` via de serverconsole (`mc-send-to-console whitelist add|remove`). Reden: toevoegen zonder herstart, en een ongeldige naam (bv. een Bedrock-/Xbox-gamertag met spaties) liet de server met de oude werkwijze in een herstartlus gaan. `.env` is op game01 niet meer nodig.

- Tests fase 6 (lokaal, 2026-12-08): eigen join OK. Tweede speler (echt Java-account, via de school-VPN, in het lab gezien als `10.21.2.100`) geweigerd met `You are not white-listed`. Live `whitelist add` -> meteen binnen zonder herstart. Live `whitelist remove` -> meteen gekickt door `enforce-whitelist`. Wereld en `whitelist.json` blijven na `docker compose restart`. Fout onderweg: `mc-send-to-console` werkt alleen met `docker exec --user 1000` (anders `Exec needs to be run with user ID 1000` en gebeurt er niets). Tailscale-deel (VPN-02, VPN-03, MC-02) volgt in fase 5.

### 2026-12-08 - Rootless Docker op media01

- Keuze "zo veilig mogelijk": Docker-daemon als dienstaccount `dockersvc` (rootless) i.p.v. root. Proef op media01. edge01/game01 beslist Ewoud. Uitleg 18.
- Fase 1: pakketten, `dockersvc` (subuid 296608:65536), linger, cgroup-delegatie, rootless daemon. Tests: `name=rootless`, cgroup v2, limieten OK.
- Fase 2-3: volumes (authentik-db, authentik-data, jellyfin-config) met tar uit rootful gehaald en in rootless teruggezet. `.env` naar `dockersvc` (600). 6 containers draaien rootless, rootful leeg, join-page 200.
- Bevinding: bron-IP ging verloren (`RemoteAddr 172.18.0.1` vanaf edge01).
  - Oorzaak 1: override (slirp4netns) niet actief, daemon niet herstart na setuptool (`port-driver=builtin`).
  - Oorzaak 2: userland-proxy vervangt het bron-IP.
  - Fix: `br_netfilter` laden (persistent), `{"userland-proxy": false}` in `~dockersvc/.config/docker/daemon.json`, daemon herstart, containers opnieuw aangemaakt.
  - Postcheck: `port-driver=slirp4netns`, vanaf edge01 `RemoteAddr 10.20.27.131` -> OK.
- Nog te doen: browsercontrole data, `ss -tlnp`, fase 4 (rootful uitschakelen), fase 5 (hardening per container), back-ups in `/var/tmp/pp-migratie` verwijderen.

### 2026-12-08 - Traefik op edge01 en bronadres via de school-VPN (Ewoud)

- Traefik `v3.8.1` gestart vanuit `/opt/pixelpeak-enterprise-group4/edge01`: `(healthy)`, alleen `10.20.27.131:80`. Tests via IP met `curl -H "Host: ..."`: `join.pixelpeak.test` -> `200` met de drie security headers (centraal op het entrypoint), onbekende host -> `404`, intern entrypoint `:8080` niet bereikbaar (`exit 7`). Accesslog toont router `join@file` en backend `http://10.20.27.132:8081`.
- Pull als Ewoud op edge01 faalde eerst (`.git/FETCH_HEAD: Permission denied`): Ewoud zat al in de groep `pixelpeak`, maar de sessie was ouder. Opgelost door opnieuw in te loggen. Persoonlijke deploy key in `~/.ssh` verwijderd.
- Bevinding: de beheer-pc bereikt het lab via de VPN van school (interface `wt0`, adres `100.78.180.75`), maar komt in het lab binnen als `10.21.2.100` (NAT door de VPN-server). Ook de tweede Minecraft-tester kwam van dat adres: alle gebruikers van de school-VPN delen het. Docker bewaart het echte bronadres (Traefik ziet `10.21.2.100`, geen `172.x`).
  - Gevolgen: firewallregels op bronadres onderscheiden geen gebruikers achter de school-VPN. Beheer-SSH moet `10.21.2.100` toelaten (anders lockout), de bescherming komt van de SSH-sleutels. De CoreDNS-view op `100.64.0.0/10` ziet school-VPN-gebruikers niet als tailnet. Overlap van Tailscale en de school-VPN (allebei `100.x`) op dezelfde pc nog te testen (fase 5).

### 2026-12-08 - Traefik: alle routes en forward auth (Ewoud)

- Routes toegevoegd in `edge01/traefik/dynamic/`: `auth` (-> `:9000`), `jellyfin` (-> `:8096`, `observability.accessLogs: false` omdat Jellyfin tokens in de URL zet), `admin` (-> `:8082`), `map` (-> game01 `:8080`), `dashboard` (`api@internal`). De laatste drie achter de middleware-ketting `protected`: eerst `X-authentik-*` van de client wissen (tegen spoofing), dan `forwardAuth` naar de embedded outpost van Authentik. Router `protected-outpost` (prioriteit 100) voor het pad `/outpost.goauthentik.io/`. Gebaseerd op workshop Ch10.
- Incident: `auth` en `jellyfin` gaven `502 Bad Gateway`.
  - Symptoom: `502` via Traefik. `join` werkte wel. Rechtstreeks vanaf edge01 naar `10.20.27.132:9000` en `:8096`: geen verbinding (`exit 7`).
  - Oorzaak: de containers op media01 waren aan het herstarten (werk van Kyell). Geen fout in Traefik: de accesslog toonde de juiste router en backend-URL.
  - Oplossing: wachten tot de containers `healthy` waren. Geen wijziging aan Traefik.
  - Postcheck: `auth` -> `302` naar de login, `jellyfin` -> `302` naar `/web/` (en geen regel in de accesslog, zoals bedoeld).
  - Les: bij een `502` eerst de backend rechtstreeks testen vanaf edge01. De accesslog zegt welke router en welke backend.
- Fail-closed bewezen: `admin`, `map` en `traefik` geven `404` met `X-Powered-By: authentik` (er is nog geen provider in Authentik). Ook met een valse `X-authentik-username`-header. Accesslog: router ingevuld, backend `"-"`: de backend kreeg niets.
- Waarschuwing `maxResponseBodySize is set to -1` bij elke beveiligde aanvraag -> `maxResponseBodySize: 1048576` in `forward-auth.yml`. Na `git pull` (live herladen) weg.
- Uitleg: `docs/uitleg/19-traefik.md`. Nog te doen: browsertest via naam (hosts-bestand tot CoreDNS), Jellyfin WebSocket (`101`), in Authentik Base URL + Known proxies in Jellyfin (Kyell), providers voor forward auth (fase 8).

### 2026-12-08 - Koppeling met Traefik (blok 2-kant)

- `server_tokens off` voor de join-page (`media01/join-page/nginx/security.conf`). Controle `Server: nginx` zonder versie.
- Jellyfin: `extra_hosts auth.pixelpeak.test:10.20.27.131` (controle `getent` in de container), Known proxies `10.20.27.131` (via `http://jellyfin.pixelpeak.test`).
- Authentik: embedded outpost `authentik_host: http://auth.pixelpeak.test`.
- Test client-IP via Traefik: login-event toont `10.21.2.100` (laptop) -> rootless + trusted proxy OK.
- Bevinding: laptop via VPN (`wt0`, `100.78.17.0`) krijgt rechtstreeks op 8096 geen HTTP-antwoord sinds rootless. edge01 wel. Niet opgelost: rechtstreekse toegang gaat dicht. Tijdelijke hosts-regel op de laptop tot CoreDNS klaar is.

### 2026-12-08 - Interne DNS met CoreDNS op edge01 (Ewoud)

- Voorcontrole: poort 53 vrij, `systemd-resolved` inactive, 1,0 GiB RAM beschikbaar. Image `coredns/coredns:1.15.0` (nieuwste, draait als gebruiker 65532, geen shell).
- Gebouwd: `edge01/dns/Corefile` en `edge01/dns/db.pixelpeak.test`, dienst `coredns` in `edge01/compose.yml` (poort alleen `10.20.27.131:53` UDP/TCP). Uitleg 20.
- Beslissingen:
  - Zonebestand (`file`) i.p.v. `hosts`-plugin: echte zone met SOA/NS, antwoorden *authoritative*, correct `NXDOMAIN`.
  - `acl`: alleen `10.20.0.0/16` (lab) en `10.21.0.0/16` (school-VPN). Geen open resolver. Tailscale-reeks volgt in fase 5.
  - `log` alleen voor `pixelpeak.test`. Internetnamen niet loggen (surfgedrag van clients is privacygevoelig).
  - De map `edge01/dns` mounten, niet de losse bestanden: na `git pull` ziet CoreDNS de nieuwe versie (`reload`).
  - VM's blijven `10.20.0.1` gebruiken. Jellyfin vindt `auth.pixelpeak.test` via `extra_hosts` (Kyell).
- Tests: webnamen -> `10.20.27.131`, `mc` -> `10.20.27.133`, flag `aa`, `NXDOMAIN` voor een onbestaande naam, TCP OK, `debian.org` doorgestuurd zonder logregel. Vanaf de beheer-pc OK (bron `10.21.2.100`). Negatief: vraag vanaf `172.18.0.1` (`dig -b`) -> `REFUSED`, ook voor internetnamen.
- Listeners edge01 na Traefik en CoreDNS: alleen `22` (sshd), `10.20.27.131:80` en `10.20.27.131:53` UDP/TCP. Zie `docs/network/listeners.md`.
- Browsertest via de naam (2026-12-08): op de beheer-pc een NRPT-regel `.pixelpeak.test` -> `10.20.27.131` (split DNS in Windows, geen hosts-bestand). `join` `200` met security headers en `Server: nginx` zonder versie, `auth` `302` naar de login, `jellyfin` `302`, `admin` `404` van Authentik (fail-closed). In de browser OK. CoreDNS-log: vragen van `10.21.2.100`. Traefik-log: `join@file`, `auth@file`, `admin@file`. WebSocket van Authentik (`/ws/client/`) gaat door Traefik.
- Nog te doen: NRPT-regel weghalen vóór fase 5. Split DNS via Tailscale (fase 5). Jellyfin-WebSocket (`101`) na een Jellyfin-account.

### 2026-12-08 - Rootless Docker op edge01

- Zelfde aanpak als media01 (uitleg 18), afgestemd met Ewoud. Geen data te migreren (alleen config uit de repo).
- Extra: `net.ipv4.ip_unprivileged_port_start=53` (poorten 53 en 80 als gewone gebruiker). `br_netfilter` en `userland-proxy: false` meteen ingesteld. Daemon expliciet herstart na de override -> `port-driver=slirp4netns` meteen goed.
- Overschakeling: rootful `down`, rootless `up -d`. Controle: join via Traefik `200`. 80/tcp, 53/tcp+udp door slirp4netns. DNS vanaf laptop OK. Traefik-toegangslog toont laptop-IP `10.21.2.100`.
- Root-Docker uitgeschakeld (3x disabled), `dockersvc` vergrendeld, herstarttest: Traefik healthy, CoreDNS up.
- Kort na de herstart `504`: media01 lag af (ook rechtstreeks edge01 -> media01:8081 geen antwoord). Toen media01 terug was: `200`. Oorzaak van de uitval van media01 nog na te gaan.
- Nog voor Ewoud: Traefik op het Tailscale-IP met rootless (startvolgorde t.o.v. `tailscaled`).

### 2026-12-08 - Incident: media01 harde stop (±22:20)

- Symptoom: Traefik gaf `504` voor `join.pixelpeak.test`. Ook edge01 rechtstreeks naar media01:8081 kreeg geen antwoord.
- `last -x`: opstart van 17:14 eindigt met `crash` (geen shutdown). Nieuwe opstart om 22:25.
- `sudo journalctl -b -1`: laatste regel 22:17:01 (cron), daarna niets: geen shutdown, geen kernelfout, geen OOM in de VM. Om 22:19 draaide media01 nog (Traefik-log: join `200`).
- Conclusie: de VM is van buitenaf gestopt (Proxmox: Stop/Reset, of de host doodde het KVM-proces). Te controleren: Proxmox Task History van VM 101 en het kernellog van de host (`oom`). Vermoeden: geheugentekort op de host (14 GiB, geen swap, ZFS-ARC. media01 is de grootste VM met 5,5 GB).
- Herstel: media01 opnieuw gestart. Rootless stack kwam vanzelf op. Join via Traefik weer `200`.
- Bijvangst (positief bewijs): `dockersvc : user NOT in sudoers` om 17:31: het dienstaccount kan geen sudo gebruiken.
- Oorzaak bevestigd (kernellog van de Proxmox-host): `22:21:37 Out of memory: Killed process 3101305 (kvm)`, cgroup `/qemu.slice/101.scope` (= media01), anon-rss 5 753 912 kB. De OOM-killer van de host heeft media01 gedood.
  - Proxmox Task History: geen Stop/Reset van VM 101 tussen 18:02 en 22:25. Om 22:25:21 `VM 101 - Start` (handmatig herstart). Bewijs: `2026-12-08-proxmox-task-history-media01.png`.
  - Host na herstart: `free -h` -> 10 GiB totaal, 9,3 GiB gebruikt, 1,6 GiB beschikbaar, geen swap. ZFS ARC 1,34 GiB (max 1,32 GiB).
  - Let op: Ewoud mat eerder vandaag 13 GiB totaal (`docs/architecture/resource-budget.md`). Het RAM van de host is dus verkleind (Proxmox-host zelf is van de docent).
  - Gevolg: 10,5 GiB toegewezen aan de VM's (ballooning uit) + ZFS ARC + Proxmox zelf > 10 GiB -> geheugenovercommit. De grootste VM (media01) wordt gedood.
  - Actie: docent vragen of het RAM van de host bewust verlaagd is. Met Ewoud het resourcebudget herzien (PVE-01). Niets aangepast op de host.
  - 22:35: melding met bewijs en vraag verstuurd naar de docent (bewust verlaagd? anders RAM van de VM's verkleinen). Wacht op antwoord.

### 2026-12-08 - Jellyfin OIDC via Authentik

- Authentik: application `jellyfin` + provider `pp-jellyfin-oidc` (confidential, strict redirect URI, binding alleen `pp-media-users`).
- Jellyfin SSO-plugin: provider `authentik`, Roles `pp-media-users`, Admin Roles leeg, alleen map Films, HTTPS-discovery uit (labo op http), endpoints wél gevalideerd. Uitleg 08.
- Probleem: login bleef op "Logging in...". F5 gaf `invalid_grant` (code hergebruikt, terecht geweigerd).
  - Diagnose: logs Jellyfin zonder fout, gebruiker niet aangemaakt. Browserconsole: `X-Frame-Options: deny` blokkeert het iframe van de plugin.
  - Oorzaak: `frameDeny: true` in de centrale `security-headers` van Traefik (entrypoint `web-lan`).
  - Oplossing: `customFrameOptionsValue: "SAMEORIGIN"` (clickjacking door andere sites blijft geblokkeerd). Live herladen door Traefik. Bestand van Ewoud: gemeld.
  - Postcheck: header `SAMEORIGIN`. Login als `test-media` werkt.
- JEL-01 PASS: `test-media` via OIDC ingelogd, alleen Films, afspelen OK. JEL-02 PASS: `test-playtester` door Authentik geweigerd ("Toestemming geweigerd"). Bewijs in `docs/testing/bewijs/`.

### 2026-12-08 - Uitleg herwerkt (leesbaarheid en leren)

- Index (`docs/uitleg/README.md`) met mermaid-leerpad in vier blokken, kolom "Van" en een tabel welke VM rootless Docker heeft.
- Elke uitleg begint met In het kort: wat we bouwden en waarom, voorkennis (links), kernbegrippen en bijhorende tests.
- Verouderde commando's bijgewerkt (`sudo docker` -> rootless via `machinectl` op edge01/media01, `~/` -> `/opt`). Waar de oude vorm bewust blijft staan, staat erbij dat het zo werd uitgevoerd vóór rootless.
- 07 en 08 volledig herschreven: losse aanvullingen verwerkt in de stappen. 08 nu "Jellyfin met login via Authentik" (9 stappen, OIDC-sequentiediagram, incident X-Frame-Options bij Valkuilen).
- Uitleg van Ewoud (16, 17, 19, 20): alleen leeshulp, opmerking rootless op edge01, en de feitelijke correctie `X-Frame-Options` naar SAMEORIGIN in 19. Inhoud ongewijzigd.

### 2026-12-08 - Rootless Docker op game01

- Uitgevoerd door Kyell, in afspraak met Ewoud (zijn VM), op een moment dat niemand speelde. Zelfde fasen als media01. Geen sysctl (25565 > 1024), geen `.env`.
- Minecraft netjes gestopt (`docker compose down`, wereld opgeslagen), volume `game01_mc-data` met tar overgezet naar de rootless Docker.
- Na herstarttest: `minecraft` Up (healthy) als `dockersvc`. Daarmee draaien alle drie de VM's rootless.
- Uitleg 17: whitelist- en logcommando's voortaan via `machinectl shell dockersvc@`.

### 2026-12-09 - Adminapp achter forward auth met TOTP (IAM-01, IAM-02)

- Authentik-deel van fase 8 (Traefik-deel deed Ewoud op 2026-12-08). Uitleg 15, stap 4-6.
- Eigen stage `pp-admin-totp-validation` (alleen TOTP, geen TOTP = weigeren, `seconds=0`) in een eigen autorisatie-flow `pp-admin-authorization`. De default MFA-stage van de login niet aangepast.
- Provider `pp-admin-forward` (forward auth single application, `http://admin.pixelpeak.test`, token 1 uur), applicatie `adminapp` met binding `pp-it-admins`, toegevoegd aan de embedded outpost.
- IAM-01 PASS: `test-media` geweigerd (groep), `test-admin` zonder TOTP geweigerd (stage), `test-admin` met TOTP binnen (identity-headers correct).
- IAM-02 PASS via Traefik: valse `X-Authentik-*` zonder sessie -> `302` naar login. Met geldige sessie ziet de app alleen de echte identiteit.
- Open: rechtstreeks `10.20.27.132:8082` antwoordt nog en toont valse headers -> wacht op de firewall van media01 (alleen edge01). Gemeld aan Ewoud.
- Opgemerkt: `test-admin` had al een TOTP-apparaat (niet genoteerd). Voor de test verwijderd en opnieuw gekoppeld via Imiteren. Sessiecookie belandde in de chat -> sessies van `test-admin` beëindigd.

### 2026-12-10 - Firewall op game01 en edge01 (Ewoud)

- Ontwerp: per VM één bestand `<vm>/firewall/nftables.conf` met alleen de tabel `inet pixelpeak`, `policy drop` op `input` en `forward`, geen `flush ruleset`. Omdat Docker sinds 2026-12-08/09 op alle VM's rootless draait (Kyell, uitleg 18), lopen gepubliceerde poorten via `slirp4netns` door de gewone `input`-keten: ADR-B1-02 (keten vóór Docker-NAT) vervalt. Uitleg 21, matrix `docs/network/zones-access-matrix.md` (23 stromen).
- Voorcontrole game01 en edge01: geen regels, `nftables` disabled, `/etc/nftables.conf` = Debian-standaard met `flush ruleset`. SSH-bron `10.21.2.100` (school-VPN) valt in de toegelaten reeks `10.21.0.0/16`.
- game01: geladen met vangnet (`systemd-run --on-active=300 ... nft delete table inet pixelpeak`). Tests vanaf de pc: SSH-OK, 25565 `True`, 8080 en 25575 `False`. Vanaf edge01 8080 doorgelaten (`Connection refused`, er luistert nog niets). Vangnet gestopt, blijvend gemaakt (`install` naar `/etc/nftables.conf`, `systemctl enable nftables`). Herstarttest: tabel terug, `minecraft` `healthy` na 3 min, 25565 `True`.
- Bevinding: de kernellog stond vol met broadcasts van de labgateway (`SRC=10.20.0.1 DST=255.255.255.255 UDP DPT=10001`, elke paar seconden). Ze gebruikten het hele logbudget (10/min), waardoor de echte pogingen niet zichtbaar waren. Oplossing: `meta pkttype { broadcast, multicast } drop` vóór de logregel. Postcheck: log toont `SRC=10.21.2.100 ... DPT=8080 ... SYN` (de test van de pc) en UDP 137 (NetBIOS-naamvraag van Windows, onschuldig).
- edge01: zelfde werkwijze. Tests vanaf de pc: SSH-OK, DNS OK, join `200`, jellyfin `302`, admin `302` naar de login (forward auth bereikt Authentik), 8080 `False`. Blijvend gemaakt. Herstarttest volgt.
- media01: regels geschreven (`media01/firewall/nftables.conf`: 8081/8082/8096/9000 alleen vanaf `10.20.27.131`), Kyell past toe en hertest IAM-02c.
- Les: nooit `systemctl stop/restart nftables` (de Debian-dienst doet dan `flush ruleset`). Altijd met een nieuwe SSH-sessie testen (een bestaande blijft werken door `ct state established`).

### 2026-12-10 - Wereldkaart op game01 (Ewoud)

- Keuze: BlueMap CLI `v5.31` (ondersteunt Minecraft 26.x, officiële image met vaste tag), statische render via Compose-profiel `render`, nginx serveert. ADR-B1-09, uitleg 22.
- Voorcontrole: 5,9 GB schijf vrij, 2,1 GiB RAM beschikbaar, wereld 12 MB, 0 spelers online.
- Probleem 1: render stopte na 3 s met `FileSystemException: /app/config/packs: Read-only file system`. Oorzaak: BlueMap maakt `config/packs` aan bij elke start. De config is alleen-lezen gemount en Git bewaart geen lege mappen. Oplossing: `game01/map/bluemap/packs/.gitkeep`. Postcheck: BlueMap kwam voorbij het opstarten.
- Probleem 2: `'/app/mc/world' does not exist`, 0 kaarten. Oorzaak: `/data` is `drwxr-x---` (uid 1000). De renderer is root in de container maar zonder capabilities. Oplossing: `cap_add: [DAC_READ_SEARCH]` (alleen lezen, de wereld blijft `:ro`). Postcheck: "Start updating 1 maps".
- Bevinding: Minecraft 26.x bewaart de overworld in `world/dimensions/minecraft/overworld/region`. Met `dimension: "minecraft:overworld"` vindt BlueMap die zelf.
- Bevinding: bij de mislukte eerste run downloadde BlueMap de client-jar van 26.4 (nieuwste die het kent). Die blijft in `map-data` en wordt hergebruikt.
- Resultaat: render ±5 min (ETA zei eerst 1 uur), 172,4 MB, `world-map` `healthy`, Minecraft terug `healthy`. Vanaf edge01: `200`, `Server: nginx`, `settings.json` versie 5.31. Via Traefik `map.pixelpeak.test`: `404` met `X-Powered-By: authentik` = fail-closed, provider volgt (Kyell). Testconfig `~dockersvc/bluemap-test` opgeruimd.
- Les: `sudo machinectl shell dockersvc@` alleen uitvoeren en wachten op de nieuwe prompt. `git pull` als eigen account, niet als `dockersvc`.

### 2026-12-10/11 - Tailscale op de drie VM's (Ewoud)

- Beslissing: Ewoud beheert het tailnet (gratis plan, projectaccount) en doet Tailscale en de firewall op alle drie de VM's, ook media01. Policy met tags, groepen, grants en tests (`docs/access/tailscale-policy.md`, uitleg 23).
- Probleem 1: `game01-1` in het tailnet = edge01 (hostname verkeerd overgenomen). Opgelost in de admin (naam + tags). Zonder tag was alles geblokkeerd: bewijs dat de grants alleen voor tags gelden.
- Probleem 2: op edge01 gaf `ssh game01` een onbekende host key van `10.20.234.157`. Oorzaak: geen alias, de lab-DNS kent een `game01` van een andere groep. Niet verbonden. Les: in het gedeelde labnet altijd IP of eigen naam.
- Probleem 3: tweede publicatie `100.83.233.91:25565` -> `failed to bind host port 10.0.2.100:25565/tcp: address already in use`. Minecraft startte niet. Oorzaak: rootless Docker (slirp4netns) bindt intern op `10.0.2.100:<hostpoort>`. Oplossing: DNAT op `tailscale0` naar het labadres (keten `prerouting` in `inet pixelpeak`). `ip_nonlocal_bind` teruggedraaid. Postcheck: TS 25565 `True`.
- Probleem 4: `Resolve-DnsName -Server <edge01-TS>` gaf labadressen. Log: alle vragen van `10.21.2.100` -> de NRPT-regel stuurde ze via de school-VPN. `nslookup` (negeert NRPT) bevestigde de view. NRPT-regel weg, Split DNS in de admin. Postcheck: `join` -> `100.126.178.81`, `curl http://join.pixelpeak.test/` `200`.
- Bevinding: `tailscale ping game01` ging via `DERP(fra)`. Na de regel voor UDP 41641 direct (input voor fase 9).
- Bevinding: tijdens de tests gaf Traefik `504` voor join: media01 stond uit (niet door Tailscale).
- media01: firewall eindelijk geladen en blijvend. IAM-02c PASS (valse header op `:8082` -> time-out).
- Twee keer bijna vergeten het vangnet te stoppen, en Docker-commando's als Ewoud i.p.v. `dockersvc` -> stappen in de uitleg gesplitst.
- Les: geen login-URL's, auth keys of loginnamen in docs of chat.

### 2026-12-11 - Wereldkaart achter forward auth (MAP-01..03)

- Authentik: provider `pp-map-forward` (forward auth single application, `http://map.pixelpeak.test`, implicit consent, token 8 uur), applicatie `Wereldkaart` (slug `map`) met bindingen `pp-map-viewers` en `pp-it-admins`, toegevoegd aan de embedded outpost. Geen TOTP: de kaart is geen beheer. Uitleg 15 stap 7.
- MAP-01 PASS (`test-map` ziet de kaart), MAP-02 PASS (`test-playtester` en ook `test-media` geweigerd), MAP-03 PASS (8080 rechtstreeks dicht, test Ewoud).
- Bewijs: in de screenshot van de weigering stond de authorize-URL in de adresbalk. Die is weggewerkt.

### 2026-12-11 - Traefik-dashboard achter Authentik (PRX-03)

- Provider `pp-traefik-forward` (forward auth, `http://traefik.pixelpeak.test`, flow `pp-admin-authorization` = TOTP-step-up zoals de adminapp, 1 uur), applicatie `Traefik-dashboard` met binding `pp-it-admins`, embedded outpost. Uitleg 15 stap 8.
- Probleem: eerst "Not Found" van Authentik. Oorzaak: tikfout in de externe host (`treafik`). Opgelost. Les bij de valkuilen.
- PRX-03 (dashboard) PASS: `test-media` geweigerd, `test-admin` ziet het dashboard (8 routers, alle groen).

### 2026-12-11 - FAIL-01: Authentik uit en weer aan

- 13:53 `docker compose stop authentik-server` op media01 (alleen de server met de embedded outpost. Db en worker bleven draaien). Vooraf een Jellyfin-sessie als `test-media` geopend.
- Tijdens de uitval: join `200`, auth `502`, admin/map/traefik `500` (fail-closed), jellyfin `302`. Open Jellyfin-sessie bleef werken. Nieuwe SSO-login gaf "Error processing request.".
- 13:58 `start`: na ±1 min `healthy`, alle statuscodes terug zoals de nulmeting. FAIL-01 PASS. Uitleg 15 stap 9.
- Inzicht voor IAM-06: Jellyfin houdt een eigen sessie bij. Deactiveren in Authentik sluit die niet.
- Opgemerkt: alle containers op media01 stonden op "Up 2 hours" -> media01 werd rond 12:00 herstart. Oorzaak nog na te gaan (Ewoud of opnieuw OOM).

### 2026-12-11 - Guest agent en ballooning op alle VM's (toestemming docent)

- Aanleiding: tweede harde stop van media01. `last -x` op media01: de sessie van 2026-12-08 22:25 eindigt met `crash`, volgende boot 2026-12-11 11:28 (Ewoud zag media01 uit tijdens zijn Tailscale-tests). Host vóór de wijziging op 86,1 % RAM.
- De docent gaf toestemming om de guest agent te installeren en ballooning aan te zetten.
- Per VM (edge01 14:16, media01 14:20, game01 14:25): `qemu-guest-agent` geïnstalleerd, in Proxmox agent aan + Memory met minimum (1024 / 3072 / 2048 MiB) en Ballooning Device (stond op `balloon=0`), Shutdown + Start.
- Controle: agent `active` en `virtio_balloon` geladen op alle drie. edge01 kreeg meteen minder RAM (total 1,1 Gi) omdat de host boven 80 % zat = ballooning werkt. media01: alle containers terug `healthy` na ±1 min. game01: `minecraft` en `world-map` `healthy` na ±6 min.
- Na: host 77,4 % RAM (was 86,1 %), alle diensten via Traefik zoals voorheen (join 200, rest 302).
- Les: een reboot in de VM laadt nieuwe hardware niet. Altijd Shutdown + Start in Proxmox.
- `resource-budget.md` (beslissing), `proxmox/vm-inventory.md` bijgewerkt.

### 2026-12-11 - SSH alleen nog met sleutels (alle VM's)

- Voorwaarde gecontroleerd: kyell, Ewoud en docent hebben op elke VM minstens één sleutel in `authorized_keys`.
- Per VM `/etc/ssh/sshd_config.d/10-pixelpeak-hardening.conf`: `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, `PermitRootLogin no`. `sshd -t`, `reload ssh`, `sshd -T` ter controle. Telkens een tweede sessie open als vangnet.
- Test vanaf de laptop (via Tailscale): wachtwoordpoging -> `Permission denied (publickey)`, sleutel werkt. edge01, media01 en game01 OK.
- Docent: inloggen met zijn sleutel. Wachtwoord blijft voor `sudo` en de Proxmox-console. `docent-toegang.md` en de inloggegevens (Toledo) aangepast.

### 2026-12-11 - Herstarttest en update edge01 (Ewoud)

- Herstart door Kyell (ballooning + qemu-guest-agent): na 24 min `nftables`, `tailscaled` en `qemu-guest-agent` `active`, 2 DNAT-regels, `traefik` `healthy`, `coredns` `Up`, `virtio_balloon` geladen, 1,4 GiB RAM.
- Daarna `apt full-upgrade` (kernel `6.12.118` -> `6.12.121`) en herstart. Eerste `docker ps` 1 minuut na het opstarten: `docker.sock` bestaat niet. Oorzaak: de rootless daemon van `dockersvc` (linger) was nog aan het starten. 30 s later `active`, beide containers terug. Pc: `join` -> `100.126.178.81`, join `200`, auth `302`.
- Bevinding: `authorized_keys` van Ewoud op edge01 bevatte dezelfde sleutel drie keer (onschuldig). Ontdubbeld. Geen sleutelparen meer op edge01 (oude deploy key `edge01-Ewoud` alleen nog op GitHub na te kijken).
- Op de beheer-pc: NRPT-regel van een vroegere tailnet (`.tail71d51.ts.net`) was de effectieve regel, waardoor `*.pixelpeak.test` NXDOMAIN gaf. Verwijderd, Tailscale-DNS opnieuw toegepast (uitleg 23, valkuilen).

### 2026-12-11 - Quick Connect uit, IAM-05 deel 2

- Jellyfin: Quick Connect uitgeschakeld (Dashboard -> Algemeen). Geen extra aanmeldweg buiten Authentik meer.
- IAM-05 deel 2 PASS: `test-pending` (alleen `pp-pending-players`) krijgt "Toestemming geweigerd" voor Jellyfin (SSO), kaart en adminapp. Een geregistreerde maar niet goedgekeurde gebruiker heeft dus nergens toegang.

### 2026-12-11 - Herstartcontrole game01 en media01 (Ewoud)

- Na Shutdown + Start door Kyell (ballooning): op beide `nftables`, `tailscaled` en `qemu-guest-agent` `active`. game01 1 DNAT-regel, Tailscale `100.83.233.91`, `minecraft` en `world-map` `healthy`. media01 `table inet pixelpeak`, Tailscale `100.84.254.74`, alle zes containers `Up`/`healthy`. Firewall, Tailscale en containers komen dus vanzelf terug.
- Bevinding game01: `free -h` toont 1,8 GiB totaal, 1,4 GiB gebruikt, 413 MiB beschikbaar. Ballooning heeft game01 tot het minimum (2048 MiB) teruggeduwd, terwijl Minecraft tot 2,5 GB mag gebruiken (heap 2 GB). Bij spelers online dreigt een OOM-kill in de VM. Voorstel aan Kyell: minimum game01 naar 3072 MiB (of ballooning uit voor game01) en PVE-01 opnieuw meten.

### 2026-12-11 - IAM-06: open Jellyfin-sessie

- `test-media` ingelogd in Jellyfin via Authentik. Daarna in Authentik gedeactiveerd. De open Jellyfin-sessie bleef werken. Een nieuwe login gaf "Ongeldig wachtwoord".
- Eerst geprobeerd: het toestel verwijderen onder Jellyfin -> Apparaten. Het venster bleef toch werken (cache/gebufferd filmpje, of het toestel meldde zich opnieuw). Doorslaggevend: "Deze gebruiker uitschakelen" in Jellyfin -> na verversen terug op het loginscherm.
- Offboarding-volgorde vastgelegd: Authentik deactiveren -> Jellyfin uitschakelen -> Tailscale en whitelist (`enrollment-lifecycle.md`, uitleg 14).
- Opruimen: `test-media` weer actief in Authentik en ingeschakeld in Jellyfin (nodig voor VPN-01/04).

### 2026-12-11 - Testmatrix aangevuld (IAM-06)

- `docs/testing/acceptance-tests.md` (van Ewoud) aangevuld met het Jellyfin-deel van IAM-06 en het bewijs. Status blijft DEELS tot het Tailscale- en whitelist-deel getest is.
- Les: vóór een nieuw bestand aanmaken eerst `git pull` en kijken of het al bestaat (een eerste versie van de matrix overschreef per ongeluk die van Ewoud. Meteen teruggezet uit Git).

### 2026-12-11 - Minimum game01 naar 3 GiB

- Vraag Ewoud: na zijn herstartcontrole had game01 nog maar 1,8 GiB (minimum 2048 MiB), 412 MiB available, al wat swap. Minecraft mag tot 2,5 GB -> OOM-risico met spelers online.
- Minimum naar 3072 MiB in Proxmox. Opgeslagen ("3.00 GiB/3.50 GiB"), maar de VM bleef op 1,8 GiB: de balloon-dienst paste het doel niet vanzelf aan.
- Oplossing zonder herstart: VM 102 -> Monitor -> `balloon 3072` -> `free -h` total 2,8 Gi.
- Minimums samen nu 7 GiB. PVE-01-hermeting onder belasting samen met Ewoud.

### 2026-12-11 - Jellyfin WebSocket via Traefik

- `test-media` ingelogd via Authentik. F12 -> Network -> Socket: `socket?...` -> `101 Switching Protocols`. Console toont "web socket connection opened" en `KeepAlive`. Traefik laat WebSockets dus door zonder extra configuratie.
- Eerst leeg in Network: de tekst `ws` in het filtervak verborg de aanvraag `socket?...`. Alleen de knop Socket gebruiken.
- De URL bevat `api_key` (sessietoken): weggewerkt in het bewijs, daarna uitgelogd zodat het token ongeldig is.

### 2026-12-11 - Dossier: incidentrapport, risicoregister, overzicht, netwerkplan, reflectie

- `docs/operations/incident-report.md`: OOM-kill van media01 uitgewerkt laag per laag (tijdlijn, diagnose, oorzaak, oplossing, lessen), het X-Frame-Options-incident, en een tabel met de kleinere incidenten.
- `docs/testing/risk-register.md`: 17 risico's met kans, impact, maatregel, rest-risico en eigenaar.
- `docs/architecture/overview.md` (schema van het geheel, lagen van beveiliging, OIDC vs. forward auth) en `proxmox/network-plan.md` (bridge, adressen, poorten).
- `docs/reflectie/kyell.md`: ontwerp van de bijdrage- en reflectienota. Persoonlijke stukken ([aanvullen]) vult Kyell zelf aan.
- Ewoud leest na en vult aan waar het zijn blok betreft.

### 2026-12-11 - Jellyfin via Tailscale (gsm): LAN-netwerken

- Kyell in het project-tailnet met de gsm (extra account in de Tailscale-app, fast user switching).
- Eerste poging: terug op het loginscherm. Jellyfin-log: `User account has been disabled` -> `test-media` stond nog uitgeschakeld van de IAM-06-test. Les: terug toelaten = Authentik activeren én Jellyfin inschakelen (`enrollment-lifecycle.md`).
- Daarna nog steeds terug op het loginscherm. Authentik-event: applicatie `jellyfin` geautoriseerd voor `test-media` (Android) -> Authentik OK. Jellyfin-log: `forbidden: remote access disabled and user not in local network (IP: "100.65.197.88")`.
- Oorzaak: Jellyfin ziet (terecht, via known proxy) het Tailscale-IP. `100.64.0.0/10` hoort niet bij zijn standaard LAN-netwerken.
- Oplossing: LAN-netwerken `10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 100.64.0.0/10`. Bewust niet in Traefik opgelost (bron-IP blijft bewaard). Uitleg 08 (stap 5 en Valkuilen).
- Hertest op de gsm (16:36): SSO als `test-media` en afspelen werken via Tailscale -> VPN-01 PASS. Het Tailscale-account doet er voor deze test niet toe (poort 80 op edge01 is voor elk lid. Authentik beslist met `test-media`). Een media-only-account blijft nodig voor VPN-03/04.

### 2026-12-11 - PVE-01 op PASS

- Beslist: geen aparte belastingtest. PVE-01 PASS na herziening, op basis van de meting na guest agent + ballooning (host 86,1 % -> 77,4 %, alle diensten OK) en het hogere minimum van game01 (3 GiB).
- Tijdens de demo het RAM van de host in Proxmox in het oog houden (minimums samen 7 GiB op 10,17 GiB).

### 2026-12-11 - Docentgegevens nagekeken, DNS-probleem op de pc van Kyell

- Inloggegevens voor de docent (lokaal in `private/`, niet in Git) bijgewerkt: webadressen met DNS via edge01 of Tailscale, TOTP zelf instellen via MFA-apparaten (onze admin-flow staat op Deny, Authentik vraagt het niet vanzelf), Minecraft en whitelist. `docs/access/docent-toegang.md` statussen bijgewerkt.
- Probleem: via Tailscale gaf `auth.pixelpeak.test` een time-out. `Resolve-DnsName` gaf een CNAME naar `join` met een TTL van ±7 dagen, met `-DnsOnly` wel `100.126.178.81`. Oorzaak: oude regel `10.20.27.131 ...` in het hosts-bestand van de pc. Regel uitgeschakeld -> werkt.
- TOTP-apparaat van `test-admin` verwijderd: zo kan de docent IAM-01 zelf tonen (geweigerd zonder TOTP). Hertest in een privévenster: geweigerd.
