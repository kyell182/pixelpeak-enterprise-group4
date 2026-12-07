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
- game01 (Ewoud), Traefik en firewall op edge01 (Ewoud, zie plan blok 1).
