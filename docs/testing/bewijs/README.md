# Bewijsmateriaal

Screenshots en uitvoer bij de acceptatietests. Elk bestand heeft hier een regel met context; een screenshot zonder context is geen bewijs.
Nooit wachtwoorden, tokens, cookies, QR-codes of uitnodigingslinks zichtbaar.

| Bestand | Datum | Test | Uitvoerder | Context | Resultaat |
|---|---|---|---|---|---|
| `2026-12-05-jellyfin-direct-play.png` | 2026-12-05 | (voorbereiding JEL-01) | Kyell | Jellyfin 10.11.11 op media01, rechtstreeks via `10.20.27.132:8096` (nog zonder Traefik/Authentik), account `breakglass-admin`, browser (HTML Video Player), bestand Brementown Musicians (mp4, H264/AAC, 66,3 MiB) | Afspeelmethode: **Direct afspelen**, 0 verloren frames |
| `2026-12-05-authentik-groepen.png` | 2026-12-05 | (voorbereiding IAM) | Kyell | Authentik Admin interface -> Directory -> Groups, ingelogd als akadmin | 5 `pp-`groepen aangemaakt; alleen `pp-it-admins` met superuser-privileges |
| `2026-12-05-authentik-gebruikers.png` | 2026-12-05 | (voorbereiding IAM) | Kyell | Authentik Admin interface -> Directory -> Users, ingelogd als kyell | gebruikers kyell, akadmin, ewoud, docent, 5 testgebruikers en het outpost-serviceaccount |
| `2026-12-05-authentik-groepen-leden.png` | 2026-12-05 | (voorbereiding IAM) | Kyell | Authentik Admin interface -> Directory -> Groups, na aanmaken testgebruikers | `pp-it-admins` 4 leden (kyell, ewoud, docent, test-admin); de andere vier `pp-`groepen elk 1 testgebruiker; alleen `pp-it-admins` en `authentik Admins` superuser |
| `2026-12-05-authentik-enrollment-flow.png` | 2026-12-05 | (voorbereiding IAM-03/04) | Kyell | Authentik -> Flows -> pp-enrollment -> Fasebindingen | 4 fases in volgorde: pp-invitations (10), pp-enrollment-prompt (20), pp-enrollment-write (30), pp-enrollment-login (40) |
| `2026-12-05-IAM-03-pending-groep.png` | 2026-12-05 | IAM-03 | Kyell | uitnodiging `test-kandidaat-1` (eenmalig, kort geldig) gebruikt in privévenster; registratie als `kandidaat1`; daarna als kyell Map -> Groepen -> pp-pending-players | `kandidaat1` staat in `pp-pending-players`, laatste aanmelding 22:07 -> PASS |
| `2026-12-05-IAM-03-uitnodiging-verbruikt.png` | 2026-12-05 | IAM-03 | Kyell | Map -> Uitnodigingen na de registratie | lijst leeg: eenmalige uitnodiging na gebruik verwijderd |
| `2026-12-05-IAM-05-pending-geen-toegang.png` | 2026-12-05 | IAM-05 (deel 1) | Kyell | privévenster, ingelogd als `kandidaat1` (alleen in `pp-pending-players`), `http://10.20.27.132:9000/if/user/#/library` | "Geen beschikbare toepassingen", geen knop naar de Beheerdersinterface -> PASS |
| `2026-12-05-IAM-04-geen-uitnodiging.png` | 2026-12-05 | IAM-04 | Kyell | nieuw privévenster (niet ingelogd), `http://10.20.27.132:9000/if/flow/pp-enrollment/` zonder token | "Aanvraag is geweigerd - Ongeldige uitnodiging/uitnodiging niet gevonden" -> PASS |
| `2026-12-05-IAM-04-ongeldig-token.png` | 2026-12-05 | IAM-04 | Kyell | nieuw privévenster (niet ingelogd), zelfde URL met fictief token `?itoken=12345` | geweigerd met dezelfde melding -> PASS |
| `2026-12-05-authentik-enrollment-diagram.png` | 2026-12-05 | (configuratie IAM-03/04) | Kyell | Authentik -> Flows -> pp-enrollment -> Flow-overzicht -> Diagram, na correctie van de authenticatievereiste | `require_unauthenticated`: niet ingelogd -> 4 fases; ingelogd -> meteen einde van de flow |
| `2026-12-05-IAM-04-ingelogd-geweigerd.png` | 2026-12-05 | IAM-04 (extra) | Kyell | privévenster, ingelogd als `kandidaat1`, na correctie authenticatievereiste naar `require_unauthenticated`, URL `/if/flow/pp-enrollment/` | "Flow is niet van toepassing op de huidige gebruiker" -> PASS |
