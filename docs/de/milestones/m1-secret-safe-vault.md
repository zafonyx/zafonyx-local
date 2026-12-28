# M1 — Geheimnissicherer Tresor

| | |
|---|---|
| **Versionen** | 2.2.0 – 2.2.7 |
| **Status** | Shipped |
| **Hängt ab von** | M0 |
| **Schaltet frei** | M2, M3 |
| **Thema** | Klartext-Geheimnisse nicht mehr als unveränderliche Strings; integrierter Authenticator |

---

## 1. Ziel

Secret-Handling verteidigbar machen vor Hardware-Custody:

- Entschlüsseltes Passwort oder PIN in löschbarem Byte-Puffer, nicht unveränderlicher String.
- Kopierte Geheimnisse bleiben nicht unbegrenzt in der Zwischenablage.
- Auth-Seeds wie Passwörter geschützt, mit Konten verknüpfbar.
- Sicher publizierbarer Produktname.

M1 ändert nicht, wo der Tresorschlüssel ruht (M2).

---

## 2. Problem

M0 hielt Passwörter als unveränderliche Strings (nicht löschbar, Überleben GC und Dumps). Drei Lücken: Text-Widget-Eingabe, permanentes Clipboard, keine TOTP-Codes in der App.

---

## 3. Design

### 3.1 Integrierter Authenticator

Datensatzmodell: ID, Label, Issuer, verschlüsseltes Geheimnis, Algorithmus/Ziffern/Periode (importgetreu), optionaler Eintrags-Link, Timestamp. Separater Auth-Store; bidirektionaler Link gepflegt.

Import: Generierung, Paste, Provisioning-URI, QR mobil, Bild Desktop, Massenimport bekannter Formate mit Prüfung, Deduplizierung, Ignorieren von Zählern mit Hinweis.

Navigation: Desktop-Ziel; mobil von Securities und Generator.

### 3.2 Byte-basierte Geheimnisbehandlung

- Löschbarer Puffer, ein Owner, keine unveränderliche String-Konversion im Tresorfluss.
- PIN: dediziertes Pad, Ziffern in Puffer, Verifikation auf Bytes.
- Passwort: geschütztes Feld, Paste, Löschen nach Speichern.
- Verworfen: Off-Heap (nur Mobile-Abdeckung).

### 3.3 Clipboard-Hygiene

- Ein Clipboard-Service; Option überschreiben dann löschen; OS-Historie-Purge wo möglich.

### 3.4 Bildschirm-Härtung und Diagnose

- Screenshot-Blockierung wo erlaubt; Release-Builds starten unter angehängtem Debugger nicht, Prüfung vor Öffnen von Tresor oder Schlüssel; Crashes ohne Tresor und Clipboard.

### 3.5 Release-Qualitätsarbeit

- Auto-Start; integrierter Support; **2.2.6** Produktumbenennung, Package-Identität erhalten.
- **2.3.3 — Clipboard-Steuerung.** Armed Delivery schützt das automatische Kopieren unter Windows, ohne
  das Clipboard zu beschreiben; Clipboard-Lebensdauern sind pro Kopierart begrenzt, und ein Clipboard-Aus-Schalter
  stoppt das Kopieren; die Schnellsuche lernt, welche Eintragstypen und Kennungen auszublenden sind.

---

## 4. Entscheidungen und verworfene Alternativen

| Entscheidung | Warum |
|----------|-----|
| Getrennte Auth-Datensätze | Geheimnis ohne Eintrag; nicht-geheime Referenz auf Konto |
| Import-Parameter ehren | Codes identisch zur Quell-App |
| Kein neuer mobiler Tab | Links von Securities reichen |
| Nur Bytes, kein Off-Heap | Off-Heap Desktop unvollständig |
| Clipboard überschreiben dann löschen | Nur Löschen lässt den Manager bestehen |

---

## 5. Komponenten

Auth, Code-Generierung, QR, Auth-UI, sichere Puffer, geschützte Eingabe, Sperre, Clipboard, Navigation.

---

## 6. Security properties

- [x] Generierung, Import, QR, Massenimport mit Prüfung und Duplikat-/Zähler-Ablehnung.
- [x] Importierte Codes = Quelle für Algorithmus/Ziffern/Periode wenn nicht Standard.
- [x] Auth-Geheimnisse im Ruhezustand verschlüsselt; Codes nur im Speicher oder Clipboard.
- [x] Konto ↔ Auth-Link; Code-Kopie vom verknüpften Eintrag.
- [x] Nie unveränderlicher String für entschlüsseltes Geheimnis im Tresorfluss.
- [x] Clipboard Auto-Clear; In-place-Update nach Umbenennung.

---

## 7. Risiken und verbleibende Lücken

Kurze Text-IME, Paste, OS-Manager außerhalb App akzeptiert. Löschbare Puffer nicht Off-Heap akzeptiert. Ganzdokument-Auth geschlossen in M3; gleicher Nutzer liest Schlüssel in M2.

---

## Provenance

Abgeleitet vom ausgelieferten Verhalten 2.2.0–2.2.7, Eingabe- und Clipboard-Arbeit. IDs unter [Offenlegungsmodell](../documentation-set.md) zurückgehalten.
