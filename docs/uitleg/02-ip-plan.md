# 02 - IP-plan

> **In het kort:** welke IP-adressen we onze drie VM's geven binnen ons groepsblok `10.20.27.130-139`, waarom we `/16` gebruiken, en hoe we vooraf controleerden dat een adres vrij was.
>
> | | |
> |---|---|
> | **Voorkennis** | [01](01-repo.md) |
> | **Kernbegrippen** | subnetmasker, gateway, lab-DNS `10.20.0.1`, adresconflict, ping |

## Wat

Vaste adressen voor de drie VM's binnen ons groepsblok. Het volledige plan staat in [`../network/ip-plan.md`](../network/ip-plan.md).

| Adres        | Machine                               |
| ------------ | ------------------------------------- |
| 10.20.27.5   | Proxmox-host (door docent, blijft zo) |
| 10.20.27.131 | edge01                                |
| 10.20.27.132 | media01                               |
| 10.20.27.133 | game01                                |

Gateway en DNS: `10.20.0.1`. Masker: `/16`.

### Schema

```mermaid
flowchart LR
    GW["Labgateway + DNS<br/>10.20.0.1"]
    subgraph PVE["Proxmox-host 10.20.27.5 (vmbr0)"]
        E["edge01<br/>10.20.27.131/16"]
        M["media01<br/>10.20.27.132/16"]
        G["game01<br/>10.20.27.133/16"]
    end
    E --> GW
    M --> GW
    G --> GW
    GW --> I((Internet))
```

Alle VM's hangen aan dezelfde bridge `vmbr0` en gebruiken **zelf** de labgateway voor internet. edge01 is geen router voor de andere VM's.

## Hoe

### Controleren of adressen vrij zijn

Uitgevoerd in de Shell van de Proxmox-node:

```bash
for i in 130 131 132 133; do ping -c 2 -W 1 10.20.27.$i > /dev/null && echo "$i BEZET" || echo "$i vrij"; done
```

| Onderdeel                  | Betekenis                                                                |
| -------------------------- | ------------------------------------------------------------------------ |
| `for i in 130 131 132 133` | herhaal het volgende 4 keer; `i` krijgt telkens één van die waarden      |
| `do ... done`              | begin en einde van wat herhaald wordt                                    |
| `;`                        | scheidt commando's op één regel                                          |
| `ping`                     | stuur een testpakketje naar een adres en wacht op antwoord               |
| `-c 2`                     | count: stuur 2 pakketjes                                                 |
| `-W 1`                     | wait: wacht maximaal 1 seconde op antwoord                               |
| `10.20.27.$i`              | het adres; `$i` wordt vervangen door 130, 131, ...                       |
| `> /dev/null`              | stuur de uitvoer naar "nergens", zodat het scherm leeg blijft            |
| `&&`                       | voer het volgende alleen uit als het vorige **lukte** (er kwam antwoord) |
| `echo "$i BEZET"`          | toon de tekst op het scherm                                              |
| `\|\|`                     | voer het volgende alleen uit als het vorige **mislukte** (geen antwoord) |

### De gateway opzoeken

```bash
ip route | grep default
```

| Onderdeel      | Betekenis                                                                        |
| -------------- | -------------------------------------------------------------------------------- |
| `ip route`     | toon de routeringstabel: waar verkeer naartoe gaat                               |
| `\|`           | pipe: geef de uitvoer door aan het volgende commando                             |
| `grep default` | toon alleen regels met het woord "default" (= de standaardroute, dus de gateway) |

Kan ook via Proxmox: node -> System -> Network.

## Waarom

- **Vaste adressen**: Traefik op edge01 moet de backends altijd op hetzelfde adres vinden, en firewallregels verwijzen naar IP's. Met DHCP kan een adres veranderen.
- **Masker /16 en niet /24**: het labnetwerk is `10.20.0.0/16`. Ons blok van tien adressen is alleen een afspraak, geen apart subnet. Met `/24` lag de gateway `10.20.0.1` buiten het eigen subnet en werkte het netwerk niet.
- **Eerst pingen**: een adres dat al in gebruik is, geeft een conflict en moeilijk te vinden fouten.
- **De Proxmox-host niet aanpassen**: de opdracht verbiedt wijzigingen aan de managementinterface of uplink. Dat hij buiten ons blok staat, is nagevraagd bij de docent.
- **Gateway = DNS**: `10.20.0.1` is router en DNS-server tegelijk, zoals een thuisrouter. Later krijgt edge01 een eigen DNS voor `*.pixelpeak.test` die de rest doorstuurt naar `10.20.0.1`.

## Valkuilen

- Geen adressen buiten het blok gebruiken voor VM's.
- edge01 is **niet** de gateway van media01 en game01; die gebruiken ook `10.20.0.1`.
