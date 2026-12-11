# Uitleg: hoe en waarom

Deze map legt per stap uit **wat** we gebouwd hebben, **hoe** (de commando's, met uitleg per onderdeel) en **waarom** (de reden of de eis uit de opdracht). Ze dient om elkaars werk te begrijpen, stappen te herhalen op een andere VM en als voorbereiding op de verdediging.

Laatst bijgewerkt: 2026-12-08.

## Leerpad

Lees in de volgorde van de pijlen. Elke uitleg noemt bovenaan welke uitleg je eerst moet kennen.

```mermaid
flowchart TB
    subgraph A["A. Basis: VM's en beheer"]
        U01["01 Repo"] --> U02["02 IP-plan"] --> U03["03 edge01 VM"] --> U04["04 netwerk, DNS, tijd"] --> U05["05 SSH-sleutels"] --> U06["06 Docker"] --> U10["10 Repo op de VM's"]
        U04 --> U11["11 media01"]
        U04 --> U16["16 game01"]
    end
    subgraph B["B. Identiteit: Authentik"]
        U09["09 Authentik opzetten"] --> U12["12 Groepen en accounts"] --> U13["13 Registratie met uitnodiging"] --> U14["14 Lifecycle"]
    end
    subgraph C["C. Ingang: edge01"]
        U19["19 Traefik"] --> U20["20 Interne DNS"] --> U21["21 Firewall"] --> U23["23 Tailscale"]
    end
    subgraph D["D. Diensten"]
        U07["07 Uitnodigingspagina"]
        U08["08 Jellyfin + OIDC"]
        U15["15 Adminapp"]
        U17["17 Minecraft"] --> U22["22 Wereldkaart"]
    end
    U18["18 Rootless Docker"]
    U10 --> U09
    U10 --> U07
    U10 --> U19
    U16 --> U17
    U06 --> U18
    U18 --> U21
    U21 --> U22
    U09 --> U08
    U19 --> U08
    U14 --> U15
    U19 --> U15
```

| Blok          | Waar het over gaat                                                                       | Uitleg            |
| ------------- | ---------------------------------------------------------------------------------------- | ----------------- |
| A. Basis      | drie Debian-VM's met vast IP, DNS, tijd, SSH-sleutels, Docker en de repo in `/opt`       | 01-06, 10, 11, 16 |
| B. Identiteit | Authentik beslist wie wie is en wie waar binnen mag: groepen, uitnodigingen, offboarding | 09, 12, 13, 14    |
| C. Ingang     | Traefik is de enige deur voor webverkeer; CoreDNS maakt de namen `*.pixelpeak.test`; de firewall houdt de backends dicht | 19, 20, 21, 23 |
| D. Diensten   | wat gebruikers zien: uitnodigingspagina, Jellyfin, adminpagina, Minecraft, wereldkaart   | 07, 08, 15, 17, 22 |
| Verbetering   | Docker zonder root op de drie VM's                                                       | 18                |

## Overzicht en status

| Nr  | Onderwerp                                                            | Van   | Status                                                                  |
| --- | -------------------------------------------------------------------- | ----- | ----------------------------------------------------------------------- |
| 01  | [Git-repository](01-repo.md)                                         | Kyell | klaar                                                                   |
| 02  | [IP-plan](02-ip-plan.md)                                             | Kyell | klaar                                                                   |
| 03  | [edge01: VM en Debian](03-edge01-vm-en-debian.md)                    | Kyell | klaar                                                                   |
| 04  | [edge01: netwerk, DNS en tijd](04-edge01-netwerk-dns-tijd.md)        | Kyell | klaar                                                                   |
| 05  | [SSH met sleutels](05-ssh-sleutels.md)                               | Kyell | klaar op de drie VM's, ook voor de docent                               |
| 06  | [Docker en Compose](06-docker.md)                                    | Kyell | klaar op de drie VM's                                                   |
| 07  | [Uitnodigingspagina](07-uitnodigingspagina.md)                       | Kyell | via Traefik (`join.pixelpeak.test`); contactsectie, `server_tokens off` |
| 08  | [Jellyfin + login via Authentik](08-jellyfin.md)                     | Kyell | JEL-01 en JEL-02 PASS (2026-12-08)                                      |
| 09  | [Authentik opzetten](09-authentik.md)                                | Kyell | via Traefik; outpost op `auth.pixelpeak.test`                           |
| 10  | [De repo op de VM's](10-repo-op-vm.md)                               | Kyell | gedeelde map `/opt` op de drie VM's                                     |
| 11  | [media01: VM, Debian en baseline](11-media01-vm.md)                  | Kyell | klaar                                                                   |
| 12  | [Authentik: groepen en accounts](12-authentik-groepen-accounts.md)   | Kyell | klaar                                                                   |
| 13  | [Authentik: registratie met uitnodiging](13-authentik-enrollment.md) | Kyell | IAM-03, IAM-04, IAM-05 PASS                                             |
| 14  | [Authentik: lifecycle](14-authentik-lifecycle.md)                    | Kyell | IAM-06 (Authentik + Jellyfin-sessie) PASS                                            |
| 15  | [Adminapp](15-adminapp.md)                                           | Kyell | IAM-01 en IAM-02 PASS (2026-12-09, rechtstreeks dicht 2026-12-11)      |
| 16  | [game01: VM, Debian en baseline](16-game01-vm.md)                    | Ewoud | klaar                                                                   |
| 17  | [Minecraft-server op game01](17-minecraft.md)                        | Ewoud | lokale join OK; Tailscale volgt                                         |
| 18  | [Rootless Docker](18-rootless-docker.md)                             | Kyell | media01, edge01 en game01 rootless; hardening per container volgt       |
| 19  | [Traefik op edge01](19-traefik.md)                                   | Ewoud | alle routes actief, beveiligde routes fail-closed                       |
| 20  | [Interne DNS op edge01 (CoreDNS)](20-dns.md)                         | Ewoud | zone `pixelpeak.test`, acl; Split DNS volgt                             |
| 21  | [Firewall op de drie VM's (nftables)](21-firewall.md)               | Ewoud | game01 en edge01 actief + blijvend (2026-12-10); media01 volgt (Kyell) |
| 22  | [Wereldkaart van de labowereld (BlueMap)](22-wereldkaart.md)        | Ewoud | render + nginx OK (2026-12-10); route fail-closed, provider volgt (Kyell) |
| 23  | [Tailscale: toegang van buiten het lab](23-tailscale.md)          | Ewoud | 3 VM's getagd, policy, DNAT, Split DNS OK (2026-12-11); gebruikerstests volgen |

## Hoe een uitleg is opgebouwd

| Deel            | Wat je er vindt                                                            |
| --------------- | -------------------------------------------------------------------------- |
| **In het kort** | wat we bouwden en waarom, voorkennis, kernbegrippen en bijhorende tests                |
| **Wat**         | wat er gebouwd wordt, met een schema                                       |
| **Hoe**         | de stappen in volgorde; bij elk commando een tabel *Onderdeel / Betekenis* |
| **Waarom**      | de reden of de eis uit de opdracht                                         |
| **Controle**    | hoe je nagaat dat het werkt, met de resultaten en datum                    |
| **Valkuilen**   | wat misliep of kan mislopen, en hoe je het oplost                          |

## Docker-commando's: let op welke VM

| VM                      | Docker                                     | Hoe je een Docker-commando uitvoert                                                                                                                                                                         |
| ----------------------- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| edge01, media01, game01 | **rootless** (sinds 2026-12-08, uitleg 18) | `sudo machinectl shell dockersvc@`, dan `docker compose ...` zonder sudo; of in één regel: `sudo machinectl shell dockersvc@ /bin/bash -lc 'cd /opt/pixelpeak-enterprise-group4/<vm> && docker compose ps'` |

Uitleg die vóór 2026-12-08 geschreven is, toont soms nog `sudo docker`; zo werd het toen uitgevoerd. Op alle drie de VM's gebruik je nu de rootless vorm.

## Regels voor deze map

- nooit wachtwoorden, sleutels, tokens, client secrets of uitnodigingslinks;
- commando's mogen, uitvoer met gevoelige gegevens niet;
- elke nieuwe stap krijgt een nieuw nummer en een regel in de tabel; kijk eerst welk nummer vrij is (`git pull`).
