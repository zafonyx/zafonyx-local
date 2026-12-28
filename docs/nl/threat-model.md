# Dreigingsmodel

Tegen wie Zafonyx Local verdedigt, welke activa het beschermt, waar de vertrouwensgrenzen liggen,
en waartegen het bewust niet verdedigt.

| | |
|---|---|
| **Document status** | Public |
| **Van toepassing op** | 2.0 tot en met 2.4.1 (uitgebracht); geplande items gemarkeerd |
| **Claim-identificaties** | `THR-nn` |
| **Methode** | Op activa gebaseerd model met STRIDE-categorieën per vertrouwensgrens |

Dit is een samenvatting geschreven voor beoordeling, geen vervanging voor uw eigen inschatting. Waar dit
document en [openstaande vragen](open-questions.md) van elkaar afwijken, wint de beperking.

---

## 1. Activa

| Activa | Waarom het ertoe doet | Waar het zich bevindt |
|-------|----------------|----------------|
| Kluisgeheimen | Login-wachtwoorden, authenticator-seeds, SSH-privésleutels, geheimen van API-sleutels, privésleutels van sleutelparen, privésleutels van passkeys, kaartgeheimen (gepland), crypto-herstelmateriaal (gepland) | Cijfertekst op schijf; platte tekst alleen in een uitwisbare buffer terwijl onthuld |
| Kluismetadata | Categorienamen, itemtitels, notities, gebruikersnamen, host-doelen, API-endpoints, openbare sleutels, aantallen | Vertrouwelijk, opgeslagen als metadata; verzegeld in een back-upcontainer |
| Kluissleutel | Eén sleutel van 32 bytes opent alles | Nooit ontsleuteld in rust; alleen vrijgegeven na aanwezigheid van de gebruiker |
| Apparaatreferentie | Ontgrendelt de app; kan een PIN-kopie verzegelen | Nooit verzonden, nooit gebruikt als overdrachtsreferentie |
| Back-upwachtwoordzin | De enige sleutel tot een container die het apparaat heeft verlaten | Alleen bekend bij de gebruiker; geen escrow, geen herstel |
| Koppelingstoken | Draagt de entropie voor een overdrachtssessie | Lokaal weergegeven, nooit verzonden |
| Privésleutels van passkeys | Authenticatie bij relying parties | Cijfertekst in rust; platte tekst alleen tijdens ondertekenen |
| SSH-agentmachtigingen | Onthouden goedkeuringen voor de levensduur van één proces | Alleen in geheugen; verwijderd wanneer de kluis vergrendelt of de agent wordt uitgeschakeld |
| Lokale Autofill-kopie (Apple) | Login-velden die de systeem-Autofill-extensie mogelijk aanbiedt | Verzegeld onder een doelafgeleide sleutel op het apparaat; gewist wanneer de kluis vergrendelt of Autofill wordt uitgeschakeld |
| Entitlement-status | Of de betaalde oppervlakken zijn ontgrendeld | Platformwinkel, of voor de single-machine-build de betalingsdienst van de leverancier; nooit kluisgegevens |

**`THR-01`** De vertrouwelijkheid van een geheim omvat de metadata ervan. Een categorienaam of een itemtitel
wordt even vertrouwelijk behandeld als het wachtwoord ernaast.

---

## 2. Vertrouwensgrenzen

```
┌──────────────────────────────────────────────────────────┐
│ Apparaat                                                 │
│  ┌──────────────────────────┐   ┌─────────────────────┐  │
│  │ App-proces               │   │ Beveiligingsgrens   │  │
│  │  kluissleutel (in geheugen)│──►│  niet-exporteerbare │  │
│  │  uitwisbare geheimenbuffers│   │  wikkelsleutel      │  │
│  └──────────────────────────┘   └─────────────────────┘  │
│  ┌──────────────────────────┐                            │
│  │ Lokale opslag            │                            │
│  │  cijfertekst · wikkelrecord│                          │
│  └──────────────────────────┘                            │
└──────────────────────────────────────────────────────────┘
            │                                   │
            │ niet-vertrouwd netwerk            │ winkel / betalingsdienst
            ▼                                   ▼
   koppelingspeer / LAN-waarnemer       aankoop-entitlement
```

