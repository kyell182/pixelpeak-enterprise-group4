# 16 - game01: VM, Debian en baseline

> **In het kort:** de derde VM, game01, met dezelfde baseline als edge01 en media01, en de verschillen in resources. Je leert ook een DNS-incident na een herstart oplossen en de deploy key met een negatieve test controleren.
>
> | | |
> |---|---|
> | **Voorkennis** | [03](03-edge01-vm-en-debian.md), [04](04-edge01-netwerk-dns-tijd.md), [05](05-ssh-sleutels.md), [06](06-docker.md), [10](10-repo-op-vm.md) |
> | **Kernbegrippen** | baseline, Discard (ZFS), installeraccount, `graphical.target`, negatieve test (`git push --dry-run`) |

## Wat

De derde VM, `game01`, met dezelfde basis als edge01 en media01: Debian 13 zonder desktop, vast IP, DNS, updates, tijd, SSH-sleutels, Docker en de repo. Op deze VM komen later de Minecraft-server (alleen via Tailscale) en de backend van de wereldkaart (via Traefik en forward auth).

Verschillen met de andere VM's:

|                  | edge01                  | media01             | game01                          |
| ---------------- | ----------------------- | ------------------- | ------------------------------- |
| VM-ID            | 100                     | 101                 | 102                             |
| IP               | 10.20.27.131            | 10.20.27.132        | 10.20.27.133                    |
| CPU / RAM / disk | 1 / 1,5 GB / 10 GB      | 2 / 5,5 GB / 28 GB  | 2 / 3,5 GB / 12 GB              |
| Taak             | Traefik, DNS, filtering | media en identiteit | Minecraft en wereldkaart        |
| Beheerder        | Kyell                   | Kyell               | Ewoud                           |

### Schema

```mermaid
flowchart LR
    PVE["Proxmox-host<br/>10.20.27.5"] --> E["VM 100 edge01<br/>10.20.27.131"]
    PVE --> M["VM 101 media01<br/>10.20.27.132"]
    PVE --> G["VM 102 game01<br/>10.20.27.133"]
    E & M & G -- "vmbr0 / labnet 10.20.0.0/16" --> GW["gateway + lab-DNS<br/>10.20.0.1"]
```

## Hoe

### 0. Precheck op Proxmox (vóór het aanmaken)

```bash
qm list
free -h
pvesm status
```

| Onderdeel     | Betekenis                                                           |
| ------------- | ------------------------------------------------------------------- |
| `qm list`     | alle VM's met hun ID; nakijken of ID 102 nog vrij is                |
| `free -h`     | RAM van de host; `-h` = leesbare eenheden (GiB)                     |
| `pvesm status`| opslag van Proxmox: totaal, gebruikt en vrij per opslag             |

Resultaat (2026-12-05): ID 102 vrij, 14 GiB RAM zonder swap, `local-zfs` 64,5 GB met 55,6 GB vrij. Uitwerking: [`resource-budget.md`](../architecture/resource-budget.md).

### 1. VM aanmaken in Proxmox (Create VM)

| Tabblad | Instelling        | Waarde                             |
| ------- | ----------------- | ---------------------------------- |
| General | VM-ID / Name      | `102` / `game01`                   |
| OS      | ISO               | Debian 13 netinst (13.7)           |
| System  | standaard         | -                                  |
| Disks   | Storage / size    | `local-zfs` / 12 GB                |
| Disks   | Discard           | **aan**                            |
| CPU     | Cores             | 2                                  |
| Memory  | Memory            | 3584 MB                            |
| Memory  | Ballooning Device | **uit**                            |
| Network | Bridge / Model    | `vmbr0` / VirtIO (paravirtualized) |

### 2. Debian installeren (tekstinstaller "Install")

| Scherm            | Keuze                                                         |
| ----------------- | ------------------------------------------------------------- |
| Hostname / domein | `game01` / `pixelpeak.test`                                   |
| Root-wachtwoord   | leeg laten (dan krijgt de eerste gebruiker sudo)              |
| Gebruiker         | `admintmp` (tijdelijk, zie Waarom)                            |
| Partitionering    | guided, hele schijf                                           |
| Software          | **alleen** SSH server + standard system utilities             |
| GRUB              | Yes, op de systeemschijf (`/dev/sda`)                         |

