# M4 — Zero-trust overdracht

| | |
|---|---|
| **Release** | 2.3.0 |
| **Status** | Shipped |
| **Afhankelijk van** | M2 (hardware-omhulde sleutel), M3 (transactioneel samenvoegdoel) |
| **Ontgrendelt** | M5 / M6 (uitbreiding back-upsleutel), M7 (sessiepatronen) |
| **Thema** | Eén verzegelde back-upcontainer en een geauthenticeerde, post-kwantum overdrachtsessie |

---

## 1. Doel

- Een gestolen back-upbestand onthult geen wachtwoorden, geen metadata en geen kluissleutel.
- Bestandsback-up, eenmalig delen en LAN-overdracht gebruiken één verzegelde container.
- Elk overdrachtsverzoek en -antwoord is geauthenticeerd en versleuteld; een passieve waarnemer leert alleen berichtgroottes en timing.
- De apparaatvergrendelings-PIN verlaat nooit het apparaat.
- Een oude peer wordt geweigerd in plaats van een zwakker protocol te krijgen.

M4 consolideert drie oudere paden — bestandsback-up, eenmalig delen en LAN-overdracht — in één ontwerp. Elk draaide voorheen op eigen machinerie en een lagere lat; alle drie delen nu dezelfde container en dezelfde sessie.

---

## 2. Probleem

Vóór 2.3.0 deelden de drie paden geen ontwerp en haalden ze de bovenstaande lat niet. Vier hiaten motiveerden de herschrijving:

| Hiaat | Waarom het onacceptabel was |
|-------|-----------------------------|
| Metadata stond buiten de ciphertext | Iedereen met een back-upbestand kon categorienamen en itemtitels lezen |
| De containersleutel rustte op een geheim dat de benodigde entropie niet kan dragen | Een bestand dat het apparaat verlaat moet offline-aanvallen door de houder weerstaan |
| Het controlevlak was niet volledig verzegeld | Een LAN-waarnemer kon meer leren dan berichtgroottes en timing |
| Een apparaatcredential werd hergebruikt als overdrachtscredential | Een deelstroom mag niet om de apparaatvergrendelings-PIN vragen |

De eerdere paden zijn buiten gebruik gesteld. Hun interne details worden niet gepubliceerd, en oude peers worden geweigerd in plaats van ondersteund.

---

## 3. Ontwerp

### 3.1 Verzegelde back-upcontainer

Eén containerformaat dient bestandsback-up en LAN-overdracht.

Een container is een geversioneerde header gevolgd door één geauthenticeerde ciphertext over het hele document. De header bevat alleen wat een lezer nodig heeft om de body te openen — de formaatversie, de sleutelafleidingsparameters en de omhulde inhoudssleutel — en niets over de payload. Veldvolgorde en codering zijn implementatiedetail.

Documentinhoud:

- Accounts: categorienamen, itemtitels, beschrijvingen, tijdstempels en authenticatorverwijzingen.
- Authenticatorrecords: label, uitgever en geheim.
- Optionele recordlijsten toegevoegd door latere mijlpalen.

Elk geheim in het document is bovendien verzegeld onder een willekeurige per-back-up **inhoudssleutel**, zodat per-record ciphertext zijn bestaande vorm behoudt in plaats van als platte tekst in het document te verschijnen. De inhoudssleutel is willekeurig, wordt één keer gebruikt en na gebruik gewist.

**Sleutelhiërarchie**

```
passphrase  --memory-hard KDF-->  verpakkingssleutel
                                   │
                                   ▼
                            inhoudssleutel ontpakken  ──►  document ontsleutelen
```

- De omhullende sleutel verlaat nooit het geheugen en wordt nergens weggeschreven.
- De passphrase voor een bestandsback-up wordt door de gebruiker gekozen en afgedwongen op een minimale lengte; er is geen herstelpad.
- Voor LAN-overdracht bestaat het passphrase-materiaal uit het koppelingstoken plus de sessie-PIN, zodat een onderschepte payload niet alleen met de PIN kan worden geopend.
- De header is volledig geauthenticeerd: het wijzigen van elk headerveld maakt de ciphertext ongeldig.
- Opgegeven KDF-parameters worden **vóór** het uitvoeren van de KDF op grenzen gecontroleerd, zodat een vervaardigd bestand bij import het geheugen niet kan uitputten.
- De cipher kan een verkeerde passphrase niet onderscheiden van een beschadigd bestand, dus beide verschijnen als één melding.
- Eerdere containerformaten worden geweigerd in plaats van behouden als alleen-lezen compatibiliteit: ze haalden deze lat niet, en een lezer behouden zou het zwakkere ontwerp bereikbaar houden.

### 3.2 Bufferdiscipline

- Een geheim gaat van opgeslagen ciphertext naar een wisbare buffer, wordt rechtstreeks vanuit die buffer opnieuw verzegeld en onmiddellijk gewist.
- Er wordt tijdens back-up of herstel nooit een platte-tekstwachtwoord omgezet naar onveranderlijke tekst.
- De back-upbouwer leent de inhoudssleutel; de code die de container opende bezit en wist deze.
- De enige tekstwaarden in de stroom zijn ciphertext en metadata, die niet gewist hoeven te worden.

