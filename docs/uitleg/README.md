# Uitleg: hoe en waarom

Deze map legt per stap uit **wat** we gedaan hebben, **hoe** (de commando's) en **waarom** (de reden of de eis uit de opdracht).
Het is bedoeld om elkaars werk te begrijpen, om stappen te herhalen op andere VM's en als voorbereiding op de verdediging.

| Nr  | Onderwerp                                                     | Status |
| --- | ------------------------------------------------------------- | ------ |
| 01  | [Git-repository](01-repo.md)                                  | klaar  |
| 02  | [IP-plan](02-ip-plan.md)                                      | klaar  |
| 03  | [edge01: VM en Debian-installatie](03-edge01-vm-en-debian.md) | klaar  |
| 04  | [edge01: netwerk, DNS en tijd](04-edge01-netwerk-dns-tijd.md) | klaar  |
| 05  | [SSH met sleutels](05-ssh-sleutels.md)                       | klaar voor kyell en Ewoud |
| 06  | [Docker en Compose](06-docker.md)                            | edge01 en game01 klaar |
| 07  | [Uitnodigingspagina](07-uitnodigingspagina.md)               | draait op media01 (2026-12-04); Traefik + firewall volgen |
| 08  | [Jellyfin (zonder login)](08-jellyfin.md)                    | draait op media01, direct play OK (2026-12-05); Traefik + OIDC volgen |
| 09  | [Authentik opzetten](09-authentik.md)                        | draait op media01 (2026-12-05); configuratie volgt |
| 10  | [De repo op de VM's (deploy keys)](10-repo-op-vm.md)        | edge01 en game01 klaar |
| 11  | [media01: VM, Debian en baseline](11-media01-vm.md)          | in uitvoering |
| 12  | [Authentik: groepen en accounts](12-authentik-groepen-accounts.md) | groepen, beheeraccounts en testgebruikers klaar (2026-12-05) |
| 13  | [Authentik: registratie met uitnodiging](13-authentik-enrollment.md) | IAM-03, IAM-04, IAM-05 (deel 1) PASS (2026-12-05) |
| 14  | [Authentik: lifecycle](14-authentik-lifecycle.md)            | IAM-06 Authentik-deel PASS (2026-12-05) |
| 15  | [Adminapp](15-adminapp.md)                                   | container klaar in repo; forward auth volgt |
| 16  | [game01: VM, Debian en baseline](16-game01-vm.md)            | klaar (2026-12-08) |

Elk bestand heeft dezelfde opbouw: **Wat**, **Hoe**, **Waarom**, **Controle** en **Valkuilen**.

Regels voor deze map:

- nooit wachtwoorden, sleutels, tokens of uitnodigingslinks;
- commando's mogen, maar geen uitvoer met gevoelige gegevens;
- bij elke nieuwe stap een nieuw genummerd bestand en een regel in de tabel hierboven.
