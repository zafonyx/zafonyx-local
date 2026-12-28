# Zafonyx Local — documentatieset

Openbare technische documentatie voor **Zafonyx Local**, een lokale kluis voor beveiligingsgegevens. Login-gegevens,
passkeys, SSH-sleutels, API-sleutels en sleutelparen blijven op de apparaten van de gebruiker; synchronisatie en
eenrichtingsdeling lopen via het lokale netwerk, en back-upexport en -import verplaatsen een verzegelde container.
Deze set beschrijft de beveiligingsarchitectuur die het product heeft bereikt, de garanties die het beoogt te bieden,
en de mijlpalen die nog resteren.

| | |
|---|---|
| **Document status** | Public |
| **Bestrijkt** | Releases 2.0 tot en met 2.4.1 (uitgebracht) en 2.5.0 (gepland) |
| **Doelgroep** | Gebruikers, beveiligingsreviewers, integrators, potentiële klanten |
| **Niet** | Een implementatiehandleiding, een auditrapport, of een vervanging voor uw eigen dreigingsanalyse |

Nieuw bij de set? Begin bij de [startpagina van de taalversie](README.md) voor het 30-minuten
evaluatietraject, of bij [00-overzicht](milestones/00-overview.md) voor de volledige architectuur op één pagina.

---

## De documentatieset

| Document | Wat het bestrijkt |
|----------|-------------------|
| [cryptografie](cryptography.md) | Primitieven, sleutelhiërarchie, bewakingsniveaus, parameterbeleid, wat niet wordt geclaimd |
| [dreigingsmodel](threat-model.md) | Assets, tegenstanders, vertrouwensgrenzen, STRIDE-samenvatting, restrisico |
| [gegevensbescherming](data-protection.md) | Gegevensinventaris, uitgaande paden, derde partijen, bewaring, verwijdering |
| [waarborging](assurance.md) | Wat is geverifieerd, hoe, wat niet is gecertificeerd, bewijs onder NDA |
| [data-monitor](data-monitor.md) | Praktische macOS- en Windows-recept voor het observeren van het eigen netwerkverkeer van de app en het vergelijken met de claim |
| [enterprise-faq](enterprise-faq.md) | Antwoorden in inkoopvorm, de lijst van niet-van-toepassing, de NDA-grens |
| [woordenlijst](glossary.md) | Elke hier gebruikte term, één keer gedefinieerd |
| [open-vragen](open-questions.md) | Openstaande scope-beslissingen, bekende beperkingen, hoe een claim te lezen |
| [milestones/00-overzicht](milestones/00-overview.md) | Architectuur, afhankelijkheden, overkoepelende invarianten |
| [milestones/](milestones/) m0–m7 | Eén document per mijlpaal |

Drie hiervan zijn de antwoorden op topniveau die een commerciële reviewer doorgaans als eerste
nodig heeft: **cryptografie** (is het ontwerp degelijk), **gegevensbescherming** (wat verlaat het
apparaat), en **waarborging** (wie heeft het gecontroleerd, en wat gebeurt er wanneer iemand een
fout meldt).

---

## Openbaarmakingsmodel

Deze documenten volgen het openbaarmakingsniveau dat commerciële beveiligingsproducten gewoonlijk
hanteren voor openbaar materiaal: genoeg voor een lezer, een reviewer of een potentiële klant om
het ontwerp te beoordelen, en niet genoeg om de software te schrijven of een aanval te richten op
een specifieke build.

**Gepubliceerd**

- Productdoelen, en de beveiligingseigenschap die elke mijlpaal vestigt.
- Dreigingsmodel, gekozen ontwerp, en verworpen alternatieven.
- Cryptografische primitieven en parameters die van invloed zijn op garanties richting de gebruiker.
- Op welke klasse van hardware- of OS-mogelijkheden een platform vertrouwt, op het niveau van de mogelijkheid.
- Garanties die van buiten de implementatie kunnen worden gecontroleerd.
- Bekende beperkingen en restrisico.
- Release-tijdlijn en afhankelijkheden tussen mijlpalen.

**Achtergehouden**

- Platformspecifiek implementatiedetail: API-keuzes, aanroepreeksen, module- en klassestructuur, en native bridges.
- Repository-indeling, bestandspaden, functienamen en testpaden.
- Databaseschema's, tabel- en kolomdefinities, en indexontwerp.
- Namen van opgeslagen opslagsleutels, namen van OS-sleutelopslagitems, en configuratiesleutels.
- Wire-formaten: veldnamen, byte-indelingen, associated-data-strings, endpoint-paden en statuscodes.
- Bundle-identifiers, product-identifiers in de store, ondertekeningsconfiguratie en omgevings-endpoints.
- Exacte afstemmingswaarden voor kostenparameters, time-outs, herhaalbudgetten en groottelimieten.
- Elke referentie, elk geheim of elke apparaatspecifieke waarde.

**De grens tussen beide**

- **Standaardconstanten worden exact gepubliceerd.** Een standaardperiode voor eenmalige codes,
  een cijfersleutelgrootte, een taglengte — deze zijn vastgelegd door een gepubliceerde standaard
  en ze verbergen zou alleen iets verdoezelen dat al in het publieke domein is.
- **Productafstemmingswaarden worden gepubliceerd als bereiken of als kwalitatieve uitspraken.**
  "Een begrensd aantal fouten activeert een afkoelperiode" wordt gepubliceerd; het aantal niet. Een
  lezer kan het gedrag beoordelen zonder een precies budget te verkrijgen om aan te vallen.
