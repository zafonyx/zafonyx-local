# M1 — Geheimenveilige kluis

| | |
|---|---|
| **Releases** | 2.2.0 – 2.2.7 |
| **Status** | Shipped |
| **Afhankelijk van** | M0 |
| **Ontsluit** | M2, M3 |
| **Thema** | Stop met het behandelen van plaintext-geheimen als onveranderlijke tekst; voeg de ingebouwde authenticator toe |

---

## 1. Doel

Maak de eigen omgang van de app met geheimen verdedigbaar voordat hardwarematige sleutelbewaring wordt toegevoegd:

- Een ontsleuteld wachtwoord of PIN leeft in een uitwisbare bytebuffer, niet in een onveranderlijke tekstwaarde.
- Gekopieerde geheimen blijven niet oneindig op het klembord staan.
- Authenticator-seeds krijgen dezelfde bescherming als wachtwoorden en kunnen aan een accountitem worden gekoppeld.
- Het product krijgt een naam die veilig uit te leveren is.

M1 verandert niet waar de kluissleutel leeft; dat is M2.

---

## 2. Probleem

M0 hield ontsleutelde wachtwoorden in onveranderlijke tekstwaarden. Onveranderlijke tekst kan niet op nul worden gezet, dus een wachtwoord kon in het geheugen overleven tot garbage collection — en daarna in een crashdump. Drie concrete hiaten:

1. Geheime invoer liep via gewone tekstbewerkingswidgets.
2. Gekopieerde geheimen bleven oneindig op het klembord staan.
3. De kluis had wachtwoorden maar geen ondersteuning voor verificatiecodes, dus gebruikers hielden een tweede authenticator-app aan.

---

## 3. Ontwerp

### 3.1 Ingebouwde authenticator

**Recordmodel** (productniveau):

Een authenticator-record bevat een unieke identificatie, een label en uitgever voor weergave, het geheim als
ciphertext onder dezelfde bescherming als een wachtwoord, het algoritme, het aantal cijfers en de periode zodat
geïmporteerde codes blijven overeenkomen met hun bron, een optionele verwijzing naar een gekoppeld accountitem, en een
tijdstip van laatste wijziging.

- Nieuwe geheimen gebruiken standaard de standaardparameters voor eenmalige codes.
- Geïmporteerde accounts behouden hun eigen algoritme, aantal cijfers en periode zodat gegenereerde codes overeenkomen met de
  app waar ze vandaan komen.
- Authenticator-records leven in hun eigen opslag; een accountitem bewaart alleen een niet-geheime verwijzing.
- De koppeling is bidirectioneel: koppelen, ontkoppelen, hernoemen en verplaatsen houden beide kanten consistent. Verouderde verwijzingen worden bij het laden opgeruimd.

**Importoppervlak:**

- Genereer een nieuw geheim, plak een bestaand geheim, of plak een standaard provisioning-URI.
- Scan een koppel-QR op mobiel; camera of afbeeldingskeuze op desktop.
- Bulkimport uit het exportformaat van een bekende authenticator, met een beoordelingslijst voordat er iets wordt vastgelegd.
- Onderdrukking van duplicaten op basis van geheim of uitgever + label.
- Op teller gebaseerde accounts uit een export worden overgeslagen met een melding; een half geparseerd geheim wordt nooit opgeslagen.

**Navigatie:**

De authenticator is een eigen bestemming op desktop. Op mobiel is deze bereikbaar vanaf de pagina's
Effecten en generator in plaats van een eigen plek in de onderbalk te krijgen.

**Integratie:**

- Een accountitem kan een authenticator-record koppelen, aanmaken of ontkoppelen.
- Een gekoppeld item kan de huidige code kopiëren zonder het authenticatorscherm te openen.
- Snel zoeken biedt een tweede kopieeractie alleen wanneer een item is gekoppeld.
- Alle kopieën lopen via de klemborddienst.

### 3.2 Alleen-bytes verwerking van geheimen

