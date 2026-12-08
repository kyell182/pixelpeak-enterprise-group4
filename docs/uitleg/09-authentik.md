# 09 - Authentik opzetten

> **In het kort:** Authentik is onze identity provider: het beslist wie iemand is en tot welke groep hij hoort. We tonen hoe de drie containers (server, worker, PostgreSQL) samenwerken, waarom de database in een intern netwerk zonder poort zit, hoe de secrets in `.env` blijven en wat een trusted proxy is.
>
> | | |
> |---|---|
> | **Voorkennis** | [06](06-docker.md), [11](11-media01-vm.md), [18](18-rootless-docker.md) |
> | **Kernbegrippen** | identity provider, server/worker, Docker-netwerk `internal`, `.env`, trusted proxy (`X-Forwarded-For`), break-glass `akadmin`, embedded outpost |
> | **Tests** | PRX-03 (geen databasepoort), voorbereiding IAM-01 tot IAM-06 |

## Wat

Authentik (identity provider) op **media01**: een server, een worker en een PostgreSQL-database, elk in een eigen container. Bereikbaar als `auth.pixelpeak.test` via Traefik.

### Schema: containers en Docker-netwerken op media01

```mermaid
flowchart LR
    T["Traefik<br/>edge01"] -- "10.20.27.132:9000" --> S
    subgraph authentik["netwerk: authentik"]
        S["authentik-server"]
        W["authentik-worker"]
    end
    subgraph db["netwerk: db (internal)"]
        P[("PostgreSQL<br/>geen poort op host")]
    end
    S --> P
    W --> P
    subgraph apps["netwerk: apps"]
        J["jellyfin"]
        N["join-page"]
    end
```

Alleen server en worker kunnen bij de database. Jellyfin en join-page zitten in een ander netwerk en zien de database niet.

## Hoe

### 1. De containers in `media01/compose.yml`

| Dienst             | Taak                                                                 |
| ------------------ | -------------------------------------------------------------------- |
| `postgresql`       | database: gebruikers, groepen, flows, events                         |
| `authentik-server` | webinterface, API, login, en de ingebouwde outpost voor forward auth |
| `authentik-worker` | achtergrondtaken: e-mails, opschonen, blueprints, certificaten       |

**De database**

| Regel                                   | Betekenis                                                                           |
| --------------------------------------- | ----------------------------------------------------------------------------------- |
| `image: postgres:17-alpine`             | PostgreSQL versie 17, vaste hoofdversie, kleine Alpine-basis                        |
| `POSTGRES_PASSWORD: ${PG_PASS:?...}`    | wachtwoord uit `.env`; `:?` = stop met een foutmelding als het ontbreekt            |
| `${PG_DB:-authentik}`                   | waarde uit `.env`, of `authentik` als ze er niet in staat (`:-` = standaardwaarde)  |
| `authentik-db:/var/lib/postgresql/data` | benoemd volume, zodat de data bewaard blijft                                        |
| geen `ports:`                           | de database is **nergens** van buitenaf bereikbaar, ook niet vanaf de VM zelf       |
| `pg_isready`                            | ingebouwde test van PostgreSQL: is de database klaar om verbindingen te aanvaarden? |
| `$${POSTGRES_DB}`                       | `$$` = een echte `$` in de container; Compose vult hem dus niet zelf in             |
| `networks: db`                          | alleen in het databasenetwerk                                                       |

**Server en worker**

