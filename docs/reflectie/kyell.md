# Bijdrage- en reflectienota - Kyell

## Mijn rol

Ewoud en ik hebben het project in twee blokken gesplitst. Ik deed blok 2: wie mag binnen (Authentik) en de media (Jellyfin). Ik heb ook edge01 en media01 opgezet. De GitHub-repo staat op mijn account.

```mermaid
flowchart LR
    subgraph E["Blok 1 - Ewoud"]
        T[Traefik] --- D[CoreDNS]
        F[Firewall] --- TS[Tailscale]
        M[Minecraft + kaart]
    end
    subgraph K["Blok 2 - ik"]
        A[Authentik] --- J[Jellyfin]
        W[Uitnodigingspagina] --- AD[Adminapp]
    end
    S["Samen: forward auth, tests, dossier"]
    E --- S --- K
```

## Wat ik bouwde

| Onderdeel          | Wat                                                                               | Tests                              |
| ------------------ | --------------------------------------------------------------------------------- | ---------------------------------- |
| edge01 en media01  | VM's, Debian, vast IP, SSH-sleutels, accounts (ook voor Ewoud en de docent)       | MGT-01                             |
| Docker             | eerst gewone Docker, daarna rootless op alle drie de VM's (`dockersvc`)           | -                                  |
| Repo op de VM's    | gedeelde map `/opt` met groep `pixelpeak`, een read-only deploy key per VM        | -                                  |
| Uitnodigingspagina | statische pagina met gedragsregels en contact, zonder formulier                   | WEB-01, WEB-02 (met Ewoud)         |
| Authentik          | groepen, accounts, registreren alleen met uitnodiging, goedkeuren en offboarden   | IAM-03 tot IAM-06                  |
| Jellyfin           | direct play, break-glassaccount, login via Authentik (OIDC), Quick Connect uit    | JEL-01, JEL-02                     |
| Forward auth       | login voor adminapp, kaart en dashboard, voor beheer ook een TOTP-code            | IAM-01, IAM-02, MAP-01..03, PRX-03 |
| Uitvaltest         | Authentik stilgelegd om te zien of alles dichtgaat                                | FAIL-01                            |
| Proxmox-RAM        | uitgezocht waarom media01 crashte, guest agent en ballooning ingesteld            | PVE-01                             |
| SSH                | alleen nog inloggen met sleutels op alle VM's                                     | MGT-01                             |
| Documentatie       | uitleg 01-15 en 18, proceslog, bewijs, incidentrapport, risicoregister, overzicht | -                                  |

## Samenwerking

We spraken vooraf af wat de ene van de andere nodig had: hostnames, poorten, de firewall van media01. Dat stond in `plan-blok1.md`. Zo konden we elk aan ons eigen stuk werken zonder op elkaar te wachten.

```mermaid
flowchart LR
    I[Ik pas iets aan in een bestand van Ewoud] --> B[Bericht in Teams]
    B --> E[Ewoud weet het en test mee]
    E --> G[Git: pull, commit, push]
```

Een voorbeeld: ik zette Docker rootless, ook op game01 van Ewoud. Dat veranderde zijn firewallontwerp. We hebben dat eerst besproken en in een ADR gezet, en pas daarna aangepast.

We testten ook elkaars werk. Ewoud testte mijn login opnieuw na zijn firewall (IAM-02c), ik testte zijn dashboard en de SSH-instellingen.

Een keer ging het mis: ik heb per ongeluk de testmatrix van Ewoud overschreven, omdat ik niet eerst gepulld had. Ik heb ze meteen teruggezet uit Git. Sindsdien doe ik altijd eerst `git pull`.

Wat ik er zelf van vond:

- Ik vind het soms zeer moeilijk om te moeten wachten op het werk van anderen om verder te kunnen. Dit frustreert mij soms erg, maar ik kan en mag de verwachtingen die ik mezelf opleg niet automatisch ook aan anderen opleggen.

