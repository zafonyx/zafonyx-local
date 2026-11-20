# M2 — Hardware-root of trust

| | |
|---|---|
| **Release** | 2.2.7 |
| **Status** | Shipped op Windows, macOS, iOS, visionOS en Android; Linux is gepland en web wordt niet ondersteund |
| **Afhankelijk van** | M0, M1 |
| **Ontsluit** | M4 (afleiding van databasesleutel), M7 (platformaanwezigheid) |
| **Thema** | De kluissleutel is onbruikbaar voor een proces van dezelfde gebruiker zonder gebruikersaanwezigheid |

---

## 1. Doel

Vóór M2 rustte de kluissleutel in platformveilige opslag. Dat beschermt tegen een andere gebruiker of een andere machine, maar niet tegen een proces dat al draait als de ingelogde gebruiker. M2 verandert waar de sleutel rust en wat er nodig is om hem vrij te geven:

- De kluissleutel wordt verpakt door een sleutel die **niet kan worden geëxporteerd** uit de beveiligingshardware of de OS-sleutelopslag van het apparaat.
- Het vrijgeven ervan vereist **gebruikersaanwezigheid** één keer per start van de applicatie.
- Een gekopieerde app-gegevensmap is nutteloos op een platform met hardwareondersteuning.

De kluiscijfertekst verandert niet. De kluissleutel is nog steeds 32 bytes en het coderingsformaat per geheim is ongewijzigd.

---

## 2. Probleem

Veilige opslag beschermt alleen het bestand, niet de sleutel:

| Situatie | Vóór M2 |
|-----------|-----------|
| Een andere gebruiker op dezelfde machine | Beschermd |
| De app-gegevensmap gekopieerd naar een andere machine | Beschermd |
| Malware die draait als de ingelogde gebruiker | **De sleutel is leesbaar zonder enige prompt** |
| Een vergrendelscherm of een biometrische schakelaar | **Geen effect — de aanvaller opent de UI nooit** |

De laatste twee rijen zijn de reden dat M2 bestaat. Een gebruikersgerichte vergrendeling is geen sleutelgrens: alles wat de veilige-opslagvermelding kan lezen als de ingelogde gebruiker, kan de kluis ontsleutelen zonder ooit een prompt te tonen.

**Vereiste:** een proces dat draait als de ingelogde gebruiker mag de kluissleutel niet van schijf kunnen verkrijgen zonder dat de gebruiker aanwezig is.

---

## 3. Ontwerp

### 3.1 Principe

De sleutel wordt verpakt, niet opgeslagen. De ontsleutelingssleutel leeft binnen een beveiligingsgrens die de applicatie niet kan uitlezen, en de bewerking die ontsleutelt wordt gegated door een gebruikersgebaar of een apparaatreferentie.

Drie eigenschappen volgen:

1. **Niet-exporteerbare verpakking.** De verpakkingssleutel bestaat nooit in een vorm die van het apparaat kan worden gekopieerd.
2. **Aanwezigheidsgegate vrijgave.** Ontsleutelen vereist biometrische goedkeuring, goedkeuring via apparaatreferentie of apparaat-PIN — niet slechts een bestandslezing.
3. **Stabiele cijfertekst.** Het veranderen van hoe de sleutel wordt verpakt herschrijft nooit de kluisinhoud.

### 3.2 Capaciteitsniveaus

In plaats van één implementatie per platform richt het product zich op een capaciteitsniveau en kiest het het beste dat het apparaat ondersteunt. Niveaus zijn geordend; een apparaat gebruikt altijd het hoogste niveau dat het kan vervullen.

| Niveau | Bewaring | Aanwezigheid | Gekopieerde app-gegevensmap |
|------|---------|----------|------------------------|
| A | Beveiligingschip van het apparaat | OS-biometrie of apparaatreferentie | Kan niet ontsleutelen |
| B | Beveiligingschip van het apparaat | Prompt voor apparaatreferentie | Kan niet ontsleutelen |
| C | Beveiligingschip van het apparaat | Applicatie-PIN, geverifieerd in de chip | Kan niet ontsleutelen; door chip afgedwongen pogingslimiet |
| D | OS-sleutelopslag, geen chip | OS-gebaar | Kan niet stil ontsleutelen; zwakker als het hele gebruikersprofiel wordt gekopieerd |
| E | Geheugenharde verpakking vanuit de applicatie-PIN | Applicatie-PIN | Kan offline worden aangevallen; alleen gebruikt wanneer niets hierboven beschikbaar is |

**Platformdekking**

| Platform | Beschikbare bewaring |
|----------|-------------------|
| Windows | Beveiligingschip van het apparaat waar aanwezig, met of zonder OS-gebaar; anders OS-sleutelopslag; applicatie-PIN-verpakking als ondergrens |
| macOS, iOS, visionOS | Beveiligingschip van het apparaat, vrijgegeven na een prompt voor apparaatreferentie |
| Android | Hardwareondersteunde sleutelopslag waar aanwezig; applicatie-PIN-verpakking op emulators en apparaten zonder |
| Linux (gepland) | OS-sleutelopslag, met applicatie-PIN-verpakking als ondergrens. Een chipondersteund niveau is gepland |

