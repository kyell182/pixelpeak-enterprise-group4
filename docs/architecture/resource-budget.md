# Resourcebudget (PVE-01)

Test `PVE-01`: de drie VM's blijven samen binnen het CPU-, RAM- en diskbudget van de Proxmox-machine (sectie 4.1 van de opdracht).

Regels uit sectie 4.1 die hier gecontroleerd worden:

- maximaal **5 processorkernen**, **15 GB RAM**, **75 GB opslag**;
- geen geheugenovercommit die de Proxmox-machine laat swappen;
- minstens **15 GB vrije opslag** voor Proxmox, tijdelijke bestanden en logs;
- maximaal één tijdelijke snapshot per VM;
- CPU, RAM en opslag monitoren tijdens de Jellyfin- en Minecrafttests.

## Toewijzing per VM

Bron: [`proxmox/vm-inventory.md`](../../proxmox/vm-inventory.md).

| VM         | vCPU  | RAM          | Ballooning | Disk (virtueel)  | Disk werkelijk gebruikt (2026-12-08) |
| ---------- | ----- | ------------ | ---------- | ---------------- | ------------------------------------ |
| edge01     | 1     | 1,5 GiB      | aan, min 1 GiB (sinds 2026-12-11) | 10 GiB           | 4,97 GiB                             |
| media01    | 2     | 5,5 GiB      | aan, min 3 GiB (sinds 2026-12-11) | 28 GiB           | 8,40 GiB                             |
| game01     | 2     | 3,5 GiB      | aan, min 3 GiB (2 GiB op 2026-12-11, verhoogd dezelfde dag) | 12 GiB (Discard) | 2,83 GiB                             |
| **Totaal** | **5** | **10,5 GiB** |            | **50 GiB**       | **16,2 GiB**                         |

## Meting op de host (2026-12-08, alle drie VM's actief)

Uitgevoerd door Ewoud als root op de Proxmox-host:

```bash
free -h
pvesm status
zfs list -o name,used,avail,refer
cat /sys/module/zfs/parameters/zfs_arc_max
```

| Onderdeel                           | Betekenis                                                                  |
| ----------------------------------- | -------------------------------------------------------------------------- |
| `free -h`                           | RAM en swap van de host, in leesbare eenheden                              |
| `pvesm status`                      | opslag zoals Proxmox ze ziet (totaal, gebruikt, vrij per opslag)           |
| `zfs list -o name,used,avail,refer` | alle ZFS-datasets en VM-disks met hun **werkelijk** gebruikte ruimte       |
| `zfs_arc_max`                       | maximale grootte (bytes) van de ZFS-leescache (ARC) in het RAM van de host |

Resultaat:

| Meting                              | Waarde                                                                    |
| ----------------------------------- | ------------------------------------------------------------------------- |
| RAM host                            | 13 GiB totaal, 8,2 GiB gebruikt, **5,5 GiB beschikbaar**                  |
| Swap host                           | **0** (geen swap)                                                         |
| ZFS-pool `rpool`                    | 26,4 GiB gebruikt + 45,3 GiB vrij = **±71,7 GiB (±77 GB)**                |
| waarvan Proxmox zelf (`rpool/ROOT`) | 9,42 GiB                                                                  |
| waarvan VM-disks (`rpool/data`)     | 16,2 GiB                                                                  |
| waarvan ISO's/templates (`local`)   | 0,76 GiB                                                                  |
| ZFS ARC maximum                     | 1 421 869 056 bytes = **1,32 GiB** (±10 % van het RAM, Proxmox-standaard) |

Let op: `pvesm status` toont voor `local-zfs` maar 61,5 GiB totaal, omdat die opslag alleen `rpool/data` telt (gebruikt + vrij), niet het besturingssysteem van Proxmox. De volledige pool is ±72 GiB, dus de 75 GB uit de opdracht klopt ongeveer.

## Beoordeling

### CPU: OK

5 vCPU voor 5 kernen. Er is geen overcommit van CPU. De host deelt dezelfde kernen, maar Proxmox zelf gebruikt weinig CPU.

### RAM: binnen budget, maar krap bij volledig gebruik

| Post                                            | GiB              |
| ----------------------------------------------- | ---------------- |
| VM's samen (vast, ballooning uit)               | 10,5             |
| ZFS ARC (maximum)                               | 1,3              |
| Proxmox zelf + QEMU-overhead per VM (schatting) | ±1,0 - 1,5       |
| **Totaal in het slechtste geval**               | **±12,8 - 13,3** |
| Beschikbaar op de host                          | 13               |

