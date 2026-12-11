# Bijdrage- en reflectienota - Kyell

> **Ontwerp.** De feiten komen uit de proceslog en de testmatrix. Op de plaatsen met ✏️ vul ik zelf aan met mijn eigen ervaring; die stukken kan niemand anders schrijven. Haal deze opmerking weg als alles ingevuld is.

## Mijn rol

Ik deed **blok 2: identiteit en media**. Daarnaast zette ik edge01 en media01 op (in overleg met Ewoud) en werkten we samen aan Traefik met forward auth, de tests en de documentatie. Ik ben ook eigenaar van de GitHub-repo.

## Wat ik bouwde

| Onderdeel | Wat | Tests |
|---|---|---|
| edge01 en media01 | VM's, Debian, vast IP, SSH-sleutels, accounts (ook voor Ewoud en de docent) | MGT-01 (deels) |
| Docker | eerst gewone Docker, daarna **rootless** op alle drie de VM's (`dockersvc`, zonder root en zonder sudo), met behoud van het bron-IP | - |
| Repo op de VM's | gedeelde map `/opt` met groep `pixelpeak`, één read-only deploy key per VM | - |
| Uitnodigingspagina | statische pagina met gedragsregels en contact, zonder formulier of token | WEB-01, WEB-02 (met Ewoud) |
| Authentik | groepen, accounts, registratie alleen met uitnodiging, lifecycle (goedkeuren, offboarden) | IAM-03 tot IAM-06 |
| Jellyfin | direct play, break-glassaccount, login via Authentik (OIDC) met de SSO-plugin, Quick Connect uit | JEL-01, JEL-02 |
| Forward auth | providers voor adminapp, kaart en dashboard; voor beheer een **TOTP-step-up** | IAM-01, IAM-02, MAP-01..03, PRX-03 |
| Uitval en lifecycle | Authentik bewust stilgelegd; open Jellyfin-sessie na offboarding onderzocht | FAIL-01, IAM-06 |
| Proxmox-RAM | oorzaak van de crashes van media01 gevonden (OOM op de host); guest agent en ballooning ingesteld | PVE-01 (hermeting volgt) |
| Hardening | SSH alleen met sleutels op alle VM's | MGT-01 |
| Documentatie | uitleg 01-15 en 18, leerpad in de index, proceslog, bewijs, incidentrapport, risicoregister, overzicht | - |

## Samenwerking

- We verdeelden het werk in twee blokken met vaste raakvlakken (hostnames, poorten, firewall van media01, outpost). Die afspraken stonden in `plan-blok1.md`, zodat we niet op elkaar moesten wachten zonder het te weten.
- Bij wijzigingen in elkaars bestanden meldden we het altijd (bijvoorbeeld de `X-Frame-Options` in de Traefik-config van Ewoud, rootless Docker op zijn game01).
- Elk deed tests van de ander (kruiscontrole): Ewoud hertestte IAM-02c na zijn firewall, ik testte het dashboard en de SSH-hardening.
- Eén keer ging het mis: ik overschreef per ongeluk de testmatrix van Ewoud, omdat ik niet eerst gepulld had. Meteen teruggezet uit Git; sindsdien eerst pullen en kijken of een bestand al bestaat.

✏️ *Hoe verliep de samenwerking voor mij? Wat werkte goed in de communicatie, wat zou ik anders afspreken?*

## Wat ging goed

- **Eerst zonder login, dan met login.** Jellyfin en de adminapp werkten eerst via Traefik zonder Authentik. Toen de login niet lukte, wisten we dat het aan de login lag en niet aan de proxy.
- **Laag per laag zoeken.** Bij de `504` gingen we van DNS naar Traefik, naar het netwerk, naar de VM en uiteindelijk naar de hypervisor. Zo vonden we een oorzaak die buiten onze VM's lag.
- **Negatieve tests.** Niet alleen tonen dat de juiste persoon binnen kan, maar ook dat de verkeerde geweigerd wordt (andere groep, geen TOTP, valse headers, Authentik uit).
- **Alles opschrijven terwijl het gebeurt**, ook de fouten. Dat maakte het dossier veel eenvoudiger.

✏️ *Waar ben ik zelf het meest tevreden over, en waarom?*

## Wat was moeilijk

- **Rootless Docker.** Het bron-IP ging verloren (alles kwam binnen als `172.18.0.1`). Twee oorzaken tegelijk: de daemon was na de wijziging niet herstart, en de userland-proxy verving het adres.
- **De SSO-login die bleef hangen.** De serverlogs toonden niets; pas de browserconsole wees naar een security-header van Traefik.
- **De crashes van media01.** In de VM stond geen enkele fout. Pas het kernellog van de Proxmox-host toonde de OOM-kill.
- **Secrets in screenshots.** Cookies, `api_key`'s en OIDC-codes staan vaak ongemerkt in de adresbalk of de console. Twee keer belandde er een sessietoken in de chat; dan heb ik de sessie meteen beëindigd.

✏️ *Wat vond ik persoonlijk het moeilijkst, en hoe ben ik daarmee omgegaan?*

## Wat ik leerde

| Onderwerp | Inzicht |
|---|---|
| OIDC vs. forward auth | Bij OIDC houdt de app een **eigen** sessie bij; deactiveren in Authentik sluit die niet. Bij forward auth beslist Authentik bij elke aanvraag. |
| Fail-closed | Een beveiligde dienst moet dichtgaan als de beslisser wegvalt. Dat moet je testen, niet aannemen. |
| Authenticatie vs. autorisatie | Inloggen (wie ben je) en toegang (mag je hier in) zijn aparte stappen; voor beheer vragen we TOTP opnieuw (step-up). |
| Least privilege | Elke testgebruiker in precies één groep; een dienstaccount zonder sudo; read-only deploy keys; ongebruikte sleutels intrekken. |
| Virtualisatie | Een VM houdt RAM vast dat hij ooit gebruikte; zonder ballooning kan de host dat niet terugvragen. Een "crash zonder logs" wijst naar de hypervisor. |
| Werkwijze | Een wijziging pas "klaar" noemen na een postcheck; na een systemd-wijziging altijd herstarten en controleren. |

✏️ *Welk inzicht neem ik mee naar mijn stage of job?*

## Wat ik anders zou doen

- **Rootless Docker van bij het begin** gebruiken, in plaats van achteraf migreren met volumes overzetten.
- **Het RAM van de host vooraf vastleggen** met de docent, en ballooning met minimums meteen instellen.
- **Een vaste routine voor screenshots**: eerst de adresbalk en de console nakijken op tokens, dan pas de screenshot.
- **Eerst pullen** vóór ik een nieuw bestand aanmaak in een gedeelde repo.

✏️ *Nog iets dat ik anders zou aanpakken?*

## Tijd

✏️ *Ongeveer hoeveel uur heb ik aan het project gewerkt, en waar ging de meeste tijd naartoe?*
