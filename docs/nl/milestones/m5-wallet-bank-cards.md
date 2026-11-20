# M5 — Wallet: bankkaarten

| | |
|---|---|
| **Release** | 2.4.0 |
| **Status** | Planned — ontwerp voltooid, implementatie niet gestart |
| **Afhankelijk van** | M3 (opslag per record), M4 (patroon voor back-upsleutels) |
| **Ontsluit** | M6 (crypto-records op dezelfde pagina) |
| **Thema** | De kluis opsplitsen per recordtype in plaats van "soorten" aan accounts toe te voegen |

---

## 1. Doel

Geef bankkaarten hun eigen sectie, recordtype, opslag en back-upsleutel, terwijl de accountopslag uitsluitend voor accounts blijft. Vervang de afzonderlijke bestemmingen voor de wachtwoordgenerator en beveiliging door één pagina **Securities**.

Een kaart is geen account. Een kaart heeft een nummer, houder, vervaldatum, beveiligingscode en PIN; als je die op een accountrij zet, behandelen het laden van accounts, zoeken, de beveiligingsscore en samenvoegen niet-wachtwoorden als wachtwoorden.

---

## 2. Probleem

De kluis is één categoriemap van login-items. Kaarten toevoegen zou een veld "soort" en kaartkolommen aan elk accountitem opdringen. Er zijn drie benaderingen overwogen:

| Benadering | Oordeel |
|----------|---------|
| **A — soorten binnen de accountopslag** | Afgewezen. Het laden van accounts, zoeken, de beveiligingsscore, het aantal in het profiel en samenvoegen worden allemaal soortbewust; kaartnummers staan naast wachtwoorden |
| **B — één gedeelde walletlijst met een typeveld** | Afgewezen. Twee schema's delen één lijst; een mislukte kaartontsleuteling en een mislukte crypto-ontsleuteling falen als één import; elke release moet rijen tolereren die hij niet kan bewerken |
| **C — één opslag per recordtype** | Gekozen. Accounts, authenticator-items, kaarten en crypto-records houden elk één schema en één back-upsleutel |

C volgt het patroon dat de authenticatoropslag al heeft vastgelegd, dus het is de uitbreiding met het laagste risico.

---

## 3. Ontwerp

### 3.1 Navigatie en informatiearchitectuur

Bestemmingen in volgorde:

1. **Account** — de huidige kluispagina, alleen accounts. Het label verandert van Vault naar Account. Categorieën, inline bewerken, authenticatorkoppeling en zoeken werken zoals nu.
2. **Wallet** — nieuwe pagina. 2.4.0 toont bankkaarten.
3. **Securities** — wachtwoordgenerator en beveiligingsstatus van accounts op één pagina. Generator en Security worden verwijderd als bestemmingen.
4. **Authenticator** — desktop behoudt het zijbalkitem; mobiel opent het vanuit Securities.
5. **Transfer**, **Settings** — ongewijzigd.
6. **Profile** — account- en gebruiksgegevens.

Mobiele onderste navigatie: Account, Wallet, Securities, Transfer, Settings.

- De authenticator blijft een eigen opslag en wordt niet samengevoegd in Securities.

### 3.2 Accountopslag ongewijzigd

De accountopslag blijft een categoriemap van login-items: een titel, het wachtwoord als ciphertext, een
optionele beschrijving, een tijdstip van laatste wijziging en een optionele authenticatorverwijzing.

Geen soortveld. Geen kaartnummer, beveiligingscode, PIN, privésleutel of herstelwoorden op een account. Logins voor betaaldiensten blijven accounts.

De beveiligingsstatus en het aantal wachtwoorden in het profiel lezen nog steeds alleen de accountopslag. Een kaart mag de score of het wachtwoordtotaal niet veranderen.

Een stabiele accountidentificatie blijft buiten scope voor deze release.

### 3.3 Bankkaartrecords

Kaarten staan in hun eigen platte lijst — geen categorieën.

Een kaartrecord bevat een eigen identificatie, een weergavelabel, een optionele naam van de houder, het
merk, het kaartnummer, de laatste vier cijfers voor weergave, een optionele vervaldatum, een optionele
beveiligingscode, een optionele kaart-PIN, optionele notities en een tijdstip van laatste wijziging.

