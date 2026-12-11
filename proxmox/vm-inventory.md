# VM-inventaris

Proxmox-host `EnterpriseNetworking` (`10.20.27.5`, beheerd door de docent, niet wijzigen). Alle VM's: Debian 13 (trixie) zonder desktop, één VirtIO-netwerkkaart op `vmbr0`, vast IP in het labnet `10.20.0.0/16`, gateway en DNS `10.20.0.1`.

| VM-ID | Naam    | IP             | vCPU | RAM               | Disk (`local-zfs`) | Rol                                               | Beheerder | Aangemaakt |
| ----- | ------- | -------------- | ---- | ----------------- | ------------------ | ------------------------------------------------- | --------- | ---------- |
| 100   | edge01  | 10.20.27.131   | 1    | 1,5 GB (min 1 GB) | 10 GB              | Traefik (reverse proxy), interne DNS, filtering   | Kyell / Ewoud (diensten) | 2026-12-03 |
| 101   | media01 | 10.20.27.132   | 2    | 5,5 GB (min 3 GB) | 28 GB              | Jellyfin, Authentik, adminapp, uitnodigingspagina | Kyell     | 2026-12-04 |
| 102   | game01  | 10.20.27.133   | 2    | 3,5 GB (min 2 GB) | 12 GB (Discard aan)| Minecraft (via Tailscale), wereldkaart-backend    | Ewoud     | 2026-12-07 |
| **Totaal** |    |                | **5**| **10,5 GB**       | **50 GB**          |                                                   |           |            |

- Sinds 2026-12-11: **ballooning aan** met een minimum per VM en de **QEMU guest agent** op alle drie de VM's (toestemming docent, na twee OOM-kills van media01). Details: [`resource-budget.md`](../docs/architecture/resource-budget.md#beslissing-2026-12-11-guest-agent-en-ballooning-op-alle-vms).
- Geen snapshots in gebruik. Regel uit de opdracht: maximaal één tijdelijke snapshot per VM, verwijderen na de test.
- Accounts op elke VM: `kyell`, `Ewoud` (sudo, SSH-sleutel) en `docent`. Geen gedeelde accounts, geen root-login.
- Budget en controle (PVE-01): [`docs/architecture/resource-budget.md`](../docs/architecture/resource-budget.md).
- Uitleg per VM: [03/04](../docs/uitleg/03-edge01-vm-en-debian.md) (edge01), [11](../docs/uitleg/11-media01-vm.md) (media01), [16](../docs/uitleg/16-game01-vm.md) (game01).