| Regel                                                    | Betekenis                                                                             |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `image: ghcr.io/goauthentik/server:2026.8.3`             | officieel image, vaste versie; server en worker **moeten** dezelfde versie hebben     |
| `command: server` / `command: worker`                    | hetzelfde image, maar in een andere rol                                               |
| `environment: &authentik-env`                            | YAML-anker: geef dit blok een naam                                                    |
| `environment: *authentik-env`                            | YAML-verwijzing: gebruik hetzelfde blok opnieuw (bij de worker)                       |
| `AUTHENTIK_SECRET_KEY`                                   | geheime sleutel om sessies en tokens te ondertekenen                                  |
| `AUTHENTIK_POSTGRESQL__HOST: postgresql`                 | de database heet `postgresql`; Docker zet die naam om naar het juiste container-IP    |
| `AUTHENTIK_LISTEN__TRUSTED_PROXY_CIDRS: 10.20.27.131/32` | alleen edge01 mag `X-Forwarded-For`-headers meesturen; `/32` = precies één adres      |
| `AUTHENTIK_ERROR_REPORTING__ENABLED: "false"`            | geen foutrapporten naar buiten sturen                                                 |
| `ports: "10.20.27.132:9000:9000"`                        | alleen de HTTP-poort, alleen op het labadres                                          |
| `authentik-data:/data`                                   | bestanden die Authentik bewaart (uploads, certificaten)                               |
| `./authentik/custom-templates:/templates`                | map voor eigen aanpassingen aan de loginpagina                                        |
| `depends_on ... service_healthy`                         | start pas als de database `healthy` is                                                |
| `networks: authentik, db`                                | server en worker praten met elkaar en met de database                                 |
| geen Docker-socket bij de worker                         | de worker hoeft geen containers te beheren; een socket geeft root-toegang tot de host |

**De netwerken**

| Netwerk                 | Wie                        | Waarom                                                                       |
| ----------------------- | -------------------------- | ---------------------------------------------------------------------------- |
| `apps`                  | join-page, jellyfin        | applicaties                                                                  |
| `authentik`             | server, worker             | Authentik-componenten onder elkaar                                           |
| `db` (`internal: true`) | postgresql, server, worker | alleen wie de database nodig heeft; `internal` = geen verbinding naar buiten |

### 2. Secrets aanmaken (op media01)

```bash
cd /opt/pixelpeak-enterprise-group4/media01
sudo install -m 600 -o dockersvc -g dockersvc ../.env.example .env
```

| Onderdeel | Betekenis |
|---|---|
| `install ... ../.env.example .env` | kopieer het voorbeeld naar een echte `.env` naast `compose.yml` (`..` = map hoger) |
| `-m 600` | alleen de eigenaar mag het bestand lezen en schrijven |
| `-o dockersvc -g dockersvc` | eigenaar is het dienstaccount van de rootless Docker: Compose draait als `dockersvc` en moet `.env` lezen (uitleg [18](18-rootless-docker.md)) |

Oorspronkelijk (2026-12-04) was `.env` van `kyell`, daarna van `root`; sinds rootless (2026-12-08) van `dockersvc`.

```bash
openssl rand -base64 36 | tr -d '\n'
openssl rand -base64 60 | tr -d '\n'
```

| Onderdeel       | Betekenis                                                                |
| --------------- | ------------------------------------------------------------------------ |
| `openssl rand`  | maak willekeurige bytes                                                  |
| `-base64`       | toon ze als leesbare tekst (letters, cijfers, `+`, `/`)                  |
| `36` / `60`     | aantal bytes: 36 voor het databasewachtwoord, 60 voor de geheime sleutel |
| `\| tr -d '\n'` | verwijder de regeleinde(s), zodat het één lange regel is                 |

Plak de eerste waarde achter `PG_PASS=` en de tweede achter `AUTHENTIK_SECRET_KEY=` (met `sudo nano .env`; de eigenaar blijft `dockersvc`). Bewaar ze ook in de wachtwoordmanager.

### 3. Starten

Als `dockersvc` (`sudo machinectl shell dockersvc@`):

```bash
cd /opt/pixelpeak-enterprise-group4/media01
docker compose config --quiet
docker compose up -d postgresql authentik-server authentik-worker
docker compose ps
docker compose logs -f authentik-server
```

| Onderdeel          | Betekenis                                                                                  |
| ------------------ | ------------------------------------------------------------------------------------------ |
| `config --quiet`   | controleer of `compose.yml` en `.env` geldig zijn, zonder iets te tonen; geen uitvoer = OK |
| `up -d <diensten>` | start alleen deze drie diensten op de achtergrond                                          |
| `ps`               | status: database `healthy`, server en worker `running`/`healthy`                           |
| `logs -f`          | volg de logs; eerste start duurt even (database-migraties)                                 |

