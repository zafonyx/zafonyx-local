# Enterprise FAQ

Antwoorden in inkoopvorm voor een commerciële koper. Elk antwoord is kort en verwijst naar het
document dat de details bevat, zodat een vragenlijst kan worden ingevuld zonder verkoopgesprek en
zonder NDA.

| | |
|---|---|
| **Document status** | Public |
| **Van toepassing op** | 2.0 tot en met 2.4.1 (uitgebracht); geplande items gemarkeerd |
| **Gebruik samen met** | [cryptografie](cryptography.md), [dreigingsmodel](threat-model.md), [gegevensbescherming](data-protection.md), [borging](assurance.md) |

---

## 1. Begin hier: wat voor soort product dit is

De meeste leveranciersvragenlijsten gaan uit van een dienst. Deze gaat uit van een lokale
applicatie, waardoor een groot blok standaardvragen niet van toepassing is in plaats van
beantwoord.

| Vraag | Antwoord |
|----------|--------|
| Waar worden klantgegevens gehost? | Op het apparaat van de klant zelf. Geen enkele dienst slaat kluisgegevens op — `DAT-01` |
| Welke regio's verwerken klantgegevens? | Geen enkele regio verwerkt kluisgegevens; ze verlaten het apparaat niet. De single-machine-build legt een bestelling en een aankooprecht vast bij de betalingsdienst van de leverancier |
| Wie zijn de subverwerkers? | Geen voor kluisinhoud. Platformstores verwerken aankopen, of voor de single-machine-build de betalingsdienst van de leverancier; een optionele crashreporter ontvangt alleen crashgegevens — `DAT-08`, `DAT-11` |
| Wat is de bewaartermijn van gegevens? | Wat de klant lokaal bewaart. Er bestaat geen server-side kopie van kluisgegevens — `DAT-09` |
| Kunnen jullie onze kluis inzien? | Nee. De kluissleutel verlaat het apparaat nooit — `CRY-01` |
| Kunnen jullie gegevens verstrekken op grond van een juridisch verzoek? | Wij bezitten geen kluisgegevens om te verstrekken. Dit is een structureel feit, geen beleidsbelofte — `DAT-01` |
| Wat is de RTO/RPO voor een dienststoring? | Niet van toepassing: er is geen dienst wier uitval de kluis beïnvloedt. Beschikbaarheid wordt begrensd door het apparaat |

**Als een rij in een vragenlijst niet met "niet van toepassing" kan worden beantwoord, zeg dat dan
schriftelijk in plaats van te gokken.** Een fout antwoord op een leveranciersformulier is erger dan
een leemte.

---

## 2. Implementatie en platforms

| Vraag | Antwoord |
|----------|--------|
| Welke platforms? | Windows, macOS, iOS/iPadOS en Android, vanuit één gedeelde interface. Linux is gepland; er is geen webkluis en die is op de korte termijn niet gepland |
| Is er een agent, een browserextensie of een achtergronddienst? | Geen servercomponent die u exploiteert en geen vereiste browserextensie. Op macOS en Windows bevat de app een SSH-agent die via de kluis ondertekent na goedkeuring per verzoek. Password Autofill gebruikt de OS-provider op Apple en Android; op Windows worden itemvelden voorbereid voor een browserextensie die nog niet is uitgebracht, en in-app auto-type is vandaag beschikbaar |
| Hoe wordt het in een onderneming geïmplementeerd? | Installatie per apparaat via de normale app-distributie van het platform. Er is geen MDM-specifieke build; standaard platformbeheer is van toepassing |
| Is er een account nodig? | Nee. Er is geen accountsysteem; de kluis opent rechtstreeks, en Profiel bevat lokale gebruiksgegevens plus Aankopen herstellen — `DAT-07` |
| Werkt het offline? | Volledig, inclusief de betaalde ontgrendeling zodra het recht is geverifieerd — door de platformstore, of voor de single-machine-build door een eerdere controle tegen het entitlement-endpoint van de leverancier |
| Is er een beheerconsole? | Nee, en die is ook niet gepland. Er is geen centrale plek waar kluisgegevens of gebruikerslijsten bestaan |
| Hoe worden updates geleverd? | Via de platformstores, die ze ondertekenen — `ASR-05`. De single-machine-build leest daarnaast een updatedefinitie van het update-endpoint van de leverancier |
| Kunnen we een versie vastzetten? | Afhankelijk van de app-beheermogelijkheden van uw platform; een vervangen versielijn krijgt alleen kritieke fixes |

---

## 3. Cryptografie