### 3.3 Eenmalig delen

- De afzender kiest categorieën en ontvangt een tijdelijke koppelingscode plus een vers gegenereerde sessie-PIN.
- De PIN wordt op het scherm van de afzender getoond, niet in de koppelingscode gecodeerd.
- De ontvanger bewijst de PIN, haalt de container op, voegt lokaal samen en stuurt nooit gegevens terug.
- De payload bevat alleen de geselecteerde categorieën en alleen de authenticatorrecords die aan items daarbinnen zijn gekoppeld.
- De eenmalige garantie wordt door de afzender afgedwongen: het schrijfpad wordt voor de hele deelsessie geweigerd, zodat een ontvanger die de routeringshint negeert nog steeds niet in de kluis van de afzender kan schrijven.
- Levering is eenmalig: de eerste succesvolle ophaling levert de payload en stopt de advertentie. Herhaald leveren gedurende het hele venster zou een ontsleutelbare payload bereikbaar houden.
- Herhaalde verkeerde PIN-pogingen sluiten het venster; de aftelling van de afzender eindigt en een nieuwe code is vereist.
- De apparaatvergrendelings-PIN wordt nooit gebruikt of vergeleken.

### 3.4 Geauthenticeerde overdrachtsessie

Beide overdrachtsmodi gebruiken dezelfde sessieopzet.

**Rollen:** de host adverteert een koppelingscode; het scannende apparaat leest deze. Beide overdrachtsmodi gebruiken dezelfde sessieopzet.

**Stroom, op ontwerpniveau:** de host biedt een efemere post-kwantum publieke sleutel aan. Het scannende apparaat bewijst kennis van het koppelingstoken en van de sessie-PIN in één berichtuitwisseling, en encapsuleert vervolgens een gedeeld geheim naar de host. De host valideert het verzoek voordat het decapsuleert, en elke richting van de sessie leidt zijn eigen sleutel af. Elk later verzoek- en antwoordlichaam is verzegeld onder zijn richtingsleutel.

**Beveiligingseigenschappen:**

- Het token is willekeurige data met hoge entropie. Het wordt nooit verzonden, en het authenticeert de koppeling in plaats van te versleutelen met een waarde die offline geraden kan worden.
- De PIN heeft lage entropie en draagt nooit bij aan de sessiesleutels. De sessie behoudt daardoor de volledige sterkte van de sleuteluitwisseling, en er is niets voor een offline-aanvaller om te testen.
- Het sleuteluitwisselingsmateriaal is efemeer en wordt één keer gebruikt; een replay wordt geweigerd.
- Een sessie is kortlevend en wordt met zijn sleutels afgebroken.
- Elke afwijzing ziet er voor de peer hetzelfde uit, zodat een aanvaller een verkeerd token niet kan onderscheiden van een verkeerde PIN, en een vreemde kan het ontvangende apparaat geen dialoogvenster laten tonen.
- Het ontvangende apparaat weigert een sessie tenzij zijn eigen vergrendelingscredential is geconfigureerd.

**Geen downgrade:** de koppelingscode draagt een expliciete protocolversie. Een peer die deze niet adverteert wordt geweigerd vóór het kiezen, en de afzender weigert het buiten gebruik gestelde endpoint. Er is bewust geen fallback.

### 3.5 Gebruikersinterface

- Overdracht biedt twee modi, sync en delen, achter de betaalde poort.
- Beide tonen de gegenereerde sessie-PIN onder de koppelingscode.
- Een koppelingscode wordt niet meer geadverteerd zodra de sessie tot stand is gebracht, wanneer de gebruiker de
  pagina verlaat, of wanneer van modus wordt gewisseld.
- Delen vereist ten minste één geselecteerde categorie en toont een aftelling tijdens het adverteren.
- Het resultaat meldt wat de overdracht bevatte, nooit de grootte van de lokale kluis.
- Een sync-scanactie accepteert ook een deelcode en volgt het alleen-ontvangen-pad.

---

## 4. Beslissingen en verworpen alternatieven

| Beslissing | Waarom |
|------------|--------|
| Eén container voor bestandsback-up en overdracht | Eén implementatie in plaats van twee; één formaat om te auditen |
| Memory-hard KDF over een gebruikerspassphrase voor bestanden | Een numeriek geheim kan de entropie niet dragen die een offline-bestendig bestand nodig heeft |
| Token plus sessie-PIN voor overdracht | Geen door de gebruiker getypte passphrase; het token draagt de entropie |
| Willekeurige per-back-up inhoudssleutel | Behoudt de per-record ciphertextvorm en ontsluit één keer |
| ML-KEM-768 | Post-kwantum, en beschikbaar in elke doelsplatformbibliotheek |
| PIN bewezen tijdens koppeling, nooit gebruikt als sleutelmateriaal | Een PIN met lage entropie mag de sessie niet verzwakken |
| Per-sessie PIN getoond op het zendende apparaat | Vervangt de herbruikbare apparaatvergrendelings-PIN; autorisatie wordt "kan het zendende scherm zien" |
| Eenmalige koppeling en eenmalige levering | Beperkt het blootstellingsvenster van een gefotografeerde code |
| Schrijfpad geweigerd voor de hele deelsessie | Dwingt eenmaligheid af bij de afzender, niet via ontvangersgedrag |
| Geen downgradepad | Een zwakkere fallback zou een aanvaller in staat stellen de buiten gebruik gestelde uitwisseling af te dwingen |
| Buiten gebruik gestelde containerformaten geweigerd | Ze haalden de vertrouwelijkheidslat niet; een lezer zou dat pad in leven houden |

