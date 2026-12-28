# M7 — Passkeys

| | |
|---|---|
| **Release** | 2.4.0 |
| **Status** | Shipped |
| **Afhankelijk van** | M2 (hardware-aanwezigheid), M3 (versleutelde relationele opslag), M4 (verzegelde back-up en samenvoeging) |
| **Ontsluit** | — |
| **Thema** | WebAuthn-referenties opslaan en fungeren als platform-authenticator |

---

## 1. Doel

Passkeys in de kluis opslaan en Zafonyx Local als platform-authenticator aanbieden, zodat een browser of
native app een passkey kan aanmaken en gebruiken zonder browserextensie.

Uitgebracht in 2.4.0. Op een platform met een systeemprovider leidt het besturingssysteem een
WebAuthn-verzoek door naar Zafonyx Local, wordt de referentie aangemaakt of wordt een assertion
ondertekend vanuit de versleutelde kluis, en keert het resultaat terug naar de relying party. Een
platform zonder provider slaat passkeys nog steeds op en synchroniseert ze; het maakt geen passkeys aan
en logt niet in bij een site.

---

## 2. Probleem

Vóór 2.4.0 sloeg de kluis wachtwoorden, authenticatorcodes en itemtypen op, maar geen
WebAuthn-referenties. Naarmate diensten overstappen op passkeys, wordt een wachtwoordmanager die er
geen kan bewaren een gedeeltelijk overzicht van de accounts van een gebruiker.

Een passkey is geen wachtwoord of authenticator-seed:

| Eigenschap | Wachtwoord / eenmalige code | Passkey |
|----------|--------------------------|---------|
| Geheim | Symmetrisch geheim of seed | Asymmetrische privésleutel |
| Verificatie | Server vergelijkt of leidt een code af | Relying party verifieert een handtekening over een challenge |
| Identiteit | Dienst plus gebruikersnaam | Relying-party-identificatie plus referentie en user handle |
| Teller | Geen | Optionele handtekeningteller |
| Gebruikersaanwezigheid | App-ontgrendeling | Platformgebaar op het moment van de assertion |

Passkeys vereisen ook een integratie met het besturingssysteem. Een implementatie die alleen op
Flutter draait, kan op zichzelf geen platform-authenticator zijn.

---

## 3. Ontwerp

### 3.1 Fundament (gedaan in eerdere mijlpalen)

- Cross-platform Flutter-app met een lokale versleutelde kluis.
- Door hardware omhulde kluissleutel, vrijgegeven door een gebruikersgebaar (M2).
- Versleutelde relationele opslag (M3).
- Verzegelde back-upcontainer en geauthenticeerde lokale overdracht (M4).

### 3.2 Opslag van referenties

Een passkey is een eigen recordtype in een eigen opslag binnen de versleutelde relationele opslag. Een
optionele niet-geheime koppeling verbindt een passkey met een accountitem, zodat een opgeslagen passkey
op het bijbehorende kluisitem verschijnt.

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

### 3.3 Platform-authenticator

| Platform | Provider |
|----------|----------|
| Windows | Windows-passkeyprovider op Windows 11 22H2 of later: schakel de Windows-passkeyprovider in de app in onder Instellingen → Privacy, schakel daarna Zafonyx Local in in Windows-instellingen → Accounts → Passkeys → Geavanceerde opties en bevestig met Windows Hello. Chrome en Edge kunnen passkeys aanmaken en gebruiken; elke aanmaak of aanmelding vraagt om te ontgrendelen met Windows Hello of de PIN. Windows 10 slaat passkeys op en synchroniseert ze zonder als provider te fungeren |
| macOS | Systeem-credential-provider op macOS 14 of later, ingeschakeld in Systeeminstellingen → Algemeen → Automatisch invullen en wachtwoorden. Safari kan nieuwe passkeys aanmaken; Chrome kan al opgeslagen passkeys gebruiken. Touch ID of de apparaatcode ontgrendelt een verzoek |
| iOS / iPadOS | Systeem-credential-provider op iOS/iPadOS 17 of later, ingeschakeld in Instellingen → Algemeen → Automatisch invullen en wachtwoorden. Browsers gebruiken het systeemsheet, zodat Zafonyx Local daar kan worden gekozen. Face ID, Touch ID of de apparaatcode ontgrendelt een verzoek |
| Android | Credential-provider op Android 14 of later; Zafonyx Local kan worden gekozen als credential-provider voor apps en Chrome. Oudere Android-versies slaan passkeys op en synchroniseren ze zonder als provider te fungeren |

