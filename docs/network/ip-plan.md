# IP-plan

Labnetwerk: 10.20.0.0/16 (masker /16 op alle VM's)
Groepsblok: 10.20.27.130 - 10.20.27.139 (administratief, geen subnetgrens)
Gateway: 10.20.0.1
DNS (lab): 10.20.0.1

| Adres              | Machine      | Rol                                          |
| ------------------ | ------------ | -------------------------------------------- |
| 10.20.27.5         | Proxmox-host | ingesteld door docent, blijft zo (bevestigd) |
| 10.20.27.130       | reserve      |                                              |
| 10.20.27.131       | edge01       | Traefik, interne DNS, filtering - in gebruik sinds 2026-12-03 (VM 100) |
| 10.20.27.132       | media01      | Jellyfin, Authentik, adminapp, join-pagina - in gebruik sinds 2026-12-04 (VM 101) |
| 10.20.27.133       | game01       | Minecraft, wereldkaart - in gebruik sinds 2026-12-07 (VM 102) |
| 10.20.27.134 - 139 | vrij         | reserve / testclients                        |

## Controle op adresconflicten

| Adres        | Gepingd op | Resultaat           |
| ------------ | ---------- | ------------------- |
| 10.20.27.130 | 2026-12-03 | geen antwoord, vrij |
| 10.20.27.131 | 2026-12-03 | geen antwoord, vrij |
| 10.20.27.132 | 2026-12-03 | geen antwoord, vrij |
| 10.20.27.133 | 2026-12-03 | geen antwoord, vrij |
| 10.20.27.133 | 2026-12-07 | opnieuw gepingd vóór gebruik (Ewoud): vrij |