Let op bij "Software": "Debian desktop environment" en "GNOME" staan standaard aangevinkt. Uitvinken met de spatiebalk.

Controle na de installatie:

```bash
cat /etc/debian_version
dpkg -l task-desktop task-gnome-desktop gdm3 gnome-shell 2>/dev/null | grep ^ii
```

| Onderdeel                     | Betekenis                                                        |
| ----------------------------- | ---------------------------------------------------------------- |
| `cat /etc/debian_version`     | exacte Debian-versie; bij ons `13.8`                             |
| `dpkg -l <pakketten>`         | toont de status van die pakketten                                |
| `2>/dev/null`                 | foutmeldingen over onbekende pakketten niet tonen                |
| `\| grep ^ii`                 | alleen regels die beginnen met `ii` = echt geïnstalleerd         |

Verwacht: **geen uitvoer** = geen desktop. `systemctl get-default` geeft wel `graphical.target`; dat is de Debian-standaard en zegt niets over een desktop (zie [03](03-edge01-vm-en-debian.md)).

### 3. Vast IP (in de Proxmox-console)

```bash
sudo nano /etc/network/interfaces
```

Het `dhcp`-stuk vervangen door:

```bash
auto ens18
iface ens18 inet static
    address 10.20.27.133/16
    gateway 10.20.0.1
```

| Regel                     | Betekenis                                                         |
| ------------------------- | ----------------------------------------------------------------- |
| `auto ens18`              | kaart activeren bij het opstarten (in plaats van `allow-hotplug`) |
| `iface ens18 inet static` | IPv4 met vast adres                                               |
| `address 10.20.27.133/16` | adres van game01, masker /16                                      |
| `gateway 10.20.0.1`       | router naar andere netwerken                                      |

Vooraf nakijken dat het adres vrij is: `ping -c 2 10.20.27.133` moet **mislukken**.

```bash
sudo systemctl restart networking
ip -br a
pgrep -a dhcpcd
```

| Onderdeel                      | Betekenis                                                          |
| ------------------------------ | ------------------------------------------------------------------ |
| `systemctl restart networking` | nieuwe netwerkconfig toepassen                                     |
| `ip -br a`                     | moet `10.20.27.133/16` tonen (en niet meer het DHCP-adres)         |
| `pgrep -a dhcpcd`              | zoekt de DHCP-client; **geen uitvoer** = er draait geen DHCP meer  |

### 4. DNS (pas **na** stap 3)

```bash
echo "nameserver 10.20.0.1" | sudo tee /etc/resolv.conf
ping -c 2 debian.org
```

| Onderdeel               | Betekenis                                       |
| ----------------------- | ----------------------------------------------- |
| `echo "..." \| sudo tee`| schrijf de tekst als beheerder naar het bestand |
| `/etc/resolv.conf`      | bestand met de DNS-server die Linux gebruikt    |
| `ping -c 2 debian.org`  | test netwerk én DNS in één keer                 |

Daarna **rebooten en opnieuw testen** (`cat /etc/resolv.conf`, `ping debian.org`). Waarom de volgorde telt: zie Valkuilen.

### 5. Account `Ewoud` en SSH-sleutel

Op game01 (nog als `admintmp`):

```bash
sudo adduser Ewoud
sudo usermod -aG sudo Ewoud
id Ewoud
```

| Onderdeel                | Betekenis                                                        |
| ------------------------ | ---------------------------------------------------------------- |
| `adduser Ewoud`          | nieuwe gebruiker met thuismap en wachtwoord                      |
| `usermod -aG sudo Ewoud` | Ewoud toevoegen (`-a`, append) aan de groep (`-G`) `sudo`        |
| `id Ewoud`               | controle: moet `27(sudo)` bevatten                               |

Weigert `adduser` de hoofdletter, gebruik dan `sudo adduser --allow-bad-names Ewoud`.

