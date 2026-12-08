# 03 - edge01: VM en Debian-installatie

> **In het kort:** hoe we edge01 aanmaakten in Proxmox en Debian 13 installeerden met de tekstinstaller, zonder desktop. Zo deden we het ook voor media01 ([11](11-media01-vm.md)) en game01 ([16](16-game01-vm.md)).
>
> | | |
> |---|---|
> | **Voorkennis** | [02](02-ip-plan.md) |
> | **Kernbegrippen** | VM-ID, VirtIO, bridge `vmbr0`, tekstinstaller, `graphical.target` (zegt niets over een desktop) |

## Wat

VM 100 `edge01` in Proxmox met Debian 13 (trixie), zonder grafische omgeving.

## Hoe

### Proxmox-VM

- 1 vCPU, 1,5 GB RAM, 10 GB disk;
- één netwerkkaart, model **VirtIO**, bridge **vmbr0**.

### Debian-installatie (tekstinstaller "Install")

| Scherm            | Keuze                                         |
| ----------------- | --------------------------------------------- |
| Hostname / domein | `edge01` / `pixelpeak.test`                   |
| Root-wachtwoord   | leeg laten                                    |
| Gebruiker         | eigen naam (`kyell`)                          |
| Partitionering    | guided, hele schijf                           |
| Software          | alleen SSH server + standard system utilities |
| GRUB              | Yes, op de systeemschijf                      |

### Controleren na de installatie

```bash
cat /etc/debian_version
```

| Onderdeel             | Betekenis                                           |
| --------------------- | --------------------------------------------------- |
| `cat`                 | toon de inhoud van een bestand                      |
| `/etc/debian_version` | bestand met het Debian-versienummer (13.x = trixie) |

```bash
systemctl get-default
```

| Onderdeel     | Betekenis                                                                      |
| ------------- | ------------------------------------------------------------------------------ |
| `systemctl`   | programma om diensten (services) en het systeem te beheren                     |
| `get-default` | toon het standaard opstartdoel. Debian zet dit standaard op `graphical.target`, ook zonder desktop: zonder grafische pakketten start het gewoon in tekstmodus. Echte controle op een desktop: `dpkg -l task-desktop gdm3 | grep ^ii` (geen uitvoer = geen desktop) |

```bash
systemctl status ssh
```

| Onderdeel | Betekenis                                                          |
| --------- | ------------------------------------------------------------------ |
| `status`  | toon of een dienst draait en de laatste logregels                  |
| `ssh`     | de naam van de dienst: de SSH-server; moet `active (running)` zijn |

```bash
sudo apt install -y openssh-server
```

| Onderdeel        | Betekenis                                                                   |
| ---------------- | --------------------------------------------------------------------------- |
| `sudo`           | voer het commando uit als beheerder (root); vraagt jouw wachtwoord          |
| `apt`            | de pakketbeheerder van Debian: software installeren, bijwerken, verwijderen |
| `install`        | installeer een pakket                                                       |
| `-y`             | antwoord automatisch "ja" op de vraag of het mag                            |
| `openssh-server` | naam van het pakket (alleen nodig als SSH ontbrak)                          |

## Waarom

- **Resources**: de opdracht geeft richtwaarden per VM en een harde grens voor de hele Proxmox-machine.
- **VirtIO en vmbr0**: verplicht in de opdracht (sectie 5.2). VirtIO is sneller dan geëmuleerde kaarten; geen extra bridge of VLAN.
- **Tekstinstaller**: hetzelfde resultaat als de grafische, maar vlotter in de Proxmox-console.
- **Root-wachtwoord leeg**: dan krijgt de eerste gebruiker automatisch `sudo` en kan niemand rechtstreeks als root inloggen. De opdracht vraagt een niet-rootaccount met sudo.
- **Geen desktop**: alleen installeren wat nodig is (sectie 6.1). Een desktop kost RAM en schijf en vergroot het aanvalsoppervlak.
- **Eigen account per persoon**: accounts delen is verboden, en zo zie je in de logs wie wat deed.

## Valkuilen

- Plakken werkt niet in de Proxmox-console (noVNC stuurt alleen toetsaanslagen). Werk via SSH zodra dat kan.
- Let op tikfouten en de toetsenbordindeling (AZERTY/QWERTY) bij het eerste inloggen.
- Het scherm met de software-keuze verscheen bij ons niet; daarom achteraf SSH gecontroleerd.
