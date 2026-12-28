# Cryptografie

Het cryptografische ontwerp van Zafonyx Local: welke primitieven wat beschermen, waar sleutels rusten, wat er nodig is om ze vrij te geven, en welke delen van het ontwerp onbewezen zijn.

| | |
|---|---|
| **Document status** | Public |
| **Van toepassing op** | 2.0 tot en met 2.4.1 (uitgebracht); walletrecords hergebruiken dezelfde primitieven |
| **Claim-identificaties** | `CRY-nn`, waarnaar verwezen wordt vanuit de [enterprise FAQ](enterprise-faq.md) en [assurance](assurance.md) |
| **Getoetst aan** | FIPS 197, FIPS 203, FIPS 180-4, RFC 9106, RFC 6238, RFC 8446, WebAuthn Level 2 |

Claims hier gaan over **data at rest en data in transit tussen apparaten**. Het zijn geen claims over runtime-sandboxing. Waar een claim een beperking heeft, wordt de beperking in dezelfde sectie vermeld.

---

## 1. Sleutelhiërarchie

Eén kluissleutel van 32 bytes beschermt de kluis. Al het andere is ofwel een wrapper eromheen, ofwel een sleutel die er voor één specifiek doel uit is afgeleid.

```
gebruikersaanwezigheid (biometrie / apparaatgebaar)   of   applicatie-PIN
        │
        ▼
verpakkingssleutel binnen de platformbeveiligingsgrens (niet-exporteerbaar)
        │
        ▼
verpakte kluissleutel  ──►  kluissleutel (32 bytes, alleen in geheugen, alleen na aanwezigheid)
                              ├── geauthenticeerde versleuteling per geheim
                              │     wachtwoorden · authenticatorgeheimen
                              │     passkey-privésleutels · SSH-privésleutels
                              │     geheimen van API-sleutels · privésleutels van sleutelparen
                              │     kaartgeheimen · crypto-herstelmateriaal
                              └── doelafgeleide sleutels
                                      ├── databasesleutel
                                      └── lokale Autofill-kopiesleutel (Apple)
```

| Sleutel | Grootte | Waar deze rust | Levensduur | Beschermt |
|-----|------|----------------|----------|----------|
| Kluissleutel | 32 bytes | Nooit onversleuteld at rest | Levensduur van het proces na presence | Elk geheimrecord |
| Wrapping-sleutel | Platform-gedefinieerd | Binnen de security-chip of OS-keystore, niet exporteerbaar | Levensduur van het apparaat | De kluissleutel |
| Wrap-record | Bevat de gewrapte kluissleutel | Op schijf | Levensduur van het apparaat | Niets op zichzelf; nutteloos zonder de wrapping-sleutel |
| Databasesleutel | Afgeleid van de kluissleutel | Nooit at rest | Per keer openen van de store | De relationele store |
| Back-upinhoudssleutel | Willekeurig per back-up | Nooit at rest | Eén container, daarna gewist | Het back-updocument |
| Passphrase-wrapping-sleutel | Afgeleid via KDF | Nooit weggeschreven | Eén keer openen van een container | De back-upinhoudssleutel |
| Sessierichtingssleutels | Afgeleid per overdracht | Nooit at rest | Eén overdrachtsessie | Eén richting van een overdracht |
| Nonce per geheim | Willekeurig per versleuteling | Opgeslagen naast de ciphertext | Per ciphertext | Alleen nonce-uniekheid |

**`CRY-01`** De kluissleutel verlaat het apparaat nooit en wordt nooit onversleuteld opgeslagen. Alleen een wrap-record rust op schijf.

**`CRY-02`** Het ciphertext-formaat van de kluis is stabiel over releases heen. Een wijziging in bewaring herschrijft het wrap-record, niet de kluisinhoud, dus het wijzigen van de PIN of het bewaringniveau versleutelt nooit entries opnieuw.