| Grens | Overschrijding vereist | Wat een fout blootlegt |
|----------|----------------------|------------------------|
| Gebruiker → app | OS-biometrie, apparaatreferentie of applicatie-PIN | Ontgrendelde kluis voor die sessie |
| App → beveiligingsgrens | Een sleutelbewerking die de grens uitvoert, nooit sleutelexport | Niets: de wikkelsleutel kan niet worden uitgelezen |
| App → lokale opslag | Niets; alles wat als de gebruiker draait kan bestanden lezen | Alleen cijfertekst en het wikkelrecord |
| App → netwerk | Een expliciete overdracht die de gebruiker is gestart, of de update-, bestel- of aankooprechtaanroep van de single-machine-build | Een verzegelde, eenmalige payload; een versie- of aankooprechtquery, of bestelmetadata |
| App → platformwinkel of betalingsdienst | Een aankoop of herstel | Entitlement-status; geen kluisgegevens |

---

## 3. Tegenstanders en dekking

| # | Tegenstander | Mogelijkheid | Gedekt? | Hoe |
|---|-----------|-----------|----------|-----|
| **`THR-02`** | Gelegenheidsdief | Heeft het apparaat of een kopie van de app-gegevensmap; geen referenties | Ja, op niveaus A–C | Het wikkelrecord kan niet worden ontsleuteld zonder aanwezigheid |
| **`THR-03`** | Malware als de ingelogde gebruiker | Leest elk bestand dat de gebruiker kan lezen; opent nooit de UI | Ja, op niveaus A–C | Het vrijgeven van de sleutel vereist een gebaar dat de malware niet kan vervalsen |
| **`THR-04`** | Offline aanvaller met het app-PIN-niveau | Kopieert het profiel en brute-forcet de PIN | **Gedeeltelijk** | Alleen geheugenharde wikkeling; een korte PIN is zwak. Vermeld bij instelling |
| **`THR-05`** | LAN-waarnemer tijdens koppeling of overdracht | Ziet elk pakket | Ja | Post-quantum handshake; elk lichaam verzegeld; token nooit verzonden |
| **`THR-06`** | Kwaadwillende ontvanger van een share | Heeft een geldige koppelingscode en PIN | Ja | Eénrichting afgedwongen door de afzender; schrijfpad geweigerd voor de sessie |
| **`THR-07`** | Houder van een gestolen back-upbestand | Heeft de container, niet de wachtwoordzin | Ja, afhankelijk van wachtwoordzin-entropie | Heel document verzegeld; geen metadata in het helder; KDF begrensd |
| **`THR-08`** | Peer die een zwakkere uitwisseling afdwingt | Oude protocolversie, herhaalde berichten | Ja | Expliciete versiepoort, geen fallback; herhaling geweigerd |
| **`THR-09`** | Proces van dezelfde gebruiker tijdens een crypto-bewerking | Injecteert of hookt terwijl de kluis open is | **Nee** | Vermeld restrisico; zie §5 |
| **`THR-10`** | Meekijker over de schouder | Fotografeert het scherm | Gedeeltelijk | Gemaskeerde weergave, onthulling op verzoek, schermopname geblokkeerd waar het OS dit toestaat |
| **`THR-11`** | Klembord- en geschiedeniswaarnemer | Leest klembordbeheerders en OS-geschiedenis | Gedeeltelijk | Eén kopieerpad, begrensd wissen per soort, wissen bij terugkeer naar de app, klembord-uit-schakelaar; platformgeschiedenis gewist waar toegestaan, en voorbereide levering van Windows typt het geheim zonder het klembord te schrijven |
| **`THR-12`** | Gecompromitteerd OS of hypervisor | Volledige controle over geheugen en I/O | **Nee** | Buiten bereik voor elk ontwerp op applicatieniveau |
| **`THR-14`** | Lokaal proces dat om een SSH-handtekening vraagt | Draait als de ingelogde gebruiker; vraagt de SSH-agent om te ondertekenen | Ja, afhankelijk van de kluisstatus | De kluis moet ontgrendeld zijn; elk verzoek vraagt om goedkeuring in de app en bevestigt de identiteit met OS-/apparaatauthenticatie waar beschikbaar; onthouden goedkeuring bestaat alleen in geheugen tot vergrendeling; optionele hosts op het item beperken welke servers de sleutel ontvangen; de sleutel wordt alleen gebruikt om te ondertekenen en daarna gewist |
| **`THR-15`** | Kwaadwillende app of website die om Password Autofill vraagt | Presenteert een site- of app-identiteit aan de systeem-Autofill-provider | Gedeeltelijk | Alleen login-items met een overeenkomende site of gebonden app worden aangeboden; de systeemprovider levert de invulling; gebruikersaanwezigheid is vereist; geen klembord; vergrendelen van de kluis stopt invullingen; gespoofte webdomeinen worden niet vertrouwd bovenop de browser-allowlist, en meerlabelige publieke suffixen matchen alleen exact |

