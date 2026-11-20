# Gegevensbescherming

Wat Zafonyx Local opslaat, waar het dat opslaat, wat het apparaat kan verlaten, en welke derde
partijen betrokken zijn. Geschreven voor een privacyfunctionaris of juridisch beoordelaar die een
local-first product beoordeelt, niet een clouddienst.

| | |
|---|---|
| | | | **Document status** | Public |
| **Van toepassing op** | 2.0 tot en met 2.3.0 (uitgebracht); geplande items gemarkeerd |
| **Claim-identificaties** | `DAT-nn` |
| **Kernpunt** | Er is geen dienst die klantgegevens opslaat, dus de meeste leveranciersvragen over privacy komen neer op "niet van toepassing" |

Dit document beschrijft hoe het product is ontworpen om met gegevens om te gaan. Het is geen
juridisch advies, en het ontbreken van een certificering wordt vermeld in plaats van verdoezeld —
zie [assurance](assurance.md).

---

## 1. De structurele positie

**`DAT-01`** Het product exploiteert geen server die kluisgegevens, geheimen of accountgegevens
opslaat. Er is geen cloudsynchronisatie, geen server-side sleutel, geen escrow en geen externe
back-up. De organisatie die Zafonyx Local maakt, bezit, verwerkt of heeft daarom geen toegang tot
de kluis van een klant, en kan deze niet op verzoek produceren — inclusief een verzoek van ons aan
een klant, of van een klant aan ons.

Drie gevolgen volgen hieruit, en zij vormen het antwoord op een groot deel van een standaard
leveranciersvragenlijst:

1. Er is geen gegevensverwerker die op kluisinhoud handelt, omdat er geen kluisinhoud wordt
   verzonden.
2. Er is geen grensoverschrijdende doorgifte van kluisgegevens, omdat er geen doorgifte is.
3. Er is geen server-side bewaartermijn, omdat er geen server-side kopie is. De bewaartermijn is
   wat de gebruiker op zijn eigen apparaat bewaart.

**`DAT-02`** De organisatie is geen verwerkingsverantwoordelijke of verwerker van de
kluisinhoud. De gebruiker bezit zijn eigen gegevens; de kluissleutel verlaat nooit zijn apparaat.

---

## 2. Gegevensinventaris

| Gegeven | Opgeslagen op apparaat | Versleuteld | Kan het apparaat verlaten |
|---------|------------------------|-------------|---------------------------|
| Wachtwoorden, seeds voor eenmalige codes, kaartgeheimen, crypto-herstelmateriaal | Ja | Ja, per record | Alleen binnen een verzegelde container die de gebruiker aanmaakt of verstuurt |
| Categorienamen, itemtitels, notities | Ja | Vertrouwelijke metadata, niet afzonderlijk versleuteld in rust | Alleen binnen een verzegelde container |
| Kluissleutel | Nee — alleen in het geheugen na aanwezigheid | n.v.t. | Nooit |
| Wrap-record | Ja | Bevat alleen de ingepakte sleutel | Nooit |
| Applicatie-PIN | Geen leesbare kopie | Verzegeld door hardware waar beschikbaar | Nooit |
| Back-up-wachtwoordzin | Nee | Nooit opgeslagen | Nooit |
| Koppelingstoken | Getoond, niet opgeslagen | n.v.t. | Nooit verzonden |
| Aankooprecht | Beheerd door de platformwinkel | n.v.t. | Alleen naar de winkel die het heeft uitgegeven |
| Crash- en diagnostische gegevens | Standaard aan; gebruiker kan zich afmelden in Instellingen | Bevat geen kluisgegevens | Ja, naar de crashrapportageprovider wanneer ingeschakeld |
| Gebruiksanalyses | **Geen verzameld** | n.v.t. | n.v.t. |

**`DAT-03`** Er worden geen productanalyses verzameld. Er is geen productanalytics-SDK, geen
gedragstracking en geen gebruik van advertentie-identificatoren.

**`DAT-04`** Crashrapportage is optioneel, standaard aan en kan worden uitgeschakeld in
Instellingen. Het sluit kluisinhoud, wachtwoorden, klembordinhoud, PIN's, seeds en metadata uit.
De payload is beperkt tot wat nodig is om een crash te reproduceren.

---

## 3. Uitgaande paden

Er bestaan vier paden: door de gebruiker geïnitieerde acties, standaard ingeschakelde
crashrapportage (afmelden via Instellingen), of door het platform verplichte
winkelaankoopstromen. Niets anders verlaat het apparaat.

