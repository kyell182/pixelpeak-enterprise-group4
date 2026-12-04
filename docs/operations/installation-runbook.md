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
