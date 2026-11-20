# Enterprise-FAQ

Antworten im Beschaffungsformat für einen kommerziellen Käufer. Jede Antwort ist kurz und verweist auf das
ausführliche Dokument — Fragebogen ohne Sales-Call und ohne NDA.

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 2.0 through 2.3.0 (shipped); geplante Punkte gekennzeichnet |
| **Use with** | [cryptography](cryptography.md), [threat model](threat-model.md), [data protection](data-protection.md), [assurance](assurance.md) |

---

## 1. Hier starten: welches Produkt

Die meisten Fragebögen setzen einen Service voraus. Hier ist es eine lokale App: viele Standardfragen werden „nicht anwendbar“ statt beantwortet.

| Question | Answer |
|----------|--------|
| Wo werden Kundendaten gehostet? | Auf dem Gerät des Kunden. Wir betreiben keinen Service, der sie speichert — `DAT-01` |
| Welche Regionen verarbeiten Daten? | Keine. Kein serverseitiges Processing zu lokalisieren |
| Welche Subprozessoren? | Keine für Tresorinhalt. Plattform-Stores für Käufe; optional Crash-Reporting — `DAT-08` |
| Aufbewahrungsdauer? | Was der Kunde lokal behält. Keine Serverkopie — `DAT-09` |
| Können Sie auf unseren Tresor zugreifen? | Nein. Der Schlüssel verlässt nie das Gerät — `CRY-01` |
| Daten auf rechtliche Anfrage? | Wir halten keinen Tresor bereitzustellen. Strukturelle Tatsache — `DAT-01` |
| RTO/RPO bei Serviceausfall? | N/A: kein Service. Verfügbarkeit = Gerät und Store |

**Wenn eine Zeile nicht „nicht anwendbar“ sein kann — schriftlich sagen statt raten.**

---

## 2. Bereitstellung und Plattformen

| Question | Answer |
|----------|--------|
| Welche Plattformen? | Windows, macOS, iOS, Android, gemeinsame UI. Linux Planned; Web nicht unterstützt |
| Agent, Extension, Hintergrunddienst? | Nein. Die App ist der Client; kein Server-Komponente, keine Pflicht-Extension |
| Enterprise-Rollout? | Pro Gerät über Plattform-App-Distribution. Kein dedizierter MDM-Build |
| Konto erforderlich? | Nein. Gastnutzung first-class — `DAT-07` |
| Offline? | Vollständig, inkl. kostenpflichtige Entsperrung nach Store-Prüfung |
| Admin-Konsole? | Nein, nicht vorgesehen. Kein zentraler Ort mit Tresordaten oder Benutzerlisten |
| Updates? | Über Stores, signiert — `ASR-05` |
| Version pinnen? | Plattform-App-Management; superseded line: nur kritische Fixes |

---

## 3. Kryptographie