| Pad | Trigger | Inhoud | Bescherming |
|-----|---------|--------|-------------|
| Export van back-upbestand | Gebruikersactie | Volledige verzegelde container | Verzegeld onder een van een wachtwoordzin afgeleide sleutel; geen metadata in leesbare vorm; de gebruiker kiest waar het naartoe gaat |
| LAN-overdracht of eenmalige deling | Gebruikersactie, per sessie | Geselecteerde categorieën en hun geheimen | Geauthenticeerde post-quantumsessie; eenmalige levering; eenmaligheid afgedwongen door de afzender |
| Platformaankoop | Gebruikersactie | Winkeltransactie, zoals bij elke betaalde app | Volledig afgehandeld door de platformwinkel onder zijn eigen voorwaarden |
| Crashrapport | Standaard aan; gebruiker kan zich afmelden | Stack- en omgevingsgegevens, geen kluisgegevens | De provider is de enige derde partij die iets ontvangt |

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
| Optionele sociale inlogproviders (Google, Apple) | Alleen als de gebruiker die inlogmethode kiest voor het profieloppervlak | Het feit van een inlog en het basisprofiel dat de provider deelt |

**`DAT-07`** Sociaal inloggen is optioneel en beïnvloedt alleen het account- en profieloppervlak.
De kluis werkt volledig in gastmodus en geen enkele kluisfunctie is afhankelijk van een ingelogd
account. Een gebruiker die nooit inlogt, stuurt niets naar een identiteitsprovider.

**`DAT-08`** Er is geen andere derde partij betrokken. Er is geen analyticsleverancier, geen
advertentienetwerk, geen databroker en geen subverwerker die kluisinhoud verwerkt.

---

## 5. Bewaring en verwijdering

| Situatie | Wat er gebeurt |
|----------|----------------|
| Normaal gebruik | Gegevens blijven op het apparaat tot de gebruiker ze verwijdert |
| Verwijderen van een item of record | Dat record wordt uit de opslag verwijderd |
| Expliciete reset | De gebruiker wordt om bevestiging gevraagd, waarna de kluis en het bijbehorende wrap-record worden verwijderd |
| De app verwijderen | Of appgegevens ook worden verwijderd, hangt af van het platform; beschouw dit als niet gegarandeerd en reset vóór het verwijderen |
| Crashrapporten | Bewaard door de provider onder zijn eigen beleid; wij ontvangen geen kluisgegevens om te bewaren |
| Server-side gegevens | Bestaan niet |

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
aankooprecord bij een platformwinkel, of een crashrapport dat is verzonden terwijl rapportage was
ingeschakeld — is de snelste route de platformwinkel of het eigen verzoekproces van de
crashrapportageprovider.

---

## 7. Nalevingspositie, ronduit gesteld

- **Er wordt geen certificering geclaimd.** Geen SOC 2-rapport, geen ISO/IEC 27001-certificaat,
  geen FIPS 140-3-validatie. Zie [assurance](assurance.md).
- **Het ontwerp minimaliseert gegevens door architectuur**, niet door beleid: er is geen server om
  verkeerd te configureren, geen database om te compromitteren en geen sleutel om te dagvaarden.
- **De eigen verplichtingen van een klant** — verwerkingsregisters, transfer impact assessments,
  leveranciersregisters — worden meestal vervuld door "geen gegevens verlaten het apparaat behalve
  door expliciete gebruikersactie", maar u dient dit te bevestigen tegen uw eigen regime in plaats
  van te vertrouwen op deze pagina.
- **Wij beschrijven het product niet als conform een specifieke regelgeving.** Een dergelijke
  verklaring hoort in een ondertekende overeenkomst, niet in een openbaar document.

---

## 8. Provenance

Bundelt de per mijlpaal gepubliceerde gegevensstroomfeiten — met name
[M0 §3.4](milestones/m0-foundation.md#36-verpakking) voor het optionele accountoppervlak,
[M1 §3.3](milestones/m1-secret-safe-vault.md#35-releasekwaliteit-werk) voor klembordafhandeling,
[M2](milestones/m2-hardware-root-of-trust.md) voor de PIN, en
[M4](milestones/m4-zero-trust-transfer.md) voor de twee uitgaande paden — plus de local-first
invariant in [00-overview §3](milestones/00-overview.md#3-overkoepelende-invarianten). Er wordt geen
intern gegevensstroomdiagram of leverancierscontract weergegeven.
