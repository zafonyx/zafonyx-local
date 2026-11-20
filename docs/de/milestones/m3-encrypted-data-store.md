# M3 — Verschlüsselter Datenspeicher

| | |
|---|---|
| **Version** | 2.2.8 |
| **Status** | Shipped |
| **Hängt ab von** | M0, M1 |
| **Schaltet frei** | M4 (transaktionales Merge-Ziel), M5 / M6 (Stores pro Datensatz) |
| **Thema** | Ganzdokument-Tresor durch verschlüsselten relationalen Store mit verifizierter Migration ersetzen |

---

## 1. Ziel

Von zwei verschlüsselten Dokumenten zu verschlüsseltem Store mit Schreibvorgängen pro Datensatz und einmaliger verifizierter Migration. Nach Migration ist der Store die einzige Quelle der Wahrheit; alte Dokumente gelöscht.

Das Geheimnis-Format bleibt unverändert: Passwörter und Auth-Geheimnisse bleiben authentifiziert unter dem Tresorschlüssel. Nur der Container ändert sich.

---

## 2. Problem

Konten und Authenticator waren je ein gespeichertes Ganzdokument.

| Problem | Konsequenz |
|---------|-------------|
| Jedes Speichern schrieb den ganzen Tresor | Teilwrite riskierte alles |
| Keine Transaktionen | Fehlgeschlagene Bearbeitung → inkonsistente Links |
| Zwei unabhängige Dokumente | Konto/Eintrag/Auth-Links konnten divergieren |
| Keine Abfrage pro Datensatz | Laden und Suche materialisierten alles |
| Keine Einschränkungen | Duplikat-Titel und verwaiste Links nur in App-Code |

Der Store hat einen eigenen abgeleiteten Schlüssel: Datenbankschlüssel ≠ Tresorschlüssel.

---

## 3. Design

### 3.1 Datenbank und Schlüssel

- Eine verschlüsselte Datenbank pro Gerät.
- Build ohne bestätigte Verschlüsselung weigert Öffnen statt Klartext.
- Der Datenbankschlüssel **ist nicht** der Tresorschlüssel; nur für diesen Zweck abgeleitet.
- Ableitung in der Plattform-Schlüssel-Schicht wenn Chip verfügbar, damit der Tresorschlüssel nicht in die App-Laufzeit gelangt (Linux: einmalig im Prozess wenn geliefert).

### 3.2 Datenmodell

Ein Datensatz pro Typ, plus Schema-Versions-Metadaten und Migrationsstatus.

Eigenschaften:

- Kategorien, Einträge, Authenticator = separate Datensätze; ein Schreiben berührt nur Geändertes.
- Kategorie: stabile ID; Umbenennen/Neuordnen ohne Einträge umzuziehen.
- Eindeutige Titel pro Kategorie, vom Store erzwungen.
- Auth-Datensatz: höchstens ein verknüpfter Eintrag; Umbenennen/Verschieben ohne Folge-Schreibvorgang.
- Eintrag löschen: Auth ablösen ohne Löschen.
- Referentielle Integrität durch Store.

Spaltendefinitionen, Indizes, ID-Kodierung: zurückgehalten.

### 3.3 Zugriffsschicht

- Alle Lese-/Schreibvorgänge durch eine Schicht; kein Screen oder Import direkt zur Engine.
- Kategorie-, Eintrag-, Auth-Operationen mit den Invarianten oben.
- Nach Migration: kein Lese-/Schreib-Fallback auf das Pre-2.2.8-Format.

### 3.4 Migration

Pre-2.2.8-Migration: **verifiziert, reversibel, einmalig** beim Store-Öffnen.

1. **Import in einer Transaktion.** Teilimport unmöglich.
2. **Vor Vertrauen verifizieren.** Vollständiges erneutes Lesen und Vergleich zur Quelle.
3. **Quelle bis Erfolg behalten.** Fehler → Import abgebrochen, altes Format autoritativ, nächste Öffnung wiederholt.

