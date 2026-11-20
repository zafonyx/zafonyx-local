# Assurance

Was für Zafonyx Local verifiziert ist, wie, und was nicht. Dieses Dokument hilft Reviewern, getestete Garantien von Designabsichten zu trennen — und Lücken dokumentiert zu lassen statt im Fragebogen.

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 2.0 through 2.3.0 (shipped); geplante Punkte gekennzeichnet |
| **Claim identifiers** | `ASR-nn` |
| **Read this with** | [open questions](open-questions.md) für Grenzen jeder Behauptung |

---

## 1. Was verifiziert ist

Jede shipped Security property wird von einem Test gehalten, der scheitert, wenn die property bricht.
Properties sind nach Meilenstein gelistet; diese Tabelle zeigt, wie sie gehalten werden.

| Property | Control | Milestone |
|----------|---------|-----------|
| Geheimnisse ciphertext at rest, nur bei Offenlegung entschlüsselt | Round-trip und At-rest-Inspektion | M0, M1 |
| App-Daten-Ordner-Kopie ergibt auf Hardware-Plattform keinen Schlüssel | Copy-open auf echten Geräten | M2 |
| Schlüsselfreigabe erfordert Presence; Abbruch lässt Tresor gesperrt | Negativtest pro Stufe | M2 |
| Fehlgeschlagene Wrap-Korrektur re-keyed oder sperrt Tresor nicht | Fault injection beim Wrap-Upgrade | M2 |
| Migration überträgt jeden Datensatz und entfernt altes Format nach Verifikation | Full compare dann rollback bei injiziertem Fehler | M3 |
| Doppelte Titel und verwaiste Links vom Store abgelehnt | Versuch von jedem Schreibpfad | M3 |
| Container öffnet nur mit richtiger Passphrase und lehnt jede Änderung ab | Round-trip, 1-Bit-Korruption Body und Header | M4 |
| Transfer erfordert Pairing token und Session PIN | Negativtests in Paaren | M4 |
| Falscher Token und falsche PIN scheitern identisch | Vergleich beobachtbaren Verhaltens | M4 |
| Alte Protokollversion vor Verbindung abgelehnt | Downgrade-Versuch | M4 |
| Empfänger kann nicht in Sender-Tresor schreiben | Schreibversuch während Share | M4 |
| Importierte Codes stimmen mit Quell-App | Cross-check mit Referenzgeneratoren | M1 |

**`ASR-01`** Eine Security property ist nur Shipped, wenn ein Test daran scheitern kann. Ohne ausführbaren Test ist sie **designed**, nicht garantiert.

**`ASR-02`** Schlüsselverwahrung wird auf echter Hardware pro unterstützter Stufe getestet, inkl. ohne Chip, um den degradierten Pfad zu üben.

---

## 2. Wie Kontrolle läuft

Auf für Reviewer nützlicher Ebene, ohne Testplan zu veröffentlichen, der die Implementierung kartiert:

- **Round-trip und At-rest-Inspektion** für jeden verschlüsselten Datensatztyp.
- **Negativtests** für jedes Gate: falscher Credential, abgebrochene Eingabe, veränderte Einträge, downgraded Peer, replayed Message.
- **Fault injection** an zwei Datenverlust-Punkten: Wrap-Upgrade und Store-Migration.
- **Gerätematrix** für Verwahrungsstufen, Hardware und Emulatoren, inkl. ohne Chip.
- **Verhaltensvergleich** für Untrennbarkeit — falscher Token soll wie falsche PIN für den Peer wirken.
- **Tests gegen echten Service** für Passkey-Integration nach Start, nicht nur simulierter RP.

**`ASR-03`** Tests decken Fehler ab, nicht nur Erfolg.

---

## 3. Was nicht verifiziert ist

Klar benannt: Reviewer finden diese Lücken; Überraschung kostet mehr Vertrauen als ein deklariertes Loch.

