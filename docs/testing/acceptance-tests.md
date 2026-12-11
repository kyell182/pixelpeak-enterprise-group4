# Acceptatietests - centrale testmatrix

Alle verplichte tests uit de opdracht (§7) op één plaats. Per test: datum, uitvoerder, identiteit, actie, verwacht en werkelijk resultaat, status en bewijs. Details staan in de uitleg en de proceslog; bewijsbestanden in [`bewijs/`](bewijs/README.md).

Laatst bijgewerkt: 2026-12-11

**Status:** `PASS` = geslaagd, `FAIL` = mislukt, `BLOCKED` = kan nog niet uitgevoerd worden, `OPEN` = nog niet uitgevoerd, `DEELS` = een deel geslaagd, de rest open.

**Identiteiten:** Authentik-testaccounts `test-media`, `test-playtester`, `test-map`, `test-admin`, `test-pending` (blok 2, uitleg 12). Tailscale: teamaccount (beheer-pc) en een apart testaccount op een iPhone (4G), na de tests weer verwijderd. Geen wachtwoorden, e-mailadressen of whitelistnamen in deze matrix.

## Overzicht

| ID | Type | Status | Datum | Door |
| --- | --- | --- | --- | --- |
| PVE-01 | resource | PASS (na herziening) | 2026-12-08 / 11 | Ewoud, Kyell |
| SEC-01 | negatief | PASS | 2026-12-11 | Ewoud |
| SEC-02 | negatief | PASS | 2026-12-09 / 11 | Kyell |
| MGT-01 | positief | PASS | 2026-12-11 | Ewoud |
| VPN-01 | positief | PASS | 2026-12-11 | Ewoud + Kyell |
| VPN-02 | positief | PASS | 2026-12-11 | Ewoud |
| VPN-03 | negatief | PASS | 2026-12-11 | Ewoud |
| VPN-04 | gelaagd | PASS | 2026-12-11 | Ewoud + Kyell |
| DNS-01 | positief | PASS | 2026-12-08 / 11 | Ewoud |
| PRX-01 | positief | PASS | 2026-12-08 | Ewoud |
| PRX-02 | negatief | PASS | 2026-12-11 | Ewoud |
| PRX-03 | negatief | PASS | 2026-12-10 / 11 | Ewoud, Kyell |
| WEB-01 | positief | PASS | 2026-12-08 / 11 | Ewoud |
| WEB-02 | segmentatie | PASS | 2026-12-11 | Ewoud |
| JEL-01 | positief | PASS | 2026-12-08 | Kyell |
| JEL-02 | negatief | PASS | 2026-12-08 | Kyell |
| IAM-01 | MFA | PASS | 2026-12-09 | Kyell |
| IAM-02 | negatief | PASS | 2026-12-09 / 11 | Kyell, Ewoud |
| IAM-03 | enrollment | PASS | 2026-12-05 | Kyell |
| IAM-04 | negatief | PASS | 2026-12-05 | Kyell |
| IAM-05 | least privilege | PASS | 2026-12-05 / 11 | Kyell |
| IAM-06 | lifecycle | PASS | 2026-12-05 / 11 | Kyell, Ewoud |
| MAP-01 | positief | PASS | 2026-12-11 | Kyell |
| MAP-02 | negatief | PASS | 2026-12-11 | Kyell |
| MAP-03 | segmentatie | PASS | 2026-12-10 / 11 | Ewoud |
| FAIL-01 | uitval | PASS | 2026-12-11 | Kyell |
| MC-01 | positief | PASS | 2026-12-08 / 11 | Ewoud |
| MC-02 | negatief | PASS | 2026-12-08 / 11 | Ewoud |

## Details

### PVE-01 - resourcebudget

