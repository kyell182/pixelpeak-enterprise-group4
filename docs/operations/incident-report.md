# Incidentrapporten

Hier beschrijven we de twee grootste problemen die we tegenkwamen. We tonen telkens hoe we stap voor stap naar de oorzaak zochten. Onderaan staat een tabel met kleinere problemen. Meer details staan in de [proceslog](../process-log.md).

| # | Incident | Lagen | Datum | Status |
|---|---|---|---|---|
| 1 | Websites geven `504`: media01 wordt gedood door de Proxmox-host (geheugentekort) | DNS -> Traefik -> netwerk -> VM -> hypervisor | 2026-12-08 tot 2026-12-11 | opgelost |
| 2 | Inloggen in Jellyfin via Authentik blijft hangen op "Logging in..." | browser -> Jellyfin-plugin -> Traefik-headers | 2026-12-08 | opgelost |

---

## Incident 1: `504` door een OOM-kill van media01 op de Proxmox-host

### Samenvatting

Twee keer viel media01 plots weg. Alle diensten op media01 (uitnodigingspagina, Authentik, Jellyfin, adminapp) gaven via Traefik een `504`. De oorzaak lag niet in onze VM's maar in de hypervisor: de Proxmox-host had minder RAM dan de VM's samen kregen, had geen swap, en zijn OOM-killer stopte het grootste VM-proces: media01. We losten het op met de QEMU guest agent en ballooning (met toestemming van de docent).

### Impact

- Alle diensten op media01 onbereikbaar tot iemand de VM opnieuw startte (de eerste keer ±4 minuten, de tweede keer onbekend lang, ergens tussen 8 en 11 december).
- Geen dataverlies: de containers kwamen na de herstart vanzelf terug (`healthy`), rootless Docker startte via linger.
- Wel risico: een VM die hard gestopt wordt, kan een database (PostgreSQL van Authentik) beschadigen.

### Tijdlijn

| Wanneer | Wat |
|---|---|
| 2026-12-08, overdag | Ewoud meet de host: 13 GiB RAM, 5,5 GiB vrij met alle VM's actief |
| 2026-12-08, 22:19 | Traefik-log: `join` geeft nog `200` |
| 2026-12-08, 22:21:37 | Kernellog van de host: `Out of memory: Killed process ... (kvm)`, cgroup `/qemu.slice/101.scope` (= media01), 5,75 GB RAM |
| 2026-12-08, ±22:22 | Traefik geeft `504` voor `join.pixelpeak.test` |
| 2026-12-08, 22:25:21 | media01 met de hand opnieuw gestart (Proxmox Task History) |
| 2026-12-08, 22:35 | Melding met bewijs naar de docent: de host heeft nog maar 10 GiB |
| tussen 2026-12-08 22:25 en 2026-12-11 11:28 | Tweede harde stop van media01 (`last -x`: sessie eindigt met `crash`); Ewoud zag tijdens zijn Tailscale-tests "`504`, media01 staat uit" |
| 2026-12-11, 14:06 | Host op 86,1 % RAM |
| 2026-12-11, 14:16-14:25 | Guest agent + ballooning op edge01, media01 en game01 (toestemming docent) |
| 2026-12-11, 14:32 | Host op 77,4 % RAM, alle diensten OK |
| 2026-12-11, 15:55 | Minimum van game01 verhoogd naar 3 GiB (Minecraft had te weinig) |

### Diagnose, laag per laag

We gingen van de gebruiker naar de hardware en sloten telkens een laag uit.

```mermaid
flowchart LR
    B["Browser<br/>504"] --> D["DNS<br/>naam OK"]
    D --> T["Traefik<br/>router OK,<br/>backend antwoordt niet"]
    T --> N["edge01 -> media01:8081<br/>geen antwoord"]
    N --> V["media01<br/>crash, geen logs"]
    V --> H["Proxmox-host<br/>OOM-kill kvm 101"]
    style H fill:#fbebeb
```

