# 11 - media01: VM, Debian en baseline

> **In het kort:** onze tweede VM, media01, met dezelfde basis als edge01. We herhaalden de baseline en geven media01 de meeste resources. Hier staat ook wat ballooning en geheugenovercommit betekenen, en wat er misliep.
>
> | | |
> |---|---|
> | **Voorkennis** | [03](03-edge01-vm-en-debian.md), [04](04-edge01-netwerk-dns-tijd.md), [05](05-ssh-sleutels.md), [06](06-docker.md), [10](10-repo-op-vm.md) |
> | **Kernbegrippen** | baseline, ballooning, geheugenovercommit, OOM-killer, `pgrep -a dhcpcd` |

## Wat

De tweede VM, `media01`, met dezelfde basis als edge01: Debian 13 zonder desktop, vast IP, DNS, updates, tijd, SSH-sleutels, Docker en de repo. Op deze VM draaien later Jellyfin, Authentik, de adminapp en de uitnodigingspagina.

Verschillen met edge01:

|                  | edge01                  | media01             |
| ---------------- | ----------------------- | ------------------- |
| VM-ID            | 100                     | 101                 |
| IP               | 10.20.27.131            | 10.20.27.132        |
| CPU / RAM / disk | 1 / 1,5 GB / 10 GB      | 2 / 5,5 GB / 28 GB  |
| Taak             | Traefik, DNS, filtering | media en identiteit |

## Hoe

### 1. VM aanmaken in Proxmox (Create VM)

| Tabblad | Instelling        | Waarde                             |
| ------- | ----------------- | ---------------------------------- |
| General | VM-ID / Name      | `101` / `media01`                  |
| OS      | ISO               | Debian 13 netinst                  |
| System  | standaard         | -                                  |
| Disks   | Disk size         | 28 GB                              |
| CPU     | Cores             | 2                                  |
| Memory  | Memory            | 5632 MB                            |
| Memory  | Ballooning Device | **uit**                            |
| Network | Bridge / Model    | `vmbr0` / VirtIO (paravirtualized) |

### 2. Debian installeren (tekstinstaller "Install")

| Scherm            | Keuze                                         |
| ----------------- | --------------------------------------------- |
| Hostname / domein | `media01` / `pixelpeak.test`                  |
| Root-wachtwoord   | leeg laten                                    |
| Gebruiker         | `kyell`                                       |
| Partitionering    | guided, hele schijf                           |
| Software          | alleen SSH server + standard system utilities |
| GRUB              | Yes, op de systeemschijf                      |

### 3. Vast IP en DNS (in de Proxmox-console)

```bash
sudo nano /etc/network/interfaces
```

| Onderdeel                 | Betekenis                                    |
| ------------------------- | -------------------------------------------- |
| `sudo`                    | als beheerder                                |
| `nano`                    | teksteditor (Ctrl+O bewaren, Ctrl+X sluiten) |
| `/etc/network/interfaces` | netwerkinstellingen van Debian               |

Het `dhcp`-stuk vervangen door:

```bash
auto ens18
iface ens18 inet static
    address 10.20.27.132/16
    gateway 10.20.0.1
```

| Regel                     | Betekenis                                     |
| ------------------------- | --------------------------------------------- |
| `auto ens18`              | kaart automatisch activeren bij het opstarten |
| `iface ens18 inet static` | IPv4 met vast adres                           |
| `address 10.20.27.132/16` | adres van media01, masker /16                 |
| `gateway 10.20.0.1`       | router naar andere netwerken                  |

```bash
echo "nameserver 10.20.0.1" | sudo tee /etc/resolv.conf
```

| Onderdeel               | Betekenis                                       |
| ----------------------- | ----------------------------------------------- |
| `echo "..."`            | maak de tekst                                   |
| `\| sudo tee <bestand>` | schrijf de tekst als beheerder naar het bestand |
| `/etc/resolv.conf`      | bestand met de DNS-server die Linux gebruikt    |

Meteen gedaan op media01, omdat `dns-nameservers` zonder `resolvconf` niet werkt (zie het incident in [04](04-edge01-netwerk-dns-tijd.md)).

```bash
sudo systemctl restart networking
ip -br a
ping -c 2 debian.org
```

| Onderdeel                      | Betekenis                                                     |
| ------------------------------ | ------------------------------------------------------------- |
| `systemctl restart networking` | nieuwe netwerkconfig toepassen                                |
| `ip -br a`                     | korte lijst van kaarten en IP's; moet `10.20.27.132/16` tonen |
| `ping -c 2 debian.org`         | test netwerk én DNS in één keer                               |

### 4. SSH-sleutel (vanaf de beheer-pc, PowerShell)

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub | ssh kyell@10.20.27.132 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

Uitleg per onderdeel: zie [05 - SSH met sleutels](05-ssh-sleutels.md), stap 3. Hetzelfde commando, alleen met het IP van media01.