- Nu is er 5,5 GiB beschikbaar, omdat een VM pas echt RAM van de host gebruikt als ze het aanraakt. Na verloop van tijd vult Linux in elke VM het geheugen met cache, en dan loopt het gebruik op de host op tot de volledige toewijzing.
- Er is **geen swap**. Raakt het RAM van de host op, dan stopt de OOM-killer van de host een VM (meestal de grootste: media01). De regel "niet laten swappen" is dus nageleefd, maar de marge is klein.
- De ARC geeft geheugen terug als de host het nodig heeft; dat buffert een deel.

Maatregelen:

1. ~~**Ballooning uit** op media01 en game01: geen overcommit (regel 4.1).~~ Herzien op 2026-12-11 na twee OOM-kills: ballooning **aan** met een minimum per VM, met toestemming van de docent (zie onderaan).
2. **`mem_limit` op elke container** (Jellyfin, Authentik, Minecraft, kaart), zodat één dienst de VM niet volledig opslorpt.
3. **Minecraft-heap vast** (±2 GiB) binnen de 3,5 GiB van game01.
4. **Monitoren tijdens de Jellyfin- en Minecrafttests** (zie onder). Zakt `available` op de host onder **1 GiB**, dan verlagen we eerst de ARC (`zfs_arc_max`) en anders het RAM van game01 naar 3 GiB.

### Opslag: nu ruim, theoretisch onder de grens

| Scenario                            | Vrij in de pool                              |
| ----------------------------------- | -------------------------------------------- |
| Nu (2026-12-08)                     | **45,3 GiB** (> 15 GB: OK)                   |
| Alle VM-disks helemaal vol (50 GiB) | 45,3 - (50 - 16,2) = **±11,5 GiB** (< 15 GB) |

- De VM-disks zijn **thin provisioned**: een disk neemt pas ruimte in als de VM ze vult. Daarom past er meer virtuele disk dan er fysiek vrij is.
- Het slechtste geval is onrealistisch: media01 bevat maximaal 1 GB testmedia, en edge01 en game01 hebben weinig data. Toch documenteren we het als **risico**: zonder Discard geeft een VM verwijderde blokken niet terug, zodat het gebruik alleen maar stijgt.

Maatregelen:

1. **Discard aan** op game01. Op edge01 en media01 nakijken (`qm config 100` en `qm config 101`); dat zijn VM's van Kyell, dus wijzigen in overleg.
2. Docker-images en oude containers opruimen na upgrades (`sudo docker image prune`).
3. Geen snapshots behalve één tijdelijke per VM, verwijderen na de test.
4. **Drempel:** daalt `avail` van `rpool` onder **20 GiB**, dan eerst opruimen voor er iets bijkomt.

## Monitoring tijdens de tests

Op de Proxmox-host, tijdens het afspelen in Jellyfin en met een speler op Minecraft:

```bash
free -h
zfs list -o name,used,avail rpool
qm list
```

| Onderdeel  | Betekenis                                                       |
| ---------- | --------------------------------------------------------------- |
| `free -h`  | kolom `available` moet ruim boven 1 GiB blijven                 |
| `zfs list` | `avail` van `rpool` moet boven 15 GB (en liefst 20 GiB) blijven |
| `qm list`  | alle drie VM's `running`, niets onverwacht gestopt              |

Daarnaast het tabblad **Summary** van de host in de Proxmox-webinterface (grafieken van CPU, RAM en IO) als schermafbeelding bij het bewijs.

## Resultaat PVE-01

| Datum      | CPU | RAM                                                 | Opslag        | Snapshots    | Status                               |
| ---------- | --- | --------------------------------------------------- | ------------- | ------------ | ------------------------------------ |
| 2026-12-08 | 5/5 | 10,5 GiB toegewezen, 5,5 GiB beschikbaar, geen swap | 45,3 GiB vrij | na te kijken | PASS (rust), meting onder last volgt |

## Incident 2026-12-08 22:21: OOM-kill van media01 (aangevuld door Kyell)

Kernellog van de host:

