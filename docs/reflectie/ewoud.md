# Bijdrage- en reflectienota - Ewoud

> **Ontwerp.** De feiten komen uit de proceslog, de testmatrix en de uitleg 16-23. Op de plaatsen met ✏️ vul ik zelf aan met mijn eigen ervaring; die stukken kan niemand anders schrijven. Haal deze opmerking weg als alles ingevuld is.

## Mijn rol

Ik deed **blok 1: netwerk en game**. Dat is alles tussen de gebruiker en de diensten: de reverse proxy, interne DNS, de firewall op de drie VM's, Tailscale, en daarnaast game01 met Minecraft en de wereldkaart. Samen met Kyell deed ik forward auth (Traefik-kant), de tests en het dossier. Ik ben beheerder van de tailnet.

## Wat ik bouwde

| Onderdeel | Wat | Tests |
|---|---|---|
| game01 | VM 102, Debian 13, vast IP, accounts (ook Kyell en docent), Docker, repo in `/opt` | PVE-01, MGT-01 |
| Traefik (edge01) | één entrypoint, routes voor join, auth, jellyfin, admin, map en dashboard; security-headers; accesslog zonder `Authorization`/`Cookie` en zonder Jellyfin-tokens; geen Docker-socket (file provider) | PRX-01, WEB-01 |
| Forward auth (Traefik-kant) | middleware naar de Authentik-outpost, outpost-router met hogere prioriteit, **strip-middleware** die binnenkomende `X-Authentik-*`-headers weggooit | IAM-02, MAP-03, FAIL-01 (met Kyell) |
| CoreDNS (edge01) | zone `pixelpeak.test`, `acl` (geen open resolver), **split horizon**: lab krijgt labadressen, tailnet krijgt Tailscale-adressen | DNS-01 |
| Firewall (3 VM's) | nftables met een eigen tabel `inet pixelpeak`, `policy drop`, backends alleen vanaf edge01; laden met een automatisch vangnet | SEC-01, SEC-02, PRX-02, PRX-03, WEB-02 |
| Tailscale | tailnet, tags per VM, policy met grants én tests, Split DNS, DNAT op `tailscale0` naar het labadres | VPN-01..04 |
| Minecraft | itzg-image met vaste versie, RCON uit, whitelist live beheerd, limieten | MC-01, MC-02 |
| Wereldkaart | BlueMap-render als eenmalige taak (wereld alleen-lezen), statische nginx, achter forward auth | MAP-01..03 (met Kyell) |
| Metingen | listeners vóór en na, VPN-analyse (school en 4G), herstarttests | - |
| Documentatie | uitleg 16, 17 en 19-23, ADR-B1-01..10, runbook, zones-matrix, testmatrix, proceslog | - |

## Samenwerking

- Kyell en ik verdeelden het werk in twee blokken met vaste raakvlakken: hostnames, poorten van media01, trusted proxy, de firewall van media01 en de outpost. Dat stond in `plan-blok1.md` (§6), zodat elk wist waar hij op wachtte.
- Blok 2 hing af van mijn Traefik en DNS. Daarom deed ik die eerst, vóór de firewall en Tailscale.
- De firewall van media01 schreef ik, maar het zijn Kyells diensten: ik laadde ze pas met zijn medeweten, en testte daarna zijn diensten mee (IAM-02c).
- Kyell zette alle VM's om naar rootless Docker. Dat veranderde mijn ontwerp (geen aparte Docker-keten meer, geen tweede Traefik-entrypoint). We legden dat vast in ADR's in plaats van het stil aan te passen.
- De proceslog gaf regelmatig mergeconflicten, omdat we allebei onderaan schreven. Telkens beide stukken behouden.

✏️ *Hoe verliep de samenwerking voor mij? Wat werkte goed in de communicatie, wat zou ik anders afspreken?*

## Wat ging goed

- **Eerst IP, dan naam; eerst positief, dan negatief.** Elke route eerst met `curl -H "Host: ..."` op het IP, daarna via DNS. Elke regel ook bewijzen met een deny (poort dicht, groep ontbreekt).
- **Kleine stappen met een vangnet.** Een firewall laden met een timer die de tabel na 5 minuten weer verwijdert. Ik heb mezelf nooit buitengesloten.
- **Verdediging in lagen.** Een dienst is pas bereikbaar als de Tailscale-policy, de firewall op de VM en (voor admin/kaart) Authentik het allemaal toelaten. Elke laag apart getest.
- **Herstarttests.** Firewall, Tailscale en containers komen vanzelf terug na een herstart; zo weet je dat de configuratie echt persistent is.

✏️ *Waar ben ik zelf het meest tevreden over, en waarom?*

## Wat was moeilijk

- **Rootless Docker en Tailscale.** Minecraft ook op het Tailscale-adres publiceren liet de container crashen: rootless kan dezelfde poort niet op twee hostadressen publiceren. Opgelost met DNAT in de firewall; het bronadres blijft daarbij bewaard.
- **DNS die "verkeerd" antwoordde.** Via Tailscale kreeg ik labadressen terug. De oorzaak zat niet in CoreDNS, maar op mijn eigen pc: Windows stuurde de vraag via een oude NRPT-regel (zelfs met `-Server`). Later blokkeerde een NRPT-regel van een vorige tailnet de nieuwe. `Get-DnsClientNrptPolicy` toont wat echt gebruikt wordt.
- **Het netwerk van de school.** Mijn pc komt via de school-VPN binnen als `10.21.2.100`, gedeeld door alle gebruikers, en in een `100.x`-reeks die overlapt met Tailscale. En de naam `game01` wijst in de lab-DNS naar de VM van een andere groep. Altijd met IP's of eigen aliassen werken.
- **BlueMap op Minecraft 26.x.** Andere mapindeling van de wereld en een wereldmap die alleen de Minecraft-gebruiker mag lezen. Opgelost met één capability (`DAC_READ_SEARCH`) in plaats van rechten op de wereld te wijzigen.
- **Een 504 die niets met mijn wijziging te maken had.** Tijdens de Tailscale-tests stond media01 uit (OOM op de host). Laag per laag zoeken voorkwam dat ik mijn eigen configuratie de schuld gaf.

✏️ *Wat vond ik persoonlijk het moeilijkst, en hoe ben ik daarmee omgegaan?*

## Wat ik leerde

| Onderwerp | Inzicht |
|---|---|
| Firewall | Een eigen tabel beheren in plaats van `flush ruleset`: Docker en Tailscale hebben hun eigen regels. Nooit `systemctl restart nftables` op een systeem met andere tabellen. |
| NAT | DNAT verandert de bestemming, niet de bron: de backend ziet nog wie er echt komt. Daar hangen de firewallregels en de trusted proxy van af. |
| DNS | Split horizon: dezelfde naam, een ander antwoord per netwerk. Altijd ook nakijken welke resolver de client echt gebruikt. |
| VPN | Een direct pad hangt niet alleen van de NAT af, maar ook van de eigen hostfirewall (UDP 41641). DERP is een vangnet, geen fout. |
| Zero trust | Netwerktoegang (Tailscale) en identiteit (Authentik) zijn aparte lagen; offboarding moet in elke laag gebeuren. |
| Werkwijze | Een stap is pas klaar na een postcheck en een herstarttest; alles opschrijven terwijl het gebeurt, ook de fouten. |

✏️ *Welk inzicht neem ik mee naar mijn stage of job?*

## Wat ik anders zou doen

- **Vroeg vastleggen of Docker rootless wordt.** Mijn eerste ontwerp (aparte keten vóór Docker, tweede entrypoint) moest ik herzien.
- **Bij DNS-problemen eerst de client nakijken** (NRPT, cache, welke server) en pas daarna de server.
- **Het bronadres meten vóór ik firewallregels schrijf.** De NAT van de school-VPN zag ik pas na de eerste meting.
- **Afspraken over de proceslog**, bijvoorbeeld per dag één blok per persoon, om mergeconflicten te vermijden.

✏️ *Nog iets dat ik anders zou aanpakken?*

## Tijd

✏️ *Ongeveer hoeveel uur heb ik aan het project gewerkt, en waar ging de meeste tijd naartoe?*