**`CRY-03`** De databasesleutel is niet de kluissleutel. Deze is uitsluitend voor dat doel uit de kluissleutel afgeleid, zodat blootstelling van één afgeleide sleutel de kluissleutel niet blootstelt. Zie [M3 §3.1](milestones/m3-encrypted-data-store.md#35-fout-en-reset).

---

## 2. Primitieven

| Doel | Primitief | Parameterklasse | Standaard | Claim |
|---------|-----------|-----------------|----------|-------|
| Versleuteling van geheimen at rest | AES-256-GCM | 256-bit sleutel, 96-bit nonce, 128-bit tag | FIPS 197, SP 800-38D | `CRY-04` |
| Rekken van back-up-passphrase | Argon2id | Memory-hard; parameters reizen mee met de container en worden vóór gebruik op grenzen gecontroleerd | RFC 9106 | `CRY-05` |
| Sleutelovereenkomst voor overdracht | ML-KEM-768 | Post-quantum KEM, efemeer per sessie | FIPS 203 | `CRY-06` |
| Verzegeling van sessietransport | Authenticated encryption met sleutels per richting | Eén sleutel per richting per sessie | — | `CRY-07` |
| Eenmalige codes | TOTP | SHA-1, SHA-256, SHA-512; standaard aantallen cijfers en periodes | RFC 6238 | `CRY-08` |
| Integriteitshashing | SHA-2-familie | 256-bit en hoger | FIPS 180-4 | `CRY-09` |
| Passkey-signaturen | ES256 over P-256 COSE-sleutels | WebAuthn-referentiesleutels | WebAuthn L2, RFC 9052 | `CRY-10` |
| Versleutelde relationele store | SQLCipher bovenop SQLite, met de databasesleutel als sleutel | Build weigert een onversleutelde store te openen | — | `CRY-11` |
| Willekeurigheid | OS-CSPRNG | Elke sleutel, nonce, token en sessie-PIN | — | `CRY-12` |

**`CRY-04`** Elk geheimrecord — inclusief login-wachtwoorden, authenticatorgeheimen, privésleutels van
passkeys, SSH-privésleutels, geheimen van API-sleutels en de privésleutels van sleutelparen — wordt
afzonderlijk authenticated-encrypted onder de kluissleutel met een verse willekeurige nonce. Een nonce wordt
nooit hergebruikt onder dezelfde sleutel.

**`CRY-05`** Een back-up-passphrase wordt gerekt met een memory-hard KDF waarvan de gedeclareerde parameters uit de container worden gelezen en op grenzen worden gecontroleerd *voordat* de KDF draait, zodat een vervaardigd bestand het apparaatgeheugen niet kan uitputten.

**`CRY-06`** Overdrachtsessies gebruiken een efemeer post-quantum KEM, zodat een opgenomen sessie later niet door een quantum-tegenstander kan worden geopend, en geen langdurige sleutel door één sessie wordt blootgesteld.

**`CRY-07`** Elke richting van een overdrachtsessie heeft zijn eigen sleutel. Beide zijden weigeren een herhaald of buiten-sessie-bericht.

**`CRY-08`** Eenmalige codes volgen RFC 6238. Parameters per record blijven behouden bij import, zodat een gegenereerde code overeenkomt met de app waar deze vandaan komt.

**`CRY-09`** Integriteitshashing gebruikt SHA-2 op 256 bits en hoger. Noch MD5 noch SHA-1 wordt gebruikt voor een integriteitsbeslissing.

**`CRY-10`** Passkey-signaturen gebruiken ES256 over P-256 COSE-sleutels met onderhouden bibliotheken, geen handgeschreven primitieven. Registratie gebruikt none-attestation. Een relying party die attestation vereist, wordt niet ondersteund. Uitgebracht in 2.4.0.

**`CRY-11`** De relationele store is versleuteld onder de voor dat doel afgeleide databasesleutel. Een build die niet kan bevestigen dat de versleutelingslaag actief is, weigert de store te openen in plaats van een onversleutelde kluis weg te schrijven.

**`CRY-12`** Al het sleutelmateriaal, alle nonces, pairing-tokens en sessie-PIN's komen van de CSPRNG van het besturingssysteem. Geen PRNG op applicatieniveau wordt gebruikt voor iets wat beveiligingsrelevant is.

Parameters die door een gepubliceerde standaard zijn vastgelegd, worden hierboven exact geciteerd, omdat het achterhouden ervan alleen een standaard zou verbergen die al in het publieke domein is. Productafstemmingswaarden — aantal herpogingen, cooldowns, KDF-kosten, time-outs — worden gepubliceerd als bereiken of kwalitatieve uitspraken; het beleid en de onderbouwing staan in [documentation-set.md](documentation-set.md#openbaarmakingsmodel).

---

## 3. Bewaringsniveaus voor sleutels

Het product richt zich op een **capability-niveau** en gebruikt het hoogste niveau waaraan het apparaat kan voldoen. Detectie gebeurt tijdens runtime en wordt nooit overgenomen uit een door de gebruiker instelbare vlag. Een apparaat dat een security-chip rapporteert maar de bewerking niet kan voltooien, wordt behandeld als een apparaat zonder chip.

| Niveau | Bewaring | Wat de sleutel vrijgeeft | Gekopieerde app-data-map |
|------|---------|-----------------------|------------------------|
| A | Security-chip van het apparaat | OS-biometrie of apparaatreferentie | Kan niet ontsleutelen |
| B | Security-chip van het apparaat | Prompt voor apparaatreferentie | Kan niet ontsleutelen |
| C | Security-chip van het apparaat | Applicatie-PIN, binnen de chip geverifieerd | Kan niet ontsleutelen; door de chip afgedwongen limiet op herpogingen |
| D | OS-keystore, geen chip | OS-gebaar | Kan niet stilzwijgend ontsleutelen; zwakker als het hele gebruikersprofiel wordt gekopieerd |
| E | Memory-hard wrap van de applicatie-PIN | Applicatie-PIN | Kan offline worden aangevallen; alleen gebruikt wanneer niets hogers beschikbaar is |

**Platformdekking**

| Platform | Best beschikbare niveau |
|----------|---------------------|
| Windows | TPM 2.0 met Windows Hello waar aanwezig (A/B/C), anders OS-keystore (D), PIN-wrap als ondergrens (E) |
| macOS, iOS | Secure Enclave, vrijgegeven na een prompt voor apparaatreferentie (A/B) |
| Android | Android Keystore / StrongBox waar aanwezig (A/B/C), PIN-wrap op emulators en apparaten zonder (E) |
| Linux (gepland) | OS-keystore (D) met PIN-wrap als ondergrens (E); een chip-ondersteund niveau is gepland |

**`CRY-13`** Op elk platform waar niveau A, B of C in gebruik is, kan een proces dat draait als de ingelogde gebruiker de kluissleutel niet van schijf verkrijgen zonder dat de gebruiker een vrijgave goedkeurt.

**`CRY-14`** De claim "hardware-sealed" geldt alleen voor Windows, macOS, iOS en Android. Op
Linux, zodra dit wordt uitgebracht, wordt de kluissleutel beschermd door OS-secure-storage, en een gekopieerde
app-data-map is daar voor dezelfde gebruiker niet nutteloos. Deze beperking wordt herhaald waar de claim
ook verschijnt.

Volledig gedrag per niveau, sessielevenstijd en PIN-afhandeling: [M2](milestones/m2-hardware-root-of-trust.md).

---

## 4. Afhandeling van geheimen in het geheugen

**`CRY-15`** Een ontsleuteld geheim wordt vastgehouden in een uitwisbare byte-buffer met precies één eigenaar, en wordt gewist wanneer het niet langer wordt weergegeven. Een geheim wordt binnen de kluisflow nooit omgezet naar een onveranderlijk stringtype, zodat het niet kan voortbestaan tot garbage collection of in een crashdump.

**`CRY-16`** Ontsleuteld geheim materiaal wordt nooit weggeschreven naar een log, een crashrapport, een diagnostisch bestand of een netwerkbody. Alleen levenscyclus- en foutmetadata wordt gelogd.

**`CRY-18`** SSH-agentondertekening geeft een SSH-privésleutel alleen vrij voor de ondertekeningsbewerking, na
goedkeuring per verzoek. De sleutel wordt alleen gebruikt om te ondertekenen en wordt direct daarna uit het
werkgeheugen gewist; hij verlaat de kluis nooit als platte tekst. Optionele host-doelen op het SSH-item
beperken welke hosts die sleutel mogen ontvangen.

**`CRY-19`** Waar de Apple Autofill-extensie een lokale kopie van login-records bewaart, is die kopie
verzegeld onder een doelafgeleide sleutel, bevat deze alleen de velden die nodig zijn om een login aan te
bieden en in te vullen, en wordt deze gewist wanneer de kluis vergrendelt of Autofill wordt uitgeschakeld.

Restgaten op dit gebied — tekst van invoermethoden, plakpaden, klembordbeheerders en het ontbreken van off-heap-isolatie — staan vermeld in [open vragen](open-questions.md#2-bekende-beperkingen) in plaats van in een voetnoot.

---

## 5. Envelope-encryptie voor back-ups en overdracht

Een back-up is een geversioneerde header plus één authenticated ciphertext over het hele document.

```
passphrase ──memory-hard KDF──► verpakkingssleutel ──► inhoudssleutel ontpakken ──► document ontsleutelen
```

- De inhoudssleutel is willekeurig, wordt één keer gebruikt en na gebruik gewist.
- Elk geheim in het document behoudt zijn eigen ciphertext, opnieuw verzegeld onder de inhoudssleutel, zodat geen enkel geheim ooit als platte tekst voorkomt in een document dat het apparaat verlaat.
- De header bevat alleen wat een lezer nodig heeft om de body te openen: formaatversie, KDF-parameters en de gewrapte inhoudssleutel. Headervelden zijn geauthenticeerd; het wijzigen van een ervan maakt de body ongeldig.
- Voor LAN-overdracht is het passphrase-materiaal een pairing-token plus een sessie-PIN. Het token heeft hoge entropie en wordt nooit verzonden; de PIN heeft lage entropie en draagt nooit bij aan sessiesleutels, dus er is niets voor een offline-aanvaller om te testen.

**`CRY-17`** Een gestolen back-upbestand levert geen wachtwoorden, geen categorienamen, geen entry-titels en geen kluissleutel op.

Volledig ontwerp en verworpen alternatieven: [M4](milestones/m4-zero-trust-transfer.md).

---

## 6. Standaardtoewijzing

Bedoeld zodat een reviewer onze terminologie kan toetsen aan erkende bronnen.

| Gebied | Standaard | Hoe dit ontwerp zich verhoudt |
|------|----------|-------------------------|
| Symmetrische versleuteling | FIPS 197, NIST SP 800-38D | AES-256-GCM in zijn standaardconstructie |
| Vocabulaire voor sleutelbeheer | NIST SP 800-57 Part 1 | "Wrap", "afgeleide sleutel" en "sleutellevenstijd" gebruikt in de standaardbetekenis |
| Post-quantum KEM | FIPS 203 (ML-KEM) | ML-KEM-768 |
| Wachtwoordhashing / KDF | RFC 9106 (Argon2) | Argon2id, memory-hard |
| Eenmalige wachtwoorden | RFC 6238 (TOTP) | Parameters per record behouden bij import |
| Transportauthenticatie | RFC 8446-vocabulaire | Geen TLS; het verzegelingspatroon volgt hetzelfde authenticated-record-model |
| WebAuthn-referenties | WebAuthn Level 2, RFC 9052 (COSE), RFC 8949 (CBOR) | Uitgebracht, M7 |
| Afhandeling van kwetsbaarheden | ISO/IEC 29147, ISO/IEC 30111 | Vermeld in [SECURITY.md](SECURITY.md) |

Het noemen van een standaard beschrijft de constructie die wij implementeren. Het betekent **niet** dat het product gevalideerd, gecertificeerd of goedgekeurd is onder die standaard. Zie [assurance](assurance.md).

---

## 7. Wat niet wordt geclaimd

- **Geen FIPS 140-3-validatie.** Gevalideerde modules worden niet gebruikt of geclaimd. AES-256-GCM en het post-quantum KEM volgen de genoemde standaarden; dat is geen certificering.
- **Geen formele verificatie.** Het ontwerp is beoordeeld, niet machinaal gecontroleerd of bewezen.
- **Nog geen cryptografische audit door derden.** Zie [assurance](assurance.md).
- **Geen bescherming tegen een gecompromitteerd besturingssysteem**, en geen bescherming tegen code die tijdens een cryptografische bewerking in het proces wordt geïnjecteerd. Op niveau E geen bescherming tegen offline-aanval op de PIN.
- **Geen forward secrecy voor kluisinhoud.** De kluissleutel is naar ontwerp langlevend; efemeriteit per sessie geldt alleen voor overdrachtsessies.
- **Geen deniable encryption en geen verborgen volume.** Er is één kluis en die is wat hij zegt te zijn.
- **Geen Autofill van verificatiecodes.** Password Autofill vult alleen login-gebruikersnamen en -wachtwoorden in;
  eenmalige codes blijven in de ingebouwde authenticator.
- **Geen SSH-agent op iOS of Android.** Die platforms slaan SSH-sleutelitems op maar draaien de agent niet; de
  SSH-agent wordt alleen op macOS en Windows uitgebracht.

---

## 8. Provenance

Afgeleid van het uitgebrachte cryptografische gedrag van 2.0 tot en met 2.4.1 zoals beschreven in
[M0](milestones/m0-foundation.md#36-verpakking),
[M1](milestones/m1-secret-safe-vault.md#35-releasekwaliteit-werk),
[M2](milestones/m2-hardware-root-of-trust.md),
[M3](milestones/m3-encrypted-data-store.md), en
[M4](milestones/m4-zero-trust-transfer.md), met
[M7](milestones/m7-passkeys.md) voor de passkey-signatuursuite, en de uitgebrachte 2.3.4- en
2.3.8-functies (Password Autofill, kluisitemtypen en SSH-agentondertekening). API-keuzes per platform, namen van keystore-items, wire-layouts en exacte kostenparameters worden achtergehouden onder het [disclosuremodel](documentation-set.md#openbaarmakingsmodel).
