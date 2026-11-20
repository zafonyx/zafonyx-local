# M3 — Versleutelde gegevensopslag

| | |
|---|---|
| **Release** | 2.2.8 |
| **Status** | Shipped |
| **Afhankelijk van** | M0, M1 |
| **Ontsluit** | M4 (transactioneel samenvoegdoel), M5 / M6 (opslag per record) |
| **Thema** | Een volledig-documentkluis vervangen door een versleutelde relationele opslag en een geverifieerde migratie |

---

## 1. Doel

De kluis verplaatsen van twee versleutelde documenten naar één versleutelde opslag met schrijfacties per record en een geverifieerde eenmalige migratie. Na de migratie is de opslag de enige bron van waarheid en worden de oude documenten verwijderd.

Het geheimformaat verandert niet: wachtwoorden en authenticatorgeheimen blijven geauthenticeerde ciphertext onder de kluissleutel. Alleen de container verandert.

---

## 2. Probleem

Accounts en authenticatoritems werden elk als één opgeslagen document bewaard.

| Probleem | Gevolg |
|---------|-------------|
| Elke opslag herschreef de hele kluis | Elke gedeeltelijke schrijfactie vormde een risico voor de hele kluis |
| Geen transacties | Een mislukte bewerking kon vermeldingen en koppelingen inconsistent achterlaten |
| Twee onafhankelijke documenten | Koppelingen tussen accounts, vermeldingen en authenticators konden uiteenlopen |
| Geen query per record | Laden en zoeken materialiseerden alles |
| Geen beperkingen | Dubbele titels en verweesde koppelingen werden alleen in applicatiecode afgedwongen |

De opslag heeft ook een eigen sleutel nodig, die uitsluitend voor dit doel wordt afgeleid, zodat de databasesleutel niet de kluissleutel is.

---

## 3. Ontwerp

### 3.1 Database en sleutels

- Eén versleuteld databasebestand per apparaat.
- Een build die niet kan bevestigen dat de versleutelingslaag actief is, weigert de opslag te openen in plaats van
  een onversleutelde kluis te schrijven.
- De databasesleutel is **niet** de kluissleutel. Deze wordt uitsluitend voor dit doel afgeleid van de kluissleutel, zodat één afgeleide sleutel de andere niet blootlegt.
- De afleiding gebeurt binnen de platformsleutellaag waar een beveiligingschip beschikbaar is, zodat de kluissleutel voor dit doel niet in de applicatieruntime terechtkomt. Op Linux, zodra dit wordt uitgebracht, gebeurt dit in het proces.

### 3.2 Gegevensmodel

Eén recordset per recordtype, plus metadata over de schemaversie die ook vastlegt of de
migratie is voltooid.

Belangrijkste eigenschappen:

- Categorieën, vermeldingen en authenticatoritems worden als afzonderlijke records opgeslagen in plaats van als één document, zodat een schrijfactie alleen raakt wat is gewijzigd.
- Een categorie heeft een stabiele identificatie, zodat het herordenen of hernoemen van de boom de vermeldingen eronder niet opnieuw koppelt.
- Vermeldingstitels zijn uniek binnen een categorie, afgedwongen door de opslag in plaats van door applicatiecode.
- Een authenticatorrecord verwijst naar ten hoogste één vermelding, zodat het hernoemen van een categorie of het verplaatsen van een vermelding geen vervolgschrijfactie vereist.
- Het verwijderen van een vermelding ontkoppelt het bijbehorende authenticatorrecord in plaats van het te verwijderen.
- Referentiële integriteit wordt afgedwongen door de opslag: geen verweesde records en geen dubbele titels vanuit enig codepad.

Kolomdefinities, indexdefinities en identificatiecodering worden achtergehouden volgens het openbaarmakingsmodel.

### 3.3 Toegangslaag

- Alle lees- en schrijfacties verlopen via één toegangslaag; geen enkel scherm of importpad raakt de opslagengine rechtstreeks aan.
- De laag biedt bewerkingen voor categorieën, vermeldingen en authenticators en handhaaft de recordinvarianten hierboven.
- Na de migratie is er geen lees- of schrijffallback naar het formaat van vóór 2.2.8.

### 3.4 Migratie

De migratie vanaf het formaat van vóór 2.2.8 is een **geverifieerde, omkeerbare, eenmalige** bewerking. Deze wordt uitgevoerd wanneer de opslag wordt geopend en volgt drie regels:

1. **Import in één transactie.** Een gedeeltelijke import is onmogelijk.
2. **Verifiëren voordat erop wordt vertrouwd.** De geïmporteerde inhoud wordt teruggelezen en vergeleken met de bron. Alleen een volledige overeenkomst geldt als succes.
3. **De bron behouden tot succes.** Als de verificatie mislukt, wordt de import verworpen en blijft het vorige formaat de bron van waarheid, zodat de volgende opening het opnieuw probeert in plaats van gegevens te verliezen.

