# ADR-B1-07 - Tailscale-policy met tags en grants

**Status:** Aanvaard (2026-12-11)
**Auteur:** Ewoud (blok 1)

## Context

Externe gebruikers (playtesters, docent, team) moeten de diensten bereiken zonder dat het lab openstaat. De opdracht verbiedt brede regels (`*:*`).

## Beslissing

Eén project-tailnet, beheerd door Ewoud (gratis plan, projectaccount). VM's als getagde machines (`tag:edge`, `tag:media`, `tag:game`). Grants: `autogroup:member` -> edge 80, 53; `group:minecraft` -> game 25565; `group:it-admins` -> alle tags 22. Ingebouwde `tests` (accept en deny). Geen subnetrouter, geen exit node. Tweede laag: firewallregels op `tailscale0`.

## Alternatieven

- `*:*` of de standaardpolicy: verboden en te breed.
- Subnetrouter naar het labnet: zou het hele lab openzetten.

## Gevolgen

- Toegang tot een dienst beslist daarna de dienst zelf (Authentik, whitelist).
- Geen loginnamen in Git: placeholders in de docs.

## Meer info

[tailscale-policy](../../access/tailscale-policy.md), [uitleg 23](../../uitleg/23-tailscale.md)
