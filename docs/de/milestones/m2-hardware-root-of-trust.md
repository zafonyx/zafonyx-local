# M2 — Hardware root of trust

| | |
|---|---|
| **Release** | 2.2.7 |
| **Status** | Shipped on Windows, macOS, iOS, and Android; Linux is Planned; web is not supported |
| **Depends on** | M0, M1 |
| **Unlocks** | M4 (database key derivation), M7 (platform presence) |
| **Theme** | Tresorschlüssel für keinen User-Prozess ohne Presence nutzbar |

---

## 1. Ziel

Vor M2 ruhte der Tresorschlüssel im plattformsicheren Speicher. Das schützt vor anderem User oder anderer Maschine, nicht vor einem Prozess unter dem angemeldeten User. M2 ändert Ruheort und Freigabe:

- Tresorschlüssel von einem Schlüssel **gewrappt, der nicht exportiert** werden kann aus Security-Hardware oder OS-Trust-Boundary.
- Freigabe erfordert **User Presence** einmal pro App-Start.
- Kopierter App-Daten-Ordner auf Hardware-Plattform wertlos.

Tresor-Ciphertext ändert sich nicht. Schlüssel bleibt 32 Byte; Verschlüsselung pro Secret unverändert.

---

## 2. Problem

Secure Storage schützt nur die Datei, nicht den Schlüssel:

| Situation | Before M2 |
|-----------|-----------|
| Anderer User auf derselben Maschine | Geschützt |
| App-Daten auf andere Maschine kopiert | Geschützt |
| Malware unter angemeldetem User | **Schlüssel ohne Prompt lesbar** |
| Lockscreen oder Biometrie-Wechsel | **Kein Effekt — Angreifer öffnet nie UI** |

Die letzten beiden Zeilen erklären M2. Angezeigtes Lock ist keine Key-Grenze: wer Secure-Storage-Eintrag unter demselben User lesen kann, entschlüsselt Tresor ohne Prompt.

**Anforderung:** Prozess unter angemeldetem User darf Disk-Schlüssel ohne anwesenden Nutzer nicht erhalten.

---

## 3. Design

### 3.1 Principle

Schlüssel ist wrapped, nicht im Klartext gespeichert. Wrap key lebt in einer Security Boundary, die die App nicht lesen kann; Unwrap durch Geste oder Device Identification.

Drei Properties:

1. **Non-exportable wrap.** Wrap key nie kopierbar off-device.
2. **Presence-gated release.** Unwrap erfordert Biometrie, Device ID oder Hardware-PIN — nicht nur Dateilesen.
3. **Stable ciphertext.** Wrap-Änderung schreibt nie Tresorinhalt neu.

### 3.2 Capability tiers

Statt Implementierung pro Plattform zielt das Produkt auf eine **Fähigkeitsstufe** und nimmt das Beste des Geräts. Stufen geordnet; Gerät nutzt höchste erreichbare.

| Tier | Custody | Presence | Copied app-data folder |
|------|---------|----------|------------------------|
| A | Security chip | Biometrics or OS ID | Cannot unwrap |
| B | Security chip | Device credential prompt | Cannot unwrap |
| C | Security chip | Application PIN, verified in chip | Cannot; hardware limit |
| D | OS keystore, no chip | OS gesture | Not silent unwrap; weaker if profile copied |
| E | Memory-hard PIN wrap | Application PIN | Offline attack; floor only |

**Platform coverage**

| Platform | Available custody |
|----------|-------------------|
| Windows | Chip if present, with or without OS gesture; keystore else; PIN wrap floor |
| macOS, iOS | Chip, released after device identification |
| Android | Hardware storage if present; PIN wrap on emulators or without hardware |
| Linux (Planned) | OS keystore with PIN wrap. Chip tier Planned |

Capability detection zur Laufzeit, nie User-Flag. Gerät mit Chip ohne Key-Op = ohne Chip behandelt.

### 3.3 What is stored

Nur ein **wrap record** auf Disk:

- gewrappter Tresorschlüssel,
- gewählte Stufe und nicht-geheime Referenz zum Wrap key,
- wo möglich zweite Kopie unter Application PIN für Reset bei vergessener PIN.

Record nie Klartextschlüssel oder lesbare PIN. Keine Serverkopie, kein Escrow.

### 3.4 Presence and session

- **Einmal pro Start.** Geste beim Launch, nicht bei jedem UI-Unlock.
- **UI-Lock hält Session.** Fenster sperren oder Tray-Resume wirft Schlüssel nicht weg.
- **Neuer Prozess, neue Prompt.**
- **Kein stilles Downgrade.** Abbruch lässt Tresor gesperrt; kein schwächerer Tier in derselben Versuch.

Nach Freigabe kein lang lebender Klartext im Runtime. Auf Windows, macOS, iOS, Android in geschützter nativer Session; Dump ohne lesbaren Schlüssel. Linux: Prozessspeicher bis natives Backend.

