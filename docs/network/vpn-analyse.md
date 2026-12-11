# VPN-analyse Tailscale

Fase 9 van `docs/plan-blok1.md`. De vraag: welk pad neemt het Tailscale-verkeer echt (direct, peer relay of DERP), en wie ziet wat onderweg? We forceren niets (Ch7): we meten wat Tailscale zelf kiest.

Status: **meting op school klaar (2026-12-11)**. De meting vanaf een extern toestel (gsm op 4G, thuis) volgt nog.

## Begrippen

| Begrip | Betekenis |
| ------ | --------- |
| Direct pad | De twee toestellen sturen WireGuard-pakketten rechtstreeks naar elkaar (UDP). Snelst. |
| DERP | Relayserver van Tailscale. Gebruikt als er (nog) geen direct pad is. De relay ziet alleen versleutelde pakketten. |
| Peer relay | Een eigen toestel in de tailnet dat als relay dient. Hier niet ingesteld. |
| NAT traversal | Beide kanten sturen tegelijk UDP naar elkaars publieke adres, zodat de NAT-routers het verkeer doorlaten ("hole punching"). |
| `MappingVariesByDestIP` | `false` = "easy NAT": de router gebruikt dezelfde publieke poort voor elke bestemming. Dan lukt een direct pad meestal. `true` = "hard NAT", vaak alleen DERP. |

## Hoe

Op elke VM:

```bash
tailscale netcheck
```

| Onderdeel  | Betekenis |
| ---------- | --------- |
| `tailscale` | de CLI van Tailscale |
| `netcheck` | test de netwerkomstandigheden: UDP, IPv4/IPv6, publiek adres, soort NAT, port mapping en de vertraging naar elke DERP-regio |

Vanaf de beheer-pc (PowerShell):

```powershell
tailscale ping game01
tailscale status
```

| Onderdeel | Betekenis |
| --------- | --------- |
| `tailscale ping game01` | pingt over Tailscale (niet ICMP) en toont per antwoord of het `via DERP(regio)` of `via <ip>:<poort>` (direct) liep |
| `tailscale status` | lijst van de machines; achteraan `direct`, `relay "fra"` of niets (nog geen verkeer) |

## Meting 1: op school (2026-12-11)

### `tailscale netcheck` op de drie VM's

De drie VM's gaven hetzelfde resultaat. Ze zitten achter dezelfde NAT van de school.

| Veld | Waarde | Betekenis |
| ---- | ------ | --------- |
| UDP | `true` | uitgaand UDP is toegelaten; WireGuard kan werken |
| IPv4 | `yes`, publiek `193.190.135.171` | het publieke adres van de schoolnetwerk-NAT, gedeeld door de drie VM's (verschillende buitenpoorten per VM) |
| IPv6 | `no` | het lab heeft geen IPv6 naar buiten |
| `MappingVariesByDestIP` | `false` | easy NAT: direct pad mogelijk |
| PortMapping | leeg | geen UPnP, NAT-PMP of PCP op de schoolrouter (normaal op een bedrijfsnet) |
| Dichtstbijzijnde DERP | Amsterdam, ±14-17 ms | Frankfurt ±17 ms, Parijs ±19 ms |

### Pad pc ↔ game01

| Moment | Resultaat `tailscale ping game01` | Verklaring |
| ------ | --------------------------------- | ---------- |
| Vóór de regel `udp dport 41641 accept` in de firewall van game01 | `via DERP(fra)` | de firewall (`policy drop`) gooide de binnenkomende WireGuard-pakketten van de pc weg; alleen het pad via de relay werkte |
| Na die regel | `via 193.190.135.171:41641` (direct) | hole punching lukt; het verkeer gaat rechtstreeks |

Les: een direct pad hangt niet alleen van de NAT af, ook van de eigen hostfirewall. De regel staat daarom op de drie VM's (`docs/uitleg/21-firewall.md`, rij 25 van `docs/network/zones-access-matrix.md`).

Opmerking: de beheer-pc zit via de school-VPN (NetBird, `wt0`) ook in het lab. Het direct pad op school loopt dus over het schoolnetwerk. Een meting vanaf een echt extern netwerk is nodig om te zien wat een speler thuis krijgt.

## Meting 2: extern toestel (nog uit te voeren)

Op de gsm via 4G, aangemeld met een testaccount (geen schoolwifi, geen school-VPN).

| Controle | Resultaat |
| -------- | --------- |
| `netcheck` (of de app: Network diagnostics) | _nog in te vullen_ |
| Pad naar game01 (direct / DERP / regio) | _nog in te vullen_ |
| Pad naar edge01 | _nog in te vullen_ |
| Minecraft join via `mc.pixelpeak.test` | _nog in te vullen_ |

## Zichtbaarheidstabel

Wat ziet elke partij als een speler via Tailscale naar `mc.pixelpeak.test` of `join.pixelpeak.test` gaat? Eerste versie, aan te vullen na meting 2.

| Partij | Ziet wel | Ziet niet |
| ------ | -------- | --------- |
| Lokaal netwerk van de speler (wifi, 4G-cel) | dat er UDP-verkeer is naar een publiek adres (school-NAT of DERP), hoeveel en wanneer | inhoud, hostnamen binnen de tailnet, welke dienst |
| ISP van de speler | hetzelfde als het lokale netwerk; ook de DNS-vragen naar de coördinatieserver van Tailscale | inhoud van het WireGuard-verkeer |
| Tailscale-coördinatieserver | welke toestellen en accounts in de tailnet zitten, hun publieke adressen en sleutels (publiek deel), de policy, de Split DNS-instelling, wanneer een toestel online is | het eigenlijke verkeer tussen de toestellen (loopt er niet langs) |
| DERP-relay (alleen als er geen direct pad is) | publieke adressen van beide kanten, hoeveelheid en tijdstip van het verkeer | inhoud (end-to-end versleuteld met WireGuard) |
| School-NAT / labnetwerk | UDP-verkeer van en naar de VM's op poort 41641; na DNAT op de VM is het niet meer zichtbaar voor het lab | inhoud |
| Bestemmingsdienst (Traefik, Minecraft) | het Tailscale-adres van de speler (`100.x`) als bronadres, en wat de speler er doet | het echte publieke adres of de locatie van de speler |

## Besluit (voorlopig)

- Op school is het pad direct dankzij easy NAT en de regel voor UDP 41641. DERP is alleen het vangnet.
- De DERP-regio's in de buurt (Amsterdam, Frankfurt, Parijs) houden de vertraging laag als er toch via de relay gegaan wordt.
- Na meting 2 vullen we aan: krijgt een extern toestel ook een direct pad?