- Een ontsleuteld geheim wordt vastgehouden in een uitwisbare bytebuffer en op nul gezet wanneer het niet meer wordt weergegeven.
- Elke buffer heeft precies één eigenaar. Hulpfuncties lenen; alleen de eigenaar wist.
- Geen enkel ontsleuteld geheim wordt op enig moment in de kluisflow omgezet naar een onveranderlijk stringtype.
- Logging legt alleen levenscyclus en fouten vast, nooit inhoud.

**PIN-invoer:**

- PIN-invoer gebruikt een speciaal cijfertoetsenblok in plaats van een algemeen tekstveld, zodat de cijfers nooit
  in een gewone tekstwaarde worden vastgehouden terwijl de gebruiker typt.
- Cijfers worden vastgehouden in een uitwisbare buffer voor de duur van de invoer.
- PIN-verificatie werkt rechtstreeks op bytes in plaats van op een tekstwaarde.

**Vrije wachtwoordinvoer:**

- Een speciaal beveiligd wachtwoordveld geeft de waarde niet door aan een gewoon tekstveld terwijl de gebruiker aan het bewerken is.
- Verbergen / tonen-schakelaar, plakondersteuning en optioneel klembord wissen na plakken.
- Bij opslaan gaat de buffer rechtstreeks het versleutelingspad in en wordt direct daarna gewist. Geen tekstretour.
- Inlogschermen voor de cloud kunnen nog steeds gewone tekstinvoer gebruiken; die vallen buiten de kluis.

**Verworpen:** off-heap- of vergrendelde-geheugen-isolatie voor geheime invoer. De beschikbare optie dekte alleen mobiel, terwijl het product desktop-zwaar is. Geaccepteerd restrisico: de buffer is uitwisbaar maar niet off-heap.

### 3.3 Klembordhygiëne

- Eén klemborddienst is het enige kopieerpad voor geheimen.
- Optionele instelling: overschrijf het klembord met willekeurige tekst en wis het daarna na een korte vertraging.
- De klembordgeschiedenis van het platform wordt gewist waar het besturingssysteem dit toestaat.
- Dezelfde dienst bedient accounts, snel zoeken en authenticatorcodes.

### 3.4 Verharding van scherm en diagnostiek

- Schermafbeeldingen en schermopname worden geblokkeerd waar het besturingssysteem dit toestaat, inclusief de
  voorbeeldweergave van recente apps op mobiel.
- Release-builds weigeren te starten wanneer een debugger is gekoppeld; de controle loopt voordat de kluis of een opgeslagen sleutel wordt geopend.
- Crashrapportage is optioneel en sluit kluisinhoud, wachtwoorden, klembord en PIN's uit.
- Geen enkel geheim wordt naar een log, een crashrapport of een diagnostisch bestand geschreven.

### 3.5 Releasekwaliteit-werk

- Automatisch starten bij aanmelding bij het besturingssysteem.
- Een ondersteuningskanaal in de app.
- **2.2.6 — productnaamswijziging.** De naam voor de gebruiker is gewijzigd. De pakketidentiteit bleef behouden zodat
  updates kluisgegevens en aankopen behouden.
- **2.3.3 — klembordbesturing.** Voorbereide levering beschermt automatisch kopiëren op Windows zonder het
  klembord te schrijven; de klembordlevensduur is per kopieersoort begrensd, en een klembord-uit-schakelaar
  stopt met kopiëren; snel zoeken leert welke itemtypen en identificaties moeten worden verborgen.

---

## 4. Beslissingen en verworpen alternatieven

