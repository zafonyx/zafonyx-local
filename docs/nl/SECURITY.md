# Beveiligingsbeleid

Hoe u een kwetsbaarheid in Zafonyx Local meldt, wat binnen het bereik valt en wat er gebeurt nadat u
deze hebt gemeld.

| | |
|---|---|
| **Document status** | Public |
| **Van toepassing op** | Releases 2.0 tot en met 2.4.1 |
| **Alternatief** | Als het privékanaal niet beschikbaar is, open dan een minimale issue met de vraag om een privécontact, zonder technische details |

---

## Een kwetsbaarheid melden

Meld privé via **GitHub Private Vulnerability Reporting** op deze repository:

<https://github.com/zafonyx/zafonyx-local/security/advisories/new>

Dat kanaal is alleen zichtbaar voor u en de maintainers. Open geen publieke issue, geen publieke
pull request en geen bericht op sociale media waarin een vermoede kwetsbaarheid wordt beschreven.

### Wat u moet meesturen

- Het platform en de app-versie waarop u het probleem hebt waargenomen.
- Een beschrijving van de getroffen beveiligingseigenschap, niet een volledige exploit-keten.
- Reproductiestappen die voldoende zijn voor ons om het gedrag te bevestigen.
- Of u de bevinding met iemand anders hebt gedeeld.

### Wat u niet moet meesturen

- Echte kluisinhoud, wachtwoorden, seeds voor eenmalige codes, privésleutels of herstelwoorden.
- Uw eigen apparaatreferenties of een kopie van uw kluis.
- Persoonsgegevens van iemand anders dan uzelf.

Reproduceer tegen een kluis die u voor testdoeleinden hebt aangemaakt. Als een proof of concept een geheim
nodig heeft, gebruik dan een wegwerpwaarde.

---

## Bereik

**Binnen bereik**

- Cryptografisch ontwerp: bewaring van kluissleutels, versleuteling per geheim, sleutelafleiding, de
  verzegelde back-upcontainer.
- Lokale data in rust: de kluisopslag, het wrap-record en alles wat op schijf achterblijft na
  vergrendelen, resetten of verwijderen.
- Back-up, herstel, eenmalig delen en LAN-overdracht, inclusief protocol-downgrade en replay.
- Omgaan met geheimen in de draaiende app: buffers, klembord, logs, crashrapporten, schermopname.
- Kluisitemtypen en de SSH-agent: veldisolatie, opslag van privésleutels, host-scoping,
  goedkeuring per verzoek en het wissen van werkgeheugen.
- Password Autofill: site- en app-matching, de verzegelde Apple Autofill-kopie en het gedrag van de
  vergrendelingspoort.
- Het pad via de platform-authenticator voor passkeys: opslag van referenties, aanmaken, assertion en de
  gebruikersaanwezigheidspoort.
- Alles waardoor een proces dat als dezelfde gebruiker draait kluisinhoud kan verkrijgen zonder
  aanwezigheid van de gebruiker, op een platform waar de hardware-backed tier wordt geclaimd.

**Buiten bereik**

- Een gecompromitteerd besturingssysteem, een geroot of gejailbreakt apparaat met de draaiende app,
  of code die tijdens een cryptografische bewerking in de app wordt geïnjecteerd. Dit is een
  vastgesteld restrisico, geen defect — zie [het dreigingsmodel](threat-model.md).
- Fysieke aanvallen op een ontgrendeld apparaat of een apparaat waarvan de referentie bekend is.
- Overlast voor beschikbaarheid op een LAN terwijl een koppelvenster open is, zonder impact op
  vertrouwelijkheid. Dit is een geaccepteerd risico — zie [openstaande vragen](open-questions.md).
- Kwetsbaarheden in externe bibliotheken of platform-SDK's. Meld die upstream; laat het ons alleen
  weten als de manier waarop wij de bibliotheek gebruiken een afzonderlijke impact oplevert.
- Ontbrekende functies, waaronder het ontbreken van cloudsynchronisatie, accountherstel door de
  leverancier, webformulier-Autofill op Windows of licentiehandhaving aan de serverzijde. Deze zijn
  bewust weggelaten of gedocumenteerde hiaten, geen defecten.
- Bevindingen waarvoor het wijzigen van de app-bundel, het opnieuw ondertekenen ervan of het
  uitschakelen van OS-beveiligingen nodig is.

---

## Vrijwaring

Wij starten geen juridische stappen en melden u niet bij een platform voor beveiligingsonderzoek
dat:

- binnen het hierboven genoemde bereik blijft,
- accounts, apparaten en kluizen gebruikt die u bezit of waarvoor u toestemming hebt om te testen,
- privacyschendingen, gegevensvernietiging en verslechtering van de dienstverlening vermijdt,
- ons redelijke tijd geeft om het probleem op te lossen vóór openbare bekendmaking, en
- geen gegevens exfiltreert verder dan het minimum dat nodig is om de bevinding aan te tonen.

Als u twijfelt of uw onderzoek binnen deze verklaring valt, vraag het dan eerst via het
privékanaal.

---

## Wat u kunt verwachten

Doelstellingen, geen contractuele verplichtingen. Bekrachtigd op 2026-10-28; jaarlijks herzien.

| Fase | Doelstelling |
|-------|--------|
| Bevestiging van de melding | 5 werkdagen |
| Eerste beoordeling en ernst | 10 werkdagen |
| Plan voor oplossing of mitigatie bij een bevestigd probleem | 30 dagen voor hoge ernst |
| Gecoördineerde openbare bekendmaking | In onderling overleg, normaal gesproken 90 dagen na de melding |

Wij laten u weten als een doelstelling niet wordt gehaald, en waarom. Wij vermelden u in het
advies, tenzij u ons vraagt dat niet te doen.

Adviezen worden gepubliceerd via GitHub Security Advisories op deze repository, waarbij een CVE
wordt aangevraagd wanneer de bevinding dat rechtvaardigt.

## Geen bug bounty

Er is op dit moment geen betaald bountyprogramma. Wij willen niet de indruk wekken dat er een
bestaat. Meldingen zijn nog steeds gewenst, worden gelezen door de maintainers en worden
gecrediteerd.

---

## Ondersteunde versies

| Release-lijn | Status | Beveiligingsfixes |
|--------------|--------|----------------|
| 2.4.x | Current | Ja |
| 2.3.x | Superseded | Alleen kritieke fixes, naar ons goeddunken |
| 2.2.x en eerder | End of life | Nee |

Werk bij via de platformwinkel. Een wijziging in sleutelbewaring herschrijft het wrap-record en
nooit de kluisinhoud, dus een upgrade versleutelt bestaande items niet opnieuw en brengt ze niet in
gevaar — zie [M2](milestones/m2-hardware-root-of-trust.md#36-upgradepad).
