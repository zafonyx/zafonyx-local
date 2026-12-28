# Enterprise-FAQ

Antworten im Beschaffungsformat für einen kommerziellen Käufer. Jede Antwort ist kurz und verweist auf das
ausführliche Dokument — Fragebogen ohne Sales-Call und ohne NDA.

| | |
|---|---|
| **Document status** | Public |
| **Gilt für** | 2.0 bis 2.4.1 (ausgeliefert); geplante Punkte gekennzeichnet |
| **Verwenden mit** | [Kryptographie](cryptography.md), [Bedrohungsmodell](threat-model.md), [Datenschutz](data-protection.md), [Zusicherung](assurance.md) |

---

## 1. Hier starten: welches Produkt

Die meisten Fragebögen setzen einen Service voraus. Hier ist es eine lokale App: viele Standardfragen werden „nicht anwendbar“ statt beantwortet.

| Frage | Antwort |
|----------|--------|
| Wo werden Kundendaten gehostet? | Auf dem Gerät des Kunden. Kein Service speichert Tresordaten — `DAT-01` |
| Welche Regionen verarbeiten Daten? | Keine Region verarbeitet Tresordaten; sie verlassen das Gerät nicht. Der Single-Machine-Build erfasst eine Bestellung und eine Berechtigung beim Zahlungsdienst des Anbieters |
| Welche Subprozessoren? | Keine für Tresorinhalt. Plattform-Stores für Käufe, bzw. für den Single-Machine-Build der Zahlungsdienst des Anbieters; optionales Crash-Reporting erhält nur Crash-Daten — `DAT-08`, `DAT-11` |
| Aufbewahrungsdauer? | Was der Kunde lokal behält. Keine Serverkopie von Tresordaten — `DAT-09` |
| Können Sie auf unseren Tresor zugreifen? | Nein. Der Schlüssel verlässt nie das Gerät — `CRY-01` |
| Daten auf rechtliche Anfrage? | Wir halten keinen Tresor bereitzustellen. Strukturelle Tatsache — `DAT-01` |
| RTO/RPO bei Serviceausfall? | N/A: kein Service, dessen Ausfall den Tresor beeinflusst. Verfügbarkeit = Gerät |

**Wenn eine Zeile nicht „nicht anwendbar“ sein kann — schriftlich sagen statt raten.**

---

## 2. Bereitstellung und Plattformen

| Frage | Antwort |
|----------|--------|
| Welche Plattformen? | Windows, macOS, iOS/iPadOS und Android, gemeinsame UI. Linux Planned; es gibt keinen Web-Tresor, und keiner ist kurzfristig geplant |
| Agent, Erweiterung, Hintergrunddienst? | Keine von Ihnen betriebene Server-Komponente und keine erforderliche Browser-Erweiterung. Unter macOS und Windows enthält die App einen SSH-Agent, der nach Freigabe pro Anfrage durch den Tresor signiert. Password Autofill nutzt den OS-Provider unter Apple und Android; unter Windows sind Eintragsfelder für eine noch nicht ausgelieferte Browser-Erweiterung vorbereitet, und Auto-Type in der App ist heute verfügbar |
| Enterprise-Rollout? | Pro Gerät über Plattform-App-Distribution. Kein dedizierter MDM-Build |
| Konto erforderlich? | Nein. Es gibt kein Kontosystem; der Tresor öffnet direkt, und Profile dient lokalen Nutzungsinformationen plus Restore Purchases — `DAT-07` |
| Offline? | Vollständig, inkl. kostenpflichtige Entsperrung nach geprüfter Berechtigung — durch den Plattform-Store oder für den Single-Machine-Build durch eine vorherige Prüfung gegen den Berechtigungs-Endpunkt des Anbieters |
| Admin-Konsole? | Nein, nicht vorgesehen. Kein zentraler Ort mit Tresordaten oder Benutzerlisten |
| Updates? | Über Stores, signiert — `ASR-05`. Der Single-Machine-Build liest zusätzlich eine Update-Definition vom Update-Endpunkt des Anbieters |
| Version pinnen? | Plattform-App-Management; abgelöste Linie: nur kritische Fixes |