```text
Dec 08 22:21:37 EnterpriseNetworking kernel: oom-kill:constraint=CONSTRAINT_NONE,...,global_oom,task_memcg=/qemu.slice/101.scope,task=kvm,pid=3101305,uid=0
Dec 08 22:21:37 EnterpriseNetworking kernel: Out of memory: Killed process 3101305 (kvm) total-vm:6701028kB, anon-rss:5753912kB, ...
```

Meting op de host na herstart van media01 (22:31):

| Meting                     | Waarde                                                   |
| -------------------------- | -------------------------------------------------------- |
| RAM host (`free -h`)       | **10 GiB totaal**, 9,3 GiB gebruikt, 1,6 GiB beschikbaar |
| Swap                       | 0                                                        |
| ZFS ARC (`size` / `c_max`) | 1 436 201 896 / 1 421 869 056 bytes (±1,34 / 1,32 GiB)   |

|                                 | Eerdere meting (Ewoud)      | Nu           |
| ------------------------------- | --------------------------- | ------------ |
| RAM host totaal                 | 13 GiB                      | **10 GiB**   |
| RAM VM's (vast, ballooning uit) | 10,5 GiB                    | 10,5 GiB     |
| Marge                           | ±2,5 GiB min ARC en Proxmox | **negatief** |

Beoordeling: **PVE-01 FAIL** zolang dit zo blijft: de VM's krijgen samen meer RAM dan de host heeft, de host heeft geen swap, dus de kernel doodt het grootste KVM-proces (media01, 5,5 GiB).

Open: bij de docent nagaan of het RAM van de host bewust verlaagd is (13 -> 10 GiB). Daarna RAM per VM herzien (bv. edge01 1 GiB, media01 3,5-4 GiB, game01 2,5 GiB) zodat VM's + ARC + Proxmox zelf binnen het RAM blijven.

### Meting game01 (2026-12-09 00:02, Kyell)

| Waar | Waarde | Betekenis |
|---|---|---|
| Proxmox -> game01 -> Summary | Memory 3,52 van 3,50 GiB (100 %) | zonder guest agent toont Proxmox het RAM dat het KVM-proces **op de host** vasthoudt; met ballooning uit blijft alles wat de VM ooit aanraakte bezet |
| `free -h` in game01 | used 1,3 GiB, available 2,0 GiB, swap in de VM 686 MiB (0 gebruikt) | wat de VM echt nodig heeft (Minecraft gepauzeerd, geen spelers) |

Conclusie: de VM's houden na verloop van tijd hun volledige toewijzing vast op de host. Samen 10,5 GiB + ZFS-ARC op een host van 10 GiB is niet houdbaar.

Voorstel (te bespreken met Ewoud, na het antwoord van de docent):

| VM | Nu | Voorstel | Opmerking |
|---|---|---|---|
| edge01 | 1,5 GiB | 1 GiB | Traefik + CoreDNS zijn licht |
| media01 | 5,5 GiB | 3,5 GiB | gebruik ±1,6 GiB; `mem_limit` Jellyfin naar 1 GB |
| game01 | 3,5 GiB | 2,5 GiB | `MAX_MEMORY` naar 1,5G, containerlimiet 2g |
| **Totaal** | 10,5 GiB | **7 GiB** | + ±1,3 GiB ARC + Proxmox ≈ 8,8 GiB < 10 GiB |

Uitvoeren: Proxmox -> VM -> Hardware -> Memory, daarna Shutdown + Start (een reboot in de VM laadt het nieuwe RAM niet).

## Beslissing 2026-12-11: guest agent en ballooning op alle VM's

Met toestemming van de docent (2026-12-11) hebben we op de drie VM's de QEMU guest agent geïnstalleerd en ballooning aangezet. Het voorstel om het RAM te verkleinen (7 GiB, hierboven) is daarmee vervangen: de maxima blijven, er komt een minimum bij.

**Waarom:** media01 werd twee keer hard gestopt door de OOM-killer van de host (2026-12-08 22:21 en een tweede keer tussen 2026-12-08 22:25 en 2026-12-11 11:28; `last -x` op media01 toont beide sessies met `crash`). Vlak vóór de wijziging stond de host op **86,1 %** RAM (bewijs `2026-12-11-proxmox-geheugen-voor-ballooning.png`). Met ballooning neemt Proxmox bij tekort (host > 80 %) eerst ongebruikt RAM terug uit de VM's, tot hun minimum, in plaats van een VM te killen. De guest agent laat Proxmox het echte gebruik in de VM zien.

