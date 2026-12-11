# ADR-B1-03 - Traefik: één entrypoint, Tailscale via DNAT

**Status:** Aanvaard, gewijzigd (2026-12-11)
**Auteur:** Ewoud (blok 1)

## Context

Traefik op edge01 moet bereikbaar zijn vanaf het labnet én het tailnet. Oorspronkelijk plan: poorten op het labadres en het Tailscale-adres, met twee entrypoints (`web-lan`, `web-ts`) om in de accesslog te zien langs welke weg iemand binnenkwam.

## Beslissing

Eén entrypoint (`web-lan`, `:80`), gepubliceerd alleen op `10.20.27.131`. Verkeer dat op `tailscale0` binnenkomt voor 80 en 53, stuurt de firewall met **DNAT** naar het labadres (`chain prerouting`, `type nat`). Hetzelfde voor Minecraft op game01 (25565). Het bronadres (`100.x`) blijft bewaard: de accesslog toont de weg, en de CoreDNS-view werkt.

## Alternatieven

- Tweede publicatie op het Tailscale-IP: kan niet met rootless Docker (slirp4netns bindt intern op `10.0.2.100:<hostpoort>`: "address already in use").
- Publiceren op `0.0.0.0`: tegen de afspraak (alleen het labadres), en minder duidelijk.
- `network_mode: host`: minder isolatie.
- `tailscale serve`: het bronadres zou verloren gaan, en geen UDP voor DNS.

## Gevolgen

- Geen `ip_nonlocal_bind` nodig, geen afhankelijkheid van de opstartvolgorde van Tailscale en Docker.
- De DNAT-regels staan in onze eigen tabel (`iifname`, dus ook geldig als `tailscale0` nog niet bestaat).

## Meer info

[uitleg 23](../../uitleg/23-tailscale.md), [uitleg 19](../../uitleg/19-traefik.md)
