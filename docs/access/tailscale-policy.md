# Tailscale-policy (tailnet PixelPeak)

Beheer: Ewoud (beheerder), gratis plan. Beslist 2026-12-10. ADR-B1-07 in [plan-blok1.md](../plan-blok1.md).

**Teamaccount (beslist 2026-12-11):** het tailnet staat op een gedeeld teamaccount (Gmail van het project) dat alleen Ewoud en Kyell kennen. Beide teamleden beheren het tailnet met dit account en verbinden er ook hun eigen toestel mee. Zo kan elk teamlid het tailnet beheren als de ander er niet is, zonder een extra admin te moeten aanmaken. In de policy staat dit account als `<team-login>` in `group:it-admins` en `group:minecraft`. Iedereen buiten het team (docent, playtester, media-only) krijgt een **eigen** account via een uitnodiging, zodat hun rechten apart toegekend, getest en ingetrokken kunnen worden.

**Geen e-mailadressen of loginnamen in Git** (opdracht sectie 10). Hieronder staan placeholders (`<team-login>` ...). De echte policy met de echte loginnamen staat alleen in de Tailscale-admin (Access controls).

## Principe

| Wie | Mag naar | Poorten | Daarna beslist |
| --- | --- | --- | --- |
| elk lid van het tailnet (`autogroup:member`) | edge01 (`tag:edge`) | TCP 80 (Traefik), UDP/TCP 53 (CoreDNS) | Authentik (forward auth / OIDC) |
| `group:minecraft` | game01 (`tag:game`) | TCP 25565 | whitelist van de server |
| `group:it-admins` | edge01, media01, game01 | TCP 22 | SSH-sleutel |
| iedereen | al de rest | - | **geweigerd** (geen `*:*`) |

- De VM's zijn **getagde** nodes: ze horen bij het tailnet, niet bij een persoon. Tags kunnen zelf niets starten naar andere tags (geen grant tussen tags); Traefik bereikt de backends via het labnet, niet via Tailscale.
- Geen subnetrouter (`--advertise-routes`), geen exit node: niemand komt via Tailscale in het labnet.
- Media-only gebruikers zijn gewoon leden: ze bereiken Traefik, maar niet Minecraft of SSH (VPN-01, VPN-03).

## Policy (HuJSON, met placeholders)

```hujson
{
  // Echte loginnamen alleen in de Tailscale-admin, nooit in Git.
  "groups": {
    "group:it-admins": ["<team-login>", "<docent-login>"],
    "group:minecraft": ["<team-login>", "<docent-login>", "<playtester-login>"],
  },

  // Alleen de beheerder mag tags uitdelen (via een auth key met tag).
  "tagOwners": {
    "tag:edge":  ["autogroup:admin"],
    "tag:media": ["autogroup:admin"],
    "tag:game":  ["autogroup:admin"],
  },

  "grants": [
    // Alle leden: web en DNS op edge01. Toegang tot de diensten beslist daarna Authentik.
    {"src": ["autogroup:member"], "dst": ["tag:edge"], "ip": ["tcp:80", "udp:53", "tcp:53"]},
    // Minecraft alleen voor de Minecraft-groep. Daarna beslist de whitelist.
    {"src": ["group:minecraft"], "dst": ["tag:game"], "ip": ["tcp:25565"]},
    // SSH-beheer alleen voor IT.
    {"src": ["group:it-admins"], "dst": ["tag:edge", "tag:media", "tag:game"], "ip": ["tcp:22"]},
  ],

  // Tailscale controleert deze tests bij elke wijziging; een policy die ze breekt wordt geweigerd.
  "tests": [
    {
      "src": "<team-login>",
      "accept": ["tag:edge:80", "tag:edge:22", "tag:media:22", "tag:game:22", "tag:game:25565"],
    },
    {
      "src": "<playtester-login>",
      "accept": ["tag:edge:80", "tag:game:25565"],
      "deny":   ["tag:edge:22", "tag:media:22", "tag:game:22", "tag:media:8096"],
    },
    {
      "src": "<media-only-login>",
      "accept": ["tag:edge:80"],
      "deny":   ["tag:game:25565", "tag:edge:22", "tag:media:8096"],
    },
  ],
}
```

De tests voor de playtester en media-only komen erbij zodra die accounts in het tailnet zitten.

## Tweede laag: firewall op de VM's

De policy wordt afgedwongen door Tailscale zelf. De firewall op elke VM ([uitleg 21](../uitleg/21-firewall.md)) laat op de interface `tailscale0` daarnaast alleen dezelfde poorten toe, zodat een fout in de policy niet meteen alles openzet.

## Auth keys

Per VM één key, met de hand aangemaakt in de admin (Settings -> Keys): **niet herbruikbaar**, **niet ephemeral**, **pre-approved**, met de tag van de VM. De key wordt één keer gebruikt (`tailscale up --auth-key=...`) en nooit bewaard of genoteerd. Getagde nodes hebben geen key-expiry.

## Offboarding

Zie [opruimplan.md](opruimplan.md): gebruiker uit de groepen halen, toestel en gebruiker verwijderen in de admin, ongebruikte auth keys intrekken.

## Toestand (2026-12-11)

| Machine | Tag | Tailscale-IP |
| --- | --- | --- |
| edge01 | `tag:edge` | `100.126.178.81` |
| media01 | `tag:media` | `100.84.254.74` |
| game01 | `tag:game` | `100.83.233.91` |

Split DNS: `pixelpeak.test` -> `100.126.178.81`. Toestellen van het team: de laptop van Ewoud en die van Kyell, beide onder het teamaccount. In de groepen staat het teamaccount. Testidentiteit (2026-12-11): een apart account op een iPhone via 4G, eerst zonder groep (media-only), daarna in `group:minecraft` (playtester), daarna eruit gehaald en het toestel verwijderd (offboarding). Resultaten: VPN-01..04 en IAM-06 PASS, zie `docs/network/vpn-analyse.md` en `docs/testing/acceptance-tests.md`. De docent volgt (uitnodiging + groepen).
