# Datenschutz

Was Zafonyx Local speichert, wo, was das Gerät verlassen kann und welche Dritten beteiligt sind. Für DPO oder Juristen, die ein local-first Produkt bewerten — keinen Cloud-Service.

| | |
|---|---|
| **Document status** | Public |
| **Gilt für** | 2.0 bis 2.3.0 (ausgeliefert); geplante Punkte gekennzeichnet |
| **Claim-Kennungen** | `DAT-nn` |
| **Kernpunkt** | Kein Service speichert Kundendaten: die meisten Anbieterfragen → „nicht anwendbar“ |

Dieses Dokument beschreibt die vorgesehene Datenverarbeitung. Es ist keine Rechtsberatung;
fehlende Zertifizierung wird klar genannt — siehe [Zusicherung](assurance.md).

---

## 1. Strukturelle Haltung

**`DAT-01`** Das Produkt betreibt keinen Server, der Tresor, Geheimnisse oder Kontodaten speichert.
Kein Cloud-Sync, kein Serverschlüssel, kein Escrow, keine Remote-Backups. Die Organisation
hinter Zafonyx Local hält, verarbeitet oder greift nicht auf den Kundentresor zu
und kann ihn auf Anfrage nicht produzieren — weder von uns zum Kunden noch umgekehrt.

Drei Folgen für viele Anbieter-Fragebögen:

1. Kein Subprozessor für Tresorinhalt: nichts wird übertragen.
2. Kein grenzüberschreitender Transfer von Tresordaten: kein Transfer.
3. Keine serverseitige Aufbewahrung: keine Serverkopie. Aufbewahrung = was der Nutzer auf dem Gerät behält.

**`DAT-02`** Die Organisation ist weder Verantwortlicher noch Auftragsverarbeiter für Tresorinhalt. Der Nutzer hält seine Daten; der Schlüssel verlässt nie sein Gerät.

---

## 2. Dateninventar

| Daten | Auf dem Gerät | Verschlüsselt | Kann das Gerät verlassen |
|------|------------------|-----------|----------------------|
| Passwörter, TOTP-Seeds, Kartengeheimnisse, Krypto-Recovery-Material | Ja | Ja, pro Datensatz | Nur in vom Nutzer erstelltem oder gesendetem versiegeltem Container |
| Kategorien, Titel, Notizen | Ja | Metadaten vertraulich, keine Einzelverschlüsselung im Ruhezustand | Nur in versiegeltem Container |
| Tresorschlüssel | Nein — Speicher nach Präsenz | n/a | Nie |
| Wrap-Datensatz | Ja | Enthält nur gewrappten Schlüssel | Nie |
| Anwendungs-PIN | Keine lesbare Kopie | Hardware-versiegelt wenn verfügbar | Nie |
| Backup-Passphrase | Nein | Nie gespeichert | Nie |
| Pairing-Token | Angezeigt, nicht gespeichert | n/a | Nie übertragen |
| Kauf-Berechtigung | Plattform-Store | n/a | Nur an ausstellenden Store |
| Crash-/Diagnosedaten | Standardmäßig an; Opt-out in Einstellungen | Keine Tresordaten | Ja, an Crash-Anbieter wenn aktiv |
| Nutzungsanalytics | **Keine Erfassung** | n/a | n/a |

**`DAT-03`** Keine Produkt-Analytics. Kein Analytics-SDK, kein Verhaltens-Tracking, keine Werbe-IDs.

**`DAT-04`** Optionale Crash-Reports, standardmäßig an, in Einstellungen abschaltbar.
Schließen Tresor, Passwörter, Clipboard, PIN, Seeds und Metadaten aus. Payload beschränkt auf Crash-Reproduktion.

---

## 3. Ausgabepfade

Vier Pfade: Nutzeraktionen, Crashes (Opt-out in Einstellungen) oder plattformbedingte Käufe. Nichts anderes verlässt das Gerät.

| Pfad | Auslöser | Inhalt | Schutz |
|------|---------|---------|------------|
| Backup-Datei-Export | Nutzeraktion | Ganzer versiegelter Container | Versiegelt unter passphrasen-abgeleitetem Schlüssel; keine Klartext-Metadaten |
| LAN-Transfer oder Einweg-Freigabe | Nutzeraktion, pro Session | Gewählte Kategorien und Geheimnisse | Post-quanten-authentifizierte Session; Einmal-Auslieferung; sendeseitig einweg |
| Plattform-Kauf | Nutzeraktion | Store-Transaktion | Vollständig unter Store-Bedingungen |
| Crash-Report | Standardmäßig an; Opt-out | Stack und Umgebung, kein Tresor | Einziger Dritter mit Datenempfang |

