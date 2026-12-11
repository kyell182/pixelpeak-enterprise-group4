# 14 - Authentik: lifecycle (goedkeuren en offboarden)

> **In het kort:** de levensloop van een account bij ons (uitgenodigd -> pending -> goedgekeurd -> gedeactiveerd), met per overgang wie ze uitvoert, welk audit-event Authentik logt en welke toegang verandert.
>
> | | |
> |---|---|
> | **Voorkennis** | [13](13-authentik-enrollment.md) |
> | **Kernbegrippen** | lifecycle, offboarding, audit-event (`model_updated`, `login_failed`), sessie beëindigen |
> | **Tests** | IAM-06 (Authentik-deel PASS 2026-12-05; Jellyfin-sessie PASS 2026-12-11; Tailscale en whitelist volgen) |

## Wat

De levensloop van een account, zoals sectie 6.6 van de opdracht vraagt, met per overgang: **wie** ze uitvoert, welk **audit-event** Authentik logt, en welke **toegang** voor en na verandert. Getest met `kandidaat1` (aangemaakt via de uitnodigingsflow, zie [13](13-authentik-enrollment.md)).

```mermaid
stateDiagram-v2
    [*] --> Uitgenodigd: IT maakt uitnodiging
    Uitgenodigd --> Pending: registratie met geldige uitnodiging
    Uitgenodigd --> [*]: uitnodiging verloopt
    Pending --> Goedgekeurd: IT verplaatst naar nodige groep(en)
    Pending --> Gedeactiveerd: aanvraag afgewezen
    Goedgekeurd --> Gedeactiveerd: offboarding
```

## Overgangen

| Overgang | Wie | Hoe | Audit-event | Toegang voor | Toegang na |
|---|---|---|---|---|---|
| -> Uitgenodigd | IT (`pp-it-admins`) | **Map -> Uitnodigingen -> New Invitation** (eenmalig, kort geldig, flow `pp-enrollment`) | `model_created` (invitation) | geen account | link geeft toegang tot het registratieformulier |
| Uitgenodigd -> Pending | kandidaat zelf | registratie via de uitnodigingslink | `model_created` (user), `login` | geen account | account in `pp-pending-players`: **geen** toepassingen |
| Pending -> Goedgekeurd | IT | gebruiker -> **Groepen**: uit `pp-pending-players`, in de nodige groep(en) (bv. `pp-playtesters`) | `model_updated` op de groep, pad `.../remove_user/` en `.../add_user/` | geen toepassingen | alleen wat de nieuwe groep toelaat |
| Goedgekeurd -> Gedeactiveerd | IT | uit alle `pp-`groepen halen + **Deactiveren** | `model_updated` op de gebruiker (`PATCH /api/v3/core/users/<id>/`) | toepassingen van de groep | geen; bestaande Authentik-sessie beëindigd; inloggen geweigerd (`login_failed`) |

**Buiten Authentik** (bij goedkeuring en offboarding, samen met blok 1):

| Wat | Waar | Wie |
|---|---|---|
| Minecraft-netwerktoegang | Tailscale-gebruikersgroep voor TCP/25565 | IT, apart toekennen/intrekken |
| Minecraft-spelerstoegang | Minecraft-whitelist op game01 | IT, apart toekennen/intrekken |

Een Authentik-groep geeft **geen** Minecraft-toegang; die twee moeten apart beheerd worden.

## Hoe: de test (IAM-06)

1. **Goedkeuren**: `kandidaat1` uit `pp-pending-players`, in `pp-playtesters`.
2. **Audit**: **Gebeurtenissen -> Logs**: `model_updated` door `kyell`, groep `pp-pending-players`, `remove_user`.
3. **Controle**: als `kandidaat1` inloggen -> nog steeds "Geen beschikbare toepassingen" (`pp-playtesters` geeft geen webapps). Privévenster open laten.
4. **Offboarding**: `kandidaat1` uit `pp-playtesters`, daarna **Deactiveren** (geen "Revoke Sessions").
5. **Bestaande sessie**: F5 in het nog open privévenster.
6. **Nieuwe login**: nieuw privévenster, inloggen als `kandidaat1`.
7. **Audit**: events van deactiveren en mislukte login.

## Resultaten (2026-12-05)