| Question | Answer |
|----------|--------|
| Schutz at rest? | AES-256-GCM, pro Geheimnis, frische Nonce — `CRY-04` |
| Wo liegt der Tresorschlüssel? | Nie unwrapped at rest; gewrappt von nicht exportierbarem Chip- oder Keystore-Schlüssel — `CRY-01`, `CRY-13` |
| Freigabe ohne Nutzeraktion? | Nein auf Chip-Stufen. Presence beim App-Start — `CRY-13` |
| Post-quantum? | Transfer-Handshake ML-KEM-768, ephemer pro Session — `CRY-06`. Symmetrischer Tresor-Cipher unverändert für diese Angriffsklasse |
| KDF Backup-Datei? | Argon2id memory-hard, Parameter im Container, bounds-checked — `CRY-05` |
| FIPS-validiert? | Nein. Genannte Standards; keine Validierung — [assurance §3](assurance.md#3-was-nicht-verifiziert-ist) |
| Re-key unseres Tresors? | Nein. Lang lebender Schlüssel, kein Escrow — `CRY-02` |
| Gerät verloren? | Daten weg. Keine Wiederherstellung, by design |

---

## 4. Zugriffskontrolle und Authentifizierung

| Question | Answer |
|----------|--------|
| Auth zum Tresor? | OS-Biometrie, Device Credential oder Application PIN je nach Stufe |
| SSO / SAML? | Nein. Kein Server zum Föderieren |
| MFA? | Kein Remote-Passwort-Login zu schützen. Presence-Gate; TOTP-Codes für Nutzerkonten, nicht für unser Produkt |
| Privilegentrennung? | App unter Nutzer; Nutzer vs. Chip — [threat §2](threat-model.md#2-trust-boundaries) |
| Wiederholte PIN-Fehler? | Begrenzte Anzahl dann Pause; Hardware-Limit wenn Chip. Schwellen zurückgehalten — [Offenlegungsmodell](documentation-set.md#offenlegungsmodell) |

---

## 5. Datenschutz

| Question | Answer |
|----------|--------|
| Personenbezogene Daten erhoben? | Keine über das Produkt. Keine Telemetrie, Analytics, Werbe-IDs — `DAT-03` |
| Telemetrie abschalten? | Keine Produkt-Analytics. Crashes Opt-out in Einstellungen; kein Tresor — `DAT-04` |
| Transit verschlüsselt? | Transfer-Payloads unter post-quanten-authentifizierter Session versiegelt — `CRY-07` |
| At rest verschlüsselt? | Authentifizierte Verschlüsselung pro Geheimnis + relationaler Store — `CRY-04`, `CRY-11` |
| Datenresidenz? | Keine Serverdaten zu platzieren |
| Löschung? | Lokal: löschen, Reset, App-Daten entfernen. Deinstall kann Daten lassen — zuerst Reset — `DAT-09` |
| GDPR-konform? | Keine öffentliche Compliance-Behauptung. Architektur minimiert Daten; bewerten Sie Ihr Regime — [data protection §7](data-protection.md#7-compliance-haltung-klar-benannt) |

---

## 6. Schwachstellen und Assurance

| Question | Answer |
|----------|--------|
| Disclosure-Richtlinie? | Ja — [SECURITY.md](SECURITY.md), aligned ISO/IEC 29147 und 30111 |
| Ack-Zeit? | Ziel 5 Werktage; Bewertung 10; High-Severity-Fix 30. Ziele, keine Verträge — [assurance §5](assurance.md#5-schwachstellenbehandlung) |
| Auditiert? | Noch nicht. Kein SOC 2, ISO 27001, Pentest — `ASR-04` |
| Bug bounty? | Nein, nicht impliziert |
| SBOM? | Nicht veröffentlicht; auf Anfrage, Veröffentlichung Planned — [assurance §3](assurance.md#3-was-nicht-verifiziert-ist) |
| Secure SDL? | NIST SP 800-218-Vokabular; keine Zertifizierung oder öffentlicher Exception-Prozess |
| Fund vs. Behauptung? | Dokumentation mit Code korrigiert — `ASR-08` |

---

## 7. Was wir öffentlich beantworten oder nicht

**Öffentliche Antwort in diesen Dokumenten**: Primitive und Parameter auf Klassenebene, Verwahrungsstufen, Threat-Abdeckung, Ausgänge, Dritte, Restrisiko, Release-Status.

**Unter schriftlicher Vereinbarung** — [assurance §6](assurance.md#6-nachweise-unter-nda): plattformspezifische Verwahrung, Testnachweise, Integrator-Schemas und Wire-Formate, Architektur-Review, bekannte Issues.

**Niemals**: was eine konkrete Build zielbar macht; nicht bewertete Compliance.

---

## 8. Commercial und Lifecycle

| Question | Answer |
|----------|--------|
| Lizenz | Einmalkauf pro Store, wiederherstellbar. Kein Abo, kein Lizenzserver |
| Serverseitige Lizenz? | Kein Server; Berechtigung über Store |
| Support | Öffentlicher Tracker für Docs; privater Kanal [SECURITY.md](SECURITY.md) für Schwachstellen |
| Roadmap | 2.4.0 Karten, 2.5.0 Krypto, 2.6.0 Passkeys. Design, nicht Shipped — [milestones](milestones/00-overview.md) |
| Wenn der Anbieter weg ist? | Lokaler Tresor, dokumentiertes Format; eigenständige Backups. Langzeit-Lesbarkeit = Store + Formatstabilität — `CRY-02` |

---

## Provenance

Antworten konsolidieren [cryptography](cryptography.md), [threat model](threat-model.md),
[data protection](data-protection.md), [assurance](assurance.md) und Meilensteine.
Kein kommerzielles Material, Vertrag oder interner Fragebogen wird reproduziert.