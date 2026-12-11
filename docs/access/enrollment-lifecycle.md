# Enrollment en lifecycle

Hoe een kandidaat-playtester van uitnodiging tot gedeactiveerd account gaat (sectie 6.6). Technische details en testbewijs: [`../uitleg/13-authentik-enrollment.md`](../uitleg/13-authentik-enrollment.md) en [`../uitleg/14-authentik-lifecycle.md`](../uitleg/14-authentik-lifecycle.md).

Laatst bijgewerkt: 2026-12-05.

## Toestandsketen

```mermaid
stateDiagram-v2
    [*] --> Uitgenodigd: IT maakt persoonlijke, eenmalige uitnodiging
    Uitgenodigd --> Pending: registratie met geldige uitnodiging
    Uitgenodigd --> [*]: uitnodiging verloopt of wordt verwijderd
    Pending --> Goedgekeurd: IT kent nodige groep(en) toe
    Pending --> Gedeactiveerd: aanvraag afgewezen
    Goedgekeurd --> Gedeactiveerd: offboarding
```

## Overgangen

| Overgang | Wie mag ze uitvoeren | Verwacht audit-event | Toegang voor | Toegang na | Test |
|---|---|---|---|---|---|
| -> Uitgenodigd | IT (`pp-it-admins`) | `model_created` (invitation) | geen | registratieformulier via persoonlijke link | IAM-03 |
| Uitgenodigd -> Pending | kandidaat zelf, alleen met geldige uitnodiging | `model_created` (user), `login` | geen account | account in `pp-pending-players`, **geen** toepassingen | IAM-03, IAM-04, IAM-05 |
| Pending -> Goedgekeurd | IT | `model_updated` op groep (`remove_user` uit pending, `add_user` in nieuwe groep) | geen toepassingen | alleen wat de nieuwe groep toelaat | IAM-06 |
| Goedgekeurd -> Gedeactiveerd | IT | `model_updated` op gebruiker (deactivatie), daarna `login_failed` bij inlogpoging | toepassingen van de groep | geen; bestaande Authentik-sessie beëindigd | IAM-06 |
| Pending -> Gedeactiveerd | IT | `model_updated` op gebruiker | geen toepassingen | geen | - |

## Buiten Authentik

Authentik-groepen geven **geen** Minecraft-netwerktoegang. Bij goedkeuring en offboarding van een playtester beheert IT apart:

| Recht | Waar | Bij goedkeuring | Bij offboarding |
|---|---|---|---|
| Netwerk naar TCP/25565 | Tailscale-gebruikersgroep | toevoegen | verwijderen |
| Spelen op de server | Minecraft-whitelist (game01) | `sudo machinectl shell dockersvc@ /bin/bash -lc 'docker exec --user 1000 minecraft mc-send-to-console whitelist add JavaNaam'` | `sudo machinectl shell dockersvc@ /bin/bash -lc 'docker exec --user 1000 minecraft mc-send-to-console whitelist remove JavaNaam'` + `... kick JavaNaam` |
| VPN-toestel | Tailscale | - | toestel/gebruiker verwijderen |

Whitelist live, zonder herstart (uitleg 17, stap 4). `JavaNaam` = de Java-profielnaam (3-16 tekens, geen spaties), geen Xbox-/Bedrock-gamertag. Antwoord in `docker compose logs --tail 3 minecraft` (als `dockersvc`, in `/opt/pixelpeak-enterprise-group4/game01`; Docker is rootless, uitleg 18): `Added ... to the whitelist` of `That player does not exist`.

## Offboarding van een media-gebruiker (volgorde)

1. Authentik: gebruiker **deactiveren**: geen nieuwe logins, Authentik-sessie weg.
2. Jellyfin: gebruiker **uitschakelen** (Gebruikers -> Gebruiker bewerken -> "Deze gebruiker uitschakelen"): de open sessie eindigt meteen. Een open Jellyfin-sessie overleeft stap 1, want Jellyfin houdt na de OIDC-login een eigen token bij (getest 2026-12-11, IAM-06).
3. Tailscale-groep en Minecraft-whitelist (blok 1).

**Terug toelaten** (bv. na een test): in Authentik **activeren** én in Jellyfin het vinkje "Deze gebruiker uitschakelen" **weghalen**. Alleen Authentik is niet genoeg: de login lukt dan in Authentik, maar Jellyfin weigert (`User account has been disabled`) en de gebruiker komt terug op het loginscherm (gezien 2026-12-11).

## Regels

- Uitnodigingen: persoonlijk, **eenmalig**, **kort geldig**; nooit op de publieke pagina, in Git of in screenshots.
- Ongeldige, verlopen of hergebruikte uitnodigingen worden geweigerd; ingelogde gebruikers kunnen de registratie niet starten.
- Goedkeuren = uit `pp-pending-players` halen en alleen de nodige groep toekennen.
- Offboarden = eerst alle groepen weg, dan deactiveren (niet verwijderen: audit-geschiedenis blijft).

## Getest (2026-12-05)

| Test | Resultaat |
|---|---|
| IAM-03 geldige uitnodiging -> pending | PASS |
| IAM-04 geen / ongeldig / hergebruikt / verlopen / al ingelogd | PASS |
| IAM-05 pending ziet geen toepassingen | PASS (deel 1, 2026-12-05); deel 2 PASS 2026-12-11: `test-pending` geweigerd voor Jellyfin, kaart en adminapp |
| IAM-06 goedkeuring + offboarding in Authentik | PASS (2026-12-05) |
| IAM-06 open Jellyfin-sessie | PASS (2026-12-11): blijft werken na deactivatie in Authentik; eindigt pas als de gebruiker in Jellyfin uitgeschakeld wordt (uitleg 14) |
| IAM-06 Tailscale-groep en whitelist | volgt (blok 1) |
