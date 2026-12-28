# 00 — Mijlpalenoverzicht

**Product:** Zafonyx Local
**Huidige release-lijn:** 2.4.1
**Platforms:** Windows, macOS, iOS/iPadOS, Android (Linux gepland; geen webkluis)
**Model:** Local-first. De kluis en de sleutel blijven op het apparaat; geen server bewaart een van beide.

Gerelateerd: [cryptografie](../cryptography.md) voor de volledige sleutelhiërarchie,
[dreigingsmodel](../threat-model.md) voor dekkingsgraad van tegenstanders en restrisico,
[gegevensbescherming](../data-protection.md) voor wat het apparaat kan verlaten, en
[assurance](../assurance.md) voor wat er geverifieerd is.

---

## 1. Architectuur in één oogopslag

```
┌───────────────────────────────────────────────────────────────┐
│ Gebruikersinterface                                           │
│  vergrendelscherm · kluisitems · authenticator · securities   │
│  wallet (gepland) · overschrijving · instellingen             │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│ Applicatiediensten                                            │
│  kluisitemtypen · SSH-agent · Password Autofill               │
│  authenticatorgegevens · passkeygegevens                      │
│  kaart- / cryptogegevens (gepland) · versleutelde opslag      │
│  back-upcontainer · overschrijvingssessie · klembord          │
│  beveiligingsscore · aankooprecht                             │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│ Kluissleutellaag — één interface, backends per platform       │
│  beveiligingschip van het apparaat · OS-keystore · app-PIN-wrap│
│                                                               │
│  wrap-record · vrijgave na aanwezigheid · beschermde sessie   │
└───────────────┬───────────────────────────────────────────────┘
                │
        kluissleutel (32 bytes)
        ├── geauthenticeerde versleuteling per geheim
        └── sleutelafleiding per doel (bijv. databasesleutel)
```

**Sleutelhiërarchie**

```
gebruikersaanwezigheid (biometrie / apparaatgebaar)   of   app-PIN
        │
        ▼
hardware- of OS-wrapsleutel  →  ingepakte kluissleutel (wrap-record)
        │
        ▼
kluissleutel van 32 bytes
        ├── geauthenticeerde versleuteling: wachtwoorden, authenticatorgeheimen, passkey- en SSH-
        │   privésleutels, geheimen van API-sleutels, privésleutels van sleutelparen, back-ups
        └── doelafgeleide sleutels: versleutelde database, lokale Autofill-kopie (Apple)
```

De kluissleutel is altijd 32 bytes en het ciphertext-formaat verandert niet. Elke mijlpaal verandert alleen **waar de sleutel rust** en **wat hij beschermt**.

---

## 2. Afhankelijkheden tussen mijlpalen

```mermaid
graph LR
  M0[M0 Fundament] --> M1[M1 Geheimveilige kluis]
  M1 --> M2[M2 Hardware-vertrouwensanker]
  M1 --> M3[M3 Versleutelde gegevensopslag]
  M2 --> M4[M4 Zero-trust overdracht]
  M3 --> M4
  M4 --> M5[M5 Wallet: bankkaarten]
  M5 --> M6[M6 Cryptowallet]
  M2 --> M7[M7 Passkeys]
  M3 --> M7
  M4 --> M7
```

- M2 en M3 zijn onafhankelijk van elkaar, maar beide voeden M4.
- M4 heeft de ingepakte-sleutellaag nodig voor de databasesleutel en de versleutelde database als transactioneel samenvoegdoel.
- M7 is uitgebracht in 2.4.0 en bouwt op de versleutelde opslag en de verzegelde container, niet op M5.
- M5 / M6 blijven additief: ze mogen de opslag- of crypto-beslissingen uit M1–M4 niet heropenen.

---

## 3. Overkoepelende invarianten

