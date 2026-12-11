# ADR-B1-06 - Wat geldt als publieke buitenzijde

**Status:** Voorgesteld (te bevestigen met de docent)
**Auteur:** Ewoud (blok 1)

## Context

De opdracht onderscheidt publieke toegang (join-pagina zonder login) en toegang via VPN. Het lab is niet bereikbaar vanaf het internet.

## Beslissing

Een client in het labnet of via de school-VPN (gezien als `10.21.2.100`), **zonder** Tailscale en zonder login, met DNS-server `10.20.27.131`, geldt als publieke buitenzijde. Die bereikt alleen Traefik (80) en DNS (53) op edge01, en Minecraft (25565) op game01 (de whitelist beslist).

## Alternatieven

- Een echte publieke route (port forwarding): niet mogelijk in het schoollab.

## Gevolgen

- `10.21.2.100` wordt gedeeld door alle VPN-gebruikers: nooit als identiteit gebruiken.

## Meer info

[plan §8 vraag 1](../../plan-blok1.md)