### 3.5 PIN rules

| Rule | Behaviour |
|------|-----------|
| Format | Begrenzte numerische PIN, Mindestlänge |
| When asked | Einmal pro Start; nicht bei UI-Lock oder Tray-Resume |
| Failures | Nach begrenzter Anzahl aufeinanderfolgender Fehler kurze Pause; Erfolg setzt Zähler zurück |
| Hardware cap | Auf Chip-Stufe erreichen Fehler auch Hardware-Limit |
| Change PIN | Re-wrap derselben Schlüssel; Inhalt unverändert |
| Forgot PIN | Reset mit OS-Geste + sealed copy wenn unterstützt; sonst explizite Unverfügbarkeit |
| PIN stored | Nie lesbar. Sealed copy wenn Chip erlaubt |

Länge, Fehleranzahl und Delays sind zurückgehaltene Tuning-Werte. Behauptungen beziehen sich auf obiges Verhalten.

### 3.6 Upgrade path

Tresor vor M2 wird beim ersten Launch nach Upgrade migriert:

- bestehende Schlüssel am besten Tier **gewrappt vor** jeder Löschung;
- neuer Wrap durch Unwrap und Vergleich verifiziert;
- erst dann alte Eintrag entfernt;
- bei Fehler bleibt alte Eintrag und Tresor gesperrt.

Tresor wird nie re-keyed um Wrap-Fehler zu retten. Korrupter Record lässt App gesperrt ohne Ersatzschlüssel auf bestehenden Daten.

---

## 4. Decisions and rejected alternatives

| Rejected | Why |
|--------|-----|
| Seal key without authorization | Jeder Prozess beim Boot könnte unwrappen |
| Keystore lesbar für jeden User-Prozess | Genau die Zielbedrohung |
| Biometrie-„success“-Flag als Barriere | Bindet Schlüssel nicht |
| Sign-only primitive | Kann nicht unwrappen |
| Lang lebender Klartext im Runtime | Exponiert gegen Dumps |
| In-memory encrypt mit anderem App-Secret | Schlüssel und Decrypt co-lokalisiert |
| PIN-Fallback nach abgebrochener Geste | Erlaubt lokalen Bypass |
| PIN in Tresoreintrag speichern | Vermischt Device Credential und Daten |

---

## 5. Components

Verantwortungsebene, keine Codestruktur:

| Responsibility | Role |
|----------------|------|
| Capability detection | Zur Laufzeit erfüllbare Stufe |
| Key wrapping | Wrap/Unwrap in Plattform-Boundary |
| Protected session | Schlüssel ohne durable lesbare Kopie |
| PIN guard | Set, change, verify, reset ohne lesbare Speicherung |
| Lifecycle | Start, migration, failure, lock |
| Lock service | State, limits, User-Messages |

Interne Struktur pro Plattform nicht veröffentlicht.

---

## 6. Security properties

- [x] Gestohlene Disk oder App-Daten-Kopie gibt auf Hardware-Plattform keinen Schlüssel.
- [x] User-Prozess erhält Schlüssel ohne Genehmigung nicht.
- [x] Presence-Abbruch lässt Tresor gesperrt, kein schwächerer Tier in dieser Versuch.
- [x] Nach erfolgreichem Start repromptet UI-Lock oder Tray-Resume nicht und wirft Schlüssel nicht weg.
- [x] Schlüssel ruht nicht lesbar im Runtime auf Hardware-Plattform.
- [x] Fehlender oder fehlgeschlagener Chip degradiert auf dokumentierte Stufe ohne App-Bruch.
- [x] Korrupter Wrap hält Tresor gesperrt ohne Ersatzschlüssel.
- [x] PIN-Änderung erhält Tresor ohne Unterbrechung.
- [x] Jede Version auf echten Geräten pro Stufe getestet, inkl. ohne Chip.

---

## 7. Risks and open items

| Risk / gap | Status |
|------------|--------|
| Bereits kompromittierter Prozess während Operation | **Außerhalb Scope akzeptiert** |
| Nur-PIN-Stufe offline angreifbar | Ohne Hardware akzeptiert; Setup-Screen |
| Keine Chip-Stufe auf Linux (Planned) | Bekannte Lücke; Hardware-Claim begrenzt |
| Presence nach Enrollment entfernt | Fallback auf aktuelle Gerätefähigkeit |
| Vergessene PIN ohne OS-Geste und keine sealed copy | Nicht recoverable; explizite Message |
| Kompromittiertes OS | Außerhalb Scope |

---

## Provenance

Abgeleitet vom shipped Verhalten 2.2.7 und öffentlicher Historie. API-Wahl, interne Struktur, Keystore-Namen und native Sequenzen unter [Offenlegungsmodell](../documentation-set.md) zurückgehalten.