- Het was soms moeilijk door de tijdsdruk: deadlines van andere vakken lagen eerder, dus moesten we onze prioriteiten verleggen. Hierdoor hebben we op het einde toch wel serieus uit onze pijp moeten komen, ondanks het feit dat meneer ons hiervoor had gewaarschuwd.

## Wat ging goed

Eerst zonder login, dan met login. Jellyfin werkte eerst gewoon via Traefik. Pas daarna zette ik Authentik ervoor. Toen de login niet lukte, wist ik meteen dat het aan de login lag en niet aan Traefik. Het is zoals een lamp die niet brandt: eerst kijken of de lamp zelf werkt, dan pas de schakelaar zoeken.

Stap voor stap zoeken. Bij de `504`-fouten heb ik elke schakel apart getest, van de browser tot de Proxmox-host:

```mermaid
flowchart LR
    B[Browser] --> D{DNS ok?}
    D -->|ja| T{Traefik ok?}
    T -->|ja| N{Netwerk naar media01 ok?}
    N -->|ja| V{VM draait?}
    V -->|nee, gestopt| H[Proxmox-host: OOM-kill]
```

De fout zat dus niet in onze VM's maar op de host: die had te weinig RAM en heeft media01 gestopt.

Testen dat de verkeerde persoon NIET binnen kan. Tonen dat de juiste gebruiker binnen kan is makkelijk. Ik heb vooral getest wie geweigerd moet worden:

| Wie                                       | Probeert                | Resultaat                      |
| ----------------------------------------- | ----------------------- | ------------------------------ |
| `test-media`                              | adminpagina             | geweigerd (verkeerde groep)    |
| een beheerder zonder TOTP-code            | adminpagina             | geweigerd                      |
| iemand met een valse `X-Authentik`-header | adminpagina             | header wordt gewist, geweigerd |
| iedereen, terwijl Authentik uit staat     | kaart, admin, dashboard | alles dicht                    |

Alles meteen opschrijven, ook de fouten. Daardoor was het dossier achteraf veel makkelijker.

Waar ik zelf het meest trots op ben:

- Ik vond wel dat we de repo redelijk goed hebben opgezet en beheerd, mede omdat ik geprobeerd heb hierin het voortouw te nemen en wat structuur in alles te steken.

- Het hielp wel dat ik thuis ook een Proxmox-omgeving heb gebouwd en dus al wat feeling had met bepaalde software en concepten.

## Wat was moeilijk

| Probleem                                  | Wat ik zag                                   | Oorzaak                                                              |
| ----------------------------------------- | -------------------------------------------- | -------------------------------------------------------------------- |
| Rootless Docker                           | elke bezoeker kwam binnen als `172.18.0.1`   | daemon niet herstart, en de userland-proxy verving het IP-adres      |
| SSO-login bleef hangen op "Logging in..." | niets in de serverlogs                       | een security-header van Traefik, pas zichtbaar in de browserconsole  |
| media01 viel uit                          | geen enkele fout in de VM zelf               | de Proxmox-host stopte de VM wegens geheugentekort                   |
| Screenshots                               | tokens en cookies in de adresbalk of console | twee keer een sessietoken gelekt in de chat, sessie meteen beëindigd |

Wat ik persoonlijk het moeilijkst vond:

- Het was ook dubbel om met AI te werken rond concepten die we wel gezien hebben, maar nog niet volledig beheersen. Daardoor leunden we naar mijn gevoel te veel op AI en kenden we de ins en outs van onze code en configuratie niet altijd. (Het is soms echt reverse engineering om daaruit te leren. Dit is iets waar ik al de hele opleiding mee worstel.)

## Wat ik leerde

### Twee soorten login

Dit was voor mij de grootste les. Ik heb een account uitgeschakeld in Authentik, maar die persoon kon nog altijd films kijken in Jellyfin.