| Not done | Consequence for you |
|----------|----------------------|
| **Kein Third-Party-Security-Audit** | Keine unabhängige Firma hat Design oder Implementierung geprüft. Assurance hier ist first-party |
| **Kein Penetration-Test-Report** | Nichts zum Teilen, öffentlich oder unter NDA |
| **Keine Zertifizierung** | Kein SOC 2, ISO/IEC 27001, FIPS 140-3 oder Common Criteria |
| **Keine formale Verifikation** | Design reviewed und getestet, nicht bewiesen |
| **Kein Bug Bounty** | Meldungen willkommen und gewürdigt; unbezahlt |
| **Kein veröffentlichtes SBOM** | Nicht produziert; auf Anfrage; Veröffentlichung Planned |
| **Keine reproduzierbare Build-Behauptung** | Distribution über Plattform-Stores |
| **Keine Execution-Sandbox** | Live injizierter Prozess außerhalb Scope — [threat model](threat-model.md#5-residual-risk) |

**`ASR-04`** Fehlendes Audit ist offengelegt. Wo eine Garantie nur auf First-Party-Tests basiert, sagt dieses Dokument das.

---

## 4. Distribution und Updates

**`ASR-05`** Builds laufen über Plattform-Stores, die signieren und Updates liefern. Kein Sideload, kein Auto-Update von einem Vendor-Endpunkt.

**`ASR-06`** Update erhält Tresor: stabile Package-Identität, Verwahrungsänderung schreibt Wrap nicht Inhalt; weder Re-Encrypt noch Kauf-Invalidierung.

**`ASR-07`** Unterstützte Versionen und Fix-Policy in [SECURITY.md](SECURITY.md). Superseded line: nur kritische Fixes nach Ermessen; End of life: keine.

---

## 5. Schwachstellenbehandlung

Zusammenfassung von [SECURITY.md](SECURITY.md); dieses Dokument ist referenz:

- Private Meldung über GitHub Private Vulnerability Reporting in diesem Repo.
- Ziele: Ack in 5 Werktagen, Bewertung in 10, High-Severity-Fix in 30,
  koordinierte Offenlegung normalerweise 90 Tage nach Meldung. Ziele, keine Verträge.
- Advisories über GitHub Security Advisories; CVE wenn gerechtfertigt.
- Safe harbour für gute-faith Research im Scope.

**`ASR-08`** Eine Schwachstelle, die einer öffentlichen Behauptung widerspricht, wird als Docs- und Code-Defekt behandelt; beides wird korrigiert.

---

## 6. Nachweise unter NDA

Wenn ein Engagement mehr braucht als dieses Repo — Plattformdetail, Schemata, Wire-Formate, Testnachweise — Teilen unter schriftlicher Vereinbarung, nie im öffentlichen Repo. Inhalt und Grenzen:

**Verfügbar unter schriftlicher Vereinbarung**

- Implementierungsdetail der Verwahrung pro Plattform und Stufe pro Geräteklasse.
- Testnachweise für Properties aus §1 und verwendete Gerätematrix.
- Schema- und Wire-Format-Doku für Integratoren mit Interop-Bedarf.
- Architektur-Review mit Maintainern.
- Liste bekannter Issues und Remediation-Status.

**Unter keiner Vereinbarung verfügbar**

- Tresorschlüssel, Kundendaten, jeder pro-Gerät-Wert.
- Nicht existierende Audit-Reports. Ein NDA erzeugt keine Beweise.
- Nicht bewertete Compliance-Erklärungen.

**`ASR-09`** Nichts Zurückgehaltenes schützt Produktreputation. Es wird zurückgehalten, um Angriffskarten zu vermeiden. Alles Materielle für Vertrauensentscheidungen steht bereits in diesem Repo.

---

## 7. Rückverfolgbarkeit

Behauptungen tragen IDs zur Zitation und Automatisierung:

| Prefix | Document |
|--------|----------|
| `CRY-nn` | [cryptography](cryptography.md) |
| `THR-nn` | [threat model](threat-model.md) |
| `DAT-nn` | [data protection](data-protection.md) |
| `ASR-nn` | dieses Dokument |

**`ASR-10`** Jede ID ist einmal definiert und jede Referenz löst auf. CI prüft bei jedem Push und PR automatisch: dangling oder duplizierte ID, kaputter Link oder Anker, inkonsistente Release-Tabelle, Dokument außerhalb des Offenlegungsmodells, geschrumpftes Set, das Checks leer macht, oder Commit, der ein automatisiertes Tool als Co-Author credittet.

---

## Provenance

Aus Property-Listen und Risikoabschnitten von
[M0](milestones/m0-foundation.md#7-security-properties) bis
[M4](milestones/m4-zero-trust-transfer.md#6-security-properties), Kompatibilitätsregeln in
[open questions §3](open-questions.md#3-kompatibilität-und-upgrade-regeln), und
[SECURITY.md](SECURITY.md). Keine internen Testpläne, Defect-Tracking oder Engagement-Dossiers reproduziert.