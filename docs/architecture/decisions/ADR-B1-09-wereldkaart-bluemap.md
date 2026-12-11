# ADR-B1-09 - Wereldkaart: statische render met BlueMap CLI

**Status:** Aanvaard (2026-12-10)
**Auteur:** Ewoud (blok 1)

## Context

Een kaart van de labowereld, achter login. Een live renderer (plugin of mod) is niet toegelaten op een vanilla server en kost permanent CPU en RAM. Minecraft 26.x heeft een nieuwe mapstructuur (`world/dimensions/...`).

## Beslissing

**BlueMap CLI `v5.31`** (ondersteunt 26.x) als Compose-dienst `map-render` met profiel `render`, alleen met de hand (`docker compose --profile render run --rm map-render`), terwijl Minecraft stilstaat. Wereld alleen-lezen gemount, `cap_drop ALL` + `DAC_READ_SEARCH`. nginx (`world-map`, read-only, 64 MB) serveert de uitvoer op `10.20.27.133:8080`, alleen voor edge01.

## Alternatieven

- Live plugin: verboden, te zwaar.
- uNmINeD-CLI: ondersteuning voor 26.x niet zeker.

## Gevolgen

- Een render van ±2048x2048 blokken duurde ±5 min, uitvoer 172,4 MB.
- Minecraft is tijdens de render even uit.

## Meer info

[uitleg 22](../../uitleg/22-wereldkaart.md)
