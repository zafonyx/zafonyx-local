# Gegevensbescherming

Wat Zafonyx Local opslaat, waar het dat opslaat, wat het apparaat kan verlaten, en welke derde
partijen betrokken zijn. Geschreven voor een privacyfunctionaris of juridisch beoordelaar die een
local-first product beoordeelt, niet een clouddienst.

| | |
|---|---|
| **Document status** | Public |
| **Van toepassing op** | 2.0 tot en met 2.4.1 (uitgebracht); geplande items gemarkeerd |
| **Claim-identificaties** | `DAT-nn` |
| **Kernpunt** | Geen enkele dienst slaat kluisgegevens op, dus de meeste leveranciersvragen over privacy komen neer op "niet van toepassing"; de single-machine-build heeft endpoints voor bestellingen en aankooprechten die records bevatten, nooit kluisinhoud — `DAT-11` |

Dit document beschrijft hoe het product is ontworpen om met gegevens om te gaan. Het is geen
juridisch advies, en het ontbreken van een certificering wordt vermeld in plaats van verdoezeld —
zie [assurance](assurance.md).

---

## 1. De structurele positie

**`DAT-01`** Het product exploiteert geen server die kluisgegevens, geheimen of accountgegevens
opslaat. Er is geen accountsysteem, geen cloudkluis, geen cloudsynchronisatie, geen server-side sleutel, geen
escrow, geen herstel door de leverancier en geen externe back-up. Lokale netwerksynchronisatie en
eenrichtingsdeling verplaatsen gegevens alleen tussen de eigen apparaten van de gebruiker. De organisatie die
Zafonyx Local maakt, bezit, verwerkt of heeft daarom geen toegang tot de kluis van een klant, en kan deze niet
op verzoek produceren — inclusief een verzoek van ons aan een klant, of van een klant aan ons.