Verworpen: de containersleutel afleiden uit de sleutels van de overdrachtsessie. Het zou de KDF-kosten wegnemen, maar vereist een eigen containerontwerp.

---

## 5. Componenten

| Verantwoordelijkheid | Rol |
|----------------------|-----|
| Containerservice | Verzegelen, openen, opgegeven parameters valideren, de header authenticeren |
| Payloadbouwer | Recordgeheimen opnieuw verzegelen van de kluissleutel naar de inhoudssleutel en terug |
| Passphrase-dialogen | Invoer voor back-up en herstel, met bevestiging bij export |
| Overdrachtservice | Adverteren, sessielevensduur, eenmalige afdwinging |
| Sessielaag | Efemere sleuteluitwisseling, koppelingsbewijs, per-richting verzegeling |
| Samenvoegservice | De container openen, opnieuw versleutelen naar de lokale kluis, een samenvatting rapporteren |
| Overdrachts-UI | Sync- en deelsegmenten, scannen, voortgangs- en resultaatstatussen |

---

## 6. Security properties

**Container**

- [x] Een container verzegeld op het ene apparaat opent op een ander met dezelfde passphrase, en alleen met de juiste passphrase.
- [x] De header bevat geen payloadmetadata: categorienamen en titels verschijnen nergens buiten de ciphertext.
- [x] Recordgeheimen in het document blijven ciphertext, geen platte tekst.
- [x] Elke wijziging aan de ciphertext of de header wordt gedetecteerd en geweigerd.
- [x] Opgegeven kostenparameters worden op grenzen gecontroleerd voordat duur werk begint, zodat een vervaardigd bestand het geheugen niet kan uitputten.
- [x] Buiten gebruik gestelde formaten en misvormde invoer worden geweigerd in plaats van half gelezen.

**Herstel en overdracht**

- [x] Een overdrachtspayload opent alleen met zowel het koppelingstoken als de sessie-PIN.
- [x] Een verkeerd token en een verkeerde PIN produceren dezelfde waarneembare fout.
- [x] Categorienamen, titels en geheimen verschijnen in geen enkel verzoek- of antwoordlichaam.
- [x] Herstelde geheimen worden opnieuw versleuteld onder de sleutel van het doelapparaat.
- [x] Een peer die de huidige protocolversie niet adverteert wordt geweigerd vóór het verbinden.
- [x] Het buiten gebruik gestelde endpoint wordt geweigerd.

**Delen**

- [x] De sessie-PIN wordt per deelactie gegenereerd en de apparaatvergrendelings-PIN wordt niet geaccepteerd.
- [x] Herhaalde verkeerde PIN's sluiten het venster.
- [x] Een ontvanger kan niet in de kluis van de afzender schrijven, zelfs niet als hij het eenmalige signaal negeert.
- [x] De payload bevat precies de geselecteerde categorieën en de daaraan gekoppelde authenticatorrecords.
- [x] Levering is eenmalig; de payload wordt na een succesvolle ophaling niet opnieuw aangeboden.

---

## 7. Risico's en resterende hiaten

| Risico | Status |
|--------|--------|
| Een host op hetzelfde netwerk kan een koppelingsvenster bezetten met nepverzoeken | Geaccepteerde beschikbaarheidsoverlast; geen impact op vertrouwelijkheid |
| Passphrase-entropie is de echte limiet voor bestandsback-ups | Alleen een minimale lengte wordt afgedwongen; er is geen sterkte-indicator |
| Geen herstel voor een verloren back-up-passphrase | Naar ontwerp; vermeld in het dialoogvenster |
| Platte tekst bestaat kortstondig in het geheugen tijdens back-up | Onvermijdelijk met per-record versleuteling; één record tegelijk, buffer gewist |
| Eén container betekent één blast radius | Geaccepteerd; de tamper- en round-trip-eigenschappen hierboven zijn de waarborg |
| Memory-hard KDF-kosten op oudere telefoons | Parameters reizen mee met de container en zijn gedimensioneerd voor oudere mid-range hardware |
| Delen en sync delen één sessieontwerp | Geaccepteerd; een defect treft beide, daarom dekken de eigenschappen hierboven beide |

---

## 8. Provenance

Afgeleid van het geleverde gedrag van de 2.3.0-release en de openbare releasegeschiedenis. Wire-indelingen, veldnamen, endpointpaden, associated-data-strings, statuscodes en bronlocaties worden achtergehouden onder het openbaarmakingsmodel in de [index](../documentation-set.md).