- **Precondities:** de drie VM's draaien met alle diensten.
- **Actie:** RAM, CPU en schijf van de Proxmox-host meten, in rust en onder belasting.
- **Verwacht:** de drie VM's blijven samen binnen het budget, geen OOM.
- **Werkelijk:** 2026-12-08 in rust OK; daarna twee harde stops van media01 (OOM op de host, 2026-12-08 22:21 en vóór 2026-12-11 11:28) -> **FAIL**. Maatregel 2026-12-11 (met toestemming docent): guest agent + ballooning op de drie VM's, host 86,1 % -> 77,4 % RAM.
- **Status:** PASS na herziening (2026-12-11). Basis: meting na guest agent + ballooning (host 77,4 % RAM, geen swap, alle diensten OK, geen OOM meer) en minimum game01 verhoogd naar 3072 MiB (Minecraft mag tot 2,5 GB). Een aparte belastingtest (Minecraft + Jellyfin + kaart tegelijk) wordt niet herdaan (beslist 2026-12-11); tijdens de demo houden we het RAM van de host in Proxmox in het oog.
- **Bewijs:** [`resource-budget.md`](../architecture/resource-budget.md), proceslog 2026-12-08 en 2026-12-11.

### SEC-01 - guest bereikt geen interne of managementzone

- **Identiteit:** niet-aangemelde client in het lab / school-VPN (`10.21.2.100`), geen Tailscale.
- **Actie:** `Test-NetConnection` naar 8082, 8096 (media01), 8080, 25575 (game01), 8080 (edge01).
- **Verwacht:** allemaal `False`; alleen 80 (Traefik), 53 (DNS) en 25565 open.
- **Werkelijk:** allemaal `False` (2026-12-10 game01/edge01, 2026-12-11 media01).
- **Status:** PASS. **Bewijs:** [uitleg 21](../uitleg/21-firewall.md) Controle, [zones-access-matrix](../network/zones-access-matrix.md).

### SEC-02 - staff of playtester bereikt geen beheerinterface

- **Identiteit:** `test-media`, `test-playtester`.
- **Actie:** inloggen op `admin.pixelpeak.test` en `traefik.pixelpeak.test`.
- **Verwacht:** geweigerd door Authentik.
- **Werkelijk:** geweigerd (IAM-01 2026-12-09, PRX-03 dashboard 2026-12-11).
- **Status:** PASS. **Bewijs:** `bewijs/2026-12-09-IAM-01-test-media-geweigerd.png`, proceslog 2026-12-11.

### MGT-01 - IT-beheerder bereikt de VM via SSH

- **Identiteit:** Ewoud (sleutel), via school-VPN en via Tailscale (`group:it-admins`).
- **Actie:** `ssh` naar de drie VM's op het labadres en op het Tailscale-IP.
- **Verwacht:** login met sleutel; wachtwoord geweigerd.
- **Werkelijk:** labadres OK (drie VM's), Tailscale 22 `True` (drie VM's, 2026-12-11); wachtwoordpoging `Permission denied (publickey)` (Kyell, 2026-12-11).
- **Status:** PASS. **Bewijs:** [uitleg 23](../uitleg/23-tailscale.md) Controle, proceslog "SSH alleen nog met sleutels".

### VPN-01 - media-user bereikt Jellyfin via Tailscale, via Authentik

- **Identiteit:** Tailscale-testaccount zonder groep + Authentik `test-media`.
- **Actie:** op de gsm (4G) `http://jellyfin.pixelpeak.test` openen, inloggen via SSO, testbestand afspelen.
- **Verwacht:** Split DNS -> edge01-TS-IP, Traefik, doorverwijzing naar Authentik, daarna afspelen.
- **Werkelijk:** 2026-12-11, iPhone op 4G met een apart Tailscale-testaccount zonder groep: `jellyfin.pixelpeak.test` toont de Jellyfin-login met de knop "inloggen met PixelPeak-account", die naar Authentik gaat; Authentik toont `test-media` alleen de app Jellyfin. Pad edge01 <-> gsm direct ([vpn-analyse](../network/vpn-analyse.md)). Na de SSO-login met `test-media` speelt het testbestand af; ook bevestigd door Kyell op een Android-gsm in de tailnet.
- **Status:** PASS. **Bewijs:** `bewijs/2026-12-11-VPN-01-gsm-tailscale-jellyfin.jpg`.

### VPN-02 - playtester bereikt game01 op 25565 via Tailscale