Het vorige formaat wordt pas verwijderd na een geslaagde verificatie. Een migratie die niet kan worden voltooid, laat de app op het oude formaat en meldt de toestand in plaats van stilzwijgend te degraderen.

De verificatiestappen, identificaties en volgordegaranties zijn implementatiedetails en worden achtergehouden.

### 3.5 Fout en reset

- Als de opslag of de sleutel ervan niet kan worden geopend, legt het vergrendelscherm uit waarom en biedt het een expliciete, bevestigde reset aan in plaats van de app onbruikbaar achter te laten.
- De reset wordt door de gebruiker geïnitieerd. Er is geen stille wissing en deze wordt nooit automatisch uitgevoerd.
- Een beschadigde opslag zorgt er nooit voor dat de app een vervangende sleutel over bestaande gegevens aanmaakt.

---

## 4. Beslissingen en verworpen alternatieven

| Beslissing | Waarom |
|----------|-----|
| Genormaliseerde records, niet één opgeslagen document | Schrijfacties per record, door de opslag afgedwongen beperkingen, transactionele koppelingsupdates |
| Stabiele categorie-identificaties | Hernoemen en herordenen koppelen vermeldingen niet opnieuw |
| Titeluniciteit afgedwongen door de opslag | De productregel wordt onmogelijk te schenden vanuit enig codepad |
| Eén-op-één-koppeling met authenticator | Hernoemen en verplaatsen vereisen geen vervolgschrijfactie |
| Sleutelafleiding per doel | De databasesleutel is niet de kluissleutel |
| Afleiding binnen de sleutellaag waar een chip bestaat | Houdt de kluissleutel buiten de applicatieruntime |
| Geverifieerde import, dan opschonen | Het oude formaat blijft gezaghebbend totdat de nieuwe opslag aantoonbaar correct is |
| Expliciet resetdialoogvenster | Een beschadigde opslag mag de app niet stilzwijgend onbruikbaar maken |

Verworpen: de oude documenten na de migratie als leesfallback behouden (twee bronnen van waarheid), en legacy inline authenticatorvelden migreren (de afzonderlijke opslag bezit deze al).

---

## 5. Componenten

| Verantwoordelijkheid | Rol |
|---------------|------|
| Opslagservice | Openen, sleutelafhandeling, schemaversiebeheer, migratietoestand, resetsignalering |
| Sleutelafleiding | Doelspecifieke afleiding van de kluissleutel |
| Toegangslaag | Bewerkingen voor categorieën, vermeldingen en authenticators met recordinvarianten |
| Resetdialoogvenster | Legt een niet te openen kluis uit en bevestigt een reset |
| Account-UI | Leest en schrijft via de toegangslaag |

---

## 6. Security properties

- [x] Een eerste start op het formaat van vóór 2.2.8 brengt elke categorie, vermelding en elk authenticatorrecord over naar de versleutelde opslag.
- [x] De inhoud van de nieuwe opslag komt overeen met de bron in recordaantal, titels, ciphertext, koppelingen en volgorde.
- [x] Het vorige formaat wordt pas verwijderd na een geslaagde verificatie.
- [x] Een mislukte verificatie laat het vorige formaat gezaghebbend en er gaan geen gegevens verloren.
- [x] Een recordopslag die niet versleuteld is, kan niet worden geopend; de app schrijft nooit een onversleutelde kluis.
- [x] De databasesleutel verschilt van de kluissleutel.
- [x] Dubbele titels binnen een categorie worden geweigerd, ongeacht welk codepad deze probeert.
- [x] Hernoemen of verplaatsen verbreekt een authenticatorkoppeling niet.
- [x] Een onleesbare opslag levert een uitleg en een expliciete reset op, nooit een stille wissing.

---

## 7. Risico's en openstaande punten

| Risico | Mitigatie |
|------|------------|
| Een migratiefout leidt tot verlies van kluisgegevens | Eén transactie, volledige verificatie, terugdraaien, bron behouden bij elke fout |
| Dubbele titels in het oude formaat binnen één categorie | Nieuwste wint; de botsing wordt gemeld in plaats van stilzwijgend opgelost |
| De versleutelingslaag ontbreekt of is vervangen in een build | De opslag weigert te openen in plaats van platte tekst te schrijven |
| Een wijziging van de databasesleutel zou de kluis verweesd maken | De sleutel wordt afgeleid van de kluissleutel en verandert dus alleen wanneer de kluissleutel verandert |
| Linux (gepland) leidt de databasesleutel in het proces af | Geaccepteerd voor het geplande platform; dezelfde uitvoer, kluissleutel kortstondig in het geheugen |
| Toekomstige schema-evolutie | Geversioneerde opslag; upgrades moeten additief en transactioneel zijn |

---

## 8. Provenance

Afgeleid van het uitgebrachte gedrag van de 2.2.8-release en de openbare releasegeschiedenis. Schemadefinities, opslagsleutels en migratiecode worden achtergehouden volgens het openbaarmakingsmodel in de [index](../documentation-set.md).
