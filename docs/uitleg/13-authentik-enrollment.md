# 13 - Authentik: registratie met uitnodiging (enrollment flow)

## Wat

Een registratieflow `pp-enrollment` waarmee een kandidaat **alleen met een geldige, persoonlijke uitnodiging** een account kan maken. Het nieuwe account komt automatisch in `pp-pending-players` en heeft nog **geen** toegang tot Jellyfin, de kaart, Minecraft of beheer (sectie 6.6).

```mermaid
flowchart TD
    K([Kandidaat]) --> L["opent persoonlijke uitnodigingslink"]
    L --> I{"10 pp-invitations:<br/>uitnodiging geldig?"}
    I -- "nee: geen, verlopen of al gebruikt" --> X(["Geweigerd"])
    I -- ja --> F["20 pp-enrollment-prompt:<br/>formulier invullen"]
    F --> W["30 pp-enrollment-write:<br/>account aanmaken in pp-pending-players"]
    W --> Li["40 pp-enrollment-login:<br/>ingelogd"]
    Li --> Z(["Geen toegang tot Jellyfin, kaart,<br/>Minecraft of beheer"])
```

### Volledige procedure (wie doet wat)

```mermaid
sequenceDiagram
    participant K as Kandidaat
    participant J as join.pixelpeak.test
    participant IT as IT-beheerder
    participant A as Authentik
    K->>J: leest hoe toegang aangevraagd wordt
    K->>IT: vraagt een uitnodiging
    IT->>A: maakt persoonlijke, eenmalige uitnodiging
    IT-->>K: bezorgt de link (niet via de publieke pagina)
    K->>A: registreert met de link
    A->>A: account in pp-pending-players
    IT->>A: keurt goed, kent alleen de nodige groep(en) toe
    IT->>IT: apart: Tailscale-groep en Minecraft-whitelist
```

### Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Uitgenodigd: IT maakt uitnodiging
    Uitgenodigd --> Pending: registratie met geldige uitnodiging
    Uitgenodigd --> [*]: uitnodiging verloopt
    Pending --> Goedgekeurd: IT kent groep(en) toe
    Pending --> Gedeactiveerd: aanvraag afgewezen
    Goedgekeurd --> Gedeactiveerd: offboarding
