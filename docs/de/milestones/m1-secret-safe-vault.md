# M1 — Secret-safe vault

| | |
|---|---|
| **Releases** | 2.2.0 – 2.2.7 |
| **Status** | Shipped |
| **Depends on** | M0 |
| **Unlocks** | M2, M3 |
| **Theme** | Klartext-Geheimnisse nicht mehr als unveränderliche Strings; integrierter Authenticator |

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

### 3.1 Integrated authenticator

Datensatzmodell: ID, Label, Issuer, verschlüsseltes Secret, Algorithmus/Digits/Period (importgetreu), optionaler Eintrags-Link, Timestamp. Separater Auth-Store; bidirektionaler Link gepflegt.

Import: Generierung, Paste, Provisioning-URI, QR mobil, Bild Desktop, Bulk-Import bekannter Formate mit Review, Deduplizierung, Ignorieren von Countern mit Hinweis.

Navigation: Desktop-Ziel; mobil von Securities und Generator.

### 3.2 Byte-only secret handling

- Löschbarer Puffer, ein Owner, keine unveränderliche String-Konversion im Tresorfluss.
- PIN: dediziertes Pad, Ziffern in Puffer, Verifikation auf Bytes.
- Passwort: geschütztes Feld, Paste, Clear nach Save.
- Verworfen: Off-Heap (nur Mobile-Abdeckung).

### 3.3 Clipboard hygiene

- Ein Clipboard-Service; Option überschreiben dann löschen; OS-Historie-Purge wo möglich.

### 3.4 Screen hardening and diagnostics

- Screenshot-Block wo erlaubt; Crashes ohne Tresor und Clipboard.

### 3.5 Release quality work

- Auto-Start; integrierter Support; **2.2.6** Produktumbenennung, Package-Identität erhalten.

---

## 4. Decisions and rejected alternatives

| Decision | Why |
|----------|-----|
| Separate auth records | Secret ohne Eintrag; nicht-geheime Referenz auf Konto |
| Import-Parameter ehren | Codes identisch zur Quell-App |
| Kein neuer mobiler Tab | Links von Securities reichen |
| Nur Bytes, kein Off-Heap | Off-Heap Desktop unvollständig |
| Clipboard überschreiben dann löschen | Nur Löschen lässt Manager |

---

## 5. Components

Auth, Code-Generierung, QR, Auth-UI, Secure Buffers, geschützte Eingabe, Lock, Clipboard, Navigation.

---

## 6. Security properties

- [x] Generierung, Import, QR, Bulk mit Review und Duplikat/Counter-Ablehnung.
- [x] Importierte Codes = Quelle für Algo/Digits/Period wenn nicht Default.
- [x] Auth-Secrets ciphertext at rest; Codes nur im Speicher oder Clipboard.
- [x] Konto ↔ Auth-Link; Code-Kopie vom verknüpften Eintrag.
- [x] Nie unveränderlicher String für entschlüsseltes Secret im Tresorfluss.
- [x] Clipboard Auto-Clear; In-place-Update nach Umbenennung.

---

## 7. Risks and residual gaps

Kurze Text-IME, Paste, OS-Manager außerhalb App akzeptiert. Löschbare Puffer nicht Off-Heap akzeptiert. Ganzdokument-Auth geschlossen in M3; gleicher User liest Key in M2.

---

## Provenance

Abgeleitet vom shipped Verhalten 2.2.0–2.2.7, Eingabe- und Clipboard-Arbeit. IDs unter [Offenlegungsmodell](../documentation-set.md) zurückgehalten.