# Installatie-runbook

## edge01

Datum: 2026-12-03 - uitgevoerd door: Kyell

### Proxmox-VM

- VM-ID 100, naam edge01
- 1 vCPU, 1,5 GB RAM, 10 GB disk
- 1 netwerkkaart: VirtIO, bridge vmbr0 (geen extra bridge/VLAN)

### Debian-installatie

- ISO: Debian 13 (trixie), tekstinstaller ("Install")
- Hostname: edge01 - domein: pixelpeak.test
- Root-wachtwoord leeg, gebruiker krijgt sudo
- Gebruiker: kyell (eigen account, niet gedeeld)
- Software: alleen "SSH server" + "standard system utilities", geen desktop

### Netwerk (/etc/network/interfaces)

    auto ens18
    iface ens18 inet static
        address 10.20.27.131/16
        gateway 10.20.0.1
        dns-nameservers 10.20.0.1

### Controle

- `ip -br a`: ens18 10.20.27.131/16
- SSH vanaf beheer-pc naar 10.20.27.131: werkt (2026-12-03)

### Docker (2026-12-04)

- Installatie via officiële Docker-repo, zie `docs/uitleg/06-docker.md`.
- Docker Engine 29.10.1, Compose v5.8.1.
- Test: `docker run --rm hello-world` OK.

## game01

Datum: 2026-12-07 - uitgevoerd door: Ewoud. Uitleg per stap: `docs/uitleg/16-game01-vm.md`.

### Proxmox-VM

- VM-ID 102, naam game01
- 2 vCPU, 3584 MB RAM (ballooning uit), 12 GB disk op `local-zfs` met Discard aan
- 1 netwerkkaart: VirtIO, bridge vmbr0 (geen extra bridge/VLAN)

### Debian-installatie

- ISO: Debian 13 netinst (13.7), na updates 13.8, tekstinstaller ("Install")
- Hostname: game01 - domein: pixelpeak.test
- Root-wachtwoord leeg, gebruiker krijgt sudo
- Installeraccount: `admintmp` (tijdelijk, installer weigert hoofdletters); daarna `Ewoud` aangemaakt en `admintmp` verwijderd
- Software: alleen "SSH server" + "standard system utilities"; desktop en GNOME uitgevinkt (standaard aangevinkt)

### Netwerk (/etc/network/interfaces)

    auto ens18
    iface ens18 inet static
        address 10.20.27.133/16
        gateway 10.20.0.1

DNS: `/etc/resolv.conf` met `nameserver 10.20.0.1`, pas ingesteld nadat de interface statisch was (zie incident in `docs/process-log.md`, 2026-12-07).

### Accounts

- `Ewoud` (uid 1001, sudo, SSH-sleutel)
- `kyell` (sudo, tijdelijk wachtwoord met `chage -d 0`)
- `docent` (sudo, wachtwoord volgens afspraak docent, publieke sleutel docent) - 2026-12-08

### Controle

- `ip -br a`: ens18 10.20.27.133/16
- `/etc/resolv.conf` na reboot: `nameserver 10.20.0.1`; `ping debian.org` OK
- SSH vanaf beheer-pc als `Ewoud`: werkt (2026-12-07)

### Docker (2026-12-07)

- Installatie via officiële Docker-repo, zie `docs/uitleg/06-docker.md`.
- Docker Engine 29.10.1, Compose v5.8.1.
- Test: `docker run --rm hello-world` OK.

### Repo (2026-12-07)

- Deploy key `game01` (read-only), clone in `~/pixelpeak-enterprise-group4`.
- `git push --dry-run` geweigerd: "marked as read only" (negatieve test OK).