Capaciteitsdetectie gebeurt tijdens runtime en wordt nooit overgenomen uit een vlag die de gebruiker instelt. Een apparaat dat een chip rapporteert maar de bewerking niet kan voltooien, wordt behandeld als zijnde zonder chip.

### 3.3 Wat wordt opgeslagen

Alleen een **verpakkingsrecord** rust op schijf:

- de verpakte kluissleutel,
- welk niveau is geselecteerd en een niet-geheime referentie die het platform gebruikt om de verpakkingssleutel te lokaliseren,
- waar het niveau dit toestaat, een tweede kopie van de kluissleutel verpakt onder de applicatie-PIN zodat een vergeten PIN kan worden gereset.

Het record bevat nooit de ontsleutelde kluissleutel en nooit de PIN in leesbare vorm. Het verpakkingsrecord is de enige duurzame kopie; er is geen server-side kopie en geen escrow.

### 3.4 Aanwezigheid en sessiegedrag

- **Eén keer per start van de applicatie.** Het gebaar wordt gevraagd wanneer de applicatie start, niet bij elke ontgrendeling van de UI.
- **UI-vergrendeling behoudt de sessie.** Het vergrendelen van het venster of hervatten vanuit de systeemvak geeft de sleutel niet vrij en vraagt niet opnieuw.
- **Nieuw proces, nieuwe prompt.** Een vers proces vereist altijd aanwezigheid.
- **Geen stille downgrade.** Annuleren van de prompt laat de kluis vergrendeld. De app valt niet terug op een zwakker niveau bij dezelfde poging.

Eenmaal vrijgegeven rust de sleutel niet in de applicatieruntime als een langlevende plaintext-buffer. Op Windows, macOS, iOS, visionOS en Android wordt deze binnen een beschermde native sessie gehouden en per bewerking gebruikt; een crashdump bevat geen leesbare kluissleutel. Op Linux, zodra het wordt uitgebracht, wordt deze in procesgeheugen gehouden totdat er een native backend bestaat.

### 3.5 PIN-regels

| Regel | Gedrag |
|------|-----------|
| Formaat | Een begrensde cijfer-PIN, met een afgedwongen minimumlengte |
| Wanneer gevraagd | Eén keer per start van de applicatie; niet bij UI-vergrendeling of hervatten vanuit systeemvak |
| Foute invoer | Na een begrensd aantal opeenvolgende fouten worden verdere pogingen geweigerd voor een korte cooldown; een succes reset de teller |
| Door chip afgedwongen limiet | Waar het niveau een chip gebruikt, raken herhaalde fouten ook de hardware-pogingslimiet; de app reset deze niet |
| PIN wijzigen | Verpakt dezelfde kluissleutel opnieuw; kluisinhoud blijft onaangetast |
| Vergeten PIN | Resetbaar waar het apparaat een OS-gebaar plus een door chip verzegelde PIN-kopie ondersteunt. Waar dat niet het geval is, stelt de app dat herstel niet beschikbaar is in plaats van anders te doen voorkomen |
| Opgeslagen PIN | Nooit in leesbare vorm op te halen. Waar een chip deze kan verzegelen, bestaat een verzegelde kopie; waar dat niet kan, bestaat nergens een leesbare kopie |

De exacte PIN-lengte, het aantal fouten en de cooldown zijn afstemmingswaarden en worden achtergehouden. Wat
een gebruiker waarneemt is het hierboven beschreven gedrag, en elke bewering daarover is daartoe beperkt.

### 3.6 Upgradepad

Een kluis die vóór M2 is aangemaakt, wordt gemigreerd bij de eerste start na de upgrade:

- de bestaande sleutel wordt verpakt onder het best beschikbare niveau **voordat** er iets wordt verwijderd;
- de nieuwe verpakking wordt geverifieerd door deze te ontsleutelen en te vergelijken met de bestaande sleutel;
- pas dan wordt de oude opslagvermelding verwijderd;
- als verpakken of verificatie mislukt, blijft de oude vermelding behouden en blijft de kluis vergrendeld.

Een kluis wordt nooit opnieuw van een sleutel voorzien om te herstellen van een verpakkingsfout. Een corrupt of onleesbaar verpakkingsrecord laat de app vergrendeld met een expliciete uitleg; er wordt nooit een nieuwe kluissleutel aangemaakt over bestaande gegevens.

---

## 4. Beslissingen en verworpen alternatieven

