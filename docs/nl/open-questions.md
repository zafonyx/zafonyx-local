# Openstaande vragen en bekende beperkingen

Beslissingen die in het gepubliceerde ontwerp nog open zijn, en de beperkingen van het geleverde product die gebruikers en integrators moeten kennen. Niets hier verhindert het lezen van de mijlpalen.

| | |
|---|---|
| **Document status** | Public |
| **Van toepassing op** | 2.0 tot en met 2.4.1 (geleverd); openstaande beslissingen betreffen 2.5.0 |
| **Gebruik samen met** | [assurance](assurance.md) en het [dreigingsmodel](threat-model.md) |

---

## 1. Openstaande scope-beslissingen

| # | Vraag | Waarom het ertoe doet | Huidige neiging |
|---|----------|----------------|-----------------|
| Q3 | Valt een hardware-ondersteunde sleutelbackend binnen de scope voor Linux? | Zonder een dergelijke backend dekt de claim "hardware-sealed key" alleen Windows, macOS, iOS en Android. | Onbeslist. Tot die tijd zou een Linux-build vertrouwen op OS-beveiligde opslag en dat ook zo vermelden. |
| Q4 | Hoe herstelt een gebruiker een vergeten PIN op een machine zonder OS-gebaar en zonder hardware-sealed PIN-kopie? | Die gebruikers hebben momenteel geen resetpad. | Een peer-ondersteund herstelpad is een optie; het alternatief is om duidelijk te stellen dat herstel niet beschikbaar is. |
| Q5 | Hebben accountrecords een stabiele identificatie nodig? | Kaarten, authenticator-items, crypto-records en passkeys hebben al hun eigen identificaties. Accounts worden nog steeds aangesproken via categorie en titel. | Uitgesteld tot een functie cross-record-koppelingen of fijnmaziger conflictbehandeling nodig heeft. |

De eerdere passkey-vragen zijn beslecht door de release van 2.4.0: een passkey leeft in een eigen opslag
met een optionele niet-geheime koppeling naar een accountitem; de platform-authenticatorintegratie dekt
Windows 11 22H2+, macOS 14+, iOS/iPadOS 17+ en Android 14+; en een lokale WebAuthn-daemon en
browserextensie zijn niet gebouwd — de credential-provider van het besturingssysteem is het enige pad.

---

## 2. Bekende beperkingen

