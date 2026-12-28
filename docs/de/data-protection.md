# Datenschutz

Was Zafonyx Local speichert, wo, was das Gerät verlassen kann und welche Dritten beteiligt sind. Für DPO oder Juristen, die ein local-first Produkt bewerten — keinen Cloud-Service.

| | |
|---|---|
| **Document status** | Public |
| **Gilt für** | 2.0 bis 2.4.1 (ausgeliefert); geplante Punkte gekennzeichnet |
| **Claim-Kennungen** | `DAT-nn` |
| **Kernpunkt** | Kein Service speichert Tresordaten: die meisten Anbieterfragen → „nicht anwendbar“; der Single-Machine-Build hat Bestell- und Berechtigungs-Endpunkte, die Datensätze halten, niemals Tresorinhalt — `DAT-11` |

Dieses Dokument beschreibt die vorgesehene Datenverarbeitung. Es ist keine Rechtsberatung;
fehlende Zertifizierung wird klar genannt — siehe [Zusicherung](assurance.md).

---

## 1. Strukturelle Haltung

**`DAT-01`** Das Produkt betreibt keinen Server, der Tresor, Geheimnisse oder Kontodaten speichert.
Kein Kontosystem, kein Cloud-Tresor, kein Cloud-Sync, kein Serverschlüssel, kein Escrow, keine
Anbieter-Wiederherstellung und keine Remote-Backups. Lokaler Netzwerk-Sync und Einweg-Freigabe bewegen Daten nur
zwischen den Geräten des Nutzers. Die Organisation hinter Zafonyx Local hält, verarbeitet oder greift daher nicht auf den Kundentresor zu
und kann ihn auf Anfrage nicht produzieren — weder von uns zum Kunden noch umgekehrt.

