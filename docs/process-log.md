# Proceslog

## 2026-12-03

- Repo aangemaakt met structuur uit de opdracht (Kyell).
  - Probleem: bash-commando's werkten niet in PowerShell, PowerShell-versie gebruikt.
- Proxmox-host staat op 10.20.27.5/24, buiten ons blok. Nagevraagd bij docent: blijft zo.
- IP-plan opgesteld, adressen .130-.133 gepingd: allemaal vrij.
- Gateway en DNS zijn allebei 10.20.0.1.
- edge01: Debian 13 geinstalleerd (tekstinstaller, geen desktop).
- Beslissing: edge01 is geen router; media01 en game01 gebruiken ook 10.20.0.1 als gateway.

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
- Accounts voor collega en docent aangemaakt; afspraak met docent over zijn account vastgelegd (docs/access/docent-toegang.md).
- media01 aangemaakt (VM 101, 10.20.27.132/16), baseline zoals edge01 (uitleg 11), repo gecloned, `.env` aangemaakt (niet in Git).
- `join-page` draait op media01: 200 OK op media01 en vanaf edge01, poort alleen op het labadres.
  - Nog open: Traefik-route en firewall (WEB-01, WEB-02).

## 2026-12-05

- Ewoud: eerste login op edge01 en media01, eigen wachtwoord gekozen (tijdelijk wachtwoord verplicht gewijzigd), eigen Ed25519-sleutel geplaatst.
  - Controle: `ssh edge01 "hostname; id"` en idem media01: inloggen zonder VM-wachtwoord, lid van `sudo`.
  - Opgemerkt: gebruikersnaam `Ewoud` met hoofdletter. De Debian-installer weigert dat; bij game01 het account achteraf aanmaken zodat het op alle VM's gelijk is.
- Plan blok 1 opgesteld (`docs/plan-blok1.md`).
  - Beslissing: Traefik en DNS komen vroeg (na game01), omdat blok 2 de hostnames `*.pixelpeak.test` nodig heeft voor Authentik en Jellyfin-OIDC.

## Nog te doen

- Jellyfin starten op media01 (testmedia, eerste configuratie, break-glassaccount).
- SSH-login met wachtwoord uitschakelen (alle teamleden werken nu met een sleutel; wacht nog op de docent).
- Docent: vragen of hij een SSH-sleutel bezorgt of de Proxmox-console gebruikt.
- game01 (collega), Traefik en firewall op edge01.

## 2026-12-05

- Jellyfin 10.11.11 gestart op media01; testmedia (66,3 MiB) in `/srv/media/films`.
  - Eerste opstart duurde ~1 minuut ("Server is loading"); geen fout, database werd aangemaakt.
- Wizard: break-glassaccount `breakglass-admin` (wachtwoord in wachtwoordmanager), library Films, externe verbindingen toegestaan (nodig omdat Traefik op edge01 een ander toestel is).
- Afspelen in de browser: **direct play**, geen transcoding. Bewijs in `docs/testing/bewijs/`.
- Authentik 2026.8.3 gestart (server, worker, PostgreSQL 17): alle drie healthy, database niet gepubliceerd (geen 5432 op de host).
- Initial setup: rechtstreeks `/if/flow/initial-setup/` gaf "Aanvraag is geweigerd"; via het hoofdadres `http://10.20.27.132:9000/` lukte het wel.
  - `akadmin` ingesteld (fictief e-mailadres, sterk wachtwoord in wachtwoordmanager) als break-glassaccount van Authentik.
  - Beslissing: Base URL voorlopig `http://10.20.27.132:9000`, omdat `auth.pixelpeak.test` pas werkt met Traefik + DNS.
  - To-do: Base URL naar `http://auth.pixelpeak.test` zodra Traefik werkt, voor OIDC.
- Authentik: 5 `pp-`groepen (alleen `pp-it-admins` superuser), beheeraccounts `kyell` (met TOTP), `ewoud` en `docent` in `pp-it-admins`, en 5 testgebruikers (elk in één groep).
  - Geen herstellinks mogelijk: geen recovery flow (vraagt e-mail). Daarom tijdelijk wachtwoord + zelf wijzigen.
