# Assurance

Wat er geverifieerd is over Zafonyx Local, hoe het geverifieerd wordt, en wat helemaal niet geverifieerd is. Dit document bestaat zodat een reviewer een geteste garantie kan onderscheiden van een ontworpen intentie — en zodat de hiaten vastgelegd zijn in plaats van ontdekt te worden in een vragenlijst.

| | |
|---|---|
| **Document status** | Public |
| **Van toepassing op** | 2.0 tot en met 2.4.1 (uitgebracht); geplande items gemarkeerd |
| **Claim-identificatoren** | `ASR-nn` |
| **Lees dit samen met** | [openstaande vragen](open-questions.md) voor de grenzen van elke claim |

---

## 1. Wat er geverifieerd is

Elke uitgebrachte beveiligingseigenschap wordt gecontroleerd door een test die faalt als de eigenschap breekt. De eigenschappen zelf staan per mijlpaal vermeld; deze tabel geeft aan hoe ze gecontroleerd worden.

| Eigenschap | Controle | Mijlpaal |
|----------|-------|-----------|
| Geheimen zijn ciphertext in rust en worden alleen ontsleuteld bij onthulling | Round-trip en inspectie in rust | M0, M1 |
| Een gekopieerde app-data-map levert de kluissleutel niet op op een platform met hardware-ondersteuning | Kopieer-en-open-poging op echte apparaten | M2 |
| Het vrijgeven van de sleutel vereist aanwezigheid; annuleren laat de kluis vergrendeld | Negatieve test per tier | M2 |
| Het corrigeren van een mislukte wrapping hercodeert nooit en laat een kluis nooit gestrand achter | Foutinjectie tijdens de wrap-upgrade | M2 |
| Migratie draagt elk record over en verwijdert het oude formaat pas na verificatie | Volledige inhoudsvergelijking, dan rollback bij geïnjecteerde fout | M3 |
| Dubbele titels en verweesde links worden door de store geweigerd | Poging vanuit elk schrijfpad | M3 |
| Een container opent alleen met de juiste passphrase en weigert elke manipulatie | Round-trip, single-bit corruptie van body en header | M4 |
| Een overdracht vereist zowel het pairing-token als de sessie-PIN | Paarsgewijze negatieve tests: juist token/verkeerde PIN, verkeerd token/juiste PIN | M4 |
| Een verkeerd token en een verkeerde PIN falen identiek | Vergelijking van waarneembaar gedrag | M4 |
| Een oude protocolversie wordt geweigerd vóór het verbinden | Poging tot versiedowngrade | M4 |
| Een ontvanger kan niet in de kluis van de afzender schrijven | Schrijfpoging tijdens een deelsessie | M4 |
| Geïmporteerde eenmalige codes komen overeen met hun bron-app | Kruiscontrole tegen referentiegeneratoren | M1 |
| Een privésleutel van een passkey is ciphertext in rust en komt alleen vrij om te ondertekenen na aanwezigheid van de gebruiker | Inspectie in rust en een negatieve test waarbij de aanwezigheidsprompt wordt geannuleerd | M7 |
| Een assertion vereist een gebaar van gebruikersaanwezigheid; er is geen pad voor stilzwijgend ondertekenen | Assertiepoging zonder gebaar en met de kluis vergrendeld | M7 |
| Passkeys doorlopen back-up en overdracht met herversleuteling; een oudere peer ontvangt alleen wachtwoorden en codes | Round-trip- en peercontroles over versies heen | M7 |
| Kluisitemtypen houden hun velden en geheimen gescheiden; alleen login-items worden aangeboden door Autofill en snel zoeken | Round-trip- en negatieve zichtbaarheidscontroles per type | 2.3.8 |
| SSH-privésleutels zijn ciphertext in rust en komen alleen vrij om te ondertekenen na goedkeuring per verzoek; een geweigerd, geannuleerd of vergrendeld verzoek ondertekent niets | Inspectie in rust, negatieve goedkeurings- en vergrendelingstests, en host-scope-tests | 2.3.8 |
| Password Autofill biedt alleen overeenkomende login-items aan, vereist een ontgrendelde kluis en wist de Apple Autofill-kopie bij vergrendeling | Matchfixtures, negatieve vergrendelingspoorttests en inspectie van de kopie in rust | 2.3.4 |

