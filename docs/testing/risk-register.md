# Risicoregister

In deze tabel staan de risico's die we tijdens het project zagen, met wat we eraan gedaan hebben en wat er nog overblijft. De twee grootste risico's die nog open staan, zijn het RAM van de Proxmox-host (R1) en het feit dat we in het labnet HTTP gebruiken zonder TLS (R7).

Laatst bijgewerkt: 2026-12-11

Kans en impact hebben we ingeschat als laag, midden of hoog, voor we iets deden. In de kolom Rest staat hoe groot het risico nog is na onze maatregel.

| # | Risico | Kans | Impact | Maatregel (wat we deden) | Rest | Opvolging | Eigenaar |
|---|---|---|---|---|---|---|---|
| R1 | De Proxmox-host heeft te weinig RAM en doodt een VM (OOM) | hoog (2x gebeurd) | hoog | guest agent + ballooning met minimum per VM, `mem_limit` per container, vaste Minecraft-heap ([incident 1](../operations/incident-report.md)) | midden: minimums samen 7 GiB op 10,17 GiB | RAM van de host in het oog houden tijdens de demo | Kyell + Ewoud |
| R2 | De ZFS-pool loopt vol (thin provisioning) | laag | hoog | Discard aan op game01, images opruimen, drempel: onder 20 GiB vrij eerst opruimen | laag | `pvesm status` bij elke grote wijziging | Ewoud |
| R3 | Authentik valt uit: niemand kan nog inloggen | midden | midden | fail-closed bewezen (FAIL-01): beschermde diensten gaan dicht, join blijft werken; break-glassaccounts `akadmin` (Authentik) en een lokaal Jellyfin-account | laag | - | Kyell |
| R4 | Na offboarding blijft een open app-sessie werken | midden | midden | getest (IAM-06): Jellyfin-sessie overleeft deactivatie in Authentik; procedure: eerst Authentik deactiveren, dan Jellyfin uitschakelen, dan Tailscale en whitelist; Quick Connect uit | laag, als de procedure gevolgd wordt | Tailscale- en whitelistdeel testen | Kyell + Ewoud |
| R5 | Iemand vervalst identity-headers (`X-Authentik-*`) | midden | hoog | Traefik wist binnenkomende headers vóór forward auth; backends alleen bereikbaar vanaf edge01 (firewall) | laag (IAM-02 PASS) | - | Ewoud + Kyell |
| R6 | Secrets lekken (Git, screenshots, chat) | midden | hoog | `.env` en `private/` niet in Git; screenshots geredigeerd (cookies, `api_key`, `code=`); na een lek de sessies beëindigd of uitgelogd | laag | voor het indienen alle bewijs nog eens nakijken | beiden |
| R7 | Geen TLS: in het labnet is verkeer naar Traefik onversleuteld (cookies leesbaar bij afluisteren) | midden | midden | bewuste keuze ([ADR-B1-10](../architecture/decisions/ADR-B1-10-http-of-https.md)); via Tailscale is het verkeer wel versleuteld (WireGuard); korte tokens voor beheer (1 uur) | midden | TLS met interne CA als bonus | Ewoud |
| R8 | Alle gebruikers van de school-VPN delen één IP (`10.21.2.100`) | hoog | midden | IP nooit als identiteit: SSH met sleutels, apps via Authentik | laag | - | beiden |
| R9 | Zwak wachtwoord op het docentaccount (op vraag van de docent) | midden | hoog | SSH alleen met sleutels sinds 2026-12-11; wachtwoord alleen voor `sudo` en de console | laag | account verwijderen na de beoordeling (opruimplan) | Kyell |
| R10 | Een container ontsnapt of krijgt te veel rechten | laag | hoog | rootless Docker als `dockersvc` (geen root, geen sudo, geen wachtwoord); vaste image-versies; geen Docker-socket in containers | laag | hardening per container (`cap_drop`, `no-new-privileges`) | Kyell |
| R11 | Jezelf buitensluiten bij firewall- of SSH-wijzigingen | midden | hoog | vangnet (`systemd-run` dat de regels na 5 minuten weghaalt), tweede SSH-sessie open, Proxmox-console | laag | - | Ewoud + Kyell |
| R12 | Naamconflicten in het gedeelde labnet (bv. een `game01` van een andere groep) | midden | midden | altijd IP of eigen naam gebruiken; host keys controleren | laag | - | beiden |
| R13 | Ongewenste spelers op de Minecraft-server | midden | midden | Tailscale-groep + whitelist (twee lagen), `online-mode`, RCON uit | laag | VPN-02/03 testen | Ewoud |
| R14 | Bekende kwetsbaarheden in images of pakketten | midden | midden | vaste, officiële images; `apt upgrade` en image-updates met de hand, na test | midden | updates plannen | beiden |
| R15 | edge01 valt uit: alle webdiensten weg (single point of failure) | laag | hoog | aanvaard voor een labo van deze grootte; herstart en controle gedocumenteerd | midden | - | Ewoud |
| R16 | Gedeeld Tailscale-teamaccount (twee mensen kennen het) | laag | midden | alleen het team; iedereen anders een eigen account via uitnodiging | laag | wachtwoord + MFA van het account goed bewaren | Ewoud |
| R17 | Kennis zit bij één persoon (wat als die er niet is?) | midden | midden | alles uitgelegd in `docs/uitleg/`, proceslog, demo samen oefenen | laag | elk legt ook het deel van de ander uit | beiden |

## Bewust aanvaarde risico's

- R7 (HTTP) en R15 (één ingang): voor een schoolproject met beperkte middelen aanvaardbaar. Uitgelegd in de ADR's.
- R9 (docentwachtwoord): op vraag van de docent, beperkt door SSH met sleutels.