---

## 4. STRIDE-samenvatting

| Categorie | Voorbeeld tegen dit product | Beheersmaatregel |
|----------|------------------------------|---------|
| Spoofing | Een nep-peer die een koppelingsverzoek beantwoordt | Koppelingstoken plus sessie-PIN; elke afwijzing ziet er voor de peer identiek uit |
| Tampering | Een back-upheader of een overdrachtslichaam wijzigen | Header volledig geauthenticeerd; elke richting voorzien van sleutel; elke wijziging geweigerd |
| Repudiation | — | Niet van toepassing: geen actie aan serverzijde die de kluis raakt om te verwerpen |
| Information disclosure | Metadata in een back-up; geheimen in logs of crashdumps | Metadata verzegeld met inhoud; alleen-byte-buffers; logging sluit inhoud uit |
| Denial of service | Geheugen uitputten met een vervaardigde KDF-header; een koppelingsvenster bezetten | Parameters vóór gebruik aan grenzen getoetst; bezetting geaccepteerd als beschikbaarheidsoverlast |
| Elevation of privilege | Het wikkelrecord lezen om de sleutel te verkrijgen; stilzwijgend passkey-ondertekenen | Niet-exporteerbare wikkelsleutel; aanwezigheidspoort; geen stilzwijgend assertiepad |

---

## 5. Restrisico

Geaccepteerd, gedocumenteerd en niet als defect behandeld. Elk wordt in het product vermeld waar een gebruiker
anders zou aannemen.

| Risico | Bereik | Waarom geaccepteerd |
|------|-------|--------------|
| Een live gecompromitteerd proces kan tijdens een cryptografische bewerking interfereren | Elk platform | Hardwarematige wikkeling hardt offline kopieën en geheugen in rust, niet een runtime die van binnenuit wordt bekeken; release-builds weigeren te starten onder een gekoppelde debugger, wat dit beperkt maar niet sluit |
| Niveau E (alleen PIN) weerstaat offline aanvallen alleen door KDF-kosten | Apparaten zonder beveiligingshardware | Het instelscherm zegt dit en raadt een OS-gebaar aan |
| Geen chip-ondersteund niveau op Linux (gepland) | Linux | Bekende kloof voor het geplande platform; de hardware-verzegelde claim is dienovereenkomstig afgebakend |
| Entropie van de back-upwachtwoordzin is de verantwoordelijkheid van de gebruiker | Bestandsback-ups | Alleen een minimale lengte wordt afgedwongen; er is geen sterkte meter |
| Verloren back-upwachtwoordzin is onherstelbaar | Bestandsback-ups | Naar ontwerp: geen escrow, geen hersteldienst, geen achterdeur |
| Verlies van een hardwaregebonden sleutel (Windows Hello verwijderd, TPM gewist of profiel verplaatst) kan de kluis op die pc onopenbaar maken | Hardwaregebonden platforms | Herstel uit een geëxporteerde back-up of synchroniseer vanaf een ander apparaat; geen herstel door de leverancier |
| Een host op hetzelfde netwerk kan een koppelingsvenster bezetten | LAN-overdracht | Beschikbaarheidsoverlast; geen impact op vertrouwelijkheid |
| Metadata is platte tekst in rust op het apparaat | Lokale opslag | Zelfde model als itemtitels; geheimen zijn wat versleuteld is, en de apparaatgrens is de grens |
| Een gecompromitteerd besturingssysteem verslaat alles hierboven | Elk platform | Geen enkele beheersmaatregel op applicatieniveau overleeft het |