---

## 3. Kryptographie

| Frage | Antwort |
|----------|--------|
| Schutz im Ruhezustand? | AES-256-GCM, pro Geheimnis, frische Nonce — einschließlich SSH-Private-Keys, API-Key-Geheimnisse und Private Keys von Schlüsselpaaren — `CRY-04` |
| Wo liegt der Tresorschlüssel? | Nie im Ruhezustand unverpackt; gewrappt von nicht exportierbarem Chip- oder Keystore-Schlüssel — `CRY-01`, `CRY-13` |
| Freigabe ohne Nutzeraktion? | Nein auf Chip-Stufen. Präsenz beim App-Start — `CRY-13` |
| Post-Quanten? | Transfer-Handshake ML-KEM-768, ephemer pro Session — `CRY-06`. Symmetrische Tresor-Chiffre unverändert für diese Angriffsklasse |
| KDF Backup-Datei? | Argon2id memory-hard, Parameter im Container, grenzengeprüft — `CRY-05` |
| FIPS-validiert? | Nein. Genannte Standards; keine Validierung — [Zusicherung §3](assurance.md#3-was-nicht-verifiziert-ist) |
| Schlüsselwechsel unseres Tresors? | Nein. Lang lebender Schlüssel, kein Escrow — `CRY-02` |
| Gerät verloren? | Daten weg. Keine Wiederherstellung, by design |

---

## 4. Zugriffskontrolle und Authentifizierung

| Frage | Antwort |
|----------|--------|
| Auth zum Tresor? | OS-Biometrie, Geräte-Credential oder Anwendungs-PIN je nach Stufe |
| SSO / SAML? | Nein. Wir betreiben keinen Identitätsdienst, und es gibt keine zentrale Identität zu asserten |
| MFA? | Kein Remote-Passwort-Login zu schützen. Präsenz-Gate; TOTP-Codes für Nutzerkonten, nicht für unser Produkt |
| Privilegentrennung? | App unter Nutzer; Nutzer vs. Chip — [Bedrohungsmodell §2](threat-model.md#2-vertrauensgrenzen) |
| Wie werden SSH-Schlüssel genutzt? | Gespeichert als SSH-Schlüssel-Tresoreinträge. Unter macOS und Windows signiert der optionale SSH-Agent nach Freigabe pro Anfrage mit ihnen und löscht den Schlüssel aus dem Arbeitsspeicher; Hosts am Eintrag begrenzen, welche Server diesen Schlüssel erhalten. iOS und Android speichern SSH-Schlüsseleinträge, führen den Agenten aber nicht aus |
| Wiederholte PIN-Fehler? | Begrenzte Anzahl dann Pause; Hardware-Limit wenn Chip. Schwellen zurückgehalten — [Offenlegungsmodell](documentation-set.md#offenlegungsmodell) |

---

## 5. Datenschutz

| Frage | Antwort |
|----------|--------|
| Personenbezogene Daten erhoben? | Keine über das Produkt. Keine Telemetrie, Analytics, Werbe-IDs — `DAT-03` |
| Telemetrie abschalten? | Keine Produkt-Analytics. Crashes Opt-out in Einstellungen; kein Tresor — `DAT-04` |
| Transit verschlüsselt? | Transfer-Payloads unter post-quanten-authentifizierter Session versiegelt — `CRY-07` |
| Im Ruhezustand verschlüsselt? | Authentifizierte Verschlüsselung pro Geheimnis + relationaler Store — `CRY-04`, `CRY-11` |
| Datenresidenz? | Keine Tresordaten auf einem Server, die in einer Region platziert würden. Bestell- und Berechtigungsdatensätze des Single-Machine-Builds liegen beim Zahlungsdienst |
| Löschung? | Lokal: löschen, Reset, App-Daten entfernen. Deinstall kann Daten lassen — zuerst Reset — `DAT-09` |
| GDPR-konform? | Keine öffentliche Compliance-Behauptung. Architektur minimiert Daten; bewerten Sie Ihr Regime — [Datenschutz §7](data-protection.md#7-compliance-haltung-klar-benannt) |

---

## 6. Schwachstellen und Zusicherung

| Frage | Antwort |
|----------|--------|
| Disclosure-Richtlinie? | Ja — [SECURITY.md](SECURITY.md), ausgerichtet an ISO/IEC 29147 und 30111 |
| Bestätigungszeit? | Ziel 5 Werktage; Bewertung 10; Fix bei hoher Schwere 30. Ziele, keine Verträge — [Zusicherung §5](assurance.md#5-schwachstellenbehandlung) |
| Auditiert? | Noch nicht. Kein SOC 2, ISO 27001, Pentest — `ASR-04` |
| Bug bounty? | Nein, nicht impliziert |
| SBOM? | Nicht veröffentlicht; auf Anfrage, Veröffentlichung Planned — [Zusicherung §3](assurance.md#3-was-nicht-verifiziert-ist) |
| Secure SDL? | NIST SP 800-218-Vokabular; keine Zertifizierung oder öffentlicher Ausnahme-Prozess |
| Fund vs. Behauptung? | Dokumentation mit Code korrigiert — `ASR-08` |

---

## 7. Was wir öffentlich beantworten oder nicht

**Öffentliche Antwort in diesen Dokumenten**: Primitive und Parameter auf Klassenebene, Verwahrungsstufen, Bedrohungsabdeckung, Ausgänge, Dritte, Restrisiko, Release-Status.

**Unter schriftlicher Vereinbarung** — [Zusicherung §6](assurance.md#6-nachweise-unter-nda): plattformspezifische Verwahrung, Testnachweise, Integrator-Schemas und Wire-Formate, Architektur-Review, bekannte Issues.

**Niemals**: was eine konkrete Build zielbar macht; nicht bewertete Compliance.

---

## 8. Kommerziell und Lebenszyklus

| Frage | Antwort |
|----------|--------|
| Lizenz | Kostenloser Plan mit Eintrags- und Übertragungsgrenzen; ein Einmalkauf über die Plattform-Stores oder direkt für den Single-Machine-Build schaltet unbegrenzte Anzahlen und Übertragungen frei und ist über Neuinstallationen hinweg wiederherstellbar. Kein Abo |
| Serverseitige Lizenz? | Nein. Berechtigung wird über den Plattform-Store geprüft oder für den Single-Machine-Build gegen den Berechtigungs-Endpunkt des Anbieters; der Tresor selbst hängt nie davon ab, dass diese Prüfung erfolgreich ist |
| Support | Öffentlicher Tracker für Docs; privater Kanal [SECURITY.md](SECURITY.md) für Schwachstellen |
| Roadmap | 2.3.4 Password Autofill, 2.3.8 Tresoreintragstypen und SSH-Agent sowie 2.4.0 Passkeys (alle Shipped); 2.5.0 Wallet-Bankkarten und Krypto-Backup-Datensätze (Planned) — [Meilensteine](milestones/00-overview.md) |
| Wenn der Anbieter weg ist? | Lokaler Tresor, dokumentiertes Format; eigenständige Backups. Langzeit-Lesbarkeit hängt von der Stabilität des Chiffretext-Formats ab und bei kostenpflichtiger Entsperrung von der Store-Verfügbarkeit oder einer bereits geprüften Berechtigung — `CRY-02` |

---

## Provenance

Antworten konsolidieren [Kryptographie](cryptography.md), [Bedrohungsmodell](threat-model.md),
[Datenschutz](data-protection.md), [Zusicherung](assurance.md) und Meilensteine.
Kein kommerzielles Material, Vertrag oder interner Fragebogen wird reproduziert.
