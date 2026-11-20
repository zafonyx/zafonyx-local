# M7 — Passkeys

| | |
|---|---|
| **Release** | 2.6.0 |
| **Status** | Planned — alleen roadmap, geen implementatie |
| **Afhankelijk van** | M2 (hardware-aanwezigheid), M4 (verzegelde back-up en samenvoeging), M5 (opslagpatroon per record) |
| **Ontsluit** | — |
| **Thema** | WebAuthn-referenties opslaan en fungeren als platform-authenticator |

---

## 1. Doel

Passkeys in de kluis opslaan en Zafonyx Local als platform-authenticator aanbieden, zodat een browser of native app een passkey kan aanmaken en gebruiken zonder browserextensie.

Succes betekent: een gebruiker registreert een passkey op een website, het besturingssysteem leidt het verzoek door naar Zafonyx Local, de referentie wordt aangemaakt of een assertion wordt ondertekend vanuit de versleutelde kluis, en het resultaat keert terug naar de relying party.

---

## 2. Probleem

De kluis slaat wachtwoorden en authenticatorcodes op, maar geen WebAuthn-referenties. Naarmate diensten overstappen op passkeys, wordt een wachtwoordmanager die er geen kan bewaren een gedeeltelijk overzicht van de accounts van een gebruiker.

Een passkey is geen wachtwoord of authenticator-seed:

| Eigenschap | Wachtwoord / eenmalige code | Passkey |
|----------|--------------------------|---------|
| Geheim | Symmetrisch geheim of seed | Asymmetrische privésleutel |
| Verificatie | Server vergelijkt of leidt een code af | Relying party verifieert een handtekening over een challenge |
| Identiteit | Dienst plus gebruikersnaam | Relying-party-identificatie plus referentie en user handle |
| Teller | Geen | Optionele handtekeningteller |
| Gebruikersaanwezigheid | App-ontgrendeling | Platformgebaar op het moment van de assertion |

Passkeys vereisen ook een integratie met het besturingssysteem. Een implementatie die alleen op Flutter draait, kan op zichzelf geen platform-authenticator zijn.

---

## 3. Ontwerp

### 3.1 Fundament (gedaan in eerdere mijlpalen)

- Cross-platform Flutter-app met een lokale versleutelde kluis.
- Door hardware omhulde kluissleutel, vrijgegeven door een gebruikersgebaar (M2).
- Versleutelde relationele opslag (M3).
- Verzegelde back-upcontainer en geauthenticeerde lokale overdracht (M4).

### 3.2 Opslag van referenties

Conceptueel record:

Een referentierecord bevat een openbare referentie-identificatie, de relying-party-identificatie, een
user handle, de openbare sleutel, de privésleutel, een optionele handtekeningteller, de transports die
de referentie ondersteunt, een weergavelabel en tijdstempels voor aanmaak en bijwerking.

Alleen de **privésleutel is ciphertext**, ontsleuteld tijdens het ondertekenen en direct daarna gewist. De
openbare sleutel en de referentie-identificatie zijn geen geheimen; de relying-party-identificatie, user
handle en teller zijn vertrouwelijke metadata.

Sleutelregels:

- De privésleutel wordt nooit als platte tekst opgeslagen en wordt direct na het ondertekenen gewist.
- De openbare sleutel en referentie-identificatie zijn geen geheimen.
- De relying-party-identificatie en user handle zijn nodig om een assertion aan de juiste dienst en het juiste account te koppelen.
- De handtekeningteller blijft behouden door back-up en samenvoeging.

**De plaatsing in de opslag is een openstaande beslissing.** Een vroeg voorstel koppelde een passkey aan een accountitem. Dat botst met de invariant van één recordtype per opslag die authenticatoritems, kaarten en crypto-records volgen. De aanbevolen vorm is een aparte passkey-opslag en een passkey-lijst in de back-up-payload, met een optionele niet-geheime koppeling naar een accountitem. Beide keuzes moeten vóór implementatie worden beslecht; zie [open-questions.md](../open-questions.md).

### 3.3 Platform-authenticator

| Platform | Aanpak |
|----------|----------|
| Windows | Registreren bij de OS-passkeyprovider zodat systeem- en browserprompts naar de app kunnen worden geleid |
| macOS | De systeem-credential-providerintegratie bieden |
| Linux (gepland) | Vandaag geen uniforme OS-passkeyprovider; niet in scope voor 2.6.0 |
| iOS / Android | Scope-beslissing in behandeling — zie [open-questions.md](../open-questions.md) |

**Standaardisatiewerk:** WebAuthn Level 2 of later, COSE-sleutelcodering, CBOR en ES256/EdDSA-handtekeningensuites, met onderhouden bibliotheken in plaats van handgeschreven primitieven.

**Stroom:**

```
browser / app → OS WebAuthn UI → Zafonyx Local credential provider
  create: relying-party-identificatie valideren → een sleutelpaar genereren
          → de versleutelde privésleutel opslaan → attestatie retourneren
  get:    referentie en relying-party-identificatie matchen
          → gebruikersaanwezigheid vereisen → de challenge ondertekenen → assertion retourneren
```

Het OS-gebaar is de controle op gebruikersaanwezigheid. Een platform-authenticator mag niet stilzwijgend ondertekenen.