### 3b. Controleren na het starten

```bash
docker compose ps
```

| Onderdeel | Betekenis |
|---|---|
| `docker compose ps` (als `dockersvc`) | alle containers uit `compose.yml` met hun status en poorten |
| `(healthy)` | de healthcheck van de container slaagt |
| `10.20.27.132:9000->9000/tcp` | poort 9000 van de VM (alleen op het labadres) wordt doorgestuurd naar poort 9000 in de container |
| `5432/tcp` **zonder** IP en `->` | de container gebruikt poort 5432 intern, maar die is **niet** gepubliceerd op de VM; alleen containers in het `db`-netwerk kunnen erbij |

```bash
sudo ss -tlnp | grep -E '5432|9000'
```

| Onderdeel | Betekenis |
|---|---|
| `ss -tlnp` | luisterende TCP-poorten (`-t` TCP, `-l` luisterend, `-n` getallen, `-p` programma) |
| `grep -E` | zoek met een uitgebreide reguliere expressie (`-E`), zodat `\|` "of" betekent |
| `'5432\|9000'` | toon regels met 5432 **of** 9000 |

Verwacht: alleen `10.20.27.132:9000`, niets met 5432. Dat bewijst dat de database niet vanaf de VM of het netwerk bereikbaar is (PRX-03). Het programma is sinds rootless `slirp4netns` (vroeger `docker-proxy`).

```bash
docker compose logs -f authentik-server
```

| In de logs | Betekenis |
|---|---|
| `/health/live/` met `status: 200` | de ingebouwde healthcheck slaagt |
| `received update trigger, refreshing outpost` | de ingebouwde outpost (voor forward auth) is gestart |
| `/api/v3/outposts/...` met `status: 200` | de outpost praat met de server |
| `"level": "error"` | foutmelding: nakijken |

### Resultaat eerste start (2026-12-05)

| Controle | Resultaat |
|---|---|
| `authentik-db` | Up, healthy, `5432/tcp` niet gepubliceerd |
| `authentik-server` | Up, healthy, `10.20.27.132:9000` |
| `authentik-worker` | Up, healthy, geen poort |
| `ss -tlnp` | alleen `10.20.27.132:9000`, geen 5432 |
| Logs | healthcheck 200, outpost gestart, geen errors |

### 4. Eerste beheerder (initial setup)

1. Surf naar het **hoofdadres**: `http://10.20.27.132:9000/` (tijdelijk rechtstreeks, later `http://auth.pixelpeak.test/`).
   - Rechtstreeks `/if/flow/initial-setup/` openen gaf bij ons eerst **"Aanvraag is geweigerd"** met de melding om via het hoofdadres te gaan. Via het hoofdadres opende de setup wel.
2. Vul het setup-formulier in:

| Veld | Ingevuld | Waarom |
|---|---|---|
| Email | `akadmin@pixelpeak.test` | fictief adres; er wordt geen e-mail verstuurd |
| Password | sterk wachtwoord, alleen in de wachtwoordmanager | `akadmin` is het **break-glassaccount van Authentik** |
| Base URL | voorlopig `http://10.20.27.132:9000` | zie hieronder |

**Base URL:** het adres waaronder Authentik bereikbaar is. Authentik gebruikt het voor links en voor OIDC (issuer, redirects). Het eindadres is `http://auth.pixelpeak.test`, maar dat werkt pas als Traefik en DNS op edge01 draaien. Nu al die naam invullen kan ervoor zorgen dat Authentik doorstuurt naar een adres dat nog niet bestaat.

**Adres van Authentik achter Traefik (afgewerkt 2026-12-08):** Authentik heeft geen aparte globale "Base URL". Voor OIDC gebruikt het het adres waarmee je het opvraagt (via Traefik: `auth.pixelpeak.test`). Wat wel ingesteld moet worden, is het adres van de **embedded outpost** (forward auth): Admin interface -> Applicaties -> **Buitenposten** (Outposts) -> `authentik Embedded Outpost` -> bewerken -> Geavanceerde instellingen:

| Sleutel | Waarde | Waarom |
|---|---|---|
| `authentik_host` | `http://auth.pixelpeak.test` | daarnaar stuurt de outpost gebruikers om in te loggen; niet het rechtstreekse `10.20.27.132:9000`, dat gaat dicht |
| `authentik_host_browser` | leeg | dan gebruikt de browser hetzelfde adres |
| `authentik_host_insecure` | `false` | gaat over het controleren van HTTPS-certificaten |

Bewijs: `2026-12-08-authentik-outpost-host.png`.

3. Na de setup: rechtsboven naar de **Admin interface**.
4. Daarna voor elk teamlid een **eigen** beheeraccount maken in de groep `pp-it-admins`, en `akadmin` alleen nog als noodaccount gebruiken.

**Plan B als de setup niet opent:** een eenmalige herstellink voor `akadmin` maken.

Als `dockersvc`, in `/opt/pixelpeak-enterprise-group4/media01`:

```bash
docker compose exec authentik-server ak create_recovery_key 10 akadmin
```

| Onderdeel | Betekenis |
|---|---|
| `docker compose exec <dienst> <commando>` | voer een commando uit in een draaiende container |
| `authentik-server` | in de Authentik-server |
| `ak` | het beheerprogramma van Authentik |
| `create_recovery_key` | maak een eenmalige login-link voor een gebruiker |
| `10` | geldig gedurende 10 minuten |
| `akadmin` | voor de standaard-beheerder |

De uitvoer is een pad (`/recovery/use-token/...`); zet `http://10.20.27.132:9000` ervoor. Die link geeft volledige beheerderstoegang: nergens noteren, meteen gebruiken.

## Waarom

- **Drie containers**: zo is Authentik opgebouwd. Sinds versie 2025.10 is Redis niet meer nodig; caching, de ingebouwde outpost en WebSockets lopen via PostgreSQL.
- **Database in een eigen, intern netwerk zonder poort**: de opdracht eist dat alleen Authentik PostgreSQL bereikt en dat er geen databasepoort op de host staat (sectie 5.3).
- **Secrets in `.env`, niet in `compose.yml`**: `compose.yml` staat in Git, `.env` niet (sectie 10).
- **Vaste versie**: geen `latest`. Authentik moet versie per versie geüpgraded worden, dus een onverwachte sprong is gevaarlijk.
- **Trusted proxy = alleen edge01**: anders kan iedereen een valse `X-Forwarded-For` meesturen en zich voordoen als een ander IP. Dit hoort bij de bescherming tegen header-spoofing (IAM-02, MAP-03).
- **Geen Docker-socket**: least privilege; wie de socket heeft, is in feite root op de VM.
- **Limieten**: media01 deelt zijn RAM tussen Jellyfin en Authentik, en de Proxmox-host heeft zelf weinig geheugen (incident 2026-12-08: OOM-kill van media01, zie `docs/architecture/resource-budget.md`).

## Controle

| Test | Verwacht | Resultaat |
|---|---|---|
| `docker compose ps` | drie containers gezond | OK (2026-12-05, opnieuw na rootless 2026-12-08) |
| `ss -tulpn \| grep 5432` op media01 | **niets**: geen databasepoort op de host | OK |
| `http://auth.pixelpeak.test` | loginpagina van Authentik via Traefik | OK (2026-12-08) |
| login via Traefik, Gebeurtenissen -> Logs | client-IP = echt IP van de gebruiker, niet `10.20.27.131` | OK: `10.21.2.100` ([bewijs](../testing/bewijs/2026-12-08-authentik-client-ip-via-traefik.png)) |

## Valkuilen

- `.env` nooit committen; `git status` mag het bestand niet tonen.
- Upgraden: altijd server **en** worker tegelijk, en versie per versie.
- Kijk voor de start na of er een nieuwere 2026-versie is, en lees de release notes.

