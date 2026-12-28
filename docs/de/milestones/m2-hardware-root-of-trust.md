# M2 — Hardware-Vertrauenswurzel

| | |
|---|---|
| **Version** | 2.2.7 |
| **Status** | Shipped auf Windows, macOS, iOS und Android; Linux ist Planned; Web wird nicht unterstützt |
| **Hängt ab von** | M0, M1 |
| **Schaltet frei** | M4 (Datenbankschlüssel-Ableitung), M7 (Plattform-Präsenz) |
| **Thema** | Tresorschlüssel für keinen Nutzer-Prozess ohne Präsenz nutzbar |

---

## 1. Ziel

Vor M2 ruhte der Tresorschlüssel im plattformsicheren Speicher. Das schützt vor einem anderen Nutzer oder einer anderen Maschine, nicht vor einem Prozess unter dem angemeldeten Nutzer. M2 ändert Ruheort und Freigabe:

- Tresorschlüssel von einem Schlüssel **gewrappt, der nicht exportiert** werden kann aus Security-Hardware oder OS-Vertrauensgrenze.
- Freigabe erfordert **Nutzerpräsenz** einmal pro App-Start.
- Kopierter App-Daten-Ordner auf Hardware-Plattform wertlos.

Der Tresor-Chiffretext ändert sich nicht. Schlüssel bleibt 32 Byte; Verschlüsselung pro Geheimnis unverändert.

---

## 2. Problem

Secure Storage schützt nur die Datei, nicht den Schlüssel:

| Situation | Vor M2 |
|-----------|-----------|
| Anderer Nutzer auf derselben Maschine | Geschützt |
| App-Daten auf andere Maschine kopiert | Geschützt |
| Malware unter angemeldetem Nutzer | **Schlüssel ohne Prompt lesbar** |
| Lockscreen oder Biometrie-Wechsel | **Kein Effekt — Angreifer öffnet nie UI** |

Die letzten beiden Zeilen erklären M2. Eine angezeigte Sperre ist keine Schlüsselgrenze: wer den Secure-Storage-Eintrag unter demselben Nutzer lesen kann, entschlüsselt den Tresor ohne Prompt.

**Anforderung:** Ein Prozess unter dem angemeldeten Nutzer darf den Disk-Schlüssel ohne anwesenden Nutzer nicht erhalten.

---

## 3. Design

### 3.1 Prinzip

Der Schlüssel ist gewrappt, nicht im Klartext gespeichert. Der Wrap-Schlüssel lebt in einer Sicherheitsgrenze, die die App nicht lesen kann; Unwrap durch Geste oder Geräteidentifikation.

Drei Eigenschaften:

1. **Nicht exportierbarer Wrap.** Wrap-Schlüssel nie kopierbar außerhalb des Geräts.
2. **Präsenzgesteuerte Freigabe.** Unwrap erfordert Biometrie, Geräte-ID oder Hardware-PIN — nicht nur Dateilesen.
3. **Stabiler Chiffretext.** Wrap-Änderung schreibt nie Tresorinhalt neu.

### 3.2 Fähigkeitsstufen

Statt Implementierung pro Plattform zielt das Produkt auf eine **Fähigkeitsstufe** und nimmt das Beste des Geräts. Stufen geordnet; Gerät nutzt höchste erreichbare.

| Stufe | Verwahrung | Präsenz | Kopierter App-Daten-Ordner |
|------|---------|----------|------------------------|
| A | Security-Chip | Biometrie oder OS-ID | Unwrap unmöglich |
| B | Security-Chip | Geräte-Credential-Abfrage | Unwrap unmöglich |
| C | Security-Chip | Anwendungs-PIN, im Chip verifiziert | Unmöglich; Hardware-Limit |
| D | OS-Keystore, kein Chip | OS-Geste | Kein stilles Unwrap; schwächer, wenn Profil kopiert |
| E | Memory-hard-PIN-Wrap | Anwendungs-PIN | Offline-Angriff; nur Untergrenze |

**Plattformabdeckung**

| Plattform | Verfügbare Verwahrung |
|----------|-------------------|
| Windows | Chip wenn vorhanden, mit oder ohne OS-Geste; sonst Keystore; PIN-Wrap-Untergrenze |
| macOS, iOS | Chip, Freigabe nach Geräteidentifikation |
| Android | Hardware-Speicher wenn vorhanden; PIN-Wrap auf Emulatoren oder ohne Hardware |
| Linux (Planned) | OS-Keystore mit PIN-Wrap. Chip-Stufe Planned |

Fähigkeitserkennung zur Laufzeit, nie Nutzer-Flag. Gerät mit Chip, aber ohne Schlüssel-Operation = ohne Chip behandelt.

### 3.3 Was gespeichert wird

Nur ein **Wrap-Datensatz** auf Disk:

- gewrappter Tresorschlüssel,
- gewählte Stufe und nicht-geheime Referenz zum Wrap-Schlüssel,
- wo möglich zweite Kopie unter Anwendungs-PIN für Reset bei vergessener PIN.

Der Datensatz enthält nie einen Klartextschlüssel oder eine lesbare PIN. Keine Serverkopie, kein Escrow.

### 3.4 Präsenz und Session

- **Einmal pro Start.** Geste beim Start, nicht bei jeder UI-Entsperrung.
- **UI-Sperre hält die Session.** Fenster sperren oder Tray-Resume wirft den Schlüssel nicht weg.
- **Neuer Prozess, neue Abfrage.**
- **Kein stilles Downgrade.** Abbruch lässt den Tresor gesperrt; keine schwächere Stufe im selben Versuch.

