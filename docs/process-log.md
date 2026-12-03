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
