# M0 — Grundlage und Produkt-Shell

| | |
|---|---|
| **Versionen** | 2.0 – 2.1 |
| **Status** | Shipped |
| **Hängt ab von** | — |
| **Schaltet frei** | M1, M2, M3 |
| **Thema** | Local-first Tresor auf vier Plattformen mit einmaliger Store-Entsperrung |

---

## 1. Ziel

Nutzbaren lokalen Tresor auf Windows, macOS, iOS und Android liefern: lokaler Tresor, ruhend verschlüsselte Geheimnisse, kostenpflichtige Entsperrung per Einmalkauf im Store, kein Abo, kein Konto.

M0 ist die Basis, die folgende Meilensteine härten. Mehrere M0-Shortcuts motivieren M1–M4.

---

## 2. Problem

Funktionierende Shell vor Rechtfertigung der Sicherheitsarchitektur:

- Vier Plattformen mit unterschiedlichen Eingabe-, Paket- und Store-Regeln.
- Tresor ohne Kontosystem: direkt installieren und nutzen, ohne Login oder Remote-Profil.
- Kostenpflichtige Offline-Entsperrung, überlebt Reinstall ohne Lizenzserver.
- Einfaches Datenmodell: Kategorien von Login-Einträgen.

---

## 3. Design

### 3.1 Anwendungs-Shell

- Gemeinsame Flutter-Basis, geteilte Navigation.
- Desktop: In-Tray-Schließen, Menü (Anzeigen, Schnellsuche, Beim Start starten, Beenden), globaler Such-Shortcut.
- Optionaler Start beim OS-Login.
- Mobil: Bottom-Navigation; Desktop: Sidebar, gleiche Ziele.
- Lokalisierte UI; 13 Sprachen.

### 3.2 Tresor-Datenmodell

Karte Kategoriename → sortierte Eintragsliste, ein persistiertes Dokument.

Ein Eintrag: Titel, Passwort, optionale Notiz, letztes Update. Nur das Passwort ist Chiffretext; Titel und Notiz = vertrauliche Metadaten. Eindeutiger Titel pro Kategorie, begrenzte Länge.

- Kategoriereihenfolge = Schlüsselreihenfolge; neueste Einträge zuerst.
- Erstinstallation: zwei Beispielkategorien.

### 3.3 Kryptographie und Schlüsselspeicherung

- 32-Byte-Tresorschlüssel bei Erstnutzung erzeugt.
- Jedes Passwort: authentifizierte Verschlüsselung, Zufalls-Nonce.
- Schlüssel durch plattformsicheren Speicher geschützt; Hardware-Wrap und Präsenz kommen in M2.

### 3.4 Funktionsumfang

| Bereich | Verhalten |
|------|-----------|
| Tresor | Kategorien, Login-Einträge, hinzufügen/bearbeiten/löschen, verschieben, eindeutige Titel |
| Generator | Länge und Zeichensätze, Stärkeanzeige, Kopieren |
| Security | Score + schwach/wiederverwendet/alt, Sprung zum Eintrag |
| Suche | Mehrbegriffs-Abgleich, Anführungszeichen |
| Backup | JSON-Export, Merge nach Update-Datum |
| Sperre | PIN-Bildschirm, optionale Biometrie, Auto-Sperre, manuell |
| Kontosystem | Keines: der Tresor öffnet direkt, ohne Login oder Remote-Profil |
| Einstellungen | Sprache, Design, Clipboard-Einstellungen, Datenverwaltung |
| Profile | Lokale Nutzungsinfos und Kaufwiederherstellung; kein Konto-Login |

### 3.5 Kostenpflichtige Entsperrung

- Einmaliger nicht verbrauchbarer Kauf: über die Plattform-Stores oder direkt für den Single-Machine-Build.
- Wiederherstellung unterstützt; Offline-Nutzung nach geprüfter Berechtigung.

### 3.6 Paketierung

- Desktop- und Mobile-Builds aus gemeinsamer Pipeline.
- Native Store-Distribution und ggf. Publisher-Download.
- Metadaten und Policy-Seiten pro Plattform.

---

## 4. Entscheidungen, die M0 überleben