Nach Freigabe kein lang lebender Klartext in der Laufzeit. Auf Windows, macOS, iOS und Android in geschützter nativer Session; Dump ohne lesbaren Schlüssel. Linux: Prozessspeicher bis natives Backend.

### 3.5 PIN-Regeln

| Regel | Verhalten |
|------|-----------|
| Format | Begrenzte numerische PIN, Mindestlänge |
| Wann abgefragt | Einmal pro Start; nicht bei UI-Sperre oder Tray-Resume |
| Fehler | Nach begrenzter Anzahl aufeinanderfolgender Fehler kurze Pause; Erfolg setzt Zähler zurück |
| Hardware-Obergrenze | Auf Chip-Stufe erreichen Fehler auch das Hardware-Limit |
| PIN ändern | Re-Wrap desselben Schlüssels; Inhalt unverändert |
| PIN vergessen | Reset mit OS-Geste + versiegelter Kopie wenn unterstützt; sonst explizite Unverfügbarkeit |
| PIN gespeichert | Nie lesbar. Versiegelte Kopie wenn Chip erlaubt |

Länge, Fehleranzahl und Verzögerungen sind zurückgehaltene Tuning-Werte. Behauptungen beziehen sich auf obiges Verhalten.

### 3.6 Upgradepfad

Ein Tresor vor M2 wird beim ersten Start nach dem Upgrade migriert:

- bestehende Schlüssel auf der besten Stufe **gewrappt vor** jeder Löschung;
- neuer Wrap durch Unwrap und Vergleich verifiziert;
- erst dann der alte Eintrag entfernt;
- bei Fehler bleibt der alte Eintrag und der Tresor gesperrt.

Der Tresor wird nie mit einem neuen Schlüssel versehen, um einen Wrap-Fehler zu retten. Ein korrupter Datensatz lässt die App gesperrt ohne Ersatzschlüssel auf bestehenden Daten.

---

## 4. Entscheidungen und verworfene Alternativen

| Verworfen | Warum |
|--------|-----|
| Schlüssel ohne Autorisierung versiegeln | Jeder Prozess beim Boot könnte unwrappen |
| Keystore lesbar für jeden Nutzer-Prozess | Genau die Zielbedrohung |
| Biometrie-„success“-Flag als Barriere | Bindet Schlüssel nicht |
| Nur-Signatur-Primitiv | Kann nicht unwrappen |
| Lang lebender Klartext in der Laufzeit | Exponiert gegen Dumps |
| In-Speicher-Verschlüsselung mit anderem App-Geheimnis | Schlüssel und Entschlüsselung am selben Ort |
| PIN-Fallback nach abgebrochener Geste | Erlaubt lokalen Bypass |
| PIN in Tresoreintrag speichern | Vermischt Geräte-Credential und Daten |

---

## 5. Komponenten

Verantwortungsebene, keine Codestruktur:

| Verantwortung | Rolle |
|----------------|------|
| Fähigkeitserkennung | Zur Laufzeit erfüllbare Stufe |
| Schlüssel-Wrap | Wrap/Unwrap in Plattform-Grenze |
| Geschützte Session | Schlüssel ohne dauerhafte lesbare Kopie |
| PIN-Schutz | Setzen, ändern, verifizieren, zurücksetzen ohne lesbare Speicherung |
| Lebenszyklus | Start, Migration, Fehler, Sperre |
| Sperr-Dienst | Zustand, Limits, Nutzer-Meldungen |

Interne Struktur pro Plattform nicht veröffentlicht.

---

## 6. Security properties

- [x] Gestohlene Disk oder App-Daten-Kopie gibt auf Hardware-Plattform keinen Schlüssel.
- [x] Nutzer-Prozess erhält den Schlüssel ohne Genehmigung nicht.
- [x] Präsenz-Abbruch lässt den Tresor gesperrt, keine schwächere Stufe in diesem Versuch.
- [x] Nach erfolgreichem Start fordert UI-Sperre oder Tray-Resume nicht erneut auf und wirft den Schlüssel nicht weg.
- [x] Der Schlüssel ruht auf Hardware-Plattform nicht lesbar in der Laufzeit.
- [x] Fehlender oder fehlgeschlagener Chip degradiert auf dokumentierte Stufe ohne App-Bruch.
- [x] Korrupter Wrap hält den Tresor gesperrt ohne Ersatzschlüssel.
- [x] PIN-Änderung erhält Tresor ohne Unterbrechung.
- [x] Jede Version auf echten Geräten pro Stufe getestet, inkl. ohne Chip.

---

## 7. Risiken und offene Punkte

| Risiko / Lücke | Status |
|------------|--------|
| Bereits kompromittierter Prozess während Operation | **Außerhalb des Umfangs akzeptiert** |
| Nur-PIN-Stufe offline angreifbar | Ohne Hardware akzeptiert; Setup-Screen |
| Keine Chip-Stufe auf Linux (Planned) | Bekannte Lücke für die geplante Plattform; die Behauptung „Hardware-versiegelt“ gilt dokumentiert nur für Windows, macOS, iOS und Android |
| Präsenz nach Registrierung entfernt | Fallback auf aktuelle Gerätefähigkeit |
| Vergessene PIN ohne OS-Geste und keine versiegelte Kopie | Nicht wiederherstellbar; explizite Meldung |
| Kompromittiertes OS | Außerhalb des Umfangs |

---

## Provenance

Abgeleitet vom ausgelieferten Verhalten 2.2.7 und öffentlicher Historie. API-Wahl, interne Struktur, Keystore-Namen und native Sequenzen unter [Offenlegungsmodell](../documentation-set.md) zurückgehalten.
