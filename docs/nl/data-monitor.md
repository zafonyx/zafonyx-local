# Lokale datamonitor

Een praktische handleiding om te observeren wat Zafonyx Local over het netwerk verzendt, van buiten
de app, met een packet-capture-tool die je zelf draait. Het is een verificatierecept, geen
beschrijving van de interne werking van het product.

| | |
|---|---|
| **Document status** | Public |
| **Van toepassing op** | 2.0 tot en met 2.4.1 (uitgebracht); geplande items gemarkeerd |
| **Platform** | macOS en Windows |
| **Lees dit samen met** | [gegevensbescherming](data-protection.md) voor de geclaimde uitgaande paden, [waarborging](assurance.md) voor wat wel en niet is geverifieerd |

---

## 1. Wat deze handleiding toont, en wat niet

De claim van het product is smal en testbaar: er is geen server die kluisgegevens opslaat, geen
productanalytics en geen cloudsynchronisatie. Lokale netwerksynchronisatie en eenmalig delen zijn alleen apparaat-naar-apparaat. Crashrapportage is optioneel en kan worden uitgeschakeld in Instellingen.

Deze handleiding laat je het netwerkverkeer bekijken dat aan het app-proces wordt toegeschreven en
dat vergelijken met die claim, op macOS of op Windows.

Wat het **wel** toont:

- Welke externe adressen het app-proces benadert terwijl je een actie uitvoert.
- De servernaam (SNI) van een HTTPS-verbinding, wanneer die aanwezig is.
- Byte-tellers per verbinding, zodat je een handshake van een overdracht kunt onderscheiden.

Wat het **niet** toont:

- Payloadinhoud. TLS wordt niet onderschept, dus dit is alleen metadata.
- Welk kluisitem, indien een, bij een verbinding betrokken is.
- Of een verbinding die je niet hebt geactiveerd volgens een ander schema zou hebben plaatsgevonden.

---

## 2. Vereisten