Altes Format erst nach erfolgreicher Verifikation gelöscht. Unvollständige Migration: altes Format behalten, Zustand signalisiert.

Verifikationsschritte, IDs, Reihenfolge: Detail zurückgehalten.

### 3.5 Fehler und Zurücksetzen

- Unlesbarer Store oder Schlüssel: Der Sperrbildschirm erklärt und bietet einen explizit bestätigten Reset.
- Reset nutzerinitiiert; kein stilles oder automatisches Löschen.
- Korrupter Store erzeugt nie Ersatzschlüssel auf bestehenden Daten.

---

## 4. Entscheidungen und verworfene Alternativen

| Entscheidung | Warum |
|----------|-----|
| Normalisierte Datensätze | Gezielte Schreibvorgänge, Store-Einschränkungen, transaktionale Links |
| Stabile Kategorie-IDs | Umbenennungen ohne Einträge umzuziehen |
| Titel-Eindeutigkeit im Store | Regel von jedem Pfad nicht verletzbar |
| Eins-zu-eins Auth-Link | Umbenennen/Verschieben ohne Nacharbeiten |
| Zweckableitung | Datenbankschlüssel ≠ Tresorschlüssel |
| Ableitung in der Schlüssel-Schicht wenn Chip | Tresorschlüssel aus der App-Laufzeit heraus |
| Verifizierter Import, dann Bereinigung | Altes Format autoritativ bis zum Beweis |
| Expliziter Reset-Dialog | Korrupter Store blockiert nicht still |

Verworfen: alte Dokumente als Lese-Fallback; inline migrierte vererbte Auth-Felder.

---

## 5. Komponenten

| Verantwortung | Rolle |
|----------------|------|
| Store-Dienst | Öffnen, Schlüssel, Schema-Version, Migration, Reset-Signal |
| Schlüsselableitung | Zweckableitung vom Tresorschlüssel |
| Zugriffsschicht | Operationen mit Invarianten |
| Reset-Dialog | Erklärt unlesbaren Tresor, bestätigt Reset |
| Accounts-UI | Lesen/Schreiben über die Zugriffsschicht |

---

## 6. Security properties

- [x] Der erste Pre-2.2.8-Start importiert alle Kategorien, Einträge und Auth in den verschlüsselten Store.
- [x] Neuer Store-Inhalt = Quelle (Konto, Titel, Chiffretext, Links, Reihenfolge).
- [x] Altes Format erst nach erfolgreicher Verifikation gelöscht.
- [x] Verifikationsfehler: altes Format autoritativ, kein Verlust.
- [x] Unverschlüsselter Store öffnet nicht.
- [x] Datenbankschlüssel ≠ Tresorschlüssel.
- [x] Duplikat-Titel von jedem Pfad abgelehnt.
- [x] Umbenennen/Verschieben bricht den Auth-Link nicht.
- [x] Unlesbarer Store → Erklärung und expliziter Reset, nie stilles Löschen.

---

## 7. Risiken und offene Punkte

| Risiko | Minderung |
|------|------------|
| Migrations-Bug verliert Daten | Einzeltransaktion, vollständige Verifikation, Rollback, Quelle behalten |
| Duplikat-Titel altes Format | Neuerer gewinnt; Kollision signalisiert |
| Fehlende Krypto-Schicht | Weigerung zu öffnen |
| Verwaister Datenbankschlüssel-Wechsel | Ableitung vom Tresorschlüssel |
| Linux: Ableitung im Prozess | Planned akzeptiert; Tresorschlüssel kurz im Speicher |
| Schema-Evolution | Store-Version; additive transaktionale Upgrades |

---

## Provenance

Abgeleitet vom ausgelieferten Verhalten 2.2.8 und öffentlicher Historie. Schemata, Speicher-Schlüssel und Migrationscode unter [Offenlegungsmodell](../documentation-set.md) zurückgehalten.