Eine kleine Menge von Service-Endpunkten existiert für den Single-Machine-Build — eine Update-Definition,
eine Bestell- und Zahlungs-API und eine Geräte-Berechtigungsprüfung. Sie halten Bestell- und
Berechtigungsdatensätze, niemals Tresorinhalt. Sie werden nach Host in
[data-monitor §8](data-monitor.md#8-die-erwarteten-servernamen-allow-list) und in §3 unten aufgeführt.

Drei Folgen für viele Anbieter-Fragebögen:

1. Kein Subprozessor für Tresorinhalt: nichts wird übertragen.
2. Kein grenzüberschreitender Transfer von Tresordaten: kein Transfer.
3. Keine serverseitige Aufbewahrung für Tresordaten: keine Serverkopie. Aufbewahrung eines Tresors = was der Nutzer auf dem eigenen Gerät behält. Bestell- und Berechtigungsdatensätze des Zahlungs-Endpunkts haben ihre eigene Aufbewahrung — siehe §5.

**`DAT-02`** Die Organisation ist weder Verantwortlicher noch Auftragsverarbeiter für Tresorinhalt. Der Nutzer hält seine Daten; der Schlüssel verlässt nie sein Gerät.

---

## 2. Dateninventar

| Daten | Auf dem Gerät | Verschlüsselt | Kann das Gerät verlassen |
|------|------------------|-----------|----------------------|
| Passwörter, TOTP-Seeds, Passkey-Private-Keys, SSH-Private-Keys, API-Key-Geheimnisse, Private Keys von Schlüsselpaaren, Kartengeheimnisse (Planned), Krypto-Recovery-Material (Planned) | Ja | Ja, pro Datensatz | Nur in vom Nutzer erstelltem oder gesendetem versiegeltem Container |
| Kategorien, Titel, Notizen, Benutzernamen, SSH-Host-Ziele, API-Endpunkte, öffentliche Schlüssel | Ja | Metadaten vertraulich, keine Einzelverschlüsselung im Ruhezustand | Nur in versiegeltem Container |
| Lokale Autofill-Kopie (Apple-Plattformen, für die System-Autofill-Erweiterung) | Ja | Versiegelt unter zweckabgeleitetem Schlüssel; beschränkt auf die Login-Felder, die zum Anbieten und Ausfüllen nötig sind | Nie; gelöscht, wenn der Tresor gesperrt oder Autofill ausgeschaltet wird |
| Tresorschlüssel | Nein — Speicher nach Präsenz | n/a | Nie |
| Wrap-Datensatz | Ja | Enthält nur gewrappten Schlüssel | Nie |
| Anwendungs-PIN | Keine lesbare Kopie | Hardware-versiegelt wenn verfügbar | Nie |
| Backup-Passphrase | Nein | Nie gespeichert | Nie |
| Pairing-Token | Angezeigt, nicht gespeichert | n/a | Nie übertragen |
| Kauf-Berechtigung | Store-Builds: vom Plattform-Store gehalten. Single-Machine-Build: vom Gerät gehalten, gegen den Berechtigungs-Endpunkt des Anbieters bestätigt | n/a | Store-Builds: nur an den ausstellenden Store. Single-Machine-Build: eine Berechtigungsabfrage an `app.circlecoin.me` |
| Crash-/Diagnosedaten | Standardmäßig an; Opt-out in Einstellungen | Keine Tresordaten | Ja, an Crash-Anbieter wenn aktiv |
| Nutzungsanalytics | **Keine Erfassung** | n/a | n/a |

**`DAT-03`** Keine Produkt-Analytics. Kein Analytics-SDK, kein Verhaltens-Tracking, keine Werbe-IDs.

**`DAT-04`** Optionale Crash-Reports, standardmäßig an, in Einstellungen abschaltbar.
Schließen Tresor, Passwörter, private Schlüssel, API-Geheimnisse, Clipboard, PIN, Seeds und Metadaten aus. Payload beschränkt auf Crash-Reproduktion.

---

## 3. Ausgabepfade

Sieben Pfade existieren: Nutzeraktionen (Backup-Export, LAN-Transfer oder Einweg-Freigabe),
standardmäßig aktiviertes Crash-Reporting (Opt-out in Einstellungen), plattformbedingte Store-Kauf-Flüsse
sowie die eigenen Service-Aufrufe des Single-Machine-Builds — eine Update-Definition, eine Bestell- und
Zahlungs-API und eine Geräte-Berechtigungsprüfung. Nichts anderes verlässt das Gerät.

| Pfad | Auslöser | Inhalt | Schutz |
|------|---------|---------|------------|
| Backup-Datei-Export | Nutzeraktion | Ganzer versiegelter Container | Versiegelt unter passphrasen-abgeleitetem Schlüssel; keine Klartext-Metadaten |
| LAN-Transfer oder Einweg-Freigabe | Nutzeraktion, pro Session | Gewählte Kategorien und deren Datensätze, einschließlich ihrer Geheimnisse | Post-quanten-authentifizierte Session; Einmal-Auslieferung; sendeseitig einweg |
| Plattform-Kauf | Nutzeraktion | Store-Transaktion | Vollständig unter Store-Bedingungen |
| Crash-Report | Standardmäßig an; Opt-out | Stack und Umgebung, kein Tresor | Einziger Dritter mit Datenempfang |
| Update-Definition (Single-Machine-Build) | Beim Prüfen eines Updates oder Laden des Update-Bildschirms | Eine Versionsabfrage; keine Tresordaten | HTTPS-Anfrage an `app.passwordsafevault.com`; die Antwort beschreibt nur den Update-Bildschirm |
| Bestellung und Zahlung (Single-Machine-Build) | Nutzeraktion beim Kauf der App | Bestell- und Zahlungsmetadaten; keine Tresordaten | HTTPS-Anfrage an `api.circlecoin.me`; der Zahlungsfluss gehört diesem Dienst |
| Berechtigungsprüfung (Single-Machine-Build) | Wenn die App prüft, ob dieses Gerät bezahlt hat | Eine Geräte-Berechtigungsabfrage; keine Tresordaten | HTTPS-Anfrage an `app.circlecoin.me` |

**`DAT-05`** Die Gerätesperr-PIN wird nie übertragen, ist kein Transfer-Credential, nie im Klartext gespeichert. Freigabe nutzt Session-PIN auf dem sendenden Gerät.

**`DAT-06`** Eine Backup-Datei steht dem Nutzer nach dem Schreiben zur Verfügung. Speicher, Leser und Dauer sind Nutzerentscheidungen. Schwache Passphrase schwächt den Container unabhängig vom KDF.

---

## 4. Dritte

| Partei | Rolle | Empfangene Daten |
|-------|------|---------------|
| Apple App Store, Google Play, Microsoft Store | Einmalkauf und Wiederherstellung | Transaktion und Berechtigung wie jede kostenpflichtige App |
| Optionaler Crash-Anbieter | Crashes solange Reporting an | Technische Daten, nie Tresor |
| Bestell- und Zahlungsdienst (Single-Machine-Build) | Verarbeitet die Bestellung, nimmt Zahlung an und erfasst die Berechtigung | Bestell- und Berechtigungsmetadaten wie bei jedem Direktkauf; niemals Tresordaten |
| Update-Definitions-Endpunkt (Single-Machine-Build) | Liefert die Definition des Update-Bildschirms | Die Versionsabfrage; niemals Tresordaten |

**`DAT-07`** Es gibt kein Kontosystem und kein Social Login. Der Tresor öffnet direkt, und
Profile dient lokalen Nutzungsinformationen und „Restore Purchases“, nicht als Zafonyx-Local-Login.
Wo ein Kauf ein Plattform-Store-Konto nutzt, besteht dieses Konto zwischen dem Nutzer und dem
Plattform-Store und wird nur für Zahlung und Wiederherstellung verwendet; kein Identitätsanbieter erhält Daten vom
Produkt.

**`DAT-08`** Keine weiteren Dritten über die Zeilen oben hinaus. Keine Analytics, Werbung, Datenbroker oder Subprozessoren für Tresorinhalt.

**`DAT-11`** Die vollständige Menge an Servernamen, die die App kontaktiert, ist in
[data-monitor §8](data-monitor.md#8-die-erwarteten-servernamen-allow-list) veröffentlicht. Keiner davon erhält
Tresorinhalte, Eintragsmetadaten oder den Tresorschlüssel. Eine Verbindung, die dem App-Prozess zugeordnet
ist und einen anderen Server nennt, ist unerwartet und sollte über
[SECURITY.md](SECURITY.md) gemeldet werden.

---

## 5. Aufbewahrung und Löschung

| Situation | Wirkung |
|-----------|--------------|
| Normaler Gebrauch | Daten auf Gerät bis Nutzer löscht |
| Eintrag löschen | Aus Store entfernt |
| Password-Autofill-Kopie | Auf Apple-Plattformen gelöscht, wenn der Tresor gesperrt oder Autofill ausgeschaltet wird; unter Android erfordert Autofill eine Entsperrung, solange der Tresor gesperrt ist; mit App-Daten entfernt |
| Expliziter Reset | Bestätigung, dann Tresor und Wrap löschen |
| Deinstallation | App-Daten-Cleanup plattformabhängig; nicht garantiert — vorher Reset |
| Crash-Reports | Aufbewahrung laut Anbieter-Richtlinie; wir erhalten keinen Tresor |
| Serverdaten | Keine Tresordaten vorhanden. Bestell- und Berechtigungsdatensätze des Single-Machine-Builds werden vom Dienst gehalten, der die Bestellung verarbeitet |

**`DAT-09`** Kein stilles Löschen oder automatisches Löschen. Korrupter Tresor → Erklärung und explizit bestätigter Reset. Siehe [M3 §3.5](milestones/m3-encrypted-data-store.md#35-fehler-und-zurücksetzen).

---

## 6. Rechte und Anfragen

Da die Organisation keinen Kundentresor hält, gilt der klassische Zugriffsfluss nicht für Inhalte:

- **Zugriff** — Nutzer hat die Daten bereits auf dem Gerät.
- **Löschung** — lokal: Einträge löschen, Tresor resetten, App-Daten entfernen.
- **Portabilität** — Backup-Container = versiegelter Export, kein Klartext-Dump, by design.
- **Berichtigung** — Nutzer bearbeitet Datensätze.
- **Widerspruch** — keine Verarbeitung von Tresorinhalt, der widersprochen werden könnte.

**`DAT-10`** Unmögliche Anfrage = Daten nicht gehalten. Soweit eine Anfrage die begrenzten Daten betrifft, die
wir verarbeiten — ein Kaufdatensatz bei einem Plattform-Store, ein Bestelldatensatz beim Zahlungsdienst oder ein
Crash-Report während aktivem Reporting —, ist der schnellste Weg der Plattform-Store, der Zahlungsdienst oder
der Anfrageprozess des Crash-Anbieters.

---

## 7. Compliance-Haltung, klar benannt

- **Keine beanspruchte Zertifizierung.** Kein SOC 2, ISO/IEC 27001, FIPS 140-3. Siehe [Zusicherung](assurance.md).
- **Datenminimierung durch Architektur**, nicht durch Policy: kein Server hält Tresordaten oder einen Schlüssel, daher gibt es keine Tresor-DB zu verletzen und keinen Schlüssel zu beschlagnahmen. Die Bestell- und Berechtigungs-Endpunkte halten Datensätze, niemals Tresorinhalt.
- **Eigene Pflichten des Kunden** — Register, DPIAs, Lieferantenregister — oft erfüllt durch „nichts verlässt das Gerät außer Nutzeraktion“, je nach Regime zu bestätigen.
- **Wir qualifizieren das Produkt nicht als konform mit einem bestimmten Text.** Solche Aussagen gehören in eine unterzeichnete Vereinbarung, nicht in öffentliche Docs.

---

## Provenance

Konsolidiert veröffentlichte Flussfakten aus Meilensteinen — [M0 §3.4](milestones/m0-foundation.md#34-funktionsumfang) für die Haltung „kein Konto“,
[M1 §3.3](milestones/m1-secret-safe-vault.md#33-clipboard-hygiene) Clipboard,
[M2](milestones/m2-hardware-root-of-trust.md) für PIN und Hardware-Schlüsselverwahrung,
[M4](milestones/m4-zero-trust-transfer.md) für beide Ausgabepfade,
[M7](milestones/m7-passkeys.md) für Passkey-Private-Keys und die ausgelieferten 2.3.4–2.3.8-Funktionen
(Password Autofill, Tresoreintragstypen, SSH-Agent) — plus local-first-Invariante in [00-Übersicht §3](milestones/00-overview.md#3-übergreifende-invarianten). Keine internen Flussdiagramme oder Lieferantenverträge reproduziert.
