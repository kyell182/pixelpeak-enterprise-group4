# ADR-B1-10 - HTTP of HTTPS

**Status:** Aanvaard (2026-12-08)
**Auteur:** Ewoud (blok 1)

## Context

De workshops gebruiken HTTP. TLS met een interne CA vraagt certificaatbeheer op elke client.

## Beslissing

Eerst HTTP, zoals in de workshops. TLS met een interne CA pas als bonus, wanneer alle minimumtests slagen. Via Tailscale is het verkeer tussen client en VM toch versleuteld (WireGuard).

## Alternatieven

- Meteen HTTPS met een interne CA: meer werk en meer foutbronnen tijdens de opbouw.

## Gevolgen

- In het lab (school-VPN) is het verkeer tot Traefik onversleuteld; cookies zijn dan leesbaar voor wie het netwerk kan afluisteren (risico in het risicoregister).

## Meer info

[plan §3](../../plan-blok1.md)
