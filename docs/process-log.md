# Proceslog

## 2026-12-03

- Repo aangemaakt met structuur uit de opdracht (Kyell).
  - Probleem: bash-commando's werkten niet in PowerShell, PowerShell-versie gebruikt.
- Proxmox-host staat op 10.20.27.5/24, buiten ons blok. Nagevraagd bij docent: blijft zo.
- IP-plan opgesteld, adressen .130-.133 gepingd: allemaal vrij.
- Gateway en DNS zijn allebei 10.20.0.1.
- edge01: Debian 13 geinstalleerd (tekstinstaller, geen desktop).
  - Probleem: software-selectiescherm niet verschenen; SSH-server nog te controleren.
  - Probleem: login in de Proxmox-console mislukt ("Login incorrect"). Hypothese: verschil in toetsenbordindeling (AZERTY/QWERTY). In onderzoek.
- Beslissing: edge01 is geen router; media01 en game01 gebruiken ook 10.20.0.1 als gateway.

## Nog te doen
- Vast IP 10.20.27.131/16 instellen op edge01.
