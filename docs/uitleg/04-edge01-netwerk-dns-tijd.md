# 04 - edge01: netwerk, DNS en tijd

> **In het kort:** hoe we een vast IP instelden in `/etc/network/interfaces`, DNS in `/etc/resolv.conf`, updates en tijdsynchronisatie. Bij het eerste DNS-probleem leerden we methodisch zoeken: eerst IP, dan DNS.
>
> | | |
> |---|---|
> | **Voorkennis** | [03](03-edge01-vm-en-debian.md) |
> | **Kernbegrippen** | statisch IP, `resolv.conf`, DHCP-client (`dhcpcd`), NTP / `systemd-timesyncd` |

## Wat

edge01 krijgt het vaste adres `10.20.27.131/16`, kan namen opzoeken en heeft de juiste tijd.

### Schema: troubleshooting van het DNS-incident

```mermaid
flowchart TD
    S(["apt update faalt:<br/>Temporary failure resolving"]) --> H1{"ping 10.20.0.1<br/>en 1.1.1.1 OK?"}
    H1 -- nee --> N["Netwerkprobleem:<br/>IP, gateway, kabel"]
    H1 -- ja --> H2{"Staat er een nameserver<br/>in /etc/resolv.conf?"}
    H2 -- nee --> O["Oorzaak: dns-nameservers werkt niet<br/>zonder resolvconf"]
    O --> F["Oplossing: nameserver 10.20.0.1<br/>in /etc/resolv.conf"]
    F --> P(["Postcheck: ping debian.org,<br/>apt update, tijdsync, reboot"])
    H2 -- ja --> X["DNS-server zelf nakijken"]
```

## Hoe

### 1. Huidige netwerkkaart en IP bekijken

```bash
ip -br a
```

| Onderdeel | Betekenis                                                   |
| --------- | ----------------------------------------------------------- |
| `ip`      | programma om netwerkinstellingen te bekijken en te wijzigen |
| `-br`     | brief: korte weergave, één regel per kaart                  |
| `a`       | afkorting van `address`: toon de IP-adressen                |

### 2. Vast IP instellen

Via de console, want een SSH-verbinding valt weg zodra het IP verandert.

```bash
sudo nano /etc/network/interfaces
```

| Onderdeel                 | Betekenis                                                                     |
| ------------------------- | ----------------------------------------------------------------------------- |
| `sudo`                    | als beheerder uitvoeren (dit bestand is van root)                             |
| `nano`                    | eenvoudige teksteditor in de terminal; bewaren met Ctrl+O, sluiten met Ctrl+X |
| `/etc/network/interfaces` | het bestand met de netwerkinstellingen van Debian                             |

Inhoud voor `ens18`:

```bash
auto ens18
iface ens18 inet static
    address 10.20.27.131/16
    gateway 10.20.0.1
```

| Regel                     | Betekenis                                                            |
| ------------------------- | -------------------------------------------------------------------- |
| `auto ens18`              | activeer de kaart `ens18` automatisch bij het opstarten              |
| `iface ens18`             | instellingen voor de interface (kaart) `ens18`                       |
| `inet`                    | IPv4                                                                 |
| `static`                  | vast adres, geen DHCP                                                |
| `address 10.20.27.131/16` | ons IP-adres; `/16` = de eerste 16 bits zijn het netwerk (10.20.x.x) |
| `gateway 10.20.0.1`       | router waar verkeer naar andere netwerken (internet) naartoe gaat    |

```bash
sudo systemctl restart networking
```

| Onderdeel    | Betekenis                                       |
| ------------ | ----------------------------------------------- |
| `systemctl`  | diensten beheren                                |
| `restart`    | stop en start opnieuw                           |
| `networking` | de dienst die `/etc/network/interfaces` toepast |

### 3. DNS instellen

```bash
echo "nameserver 10.20.0.1" | sudo tee /etc/resolv.conf
```

| Onderdeel              | Betekenis                                                                                              |
| ---------------------- | ------------------------------------------------------------------------------------------------------ |
| `echo "..."`           | maak de tekst `nameserver 10.20.0.1`                                                                   |
| `\|`                   | pipe: geef die tekst door aan het volgende commando                                                    |
| `sudo tee`             | schrijf de tekst als beheerder naar een bestand (en toon ze ook op het scherm); overschrijft de inhoud |
| `/etc/resolv.conf`     | het bestand waar Linux opzoekt welke DNS-server het moet gebruiken                                     |
| `nameserver 10.20.0.1` | gebruik 10.20.0.1 als DNS-server                                                                       |

Waarom niet gewoon `sudo echo "..." > /etc/resolv.conf`? Het `>` wordt uitgevoerd door je eigen shell, zonder beheerderrechten. Daarom `tee` met `sudo`.

### 4. Updates

```bash
sudo apt update && sudo apt full-upgrade -y
```

| Onderdeel          | Betekenis                                                                          |
| ------------------ | ---------------------------------------------------------------------------------- |
| `apt update`       | haal de nieuwste lijst met beschikbare pakketten op (installeert nog niets)        |
| `&&`               | voer het volgende alleen uit als het vorige lukte                                  |
| `apt full-upgrade` | werk alle geïnstalleerde pakketten bij, ook als daarvoor pakketten moeten wijzigen |
| `-y`               | automatisch "ja" antwoorden                                                        |

