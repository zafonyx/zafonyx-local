# M0 — Foundation und Produkt-Shell

| | |
|---|---|
| **Releases** | 2.0 – 2.1 |
| **Status** | Shipped |
| **Depends on** | — |
| **Unlocks** | M1, M2, M3 |
| **Theme** | Local-first Passwortmanager auf vier Plattformen mit einmaligem Store-Unlock |

---

## 1. Ziel

Nutzbaren Manager auf Windows, macOS, iOS und Android liefern: lokaler Tresor, ruhend verschlüsselte Geheimnisse, kostenpflichtige Entsperrung per Einmalkauf im Store, kein Abo, kein Konto.

M0 ist die Basis, die folgende Meilensteine härten. Mehrere M0-Shortcuts motivieren M1–M4.

---

## 2. Problem

Funktionierende Shell vor Rechtfertigung der Security-Architektur:

- Vier Plattformen, Fenster, Systemtray, Packaging, unterschiedliche Store-Regeln.
- Tresor ohne Konto; Social Login optional.
- Kostenpflichtige Offline-Entsperrung, überlebt Reinstall ohne Lizenzserver.
- Einfaches Datenmodell: Kategorien von Login-Einträgen.

---

## 3. Design

### 3.1 Application shell

- Gemeinsame Flutter-Basis, geteilte Navigation.
- Desktop: Close-to-tray, Menü (Show, Quick Find, Launch at startup, Quit), globaler Such-Shortcut.
- Optionaler Start beim OS-Login.
- Mobil: Bottom-Navigation; Desktop: Sidebar, gleiche Ziele.
- Lokalisierte UI; 13 Sprachen.

### 3.2 Vault-Datenmodell

Karte Kategoriename → sortierte Eintragsliste, ein persistiertes Dokument.

Ein Eintrag: Titel, Passwort, optionale Notiz, letztes Update. Nur Passwort ist Ciphertext; Titel und Notiz = vertrauliche Metadaten. Eindeutiger Titel pro Kategorie, begrenzte Länge.

- Kategoriereihenfolge = Schlüsselreihenfolge; neueste Einträge zuerst.
- Erstinstallation: zwei Beispielkategorien.

### 3.3 Cryptography and key storage

- 32-Byte-Tresorschlüssel bei Erstnutzung erzeugt.
- Jedes Passwort: authentifizierte Verschlüsselung, Zufalls-Nonce.
- Schlüssel durch plattformsicheren Speicher geschützt; Hardware-Wrap und Presence kommen in M2.

### 3.4 Feature set

| Area | Behaviour |
|------|-----------|
| Vault | Kategorien, add/edit/delete, verschieben, eindeutige Titel |
| Generator | Länge und Zeichensätze, Stärkeanzeige, Kopieren |
| Security | Score + schwach/wiederverwendet/alt, Sprung zum Eintrag |
| Search | Multi-Term-Match, Anführungszeichen |
| Backup | JSON-Export, Merge nach Update-Datum |
| Lock | PIN-Screen, optionale Biometrie, Auto-Lock, manuell |
| Accounts | E-Mail, Google, Apple, Gast |
| Settings | Sprache, Theme, Clipboard, Datenverwaltung |
| Profile | Konto und Nutzungsinfos |

### 3.5 Paid unlock

- Einmaliger Non-Consumable-Kauf über Stores.
- Wiederherstellung unterstützt; Offline-Nutzung nach geprüfter Berechtigung.

### 3.6 Packaging

- Desktop- und Mobile-Builds aus gemeinsamer Pipeline.
- Native Store-Distribution und ggf. Publisher-Download.
- Metadaten und Policy-Seiten pro Plattform.

---

## 4. Decisions surviving M0

1. **Nur lokaler Tresor.** Kein Server speichert Tresor oder Schlüssel.
2. **Kategorie→Eintrag-Modell.** Bleibt Konten-Store in M5; andere Typen = separate Stores.
3. **Authentifizierte Verschlüsselung pro Geheimnis.** Primitive danach unverändert.
4. **Einzelner Store-Unlock.** Nur Härtung der Berechtigungs-State-Machine.
5. **Nutzung ohne Konto.** Gastmodus first-class.
6. **Eindeutiger Titel pro Kategorie.** Später durch verschlüsselte DB erzwungen (M3).
7. **13 Sprachen.** Jedes neue Feature fügt Strings überall hinzu.

---

## 5. Limitations forcing later milestones

| Limitation | Closed by |
|------------|-----------|
| Schlüssel nur durch OS Secure Storage geschützt | M2 — Hardware/OS-Wrap + Geste |
| Passwörter als nicht löschbare unveränderliche Strings | M1 — löschbare Puffer, geschützte Eingabe |
| Clipboard hielt Geheimnisse unbegrenzt | M1 — Auto-Clear |
| Ganzer Tresor als ein Dokument neu geschrieben | M3 — verschlüsselter relationaler Store |
| Backup unter Vertraulichkeitslatte für ausgehende Datei | M4 — versiegelter Container |
| Transfer unter Zero-Trust auf untrusted Netz | M4 — post-quanten-authentifizierte Session |
| Kein Authenticator, Wallet, Passkeys | M1, M5 / M6, M7 |

Jeder Folgemeilenstein entfernt eine konkrete M0-Schwäche.

---

## 6. Components

| Responsibility | Role |
|----------------|------|
| App shell | Navigation, Locale, Startaufgaben, Desktop-Integration |
| Vault UI | Kategorienliste, Editor, Zeilen, Suche |
| Crypto service | Tresorschlüssel-Zugriff, Verschlüsselung pro Geheimnis |
| Lock service | PIN-Prüfung, Lock-State |
| Security score | Liest nur Konten-Store |
| Purchase services | IAP und Berechtigung |
| Localization | String-Kataloge alle Sprachen |

---

## 7. Security properties

- [x] Kategorien und Einträge, Bearbeitung, Verschieben zwischen Kategorien.
- [x] Passwörter ciphertext at rest, Entschlüsselung nur bei Offenlegung.
- [x] Sperren auf Abruf und nach konfigurierter Inaktivität.
- [x] Identisches Verhalten auf allen vier shipped Plattformen.
- [x] Store-Kauf entsperrt kostenpflichtige Flächen, wiederherstellbar.
- [x] Kein Konto für Gast erforderlich.
- [x] Alle sichtbaren Strings in unterstützten Sprachen.

Historische M0-Properties: shipped Verhalten, kein neuer Testplan.

---

## 8. Risks carried to M1

- Schlüssel so sicher wie Secure-Storage-Datei (M2).
- Geheimnisse als unveränderliche Strings (M1).
- Ganzdokument-Rewrites → Teilwrites (M3).
- Backup-Pfad = Vertraulichkeitsloch (M4).
- Berechtigung store-verifiziert; kein Lizenzserver, akzeptiert.

---

## Provenance

Abgeleitet vom shipped Verhalten 2.0–2.1 und öffentlicher Historie. Implementierungs-IDs gemäß [Offenlegungsmodell](../documentation-set.md) zurückgehalten.