- **Mogelijkheid, niet configuratie.** "Vertrouwt op een beveiligingschip van het apparaat, vrijgegeven na een gebaar"
  wordt gepubliceerd; de API, de itemnaam en de aanroepreeks niet.
- **De toets voor elke zin**: beschrijft deze *wat gegarandeerd is*, of *hoe het is gebouwd*? Zou
  deze een lezer helpen een specifieke build te targeten? Noemt deze een intern artefact, document of
  persoon? Een zin die op een van deze punten faalt, wordt herschreven of geschrapt.

**Op verzoek**

Dieper implementatiemateriaal wordt niet gepubliceerd. Waar een samenwerking dit werkelijk nodig
heeft, wordt het alleen gedeeld onder een schriftelijke overeenkomst, en nooit in een openbare
repository — zie [waarborging §6](assurance.md#6-bewijs-onder-nda).

**Beveiligingsmeldingen**

Als u meent een kwetsbaarheid te hebben gevonden, meld deze dan privé via het kanaal in
[SECURITY.md](SECURITY.md). Open geen openbaar issue. Vermeld het getroffen platform en de
versie, en voeg nooit echte kluisinhoud toe.

---

## Mijlpalen

| # | Mijlpaal | Release | Status | Thema |
|---|----------|---------|--------|-------|
| M0 | [Fundament en productomhulsel](milestones/m0-foundation.md) | 2.0 – 2.1 | Shipped | Cross-platform app, lokale kluis, eenmalige ontgrendeling van de opslag |
| M1 | [Geheimveilige kluis](milestones/m1-secret-safe-vault.md) | 2.2.0 – 2.2.7 | Shipped | Authenticatorcodes, wisbare geheimen, klembordhygiëne |
| M2 | [Hardware-root-of-trust](milestones/m2-hardware-root-of-trust.md) | 2.2.7 | Shipped op vier platforms | Aanwezigheidsgestuurde, hardware-verpakte kluissleutel |
| M3 | [Versleutelde gegevensopslag](milestones/m3-encrypted-data-store.md) | 2.2.8 | Shipped | Versleutelde relationele opslag met geverifieerde migratie |
| M4 | [Zero-trust-overdracht](milestones/m4-zero-trust-transfer.md) | 2.3.0 | Shipped | Verzegelde back-upcontainer, eenrichtingsdeling, post-quantum koppeling |
| M5 | [Wallet: bankkaarten](milestones/m5-wallet-bank-cards.md) | 2.5.0 | Planned | Splitsing Account / Wallet / Securities, kaartrecords |
| M6 | [Wallet: cryptocurrency](milestones/m6-crypto-wallet.md) | 2.5.0 | Planned | Crypto-back-uprecords, alleen voor opslag |
| M7 | [Passkeys](milestones/m7-passkeys.md) | 2.4.0 | Shipped | Passkey-opslag en platform-authenticator |

Lees [open-questions.md](open-questions.md) voor openstaande scope-beslissingen en de grenzen van elke claim.

## Statuslegenda

| Status | Betekenis |
|--------|-----------|
| Shipped | Beschikbaar in een uitgebrachte build |
| In progress | Gedeeltelijk beschikbaar; niet compleet op elk ondersteund platform |
| Planned | Ontwerp bestaat, implementatie is niet begonnen |

## Grondregels

1. **Beveiligingseigenschappen zijn invarianten, geen features.** De regels in
   [00-overzicht](milestones/00-overview.md#3-overkoepelende-invarianten) gelden voor elke mijlpaal.
   Het verzwakken van een ervan vereist een expliciet beslissingsrecord.
2. **Geheimen zijn bytes, geen tekst.** Een ontsleuteld geheim wordt nooit vastgehouden als een
   onveranderlijk stringtype; het leeft in een wisbare buffer met precies één eigenaar.
3. **Geen stille downgrade.** Versie- en protocolpoorten weigeren een oude peer in plaats van
   terug te vallen op een zwakker pad.
4. **Metadata is data.** Categorienamen, itemtitels en notities zijn even vertrouwelijk als de
   geheimen ernaast.
5. **Recordtypen zijn geïsoleerd.** Kluisitemtypen (login, SSH-sleutel, API-sleutel, openbaar/privaat
   sleutelpaar) delen de kluisitemopslag maar houden hun eigen veldsets; authenticatoritems, passkeys,
   kaarten en crypto-back-ups delen geen lijst of schema met hen.
6. **Claims zijn afgebakend.** Een garantie hier dekt data in rust en netwerktransport. Deze claimt
   niet te overleven bij een gecompromitteerd besturingssysteem of een live geïnjecteerd proces.

## Conventies

- "Kluissleutel" betekent de 32-byte symmetrische sleutel die de kluisinhoud beschermt.
- "Verzegeld" betekent geauthenticeerde versleuteling onder een sleutel die alleen de bedoelde
  partij kan afleiden.
- "Hardware-verzegeld" betekent dat de kluissleutel is verpakt door een sleutel die niet kan worden
  geëxporteerd uit een beveiligingschip of OS-sleutelopslag, en dat het vrijgeven ervan
  aanwezigheid van de gebruiker vereist.
- "Kluisitemtype" betekent login, SSH-sleutel, API-sleutel of openbaar/privaat sleutelpaar. Elk type toont
  alleen de velden die het nodig heeft; alleen login-items worden aangeboden door Password Autofill en snel zoeken.
- Release-nummers verwijzen naar de openbare app-versies.
- Claim-identifiers (`CRY-nn`, `THR-nn`, `DAT-nn`, `ASR-nn`) worden één keer gedefinieerd en zijn
  citeerbaar. CI verifieert dat er geen enkele loshangt.