**`THR-13`** Elke claim in dit document dekt data in rust en netwerktransport. Geen enkele claim
hier overleeft een gecompromitteerd besturingssysteem of een live geïnjecteerd proces.

---

## 6. Dekking per mijlpaal

| Mijlpaal | Dreiging gesloten of vernauwd |
|-----------|----------------------------|
| M0 | Basis: lokale kluis, versleuteling per geheim, PIN-vergrendeling |
| M1 | Levensduur van geheimen in geheugen, klembordblootstelling, crashdump-blootstelling |
| M2 | Diefstal van sleutels op bestandsniveau en malware van dezelfde gebruiker zonder aanwezigheid (`THR-02`, `THR-03`) |
| M3 | Corruptie van het hele document en gedeeltelijke schrijfacties; transactionele integriteit |
| M4 | Back-upvertrouwelijkheid, overdrachtsvertrouwelijkheid, downgrade en herhaling (`THR-05`–`THR-08`) |
| 2.3.4 (uitgebracht) | Password Autofill: levenscyclus van de lokale kopie, vergrendelingspoort, site- en app-matching |
| 2.3.8 (uitgebracht) | Veldisolatie van kluisitemtypen; opslag van SSH-privésleutels en goedkeuring per verzoek voor ondertekenen (`THR-14`) |
| M7 (2.4.0) | Passkey-opslag, versleutelde privésleutels, aanwezigheidsgestuurde assertie |
| M5–M6 (gepland) | Wallet-recordisolatie; geheimen voor bankkaarten en crypto-herstel |

---

## 7. Een claim lezen

- Een claim noemt de eigenschap, niet het mechanisme. Als u het mechanisme nodig hebt om een beslissing te nemen,
  is dat een vraag voor een schriftelijke overeenkomst — zie [assurance](assurance.md#6-bewijs-onder-nda).
- Als een platform niet in een claim wordt genoemd, dekt de claim het niet.
- "Hardware-verzegeld" betekent altijd de vier-platformscope in
  [cryptografie §3](cryptography.md#3-bewaringsniveaus-voor-sleutels).
- Documentatie die meer lijkt te claimen dan deze sectie toestaat, moet worden gemeld, niet
  aangenomen als de sterkere lezing.

---

## 8. Provenance

Consolideert het dreigingsmateriaal dat per mijlpaal is gepubliceerd — [M2 §2](milestones/m2-hardware-root-of-trust.md#2-probleem),
[M4 §1](milestones/m4-zero-trust-transfer.md#1-doel), [M7](milestones/m7-passkeys.md),
[openstaande vragen §4](open-questions.md#4-hoe-je-een-beveiligingsclaim-hier-leest)
— en de overkoepelende invarianten in [00-overzicht §3](milestones/00-overview.md#3-overkoepelende-invarianten).
Er wordt geen intern dreigingsmodel-artefact geciteerd of gereproduceerd.