| # | Invariant | Gevolg |
|---|-----------|--------|
| 1 | De kluissleutel verlaat nooit het apparaat en wordt nooit oningepakt opgeslagen | Alleen een wrap-record rust op schijf; de live sleutel is een beschermde native sessie, geen langlevende buffer op app-niveau |
| 2 | Geheimen zijn bytes, geen strings | Wisbare buffers met één eigenaar; ciphertext mag tekst zijn omdat het niet gewist hoeft te worden |
| 3 | Elke geheime buffer heeft precies één eigenaar | Helpers lenen, eigenaren wissen |
| 4 | Geen geheim in logs, crashrapporten of diagnostische uitvoer | Tokens, PIN's, wachtwoorden, authenticator-seeds, privésleutels, API-geheimen en ruwe koppelcodes zijn uitgesloten |
| 5 | Vertrouwelijkheid dekt inhoud en metadata | Categorienamen, titels, notities, hosts, endpoints, openbare sleutels en aantallen mogen niet lekken in een back-up of overdrachtslichaam |
| 6 | Geen stille downgrade | Oude peers worden geweigerd in plaats van een zwakker protocol te krijgen |
| 7 | Recordtypen zijn geïsoleerd | Kluisitemtypen (login, SSH-sleutel, API-sleutel, sleutelpaar) delen de kluisitemopslag maar houden hun eigen veldsets; authenticatoritems, passkeys, kaarten en crypto-back-ups hebben elk hun eigen opslag en back-upsleutel |
| 8 | Local-first | Geen cloudrelay, geen sleutel aan serverzijde, geen accountsysteem; lokale netwerksynchronisatie en delen zijn apparaat-naar-apparaat |
| 9 | De apparaatvergrendelings-PIN is een apparaatreferentie | Nooit verzonden, nooit gebruikt als overdrachtssleutel, nooit in platte tekst opgeslagen waar hardware kan verzegelen |
| 10 | Gebruikersaanwezigheid is vereist om de sleutel vrij te geven | Een achtergrondproces kan de kluis niet ontsluiten door een bestand te lezen |

---

## 4. Dreigingsmodel

De kolom bescherming beschrijft de huidige release. Waar een dreiging in eerdere releases slechts gedeeltelijk werd afgedekt, wordt de mijlpaal genoemd die dit sloot; de aard van de eerdere lacune wordt bewust niet beschreven.

| Dreiging | Bescherming |
|--------|------------|
| Gestolen schijf of gekopieerde app-datamap | Hardware-wrap; een gekopieerde map kan op geen enkel hardware-ondersteund platform worden ontsloten (M2) |
| Malware die draait als de ingelogde gebruiker | Ontsluiten vereist een gebruikersgebaar of de hardware-PIN, niet het lezen van een bestand (M2) |
| Crashdump of processnapshot | Beschermde native sessie en wisbare buffers in plaats van een langlevende sleutel in platte tekst (M1, M2) |
| LAN-waarnemer tijdens koppelen of overdracht | Post-quantum handshake; elk lichaam verzegeld; het token wordt nooit verzonden (M4) |
| Gestolen back-upbestand | Heel document verzegeld onder een van een wachtwoordzin afgeleide sleutel; geen metadata in het helder (M4) |
| Oude peer die een zwakkere uitwisseling afdwingt | Expliciete protocolversie; oude peers geweigerd; geen fallback (M4) |
| Offline brute force van de app-PIN | Hardwareteller of geheugenharde wrap (M2); restrisico alleen op apparaten zonder beveiligingshardware |
| Een niet-login-item of -record dat lekt naar logingegevens | Kluisitemtypen houden afzonderlijke veldsets en alleen login-items worden aangeboden door Autofill en snel zoeken; authenticator-, passkey-, kaart- en crypto-records hebben hun eigen opslag (M7 uitgebracht; M5–M6 gepland) |
| Stil gebruik van een passkey of SSH-sleutel | Een platformgebaar is vereist voor elke passkey-assertion; SSH-ondertekening vraagt per verzoek om goedkeuring (M7; 2.3.8) |
| Password Autofill-kopie die op schijf achterblijft | De Apple Autofill-kopie is verzegeld en wordt gewist bij vergrendeling of wanneer Autofill wordt uitgeschakeld (2.3.4) |

