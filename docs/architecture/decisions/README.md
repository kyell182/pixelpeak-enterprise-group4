# Architectuurbeslissingen blok 1 (ADR)

Elke beslissing in één bestand: context, beslissing, alternatieven, gevolgen. Samenvatting in [plan-blok1.md](../../plan-blok1.md) §3.

| ADR | Onderwerp | Status |
| --- | --- | --- |
| [ADR-B1-01](ADR-B1-01-firewall-nftables.md) | Firewalltool: nftables met eigen tabel | Aanvaard (2026-12-10) |
| [ADR-B1-02](ADR-B1-02-backendpoorten-docker.md) | Backendpoorten afschermen ondanks Docker-NAT | Vervallen (2026-12-10) |
| [ADR-B1-03](ADR-B1-03-traefik-ingang-tailscale.md) | Traefik: één entrypoint, Tailscale via DNAT | Aanvaard, gewijzigd (2026-12-11) |
| [ADR-B1-04](ADR-B1-04-traefik-config.md) | Traefik: static en dynamic configuratie | Aanvaard (2026-12-08) |
| [ADR-B1-05](ADR-B1-05-interne-dns-coredns.md) | Interne DNS met CoreDNS en split horizon | Aanvaard (gebouwd 2026-12-08, view 2026-12-11) |
| [ADR-B1-06](ADR-B1-06-publieke-buitenzijde.md) | Wat geldt als publieke buitenzijde | Voorgesteld (te bevestigen met de docent) |
| [ADR-B1-07](ADR-B1-07-tailscale-policy.md) | Tailscale-policy met tags en grants | Aanvaard (2026-12-11) |
| [ADR-B1-08](ADR-B1-08-minecraft-image.md) | Minecraft-server: itzg-image met vaste versies | Aanvaard (2026-12-08) |
| [ADR-B1-09](ADR-B1-09-wereldkaart-bluemap.md) | Wereldkaart: statische render met BlueMap CLI | Aanvaard (2026-12-10) |
| [ADR-B1-10](ADR-B1-10-http-of-https.md) | HTTP of HTTPS | Aanvaard (2026-12-08) |