| Laag | Wat we testten | Resultaat | Conclusie |
|---|---|---|---|
| DNS | `join.pixelpeak.test` oplossen | juist adres (`10.20.27.131`) | niet de oorzaak |
| Traefik | accesslog | router `join@file`, backend `http://10.20.27.132:8081`, `504` = Gateway Timeout | Traefik werkt, maar de backend antwoordt niet |
| Netwerk | vanaf edge01 rechtstreeks naar media01:8081 | geen antwoord | media01 zelf is weg |
| VM media01 | `last -x` en `journalctl -b -1` na de herstart | sessie eindigt met `crash`; laatste logregel 22:17 (cron), daarna niets: geen shutdown, geen kernelfout, geen OOM in de VM | de VM is van buitenaf gestopt |
| Proxmox | Task History van VM 101 | geen Stop of Reset door iemand, alleen onze Start om 22:25 | geen mens heeft de VM gestopt |
| Host | kernellog van de host (lezen, niets gewijzigd) | `Out of memory: Killed process (kvm)` voor VM 101 | de host heeft media01 gedood |

### Oorzaak

- Te weinig RAM op de host. De VM's kregen samen 10,5 GiB vast RAM (ballooning uit). Daarbij komen nog de ZFS-cache (±1,3 GiB) en Proxmox zelf. De host had op 8 december nog maar 10 GiB, terwijl Ewoud eerder die dag 13 GiB mat.
- Geen swap op de host. Raakt het RAM op, dan grijpt de OOM-killer meteen in. Die kiest het grootste proces: de KVM van media01 (5,5 GiB).
- Ballooning uit. Een VM houdt elk stuk RAM vast dat hij ooit aanraakte (Linux vult het met cache). Na een tijd gebruikt elke VM dus zijn volledige toewijzing, ook als de diensten erin weinig nodig hebben. Zonder ballooning kan de host dat niet terugvragen.

### Oplossing

| Wanneer | Maatregel | Waarom |
|---|---|---|
| meteen | media01 opnieuw starten, containers nakijken (`healthy`) | diensten terug |
| meteen | melding aan de docent, niets op de host gewijzigd | de host is van de docent |
| 2026-12-11 | QEMU guest agent in de drie VM's | Proxmox ziet het echte RAM-gebruik in de VM |
| 2026-12-11 | ballooning aan met een minimum: edge01 1 GiB, media01 3 GiB, game01 3 GiB | bij tekort neemt de host eerst ongebruikt RAM terug, in plaats van een VM te doden |
| 2026-12-11 | minimum game01 van 2 naar 3 GiB, live met `balloon 3072` in de Monitor van de VM | Minecraft mag tot 2,5 GB; met 2 GiB had de VM zelf te weinig |
| al eerder | `mem_limit` op elke container, vaste Java-heap voor Minecraft | één dienst kan niet de hele VM opslorpen |