1. **Nur lokaler Tresor.** Kein Server speichert Tresor oder Schlüssel.
2. **Kategorie→Eintrag-Modell.** Bleibt der Login-Eintrags-(Konten-)Store; in 2.3.8 hinzugekommene Tresoreintragstypen teilen sich den Store mit eigenen Feldern, und andere Datensatztypen erhalten eigene Stores.
3. **Authentifizierte Verschlüsselung pro Geheimnis.** Primitive danach unverändert.
4. **Einzelne Store-Entsperrung.** Nur Härtung der Berechtigungs-State-Machine.
5. **Kein Kontosystem.** Der Tresor öffnet direkt, ohne Login, Social Login oder Remote-Profil.
6. **Eindeutiger Titel pro Kategorie.** Später durch verschlüsselte DB erzwungen (M3).
7. **13 Sprachen.** Jedes neue Feature fügt Strings überall hinzu.

---

## 5. Einschränkungen, die spätere Meilensteine erzwingen

| Einschränkung | Geschlossen durch |
|------------|-----------|
| Schlüssel nur durch OS Secure Storage geschützt | M2 — Hardware/OS-Wrap + Geste |
| Passwörter als nicht löschbare unveränderliche Strings | M1 — löschbare Puffer, geschützte Eingabe |
| Clipboard hielt Geheimnisse unbegrenzt | M1 — Auto-Clear |
| Ganzer Tresor als ein Dokument neu geschrieben | M3 — verschlüsselter relationaler Store |
| Backup unter Vertraulichkeitslatte für ausgehende Datei | M4 — versiegelter Container |
| Transfer unter Zero-Trust auf nicht vertrauenswürdigem Netz | M4 — post-quanten-authentifizierte Session |
| Kein Authenticator, Wallet, Passkeys | M1, M5 / M6, M7 |

Jeder Folgemeilenstein entfernt eine konkrete M0-Schwäche.

---

## 6. Komponenten

| Verantwortung | Rolle |
|----------------|------|
| App-Shell | Navigation, Locale, Startaufgaben, Desktop-Integration |
| Tresor-UI | Kategorienliste, Editor, Zeilen, Suche |
| Krypto-Dienst | Tresorschlüssel-Zugriff, Verschlüsselung pro Geheimnis |
| Sperr-Dienst | PIN-Prüfung, Sperr-Zustand |
| Sicherheits-Score | Liest nur Konten-Store |
| Kauf-Dienste | IAP und Berechtigung |
| Lokalisierung | String-Kataloge alle Sprachen |

---

## 7. Security properties

- [x] Kategorien und Einträge, Bearbeitung, Verschieben zwischen Kategorien.
- [x] Passwörter im Ruhezustand verschlüsselt, Entschlüsselung nur bei Offenlegung.
- [x] Sperren auf Abruf und nach konfigurierter Inaktivität.
- [x] Identisches Verhalten auf allen vier ausgelieferten Plattformen.
- [x] Store-Kauf entsperrt kostenpflichtige Flächen, wiederherstellbar.
- [x] Kein Konto für Gast erforderlich.
- [x] Alle sichtbaren Strings in unterstützten Sprachen.

Historische M0-Eigenschaften: ausgeliefertes Verhalten, kein neuer Testplan.

---

## 8. An M1 weitergegebene Risiken

- Schlüssel so sicher wie Secure-Storage-Datei (M2).
- Geheimnisse als unveränderliche Strings (M1).
- Ganzdokument-Rewrites → Teilwrites (M3).
- Backup-Pfad = Vertraulichkeitsloch (M4).
- Berechtigung wird beim Plattform-Store oder für den Single-Machine-Build gegen den Berechtigungs-Endpunkt des Anbieters geprüft. Akzeptiert: Es gibt keinen Lizenzdienst vor dem Tresor, deshalb verkauft das Produkt Komfort statt eines Abonnements.

---

## Provenance

Abgeleitet vom ausgelieferten Verhalten 2.0–2.1 und öffentlicher Historie. Implementierungs-IDs gemäß [Offenlegungsmodell](../documentation-set.md) zurückgehalten.