Vanaf de beheer-pc (PowerShell): sleutel kopiëren zoals in [05 - SSH met sleutels](05-ssh-sleutels.md), stap 3, met `Ewoud@10.20.27.133`. Daarna de alias `game01` in `~/.ssh/config` van de pc:

```
Host game01
  HostName 10.20.27.133
  User Ewoud
  IdentityFile ~/.ssh/id_ed25519
```

```powershell
ssh game01 "hostname; id"
ssh game01 "sudo -n true 2>/dev/null && echo SUDO-OK || echo SUDO-WACHTWOORD"
```

| Onderdeel                 | Betekenis                                                                      |
| ------------------------- | ------------------------------------------------------------------------------ |
| `ssh game01 "<commando>"` | log in via de alias en voer één commando uit                                   |
| `hostname; id`            | moet `game01` en `uid=1001(Ewoud) ... 27(sudo)` tonen                          |
| `sudo -n true`            | test sudo zonder te vragen (`-n`); `SUDO-WACHTWOORD` is ook goed (= sudo vraagt een wachtwoord) |

### 6. Tijdelijk installeraccount verwijderen

Als `Ewoud` werkt (inloggen + sudo), via SSH als `Ewoud`:

```bash
who
sudo pkill -u admintmp
sudo deluser --remove-home admintmp
```

| Onderdeel                      | Betekenis                                                         |
| ------------------------------ | ----------------------------------------------------------------- |
| `who`                          | wie is er ingelogd; nakijken of `admintmp` nog een sessie heeft   |
| `pkill -u admintmp`            | stopt alle processen van `admintmp` (bv. een open console-sessie) |
| `deluser --remove-home`        | verwijdert het account én zijn thuismap                           |

### 7. Updates en tijd

Zelfde commando's als [11 - media01](11-media01-vm.md), stap 5.

### 8. Account voor Kyell

```bash
sudo adduser kyell && sudo usermod -aG sudo kyell && sudo chage -d 0 kyell && id kyell
```

| Onderdeel       | Betekenis                                                             |
| --------------- | --------------------------------------------------------------------- |
| `adduser kyell` | account met een **tijdelijk** wachtwoord (apart doorgeven, niet in Git) |
| `chage -d 0`    | wachtwoord verlopen: Kyell moet het bij de eerste login wijzigen      |

Kyell zet daarna zelf zijn publieke sleutel erbij (05, stap 3).

Account `docent`: aangemaakt met sudo en het wachtwoord dat met de docent is afgesproken (zonder `chage`, zie `docs/access/docent-toegang.md`), daarna zijn publieke sleutel zoals [05](05-ssh-sleutels.md), stap 7. Controle: `sudo ssh-keygen -lf /home/docent/.ssh/authorized_keys` toont `256 SHA256:... docent (ED25519)` en `sudo ls -la /home/docent/.ssh` toont `drwx------` en `-rw-------` met eigenaar `docent`.

### 9. Docker

Exact dezelfde stappen als [06 - Docker en Compose](06-docker.md). Resultaat: Engine 29.10.1, Compose v5.8.1, `hello-world` OK. Ewoud staat **niet** in de groep `docker`: altijd `sudo docker`.

### 10. Repo op game01

