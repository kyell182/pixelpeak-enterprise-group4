# VPN-analyse Tailscale

Fase 9 van `docs/plan-blok1.md`. De vraag: welk pad neemt het Tailscale-verkeer echt (direct, peer relay of DERP), en wie ziet wat onderweg? We forceren niets (Ch7): we meten wat Tailscale zelf kiest.

Status: **meting op school en op 4G gedaan (2026-12-11)**.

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

Opmerking: de beheer-pc zit via de school-VPN (NetBird, `wt0`) ook in het lab. Het direct pad op school loopt dus over het schoolnetwerk. Daarom ook een meting vanaf een echt extern netwerk (meting 2).

## Meting 2: extern toestel (2026-12-11)

Een iPhone via 4G (wifi uit, geen school-VPN), aangemeld met een apart testaccount in de tailnet (eerst zonder groep, dus alleen `autogroup:member`). Het publieke adres van de gsm noteren we als `<4G-ip>`.

Op edge01:

```bash
tailscale status | grep -v '^#'
tailscale ping -c 5 100.65.197.88
```

| Onderdeel | Betekenis |
| --------- | --------- |
| `grep -v '^#'` | verbergt de commentaarregels van `tailscale status` |
| `tailscale ping -c 5 <ip>` | maximaal 5 pings over Tailscale; stopt zodra er een direct pad is |

| Controle | Resultaat |
| -------- | --------- |
| Pad edge01 ↔ gsm | `pong from iphone-14-pro (100.65.197.88) via <4G-ip>:64755 in 147ms` = **direct**, geen DERP |
| Pad beheer-pc ↔ edge01 (op dat moment niet via school-VPN) | `direct 10.10.227.63:41641` |
| Pad game01 ↔ gsm (na toevoegen aan `group:minecraft`) | `via <4G-ip>:64755 in 196ms` = **direct** |
| Minecraft join via `mc.pixelpeak.test` | niet vanaf de gsm (geen Java-client); join via Tailscale wel OK vanaf de beheer-pc (MC-01) |

Verklaring: ook achter de NAT van de mobiele operator lukt hole punching, omdat edge01 achter de easy NAT van de school zit en UDP 41641 binnen mag. De 147 ms is de eerste ping, inclusief het opzetten van het pad; 4G voegt zelf al vertraging toe.

### Wat de gsm mag (VPN-03, zelfde meting)

| Doel (Tailscale-adres) | Resultaat | Verklaring |
| ---------------------- | --------- | ---------- |
| edge01 `100.126.178.81` | alleen 53 en 80 open | grant `autogroup:member` -> `tag:edge` tcp 80, tcp/udp 53 |
| game01 `100.83.233.91` | alles dicht | testaccount (nog) niet in `group:minecraft` |
| media01 `100.84.254.74` | alles dicht | geen grant naar `tag:media`: Jellyfin alleen via Traefik |

Daarna het testaccount in de admin toegevoegd aan `group:minecraft` (rol playtester, VPN-02):

| Doel | Resultaat | Verklaring |
| ---- | --------- | ---------- |
| game01 `100.83.233.91:25565` | **open** | grant `group:minecraft` -> `tag:game` tcp 25565 |
| game01 `:22`, `:8080` | dicht | geen grant; de kaart loopt alleen via Traefik en forward auth |

### Offboarding (IAM-06, Tailscale-deel)

| # | Actie in de admin | Controle | Resultaat |
| - | ----------------- | -------- | --------- |
| 1 | testaccount uit `group:minecraft` | gsm -> `100.83.233.91:25565` | weer dicht |
| 2 | toestel iphone-14-pro verwijderd | gsm -> `join.pixelpeak.test`, `100.126.178.81:80` | niet meer bereikbaar |
| 3 | - | `tailscale status` op edge01 | gsm staat niet meer in de lijst |

Een rol intrekken (stap 1) en een toestel verwijderen (stap 2) werken dus meteen, zonder iets op de VM's te wijzigen.

Via de browser (vóór de groepswijziging): `join.pixelpeak.test` werkt, `jellyfin.pixelpeak.test` toont de Jellyfin-login met de knop naar Authentik, `admin.pixelpeak.test` stuurt naar Authentik en weigert `test-media`. Authentik toont `test-media` alleen de Jellyfin-app.

## Zichtbaarheidstabel

Wat ziet elke partij als een speler via Tailscale naar `mc.pixelpeak.test` of `join.pixelpeak.test` gaat? Bevestigd met meting 2: in geen enkele meting was een DERP-relay nodig.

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
- Ook een extern toestel op 4G krijgt een direct pad naar edge01 (meting 2). DERP was in geen enkele meting nodig, behalve vóór de 41641-regel.