| Beslissing | Waarom |
|----------|-----|
| Aparte authenticator-records, geen velden op een accountitem | Een geheim kan bestaan zonder een item; een item heeft alleen een niet-geheime verwijzing nodig |
| Geïmporteerde parameters per record gerespecteerd | Anders wijken geïmporteerde codes stilzwijgend af van de bron-app |
| Geen nieuw mobiel onderbalktabblad | De balk is al vol; links vanaf Effecten en de generator zijn voldoende |
| Alleen-bytes geheimen, geen off-heap-isolatie | Off-heap-ondersteuning dekte desktop niet; restrisico gedocumenteerd |
| Alleen-import authenticatormigratie | Exporteren terug naar andere apps viel buiten scope |
| Klembord overschrijven en dan wissen | Een gewone wisactie kan de waarde vindbaar laten voor klembordbeheerders |
| Naamswijziging zonder pakketidentiteit te wijzigen | Behoud van in-place updates, aankopen en kluiscontinuïteit |

---

## 5. Componenten

| Verantwoordelijkheid | Rol |
|---------------|-----|
| Authenticator-records | Recordmodel, koppelingsonderhoud, samenvoegen, herversleuteling bij import |
| Codegeneratie en -parsing | Standaardalgoritmen voor eenmalige codes en provisioning-URI's |
| QR-vastlegging | Camera op mobiel, camera of afbeeldingskeuze op desktop |
| Authenticator-UI | Lijst, detail, editor, importbeoordeling |
| Beveiligde buffers | Uitwisbare byte- en cijferbuffers, elk met één eigenaar |
| Beschermde invoer | PIN-toetsenblok en beveiligd wachtwoordveld |
| Vergrendelingsdienst | PIN-verificatie op bytes |
| Klemborddienst | Het enige kopieerpad voor geheimen, met automatisch wissen |
| Navigatie | Bestemmingen en indices |

---

## 6. Security properties

- [x] Een gebruiker kan een geheim genereren, een geheim of provisioning-URI plakken, een QR scannen en bulksgewijs importeren uit een bekende authenticator.
- [x] Geïmporteerde accounts produceren dezelfde codes als hun bron-app voor niet-standaard algoritme, aantal cijfers en periode.
- [x] Een bulkimport toont een beoordelingslijst; duplicaten en op teller gebaseerde accounts worden overgeslagen met een melding, en een half geparseerd geheim wordt nooit opgeslagen.
- [x] Authenticator-geheimen zijn ciphertext in rust; een gegenereerde code bestaat alleen in het geheugen of op het klembord.
- [x] Desktop bereikt de authenticator vanaf de zijbalk; mobiel bereikt deze vanaf Effecten of de generator.
- [x] Een accountitem kan een authenticator-record koppelen en ontkoppelen, en een gekoppeld item toont de huidige code.
- [x] Import, samenvoegen en overdracht behouden authenticator-geheimen en herversleutelen ze onder de bestemmingssleutel.
- [x] Een ontsleuteld geheim wordt binnen de kluisflow nooit als onveranderlijke string vastgehouden.
- [x] Automatisch wissen van het klembord kan worden ingeschakeld, en de klembordgeschiedenis van het platform wordt gewist waar het besturingssysteem dit toestaat.
- [x] De hernoemde build werkt in-place bij en behoudt bestaande kluisgegevens.

---

## 7. Risico's en resterende hiaten

| Risico | Status |
|------|--------|
| Een invoermethode-waarde bestaat kortstondig als tekst terwijl het veld focus heeft | Geaccepteerd; buiten de controle van de app |
| Plakken of wachtwoordgeneratie creëert kortstondige tekstkopieën | Geaccepteerd en gedocumenteerd |
| Toetsenbord, toegankelijkheid en klembordbeheerders van het besturingssysteem vallen buiten de app | Geaccepteerd |
| Beveiligde buffers zijn uitwisbaar maar niet off-heap | Geaccepteerd |
| Authenticator-records leefden nog in één opgeslagen document | Opgelost door M3 |
| De kluissleutel was nog leesbaar voor een proces van dezelfde gebruiker | Opgelost door M2 |

---

## 8. Provenance

Afgeleid van het uitgeleverde gedrag van de releases 2.2.0–2.2.7 en de openbare releasegeschiedenis, inclusief het beveiligingswerk aan geheime invoer en klembordverwerking. Implementatie-identificatoren worden achtergehouden onder het openbaarmakingsmodel in de [index](../documentation-set.md).
