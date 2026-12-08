# Uitleg: hoe en waarom

Deze map legt per stap uit **wat** we gedaan hebben, **hoe** (de commando's) en **waarom** (de reden of de eis uit de opdracht).
Laatst bijgewerkt: 2026-12-08. game01 (VM 102) wordt door Ewoud opgezet; zijn stappen staan in [`../plan-blok1.md`](../plan-blok1.md) en het [proceslog](../process-log.md).

Het is bedoeld om elkaars werk te begrijpen, om stappen te herhalen op andere VM's en als voorbereiding op de verdediging.

| Nr  | Onderwerp                                                     | Status |
| --- | ------------------------------------------------------------- | ------ |
| 01  | [Git-repository](01-repo.md)                                  | klaar  |
| 02  | [IP-plan](02-ip-plan.md)                                      | klaar  |
| 03  | [edge01: VM en Debian-installatie](03-edge01-vm-en-debian.md) | klaar  |
| 04  | [edge01: netwerk, DNS en tijd](04-edge01-netwerk-dns-tijd.md) | klaar  |
| 05  | [SSH met sleutels](05-ssh-sleutels.md)                       | kyell, Ewoud en docent (sleutel 2026-12-07) op edge01 + media01; game01 klaar (2026-12-08) |
| 06  | [Docker en Compose](06-docker.md)                            | edge01, media01 en game01 klaar (game01: 2026-12-07) |
| 07  | [Uitnodigingspagina](07-uitnodigingspagina.md)               | draait op media01 (2026-12-04), contactsectie (2026-12-05); Traefik + firewall volgen |
| 08  | [Jellyfin (zonder login)](08-jellyfin.md)                    | draait op media01, direct play OK (2026-12-05); Traefik + OIDC volgen |
| 09  | [Authentik opzetten](09-authentik.md)                        | draait op media01, ingesteld (2026-12-05); Base URL naar `auth.pixelpeak.test` na Traefik |
| 10  | [De repo op de VM's (deploy keys)](10-repo-op-vm.md)        | edge01, media01 en game01 klaar (game01: 2026-12-07); stap 7 gedeelde map `/opt`: edge01 klaar (2026-12-08), media01 en game01 volgen |
| 11  | [media01: VM, Debian en baseline](11-media01-vm.md)          | klaar (2026-12-04) |
| 12  | [Authentik: groepen en accounts](12-authentik-groepen-accounts.md) | groepen, beheeraccounts en testgebruikers klaar (2026-12-05) |
| 13  | [Authentik: registratie met uitnodiging](13-authentik-enrollment.md) | IAM-03, IAM-04, IAM-05 (deel 1) PASS (2026-12-05) |
| 14  | [Authentik: lifecycle](14-authentik-lifecycle.md)            | IAM-06 Authentik-deel PASS (2026-12-05) |
| 15  | [Adminapp](15-adminapp.md)                                   | draait op media01 (2026-12-05); forward auth + TOTP volgen |
| 16  | [game01: VM, Debian en baseline](16-game01-vm.md)            | klaar (2026-12-08) |
| 17  | [Minecraft-server op game01](17-minecraft.md)                | draait, lokale join OK (2026-12-08); Tailscale volgt |
| 18  | [Rootless Docker (media01, edge01)](18-rootless-docker.md)  | media01 en edge01 rootless (2026-12-08), bron-IP bewaard, root-Docker uit; game01 optioneel (Ewoud); hardening per container volgt |
| 19  | [Traefik op edge01](19-traefik.md)                           | draait (2026-12-08): alle routes actief, beveiligde routes fail-closed, browser via naam OK; providers in Authentik (fase 8) en Tailscale volgen |
| 20  | [Interne DNS op edge01 (CoreDNS)](20-dns.md)                | draait (2026-12-08): zone `pixelpeak.test`, forward, acl (REFUSED voor vreemde bronnen); browser via NRPT OK; Split DNS (fase 5) volgt |

Elk bestand heeft dezelfde opbouw: **Wat**, **Hoe**, **Waarom**, **Controle** en **Valkuilen**.

Regels voor deze map:

- nooit wachtwoorden, sleutels, tokens of uitnodigingslinks;
- commando's mogen, maar geen uitvoer met gevoelige gegevens;
- bij elke nieuwe stap een nieuw genummerd bestand en een regel in de tabel hierboven.