| Vraag | Antwoord |
|----------|--------|
| Wat beschermt geheimen in rust? | AES-256-GCM, per geheim, telkens een nieuwe nonce — inclusief SSH-privésleutels, geheimen van API-sleutels en privésleutels van sleutelparen — `CRY-04` |
| Waar leeft de kluissleutel? | Nooit onverpakt in rust; verpakt door een niet-exporteerbare sleutel in de beveiligingschip van het apparaat of de OS-keystore — `CRY-01`, `CRY-13` |
| Wordt de sleutel zonder gebruikersactie vrijgegeven? | Nee, op chip-ondersteunde niveaus. Aanwezigheid is één keer per app-start vereist — `CRY-13` |
| Is het post-quantum? | De overdrachtshandshake gebruikt ML-KEM-768, efemeer per sessie — `CRY-06`. Het symmetrische kluiscijfer wordt niet beïnvloed door dat type aanval |
| Welke KDF beschermt een back-upbestand? | Argon2id, memory-hard, parameters meegegeven in de container en vóór gebruik op grenzen gecontroleerd — `CRY-05` |
| Is het FIPS-gevalideerd? | Nee. Genoemde standaarden worden gevolgd; er wordt geen validatie geclaimd — [borging §3](assurance.md#3-wat-er-niet-geverifieerd-is) |
| Kunnen jullie onze kluis opnieuw versleutelen? | Nee. De kluissleutel is naar ontwerp langlevend en er bestaat geen escrow — `CRY-02` |
| Wat gebeurt er als we een apparaat in een meer laten vallen? | De gegevens zijn weg. Er is naar ontwerp geen herstelpad |

---

## 4. Toegangsbeheer en authenticatie

| Vraag | Antwoord |
|----------|--------|
| Hoe authenticeren gebruikers zich bij de kluis? | OS-biometrie, apparaatreferentie of een applicatie-PIN, afhankelijk van het niveau dat het apparaat ondersteunt |
| Is SSO of SAML beschikbaar? | Nee. Wij exploiteren geen identiteitsdienst en er is geen centrale identiteit om te bevestigen |
| Is MFA beschikbaar? | De kluis heeft geen op wachtwoorden gebaseerde externe login om te beschermen. De aanwezigheidspoort is de controle; op tijd gebaseerde codes bestaan voor de eigen accounts van de gebruiker, niet voor ons product |
| Hoe wordt privilegescheiding geregeld? | De app draait als de gebruiker; de scheiding ligt tussen de gebruiker en de grens van de beveiligingschip, niet tussen app-rollen — [dreigingsmodel §2](threat-model.md#2-vertrouwensgrenzen) |
| Hoe worden SSH-sleutels gebruikt? | Opgeslagen als SSH-sleutelitems in de kluis. Op macOS en Windows ondertekent de optionele SSH-agent ermee na goedkeuring per verzoek en wist hij de sleutel uit het werkgeheugen; hosts op een item beperken welke servers die sleutel ontvangen. iOS en Android slaan SSH-sleutelitems op maar draaien de agent niet |
| Wat gebeurt er na herhaalde mislukte PIN-pogingen? | Een begrensd aantal mislukkingen activeert een afkoelperiode, en een chip-ondersteund niveau raakt ook de hardwarematige herhaalpogingslimiet. Exacte drempels worden niet vrijgegeven — zie het [openbaarmakingsmodel](documentation-set.md#openbaarmakingsmodel) |

---

## 5. Gegevensbescherming en privacy

| Vraag | Antwoord |
|----------|--------|
| Welke persoonsgegevens verzamelen jullie? | Geen via het product. Geen telemetrie, geen analytics, geen advertentie-identificatoren — `DAT-03` |
| Is er telemetrie die we moeten uitschakelen? | Er is geen productanalytics. Crashrapportage staat standaard aan en kan worden uitgeschakeld in Instellingen; het sluit kluisgegevens uit — `DAT-04` |
| Hoe worden gegevens versleuteld tijdens transport? | Overdrachtspayloads worden verzegeld onder een geauthenticeerde post-quantum sessie — `CRY-07` |
| Hoe worden gegevens versleuteld in rust? | Geauthenticeerde versleuteling per geheim, plus een versleutelde relationele opslag — `CRY-04`, `CRY-11` |
| Ondersteunen jullie vereisten voor gegevensresidentie? | Er zijn geen kluisgegevens op een server om in een regio te plaatsen. Bestel- en aankooprechtrecords van de single-machine-build staan bij de betalingsdienst |
| Hoe verwijderen we onze gegevens? | Lokaal: verwijder records, voer de expliciete reset uit of verwijder app-gegevens. Een de-installatie kan op sommige platforms app-gegevens achterlaten, dus reset eerst — `DAT-09` |
| Zijn jullie GDPR-compliant? | Wij doen in het openbaar geen compliance-claims. De architectuur minimaliseert persoonsgegevens tot bijna nul; beoordeel dat tegen uw eigen regime — [gegevensbescherming §7](data-protection.md#7-nalevingspositie-ronduit-gesteld) |

---

## 6. Kwetsbaarheidsbeheer en borging

| Vraag | Antwoord |
|----------|--------|
| Hebben jullie een openbaarmakingsbeleid? | Ja — [SECURITY.md](SECURITY.md), in lijn met ISO/IEC 29147 en ISO/IEC 30111 |
| Hoe snel bevestigen jullie een melding? | Doel 5 werkdagen; beoordeling 10; fix voor hoge ernst 30. Doelen, geen toezeggingen — [borging §5](assurance.md#5-afhandeling-van-kwetsbaarheden) |
| Worden jullie geaudit? | Nog niet. Geen SOC 2, geen ISO/IEC 27001, geen penetratietestrapport — `ASR-04` |
| Hebben jullie een bug bounty? | Nee, en die wordt ook niet geïmpliceerd |
| Kunnen we jullie SBOM zien? | Nog niet gepubliceerd; beschikbaar op verzoek, publicatie gepland — [borging §3](assurance.md#3-wat-er-niet-geverifieerd-is) |
| Hanteren jullie een secure development lifecycle? | Ontwikkeling volgt de terminologie van NIST SP 800-218; er wordt geen certificering geclaimd en er is geen uitzonderingsproces gepubliceerd |
| Wat gebeurt er als een bevinding een gepubliceerde claim tegenspreekt? | De documentatie wordt samen met de code gecorrigeerd — `ASR-08` |

---

## 7. Wat wij wel en niet openbaar beantwoorden

**Wordt openbaar beantwoord, in deze documenten**: primitieven en parameters op klasseniveau,
sleutelbewaringsniveaus, dreigingsdekking, uitgaande paden, derde partijen, restrisico,
releasestatus.

**Wordt beantwoord onder een schriftelijke overeenkomst** — zie
[borging §6](assurance.md#6-bewijs-onder-nda): bewaringsdetails per platform, testbewijs,
schema's en wire-formats voor een integrator, architectuurwalkthrough, actuele lijst van bekende
problemen.

**Wordt helemaal niet beantwoord**: alles wat een lezer in staat zou stellen een specifieke build
te targeten, en elke compliance-verklaring waartegen wij niet zijn beoordeeld.

---

## 8. Commercieel en levenscyclus

| Vraag | Antwoord |
|----------|--------|
| Licentiemodel | Gratis plan met limieten voor items en overdrachten; een eenmalige aankoop via de platformstores, of rechtstreeks voor de single-machine-build, heft de limieten voor aantallen en overdrachten op en wordt hersteld bij herinstallatie. Geen abonnement |
| Wordt de licentie server-side afgedwongen? | Nee. Het recht wordt geverifieerd met de platformstore, of voor de single-machine-build tegen het entitlement-endpoint van de leverancier; de kluis zelf is nooit afhankelijk van het slagen van die controle |
| Wat is het supportkanaal? | De publieke issuetracker van deze repository voor documentatievragen; het privékanaal in [SECURITY.md](SECURITY.md) voor kwetsbaarheden |
| Wat is de roadmap? | 2.3.4 Password Autofill, 2.3.8 kluisitemtypen en SSH-agent, en 2.4.0 passkeys (allemaal uitgebracht); 2.5.0 bankkaarten in Wallet en back-uprecords voor cryptovaluta (gepland) — zie [mijlpalen](milestones/00-overview.md) |
| Wat gebeurt er als de leverancier verdwijnt? | De kluis is lokaal en het formaat is op ontwerpniveau gedocumenteerd; back-upcontainers zijn zelfstandig. Leesbaarheid op lange termijn hangt af van het stabiel blijven van het ciphertext-formaat, en voor een betaalde ontgrendeling van de beschikbaarheid van de store of van een al geverifieerd recht — `CRY-02` |

---

## 9. Provenance

De antwoorden bundelen [cryptografie](cryptography.md), [dreigingsmodel](threat-model.md),
[gegevensbescherming](data-protection.md), [borging](assurance.md) en de mijlpaaldocumenten.
Er is geen verkoopmateriaal, contract of interne vragenlijstantwoord overgenomen.
