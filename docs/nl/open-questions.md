# Openstaande vragen en bekende beperkingen

Beslissingen die in het gepubliceerde ontwerp nog open zijn, en de beperkingen van het geleverde product die gebruikers en integrators moeten kennen. Niets hier verhindert het lezen van de mijlpalen.

| | |
|---|---|
| | | | **Document status** | Public |
| **Van toepassing op** | 2.0 tot en met 2.3.5 (geleverd); openstaande beslissingen betreffen 2.4.0 tot en met 2.6.0 |
| **Gebruik samen met** | [assurance](assurance.md) en het [dreigingsmodel](threat-model.md) |

---

## 1. Openstaande scope-beslissingen

| # | Vraag | Waarom het ertoe doet | Huidige neiging |
|---|----------|----------------|-----------------|
| Q1 | Leeft een passkey in een eigen opslag, of gekoppeld aan een accountvermelding? | Een schema-beslissing is duur om terug te draaien en beïnvloedt back-up en samenvoeging. | Een aparte passkey-opslag, een passkey-lijst in de back-up-payload, en een optionele niet-geheime koppeling naar een accountvermelding. Passkeys aan accountvermeldingen koppelen conflicteert met de invariant van één recordtype per opslag. |
| Q2 | Welke platforms vallen binnen de scope voor de eerste passkey-release? | Het werk voor integratie met het besturingssysteem verschilt sterk per platform. | Eerst Windows en macOS; daarna mobiel; Linux alleen via een optionele lokale brug, en pas zodra het platform dit levert. |
| Q3 | Valt een hardware-ondersteunde sleutelbackend binnen de scope voor Linux? | Zonder een dergelijke backend dekt de claim "hardware-sealed key" alleen Windows, macOS, iOS, visionOS en Android. | Onbeslist. Tot die tijd zou een Linux-build vertrouwen op OS-beveiligde opslag en dat ook zo vermelden. |
| Q4 | Hoe herstelt een gebruiker een vergeten PIN op een machine zonder OS-gebaar en zonder hardware-sealed PIN-kopie? | Die gebruikers hebben momenteel geen resetpad. | Een peer-ondersteund herstelpad is een optie; het alternatief is om duidelijk te stellen dat herstel niet beschikbaar is. |
| Q5 | Hebben accountrecords een stabiele identificatie nodig? | Kaarten, authenticator-items, crypto-records en passkeys hebben al hun eigen identificaties. Accounts worden nog steeds aangesproken via categorie en titel. | Uitgesteld tot een functie cross-record-koppelingen of fijnmaziger conflictbehandeling nodig heeft. |
| Q6 | Worden de lokale brug en browserextensie ooit gebouwd voor passkeys? | Het voegt een loopback-service en onderhoud per browser toe. | Alleen als terugvaloptie als de platform-authenticator een ondersteunde browser of OS niet kan afdekken. |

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
| De apparaatvergrendelings-PIN is geen overdrachtsreferentie | Delen gebruikt een per-sessie-PIN die op het verzendende apparaat wordt getoond. Een ontvanger heeft nooit de apparaat-PIN van de verzender nodig. |

---

## 3. Compatibiliteits- en upgraderegels

- **Oudere clients negeren nieuwere recordlijsten.** Een build die ouder is dan een recordtype voegt samen wat het begrijpt en laat de rest ongemoeid. Gebruikers moeten elk gekoppeld apparaat upgraden voordat ze vertrouwen op een nieuw recordtype.
- **Verouderde back-up-containers worden geweigerd, niet gelezen.** Eerdere formaten voldeden niet aan de huidige vertrouwelijkheidslat; een lezer behouden zou die zwakte bereikbaar houden.
- **Protocolversies zijn afgeschermd.** Een peer die het huidige overdrachtsprotocol niet aankondigt, wordt geweigerd voordat er verbinding wordt gemaakt. Er is geen downgradepad.
- **Een corrupte of niet te openen kluis maakt nooit een nieuwe sleutel aan.** De app blijft vergrendeld en biedt in plaats daarvan een expliciete, bevestigde reset aan.
- **Kluiscijfertekst is stabiel over upgrades heen.** Een wijziging in sleutelbewaring herschrijft het wrap-record, niet de kluisinhoud.

---

## 4. Hoe je een beveiligingsclaim hier leest

Claims in deze documenten gaan over **data in rust en netwerktransport**. Wanneer een document zegt dat de sleutel hardware-sealed is, betekent dat dat een aanvaller die de schijf of de app-data-map kopieert deze niet kan uitpakken zonder het gebaar van de gebruiker. Het betekent niet dat het draaiende proces immuun is voor inspectie, en het dekt geen gecompromitteerd besturingssysteem.

Waar een beperking hierboven van toepassing is op een claim, wint de beperking. Meld documentatie die met deze sectie in tegenspraak is in plaats van de sterkere lezing aan te nemen.
