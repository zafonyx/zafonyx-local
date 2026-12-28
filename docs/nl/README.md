# Zafonyx Local — Openbare beveiligingsdocumentatie

[Zafonyx Local](https://www.zafonyx.com) is een lokale kluis voor beveiligingsgegevens op Windows, macOS,
iOS/iPadOS en Android. Login-gegevens, passkeys, SSH-sleutels, API-sleutels en sleutelparen blijven op je apparaten.
Deel ze tussen apparaten, exporteer een verzegelde back-up en importeer deze terug. Er is geen cloudkluis en
geen cloudsynchronisatie. Deze repository bevat de openbare beveiligingsdocumentatie: wat het product beschermt,
hoe het is ontworpen om dat te beschermen, en wat het niet claimt.

| | |
|---|---|
| **Document status** | Public |
| **Van toepassing op** | Releases 2.0 tot en met 2.4.1 (uitgebracht) en 2.5.0 (gepland) |
| **Doelgroep** | Beveiligingsreviewers, inkoopteams, integrators, gebruikers |
| **Licentie** | [CC BY-ND 4.0](../../LICENSE) |

---

## Beoordeel dit product in 30 minuten

Je hebt geen NDA, verkoopgesprek of vragenlijst nodig om tot een eerste oordeel te komen. Lees in
deze volgorde en stop waar je reviewstandaard is bevredigd.

| Tijd | Lees | De vraag die het beantwoordt |
|------|------|------------------------------|
| 5 min | Deze pagina | Wat is het, en wat is het eerlijk gezegd niet? |
| 10 min | [Cryptografie](cryptography.md) | Welke primitieven, welke sleutels, waar ze rusten, wat onbewezen is |
| 5 min | [Dreigingsmodel](threat-model.md) | Tegen wie we ons verdedigen, en tegen wie expliciet niet |
| 5 min | [Gegevensbescherming](data-protection.md) | Wat het apparaat kan verlaten (zeer weinig) en onder wiens controle |
| 5 min | [Waarborging](assurance.md) en [openstaande vragen](open-questions.md) | Wat is geverifieerd, wat is slechts ontworpen, wat is onbewezen |

Gebruik daarna de [enterprise-FAQ](enterprise-faq.md) om het bovenstaande te koppelen aan een inkoopvragenlijst,
en [SECURITY.md](SECURITY.md) als je een kwetsbaarheid meldt.

---

## Wat het product is

- **Local-first.** De kluis, de bijbehorende sleutel en de gegevens blijven op je apparaten. Er is geen server die
  de kluis of de sleutel bevat, geen accountsysteem en geen cloudsynchronisatie. Lokale netwerksynchronisatie en
  eenrichtingsdeling verplaatsen gegevens alleen tussen je eigen apparaten; een verzegelde back-up kan door de
  gebruiker worden geëxporteerd en geïmporteerd.
- **Vier platforms** vanuit één gedeelde gebruikersinterface: Windows, macOS, iOS/iPadOS en Android.
  Linux is gepland; er is geen webkluis en die is op de korte termijn niet gepland.
- **Gratis met limieten, één keer ontgrendeld.** Het gratis plan omvat elke functie met limieten voor items en
  overdrachten; een eenmalige aankoop via de platformstores — of rechtstreeks voor de single-machine-build —
  heft de limieten op. Er is geen abonnement.
- **Uitgebracht** tot en met 2.4.1: door hardware omhulde kluissleutel die alleen vrijkomt na aanwezigheid van de gebruiker,
  versleutelde relationele opslag met geverifieerde migratie, verzegelde back-upcontainer, geauthenticeerde
  post-kwantum lokale synchronisatie en eenrichtingsdeling, ingebouwde authenticator, kluisitemtypen (login-items,
  SSH-sleutels, API-sleutels en openbare/private sleutelparen), SSH-agent op macOS en Windows, Password
  Autofill op Apple (Safari en systeemapps) en Android (Chrome getest), en passkeys als
  platformauthenticator. Windows gebruikt vandaag in-app auto-type; webformulier-Autofill wacht op een
  browserextensie die nog niet is uitgebracht.
- **Gepland**: een Wallet-sectie voor bankkaarten en back-uprecords voor cryptovaluta (2.5.0). Gepland
  materiaal is ontwerp, geen uitgebracht gedrag, en wordt overal waar het voorkomt als zodanig aangeduid.

---

## Documentoverzicht

| Document | Beantwoordt | Lees het als je |
|----------|-------------|-----------------|
| [cryptography.md](cryptography.md) | Primitieven, parameters, sleutelhiërarchie, bewakingsniveaus, claim-identificaties | Cryptograaf of beveiligingsarchitect bent |
| [threat-model.md](threat-model.md) | Assets, tegenstanders, vertrouwensgrenzen, restrisico | Een risicobeoordeling of ontwerpreview doet |
| [data-protection.md](data-protection.md) | Gegevensinventaris, uitgaande paden, derde partijen, bewaring | Privacyofficier, DPO of juridisch reviewer bent |
| [data-monitor.md](data-monitor.md) | Praktisch recept voor netwerkopvang om waargenomen verkeer met de claim te vergelijken | Zelf het uitgaande verkeer wilt verifiëren |
| [assurance.md](assurance.md) | Wat is geverifieerd, hoe, en wat niet is gecertificeerd | Onze claims wilt auditen in plaats van lezen |
| [enterprise-faq.md](enterprise-faq.md) | Antwoorden in inkoopvorm, N/A-lijst, NDA-grens | Een leveranciersvragenlijst invult |
| [glossary.md](glossary.md) | Elke term die in deze documenten wordt gebruikt | Nieuw bent met het product of het domein |
| [milestones/00-overview.md](milestones/00-overview.md) | Architectuur, afhankelijkheden, overkoepelende invarianten | Het hele systeem op één pagina wilt |
| [milestones/](milestones/) m0–m7 | Eén document per mijlpaal: doel, probleem, ontwerp, verworpen alternatieven, eigenschappen, risico's | Een specifieke garantie reviewt |
| [open-questions.md](open-questions.md) | Openstaande scope-beslissingen, bekende beperkingen, hoe je een claim leest | Wilt bepalen hoe ver elke claim reikt |
| [SECURITY.md](SECURITY.md) | Hoe je een kwetsbaarheid meldt | Onderzoeker bent, of een bevinding triageert |
| [documentation-set.md](documentation-set.md) | Het openbaarmakingsmodel: wat we publiceren, wat we achterhouden, en waarom | Controleert of we consistent zijn |

---

## Wat we publiceren, en wat we achterhouden

Deze documenten zijn geschreven op het niveau waarop commerciële beveiligingsproducten normaal publiceren: genoeg
voor een lezer om het ontwerp te beoordelen en te beslissen of het te vertrouwen is, en niet genoeg om
het product opnieuw te implementeren of een aanval op een specifieke build te richten.

**Gepubliceerd**: productdoelen, de beveiligingseigenschap die elke mijlpaal vaststelt, dreigingsmodel,
ontwerpkeuzes en verworpen alternatieven, cryptografische primitieven en de parameterklassen
die gebruikersgerichte garanties beïnvloeden, het capaciteitsniveau waarop een platform vertrouwt, garanties die
van buiten de implementatie kunnen worden gecontroleerd, bekende beperkingen en de releaseplanning.

**Achtergehouden**: platformspecifieke implementatiedetails, repository-indeling, functie- en modulenamen,
schema- en wire-formaten, pakket- en store-identificaties, exacte afstemmingsdrempels en kosten-
parameters, en elke referentie of apparaatspecifieke waarde.

Het volledige model, inclusief wat beschikbaar is onder een schriftelijke overeenkomst, staat in
[documentation-set.md](documentation-set.md). Productafstemmingswaarden worden gepubliceerd als bereiken of als
kwalitatieve uitspraken. Constanten die door een gepubliceerde standaard zijn vastgelegd — een standaardperiode voor eenmalige codes,
een cijfersleutelgrootte — worden exact gepubliceerd, omdat het achterhouden ervan alleen
een standaard zou verdoezelen die al in het publieke domein is.

---

## Wat we niet claimen

Reviewers moeten elke lezing die sterker is dan deze lijst buiten beschouwing laten:

- **Nog geen beveiligingsaudit of certificering door derden.** Er is geen SOC 2, ISO/IEC 27001, FIPS 140-3,
  of Common Criteria-validatie verkregen of geïmpliceerd. [Waarborging](assurance.md) vermeldt wat
  wel en niet is geverifieerd.
- **Geen bescherming tegen een gecompromitteerd besturingssysteem**, noch tegen code die tijdens een cryptografische bewerking in het
  draaiende proces wordt geïnjecteerd. Hardware-omhulling hardt offline kopieën
  en rustend geheugen; het is geen runtime-sandbox.
- **Geen cloudkluis, geen cloudsynchronisatie, geen herstel.** Er is geen server-side kluis, geen sleutelbewaring,
  geen herstel door de leverancier en geen manier om een vergeten back-upwachtwoordzin te herstellen. Lokale
  netwerksynchronisatie en delen zijn apparaat-naar-apparaat en vereisen een actie van de gebruiker. Dit is een
  ontwerpeigenschap, geen ontbrekende functie.
- **Geen server-side kluis, geen door de server afgedwongen licentie.** Geen server bevat kluisgegevens, een escrow-sleutel
  of een kopie van uw kluis. De platformstore — of, voor de single-machine-build, het entitlement-endpoint van de
  leverancier — wordt geraadpleegd om een aankoop te bevestigen; geen van beide ontvangt kluisgegevens.
- **Geplande mijlpalen zijn ontwerpen.** M5–M6 beschrijven de beoogde scope; ze zijn geen uitgebracht
  gedrag en bieden geen garantie tot ze zijn vrijgegeven.

---

## Repository-indeling

```
README.md                 repository-switchboard (alle talen)
SECURITY.md               repository-beveiligingsswitchboard (alle talen)
LICENSE                   CC BY-ND 4.0
Makefile                  enkel toegangspunt voor de documentatiecontrole
docs/en/                  Engelse documentenset (deze boom)
docs/en/README.md         deze pagina
docs/en/SECURITY.md       Engels beleid voor kwetsbaarheidsmeldingen
docs/en/documentation-set.md  openbaarmakingsmodel en mijlpalenindex
docs/en/milestones/       één document per mijlpaal, m0 tot en met m7
docs/{locale}/            vertaalde spiegels van deze boom
tools/docs_check.py       poort voor openbaarmaking en consistentie
tools/hooks/              commit-msg-hook die een geautomatiseerde co-author-trailer weigert
.github/workflows/        voert de poort uit bij elke push en pull request
```

De poort draait in CI bij elke push en pull request, zodat een document dat het openbaarmakings-
model verlaat — of twee documenten die het oneens zijn — de build laten falen in plaats van door review te worden opgevangen. Het
scant ook de commit-geschiedenis en weigert een co-author-trailer van de tooling die
commits schrijft, zodat een agent nooit als bijdrager aan deze repository wordt vermeld. Lokaal voert `make check`
hetzelfde uit. `make self-test` bewijst dat de regels nog steeds afgaan.

Dezelfde trailer wordt vóór een commit bestaat geweigerd door de `commit-msg`-hook. Schakel deze één keer per
clone in:

```bash
git config core.hooksPath tools/hooks
```

Een bericht dat de trailer bevat wordt direct geweigerd, zodat het de geschiedenis niet kan bereiken en
achteraf niet hoeft te worden herschreven.

## Een kwetsbaarheid melden

Open geen openbaar issue. Zie [SECURITY.md](SECURITY.md) voor het privékanaal, de scope en
wat je moet meesturen. Stuur nooit echte kluisinhoud, wachtwoorden, seeds of privésleutels.

## Licentie

Deze documenten zijn gelicentieerd onder [CC BY-ND 4.0](../../LICENSE): je mag ze ongewijzigd
herdistribueren, met naamsvermelding. Het product zelf is propriëtair.