- **Identiteit:** Tailscale-account in `group:minecraft`.
- **Actie:** `Test-NetConnection mc.pixelpeak.test -Port 25565` en joinen.
- **Verwacht:** `True`, join lukt (whitelist).
- **Werkelijk:** met het teamaccount (in `group:minecraft`): `True` en join OK via `mc.pixelpeak.test` (2026-12-11). Met het aparte testaccount (iPhone, 4G) na toevoegen aan `group:minecraft`: `100.83.233.91:25565` open, `:22` en `:8080` dicht; pad game01 <-> gsm direct (2026-12-11). Joinen kon niet vanaf de gsm (geen Java-client).
- **Status:** PASS. **Bewijs:** [vpn-analyse](../network/vpn-analyse.md).

### VPN-03 - media-only bereikt Minecraft niet

- **Identiteit:** Tailscale-testaccount zonder `group:minecraft`.
- **Actie:** `Test-NetConnection 100.83.233.91 -Port 25565`.
- **Verwacht:** `False` (policy: geen grant).
- **Werkelijk:** 2026-12-11, iPhone op 4G, testaccount zonder groep: game01 `100.83.233.91` alle poorten dicht (ook 25565), media01 `100.84.254.74` alle poorten dicht, edge01 alleen 53 en 80 open. Policy-test (`deny tag:game:25565`) in [tailscale-policy.md](../access/tailscale-policy.md).
- **Status:** PASS. **Bewijs:** [vpn-analyse](../network/vpn-analyse.md).

### VPN-04 - playtester: proxy ja, Jellyfin nee, SSH nee

- **Identiteit:** Tailscale-testaccount in `group:minecraft` + Authentik `test-playtester`.
- **Actie:** `join.pixelpeak.test` (200), `jellyfin.pixelpeak.test` inloggen (geweigerd), `ssh` naar game01-TS-IP (geweigerd).
- **Werkelijk:** netwerkdeel 2026-12-11 (testaccount in `group:minecraft`): join werkt, game01 `:22` dicht. Authentik-deel: `test-playtester` wordt via Tailscale geweigerd voor Jellyfin (ook via het lab, JEL-02).
- **Status:** PASS.

### DNS-01 - Split DNS

- **Actie:** naam opvragen in het lab (`10.20.27.131`) en in het tailnet (zonder `-Server`).
- **Verwacht:** lab -> labadressen, tailnet -> Tailscale-adressen.
- **Werkelijk:** lab 2026-12-08: webnamen -> `10.20.27.131`, `mc` -> `10.20.27.133`. Tailnet 2026-12-11: `join`/`auth` -> `100.126.178.81`, `mc` -> `100.83.233.91`.
- **Status:** PASS. **Bewijs:** [uitleg 20](../uitleg/20-dns.md), [uitleg 23](../uitleg/23-tailscale.md).

### PRX-01 - Traefik routeert alle diensten

- **Actie:** `curl -I` naar join, auth, jellyfin, admin, map.
- **Verwacht:** join `200`, de rest `302` (naar Authentik of de eigen login).
- **Werkelijk:** zoals verwacht (2026-12-08; opnieuw na de firewall 2026-12-10/11). Onbekende host -> `404`.
- **Status:** PASS. **Bewijs:** [uitleg 19](../uitleg/19-traefik.md).

### PRX-02 - Jellyfin 8096 niet rechtstreeks

- **Actie:** `Test-NetConnection 10.20.27.132 -Port 8096` (lab) en naar `100.84.254.74` (Tailscale).
- **Werkelijk:** beide `False` (2026-12-11).
- **Status:** PASS.

### PRX-03 - database-, uitnodigings-, kaartbackend en dashboard niet breed bereikbaar

- **Werkelijk:** 5432 niet gepubliceerd (listeners); 8081/8082/8096/9000 alleen vanaf edge01 (nft media01, 2026-12-11); 8080 game01 vanaf de pc `False` (2026-12-10); 8080 edge01 `False`; dashboard alleen `pp-it-admins` met TOTP (Kyell, 2026-12-11).
- **Status:** PASS.

### WEB-01 - uitnodigingspagina zonder login, lab en Tailscale

- **Werkelijk:** lab `200` (2026-12-08); tailnet `curl http://join.pixelpeak.test/` `200` (2026-12-11).
- **Status:** PASS.

### WEB-02 - uitnodigingspagina alleen via edge01

- **Werkelijk:** vanaf edge01 `curl 10.20.27.132:8081` `200`; vanaf andere bronnen dicht (nft media01, 2026-12-11).
- **Status:** PASS.

