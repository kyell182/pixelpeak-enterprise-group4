# ADR-B1-02 - Backendpoorten afschermen ondanks Docker-NAT

**Status:** Vervallen (2026-12-10)
**Auteur:** Ewoud (blok 1)

## Context

Met Docker als root lopen gepubliceerde poorten via DNAT in `prerouting` en daarna `forward`: de `input`-keten ziet ze niet. Een gewone `input`-regel beschermt de backends dan niet.

## Beslissing

Oorspronkelijk voorstel: een eigen keten `hook prerouting priority -150` (vóór Docker's DNAT op -100) die backendpoorten dropt als de bron niet `10.20.27.131` is.

**Vervallen:** Docker draait sinds 2026-12-08/09 rootless op de drie VM's (uitleg 18). Gepubliceerde poorten worden dan door `slirp4netns` op de host geopend, met behoud van het bronadres, en lopen gewoon door de `input`-keten. ADR-B1-01 volstaat.

## Alternatieven

- Regels in `DOCKER-USER` met `conntrack --ctorigdstport`.

## Gevolgen

- Eenvoudiger regels, maar afhankelijk van rootless Docker. Controle: `ss -tulpn` toont `slirp4netns` bij de poorten.
- Valkuil: met rootful Docker beschermen de regels van uitleg 21 niet.

## Meer info

[uitleg 18](../../uitleg/18-rootless-docker.md), [uitleg 21](../../uitleg/21-firewall.md)