Het **kaartnummer, de beveiligingscode en de kaart-PIN zijn ciphertext**. De identificatie, het label, de
naam van de houder, het merk, de laatste vier cijfers, de vervaldatum, notities en tijdstempels zijn
vertrouwelijke metadata. De opgeslagen waarde van de laatste vier cijfers wordt bij opslaan afgeleid en
bevat nooit het volledige nummer.

Validatie:

- Kaartnummer: alleen cijfers, lengte begrensd. Een mislukte checksum is een waarschuwing, geen blokkering.
- Beveiligingscode en kaart-PIN, indien aanwezig: korte cijferreeksen, lengte begrensd.
- De opgeslagen waarde van de laatste vier cijfers wordt opnieuw berekend wanneer het nummer wordt opgeslagen of opnieuw versleuteld. Een herstelde waarde die niet overeenkomt met het ontsleutelde nummer wordt niet vertrouwd.

De lijstrij toont label, merk, gemaskeerd nummer en vervaldatum. Het volledige nummer, de beveiligingscode en de PIN blijven gemaskeerd tot ze worden onthuld. Kopiëren gaat via de klemborddienst: het nummer als primaire actie, de beveiligingscode alleen wanneer die bestaat.

Geen authenticatorkoppeling op een kaart. Geen kaartscannen, opzoeken van de uitgever of netwerktokenisatie. Voorgesteld label wanneer leeg: merk plus laatste vier cijfers.

### 3.4 Versleuteling

Hergebruik de kluissleutel en dezelfde dienst voor geauthenticeerde versleuteling als voor wachtwoorden en authenticatorgeheimen:

- Kaart: nummer, beveiligingscode, PIN.
- Account: alleen wachtwoord, ongewijzigd.

Regels:

- De kluissleutel blijft in de hardware- of OS-sleutellaag.
- Ontsleutel alleen om te onthullen, bewerken, kopiëren of opnieuw te versleutelen bij herstel.
- Wis ontsleutelde bytes na gebruik.
- Log nooit een kaartnummer, beveiligingscode of PIN.
- Ontsleutel bij herstel elk aanwezig geheim met de containersleutel en versleutel het opnieuw met de lokale sleutel. Eén mislukt geheim laat die lijst mislukken; schrijf nooit een gedeeltelijke kaartlijst.
- Vervang bij laden een mislukt geheim niet door een lege waarde; laat het staan en toon het als onleesbaar.
- Lege optionele geheimen worden weggelaten, niet opgeslagen als lege ciphertext.

### 3.5 Back-up en overdracht

- De back-uppayload behoudt het accountdocument en de authenticatorlijst en mag een kaartlijst toevoegen.
- Een lege kaartlijst wordt weggelaten.
- Herstelvolgorde: accounts, dan authenticator-items, dan kaarten.
- Samenvoegen matcht alleen op identificatie: dezelfde identificatie behoudt de nieuwere wijzigingstijd; een onbekende identificatie wordt toegevoegd; kaarten worden nooit op label gematcht; onbekende velden op een kaart blijven behouden.
- Een oudere build die een nieuwer bestand importeert, voegt accounts en authenticator-items samen en negeert de kaartlijst. Kaarten synchroniseren alleen tussen builds die ze kennen, dus gebruikers wordt aangeraden elk gekoppeld apparaat bij te werken voordat ze op Wallet-items vertrouwen.
- Een onbekende recordlijst wordt nooit opgenomen in de accountgegevens.

### 3.6 Wallet-pagina

Volg de authenticatorpagina, niet de inline accountrij:

- Kopteksttitel Wallet.
- Toevoegen opent een lege kaarteditor.
- Lijst, detail en editor voor één record.
- Zoeken filtert op label, naam van de houder, merk, laatste vier cijfers en vervaldatum; het ontsleutelt het nummer **niet**.
- Verwijderen verwijdert alleen de kaart; het raakt geen accounts of authenticatorrecords aan.

### 3.7 Securities-pagina

Eén bestemming, twee blokken op één scroll (of twee segmenten als een telefoon te kort is):

1. **Generator** — de huidige wachtwoordgenerator; behoud de mobiele authenticatorkoppeling.
2. **Security** — het huidige statusrapport (score, zwak, hergebruikt, oud); leest nog steeds alleen de accountopslag; door op een probleem te klikken wordt dat accountitem geopend.

