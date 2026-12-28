# M0 — Fundament en productomhulsel

| | |
|---|---|
| **Releases** | 2.0 – 2.1 |
| **Status** | Shipped |
| **Afhankelijk van** | — |
| **Ontsluit** | M1, M2, M3 |
| **Thema** | Een local-first, platformonafhankelijke kluis met een eenmalige ontgrendeling van de opslag |

---

## 1. Doel

Lever een bruikbare lokale kluis op Windows, macOS, iOS en Android, waarbij de kluis lokaal is, geheimen versleuteld zijn in rust, en de betaalde ontgrendeling een eenmalige store-aankoop is in plaats van een abonnement of een account.

M0 is de basis die latere beveiligingsmijlpalen versterken. Verschillende van de shortcuts ervan zijn de reden dat M1–M4 bestaan.

---

## 2. Probleem

Het product had een werkend omhulsel nodig voordat het een beveiligingsarchitectuur kon rechtvaardigen:

- Vier platforms met verschillende invoer-, verpakkings- en storeregels.
- Een kluis zonder accountsysteem: direct installeren en gebruiken, zonder aanmelding of extern profiel.
- Een betaalde ontgrendeling die offline werkt en een herinstallatie overleeft zonder licentieserver.
- Een gegevensmodel dat eenvoudig genoeg is om te leveren: categorieën van login-items.

---

## 3. Ontwerp

### 3.1 Applicatieomhulsel

- Eén Flutter-codebase met een gedeeld navigatieomhulsel.
- Desktop sluit naar de systeemtray in plaats van af te sluiten, met een traymenu (tonen, snel zoeken, starten bij opstarten, afsluiten) en een globale snelzoek-sneltoets die een compact zoekvenster opent.
- Optioneel starten bij OS-login.
- Mobiel gebruikt bottomnavigatie; desktop gebruikt een zijbalk met dezelfde bestemmingen.
- Gelokaliseerde UI; het product levert 13 talen.

### 3.2 Kluisgegevensmodel

Een map van categorienaam naar een geordende lijst van items, opgeslagen als één document.

Een item bevat een titel, het wachtwoord, een optionele notitie en een tijdstip van laatste wijziging. Alleen het wachtwoord
is ciphertext; de titel en de notitie worden opgeslagen als vertrouwelijke metadata. Een titel is uniek
binnen de categorie, en de lengte ervan is begrensd.

- Categorievolgorde is de volgorde van de mapsleutels; items staan nieuwste-eerst op wijzigingstijd.
- Eerste installatie zaait twee voorbeeldcategorieën.

### 3.3 Cryptografie en sleutelopslag

- Een kluissleutel van 32 bytes wordt bij eerste gebruik gegenereerd.
- Elk wachtwoord is authenticated encryption met een willekeurige nonce.
- De kluissleutel werd beschermd door platform secure storage; hardware-wrapping en aanwezigheid per gebruik
  komen in M2.

### 3.4 Functieset

| Gebied | Gedrag |
|------|-----------|
| Kluis | Categorieën, login-items, toevoegen / bewerken / verwijderen, verplaatsen tussen categorieën, unieke titels |
| Generator | Instelbare lengte en tekensets, sterkte-indicator, kopiëren |
| Beveiliging | Score plus lijst van zwakke / hergebruikte / oude wachtwoorden, doorklikken naar het item |
| Zoeken | Meerterm-matching met aangehaalde zinnen |
| Back-up | JSON-export en samenvoegen op wijzigingstijd |
| Vergrendeling | PIN-vergrendelingsscherm, optionele biometrie, automatische vergrendeling, handmatige vergrendeling |
| Accountsysteem | Geen: de kluis opent rechtstreeks, zonder aanmelding of extern profiel |
| Instellingen | Taal, thema, klembordinstellingen, gegevensbeheer |
| Profiel | Lokale gebruiksgegevens en aankoopherstel; geen accountlogin |

### 3.5 Betaalde ontgrendeling

- Eenmalige non-consumable aankoop: via de platformstores, of rechtstreeks voor de
  single-machine-build.
- Herstellen wordt ondersteund, inclusief offline gebruik van een reeds geverifieerd recht.

### 3.6 Verpakking

- Desktop- en mobiele builds worden geproduceerd uit één gedeelde pipeline.
- Elk platform wordt gedistribueerd via zijn eigen store en, waar van toepassing, een leveranciersdownload.
- Store-metadata en beleidspagina's worden per platform voorbereid.

---

## 4. Beslissingen die M0 overleefden