**Geaccepteerd restrisico:** een proces dat al dezelfde gebruiker is en de app kan observeren tijdens een cryptografische bewerking. Hardware-wrapping hardt offline kopieën en rustend geheugen; het verslaat geen code-injectie. Zie [open-questions.md](../open-questions.md) §4 voor hoe ver elke claim reikt.

---

## 5. Technologiestack

| Laag | Keuze | Opmerkingen |
|-------|--------|-------|
| UI | Flutter / Dart | 13 locales |
| Kluiscipher | AES-256-GCM | Geauthenticeerde versleuteling per geheim |
| Database | SQLCipher | Versleutelde relationele opslag |
| Wachtwoordzin-KDF | Argon2id | Geheugenhard; parameters reizen mee met de container |
| Post-quantum KEM | ML-KEM-768 | Efemeer per overdrachtssessie |
| Sleutelbewaring | OS-keystore of beveiligingschip van het apparaat | Alleen vrijgegeven na gebruikersaanwezigheid; zie M2 |
| Kluisitemtypen | Login, SSH-sleutel, API-sleutel, sleutelpaar | Typespecifieke velden; alleen login-items worden aangeboden door Autofill en snel zoeken (2.3.8) |
| SSH-agent | macOS en Windows | Goedkeuring per verzoek; host-gescopete sleutels; ondertekende sleutel uit geheugen gewist (2.3.8) |
| Password Autofill | Systeemproviders van Apple en Android | Safari op Apple; Chrome getest en gebonden apps op Android; Windows slaat velden op voor een toekomstige extensie en gebruikt auto-type (2.3.4) |
| Klembord | Begrensd wissen per soort en klembord-uit-schakelaar | Voorbereide levering van Windows typt zonder het klembord te schrijven (2.3.3) |
| Eenmalige codes | RFC 6238 | Meerdere algoritmen, cijferaantallen en perioden |
| Codes scannen | QR | Koppelen en authenticator importeren |
| Store-ontgrendeling | In-app aankoop op het platform | Gratis met limieten; eenmalige aankoop ontgrendelt onbeperkte aantallen en overdrachten |
| Crashrapportage | Optionele dienst van derden, opt-out | Geen kluisinhoud, geheimen of klembord |

---

## 6. Release-tijdlijn

| Release | Mijlpaal | **Status** | Kernpunt |
|---------|-----------|--------|----------|
| 2.0 – 2.1 | M0 | Shipped | App-schil, lokale kluis, store-ontgrendeling |
| 2.2.0 | M1 | Shipped | Ingebouwde authenticator |
| 2.2.2 | M1 | Shipped | Alleen-bytes geheimen, klembord wissen, stabiliteitsfixes |
| 2.2.6 | M1 | Shipped | Productnaamswijziging |
| 2.2.7 | M2 | Shipped | Sleutelbewaring na aanwezigheid vanuit een beveiligingschip van het apparaat |
| 2.2.8 | M3 | Shipped | Versleutelde relationele database |
| 2.3.0 | M4 | Shipped | Wachtwoordzin-back-upcontainer, eenrichtingsdeling, post-quantum koppeling |
| 2.3.3 | — | Shipped | Voorbereide klembordlevering, begrensde klembordlevensduur, klembord-uit-schakelaar |
| 2.3.4 | — | Shipped | Password Autofill op Apple en Android; vergrendelingspoort voor AutoFill |
| 2.3.8 | — | Shipped | Kluisitemtypen (login, SSH-sleutel, API-sleutel, sleutelpaar); SSH-agent op macOS en Windows |
| 2.4.0 | M7 | Shipped | Passkey-opslag, platform-authenticator, import, synchronisatie |
| 2.4.1 | — | Shipped | Huidige release-lijn |
| 2.5.0 | M5, M6 | Planned | Account / Wallet / Securities, bankkaarten en back-uprecords voor cryptovaluta |

---

## 7. Wat elke mijlpaal ontsluit