```mermaid
flowchart TB
    subgraph OIDC["OIDC (Jellyfin)"]
        O1[Inloggen via Authentik] --> O2[Jellyfin maakt een eigen sessie]
        O2 --> O3[Account uit in Authentik]
        O3 --> O4[Jellyfin-sessie werkt nog]
    end
    subgraph FA["Forward auth (admin, kaart)"]
        F1[Elke klik] --> F2[Traefik vraagt Authentik]
        F2 --> F3[Account uit]
        F3 --> F4[Meteen geweigerd]
    end
```

Je kan het vergelijken met een festival. Bij OIDC krijg je aan de ingang een polsbandje. Ook als ze je daarna van de lijst schrappen, heb je het bandje nog. Bij forward auth wordt je naam bij elke tent opnieuw gecontroleerd. Daarom moet je bij offboarding ook in Jellyfin zelf de gebruiker uitschakelen.

### Andere dingen

| Onderwerp                  | Wat ik nu weet                                                                 | Voorbeeld uit ons project                                                     |
| -------------------------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| Fail-closed                | als de beslisser wegvalt, moet alles dichtgaan, en dat moet je testen          | Authentik uit: kaart en admin geven een fout, de uitnodigingspagina werkt nog |
| Inloggen vs. toegang       | weten wie je bent is iets anders dan mogen binnenkomen                         | `test-media` kan inloggen, maar komt niet in de adminpagina                   |
| Zo weinig mogelijk rechten | elk account en elke sleutel krijgt alleen wat nodig is                         | deploy keys zijn read-only, `dockersvc` heeft geen sudo                       |
| Virtualisatie              | een VM houdt zijn RAM vast, zonder ballooning kan de host het niet terugvragen | media01 werd gestopt toen de host te weinig RAM had                           |
| Werkwijze                  | pas "klaar" na een controle achteraf                                           | na een systemd-wijziging herstarten en kijken of het werkt                    |

## Wat ik anders zou doen

- Rootless Docker van bij het begin, in plaats van achteraf alles over te zetten.
- Vooraf met de docent afspreken hoeveel RAM de host heeft, en meteen ballooning instellen.
- Voor elke screenshot eerst de adresbalk en de console nakijken op tokens.
- Altijd eerst `git pull` voor ik iets aanmaak in de gedeelde repo.

- Eerst de VPN in orde zetten. Dat had het bouwen en instellen veel vlotter gemaakt dan de VPN als laatste te implementeren.

## Tijd

Ik heb mijn uren niet bijgehouden. Daarom heb ik ze achteraf geschat op basis van mijn commits in Git en de proceslog. Ik kom op ongeveer 55 uur, gespreid over 8 dagen (3 tot 11 december).

| Dag | Waaraan gewerkt | Ongeveer |
|---|---|---|
| wo 3 dec | repo, eerste uitleg | 2 u |
| do 4 dec | edge01 en media01, Docker | 7 u |
| vr 5 dec | Authentik, groepen en accounts | 7 u |
| ma 7 dec | uitnodigingen, Jellyfin | 3 u |
| di 8 dec | login via Authentik in Jellyfin, crash van media01 | 10 u |
| wo 9 dec | rootless Docker | 4 u |
| do 10 dec | kaart testen | 3 u |
| vr 11 dec | tests, ballooning, dossier | 8 u |
| | werk dat niet in Git staat (VM's opzetten in de les, overleg, instellen in de webinterfaces) | ± 10 u |
| Totaal | | ± 55 u |

```mermaid
pie title Waar mijn tijd naartoe ging (± 55 u)
    "Authentik + Jellyfin-login" : 14
    "Documentatie en dossier" : 12
    "VM's, Docker, rootless" : 10
    "Tests en bewijs" : 10
    "Incidenten (crash media01, ballooning)" : 6
    "Overleg met Ewoud" : 3
```

De meeste tijd ging naar de login via Authentik in Jellyfin en naar testen en documenteren. De crash van media01 kostte veel meer tijd dan ik dacht, omdat de oorzaak niet in onze VM's zat maar op de Proxmox-host. Volgende keer houd ik mijn uren wel bij, bijvoorbeeld met een regel per dag in de proceslog.