### JEL-01, JEL-02, IAM-01..05, MAP-01, MAP-02, FAIL-01 (blok 2)

| ID | Werkelijk | Bewijs |
| --- | --- | --- |
| JEL-01 | `test-media` logt in via OIDC en speelt af | `bewijs/2026-12-08-JEL-01-test-media-sso.png` |
| JEL-02 | `test-playtester` geweigerd | `bewijs/2026-12-08-JEL-02-playtester-geweigerd.png` |
| IAM-01 | adminapp alleen `pp-it-admins` + TOTP | `bewijs/2026-12-09-IAM-01-*` |
| IAM-02 | valse header: zonder sessie, met sessie en rechtstreeks op de backend (IAM-02c, time-out na firewall 2026-12-11) faalt | `bewijs/2026-12-09-IAM-02a/b/c-*.txt` |
| IAM-03 | geldige uitnodiging -> account in `pp-pending-players` | `bewijs/2026-12-05-IAM-03-*` |
| IAM-04 | ongeldige, verlopen, hergebruikte uitnodiging geweigerd | `bewijs/2026-12-05-IAM-04-*` |
| IAM-05 | pending: geen Jellyfin, kaart, admin (2026-12-11) | `bewijs/2026-12-11-IAM-05-*` |
| MAP-01 | `test-map` ziet de kaart | proceslog 2026-12-11 |
| MAP-02 | `test-playtester` en `test-media` geweigerd | proceslog 2026-12-11 |
| FAIL-01 | Authentik uit: join `200`, admin/map/traefik `500`, nieuwe Jellyfin-login faalt; terug na start | proceslog 2026-12-11 |

### IAM-06 - lifecycle

- **Werkelijk:** Authentik-deel PASS (2026-12-05: goedkeuring en deactivatie, sessie beëindigd). Jellyfin-deel PASS (2026-12-11, `test-media`): een open Jellyfin-sessie blijft werken na deactivatie in Authentik (Jellyfin houdt een eigen token bij), een nieuwe login wordt geweigerd; na "Deze gebruiker uitschakelen" in Jellyfin valt de sessie terug op het loginscherm. Offboarding-volgorde: Authentik deactiveren -> Jellyfin uitschakelen -> Tailscale en whitelist (uitleg 14, `enrollment-lifecycle.md`).
- **Bewijs:** `bewijs/2026-12-05-IAM-06-*`, `bewijs/2026-12-11-IAM-06-*`.
- **Werkelijk (Tailscale, 2026-12-11, Ewoud):** testaccount uit `group:minecraft` -> `25565` meteen dicht; toestel verwijderd uit het tailnet -> `join` en edge01 `:80` niet meer bereikbaar, toestel weg uit `tailscale status` op edge01 ([vpn-analyse](../network/vpn-analyse.md)). Whitelist-deel: naam verwijderd -> speler meteen gekickt (2026-12-08, [uitleg 17](../uitleg/17-minecraft.md)).
- **Status:** PASS.

### MAP-03 - kaartbackend niet rechtstreeks, geen header-vertrouwen

- **Werkelijk:** 8080 vanaf de pc `False`, log `DPT=8080` gedropt (2026-12-10); via Tailscale `False` (policy, 2026-12-11). De backend is statische nginx zonder identity-logica; Traefik stript `X-Authentik-*` vóór forward auth.
- **Status:** PASS. **Bewijs:** [uitleg 21](../uitleg/21-firewall.md), [uitleg 22](../uitleg/22-wereldkaart.md).

### MC-01 - gewhiteliste speler joint

- **Werkelijk:** Ewoud (gelicentieerde Java-client) joint lokaal (2026-12-08) en via Tailscale met `mc.pixelpeak.test` (2026-12-11).
- **Status:** PASS.

### MC-02 - niet-toegelaten externe gebruiker en RCON

- **Werkelijk:** RCON uit, 25575 `False` (2026-12-10); niet-gewhiteliste speler geweigerd, verwijderen = gekickt (lokaal, 2026-12-08).
- **Werkelijk (extern, 2026-12-11):** testaccount zonder `group:minecraft` op 4G: `25565` op game01 dicht (= VPN-03).
- **Status:** PASS.