Details: [`resource-budget.md`](../architecture/resource-budget.md#beslissing-2026-12-11-guest-agent-en-ballooning-op-alle-vms).

### Bewijs

- `docs/testing/bewijs/2026-12-08-proxmox-task-history-media01.png`: geen Stop door een persoon
- `docs/testing/bewijs/2026-12-11-proxmox-geheugen-voor-ballooning.png` en `...-na-ballooning.png`: 86,1 % -> 77,4 %
- Proceslog 2026-12-08 ("Incident: media01 harde stop") en 2026-12-11

### Wat we leerden

- Bij een `504` dachten we eerst aan Traefik, maar de fout zat erachter. Voortaan testen we eerst de backend rechtstreeks vanaf edge01. In de accesslog van Traefik zie je welke router en welke backend gebruikt werden.
- Als een VM crasht zonder dat er iets in zijn eigen logs staat, moet je bij de hypervisor gaan kijken: de Task History in Proxmox en het kernellog van de host.
- We gingen ervan uit dat er geen overcommit kon zijn omdat ballooning uit stond. Dat klopte alleen zolang de host genoeg RAM had. Toen de host minder RAM kreeg, liep het mis. Daarom meten we nu op vaste momenten en schrijven we de meting op.
- Het minimum dat we eerst voor game01 kozen (2 GiB), was te laag voor Minecraft. Bij ballooning moet je het minimum afstemmen op wat er in de VM draait.

### Nog open

- Geen aparte belastingtest (beslist 2026-12-11). De minimums samen zijn 7 GiB, krap onder de 10,17 GiB van de host: tijdens de demo het RAM van de host in Proxmox in het oog houden.

---

## Incident 2: Jellyfin-login via Authentik blijft hangen

### Samenvatting

Na het instellen van OIDC bleef de knop "Inloggen met PixelPeak-account" hangen op "Logging in...". De oorzaak was een security-header van Traefik: `X-Frame-Options: DENY` verbood de pagina die de SSO-plugin in een iframe laadt. We zetten de header op `SAMEORIGIN`.

### Diagnose

| Laag | Wat we zagen | Conclusie |
|---|---|---|
| Authentik | login lukte, doorverwijzing naar Jellyfin | Authentik werkt |
| Jellyfin-logs | geen fout, geen gebruiker aangemaakt | de plugin kreeg de login nooit binnen |
| Browser (F5) | `invalid_grant` | logisch: een OIDC-code mag maar één keer gebruikt worden; geen oorzaak, wel een gevolg van verversen |
| Browserconsole | `Refused to display ... in a frame because it set 'X-Frame-Options' to 'deny'` | de browser blokkeert het iframe van de plugin |
| Traefik | middleware `security-headers` met `frameDeny: true` op het hele entrypoint | oorzaak |

### Oplossing

`frameDeny: true` vervangen door `customFrameOptionsValue: "SAMEORIGIN"` in `edge01/traefik/dynamic/middlewares.yml`: een pagina mag nog altijd niet in een frame van een andere site (bescherming tegen clickjacking blijft), maar wel van dezelfde site. Traefik laadt het bestand live. Daarna lukte de login (JEL-01 PASS).

### Wat we leerden

- Een centrale security-header geldt voor alle diensten. Test na zo'n wijziging ook de logins.
- De browserconsole is bij inlogproblemen vaak sneller dan de serverlogs.
- Het bestand was van Ewoud: wijziging gemeld en uitgelegd in uitleg 19.

---

## Kleinere incidenten

| Datum | Symptoom | Oorzaak | Oplossing | Les |
|---|---|---|---|---|
| 2026-12-03, 2026-12-07 | `apt update`: "Temporary failure resolving" (edge01, game01) | geen `nameserver` in `/etc/resolv.conf`; DHCP-client herschreef het bestand | `nameserver 10.20.0.1` instellen na het vaste IP en de herstart | na een vast IP altijd herstarten en `resolv.conf` nakijken |
| 2026-12-08 | media01 had een tweede IP `10.20.247.103` | achtergebleven `dhcpcd` van de installatie | `dhcpcd -k`, herstart | `pgrep -a dhcpcd` en `ip -br a` na het vaste IP |
| 2026-12-08 | Minecraft in een herstartlus | naam in `WHITELIST` was geen Java-profiel (fail-closed) | juiste naam; later whitelist live via de console | namen vooraf controleren |
| 2026-12-08 | `502` op auth en jellyfin | containers op media01 waren aan het herstarten | wachten tot `healthy` | bij `502`/`504` eerst de backend testen |
| 2026-12-08 | bron-IP kwam binnen als `172.18.0.1` (rootless) | daemon niet herstart na de override + userland-proxy | `slirp4netns`, `userland-proxy: false`, `br_netfilter` | na een systemd-override altijd herstarten en controleren |
| 2026-12-10 | BlueMap stopte meteen | alleen-lezen config zonder map `packs`; geen leesrecht op de wereld | `.gitkeep`, `cap_add: DAC_READ_SEARCH` | lege mappen bestaan niet in Git |
| 2026-12-10/11 | Minecraft startte niet met een tweede poort op het Tailscale-IP | rootless Docker bindt intern op `10.0.2.100` | DNAT van `tailscale0` naar het labadres | rootless heeft andere netwerkregels |
| 2026-12-11 | Tailscale-DNS gaf labadressen | NRPT-regel in Windows stuurde alles via de school-VPN | NRPT weg, Split DNS in Tailscale | client-instellingen kunnen tests vervalsen |
| 2026-12-11 | gsm via Tailscale: na de Authentik-login terug op het loginscherm van Jellyfin | Jellyfin zag het Tailscale-IP (`100.65.x`) als "op afstand"; externe toegang staat uit | `100.64.0.0/10` toegevoegd aan de LAN-netwerken van Jellyfin | een app kan zelf ook op IP beslissen; nieuwe netwerken (tailnet) daar ook opgeven |
| 2026-12-11 | "Not Found" van Authentik op het dashboard | tikfout in de externe host (`treafik`) | host verbeterd | fail-closed geeft geen reden: letter per letter nakijken |
| 2026-12-11 | pc van Kyell via Tailscale: `auth.pixelpeak.test` gaf een time-out | oude regel in het hosts-bestand (`10.20.27.131`, uit de tijd voor CoreDNS) ging voor op Split DNS | regel uitgeschakeld, DNS-cache gewist | `Resolve-DnsName` zonder en met `-DnsOnly` vergelijken: CNAME + TTL van 7 dagen = hosts-bestand |
