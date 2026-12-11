# ADR-B1-01 - Firewalltool: nftables met eigen tabel

**Status:** Aanvaard (2026-12-10)
**Auteur:** Ewoud (blok 1)

## Context

De drie VM's staan in hetzelfde labnet `10.20.0.0/16` zonder router of VLAN ertussen. Een poort die op het labadres gebonden is, is voor het hele lab bereikbaar. De opdracht (6.1, 6.3) vraagt default deny en backends alleen via de proxy. Docker en Tailscale schrijven zelf ook firewallregels.

## Beslissing

Op elke VM een host-firewall met **nftables**, in één eigen tabel `inet pixelpeak` (`policy drop` op `input` en `forward`). Het bestand `<vm>/firewall/nftables.conf` staat in Git en wordt blijvend als `/etc/nftables.conf`. Het bestand begint met `table` + `delete table` + definitie: atomisch en herhaalbaar, zonder `flush ruleset`. Laden altijd met een vangnet (`systemd-run --on-active=300 ... nft delete table inet pixelpeak`).

## Alternatieven

- `ufw`: beheert de hele ruleset, botst met Docker en Tailscale, minder controle.
- `flush ruleset` in ons bestand: zou de regels van Tailscale wissen.

## Gevolgen

- Een vergeten poort is standaard dicht; openzetten is een bewuste wijziging in Git.
- Nooit `systemctl stop/restart nftables` (Debian voert dan `flush ruleset` uit).
- Tailscale-tabellen (`ip filter`, `ip nat`, ...) bestaan naast de onze.

## Meer info

[uitleg 21](../../uitleg/21-firewall.md), [zones-access-matrix](../../network/zones-access-matrix.md)
