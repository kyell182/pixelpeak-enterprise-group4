# 12 - Authentik: groepen en accounts

> **In het kort:** we maakten vijf `pp-`groepen die bepalen wie waar binnen mag, elk een persoonlijk beheeraccount in plaats van één gedeeld account, en testgebruikers met precies één groep elk.
>
> | | |
> |---|---|
> | **Voorkennis** | [09](09-authentik.md) |
> | **Kernbegrippen** | groep, superuser, least privilege, break-glass `akadmin`, testidentiteit, TOTP |
> | **Tests** | voorbereiding IAM-01 tot IAM-06, JEL-01/02, MAP-01/02 |

## Wat

De vijf groepen uit de opdracht (sectie 6.6) en persoonlijke beheeraccounts in Authentik. Alle stappen in de **Beheerdersinterface** (Admin interface).

### Schema: welke groep geeft toegang tot wat (doel)

```mermaid
flowchart LR
    PEN["pp-pending-players"] --> NIETS["geen toegang"]
    PT["pp-playtesters"] --> MC["Minecraft<br/>(+ Tailscale-groep + whitelist, apart)"]
    MV["pp-map-viewers"] --> MAP["Wereldkaart"]
    MU["pp-media-users"] --> JF["Jellyfin"]
    IT["pp-it-admins"] --> ADM["Adminpagina (TOTP)<br/>Authentik-beheer"]
```

Elke groep opent maar één ding. Een Authentik-groep geeft **geen** netwerktoegang tot Minecraft: daarvoor zijn de Tailscale-groep en de whitelist apart nodig.

## Hoe

### 1. Groepen aanmaken

**Directory -> Groups -> New Groep**, telkens zonder parent:

| Groep | Superuser | Doel |
|---|---|---|
| `pp-pending-players` | nee | nieuw ingeschreven kandidaten, **zonder** servicerechten |
| `pp-playtesters` | nee | goedgekeurde Minecraft-playtesters |
| `pp-map-viewers` | nee | mogen de wereldkaart bekijken |
| `pp-media-users` | nee | mogen Jellyfin gebruiken |
| `pp-it-admins` | **ja** | beheerders, mogen Authentik beheren |

De groepen `authentik Admins`, `authentik Agent-Users` en `authentik Read-only` maakt Authentik zelf aan. `akadmin` zit in `authentik Admins`.

### 2. Persoonlijk beheeraccount

**Directory -> Users -> Create**

| Veld | Waarde |
|---|---|
| Username | eigen naam (bv. `kyell`) |
| Name | volledige naam |
| Type | Internal |

Daarna in de gebruiker:

- **Set password**: sterk wachtwoord (wachtwoordmanager);
- tabblad **Groups -> Add to existing group**: `pp-it-admins`.

Uitloggen, inloggen met het eigen account en controleren dat de Beheerdersinterface bereikbaar is. Zelfde werkwijze voor elk teamlid.

### 2b. Account voor een teamlid of de docent

1. **Directory -> Users -> New User**: username (bv. `ewoud`, `docent`), naam, type **Intern**.
2. Tabblad **Groepen**: toevoegen aan de juiste groep (`pp-it-admins` voor teamleden).
3. **Wachtwoord instellen**: tijdelijk wachtwoord.
4. Het tijdelijke wachtwoord veilig bezorgen (Bitwarden Send met vervaldatum, max. 1 keer bekijken).
5. De gebruiker wijzigt bij de eerste login zelf het wachtwoord (tandwiel -> **Wachtwoord wijzigen**) en stelt eigen TOTP in (**MFA-apparaten -> Enroll -> TOTP**).
6. Controle: bij de gebruiker moet **Last password change** later zijn dan het moment van aanmaken.

**Waarom geen herstellink?** Authentik kan een eenmalige herstellink maken waarmee de gebruiker zelf een wachtwoord kiest. Dat vraagt een *recovery flow* in de brand-instellingen; die werkt normaal met e-mailverificatie. We hebben geen mailserver (e-mail is buiten scope, sectie 14), dus melding: *"This brand does not have a recovery flow, so recovery links cannot be created."* Daarom: tijdelijk wachtwoord + zelf wijzigen.

**Let op:** Authentik dwingt het wijzigen bij de eerste login niet automatisch af (anders dan `chage -d 0` op Linux). Dat is een bewust aanvaard risico; we controleren het achteraf via "Last password change".