### 5. Tijd

```bash
sudo timedatectl set-timezone Europe/Brussels
```

| Onderdeel                      | Betekenis                              |
| ------------------------------ | -------------------------------------- |
| `timedatectl`                  | programma voor datum, tijd en tijdzone |
| `set-timezone Europe/Brussels` | zet de tijdzone op Belgische tijd      |

```bash
sudo timedatectl set-ntp true
```

| Onderdeel      | Betekenis                                                               |
| -------------- | ----------------------------------------------------------------------- |
| `set-ntp true` | zet automatische tijdsynchronisatie via NTP (Network Time Protocol) aan |

```bash
sudo systemctl restart systemd-timesyncd
```

| Onderdeel           | Betekenis                                                            |
| ------------------- | -------------------------------------------------------------------- |
| `systemd-timesyncd` | de dienst die de klok synchroniseert met tijdservers op het internet |

```bash
timedatectl
```

Toont de tijdinstellingen. `System clock synchronized: yes` betekent dat de klok juist staat.

## Waarom

- **Vast IP**: zie [02 - IP-plan](02-ip-plan.md).
- **DNS via /etc/resolv.conf**: de regel `dns-nameservers` in `/etc/network/interfaces` doet alleen iets als het pakket `resolvconf` geïnstalleerd is. Op een minimale Debian is dat niet zo. Daarom zetten we de DNS-server rechtstreeks in het bestand dat Linux echt gebruikt.
- **Updates**: de opdracht vraagt een bijgewerkte baseline (sectie 6.1).
- **Tijdsynchronisatie**: verplicht in de opdracht. Juiste tijd is ook nodig voor logs (incidentonderzoek), TLS-certificaten en vooral voor TOTP en tokens in Authentik: die werken niet als de klok afwijkt.

## Incident: "Temporary failure resolving"

| Stap        | Wat                                                                                         |
| ----------- | ------------------------------------------------------------------------------------------- |
| Symptoom    | `apt update` faalt, tijd niet gesynchroniseerd                                              |
| Hypothese 1 | geen netwerk -> `ping 10.20.0.1` en `ping 1.1.1.1` lukken, dus fout                         |
| Hypothese 2 | DNS werkt niet -> `/etc/resolv.conf` heeft geen `nameserver`, dus juist                     |
| Oorzaak     | `dns-nameservers` werkt niet zonder `resolvconf`; het bestand was een leeg restant van DHCP |
| Oplossing   | `nameserver 10.20.0.1` in `/etc/resolv.conf`                                                |
| Postcheck   | ping debian.org, apt update en tijdsync OK, ook na reboot                                   |

Tijdsync faalde om dezelfde reden: de tijdservers worden ook via hun naam opgezocht.

## Controle

```bash
ping -c 2 10.20.0.1
ping -c 2 debian.org
timedatectl | grep synchronized
```

| Onderdeel                          | Betekenis                                                       |
| ---------------------------------- | --------------------------------------------------------------- |
| `ping -c 2 10.20.0.1`              | test het netwerk **zonder** DNS: we gebruiken een IP-adres      |
| `ping -c 2 debian.org`             | test **met** DNS: de naam moet eerst omgezet worden naar een IP |
| `timedatectl \| grep synchronized` | toon alleen de regel over de tijdsync; moet `yes` zijn          |

Vanaf de beheer-pc (PowerShell):

```powershell
ssh kyell@10.20.27.131
```

| Onderdeel       | Betekenis                                                                          |
| --------------- | ---------------------------------------------------------------------------------- |
| `ssh`           | maak een beveiligde verbinding naar een andere computer en krijg daar een terminal |
| `kyell`         | de gebruikersnaam op die computer                                                  |
| `@10.20.27.131` | het adres van die computer (edge01)                                                |

## Valkuilen

- Pingen naar een IP-adres werkt wel en pingen naar een naam niet? Dan is het DNS, niet het netwerk.
- Bij media01 en game01 na het vaste IP meteen `/etc/resolv.conf` controleren.
- De VM's zelf blijven `10.20.0.1` als DNS gebruiken, ook nu CoreDNS op edge01 draait (beslissing blok 1, uitleg [20](20-dns.md)). Containers die een `pixelpeak.test`-naam nodig hebben, krijgen een `extra_hosts`-regel (bv. Jellyfin, uitleg [08](08-jellyfin.md)).
- **Achtergebleven DHCP-client** (media01, 2026-12-08): `/etc/network/interfaces` was correct, maar `dhcpcd` van de installatie draaide nog, gaf een tweede adres (`10.20.247.103`) en herschreef `resolv.conf` ("Generated by dhcpcd"). Opgelost door een herstart. Les: na het instellen van het vaste IP **altijd herstarten** en controleren met `pgrep -a dhcpcd` (moet leeg zijn) en `ip -br a` (alleen het vaste adres).