| VM | ID | Maximum | Minimum | Na herstart (2026-12-11) |
|---|---|---|---|---|
| edge01 | 100 | 1500 MiB | 1024 MiB | 14:16: agent `active`, `virtio_balloon` geladen, total al 1,1 Gi (meteen teruggenomen: host > 80 %) |
| media01 | 101 | 5632 MiB | 3072 MiB | 14:20: agent `active`, `virtio_balloon`, total 5,3 Gi; alle containers terug `healthy` |
| game01 | 102 | 3584 MiB | 2048 MiB | 14:25: agent `active`, `virtio_balloon`, total 3,2 Gi, 1,9 Gi available; `minecraft` en `world-map` `healthy` |
| **Samen** | | **10,5 GiB** | **7 GiB** (na aanpassing game01) | minimums + ARC (1,3) + Proxmox (±1,5) ≈ 9,8 GiB, krap onder 10,17 GiB |

Werkwijze per VM (uitgevoerd door Kyell, één VM per keer):

1. In de VM: `sudo apt update && sudo apt install -y qemu-guest-agent`.
2. Proxmox -> VM -> Options -> **QEMU Guest Agent** aan (stond op edge01 al aan).
3. Proxmox -> VM -> Hardware -> Memory -> Edit -> Advanced: **Minimum memory** en **Ballooning Device** aan (stond op `balloon=0`).
4. **Shutdown** + **Start** in Proxmox (een reboot in de VM laadt de nieuwe hardware niet).
5. Controle: `uptime; systemctl is-active qemu-guest-agent; lsmod | grep virtio_balloon; free -h`, daarna `docker compose ps` als `dockersvc`.

| Onderdeel | Betekenis |
|---|---|
| `qemu-guest-agent` | kleine dienst in de VM waarmee Proxmox het echte RAM-gebruik, de IP-adressen en een nette shutdown kan opvragen |
| `balloon=0` | ballooning uit: de VM houdt altijd zijn volledige RAM vast |
| Minimum memory | zoveel RAM houdt de VM altijd; daaronder neemt Proxmox niets terug |
| `virtio_balloon` | het stuurprogramma in de VM dat RAM teruggeeft aan de host |

**Voor en na** (Proxmox, host `EnterpriseNetworking`):

| Meting | Voor (14:06) | Na (14:32) |
|---|---|---|
| RAM host | 86,1 % | **77,4 %** (7,87 van 10,17 GiB) |
| KSM sharing | - | 731 MiB (identieke geheugenpagina's tussen de VM's worden gedeeld) |
| Swap host | geen | geen (N/A) |
| Diensten (statuscode via Traefik) | join 200, rest 302 | join 200, rest 302 |

Bewijs: `docs/testing/bewijs/2026-12-11-proxmox-geheugen-voor-ballooning.png` en `-na-ballooning.png`.

**Aanpassing game01 (2026-12-11, 15:55, vraag van Ewoud):** na de herstart had Proxmox game01 al teruggeduwd tot zijn minimum: `free -h` total 1,8 Gi, 412 Mi available, al wat swap in gebruik. Minecraft mag tot 2,5 GB gebruiken, dus met spelers online dreigde een OOM in de VM. Minimum van game01 naar **3072 MiB**. Het nieuwe minimum werd wel opgeslagen, maar de VM kreeg niet vanzelf meer RAM; via Proxmox -> VM 102 -> **Monitor**: `info balloon` (toonde de huidige waarde) en `balloon 3072` -> `free -h` total 2,8 Gi, zonder herstart.

| Commando (Monitor van de VM) | Betekenis |
|---|---|
| `info balloon` | hoeveel RAM de VM nu echt heeft (MiB) |
| `balloon 3072` | het doel meteen op 3072 MiB zetten; de VM krijgt het geheugen terug |

Gevolg: de minimums samen zijn nu 7 GiB. Dat laat weinig over voor de host; PVE-01 is op 2026-12-11 op PASS gezet op basis van de meting na ballooning (77,4 %); een aparte belastingtest doen we niet. Tijdens de demo houden we het RAM van de host in Proxmox in het oog.

Risico dat blijft: als alle VM's tegelijk hun maximum echt nodig hebben, helpt ballooning niet (de minimums zijn dan te laag voor wat er draait). Daarom blijven de `mem_limit`s per container en de Minecraft-heap belangrijk.