Generator en Security bestaan niet langer als bestemmingen; beide verschijnen alleen binnen Securities. De
authenticator behoudt zijn eigen route, zodat geen enkele pagina een van de twee toont zonder de andere.

Snel zoeken in accounts blijft alleen voor accounts. Kaarten worden gekopieerd vanuit Wallet.

---

## 4. Beslissingen en afgewezen alternatieven

| Beslissing | Waarom |
|----------|-----|
| Aparte kaartopslag | Eén schema, één faaldomein, onafhankelijk samenvoegen en back-upsleutel |
| Accountopslag blijft alleen voor accounts | Beveiligingsscore, zoeken en samenvoegen behouden hun bestaande betekenis |
| Gemaskeerde weergave, onthullen op verzoek | Een kaartlijst op het scherm is het grootste risico op meekijken |
| Alleen laatste vier cijfers in de lijst | Genoeg om een kaart te herkennen zonder het nummer bloot te leggen |
| Checksumfout is een waarschuwing | Een geldig maar ongebruikelijk nummer mag niet onopslaanbaar zijn |
| Onbekende velden op een record behouden | Een veld van een nieuwere client mag niet worden verwijderd door een oudere opslag |

Afgewezen: een soortveld op accounts, een gedeelde walletlijst, een kaartnummer in platte tekst opslaan, en kaartscannen of netwerktokenisatie in deze release.

---

## 5. Componenten

| Verantwoordelijkheid | Rol |
|---------------|------|
| Kaartrecords | Velden, validatie, afleiding van laatste vier cijfers, behoud van onbekende velden |
| Kaartopslag | Laden, opslaan, exporteren, opnieuw versleutelen bij herstel, samenvoegen op identificatie |
| Back-upintegratie | Optionele kaartlijst in de payload, herstelvolgorde |
| App-navigatie | Bestemmingen Account / Wallet / Securities en indexmapping |
| Wallet-UI | Lijst, detail, editor, onthullen en kopiëren |
| Securities-UI | Herbergt de generator en het beveiligingsrapport |
| Lokalisatie | Nieuwe strings in elke ondersteunde taal |

---

## 6. Security properties

- [ ] De accountbestemming heeft het label Account en bewerkt alleen accountrecords.
- [ ] Generator en Security zijn één Securities-bestemming; de authenticator blijft bereikbaar.
- [ ] Kaarten staan in hun eigen recordset, niet in de accountopslag.
- [ ] Nummer, beveiligingscode en PIN zijn ciphertext; lijsten tonen alleen de laatste vier cijfers.
- [ ] Back-up en overdracht bevatten de kaartlijst en versleutelen kaartgeheimen opnieuw.
- [ ] Het samenvoeggedrag van accounts is ongewijzigd; de beveiligingsscore en het wachtwoordtotaal negeren kaarten.
- [ ] Een build van vóór Wallet kan nog steeds accounts en authenticator-items importeren uit een bestand dat ook kaarten bevat.
- [ ] Een kaart verwijderen raakt geen accounts of authenticatorrecords aan.
- [ ] Zoeken ontsleutelt nooit een kaartnummer.
- [ ] Een oudere build negeert de kaartlijst zonder die te herschrijven.

---

## 7. Risico's en openstaande punten

| Risico | Mitigatie |
|------|------------|
| Kaartmetadata (label, houder, laatste vier cijfers, vervaldatum) is plaintext in rust | Geaccepteerd, hetzelfde model als itemtitels; geheimen zijn versleuteld |
| Een herstelfout kan onbekende toekomstige velden laten vallen | Behoud onbekende velden; bouw de lijst nooit opnieuw op uit een gedeeltelijk model |
| Oudere clients negeren de kaartlijst stilzwijgend | Release-opmerking: werk alle gekoppelde apparaten bij voordat je op Wallet vertrouwt |
| Hergebruik van navigatie-index na verwijderen van Generator / Security | Map de opgeslagen index of reset deze |
| Nog geen stabiele accountidentificatie | Kaarten gebruiken hun eigen identificatie en zijn niet afhankelijk van accountidentiteit |

---

## 8. Provenance

Vat de scope van 2.4.0 samen zoals gepland. Opslagsleutels, bronlocaties en interne identificaties worden achtergehouden volgens het openbaarmakingsmodel in de [index](../documentation-set.md).