**`DAT-05`** Die Gerätesperr-PIN wird nie übertragen, ist kein Transfer-Credential, nie im Klartext gespeichert. Freigabe nutzt Session-PIN auf dem sendenden Gerät.

**`DAT-06`** Eine Backup-Datei steht dem Nutzer nach dem Schreiben zur Verfügung. Speicher, Leser und Dauer sind Nutzerentscheidungen. Schwache Passphrase schwächt den Container unabhängig vom KDF.

---

## 4. Dritte

| Partei | Rolle | Empfangene Daten |
|-------|------|---------------|
| Apple App Store, Google Play, Microsoft Store | Einmalkauf und Wiederherstellung | Transaktion und Berechtigung wie jede kostenpflichtige App |
| Optionaler Crash-Anbieter | Crashes solange Reporting an | Technische Daten, nie Tresor |
| Optionaler Social Login (Google, Apple) | Wenn für Profil-Oberfläche gewählt | Login-Fakt und Basisprofil |

**`DAT-07`** Social Login optional, nur Konto-/Profil-Oberfläche. Tresor voll nutzbar als Gast; keine Tresorfunktion hängt von angemeldetem Konto ab.

**`DAT-08`** Keine weiteren Dritten. Keine Analytics, Werbung, Datenbroker oder Subprozessoren für Tresorinhalt.

---

## 5. Aufbewahrung und Löschung

| Situation | Wirkung |
|-----------|--------------|
| Normaler Gebrauch | Daten auf Gerät bis Nutzer löscht |
| Eintrag löschen | Aus Store entfernt |
| Expliziter Reset | Bestätigung, dann Tresor und Wrap löschen |
| Deinstallation | App-Daten-Cleanup plattformabhängig; nicht garantiert — vorher Reset |
| Crash-Reports | Aufbewahrung laut Anbieter-Richtlinie; wir erhalten keinen Tresor |
| Serverdaten | Keine |

**`DAT-09`** Kein stilles Löschen oder automatisches Löschen. Korrupter Tresor → Erklärung und explizit bestätigter Reset. Siehe [M3 §3.5](milestones/m3-encrypted-data-store.md#35-fehler-und-zurücksetzen).

---

## 6. Rechte und Anfragen

Da die Organisation keinen Kundentresor hält, gilt der klassische Zugriffsfluss nicht für Inhalte:

- **Zugriff** — Nutzer hat die Daten bereits auf dem Gerät.
- **Löschung** — lokal: Einträge löschen, Tresor resetten, App-Daten entfernen.
- **Portabilität** — Backup-Container = versiegelter Export, kein Klartext-Dump, by design.
- **Berichtigung** — Nutzer bearbeitet Datensätze.
- **Widerspruch** — keine Verarbeitung von Tresorinhalt, der widersprochen werden könnte.

**`DAT-10`** Unmögliche Anfrage = Daten nicht gehalten. Für Store-Kauf oder Crash-Daten während aktivem Reporting → Store oder Crash-Anbieter-Prozess.

---

## 7. Compliance-Haltung, klar benannt

- **Keine beanspruchte Zertifizierung.** Kein SOC 2, ISO/IEC 27001, FIPS 140-3. Siehe [Zusicherung](assurance.md).
- **Datenminimierung durch Architektur**, nicht durch Policy: kein Server falsch zu konfigurieren, keine DB zu verletzen, kein Schlüssel zu unterschlagen.
- **Eigene Pflichten des Kunden** — Register, DPIAs, Lieferantenregister — oft erfüllt durch „nichts verlässt das Gerät außer Nutzeraktion“, je nach Regime zu bestätigen.
- **Wir qualifizieren das Produkt nicht als konform mit einem bestimmten Text.** Solche Aussagen gehören in eine unterzeichnete Vereinbarung, nicht in öffentliche Docs.

---

## Provenance

Konsolidiert veröffentlichte Flussfakten aus Meilensteinen — [M0 §3.4](milestones/m0-foundation.md#34-funktionsumfang) optionale Konto-Oberfläche,
[M1 §3.3](milestones/m1-secret-safe-vault.md#33-clipboard-hygiene) Clipboard,
[M2](milestones/m2-hardware-root-of-trust.md) für PIN,
[M4](milestones/m4-zero-trust-transfer.md) für beide Ausgabepfade — plus local-first-Invariante in [00-Übersicht §3](milestones/00-overview.md#3-übergreifende-invarianten). Keine internen Flussdiagramme oder Lieferantenverträge reproduziert.