**`ASR-01`** Een beveiligingseigenschap wordt pas als uitgebracht beschouwd wanneer een test erop kan falen. Eigenschappen zonder uitvoerbare controle worden beschreven als ontworpen, niet als gegarandeerd.

**`ASR-02`** Sleutelbewaring wordt op echte hardware gecontroleerd voor elke ondersteunde tier, inclusief een apparaat zonder beveiligingschip, zodat het gedegradeerde pad wordt doorlopen in plaats van aangenomen.

---

## 2. Hoe de controle wordt uitgevoerd

Op het niveau dat een reviewer nodig heeft, zonder een testplan te publiceren dat neerkomt op een kaart van de implementatie:

- **Round-trip en inspectie in rust** voor elk versleuteld recordtype.
- **Negatieve tests** voor elke poort: verkeerde referentie, geannuleerde prompt, gemanipuleerde invoer, gedowngradeerde peer, opnieuw afgespeeld bericht, geweigerd SSH-ondertekenverzoek en vergrendeld Autofill-verzoek.
- **Foutinjectie** op de twee punten waar een fout gegevens kan verliezen: de wrap-upgrade en de store-migratie.
- **Apparaatmatrix-testing** voor bewarings-tiers, op hardware en op emulators, inclusief het pad zonder chip.
- **Gedragsvergelijking** waar de garantie over ononderscheidbaarheid gaat — een verkeerd token moet er voor de peer precies zo uitzien als een verkeerde PIN.
- **Platform- en browsercontroles** voor het aanmaken en gebruiken van passkeys via de ondersteunde providers van het besturingssysteem, in plaats van alleen een mock relying party.

**`ASR-03`** Tests dekken het faalpad, niet alleen het succespad. Een garantie die alleen geldt wanneer er niets misgaat, is geen garantie.

---

## 3. Wat er niet geverifieerd is

Ronduit vermeld, omdat een reviewer deze dingen toch wel ontdekt en een verrassing meer vertrouwen kost dan een hiaat.

