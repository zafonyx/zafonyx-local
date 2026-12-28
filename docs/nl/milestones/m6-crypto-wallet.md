# M6 — Wallet: cryptocurrency

| | |
|---|---|
| **Release** | 2.5.0 |
| **Status** | Planned — recordvorm vastgelegd in het Wallet-ontwerp zodat deze niet opnieuw wordt geopend |
| **Afhankelijk van** | M5 (Wallet-pagina, opslagpatroon per record) |
| **Ontsluit** | — |
| **Thema** | Crypto-back-ups opslaan zonder een cryptowallet te worden |

---

## 1. Doel

Laat een gebruiker het herstelmateriaal voor een crypto wallet in dezelfde lokale kluis bewaren, als een eigen recordtype:

- Netwerkbewuste records (Bitcoin, Ethereum, BNB chain, Tron, Solana, XRP, Litecoin, Dogecoin, overig).
- Openbare velden (e-mail, adres, memo, afleidingspad) leesbaar zonder onthullingsstap.
- Geheime velden (herstelwoorden, extra passphrase, privésleutel, uitgebreide openbare sleutel) versleuteld met de kluissleutel.
- Geen interactie met de chain: geen saldo, verzenden, ontvangen, netwerkaanroepen, sleutelgeneratie of adresafleiding.

Het doel is veilige opslag en leesbaar herstel, niet het vervangen van een wallet-app.

---

## 2. Probleem

Crypto-herstelmateriaal past noch bij een account noch bij een bankkaart:

- Een herstelzin of privésleutel is geen wachtwoord, en het record heeft geen gebruikersnaam of URL.
- Wallets beslaan meerdere netwerken met verschillende back-upvormen.
- Openbare informatie moet leesbaar zijn, terwijl herstelmateriaal standaard nooit getoond mag worden.
- Deze velden op de accountopslag zetten zou elk accountpad netwerkbewust maken en het risico geven dat een seed phrase via accountzoekopdracht of back-up wordt blootgesteld.

M5 verwierp een gedeelde wallet-lijst met een typeveld om dezelfde reden waarom kaarten werden verworpen: twee schema's in één lijst falen samen en dwingen elke release om rijen te tolereren die het niet kan bewerken.

---

## 3. Ontwerp

### 3.1 Recordtype

| Item | Waarde |
|------|-------|
| Opslag | Een eigen platte recordlijst, dezelfde stijl als authenticator-items en kaarten |
| Back-upsleutel | Een eigen optionele lijst in de back-up-payload |
| Samenvoegen | Her-versleutelen op identifier, na kaarten |
| Compatibiliteit | Een build van vóór 2.5.0 negeert de crypto-lijst; een 2.5.0-build voegt deze samen; een lege lijst wordt weggelaten |

### 3.2 Velden

Een crypto-record bevat een eigen identifier, het netwerk, een optionele assetnaam, een weergavelabel, een
optioneel e-mailadres, het openbare adres, een optionele memo of destination tag, een optioneel afleidingspad,
en een tijdstip van laatste wijziging — plus maximaal vier geheime velden.

De **herstelwoorden, extra passphrase, privésleutel en uitgebreide openbare sleutel zijn ciphertext**. Elk
ander veld is vertrouwelijke metadata. Ten minste één van herstelwoorden, privésleutel of uitgebreide
openbare sleutel is vereist.

E-mail, adres, memo en afleidingspad worden getoond zonder onthullingsstap. Herstelwoorden, extra
passphrase, privésleutel en uitgebreide openbare sleutel worden gemaskeerd tot ze worden onthuld.

### 3.3 Netwerken

| Netwerk | Typisch back-upmateriaal |
|---------|--------------------------|
| Bitcoin | adres, woordenlijst, optionele passphrase, privésleutel, uitgebreide openbare sleutel, afleidingspad |
| Ethereum | adres, woordenlijst, optionele passphrase, privésleutel of keystore-export; optionele assetnaam |
| BNB chain | adres, woordenlijst, privésleutel, optionele memo; optionele assetnaam |
| Tron | adres, woordenlijst of privésleutel; optionele assetnaam |
| Solana | base58-adres, woordenlijst of privésleutel |
| XRP | adres plus destination tag |
| Litecoin | Bitcoin-vormige back-up |
| Dogecoin | adres, woordenlijst of privésleutel |
| Overig | door gebruiker opgegeven naam, met de velden die de gebruiker opgeeft |

Gemeenschappelijke velden voor elk netwerk: netwerk, label, e-mail, adres, herstelwoorden, privésleutel.

Als een hersteld record een veld heeft dat de editor normaal verbergt, toon het veld dan toch zodat de waarde niet vast komt te zitten.

De vorm van het adres is een **niet-blokkerende waarschuwing**; opslaan wordt nooit geweigerd. Elk ondersteund netwerk heeft een lichte vormhint (prefix of lengtefamilie), en "overig" heeft geen controle.

Het BNB-item betekent een BNB chain-wallet, niet een exchange-login, API-sleutel of API-secret. Exchange-inloggegevens blijven accounts.

### 3.4 Versleuteling

- Hergebruik de kluissleutel en dezelfde authenticated-encryption-service als voor wachtwoorden, authenticator-geheimen en kaarten, voor de vier geheime velden.
- Ontsleutel alleen om te onthullen, bewerken, kopiëren of her-versleutelen bij herstel.
- Wis ontsleutelde bytes na gebruik.
- Log nooit herstelwoorden, de extra passphrase, een privésleutel of een uitgebreide openbare sleutel.
- Her-versleutel bij herstel elk aanwezig geheim met de lokale sleutel. Eén mislukt geheim laat die lijst falen; schrijf nooit een gedeeltelijke crypto-lijst.
- Vervang bij laden een mislukt geheim niet door een lege waarde; toon het als onleesbaar.
- Lege optionele geheimen worden weggelaten, niet opgeslagen als lege ciphertext.