Exact dezelfde stappen als [10 - De repo op de VM's](10-repo-op-vm.md), met `-C "deploy game01"` en titel `game01` op GitHub (Allow write access **uit**). Sinds 2026-12-08 staat de repo, zoals op de andere VM's, in de gedeelde map `/opt/pixelpeak-enterprise-group4` met de sleutel in `/etc/pixelpeak/deploy_key` en de groep `pixelpeak` (Ewoud en kyell): zie uitleg 10, stap 7. Compose starten vanuit `/opt/pixelpeak-enterprise-group4/game01`.

Negatieve test (de sleutel mag niet kunnen schrijven):

```bash
cd ~/pixelpeak-enterprise-group4 && git push --dry-run
```

| Onderdeel   | Betekenis                                                            |
| ----------- | -------------------------------------------------------------------- |
| `git push`  | probeer naar GitHub te schrijven                                     |
| `--dry-run` | doe alsof: er wordt niets verstuurd, ook niet als het zou lukken     |

Verwacht: `ERROR: The key you are authenticating with has been marked as read only.`

## Waarom

- **2 vCPU en 3,5 GB RAM**: Minecraft (Java) is de zwaarste dienst op game01. De container krijgt later een vaste heap (±2 GB) en een `mem_limit`, met ruimte voor Debian, Docker en de kaart. Het totaal van de drie VM's blijft binnen het budget: zie [`resource-budget.md`](../architecture/resource-budget.md).
- **12 GB disk + Discard**: een kleine wereld, het Minecraft-image en de gerenderde kaart passen ruim. De pool heeft ±45 GiB vrij, maar de virtuele disks zijn samen groter dan wat er werkelijk vrij is (thin provisioning); met Discard geeft de VM vrijgemaakte blokken terug aan ZFS.
- **Ballooning uit**: geen geheugenovercommit die de host laat swappen (sectie 4.1 van de opdracht). De host heeft geen swap.
- **Tijdelijk installeraccount**: de Debian-installer aanvaardt geen hoofdletters, maar het teamaccount heet `Ewoud` (zoals op edge01 en media01). Daarom eerst `admintmp`, daarna `Ewoud` aanmaken en `admintmp` verwijderen. Zo is er geen gedeeld of overbodig account.
- **Eerst statisch IP, dan `resolv.conf`**: zolang de DHCP-client draait, kan die `resolv.conf` overschrijven (zie Valkuilen).
- **Read-only deploy key + negatieve test**: bewijst dat een gehackte game01 de repo niet kan aanpassen.

## Controle

| Test                                                | Verwacht                                        | Resultaat (2026-12-07) |
| --------------------------------------------------- | ----------------------------------------------- | ---------------------- |
| `cat /etc/debian_version`                           | 13.x                                            | 13.8                   |
| `dpkg -l ... \| grep ^ii` (desktoppakketten)        | geen uitvoer                                    | OK                     |
| `ip -br a`                                          | `ens18` met `10.20.27.133/16`                   | OK                     |
| `cat /etc/resolv.conf` **na reboot**                | `nameserver 10.20.0.1`                          | OK (na incident)       |
| `timedatectl \| grep synchronized`                  | `yes`                                           | OK                     |
| `ssh game01 "hostname; id"` vanaf beheer-pc         | `game01`, `uid=1001(Ewoud)`, `27(sudo)`         | OK                     |
| `id admintmp`                                       | `no such user`                                  | OK                     |
| `sudo docker run --rm hello-world`                  | "Hello from Docker!"                            | OK                     |
| `ssh -T git@github.com`                             | sleutel succesvol aangemeld                     | OK                     |
| `git push --dry-run`                                | `marked as read only`                           | OK                     |
| Account `kyell` (tijdelijk wachtwoord)              | aangemaakt                                      | OK                     |
| Account `docent` (sudo) + docentsleutel            | `256 SHA256:SCPHb87...FU docent (ED25519)` | OK (2026-12-08)        |

## Valkuilen

- **DNS weg na reboot (incident 2026-12-07)**: `resolv.conf` bevatte alleen `# Generated by dhcpcd`. De nameserver was geschreven terwijl de DHCP-client nog draaide; bij de reboot gaf `dhcpcd` het adres vrij en herschreef het bestand. Oplossing: eerst statisch maken en `pgrep -a dhcpcd` controleren, daarna `resolv.conf`, daarna rebooten en opnieuw testen. Details: [`process-log.md`](../process-log.md).
- **Desktop standaard aangevinkt** in de netinst-installer: uitvinken, anders installeert hij GNOME (honderden MB, extra luisterpoorten).
- **`deluser` mislukt** met "currently used by process": `admintmp` had nog een sessie open. Eerst `pkill -u admintmp`.
- **Hoofdletter in de gebruikersnaam**: overal `Ewoud` (ssh-config, `id`, sudo); `ewoud` is een ander (onbestaand) account.
- Op game01 alleen `docker compose` uitvoeren in de map `game01/` (prompt nakijken).
