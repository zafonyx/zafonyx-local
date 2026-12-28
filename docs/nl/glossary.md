# Woordenlijst

Elke term die in deze documenten wordt gebruikt, één keer gedefinieerd, met de plek waar deze volledig wordt uitgelegd.

| | |
|---|---|
| **Document status** | Public |
| **Van toepassing op** | Alle documenten in deze repository |

---

## Sleutels en cryptografie

**Kluissleutel** — De enkele 32-byte symmetrische sleutel die de inhoud van de kluis beschermt. Deze verlaat nooit het
apparaat en wordt nooit onverpakt opgeslagen. [Cryptografie §1](cryptography.md#1-sleutelhiërarchie)

**Verpakkingssleutel** — Een sleutel die is opgeslagen in een beveiligingschip van het apparaat of de OS-keystore en die niet kan worden
geëxporteerd. Deze versleutelt (verpakt) de kluissleutel, zodat de kluissleutel niet in leesbare vorm hoeft te rusten.
[M2](milestones/m2-hardware-root-of-trust.md)

**Verpakkingsrecord** — De enige duurzame kopie van de kluissleutel: de verpakte sleutel, plus welke bewaringslaag
deze heeft geproduceerd. Zonder de verpakkingssleutel nutteloos.

**Hardware-verzegeld** — Verpakt door een sleutel die een beveiligingschip niet kan verlaten en die alleen vrijkomt na aanwezigheid van de gebruiker. Geldt
alleen voor Windows, macOS, iOS en Android. Linux is gepland; web wordt niet ondersteund.
[Cryptografie §3](cryptography.md#3-bewaringsniveaus-voor-sleutels)

**Verzegeld** — Authenticated-encrypted onder een sleutel die alleen de bedoelde partij kan afleiden. Gebruikt voor
geheimen en containers, niet voor het beschrijven van een apparaat.

**Inhoudssleutel** — Een willekeurige sleutel, één keer per back-upcontainer gebruikt, die de
ciphertext van elk record binnen het document verpakt. Na gebruik gewist.

**Databasesleutel** — Een sleutel die uitsluitend uit de kluissleutel is afgeleid om de versleutelde relationele opslag te openen.
Het is niet de kluissleutel. [M3 §3.1](milestones/m3-encrypted-data-store.md#35-fout-en-reset)

**Doelafgeleide sleutel** — Elke sleutel die uit de kluissleutel is afgeleid voor precies één gebruik, zodat blootstelling ervan
de kluissleutel niet blootstelt.

**Beschermde sessie** — De native sessie, beschikbaar op chip-ondersteunde platforms, die
de vrijgegeven kluissleutel vasthoudt en bewerkingen uitvoert, zodat er geen langlevende plaintext-sleutel in de app aanwezig is.

**KDF (key derivation function)** — Een bewust langzame functie die een wachtwoordzin omzet in een sleutel.
Dit product gebruikt een geheugenharde variant voor back-ups. [Cryptografie §2](cryptography.md#2-primitieven)

**Nonce** — Een willekeurige waarde die één keer per versleuteling wordt gebruikt. Hergebruik onder dezelfde sleutel is catastrofaal voor
authenticated encryption, dus elke versleuteling krijgt een nieuwe.

**Authenticated encryption** — Versleuteling die ook manipulatie detecteert, zodat een gewijzigde ciphertext wordt
geweigerd in plaats van ontsleuteld tot onzin.

**CSPRNG** — De cryptografisch veilige randomgenerator van het besturingssysteem; de enige bron van
sleutelmateriaal, nonces, tokens en sessie-PIN's hier.

---

## Bewaring en toegang

**Bewaringslaag** — Het gerangschikte capaciteitsniveau dat een apparaat bereikt voor het vasthouden van de kluissleutel, van een
chip-ondersteunde aanwezigheidspoort tot een applicatie-PIN-verpakking. Een apparaat gebruikt de hoogste laag die het kan
voldoen. [Cryptografie §3](cryptography.md#3-bewaringsniveaus-voor-sleutels)

**Gebruikersaanwezigheid** — Bewijs dat er een mens bij het apparaat is: een biometrie, een apparaatreferentie of een
PIN die in een chip wordt geverifieerd. Vereist om de kluissleutel vrij te geven; een achtergrondproces kan dit niet
leveren. [Cryptografie §1](cryptography.md#1-sleutelhiërarchie)

**Applicatie-PIN** — Een apparaatreferentie die wordt gebruikt om de app te ontgrendelen. Nooit verzonden, nooit gebruikt als
overdrachtsreferentie, nooit in leesbare vorm opgeslagen.

**Apparaatreferentie** — Een biometrie of vergrendelingsreferentie die eigendom is van het besturingssysteem, los van
de applicatie-PIN.

---

## Records en opslag

**Recordtype** — Een klasse van opgeslagen items met een eigen opslag en een eigen back-upsleutel: login-items,
authenticator-items, passkeys, bankkaarten (gepland), crypto-records (gepland). Recordtypen delen nooit
een lijst.
[M5 §3.1](milestones/m5-wallet-bank-cards.md#37-securities-pagina)

**Kluisitemtype** — Een van de soorten items die in de kluis worden opgeslagen: login, SSH-sleutel, API-sleutel of
openbaar/privaat sleutelpaar. Elk type heeft een eigen veldset en limiet voor geheimgrootte; alleen login-items
worden aangeboden door Password Autofill en snel zoeken. Een onbekend type van een nieuwere build blijft behouden
en wordt nooit als login behandeld.

**SSH-agent** — De optionele functie op macOS en Windows die SSH-challenges ondertekent met SSH-privésleutels
die in de kluis staan. Elk verzoek vraagt om goedkeuring; optionele host-doelen beperken welke servers
een sleutel ontvangen; de sleutel wordt alleen gebruikt om te ondertekenen en daarna uit het werkgeheugen gewist. iOS en
Android slaan SSH-sleutelitems op maar draaien de agent niet.

**Password Autofill** — De platformfunctie die opgeslagen login-gebruikersnamen en -wachtwoorden aanbiedt aan
apps en browsers via de systeem-Autofill-provider, zonder het klembord. Beschikbaar op Apple
(Safari en apps die systeem-Autofill gebruiken) en Android (Chrome getest en gebonden apps). Alleen login-items
met een overeenkomende site, of een gebonden Android-app, worden aangeboden; Autofill van verificatiecodes is
niet inbegrepen. Op Windows slaan items de gebruikersnaam en kale hosts op voor een browserextensie die
nog niet is uitgebracht; in-app auto-type is in plaats daarvan beschikbaar.

**Autofill-kopie** — Op Apple-platforms de verzegelde kopie op het apparaat van login-velden die de systeem-
Autofill-extensie leest na gebruikersaanwezigheid. Gewist wanneer de kluis vergrendelt of Autofill wordt
uitgeschakeld.

**Passkey** — Een WebAuthn-referentie die is opgeslagen in een eigen recordset binnen de versleutelde kluis. De
privésleutel is ciphertext en komt alleen vrij om te ondertekenen na een gebaar van gebruikersaanwezigheid; een
optionele niet-geheime koppeling verbindt deze met een login-item. [M7](milestones/m7-passkeys.md)

**Accountopslag** — Het oorspronkelijke model van categorie naar items met login-items. Het bevat niets
anders en is geen accountsysteem; het product heeft geen aanmelding of extern account.

**Versleutelde relationele opslag** — De enkele versleutelde database die opslag van hele documenten verving,
waardoor schrijfacties per record en door de opslag afgedwongen beperkingen mogelijk werden.
[M3](milestones/m3-encrypted-data-store.md)

**Metadata** — Categorienamen, titels, notities, aantallen. Vertrouwelijk; verzegeld binnen een back-up of een
overdrachtspayload alsof het een geheim is. [Dreigingsmodel §1](threat-model.md#5-restrisico)

**Wisbare buffer** — Een bytebuffer die op nul kan worden gezet, gebruikt voor elk ontsleuteld geheim in plaats van
een onveranderlijke string, en de reden dat een geheim niet hoeft te overleven tot garbage collection of een crash
dump. [M1 §3.2](milestones/m1-secret-safe-vault.md#35-releasekwaliteit-werk)

---

## Back-up en overdracht

**Container** — Het enkele back-upformaat: een geversioneerde header plus één authenticated ciphertext
over het hele document. Zowel voor bestandsback-up als LAN-overdracht gebruikt.
[M4 §3.1](milestones/m4-zero-trust-transfer.md#35-gebruikersinterface)

**Koppelingstoken** — Data met hoge entropie die buiten de band worden uitgewisseld om een overdracht te autoriseren. Nooit
over het netwerk verzonden, zodat het niet tijdens transport kan worden onderschept.

**Sessie-PIN** — Een PIN met lage entropie die per share wordt gegenereerd en op het verzendende apparaat wordt getoond. Deze
bewijst dat de ontvanger het scherm van de verzender kan zien; draagt nooit bij aan sessiesleutels.

**Eenrichtingsdeling** — Een share waarbij de ontvanger alleen kan ophalen. Afgedwongen doordat de verzender het
schrijfpad voor de hele sessie weigert, niet door het gedrag van de ontvanger.

**Geen stille downgrade** — Een oude peer weigeren in plaats van deze een zwakker protocol te bieden. Er is
geen terugvalpad.

**Eenmalige levering** — Een overdrachtspayload wordt één keer geserveerd en daarna niet meer aangeboden.

**Samenvoegen** — Ontvangen records combineren in een lokale kluis: dezelfde identifier behoudt de nieuwere update,
een onbekende identifier wordt toegevoegd en een onbekend recordtype blijft onaangeroerd.

---

## Assurance

**Claim-identifier** — Een stabiel label zoals `CRY-04` of `THR-09`, één keer gedefinieerd en citeerbaar vanuit
een vragenlijst of een reviewnotitie. [Assurance §7](assurance.md#7-traceerbaarheid)

**Beveiligingseigenschap** — Een uitspraak over gedrag dat van buiten de
implementatie kan worden gecontroleerd, inclusief de negatieve gevallen.

**Restrisico** — Blootstelling die na het ontwerp overblijft en die geregistreerd wordt geaccepteerd in plaats van
impliciet gelaten. [Dreigingsmodel §5](threat-model.md#5-restrisico)

**Openbaarmakingsmodel** — De regelset voor wat deze documenten publiceren en wat ze achterhouden, en
waarom. [documentation-set.md](documentation-set.md#openbaarmakingsmodel)