### 3.4 Lokale authenticatie (grotendeels gedaan)

| Methode | Status |
|--------|--------|
| App-PIN | Voltooid |
| Apparaatbiometrie | Voltooid |
| Hardwaresleutel als ontgrendelmethode | Optioneel, niet vereist |

### 3.5 Overdracht

Passkeys moeten meereizen in dezelfde verzegelde back-upcontainer als accounts en authenticatoritems, opnieuw versleuteld onder de doelsleutel. Het samenvoegpatroon is dat wat M4 heeft vastgelegd: dezelfde identificatie, de nieuwere bijwerktijd wint.

### 3.6 Lokale daemon en browserextensie (optioneel, als laatste)

Alleen als de systeem-authenticator onvoldoende blijkt voor een ondersteunde browser of een ondersteund besturingssysteem, zou een lokale brug worden overwogen, gekoppeld aan een begeleidende browserextensie. Dat zou een lokaal netwerkaanvalsoppervlak en onderhoud per browser toevoegen, dus het wordt uitgesteld tot de platform-authenticator is uitgebracht en het gat reëel is. Er is geen brug ontworpen of gepland.

---

## 4. Beslissingen en verworpen alternatieven

| Beslissing | Waarom |
|----------|-----|
| Systeem-platform-authenticator, niet extensie-eerst | Native ervaring, geen installatie per browser, door het OS bemiddelde gebruikersaanwezigheid |
| Privésleutel versleuteld onder de kluissleutel | Hetzelfde at-rest-model als wachtwoorden en authenticator-seeds |
| Alleen ondertekenen na een OS-gebaar | Een platform-authenticator mag niet attesteren zonder gebruikersaanwezigheid |
| Browserextensie uitgesteld | De daemon is een terugvaloptie, niet de architectuur |
| Passkeys reizen door de bestaande verzegelde container | Geen nieuw transport; opnieuw versleutelen op identificatie |

Verworpen: een product dat alleen uit een extensie bestaat, een privésleutel als platte tekst, ondertekenen zonder gebruikersaanwezigheid, en een aparte clouddienst voor passkey-synchronisatie.

**Open:** of passkeys in een aparte opslag leven of ingebed zijn op een accountitem, en welke platforms in scope zijn voor 2.6.0.

---

## 5. Componenten

| Verantwoordelijkheid | Rol |
|---------------|------|
| Passkey-records | Velden, koppelingssleutels, samenvoeging, back-up-lijst |
| Integratie met versleutelde opslag | Nieuwe recordset en een schema-upgrade |
| WebAuthn-engine | Afhandeling van challenges, codering, opbouw van assertions |
| Platformproviders | OS-registratie en de brug naar de app, per platform |
| Back-up en overdracht | Optionele passkey-lijst, opnieuw versleutelen bij herstel |
| UI | Passkey-lijst, detail, mogelijkheid tot accountkoppeling |

---

## 6. Security properties

- [ ] Een passkey kan worden aangemaakt vanuit een browser of native app via de OS-prompt, met de app als provider.
- [ ] De privésleutel is ciphertext at rest en alleen platte tekst tijdens het ondertekenen.
- [ ] Een assertion vereist een gebaar voor gebruikersaanwezigheid; er is geen pad voor stilzwijgend ondertekenen.
- [ ] Koppeling van relying-party en user handle voorkomt dat een referentie voor een andere dienst wordt gebruikt.
- [ ] De handtekeningteller wordt bijgewerkt na een assertion en overleeft back-up en samenvoeging.
- [ ] Een passkey doorloopt de verzegelde back-upcontainer en lokale overdracht met herversleuteling.
- [ ] Elk ondersteund platform documenteert zijn providerpad; een niet-ondersteund platform toont een duidelijke status in plaats van ondoorzichtig te falen.
- [ ] Er is geen browserextensie nodig voor het primaire pad.

---

## 7. Risico's en openstaande punten

| Risico | Mitigatie |
|------|------------|
| OS-authenticator-API's verschillen en kunnen bevoorrechte registratie of ondertekening vereisen | Prototype de Windows- en macOS-paden vroeg; houd de interface naar de app smal |
| Linux heeft geen uniforme platform-authenticator-API | Beperk 2.6.0 tot Windows en macOS; herzie Linux wanneer het platform het levert |
| Attestation en relying-party-validatie zijn gemakkelijk fout te doen | Geef de voorkeur aan platform-API's; test met echte diensten |
| Passkeys zijn waardevol en moeilijk te back-uppen | Neem ze vanaf dag één op in de verzegelde back-up en overdracht |
| Aparte opslag versus ingebed record | Beslis vóór het schemawerk; de rest van de architectuur geeft de voorkeur aan een aparte opslag |
| Ondertekenen vereist een ontgrendelde kluis | Definieer de ontgrendel- en aanwezigheidsstroom; houd de kluissleutel nooit in een langlevende buffer met platte tekst |
| Gaten in browserdekking | De daemon en extensie zijn de terugvaloptie, niet het plan |

---

## 8. Provenance

Vat de scope van 2.6.0 samen zoals gepland; geen enkel onderdeel ervan is geïmplementeerd. Platform-API-oppervlakken, bundle-identificaties en bronlocaties worden achtergehouden onder het openbaarmakingsmodel in de [index](../documentation-set.md).