| Vereiste | macOS | Windows |
|-------------|-------|---------|
| Besturingssysteem | Elke actuele macOS | Elke actuele Windows |
| `rustnet` | Een terminal-netwerkmonitor van derden met open source. Installeer deze vanuit het eigen project: [installatiehandleiding](https://github.com/domcyrus/rustnet/blob/main/INSTALL.md), [中文安装指南](https://github.com/domcyrus/rustnet/blob/main/INSTALL.zh-CN.md) | Dezelfde tool en installatieopties; vereist Npcap voor het opvangen (zie hieronder) |
| Packet-capture-stuurprogramma | geen — de ingebouwde capture-interface wordt gebruikt | **Npcap**, apart geïnstalleerd vanuit het eigen project. Standaard Npcap-instellingen worden ondersteund door actuele releases |
| `jq` | Homebrew | Scoop, Chocolatey of winget |
| Verhoogde terminal | `sudo` | Een verhoogde terminal kan nodig zijn, afhankelijk van de opties die bij het installeren van Npcap zijn gekozen |
| Zafonyx Local | Actief, minstens ontgrendeld, zodat het proces bestaat | Hetzelfde |

`rustnet` maakt geen deel uit van Zafonyx Local, wordt er niet mee geleverd en wordt er niet door
onderschreven. De uitvoer ervan is alleen zo nauwkeurig als de eigen procestoeschrijving.

---

## 3. De interface vinden die je verkeer draagt

De apparaatnaam is niet altijd degene die je verwacht, dus controleer in plaats van aan te nemen.

### 3.1 macOS

```bash
networksetup -listallhardwareports
```

Zoek het blok `Hardware Port: Wi-Fi` en lees de waarde van `Device:` ernaast — bijvoorbeeld `en1`
in plaats van `en0`.

Kruiscontroleer tegen de standaardroute:

```bash
route -n get default
```

```text
 route to: default
destination: default
       mask: default
    gateway: 192.168.1.1
  interface: en1
      flags: <UP,GATEWAY,DONE,STATIC,PRCLONING,GLOBAL>
 recvpipe  sendpipe  ssthresh  rtt,msec    rttvar  hopcount      mtu     expire
       0         0         0         0         0         0      1500         0
```

De waarde van `interface:` in die uitvoer is de waarde die je aan de capture-tool doorgeeft.

### 3.2 Windows

Toon de adapters en hun status:

```powershell
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status
```

De kolom `Name` is de vriendelijke naam van de adapter, bijvoorbeeld `Wi-Fi`. De capture-tool
accepteert zowel die vriendelijke naam als de apparaatnaam waaronder het capture-stuurprogramma de
adapter registreert, en lost de vriendelijke naam voor je op.

Om de interfaces te zien die de tool zelf als op te vangen beschouwt, en hoe hij ze noemt:

```powershell
rustnet --list-interfaces
```

Geef de gekozen naam door aan `-i`, tussen aanhalingstekens als deze een spatie bevat.

---

## 4. Alleen de verbindingen van de app opvangen

De expressie voor `--filter` houdt alleen verbindingen die aan het app-proces zijn toegeschreven; de
overige opties maken de uitvoer machinaal leesbaar en voorspelbaar.

De vlaggen zijn op beide platforms hetzelfde. Alleen de shell-continuatiesyntaxis en de verhoogde
prompt verschillen.

### 4.1 macOS

Vervang `en1` door je interface:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns
```

### 4.2 Windows

Vervang `Wi-Fi` door je adapternaam, en start de terminal verhoogd als Npcap is geïnstalleerd om
capture te beperken tot beheerders:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns
```

Het regelcontinuatiekarakter van PowerShell is een backtick aan het einde van de regel, niet een
backslash:

```powershell
rustnet -i "Wi-Fi" `
  --headless `
  --filter "process:zafonyx" `
  --output jsonl-delta `
  --refresh-interval 5000 `
  --no-resolve-dns
```

### 4.3 Wat de vlaggen doen

- `--headless` — geen interactieve interface, geschikt voor piping.
- `--filter 'process:zafonyx'` — beperkt tot het app-proces. De matching is een
  hoofdletterongevoelige substring tegen de procesnaam, dus het matcht zowel de naam van de
  Windows-executable als de macOS-procesnaam.
- `--output jsonl-delta` — één JSON-object per gebeurtenis, waarbij wijzigingen worden uitgevoerd in
  plaats van volledige snapshots.
- `--refresh-interval 5000` — een rapportagefrequentie van vijf seconden.
- `--no-resolve-dns` — adressen blijven numeriek, zodat de monitor zelf geen extra DNS-verkeer
  genereert.

---

## 5. De stroom beperken tot relevante records

Het `jq`-programma hieronder is identiek op beide platforms; alleen het capture-commando ervoor
verandert. Op macOS:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

Op Windows, hetzelfde als één regel in PowerShell:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

Een record wordt alleen afgedrukt wanneer aan alle drie voorwaarden is voldaan:

1. `type` is `delta` of `snapshot`.
2. `connection_count` is groter dan nul.
3. De array `connections` is niet leeg — een tweede waarborg, zodat een telling en een array die het
   oneens zijn nooit een lege rij opleveren.

Velden in elk uitgevoerd record:

| Veld | Betekenis |
|-------|---------|
| `type` | `snapshot` of `delta` |
| `ts` | Tijdstempel van de gebeurtenis |
| `connection_count` | Verbindingen geteld in deze gebeurtenis |
| `pid`, `process` | Proces waaraan de verbinding is toegeschreven |
| `remote` | Extern adres en poort |
| `sni` | Servernaam voor HTTPS, indien aanwezig |
| `proto` | Transportprotocol |
| `bytes_sent`, `bytes_recv` | Byte-tellers voor deze verbinding |

---

## 6. Een verslag van de sessie bewaren

Voeg de gereduceerde records toe aan een tijdelijk bestand zodat de sessie achteraf kan worden
bekeken.

macOS:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}' \
>> /tmp/zafonyx_only.jsonl
```

Windows:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}' | Add-Content -Encoding utf8 "$env:TEMP\zafonyx_only.jsonl"
```

Het tijdelijke bestand is onversleuteld en bevat geen kluisinhoud, maar het legt wel de adressen
vast die je apparaat heeft benaderd. Verwijder het wanneer de beoordeling klaar is.

---

## 7. Beperken tot HTTPS-verbindingen met een servernaam

Als je alleen geïnteresseerd bent in verbindingen die een servernaam noemen, voeg dan één term toe
aan de `select`:

```bash
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0 and (.connections[]?.sni != null))'
```

Verwacht dat dit verbindingen verbergt die geen servernaam dragen, waaronder gewone DNS en sommige
gepinde of IP-literal-verbindingen. Een leeg resultaat onder dit filter is geen bewijs dat er geen
verkeer was — controleer het ongefilterde bestand voordat je die conclusie trekt.

---

## 8. De verwachte servernamen (allowlist)

Een record waarvan de `sni` een van de onderstaande namen is, is verwacht verkeer. Een record met
een andere servernaam, toegeschreven aan het app-proces, is onverwacht en is het melden waard via
het kanaal in [SECURITY.md](SECURITY.md).

De lijst hangt af van de versie die u hebt geïnstalleerd. De store-versie (account) benadert alleen de
sentry.io-server, en alleen terwijl crashrapportage aanstaat in Instellingen. De single-machine-versie benadert
alle vier hieronder.

### 8.1 Store-versie (account)

| Servernaam (`sni`) | Doel | Wat het ontvangt |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | Crashrapportage, standaard aan, alleen verstuurd zolang u die aan laat staan | Technische details van de crash; nooit uw kluis |

Dat is de enige servernaam die de store-versie (account) benadert.

### 8.2 Single-machine-versie

| Servernaam (`sni`) | Doel | Wat het ontvangt |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | Crashrapportage, standaard aan, alleen verstuurd zolang u die aan laat staan | Technische details van de crash; nooit uw kluis |
| `app.passwordsafevault.com` | Updatecontrole, om te zien of er een nieuwere versie is | Geen kluisgegevens |
| `api.circlecoin.me` | Bestellingen en betalingen, met uw aankoopgegevens | Geen kluisgegevens |
| `app.circlecoin.me` | Licentiecontrole, om te bevestigen dat dit apparaat heeft betaald | Geen kluisgegevens |

De store-versie benadert alleen de sentry.io-server; de single-machine-versie benadert alle vier. Geen van
hen ontvangt ooit uw kluis, uw itemtitels of uw kluissleutel. Als er iets anders onder de naam van de app
opduikt, laat het ons weten via het kanaal in [SECURITY.md](SECURITY.md).

De host voor crashrapportage wordt alleen bij naam bekendgemaakt. Niets over de instelling van de app voor die
dienst wordt bekendgemaakt — het openbaarmakingsmodel in [documentation-set.md](documentation-set.md) houdt
configuratiedetails en waarden per apparaat achter. Een opname toont u de host hoe dan ook.

### 8.3 Lokaal netwerktransport (geen openbare server)

Lokale netwerksynchronisatie en eenmalig delen zijn peer-to-peer tussen twee apparaten op hetzelfde lokale
netwerk (Ethernet of Wi-Fi). Ze benaderen geen enkele openbare server, dus er verschijnt geen servernaam in
een capture voor dit verkeer — de peer is een adres op het lokale subnet, geen openbare `sni`.

Het ontvangende apparaat luistert alleen terwijl een koppelings- of delingsvenster voor
synchronisatie open is, en alleen op de lokale netwerkinterface. Het is geen open server: het is
niet bereikbaar vanaf het internet en het stopt met luisteren wanneer het venster eindigt.

De overdracht gebruikt een post-quantum sessiehandshake en geauthenticeerde versleuteling van elke
berichtbody (zie [cryptografie](cryptography.md)). Geen kluisinhoud, itemmetadata of kluissleutel
reist in het helder, en er wordt niets naar het internet gestuurd. Een uitgefaseerde oude
protocolversie wordt geweigerd in plaats van geaccepteerd.

### 8.4 Samenvatten wat de app werkelijk heeft benaderd

Verzamel de verschillende servernamen die in een sessie zijn gezien:

```bash
jq -r '.connections[]?.sni' /tmp/zafonyx_only.jsonl | sort -u
```

Op Windows, tegen het tijdelijke bestand dat is geschreven door het PowerShell-commando in §6:

```powershell
jq -r '.connections[]?.sni' "$env:TEMP\zafonyx_only.jsonl" | Sort-Object -Unique
```

Vergelijk het resultaat met de tabellen hierboven. Regels waarvan de servernaam leeg is, zijn
verbindingen die geen servernaam dragen — gewone DNS, of een verbinding naar een adres in plaats van
een naam — en vormen in geen van beide richtingen bewijs over de app.

---

## 9. Een sessie die je met de claim kunt vergelijken

1. Start de capture in één terminal en schrijf naar het tijdelijke bestand.
2. Vergrendel de app en laat hem een minuut vergrendeld. Er zou niets moeten worden verzonden
   terwijl hij rust.
3. Ontgrendel, toon één item en laat één eenmalige code omslaan. Elk van deze zou niets moeten
   benaderen; er is geen server om te benaderen.
4. Activeer een actie die bewust netwerk gebruikt — een updatecontrole, een aankooprechtcontrole of
   een ingeschakeld crashrapport — en bevestig dat de servernaam een van de verwachte namen in §8
   is, en dat dit het enige soort gebeurtenis is die een record oplevert.
5. Stop de capture en lees het tijdelijke bestand.

---

## 10. Het resultaat eerlijk lezen

- **Niets opgevangen is geen bewijs dat er niets verzonden is.** Een korte sessie bemonstert een
  venster; een schema dat je niet hebt geactiveerd valt erbuiten.
- **Een verbinding met een platformstore is verwacht waar het platform er een vereist.** Het
  aankooprecht wordt gecontroleerd tegen de store die het heeft uitgegeven, zoals beschreven in
  [gegevensbescherming](data-protection.md). De single-machine-versie controleert daarnaast
  aankooprecht en updates tegen haar eigen endpoints, vermeld in §8.2.
- **Crashrapportage wordt door de gebruiker beheerd.** Als je deze hebt ingeschakeld, kan een crash
  een verbinding opleveren die een schone sessie niet zou hebben.
- **De monitor is niet de app.** De toeschrijving hangt af van de capture-tool die de procestabel
  correct leest; een adres dat aan het app-proces is getagd, is een uitspraak van die tool.
- **Procestoeschrijving verschilt per platform.** Op macOS gebruikt de tool de capture-interface die
  procesmetadata draagt. Op Windows geeft hij de voorkeur aan Event Tracing for Windows en valt hij
  terug op de verbindingstabellen van het systeem wanneer tracing niet beschikbaar is — in die
  terugval kan een zeer kortstondig proces tussen tabel-snapshots gemist worden, en kunnen rijen
  zonder socket-eigenaar met een lege procesnaam verschijnen. Een record zonder procesnaam is in
  geen van beide richtingen bewijs over de app.
- **Dit is geen vervanging voor het dreigingsmodel.** Zie [dreigingsmodel](threat-model.md) voor
  waartegen het product zich wel en niet verdedigt.
