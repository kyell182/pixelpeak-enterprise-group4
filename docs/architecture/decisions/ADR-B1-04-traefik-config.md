# ADR-B1-04 - Traefik: static en dynamic configuratie

**Status:** Aanvaard (2026-12-08)
**Auteur:** Ewoud (blok 1)

## Context

De backends staan op andere VM's (media01, game01). Traefik kan ze dus niet via Docker-labels ontdekken.

## Beslissing

Static config in `edge01/traefik/traefik.yml` (entrypoints, providers, log, api); dynamic config in `edge01/traefik/dynamic/*.yml` (routers, services, middlewares) via de file provider met `watch`. Security headers centraal op het entrypoint; forward auth als middleware-ketting `protected`.

## Alternatieven

- Docker-labels: werken alleen voor containers op dezelfde host.

## Gevolgen

- Een route toevoegen of wijzigen = een bestand in Git + `git pull`; Traefik herlaadt vanzelf.

## Meer info

[uitleg 19](../../uitleg/19-traefik.md), [reverse-proxy](../../access/reverse-proxy.md)