| Stap | Resultaat | Bewijs |
|---|---|---|
| 2. Audit goedkeuring | `model_updated` door `kyell`, `pp-pending-players`, `remove_user` | [bewijs](../testing/bewijs/2026-12-05-IAM-06-audit-goedkeuring.png) |
| 3. Na goedkeuring | nog altijd geen toepassingen | - |
| 5. Bestaande sessie | na F5 doorgestuurd naar het loginscherm: **deactiveren beëindigt de Authentik-sessie automatisch** | [bewijs](../testing/bewijs/2026-12-05-IAM-06-sessie-beeindigd.png) |
| 6. Nieuwe login | geweigerd met "Ongeldig wachtwoord" | [bewijs](../testing/bewijs/2026-12-05-IAM-06-login-geweigerd.png) |
| 7. Audit deactivatie | `model_updated` op gebruiker 15 (`kandidaat een`), `PATCH /api/v3/core/users/15/`, door `kyell`, 22:42:34 | [bewijs](../testing/bewijs/2026-12-05-IAM-06-audit-deactivatie.png) |
| 7. Audit mislukte login | `login_failed` voor `kandidaat1` in fase `default-authentication-password`; wachtwoord gemaskeerd in de log | [bewijs](../testing/bewijs/2026-12-05-IAM-06-audit-login-mislukt.png) |

**Status IAM-06:** Authentik-deel **PASS**. Jellyfin-sessie **PASS** (2026-12-11, zie hieronder). Nog te doen: Tailscale-groep en whitelist (met blok 1).

### Een open Jellyfin-sessie na deactivatie (2026-12-11)

Jellyfin geeft na de OIDC-login een **eigen** sessietoken. Daarna vraagt Jellyfin Authentik niets meer. Deactiveren in Authentik stopt dus nieuwe logins, maar geen sessie die al open is (zelfde inzicht als bij FAIL-01, uitleg 15 stap 9).

| Stap | Actie | Resultaat | Bewijs |
|---|---|---|---|
| 1 | `test-media` logt in Jellyfin in via Authentik, filmpje open | speelt af | - |
| 2 | als `kyell` in Authentik: `test-media` deactiveren | "Actief: Nee" | `2026-12-11-IAM-06-test-media-gedeactiveerd.png` |
| 3 | het open Jellyfin-venster gebruiken | **blijft werken** (Jellyfin weet niets van Authentik) | - |
| 4 | nieuwe login via de knop "Inloggen met PixelPeak-account" | geweigerd: "Ongeldig wachtwoord" (bewust algemene melding) | `2026-12-11-IAM-06-nieuwe-login-geweigerd.png` |
| 5 | `test-media` weer actief, opnieuw ingelogd in Jellyfin; dan als break-glass-admin in Jellyfin: Gebruikers -> `test-media` -> Gebruiker bewerken -> **"Deze gebruiker uitschakelen"** | het venster van `test-media` valt na verversen terug op het loginscherm (`/login?...url=/video`) | `2026-12-11-IAM-06-jellyfin-sessie-beeindigd.png` |
| 6 | opruimen | vinkje "uitschakelen" in Jellyfin weer uit; `test-media` actief (nodig voor de VPN-tests) | - |

**Offboarding van een media-gebruiker, in deze volgorde:**

1. Authentik: gebruiker **deactiveren** (geen nieuwe logins, Authentik-sessie weg).
2. Jellyfin: gebruiker **uitschakelen** (open sessie eindigt meteen). Niet verwijderen: dan maakt de SSO-plugin bij een latere login gewoon een nieuw account aan.
3. Blok 1: Tailscale-groep en Minecraft-whitelist (zie `docs/access/enrollment-lifecycle.md`).

Alleen stap 1 is dus niet genoeg: dat is een bewust gedocumenteerd risico van OIDC met apps die eigen sessies bijhouden.

## Waarom

- **Goedkeuren = groep wisselen, niet groep toevoegen**: een goedgekeurde gebruiker hoort niet meer in `pp-pending-players`, en krijgt alleen de groep die nodig is (least privilege).
- **Deactiveren i.p.v. verwijderen**: het account en de audit-geschiedenis blijven bestaan; achteraf is nog na te gaan wat de gebruiker deed. Verwijderen kan later.
- **Eerst groepen weg, dan deactiveren**: wordt het account ooit per ongeluk heractiveerd, dan heeft het meteen geen rechten.
- **Melding "Ongeldig wachtwoord" bij een gedeactiveerd account**: Authentik zegt bewust niet dat het account gedeactiveerd is. Anders kan een aanvaller ontdekken welke gebruikersnamen bestaan (*user enumeration*).
- **Bestaande sessies onderzoeken**: de opdracht vraagt het expliciet. De Authentik-sessie stopt meteen; een sessie in een app met een eigen sessie (Jellyfin) kan blijven lopen tot ze verloopt, en moet apart getest worden.

## Valkuilen

- Screenshots van audit-events tonen het e-mailadres van de beheerder: gebruik een fictief adres in Authentik (bv. `kyell@pixelpeak.test`) of redigeer de screenshot.
- **Revoke Sessions** staat in **Map -> Gebruikers** bovenaan de lijst en is pas klikbaar als een gebruiker aangevinkt is. Bruikbaar om sessies van een actieve gebruiker te beëindigen (bv. gelekt wachtwoord) zonder te deactiveren.