| Niet gedaan | Wat het voor u betekent |
|----------|----------------------|
| **Geen security-audit door derden** | Geen enkel onafhankelijk bureau heeft dit ontwerp of deze implementatie beoordeeld. Alle assurance hier is first-party |
| **Geen penetratietestrapport** | Er bestaat er geen om te delen, publiek of onder NDA |
| **Geen certificering** | Geen SOC 2, ISO/IEC 27001, FIPS 140-3 of Common Criteria. Elk certificaat dat u hebt gezien voor een gelijknamig product is niet dit product |
| **Geen formele verificatie** | Het ontwerp is beoordeeld en getest, niet bewezen |
| **Geen bug bounty** | Meldingen zijn gewenst en worden gecrediteerd; er worden geen uitbetaald |
| **Geen gepubliceerde SBOM** | Nog niet geproduceerd; beschikbaar op verzoek en gepland voor publicatie bij een toekomstige release |
| **Geen claim van reproduceerbare builds** | Store-builds worden gedistribueerd via de platformstores; we claimen geen verifieerbare build |
| **Geen claim van runtime-sandbox** | Een live geïnjecteerd proces valt buiten scope; zie het [dreigingsmodel](threat-model.md#5-restrisico) |

**`ASR-04`** Het ontbreken van een audit wordt bekendgemaakt, niet weggeredeneerd. Waar een garantie alleen op first-party testing berust, zegt dit document dat.

---

## 4. Distributie en updates

**`ASR-05`** Store-builds worden gedistribueerd via de platformstores, die updates ondertekenen en leveren. Er is geen side-load-updatekanaal voor een store-build. De single-machine-build wordt rechtstreeks gedistribueerd en leest daarnaast een updatedefinitie van `app.passwordsafevault.com`; die definitie beschrijft het updatescherm en bevat geen kluisgegevens — de servernaam ervan staat in [data-monitor §8](data-monitor.md#8-de-verwachte-servernamen-allowlist).

**`ASR-06`** Een update behoudt de kluis: de pakketidentiteit is stabiel over releases, en een wijziging in bewaring herschrijft het wrap-record in plaats van de kluisinhoud, zodat een upgrade noch items opnieuw versleutelt noch een aankoop ongeldig maakt.

**`ASR-07`** Ondersteunde versies en hun fixbeleid staan in [SECURITY.md](SECURITY.md). Een vervangen lijn ontvangt alleen kritieke fixes, naar ons goeddunken; end-of-life-lijnen ontvangen er geen.

---

## 5. Afhandeling van kwetsbaarheden

Samengevat uit [SECURITY.md](SECURITY.md), dat gezaghebbend is:

- Privémeldingen via GitHub Private Vulnerability Reporting op deze repository.
- Doelen: bevestiging binnen 5 werkdagen, beoordeling binnen 10, fix voor hoge ernst binnen 30, gecoördineerde openbaarmaking normaal gesproken 90 dagen na de melding. Doelen, geen contractuele verplichtingen.
- Advisories gepubliceerd als GitHub Security Advisories, met een CVE aangevraagd waar gerechtvaardigd.
- Safe harbour voor onderzoek te goeder trouw binnen scope.

**`ASR-08`** Een gemelde kwetsbaarheid die een gepubliceerde claim tegenspreekt, wordt behandeld als een defect in de documentatie zowel als in de code, en beide worden gecorrigeerd.

---

## 6. Bewijs onder NDA

Waar een samenwerking werkelijk meer nodig heeft dan deze repository bevat — detail per platform, schema's, wire-layouts, testbewijs — wordt dat gedeeld onder een schriftelijke overeenkomst en nooit in een publieke repository. Wat dat dekt en wat niet:

**Beschikbaar onder een schriftelijke overeenkomst**

- Implementatiedetail van bewaring per platform en de tier die elke apparaatklasse ontvangt.
- Testbewijs voor de eigenschappen in §1, en de gebruikte apparaatmatrix.
- Documentatie van schema's en wire-formaat, voor een integrator die moet interopereren.
- Architectuurwandeling met de maintainers.
- Huidige lijst van bekende problemen en status van herstel.

**Niet beschikbaar onder welke overeenkomst dan ook**

- De kluissleutel, de gegevens van een klant, of enige waarde per apparaat.
- Auditopinies die niet bestaan. Een NDA creëert geen bewijs.
- Een verklaring van naleving waartegen we niet zijn beoordeeld.

**`ASR-09`** Niets wordt achtergehouden om de reputatie van het product te beschermen. Het wordt achtergehouden om te voorkomen dat een aanvalskaart wordt gepubliceerd. Alles wat materieel is voor een vertrouwensbeslissing staat al in deze repository.

---

## 7. Traceerbaarheid

Claims dragen identificatoren zodat een reviewer ze kan citeren, en zodat deze repository zichzelf kan controleren:

| Prefix | Document |
|--------|----------|
| `CRY-nn` | [cryptografie](cryptography.md) |
| `THR-nn` | [dreigingsmodel](threat-model.md) |
| `DAT-nn` | [gegevensbescherming](data-protection.md) |
| `ASR-nn` | dit document |

**`ASR-10`** Elke identificator wordt precies één keer gedefinieerd en elke verwijzing naar een ervan resolvet. De controle is geautomatiseerd en draait in CI bij elke push en pull request: het faalt op een dangling of gedupliceerde identificator, een gebroken link of anker, een inconsistente releasetabel, een document dat het openbaarmakingsmodel verlaat, een gekrompen documentenset waardoor de controle anders vacuüm zou slagen, of een commit die een geautomatiseerde tool als co-auteur crediteert.

---

## 8. Provenance

Opgebouwd uit de eigenschappenlijsten en risicosecties van
[M0](milestones/m0-foundation.md#7-security-properties) tot en met
[M4](milestones/m4-zero-trust-transfer.md#6-security-properties), de passkey-eigenschappen in
[M7 §6](milestones/m7-passkeys.md#6-security-properties), de uitgebrachte 2.3.4–2.3.8-controles voor
Password Autofill, kluisitemtypen en de SSH-agent, de compatibiliteitsregels in
[openstaande vragen §3](open-questions.md#3-compatibiliteits--en-upgraderegels), en
[SECURITY.md](SECURITY.md). Geen intern testplan, defecttracker of samenwerkingsrecord is
gereproduceerd.
