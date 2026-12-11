# Identity- en toegangsmatrix

Wie mag wat, welk onderdeel dwingt het af (enforcement point) en welke test het bewijst.

Laatst bijgewerkt: 2026-12-05. Status: gebouwd = getest en werkend. Gepland = nog te bouwen of te testen.

## Lagen

Elke laag beantwoordt een andere vraag. Slagen in één laag geeft geen toegang in de volgende.

```mermaid
flowchart LR
    N["1. Netwerk<br/>Tailscale-policy, firewall<br/><i>kan ik het bereiken?</i>"] --> P["2. Proxy<br/>Traefik op edge01<br/><i>welke dienst?</i>"]
    P --> I["3. Identiteit<br/>Authentik<br/><i>wie ben ik, wat mag ik?</i>"]
    I --> AP["4. Applicatie<br/>Jellyfin-rechten, Minecraft-whitelist<br/><i>mag ik in deze app?</i>"]
```

| Laag       | Enforcement point                             | Beslist op basis van                       |
| ---------- | --------------------------------------------- | ------------------------------------------ |
| Netwerk    | Tailscale-policy, firewall op de VM's         | Tailscale-identiteit/groep, bron-IP, poort |
| Proxy      | Traefik (edge01)                              | hostname, route, middleware                |
| Identiteit | Authentik (OIDC, forward auth)                | gebruiker, groep, MFA                      |
| Applicatie | Jellyfin, Minecraft-whitelist, Linux-accounts | app-eigen rechten                          |

## Identiteiten

| Identiteit                               | Groep(en)            | Doel                                |
| ---------------------------------------- | -------------------- | ----------------------------------- |
| `test-pending`, nieuwe kandidaten        | `pp-pending-players` | geregistreerd, nog niet goedgekeurd |
| `test-playtester`                        | `pp-playtesters`     | Minecraft-tester                    |
| `test-media`                             | `pp-media-users`     | Jellyfin-gebruiker                  |
| `test-map`                               | `pp-map-viewers`     | wereldkaart                         |
| `test-admin`, `kyell`, `ewoud`, `docent` | `pp-it-admins`       | beheer                              |
| anoniem (niet ingelogd)                  | -                    | publieke bezoeker                   |

## Matrix

| Dienst                                   | anoniem                        | pending         | playtesters | map-viewers | media-users | it-admins                                 | Enforcement point                                       | Test                         | Status                                   |
| ---------------------------------------- | ------------------------------ | --------------- | ----------- | ----------- | ----------- | ----------------------------------------- | ------------------------------------------------------- | ---------------------------- | ---------------------------------------- |
| Uitnodigingspagina `join.pixelpeak.test` | ja                              | ja               | ja           | ja           | ja           | ja                                         | geen login (statisch); Traefik                          | WEB-01                       | draait op media01; Traefik-route gepland |
| Registratie `pp-enrollment`              | alleen met geldige uitnodiging | nee (al ingelogd) | nee           | nee           | nee           | nee                                         | Authentik: invitation stage + `require_unauthenticated` | IAM-03, IAM-04               | gebouwd                              |
| Authentik gebruikersdashboard            | nee                              | ja (geen apps)   | ja           | ja           | ja           | ja                                         | Authentik login                                         | IAM-05                       | gebouwd                              |
| Authentik beheer                         | nee                              | nee               | nee           | nee           | nee           | ja                                         | Authentik superuser (`pp-it-admins`)                    | SEC-02                       | gebouwd                              |
| Jellyfin `jellyfin.pixelpeak.test`       | nee                              | nee               | nee           | nee           | ja           | nee (tenzij ook media-user)                 | Authentik OIDC + group binding                          | JEL-01, JEL-02, VPN-04       | JEL-01/02 PASS (2026-12-08); VPN-04 volgt |
| Adminapp `admin.pixelpeak.test`          | nee                              | nee               | nee           | nee           | nee           | + TOTP                                  | Traefik forward auth + Authentik groep + MFA            | IAM-01, IAM-02               | IAM-01 en IAM-02 PASS (2026-12-09; rechtstreeks :8082 dicht 2026-12-11) |
| Wereldkaart `map.pixelpeak.test`         | nee                              | nee               | nee           | ja           | nee           | ja (gemotiveerd)                           | Traefik forward auth + Authentik groep                  | MAP-01, MAP-02, MAP-03       | PASS (2026-12-11)                        |
| Minecraft TCP/25565 (via Tailscale)      | nee                              | nee               | ja*          | nee           | nee           | nee                                         | Tailscale-groep + whitelist (niet Authentik)        | VPN-02, VPN-03, MC-01, MC-02 | gepland (blok 1)                         |
| SSH naar de VM's                         | nee                              | nee               | nee           | nee           | nee           | alleen teamleden/docent met Linux-account | Linux-account + SSH-sleutel (niet Authentik)        | MGT-01, VPN-04               | gebouwd (edge01, media01)            |

\* Lidmaatschap van `pp-playtesters` geeft op zich geen Minecraft-toegang: de Tailscale Minecraft-groep en de whitelist worden apart toegekend.

## Regels

- Deny by omission: wie niet uitdrukkelijk toegelaten is, wordt geweigerd.
- Eén groep = één recht: `pp-playtesters` geeft geen Jellyfin of kaart. `pp-media-users` geen kaart. Enz. Testgebruikers zitten elk in precies één groep om dat te bewijzen.
- Identity-headers alleen van Traefik: backends (adminapp, kaart) zijn niet rechtstreeks bereikbaar. Authentik vertrouwt `X-Forwarded-*` alleen van `10.20.27.131`.
- Fail-closed: valt Authentik of de outpost uit, dan gaan Jellyfin-login, adminapp en kaart dicht. De uitnodigingspagina blijft werken (FAIL-01, PASS 2026-12-11: admin/map/traefik `500`, join `200`). Een al open Jellyfin-sessie blijft werken. Nieuwe logins niet.

## Verwijzingen

- Groepen en accounts: [`../uitleg/12-authentik-groepen-accounts.md`](../uitleg/12-authentik-groepen-accounts.md)
- Registratie: [`../uitleg/13-authentik-enrollment.md`](../uitleg/13-authentik-enrollment.md)
- Lifecycle: [`enrollment-lifecycle.md`](enrollment-lifecycle.md)
- Adminapp: [`../uitleg/15-adminapp.md`](../uitleg/15-adminapp.md)
