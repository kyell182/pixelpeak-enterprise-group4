# ADR-B1-08 - Minecraft-server: itzg-image met vaste versies

**Status:** Aanvaard (2026-12-08)
**Auteur:** Ewoud (blok 1)

## Context

Een vanilla Minecraft-server (geen mods), reproduceerbaar, met whitelist en zonder RCON.

## Beslissing

`itzg/minecraft-server:2026.12.0-java25` (vaste tag), `VERSION 26.3`, `TYPE VANILLA`, RCON uit, console via `CREATE_CONSOLE_IN_PIPE` (`mc-send-to-console`), whitelist live via de console (niet in Git), `MAX_MEMORY 2G`, `mem_limit 2560m`.

## Alternatieven

- Officiële server-jar in een eigen Dockerfile: meer werk, zelfde resultaat.

## Gevolgen

- Whitelistbeheer: `docker exec --user 1000 minecraft mc-send-to-console whitelist add|remove` als `dockersvc`.

## Meer info

[uitleg 17](../../uitleg/17-minecraft.md), [game01/README](../../../game01/README.md)