1. **Alleen-lokale kluis.** Geen server slaat de kluis of de sleutel op.
2. **Categorie → item-model.** Nog steeds de login-itemopslag (accountopslag); kluisitemtypen die in 2.3.8 zijn toegevoegd delen de opslag met hun eigen velden, en andere recordtypen krijgen hun eigen opslag.
3. **Authenticated encryption per geheim.** Nog steeds het primitief in elke latere mijlpaal.
4. **Eenmalige store-ontgrendeling.** Ongewijzigd; alleen de toestandsmachine van het recht werd versterkt.
5. **Geen accountsysteem.** De kluis opent rechtstreeks, zonder aanmelding, sociale login of extern profiel.
6. **Unieke titel per categorie.** Nog steeds afgedwongen door de versleutelde database in M3.
7. **13 talen.** Elke latere functie voegt strings toe aan alle talen.

---

## 5. Beperkingen die latere mijlpalen afdwongen

| Beperking | Opgelost door |
|------------|-----------|
| De kluissleutel werd alleen beschermd door OS secure storage | M2 — hardware-/OS-wrapping met een gebruikersgebaar |
| Ontsleutelde wachtwoorden leefden in onveranderlijke tekstwaarden die niet gewist kunnen worden | M1 — wisfunctie-buffers en beschermde invoer |
| Het klembord bewaarde gekopieerde geheimen onbeperkt | M1 — automatisch wissen |
| De hele kluis was één herschreven document | M3 — versleutelde relationele opslag |
| Back-up voldeed niet aan de vertrouwelijkheidslat voor een bestand dat het apparaat verlaat | M4 — verzegelde container |
| Overdracht voldeed niet aan de zero-trust-lat voor een onvertrouwd netwerk | M4 — geauthenticeerde post-quantumsessie |
| Geen authenticator-, wallet- of passkey-ondersteuning | M1, M5 / M6, M7 |

Elke latere mijlpaal verwijdert een concrete M0-zwakte in plaats van een functie omwille van zichzelf toe te voegen.

---

## 6. Componenten

| Verantwoordelijkheid | Rol |
|---------------|------|
| App-omhulsel | Navigatie, locale, opstarttaken, desktopintegratie |
| Kluis-UI | Categorielijst, item-editor, itemrijen, zoeken |
| Cryptografische service | Toegang tot kluissleutel en versleuteling per geheim |
| Vergrendelingsservice | PIN-verificatie en vergrendelingstoestand |
| Beveiligingsscoring | Leest alleen de accountopslag |
| Aankoopservices | Platform in-app purchase en rechtentoestand |
| Lokalisatie | Gedeelde stringcatalogi voor elke ondersteunde taal |

---

## 7. Security properties

- [x] Een gebruiker kan categorieën en items aanmaken, bewerken en verplaatsen tussen categorieën.
- [x] Wachtwoorden zijn ciphertext in rust en worden alleen ontsleuteld bij onthulling.
- [x] De app vergrendelt op verzoek en na de geconfigureerde inactiviteitsperiode.
- [x] De kluis gedraagt zich identiek op alle vier geleverde platforms met hetzelfde gegevensmodel.
- [x] Een store-aankoop ontgrendelt de betaalde oppervlakken en kan worden hersteld.
- [x] Er is geen account vereist voor gastgebruik.
- [x] Alle gebruikerszichtbare strings bestaan in de ondersteunde talen.

M0-eigenschappen zijn historisch: ze beschrijven wat is geleverd, niet een nieuw testplan.

---

## 8. Risico's meegenomen naar M1

- De kluissleutel is alleen zo veilig als het secure-storage-bestand (M2 sluit dit).
- Geheimenverwerking leunt op onveranderlijke tekst (M1 sluit dit).
- Herschrijvingen van het hele document riskeren gedeeltelijke schrijfacties en gegevensverlies (M3 sluit dit).
- Het back-uppad is een vertrouwelijkheidskloof (M4 sluit dit).
- Het recht wordt geverifieerd met de platformstore, of voor de single-machine-build tegen het
  entitlement-endpoint van de leverancier. Geaccepteerd: er is geen licentiedienst vóór de kluis, dus
  het product verkoopt gemak in plaats van een abonnement.

---

## 9. Provenance

Afgeleid van het geleverde gedrag van de releases 2.0–2.1 en de openbare releasegeschiedenis. Implementatie-identificatoren worden achtergehouden onder het openbaarmakingsmodel in de [index](../documentation-set.md).