```

Begrippen in Authentik:

| Begrip | Betekenis |
|---|---|
| **Flow** (procedure) | een reeks stappen die een gebruiker doorloopt, bv. inloggen of registreren |
| **Stage** (fase) | één stap in een flow, bv. een formulier of een controle |
| **Binding** (fasebinding) | koppelt een fase aan een flow, met een volgordegetal |
| **Prompt** | één veld in een formulier |

Menunamen (Nederlandse interface): **Procedures en Fases -> Flows / Fasen / Prompts**; uitnodigingen staan onder **Map**.

## Hoe

### 1. Formuliervelden (Procedures en Fases -> Prompts -> New Prompt)

| Naam | Veld | Type | Label | Verplicht | Volgorde |
|---|---|---|---|---|---|
| `pp-enrollment-field-username` | `username` | Username | Gebruikersnaam | ja | 100 |
| `pp-enrollment-field-name` | `name` | Text | Volledige naam | ja | 101 |
| `pp-enrollment-field-email` | `email` | Email | E-mailadres | ja | 102 |

Initial value leeg, "Interpret initial value as expression" uit.

Hergebruikt (bestaande, vergrendelde prompts): `default-password-change-field-password` (300) en `default-password-change-field-password-repeat` (301).

| Instelling | Betekenis |
|---|---|
| Naam | interne naam om de prompt terug te vinden |
| Veld (field key) | naam waaronder de ingevulde waarde bewaard wordt; de user write-fase zoekt op exact `username`, `name`, `email`, `password` |
| Type | soort vakje + bijhorende controle (Email = geldig e-mailadres) |
| Label | tekst die de kandidaat ziet |
| Volgorde | sorteersleutel: laagste getal bovenaan. 100-102 omdat de wachtwoordvelden vast op 300/301 staan; tussenruimte laat toe later velden in te voegen |

**Waarom geen `default-user-settings-field-...`?** Die prompts zijn voor de pagina "mijn instellingen" en vullen zich met de gegevens van de ingelogde gebruiker. Bij registratie is niemand ingelogd, wat rare beginwaarden kan geven.

### 2. Fasen (Procedures en Fases -> Fasen -> Aanmaken)

| Fase | Type | Instellingen | Waarom |
|---|---|---|---|
| `pp-invitations` | Uitnodigingsstadium | "Continue flow without invitation" **uit** | zonder geldige uitnodiging stopt de flow (IAM-04) |
| `pp-enrollment-prompt` | Promptstadium | velden: de 3 `pp-enrollment-field-...` + 2 wachtwoordvelden (precies 5); validatiebeleid `default-password-change-password-policy` | het formulier; wachtwoorden moeten gelijk zijn |
| `pp-enrollment-write` | Gebruikersschrijffase | altijd aanmaken; niet inactief; type Intern; **groep `pp-pending-players`** | elk nieuw account komt automatisch in pending, zonder rechten (IAM-03, IAM-05) |
| `pp-enrollment-login` | Inlogstadium voor gebruikers | standaard | logt de nieuwe gebruiker meteen in |

Valkuil bij de promptfase: de knop **»** zet **alle** velden naar rechts. Gebruik **›** per veld; controle: "5 items selected".

### 3. Flow (Procedures en Fases -> Flows -> Aanmaken)

| Veld | Waarde | Waarom |
|---|---|---|
| Flow Name | `pp-enrollment` | |
| Titel | `Registreren bij PixelPeak` | zichtbaar voor de kandidaat |
| Slug | `pp-enrollment` | URL: `/if/flow/pp-enrollment/` |
| Aanduiding | Inschrijving (Enrollment) | registratieflow |
| Authenticatie | Vereist geen authenticatie | alleen niet-ingelogde bezoekers; een ingelogde gebruiker kan geen extra accounts maken |

### 4. Fasebindingen (flow `pp-enrollment` -> Fasebindingen)

| Volgorde | Fase |
|---|---|
| 10 | `pp-invitations` |
| 20 | `pp-enrollment-prompt` |
| 30 | `pp-enrollment-write` |
| 40 | `pp-enrollment-login` |

De uitnodiging staat eerst: de kandidaat ziet het formulier pas na een geldige uitnodiging. ([bewijs](../testing/bewijs/2026-12-05-authentik-enrollment-flow.png))

### 5. Uitnodiging maken

**Map -> Uitnodigingen -> New Invitation**

| Veld | Waarde | Waarom |
|---|---|---|
| Invitation Name | bv. `test-kandidaat-1` (alleen kleine letters, cijfers, `-`) | herkenbaar in de lijst |
| Vervalt | kort, bv. 1 uur later | tijdsgebonden (sectie 6.6) |
| Flow | `pp-enrollment` | de uitnodiging werkt alleen voor deze flow |
| Eenmalig gebruik | **aan** | na één registratie wordt de uitnodiging verwijderd |
| Custom attributes | `{}` | niet nodig |

De link staat in de uitnodigingslijst (regel openklappen). Vorm: `.../if/flow/pp-enrollment/?itoken=<token>`.

| Onderdeel van de link | Betekenis |
|---|---|
| `/if/flow/pp-enrollment/` | de registratieflow (slug) |
| `?itoken=` | parameter waarin de uitnodigingsfase het token zoekt |
| `<token>` | uniek ID van de uitnodiging: **geheim**, nooit in Git, docs of screenshots |

Testen in een **privévenster**, zodat je niet al ingelogd bent als beheerder (de flow vereist "geen authenticatie").

Valkuil: de vervaldatum staat in lokale tijd. Een uitnodiging met een tijdstip dat al voorbij is, wordt meteen geweigerd met "Ongeldige uitnodiging/uitnodiging niet gevonden".

## Waarom

- **Registratie alleen met uitnodiging**: geen open zelfregistratie (sectie 6.6, buiten scope: volledig onbeheerde registratie).
- **Automatisch in `pp-pending-players`**: registreren is niet hetzelfde als toegang krijgen. Een IT-beheerder keurt pas daarna goed en kent alleen de nodige groep(en) toe.
- **Eigen flow met eigen fases** (geen voorbeeld-blueprint): in deze Authentik-versie waren er geen "Example"-blueprints; zelf bouwen maakt elke stap verklaarbaar.

## Controle

| Test | Verwacht | Resultaat |
|---|---|---|
| Fasebindingen | 4 fases in volgorde 10-40 | OK, 2026-12-05 |
| IAM-03 | geldige uitnodiging -> account in `pp-pending-players` | **PASS**, 2026-12-05: `kandidaat1` geregistreerd, in `pp-pending-players`, ingelogd om 22:07 ([bewijs](../testing/bewijs/2026-12-05-IAM-03-pending-groep.png)); uitnodiging na gebruik verdwenen ([bewijs](../testing/bewijs/2026-12-05-IAM-03-uitnodiging-verbruikt.png)) |
| IAM-04 | geen / ongeldige / verlopen / hergebruikte uitnodiging -> geweigerd | ... |
| IAM-05 | pending account heeft geen toegang tot Jellyfin, kaart, beheer | ... |

## Valkuilen

- Nooit een uitnodigingslink of token in Git, docs, screenshots of op de publieke pagina (sectie 6.6 en 10).
- Groepsnaam in de user write-fase exact `pp-pending-players`.