- Enrollment flow `pp-enrollment` gebouwd: pp-invitations (10), pp-enrollment-prompt (20), pp-enrollment-write met groep pp-pending-players (30), pp-enrollment-login (40).
  - Geen "Example"-blueprints in deze versie; flow zelf opgebouwd. Eigen prompts voor username/name/email (de default-user-settings-prompts vullen zich met de ingelogde gebruiker).
  - Valkuil: bij de promptfase eerst alle 15 velden geselecteerd met », gecorrigeerd naar 5.
- IAM-03 PASS: `kandidaat1` via eenmalige uitnodiging geregistreerd, komt in `pp-pending-players`; uitnodiging daarna verdwenen.
- IAM-05 (deel 1) PASS: `kandidaat1` (pending) ziet geen toepassingen en geen beheer.
- Bevinding bij IAM-04: flow `pp-enrollment` stond op Authenticatie "Geen vereiste" i.p.v. "Require no authentication"; een ingelogde gebruiker kon de flow nog starten. Aangepast; IAM-04 opnieuw te testen in een schone sessie.
- IAM-04 PASS in schone sessie: geen uitnodiging, ongeldig token en hergebruik worden geweigerd. Verlopen-test volgt later bewust.
  - Open punt: ingelogde gebruiker krijgt de uitnodigingsweigering i.p.v. "flow niet van toepassing"; geen account aangemaakt, verder te onderzoeken.
- Open punt opgelost: oorzaak = authenticatievereiste niet bewaard ("Geen vereiste"). Na correct bewaren: ingelogde gebruiker krijgt "Flow is niet van toepassing op de huidige gebruiker". Les: wijzigingen controleren en negatieve tests herhalen.
  - Postcheck: niet-ingelogd zonder token en met ongeldig token nog steeds geweigerd (ongeldige uitnodiging).
- IAM-06 (Authentik-deel) PASS: goedkeuren (pending -> playtesters) en offboarden (groepen weg + deactiveren) met audit-events; deactiveren beëindigt de bestaande Authentik-sessie automatisch, nieuwe login geweigerd.
  - Beheerder-e-mail in Authentik veranderd naar fictief `kyell@pixelpeak.test` (privacy in audit-screenshots).
  - Bevinding: prompt `pp-enrollment-field-email` had veldnaam `Email` (hoofdletter) -> e-mailadres niet opgeslagen. Aangepast naar `email`; bevestigd met `kandidaat2` (e-mail correct opgeslagen).
  - Nog te doen: Tailscale-groep + whitelist (blok 1), bestaande Jellyfin-sessie na deactivatie (na OIDC).
- IAM-04 verlopen uitnodiging PASS: geopend na vervaltijd -> geweigerd. IAM-04 nu volledig (geen, ongeldig, hergebruikt, verlopen, ingelogd).

### 2026-12-05 - Contactsectie op de uitnodigingspagina

- De uitnodigingspagina zei "vraag een uitnodiging aan bij je contactpersoon", maar gaf geen manier om dat te doen.
- Toegevoegd: sectie `#contact` met het fictieve adres `it@pixelpeak.test` (het domein `.test` is gereserveerd en bestaat niet echt; de labo-omgeving heeft geen mailserver).
- De pagina vraagt om naam en gewenste toegang, en waarschuwt dat het IT-team nooit om een wachtwoord of TOTP-code vraagt (tegen phishing).
- Hoofd-README herschreven als startpagina van de repo.

### 2026-12-07 - SSH-sleutel docent

- De docent bezorgde zijn publieke ed25519-sleutel.
- Toegevoegd aan `/home/docent/.ssh/authorized_keys` op edge01 en media01 (game01 volgt bij aanmaak). Uitleg: `docs/uitleg/05-ssh-sleutels.md`, stap 7.
- De sleutel zelf staat niet in de repo.
