# M3 — Encrypted data store

| | |
|---|---|
| **Release** | 2.2.8 |
| **Status** | Shipped |
| **Depends on** | M0, M1 |
| **Unlocks** | M4 (transactional merge target), M5 / M6 (per-record stores) |
| **Theme** | Ganzdokument-Tresor durch verschlüsselten relationalen Store mit verifizierter Migration ersetzen |

---

## 1. Ziel

Von zwei verschlüsselten Dokumenten zu verschlüsseltem Store mit Schreibvorgängen pro Datensatz und einmaliger verifizierter Migration. Nach Migration ist der Store einzige Source of Truth; alte Dokumente gelöscht.

Secret-Format unverändert: Passwörter und Auth-Secrets bleiben authentifiziert unter Tresorschlüssel. Nur der Container ändert sich.

---

## 2. Problem

Konten und Authenticator waren je ein gespeichertes Ganzdokument.

| Problem | Consequence |
|---------|-------------|
| Jedes Save schrieb ganzen Tresor | Teilwrite riskierte alles |
| Keine Transaktionen | Fehlgeschlagene Edit → inkonsistente Links |
| Zwei unabhängige Dokumente | Konto/Eintrag/Auth-Links konnten divergieren |
| Keine Query pro Datensatz | Load und Search materialisierten alles |
| Keine Constraints | Duplikat-Titel und verwaiste Links nur in App-Code |

Der Store hat eigene abgeleitete Schlüssel: Database key ≠ Tresorschlüssel.

---

## 3. Design

### 3.1 Database and keys

- Eine verschlüsselte Datenbank pro Gerät.
- Build ohne bestätigte Verschlüsselung weigert Öffnen statt Klartext.
- Database key **ist nicht** Tresorschlüssel; nur für diesen Zweck abgeleitet.
- Ableitung in Plattform-Key-Layer wenn Chip verfügbar, damit Tresorschlüssel nicht in App-Runtime (Linux: einmalig im Prozess wenn geliefert).

### 3.2 Data model

Ein Datensatzsatz pro Typ, plus Schema-Versions-Metadaten und Migrationsstatus.

Properties:

- Kategorien, Einträge, Authenticator = separate Datensätze; Write berührt nur Geändertes.
- Kategorie: stabile ID; Rename/Reorder ohne Einträge umzuzeigen.
- Eindeutige Titel pro Kategorie, vom Store erzwungen.
- Auth-Datensatz: höchstens ein verknüpfter Eintrag; Rename/Move ohne Follow-up-Write.
- Eintrag löschen: Auth detach ohne Löschen.
- Referentielle Integrität durch Store.

Spaltendefinitionen, Indizes, ID-Encoding: zurückgehalten.

### 3.3 Access layer

- Alle Reads/Writes durch eine Schicht; kein Screen oder Import direkt zum Engine.
- Kategorie-, Eintrag-, Auth-Ops mit Invarianten oben.
- Nach Migration: kein Fallback Read/Write Pre-2.2.8-Format.

### 3.4 Migration

Pre-2.2.8-Migration: **verifiziert, reversibel, einmalig** beim Store-Öffnen.

1. **Import in einer Transaktion.** Partial import unmöglich.
2. **Vor Vertrauen verifizieren.** Vollständiger Reread und Vergleich zur Quelle.
3. **Quelle bis Erfolg behalten.** Fehler → Import abgebrochen, altes Format autoritativ, nächste Öffnung wiederholt.

Altes Format erst nach erfolgreicher Verifikation gelöscht. Unvollständige Migration: altes Format behalten, Zustand signalisiert.

Verifikationsschritte, IDs, Reihenfolge: Detail zurückgehalten.

### 3.5 Failure and reset

- Unlesbarer Store oder Schlüssel: Lock-Screen erklärt und bietet explizit bestätigten Reset.
- Reset nutzerinitiiert; kein stilles oder automatisches Löschen.
- Korrupter Store erzeugt nie Ersatzschlüssel auf bestehenden Daten.

---

## 4. Decisions and rejected alternatives

| Decision | Why |
|----------|-----|
| Normalisierte Datensätze | Targeted writes, Store constraints, transaktionale Links |
| Stabile Kategorie-IDs | Renames ohne Einträge umzuzeigen |
| Titel-Eindeutigkeit im Store | Regel von jedem Pfad nicht verletzbar |
| Eins-zu-eins Auth-Link | Rename/Move ohne Follow-up |
| Purpose derivation | Database key ≠ vault key |
| Ableitung in Key-Layer wenn Chip | Vault key aus App-Runtime |
| Verifizierter Import dann Purge | Altes Format autoritativ bis Beweis |
| Expliziter Reset-Dialog | Korrupter Store blockiert nicht still |

Verworfen: alte Dokumente als Read-Fallback; inline migrierte vererbte Auth-Felder.

---

## 5. Components

| Responsibility | Role |
|----------------|------|
| Store service | Open, keys, schema version, migration, reset signal |
| Key derivation | Purpose derivation from vault key |
| Access layer | Ops with invariants |
| Reset dialogue | Erklärt unreadable vault, bestätigt reset |
| Accounts UI | Read/write via access layer |

---

## 6. Security properties

- [x] Erster Pre-2.2.8-Launch importiert alle Kategorien, Einträge und Auth in verschlüsselten Store.
- [x] Neuer Store-Inhalt = Quelle (Konto, Titel, Ciphertext, Links, Order).
- [x] Altes Format erst nach erfolgreicher Verifikation gelöscht.
- [x] Verifikationsfehler: altes Format autoritativ, kein Verlust.
- [x] Unverschlüsselter Store öffnet nicht.
- [x] Database key ≠ vault key.
- [x] Duplikat-Titel von jedem Pfad abgelehnt.
- [x] Rename/Move bricht Auth-Link nicht.
- [x] Unlesbarer Store → Erklärung und expliziter Reset, nie stilles Löschen.

---

## 7. Risks and open items

| Risk | Mitigation |
|------|------------|
| Migrations-Bug verliert Daten | Einzeltransaktion, Full verify, Rollback, Quelle behalten |
| Duplikat-Titel altes Format | Neuerer gewinnt; Kollision signalisiert |
| Fehlende Crypto-Schicht | Weigerung zu öffnen |
| Orphan database key change | Ableitung vom vault key |
| Linux: Ableitung im Prozess | Planned akzeptiert; vault key kurz im Speicher |
| Schema-Evolution | Store-Version; additive transaktionale Upgrades |

---

## Provenance

Abgeleitet vom shipped Verhalten 2.2.8 und öffentlicher Historie. Schemata, Storage-Keys und Migrationscode unter [Offenlegungsmodell](../documentation-set.md) zurückgehalten.