| Verworpen | Waarom |
|----------|-----|
| De sleutel aan de chip verzegelen zonder autorisatie | Elk proces op die boot zou deze kunnen ontsleutelen, wat niet voldoet aan de vereiste |
| Een OS-referentieopslag leesbaar door elk proces van dezelfde gebruiker | Het is precies de dreiging waarop M2 zich richt |
| Een biometrische "geslaagd"-vlag als de poort | Een boolean bindt de sleutel niet; deze kan worden gerapporteerd zonder dat de sleutel wordt vrijgegeven |
| Een platformprimitief dat alleen kan ondertekenen, niet ontsleutelen | Het kan een verpakte sleutel niet ontsleutelen |
| Een langlevende plaintext-kluissleutel in de applicatieruntime | Blootgesteld aan crashdumps en geheugeninspectie |
| De sleutel in het geheugen versleutelen met een ander applicatiegeheim | Cijfertekst en de middelen om deze te ontsleutelen reizen samen; geen bescherming tegen een dump |
| Terugvallen op de PIN na een geannuleerd gebaar | Zou een lokale aanvaller de prompt laten wegklikken en de PIN laten raden |
| De PIN opslaan in een kluisvermelding | Mengt een apparaatreferentie met kluisgegevens |

---

## 5. Componenten

Gepubliceerd op het niveau van verantwoordelijkheid, niet codestructuur:

| Verantwoordelijkheid | Rol |
|----------------|------|
| Capaciteitsdetectie | Bepalen welk niveau het apparaat kan vervullen, tijdens runtime |
| Sleutelverpakking | De kluissleutel verpakken en ontsleutelen binnen de platformbeveiligingsgrens |
| Beschermde sessie | De vrijgegeven sleutel vasthouden voor de levensduur van het proces zonder een leesbare rustkopie |
| PIN-bewaring | De PIN instellen, wijzigen, verifiëren en — waar ondersteund — resetten zonder deze leesbaar op te slaan |
| Levenscyclus | Koude start, migratie, fout- en vergrendelingsstatussen |
| Vergrendelingsservice | Vergrendelingsstatus, pogingslimieten en gebruikersgerichte herstelberichten |

De interne structuur van elke platformimplementatie wordt niet gepubliceerd.

---

## 6. Security properties

Dit zijn de garanties die M2 wordt geacht te bieden, geformuleerd zodat ze van buiten de implementatie kunnen worden gecontroleerd:

- [x] Een gestolen schijf, of de app-gegevensmap gekopieerd naar een andere machine, levert de kluissleutel niet op op een platform met hardwareondersteuning.
- [x] Een proces dat draait als de ingelogde gebruiker kan de kluissleutel niet verkrijgen zonder dat de gebruiker het verzoek goedkeurt.
- [x] Annuleren van de aanwezigheidsprompt laat de kluis vergrendeld, zonder zwakkere terugval bij die poging.
- [x] Na een succesvolle start vraagt het vergrendelen van de UI of hervatten vanuit het systeemvak niet opnieuw en gooit de sleutel niet weg.
- [x] De sleutel rust op geen enkel platform met hardwareondersteuning als leesbare plaintext in de applicatieruntime.
- [x] Een falende of ontbrekende beveiligingschip degradeert naar een gedocumenteerd lager niveau in plaats van de app te breken of de kluis stil te verzwakken.
- [x] Een corrupt verpakkingsrecord houdt de kluis vergrendeld en maakt nooit een vervangende sleutel aan.
- [x] Het wijzigen van de PIN behoudt de kluis en kan deze niet halverwege de wijziging stranden.
- [x] Elke release wordt op echte apparaten gecontroleerd voor elk niveau, inclusief een machine zonder beveiligingschip.

---

## 7. Risico's en openstaande punten

| Risico / hiaat | Status |
|------------|--------|
| Een live proces dat al is gecompromitteerd zou tijdens een bewerking kunnen interfereren | **Geaccepteerd en buiten scope.** Hardwareverpakking hardt offline kopieën en rustend geheugen; het verslaat geen code-injectie |
| Het PIN-only niveau kan offline worden aangevallen | Geaccepteerd waar geen beveiligingshardware bestaat; het installatiescherm zegt dit en raadt een OS-gebaar aan |
| Geen chipondersteund niveau op Linux (gepland) | Bekend hiaat voor het geplande platform; de bewering "hardware-sealed" is gedocumenteerd als alleen van toepassing op Windows, macOS, iOS, visionOS en Android |
| Aanwezigheid verwijderd na inschrijving (gebaar of chip niet beschikbaar) | De app valt terug op wat het apparaat nu ondersteunt en zegt dit |
| Vergeten PIN zonder OS-gebaar en zonder verzegelde kopie | Niet herstelbaar; de app stelt dit in plaats van een onbereikbaar herstelpad te bieden |
| Een gecompromitteerd besturingssysteem | Buiten scope; geen enkele controle op applicatieniveau overleeft dit |

---

## 8. Provenance

Afgeleid van het uitgebrachte gedrag van de 2.2.7-release en de openbare releasegeschiedenis. Per-platform API-keuzes, interne modulestructuur, namen van sleutelopslagitems en native aanroepreeksen worden achtergehouden onder het openbaarmakingsmodel in de [index](../documentation-set.md).