Er wordt geen platform-authenticatorintegratie geclaimd voor Linux (gepland) of visionOS. Op Linux
worden passkeys alleen opgeslagen en gesynchroniseerd.

**Standaardisatiewerk:** WebAuthn Level 2 of later, COSE-sleutelcodering, CBOR en ES256 over
P-256-sleutels, met onderhouden bibliotheken in plaats van handgeschreven primitieven. Registratie
gebruikt `none`-attestation; packed-attestation is niet geïmplementeerd.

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

Passkeys reizen mee in dezelfde verzegelde back-upcontainer als accounts en authenticatoritems —
lokale synchronisatie, eenmalige deling en bestandsexport dragen ze allemaal — opnieuw versleuteld
onder de doelsleutel. Een herstelde passkey wordt op het ontvangende apparaat gekoppeld aan het
bijbehorende accountitem.

Een apparaat met 2.4.0 of later ontvangt passkeys; een oudere build synchroniseert nog steeds
wachtwoorden en authenticatoritems.

### 3.6 Import en begeleid opnieuw registreren

- **Systeemimport:** op Apple laat iOS 26 of macOS 26 je exporteren van de Passwords-app naar
  Zafonyx Local, waarbij wachtwoorden, verificatiecodes en passkeys samen meekomen. Op Android 14
  of later importeer je vanuit Google Password Manager.
- **Bestandsimport:** Apple Passwords (alleen Apple-apparaten), 1Password, Bitwarden, Chrome / Edge en
  LastPass. Wachtwoorden en verificatiecodes belanden in een categorie die naar de leverancier is
  vernoemd. Een exportbestand is niet versleuteld en moet na het importeren worden verwijderd.
- Begeleid opnieuw registreren zet sites in een wachtrij zodat een nieuwe passkey kan worden
  aangemaakt met Zafonyx Local geselecteerd. Het bevat geen privésleutelmateriaal; de gebruiker maakt
  op elke site de nieuwe passkey aan en verwijdert de oude kopie pas nadat de nieuwe is opgeslagen.

### 3.7 Lokale daemon en browserextensie (niet gebouwd)

Een lokale WebAuthn-daemon en een begeleidende browserextensie zijn als architectuur verworpen. De
credential-provider van het besturingssysteem is het enige passkeypad; er wordt geen
loopback-WebAuthn-service of browserextensie geleverd of gepland.

---

## 4. Beslissingen en verworpen alternatieven

| Beslissing | Waarom |
|----------|-----|
| Systeem-platform-authenticator, niet extensie-eerst | Native ervaring, geen installatie per browser, door het OS bemiddelde gebruikersaanwezigheid |
| Privésleutel versleuteld onder de kluissleutel | Hetzelfde at-rest-model als wachtwoorden en authenticator-seeds |
| Alleen ondertekenen na een OS-gebaar | Een platform-authenticator mag niet attesteren zonder gebruikersaanwezigheid |
| Aparte passkey-opslag met een optionele koppeling naar een accountitem | Komt overeen met de invariant van één recordtype per opslag terwijl een passkey zichtbaar blijft op het kluisitem ervan |
| Passkeys reizen door de bestaande verzegelde container | Geen nieuw transport; opnieuw versleutelen op identificatie |
| Alleen platformproviders, geen lokale brug | Geen loopback-service en geen onderhoud per browser; de OS-provider is de beveiligingsgrens |
| `none`-attestation | Er wordt geen attestationsleutel of -certificaat uitgegeven; een relying party die attestation vereist, valt buiten scope |