```powershell
ssh kyell@10.20.27.132
```

Moet inloggen zonder VM-wachtwoord.

### 5. Updates en tijd (op media01, via SSH)

```bash
sudo apt update && sudo apt full-upgrade -y
sudo timedatectl set-timezone Europe/Brussels
sudo timedatectl set-ntp true
timedatectl
```

| Onderdeel                      | Betekenis                                  |
| ------------------------------ | ------------------------------------------ |
| `apt update`                   | pakketlijst ophalen                        |
| `&&`                           | alleen verder als het vorige lukte         |
| `apt full-upgrade -y`          | alle pakketten bijwerken, automatisch "ja" |
| `set-timezone Europe/Brussels` | Belgische tijdzone                         |
| `set-ntp true`                 | automatische tijdsynchronisatie aan        |
| `timedatectl`                  | controle: `System clock synchronized: yes` |

### 6. Docker

Exact dezelfde stappen als [06 - Docker en Compose](06-docker.md). Daarna de versies invullen in de tabel van 06.

### 7. Repo op media01

Exact dezelfde stappen als [10 - De repo op de VM's](10-repo-op-vm.md), met:

- `-C "deploy media01"` bij `ssh-keygen`;
- titel `media01` bij de deploy key op GitHub;
- daarna de gedeelde map `/opt` en de groep `pixelpeak` ([10, stap 7](10-repo-op-vm.md)): de huidige werkwijze.

```bash
cd /opt/pixelpeak-enterprise-group4/media01
```

Vanaf hier werk je alleen in deze map. Wat erin staat en hoe je de diensten start: [`media01/README.md`](../../media01/README.md).

### 8. Accounts voor teamleden

Zie [05 - SSH met sleutels](05-ssh-sleutels.md), stap 5 (tijdelijk wachtwoord met `chage -d 0`).

## Waarom

- **Zelfde baseline als edge01**: elke VM moet aan dezelfde eisen voldoen (sectie 6.1). Door de uitleg van edge01 te hergebruiken, blijft het reproduceerbaar.
- **2 vCPU en 5,5 GB RAM**: media01 is de zwaarste VM. Jellyfin (max. 1,5 GB), Authentik server (1 GB), worker (768 MB) en PostgreSQL (512 MB) moeten samen passen, met ruimte voor Debian zelf.
- **28 GB disk**: Docker-images van Jellyfin en Authentik, de database en max. 1 GB testmedia.
- **Ballooning uit**: met ballooning kan Proxmox geheugen terugnemen van een VM en meer RAM uitdelen dan er is. De opdracht verbiedt geheugenovercommit die de host laat swappen. Met ballooning uit krijgt media01 vast 5,5 GB.
- **Maar de som moet passen op de host**: op 2026-12-08 had de host nog maar 10 GiB RAM (zonder swap) voor 10,5 GiB vast toegewezen VM-geheugen. De OOM-killer van de host doodde toen media01, de grootste VM. Zie `docs/architecture/resource-budget.md` en het proceslog.
- **DNS meteen in `/etc/resolv.conf`**: les uit het incident op edge01.

## Controle

| Test                                     | Verwacht                      |
| ---------------------------------------- | ----------------------------- |
| `ip -br a`                               | `ens18` met `10.20.27.132/16` |
| `cat /etc/resolv.conf`                   | `nameserver 10.20.0.1`        |
| `timedatectl \| grep synchronized`       | `yes`                         |
| `ssh kyell@10.20.27.132` vanaf beheer-pc | inloggen zonder VM-wachtwoord |
| `sudo docker run --rm hello-world`       | "Hello from Docker!" (2026-12-04; sinds uitleg 18 rootless) |
| `pgrep -a dhcpcd` na herstart            | leeg (geen achtergebleven DHCP-client) |
| `git -C /opt/pixelpeak-enterprise-group4 pull` | `Already up to date.`   |
| Status                                   | klaar 2026-12-04; `/opt` en rootless 2026-12-08 |

## Valkuilen

- Op media01 de prompt nakijken voor `docker compose`: alleen in de map `media01/`.
- Op edge01 nooit de compose van media01 starten (is ons één keer overkomen; mislukte omdat 10.20.27.132 daar niet bestaat).
- Na de installatie van media01 de som van alle VM's nakijken: samen maximaal 5 vCPU, ~10,5 GB RAM, 50 GB disk (PVE-01). Controleer ook het **werkelijke** RAM van de host (`free -h` op Proxmox): dat kan veranderen.
- **Achtergebleven DHCP-client** (2026-12-08): `dhcpcd` van de installatie draaide nog, gaf een tweede adres `10.20.247.103` en herschreef `resolv.conf`. Opgelost met een herstart. Zie uitleg [04](04-edge01-netwerk-dns-tijd.md) en `docs/network/listeners.md`.