Er bestaat wel een kleine set service-endpoints voor de single-machine-build — een updatedefinitie,
een bestel- en betalings-API en een controle van het aankooprecht van het apparaat. Ze bevatten
bestel- en aankooprechtrecords, nooit kluisinhoud. Ze worden op host vermeld in
[data-monitor §8](data-monitor.md#8-de-verwachte-servernamen-allowlist) en in §3 hieronder.

Drie gevolgen volgen hieruit, en zij vormen het antwoord op een groot deel van een standaard
leveranciersvragenlijst:

1. Er is geen gegevensverwerker die op kluisinhoud handelt, omdat er geen kluisinhoud wordt
   verzonden.
2. Er is geen grensoverschrijdende doorgifte van kluisgegevens, omdat er geen doorgifte is.
3. Er is geen server-side bewaartermijn voor kluisgegevens, omdat er geen server-side kopie is. De
   bewaring van een kluis is wat de gebruiker op zijn eigen apparaat bewaart. Bestel- en
   aankooprechtrecords bij het betalings-endpoint hebben hun eigen bewaartermijn — zie §5.

**`DAT-02`** De organisatie is geen verwerkingsverantwoordelijke of verwerker van de
kluisinhoud. De gebruiker bezit zijn eigen gegevens; de kluissleutel verlaat nooit zijn apparaat.

---

## 2. Gegevensinventaris

| Gegeven | Opgeslagen op apparaat | Versleuteld | Kan het apparaat verlaten |
|---------|------------------------|-------------|---------------------------|
| Wachtwoorden, seeds voor eenmalige codes, privésleutels van passkeys, SSH-privésleutels, geheimen van API-sleutels, privésleutels van sleutelparen, kaartgeheimen (gepland), crypto-herstelmateriaal (gepland) | Ja | Ja, per record | Alleen binnen een verzegelde container die de gebruiker aanmaakt of verstuurt |
| Categorienamen, itemtitels, notities, gebruikersnamen, SSH-hostdoelen, API-endpoints, openbare sleutels | Ja | Vertrouwelijke metadata, niet afzonderlijk versleuteld in rust | Alleen binnen een verzegelde container |
| Lokale Autofill-kopie (Apple-platforms, gebruikt door de systeem-Autofill-extensie) | Ja | Verzegeld onder een doelafgeleide sleutel; beperkt tot de login-velden die nodig zijn om aan te bieden en in te vullen | Nooit; gewist wanneer de kluis vergrendelt of Autofill wordt uitgeschakeld |
| Kluissleutel | Nee — alleen in het geheugen na aanwezigheid | n.v.t. | Nooit |
| Wrap-record | Ja | Bevat alleen de ingepakte sleutel | Nooit |
| Applicatie-PIN | Geen leesbare kopie | Verzegeld door hardware waar beschikbaar | Nooit |
| Back-up-wachtwoordzin | Nee | Nooit opgeslagen | Nooit |
| Koppelingstoken | Getoond, niet opgeslagen | n.v.t. | Nooit verzonden |
| Aankooprecht | Store-builds: beheerd door de platformwinkel. Single-machine-build: beheerd door het apparaat, bevestigd tegen het entitlement-endpoint van de leverancier | n.v.t. | Store-builds: alleen naar de winkel die het heeft uitgegeven. Single-machine-build: een query over het aankooprecht naar `app.circlecoin.me` |
| Crash- en diagnostische gegevens | Standaard aan; gebruiker kan zich afmelden in Instellingen | Bevat geen kluisgegevens | Ja, naar de crashrapportageprovider wanneer ingeschakeld |
| Gebruiksanalyses | **Geen verzameld** | n.v.t. | n.v.t. |

**`DAT-03`** Er worden geen productanalyses verzameld. Er is geen productanalytics-SDK, geen
gedragstracking en geen gebruik van advertentie-identificatoren.

**`DAT-04`** Crashrapportage is optioneel, standaard aan en kan worden uitgeschakeld in
Instellingen. Het sluit kluisinhoud, wachtwoorden, privésleutels, API-geheimen, klembordinhoud, PIN's,
seeds en metadata uit. De payload is beperkt tot wat nodig is om een crash te reproduceren.

---

## 3. Uitgaande paden

Er bestaan zeven paden: door de gebruiker geïnitieerde acties (export van een back-upbestand,
LAN-overdracht of eenmalige deling), standaard ingeschakelde crashrapportage (afmelden via
Instellingen), door het platform verplichte winkelaankoopstromen, en de eigen serviceaanroepen van
de single-machine-build — een updatedefinitie, een bestel- en betalings-API en een controle van het
aankooprecht van het apparaat. Niets anders verlaat het apparaat.

| Pad | Trigger | Inhoud | Bescherming |
|-----|---------|--------|-------------|
| Export van back-upbestand | Gebruikersactie | Volledige verzegelde container | Verzegeld onder een van een wachtwoordzin afgeleide sleutel; geen metadata in leesbare vorm; de gebruiker kiest waar het naartoe gaat |
| LAN-overdracht of eenmalige deling | Gebruikersactie, per sessie | Geselecteerde categorieën en hun records, inclusief hun geheimen | Geauthenticeerde post-quantumsessie; eenmalige levering; eenmaligheid afgedwongen door de afzender |
| Platformaankoop | Gebruikersactie | Winkeltransactie, zoals bij elke betaalde app | Volledig afgehandeld door de platformwinkel onder zijn eigen voorwaarden |
| Crashrapport | Standaard aan; gebruiker kan zich afmelden | Stack- en omgevingsgegevens, geen kluisgegevens | De provider is de enige derde partij die iets ontvangt |
| Updatedefinitie (single-machine-build) | Wanneer een update wordt gecontroleerd of het updatescherm wordt geladen | Een versiequery; geen kluisgegevens | HTTPS-verzoek naar `app.passwordsafevault.com`; het antwoord beschrijft alleen het updatescherm |
| Bestelling en betaling (single-machine-build) | Gebruikersactie, wanneer de app wordt gekocht | Bestel- en betalingsmetadata; geen kluisgegevens | HTTPS-verzoek naar `api.circlecoin.me`; de betaalflow is die van de dienst zelf |
| Aankooprechtcontrole (single-machine-build) | Wanneer de app controleert of dit apparaat heeft betaald | Een query over het aankooprecht van het apparaat; geen kluisgegevens | HTTPS-verzoek naar `app.circlecoin.me` |

**`DAT-05`** De apparaatvergrendelings-PIN wordt nooit verzonden, nooit gebruikt als
overdrachtsreferentie en nooit in leesbare vorm opgeslagen. Delen gebruikt een per-sessie-PIN die
op het verzendende apparaat wordt getoond.

**`DAT-06`** Een back-upbestand staat vanaf het moment dat het wordt geschreven onder controle van
de gebruiker. Waar het wordt opgeslagen, wie het kan lezen en hoe lang het wordt bewaard, zijn
beslissingen van de gebruiker, niet van ons. Een zwakke wachtwoordzin verzwakt de container,
ongeacht de KDF.

---

## 4. Derde partijen

| Partij | Rol | Ontvangen gegevens |
|--------|-----|--------------------|
| Apple App Store, Google Play, Microsoft Store | Verwerken de eenmalige aankoop en herstel | Transactie- en rechtgegevens, zoals bij elke betaalde app |
| Optionele crashrapportageprovider | Ontvangt crash-payloads terwijl rapportage is ingeschakeld (standaard aan; afmelden via Instellingen) | Technische crashgegevens, nooit kluisgegevens |
| Bestel- en betalingsdienst (single-machine-build) | Verwerkt de bestelling, int de betaling en legt het aankooprecht vast | Bestel- en aankooprechtmetadata, zoals bij elke directe aankoop; nooit kluisgegevens |
| Updatedefinitie-endpoint (single-machine-build) | Levert de definitie van het updatescherm | De versiequery; nooit kluisgegevens |

**`DAT-07`** Er is geen accountsysteem en geen sociale aanmelding. De kluis opent rechtstreeks en
Profiel wordt gebruikt voor lokale gebruiksgegevens en Aankopen herstellen, niet als een Zafonyx Local-login.
Waar een aankoop een account van een platformstore gebruikt, is dat account tussen de gebruiker en de
platformstore en wordt het alleen gebruikt voor betaling en herstel; geen enkele identiteitsprovider ontvangt
gegevens van het product.

**`DAT-08`** Er is geen andere derde partij betrokken dan de rijen hierboven. Er is geen
analyticsleverancier, geen advertentienetwerk, geen databroker en geen subverwerker die kluisinhoud
verwerkt.

**`DAT-11`** De volledige set servernamen die de app benadert, staat gepubliceerd in
[data-monitor §8](data-monitor.md#8-de-verwachte-servernamen-allowlist). Geen van deze namen
ontvangt kluisinhoud, itemmetadata of de kluissleutel. Een verbinding die aan het app-proces wordt
toegeschreven en een andere server noemt, is onverwacht en moet worden gemeld via
[SECURITY.md](SECURITY.md).

---

## 5. Bewaring en verwijdering

| Situatie | Wat er gebeurt |
|----------|----------------|
| Normaal gebruik | Gegevens blijven op het apparaat tot de gebruiker ze verwijdert |
| Verwijderen van een item of record | Dat record wordt uit de opslag verwijderd |
| Password Autofill-kopie | Op Apple-platforms gewist wanneer de kluis vergrendelt of Autofill wordt uitgeschakeld; op Android vereist Autofill ontgrendeling terwijl de kluis vergrendeld is; verwijderd met appgegevens |
| Expliciete reset | De gebruiker wordt om bevestiging gevraagd, waarna de kluis en het bijbehorende wrap-record worden verwijderd |
| De app verwijderen | Of appgegevens ook worden verwijderd, hangt af van het platform; beschouw dit als niet gegarandeerd en reset vóór het verwijderen |
| Crashrapporten | Bewaard door de provider onder zijn eigen beleid; wij ontvangen geen kluisgegevens om te bewaren |
| Server-side gegevens | Er bestaan geen kluisgegevens. Bestel- en aankooprechtrecords voor de single-machine-build worden beheerd door de dienst die de bestelling heeft verwerkt |

**`DAT-09`** Er is geen stille wisbewerking en geen automatische verwijdering van een kluis. Een
beschadigde of niet te openen kluis levert een uitleg en een expliciete, bevestigde reset op —
nooit een automatische. Zie [M3 §3.5](milestones/m3-encrypted-data-store.md#35-fout-en-reset).

---

## 6. Rechten en verzoeken

Omdat de organisatie geen kluisgegevens van klanten bezit, is de gebruikelijke
inzageprocedure niet van toepassing op kluisinhoud:

- **Inzage** — de gebruiker heeft de gegevens al, op zijn eigen apparaat.
- **Wissing** — lokaal uitgevoerd: records verwijderen, de kluis resetten of appgegevens
  verwijderen.
- **Overdraagbaarheid** — de back-upcontainer is de export. Het is een verzegeld document, geen
  platte-tekst-dump, naar ontwerp.
- **Rectificatie** — de gebruiker bewerkt zijn eigen records.
- **Bezwaar tegen verwerking** — er is geen verwerking van kluisinhoud om bezwaar tegen te maken.

**`DAT-10`** Een verzoek dat wij niet kunnen vervullen, is een verzoek over gegevens die wij niet
bezitten. Waar een verzoek betrekking heeft op de beperkte gegevens die wij wel verwerken — een
aankooprecord bij een platformwinkel, een bestelrecord bij de betalingsdienst, of een crashrapport
dat is verzonden terwijl rapportage was ingeschakeld — is de snelste route de platformwinkel, de
betalingsdienst of het eigen verzoekproces van de crashrapportageprovider.

---

## 7. Nalevingspositie, ronduit gesteld

- **Er wordt geen certificering geclaimd.** Geen SOC 2-rapport, geen ISO/IEC 27001-certificaat,
  geen FIPS 140-3-validatie. Zie [assurance](assurance.md).
- **Het ontwerp minimaliseert gegevens door architectuur**, niet door beleid: geen server bevat
  kluisgegevens of een sleutel, dus er is geen kluisdatabase om te compromitteren en geen sleutel om
  te dagvaarden. De bestel- en aankooprechtendpoints bevatten records, nooit kluisinhoud.
- **De eigen verplichtingen van een klant** — verwerkingsregisters, transfer impact assessments,
  leveranciersregisters — worden meestal vervuld door "geen gegevens verlaten het apparaat behalve
  door expliciete gebruikersactie", maar u dient dit te bevestigen tegen uw eigen regime in plaats
  van te vertrouwen op deze pagina.
- **Wij beschrijven het product niet als conform een specifieke regelgeving.** Een dergelijke
  verklaring hoort in een ondertekende overeenkomst, niet in een openbaar document.

---

## 8. Provenance

Bundelt de per mijlpaal gepubliceerde gegevensstroomfeiten — met name
[M0 §3.4](milestones/m0-foundation.md#36-verpakking) voor de afwezigheid van een accountsysteem,
[M1 §3.3](milestones/m1-secret-safe-vault.md#35-releasekwaliteit-werk) voor klembordafhandeling,
[M2](milestones/m2-hardware-root-of-trust.md) voor de PIN en hardwarematige sleutelbewaring,
[M4](milestones/m4-zero-trust-transfer.md) voor de twee uitgaande paden,
[M7](milestones/m7-passkeys.md) voor privésleutels van passkeys, en de uitgebrachte 2.3.4–2.3.8-functies
(Password Autofill, kluisitemtypen, SSH-agent) — plus de local-first invariant in [00-overview §3](milestones/00-overview.md#3-overkoepelende-invarianten). Er wordt geen
intern gegevensstroomdiagram of leverancierscontract weergegeven.