| Account | Groep | Aangemaakt | Eigen wachtwoord gezet | Eigen TOTP |
|---|---|---|---|---|
| `kyell` | `pp-it-admins` | 2026-12-05 | ja | ja (2026-12-05) |
| `ewoud` | `pp-it-admins` | 2026-12-05 | ... | ... |
| `docent` | `pp-it-admins` | 2026-12-05 | n.v.t. (eenvoudig wachtwoord op vraag docent) | stelt docent zelf in |

### 3. Testidentiteiten

Per rol één testgebruiker, type **Intern**, elk in **precies één** groep. E-mail leeg of fictief (`<naam>@pixelpeak.test`), nooit een echt adres. Eenvoudige testwachtwoorden, wel bewaard in de wachtwoordmanager.

| Username | Groep | Gebruikt in tests |
|---|---|---|
| `test-pending` | `pp-pending-players` | IAM-05 (pending zonder rechten) |
| `test-playtester` | `pp-playtesters` | JEL-02, MAP-02, VPN-04 (geweigerd voor Jellyfin/kaart) |
| `test-media` | `pp-media-users` | JEL-01, VPN-01 (Jellyfin toegestaan) |
| `test-map` | `pp-map-viewers` | MAP-01 (kaart toegestaan) |
| `test-admin` | `pp-it-admins` | IAM-01, IAM-02 (adminpagina met TOTP) |

**Waarom precies één groep:** zo bewijst elke test één ding. Zat `test-playtester` ook in `pp-media-users`, dan kon je niet aantonen dat `pp-playtesters` op zich geen Jellyfin-toegang geeft (sectie 6.6).

Aangemaakt op 2026-12-05 ([bewijs](../testing/bewijs/2026-12-05-authentik-gebruikers.png)). Controle van het lidmaatschap: **Directory -> Groups**, kolom **Leden** (elke `pp-`groep minstens 1 testgebruiker).

### Gebruikerslijst na deze stap

| Gebruiker | Type | Wat |
|---|---|---|
| `kyell` | Intern | persoonlijk beheeraccount, lid van `pp-it-admins` |
| `akadmin` | Intern | break-glassaccount, lid van `authentik Admins`; niet verwijderen of deactiveren |
| `ak-outpost-...` | Service account (internal) | technisch account van de ingebouwde outpost (forward auth); door Authentik zelf aangemaakt, **niet aanpassen of verwijderen** |

De knop **Imiteren** (impersonate) laat een beheerder tijdelijk als een andere gebruiker werken. Handig om rechten te testen, maar elke imitatie komt in de audit-events. Niet gebruiken als vervanging voor echte testaccounts in de acceptatietests.

## Waarom

- **Groepen per rol**: Authentik beslist over toegang tot Jellyfin, de kaart en de adminapp op basis van groepslidmaatschap. Eén groep per rol maakt het verschil tussen authenticatie (wie ben je) en autorisatie (wat mag je) zichtbaar.
- **Alleen `pp-it-admins` is superuser**: de opdracht zegt "beheer alleen voor IT". De andere groepen krijgen geen beheerrechten; hun toegang wordt per applicatie geregeld (least privilege).
- **`pp-pending-players` zonder rechten**: een nieuwe registratie geeft nog geen toegang; pas na goedkeuring door IT komt een gebruiker in een andere groep (IAM-05).
- **`pp-playtesters` geeft geen Jellyfin of kaart**: de tests moeten aantonen dat deze groep op zich niets anders opent (JEL-02, MAP-02).
- **Persoonlijk beheeraccount i.p.v. `akadmin`**: in de audit-events zie je zo wie welke wijziging deed. `akadmin` blijft het break-glassaccount.

## Controle

| Test | Verwacht | Resultaat |
|---|---|---|
| Groepenlijst | 5 `pp-`groepen; alleen `pp-it-admins` superuser | OK, 2026-12-05 ([bewijs](../testing/bewijs/2026-12-05-authentik-groepen.png)) |
| Testgebruikers | 5 testgebruikers, elk in één groep | aangemaakt 2026-12-05 ([bewijs](../testing/bewijs/2026-12-05-authentik-gebruikers.png)) |
| Groepslidmaatschap | `pp-it-admins` 4 leden, andere `pp-`groepen elk 1 | OK, 2026-12-05 ([bewijs](../testing/bewijs/2026-12-05-authentik-groepen-leden.png)) |
| Eigen account in `pp-it-admins` | Beheerdersinterface bereikbaar | OK voor `kyell`, 2026-12-05 |

## Valkuilen

- Groepsnamen exact zoals in de opdracht schrijven; ze worden later in policies en bindings gebruikt.
- Een gebruiker nooit in `authentik Admins` zetten als dat niet nodig is; voor ons volstaat `pp-it-admins`.