| Mijlpaal | Zichtbaar resultaat voor de gebruiker | Architecturaal resultaat |
|-----------|----------------------|-----------------------|
| M0 | Een lokale kluis op vier platforms | Categorie-/itemmodel, versleuteling per geheim, vergrendelscherm |
| M1 | Authenticatorcodes in de app; veiliger kopiëren en invoeren | Aparte authenticatoropslag; geheimverwerking op byteniveau |
| M2 | Ontgrendelen met een apparaatgebaar; sleutel verzegeld in een beveiligingschip | Sleutelbewaringslaag; wrap-record; beschermde sessie |
| M3 | Snellere, transactionele kluis; expliciete reset in plaats van corruptie | Relationele opslag; geverifieerde migratie van het oude formaat |
| M4 | Met wachtwoordzin beschermde back-up; eenrichtingsdeling; veilige LAN-overdracht | Eén verzegelde container; geauthenticeerde overdrachtssessie |
| M5 | Bankkaarten in een aparte Wallet-sectie | Opslagen per recordtype; additieve back-upsleutels |
| M6 | Crypto back-uprecords in Wallet | Alleen-opslag crypto-schema |
| M7 | Passkeys zonder browserextensie | Integratie met platformauthenticator |

Capaciteiten na de mijlpalen die op dezelfde architectuur zijn uitgebracht:

- **2.3.3–2.3.4** — voorbereide klembordlevering en begrensde klembordlevensduur; Password Autofill op
  Apple en Android.
- **2.3.8** — kluisitemtypen (login, SSH-sleutel, API-sleutel, sleutelpaar) en de SSH-agent op macOS en
  Windows.
- **2.4.0–2.4.1** — passkeys (M7) en de huidige release-lijn.

---

## 8. Niet-doelen voor alle mijlpalen

- Cloudsynchronisatie, een cloudkluis, een leveranciersaccountsysteem of door de server ondersteund accountherstel.
- Het wijzigen van het kluiscipher-formaat of het roteren van de kluissleutel als onderdeel van een functie.
- Kaarten, crypto-back-ups of passkeys opslaan in de login-itemopslag.
- Een live, volledig gecompromitteerd proces verslaan (injectie, hooking tijdens een crypto-bewerking).
- Bluetooth-overdracht, cloudrelay of delen met meerdere ontvangers.
- Een vergeten back-upwachtwoordzin of een verloren hardwaregebonden sleutel herstellen zonder back-up of
  een ander gesynchroniseerd apparaat.
- Implementatie-identificaties, schema's of wire-layouts publiceren in deze documenten.

---

## 9. Een mijlpaaldocument toevoegen of wijzigen

1. **Snapshot** — release, status, afhankelijkheden, wat het ontsluit.
2. **Doel** — de eigenschap die de mijlpaal vestigt.
3. **Probleem** — wat de vorige toestand niet kon garanderen, beschreven zonder misbruikbare details.
4. **Ontwerp** — het model en de garanties, op capaciteitsniveau in plaats van implementatieniveau.
5. **Beslissingen en verworpen alternatieven** — waarom dit ontwerp, en wat bewust niet is gebouwd.
6. **Componenten** — verantwoordelijkheden, niet codestructuur.
7. **Security properties** — uitspraken die van buiten de implementatie controleerbaar zijn, inclusief negatieve gevallen.
8. **Risico's** — resterende blootstelling en openstaande punten.
9. **Provenance** — één regel die zegt dat de samenvatting is afgeleid van geleverd gedrag, zonder interne artefacten te citeren.

Pas voordat je details toevoegt het [openbaarmakingsmodel](../documentation-set.md) toe. De test voor elke zin:

- Beschrijft het *wat gegarandeerd is*, of *hoe het gebouwd is*? Alleen het eerste hoort hier.
- Zou het een lezer in staat stellen een specifieke platformbuild te targeten? Zo ja, generaliseer naar het capaciteitsniveau.
- Identificeert het een intern project, document of persoon? Verwijder het.
- Is het een parameterwaarde, schema, sleutelnaam of wire-veld? Verwijder het.