Verworpen: een product dat alleen uit een extensie bestaat, een privésleutel als platte tekst,
ondertekenen zonder gebruikersaanwezigheid, een aparte clouddienst voor passkey-synchronisatie, en
een lokale WebAuthn-daemon.

---

## 5. Componenten

| Verantwoordelijkheid | Rol |
|---------------|------|
| Passkey-records | Velden, koppelingssleutels, samenvoeging, back-up-lijst |
| Integratie met versleutelde opslag | Nieuwe recordset, schema-upgrade, opnieuw versleutelen bij herstel, samenvoegen op identificatie |
| WebAuthn-engine | Afhandeling van challenges, COSE- en CBOR-codering, ES256-sleutelgeneratie, ondertekenen van assertions |
| Platformproviders | Integratie met de OS-credential-provider voor Windows, macOS, iOS/iPadOS en Android |
| Import en migratie | Systeem- en leveranciersbestandsimport, wachtrij voor begeleid opnieuw registreren |
| Back-up en overdracht | Passkey-lijst in synchronisatie, deling en export; opnieuw versleutelen bij herstel |
| UI | Passkey-weergave op het bijbehorende kluisitem, import- en herregistratieschermen |

---

## 6. Security properties

- [x] Een passkey kan worden aangemaakt vanuit een browser of native app via de OS-prompt, met de app als provider, op Windows 11 22H2+, macOS 14+, iOS/iPadOS 17+ en Android 14+.
- [x] De privésleutel is ciphertext in rust en alleen platte tekst tijdens het ondertekenen.
- [x] Een assertion vereist een gebaar van gebruikersaanwezigheid; er is geen pad voor stilzwijgend ondertekenen.
- [x] Koppeling van relying-party en user handle voorkomt dat een referentie voor een andere dienst wordt gebruikt.
- [x] De handtekeningteller wordt bijgewerkt na een assertion en overleeft back-up en samenvoeging.
- [x] Een passkey doorloopt de verzegelde back-upcontainer en lokale overdracht met herversleuteling.
- [x] Een platform zonder provider slaat passkeys op en synchroniseert ze zonder aanmaken of aanmelden aan te bieden.
- [x] Er is geen browserextensie nodig voor het primaire pad.

---

## 7. Risico's en resterende hiaten

| Risico | Status |
|------|--------|
| OS-authenticator-API's verschillen per platform en vereisen providerregistratie | Per platform uitgebracht; de interface naar de app blijft smal |
| Geen platform-authenticatorintegratie op Linux (gepland) of visionOS | Bekende kloof; op geen van beide wordt platform-authenticatorintegratie geclaimd, en Linux slaat passkeys alleen op en synchroniseert ze |
| Attestation is `none` | Geaccepteerd; een relying party die attestation vereist, wordt niet ondersteund |
| Passkeys zijn waardevol en moeilijk te back-uppen | Vanaf dag één opgenomen in de verzegelde back-up en overdracht |
| Ondertekenen vereist een ontgrendelde kluis | Aanwezigheidspoort vóór ondertekenen; de kluissleutel wordt nooit in een langlevende buffer met platte tekst gehouden |
| Oudere builds ontvangen geen passkeys bij een overdracht | Een apparaat met 2.4.0 of later ontvangt passkeys; een oudere build synchroniseert nog steeds wachtwoorden en authenticatoritems |
| Browserdekking verschilt per platform | Per platform gedocumenteerd in §3.3; Chrome op macOS gebruikt opgeslagen passkeys, Safari maakt nieuwe passkeys aan |

---

## 8. Provenance

Afgeleid van het uitgebrachte gedrag van de release 2.4.0 en de openbare releasegeschiedenis. Platform-API-oppervlakken, bundle-identificaties en bronlocaties worden achtergehouden onder het openbaarmakingsmodel in de [index](../documentation-set.md).