### 3.5 Wallet-UI

De Wallet-pagina krijgt een **Bank cards | Crypto**-besturing. Wisselen verandert de andere opslag niet.

- Een crypto-record toevoegen begint met een netwerkkiezer; de editor toont daarna de velden voor dat netwerk.
- Lijstrij: netwerknaam, label, e-mail, afgekapt adres, en memo indien ingesteld.
- Zoeken filtert alleen op netwerk, assetnaam, label, e-mail, adres en memo; het ontsleutelt geen geheim.
- Kopieer adres en memo vanuit de rij; kopieer de geheime velden alleen vanuit de onthulde editor, via de clipboard-service.
- Voorgesteld label indien leeg: netwerknaam plus afgekapt adres.
- Een crypto-record verwijderen verwijdert alleen dat record; het raakt kaarten, accounts of authenticator-records niet aan.

### 3.6 Samenvoeggedrag

- Zelfde identifier: de nieuwere wijzigingstijd wint.
- Onbekende identifier: toevoegen.
- Nooit matchen op label of adres.
- Behoud onbekende velden op een record zodat een nieuwer veld niet wordt gestript door een oudere opslag.
- Herstelvolgorde: accounts, authenticator-items, kaarten, crypto-records.

---

## 4. Beslissingen en verworpen alternatieven

| Beslissing | Waarom |
|------------|--------|
| Aparte crypto-opslag | Eén schema, één faaldomein, onafhankelijke samenvoeging en back-upsleutel |
| Gescheiden van de kaartopslag | Andere gevoeligheid en andere bewerkingsflow |
| Netwerk is een opgeslagen waarde, geen vrije-tekstlabel | Bitcoin, Ethereum en BNB moeten echte types zijn die de UI correct weergeeft |
| Openbare velden als platte tekst, geheimen versleuteld | Adres en memo moeten leesbaar zijn; herstelmateriaal mag dat niet zijn |
| Alleen opslag | Chain-functies zouden netwerkaanroepen, adresafleiding en een veel groter aanvalsoppervlak toevoegen |
| Afleidingspad en uitgebreide openbare sleutel opgeslagen als tekst | De gebruiker plakt een back-up; de app berekent of valideert geen wallet |
| Adresmismatch is een waarschuwing | Een geldig maar ongebruikelijk adres mag niet worden geblokkeerd |

Verworpen: accountsoorten, een gedeelde wallet-lijst, seed-generatie, saldoweergave, verzenden en ontvangen, betalings-QR-codes, name-service-lookups, netwerk-RPC, woordenlijstvalidatie, en het berekenen van een adres uit opgeslagen materiaal.

---

## 5. Componenten

| Verantwoordelijkheid | Rol |
|----------------------|-----|
| Crypto-records | Velden, netwerkmetadata, validatiewaarschuwingen |
| Crypto-opslag | Laden, opslaan, exporteren, her-versleuteling bij herstel, samenvoegen op identifier |
| Back-upintegratie | Optionele crypto-lijst na kaarten |
| Wallet-UI | Bank cards / Crypto-schakelaar, netwerkkiezer, editor, onthullen en kopiëren |
| Lokalisatie | Netwerknamen en veldlabels in elke ondersteunde taal |

---

## 6. Security properties

- [ ] Crypto-records leven in hun eigen recordset, niet in de kaartlijst of de accountopslag.
- [ ] Bitcoin-, Ethereum- en BNB-records worden elk opgeslagen met het netwerk ingesteld en tonen dat netwerk.
- [ ] Herstelwoorden, extra passphrase, privésleutel en uitgebreide openbare sleutel zijn ciphertext in rust.
- [ ] E-mail, adres, memo en afleidingspad worden als platte tekst getoond.
- [ ] Ten minste één van herstelwoorden, privésleutel of uitgebreide openbare sleutel is vereist.
- [ ] De app genereert geen sleutels, leidt geen adressen af en toont geen saldo.
- [ ] Back-up en overdracht bevatten de crypto-lijst en her-versleutelen die geheimen.
- [ ] Een build die ouder is dan Wallet negeert de crypto-lijst zonder de eigen records te corrumperen.
- [ ] Een crypto-record verwijderen raakt kaarten, accounts of authenticator-records niet aan.
- [ ] Zoeken ontsleutelt nooit een geheim veld.

---

## 7. Risico's en openstaande punten

| Risico | Mitigatie |
|--------|-----------|
| Een herstelzin of privésleutel is het geheim met de hoogste waarde in de app | Versleutel in rust, maskeer standaard, onthul op verzoek, log nooit, wis buffers |
| Herstelde geheimen kunnen ciphertext zijn onder een andere apparaatsleutel | Her-versleutel bij herstel; laat de hele lijst falen in plaats van een gedeeltelijke te schrijven |
| Gebruikers kunnen wallet-functionaliteit verwachten | UI-tekst vermeldt alleen opslag; geen saldo-, verzend- of ontvangstbesturing |
| Een afleidingspad kan worden aangezien voor een gevalideerd pad | Label het als door gebruiker opgegeven tekst; leid nooit een adres af |
| Nog geen stabiele account-identifier | Crypto-records gebruiken hun eigen identifier en zijn niet afhankelijk van accountidentiteit |

---

## 8. Provenance

Vat de 2.5.0-scope samen zoals gepland, samen met bankkaarten in dezelfde Wallet-release. Opslagsleutels en bronlocaties worden achtergehouden onder het openbaarmakingsmodel in de [index](../documentation-set.md).
