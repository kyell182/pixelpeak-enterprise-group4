# ADR-B1-05 - Interne DNS met CoreDNS en split horizon

**Status:** Aanvaard (gebouwd 2026-12-08, view 2026-12-11)
**Auteur:** Ewoud (blok 1)

## Context

Gebruikers bereiken de diensten op naam (`*.pixelpeak.test`), zowel in het lab als via Tailscale. Dezelfde naam moet in beide gevallen naar een bereikbaar adres wijzen. Geen open resolver.

## Beslissing

**CoreDNS 1.15.0** in Docker op edge01, zone `pixelpeak.test` via de `file`-plugin. Twee blocks: eerst een `view tailnet` (`incidr(client_ip(), '100.64.0.0/10')`) met `db.pixelpeak.test.tailnet` (Tailscale-adressen), daarna het lab-block met `acl` (10.20/16, 10.21/16) en `db.pixelpeak.test`. Alle andere namen naar `10.20.0.1`. In de Tailscale-admin: Split DNS `pixelpeak.test` -> `100.126.178.81`. De VM's zelf blijven `10.20.0.1` gebruiken.

## Alternatieven

- dnsmasq: split horizon lastiger.
- `/etc/hosts` of NRPT op elke client: geen echte DNS, niet schaalbaar.

## Gevolgen

- Na een wijziging in een zonebestand: serial verhogen.
- Windows-clients: NRPT-regels kunnen botsen (uitleg 23, valkuilen).

## Meer info

[uitleg 20](../../uitleg/20-dns.md), [uitleg 23](../../uitleg/23-tailscale.md)