| Beperking | Wat het in de praktijk betekent |
|------------|---------------------------|
| Geen hardware-sealed sleutel op Linux (gepland) | Linux wordt nog niet ondersteund. Wanneer het wordt geleverd, wordt de kluissleutel alleen beschermd door OS-beveiligde opslag, dus een gekopieerde app-data-map zal daar voor dezelfde gebruiker niet onbruikbaar zijn, anders dan op de hardware-ondersteunde platforms. |
| Alleen PIN-wrap kan offline worden aangevallen | Wordt alleen gebruikt op apparaten zonder beveiligingshardware. Een korte PIN is zwak onder een offline-aanval; het installatiescherm vermeldt dit. |
| Een live, reeds gecompromitteerd proces valt buiten de scope | Hardware-wrapping beschermt offline kopieën en geheugen in rust. Het verslaat geen code-injectie of hooking tijdens een cryptografische bewerking. |
| De entropie van de back-up-wachtwoordzin is de verantwoordelijkheid van de gebruiker | Alleen een minimale lengte wordt afgedwongen. Een zwakke wachtwoordzin verzwakt de container ongeacht de KDF. |
| Geen herstel voor een verloren back-up-wachtwoordzin | Naar ontwerp. Er is geen escrow, geen server en geen achterdeur. |
| Een host op hetzelfde netwerk kan een koppelvenster uitputten met nepverzoeken | Beschikbaarheidshinder terwijl een koppelcode wordt getoond; geen effect op vertrouwelijkheid. |
| Stil ondertekenen is naar ontwerp onmogelijk | Passkey-assertions vereisen een gebruikersaanwezigheidsgebaar, dus een achtergrondproces kan niet namens de gebruiker een assertion doen. |
| Passkey-provider heeft een OS-ondergrens | Platform-authenticatorintegratie vereist Windows 11 22H2, macOS 14, iOS/iPadOS 17 of Android 14. Oudere Android- en Windows 10-builds slaan passkeys nog steeds op en synchroniseren ze, zonder als provider te fungeren; de geplande Linux-build slaat ze alleen op en synchroniseert ze. |
| Browserdekking voor passkeys verschilt | Op macOS maken Safari nieuwe passkeys aan; Chrome kan al opgeslagen passkeys gebruiken; Edge en Firefox kunnen geen nieuwe passkeys aanmaken. Op Windows 11 22H2+ kunnen Chrome en Edge passkeys aanmaken en gebruiken; andere browsers worden niet vermeld. Op Android 14+ kunnen apps en Chrome passkeys aanmaken en gebruiken; andere browsers worden niet vermeld. |
| Dekking van Password Autofill verschilt | Op Apple werkt browserinvulling alleen in Safari; andere browsers worden nog niet ondersteund. Op Android is Chrome de geteste browser en kunnen gebonden apps worden aangeboden; andere browsers worden niet vermeld. Op Windows zit webformulier-Autofill niet in deze build omdat de browserextensie nog niet is uitgebracht; gebruik vandaag in-app auto-type. Autofill van verificatiecodes is niet inbegrepen. |
| SSH-agent draait alleen op desktop | De SSH-agent wordt uitgebracht op macOS en Windows. iOS en Android slaan SSH-sleutelitems op maar draaien de agent niet. |
| Verlies van een hardwaregebonden sleutel kan een apparaat stranden | Als Windows Hello wordt verwijderd, de TPM wordt gewist of het profiel wordt verplaatst, kan de kluis op die pc mogelijk niet worden geopend; herstel uit een geëxporteerde back-up of synchroniseer vanaf een ander apparaat. Er is geen herstel door de leverancier. |
| Passkey-attestation is `none` | Registratie bewijst niet welke authenticator de referentie heeft aangemaakt; een relying party die attestation vereist, wordt niet ondersteund. |
| De apparaatvergrendelings-PIN is geen overdrachtsreferentie | Delen gebruikt een per-sessie-PIN die op het verzendende apparaat wordt getoond. Een ontvanger heeft nooit de apparaat-PIN van de verzender nodig. |

---

## 3. Compatibiliteits- en upgraderegels

- **Oudere clients negeren nieuwere recordlijsten.** Een build die ouder is dan een recordtype voegt samen wat het begrijpt en laat de rest ongemoeid. Gebruikers moeten elk gekoppeld apparaat upgraden voordat ze vertrouwen op een nieuw recordtype.
- **Passkeys bereiken alleen een peer op 2.4.0 of later.** Een afzender laat passkeys weg voor een oudere peer, die nog steeds wachtwoorden en authenticatoritems ontvangt en deze blijft synchroniseren.
- **Kluisitemtypen bereiken een peer op 2.3.8 of later.** Een build die ouder is dan itemtypen behoudt een onbekend type van een nieuwere peer en behandelt het nooit als login; upgrade gekoppelde apparaten voordat je vertrouwt op SSH-sleutel-, API-sleutel- of sleutelpaaritems.
- **Verouderde back-up-containers worden geweigerd, niet gelezen.** Eerdere formaten voldeden niet aan de huidige vertrouwelijkheidslat; een lezer behouden zou die zwakte bereikbaar houden.
- **Protocolversies zijn afgeschermd.** Een peer die het huidige overdrachtsprotocol niet aankondigt, wordt geweigerd voordat er verbinding wordt gemaakt. Er is geen downgradepad.
- **Een corrupte of niet te openen kluis maakt nooit een nieuwe sleutel aan.** De app blijft vergrendeld en biedt in plaats daarvan een expliciete, bevestigde reset aan.
- **Kluiscijfertekst is stabiel over upgrades heen.** Een wijziging in sleutelbewaring herschrijft het wrap-record, niet de kluisinhoud.

---

## 4. Hoe je een beveiligingsclaim hier leest

Claims in deze documenten gaan over **data in rust en netwerktransport**. Wanneer een document zegt dat de sleutel hardware-sealed is, betekent dat dat een aanvaller die de schijf of de app-data-map kopieert deze niet kan uitpakken zonder het gebaar van de gebruiker. Het betekent niet dat het draaiende proces immuun is voor inspectie, en het dekt geen gecompromitteerd besturingssysteem.

Waar een beperking hierboven van toepassing is op een claim, wint de beperking. Meld documentatie die met deze sectie in tegenspraak is in plaats van de sterkere lezing aan te nemen.
