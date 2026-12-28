# Zusicherung

Was für Zafonyx Local verifiziert ist, wie, und was nicht. Dieses Dokument hilft Reviewern, getestete Garantien von Designabsichten zu trennen — und Lücken dokumentiert zu lassen statt im Fragebogen.

| | |
|---|---|
| **Document status** | Public |
| **Gilt für** | 2.0 bis 2.4.1 (ausgeliefert); geplante Punkte gekennzeichnet |
| **Claim-Kennungen** | `ASR-nn` |
| **Zusammen lesen mit** | [offene Fragen](open-questions.md) für Grenzen jeder Behauptung |

---

## 1. Was verifiziert ist

Jede ausgelieferte Sicherheitseigenschaft wird von einem Test gehalten, der scheitert, wenn die Eigenschaft bricht.
Eigenschaften sind nach Meilenstein gelistet; diese Tabelle zeigt, wie sie gehalten werden.

| Eigenschaft | Kontrolle | Meilenstein |
|----------|---------|-----------|
| Geheimnisse im Ruhezustand verschlüsselt, nur bei Offenlegung entschlüsselt | Round-Trip- und Ruhezustands-Inspektion | M0, M1 |
| App-Daten-Ordner-Kopie ergibt auf Hardware-Plattform keinen Schlüssel | Öffnen der Kopie auf echten Geräten | M2 |
| Schlüsselfreigabe erfordert Präsenz; Abbruch lässt Tresor gesperrt | Negativtest pro Stufe | M2 |
| Fehlgeschlagene Wrap-Korrektur wechselt den Schlüssel oder sperrt den Tresor | Fehlerinjektion beim Wrap-Upgrade | M2 |
| Migration überträgt jeden Datensatz und entfernt altes Format nach Verifikation | Vollständiger Vergleich, dann Rollback bei injiziertem Fehler | M3 |
| Doppelte Titel und verwaiste Links vom Store abgelehnt | Versuch von jedem Schreibpfad | M3 |
| Container öffnet nur mit richtiger Passphrase und lehnt jede Änderung ab | Round-Trip, 1-Bit-Korruption von Body und Header | M4 |
| Transfer erfordert Pairing-Token und Session-PIN | Negativtests in Paaren | M4 |
| Falscher Token und falsche PIN scheitern identisch | Vergleich beobachtbaren Verhaltens | M4 |
| Alte Protokollversion vor Verbindung abgelehnt | Downgrade-Versuch | M4 |
| Empfänger kann nicht in Sender-Tresor schreiben | Schreibversuch während der Freigabe | M4 |
| Importierte Codes stimmen mit Quell-App | Gegenprüfung mit Referenzgeneratoren | M1 |
| Ein Passkey-Private-Key ist im Ruhezustand Chiffretext und wird erst nach Nutzerpräsenz zum Signieren freigegeben | Ruhezustands-Inspektion und ein Negativtest, der die Präsenzaufforderung abbricht | M7 |
| Eine Assertion erfordert eine Nutzerpräsenz-Geste; es gibt keinen stillen Signierpfad | Assertionsversuch ohne Geste und bei gesperrtem Tresor | M7 |
| Passkeys machen einen Round-Trip durch Backup und Transfer, neu verschlüsselt; ein älterer Peer erhält nur Passwörter und Codes | Round-Trip- und versionsübergreifende Peer-Prüfungen | M7 |
| Tresoreintragstypen halten ihre Felder und Geheimnisse getrennt; nur Login-Einträge werden von Autofill und Quick Search angeboten | Round-Trip- und Negativsichtbarkeitsprüfungen pro Typ | 2.3.8 |
| SSH-Private-Keys sind im Ruhezustand Chiffretext und werden erst nach Freigabe pro Anfrage zum Signieren freigegeben; eine abgelehnte, abgebrochene oder gesperrte Anfrage signiert nichts | Ruhezustands-Inspektion, negative Freigabe- und Sperrtests und Host-Scope-Tests | 2.3.8 |
| Password Autofill bietet nur passende Login-Einträge an, erfordert einen entsperrten Tresor und löscht die Apple-Autofill-Kopie beim Sperren | Passende Fixtures, negative Lock-Gate-Tests und Ruhezustands-Kopie-Inspektion | 2.3.4 |

**`ASR-01`** Eine Sicherheitseigenschaft ist nur Shipped, wenn ein Test daran scheitern kann. Ohne ausführbaren Test ist sie **entworfen**, nicht garantiert.

**`ASR-02`** Schlüsselverwahrung wird auf echter Hardware pro unterstützter Stufe getestet, inkl. ohne Chip, um den degradierten Pfad zu üben.

---

## 2. Wie Kontrolle läuft

Auf für Reviewer nützlicher Ebene, ohne Testplan zu veröffentlichen, der die Implementierung kartiert:

- **Round-Trip- und Ruhezustands-Inspektion** für jeden verschlüsselten Datensatztyp.
- **Negativtests** für jedes Gate: falscher Credential, abgebrochene Eingabe, veränderte Einträge, downgraded Peer, replayed Message, abgelehnte SSH-Signieranfrage und Autofill-Anfrage bei gesperrtem Tresor.
- **Fehlerinjektion** an zwei Datenverlust-Punkten: Wrap-Upgrade und Store-Migration.
- **Gerätematrix** für Verwahrungsstufen, Hardware und Emulatoren, inkl. ohne Chip.
- **Verhaltensvergleich** für Untrennbarkeit — falscher Token soll wie falsche PIN für den Peer wirken.
- **Plattform- und Browser-Prüfungen** für Passkey-Erstellung und Assertion über die unterstützten
  Betriebssystem-Provider, nicht nur eine simulierte Relying Party.

**`ASR-03`** Tests decken Fehler ab, nicht nur Erfolg.

---

## 3. Was nicht verifiziert ist

Klar benannt: Reviewer finden diese Lücken; Überraschung kostet mehr Vertrauen als ein deklariertes Loch.

| Nicht erledigt | Konsequenz für Sie |
|----------|----------------------|
| **Kein unabhängiges Sicherheitsaudit** | Keine unabhängige Firma hat Design oder Implementierung geprüft. Die Zusicherung hier stammt aus erster Hand |
| **Kein Penetrationstest-Bericht** | Nichts zum Teilen, öffentlich oder unter NDA |
| **Keine Zertifizierung** | Kein SOC 2, ISO/IEC 27001, FIPS 140-3 oder Common Criteria |
| **Keine formale Verifikation** | Design geprüft und getestet, nicht bewiesen |
| **Kein Bug-Bounty** | Meldungen willkommen und gewürdigt; unbezahlt |
| **Kein veröffentlichtes SBOM** | Nicht produziert; auf Anfrage; Veröffentlichung Planned |
| **Keine reproduzierbare Build-Behauptung** | Store-Builds werden über die Plattform-Stores verteilt; wir beanspruchen keinen verifizierbaren Build |
| **Keine Ausführungs-Sandbox** | Live injizierter Prozess außerhalb des Umfangs — [Bedrohungsmodell](threat-model.md#5-restrisiko) |

**`ASR-04`** Fehlendes Audit ist offengelegt. Wo eine Garantie nur auf First-Party-Tests basiert, sagt dieses Dokument das.

---

## 4. Distribution und Updates

**`ASR-05`** Store-Builds werden über die Plattform-Stores verteilt, die Updates signieren und liefern. Für einen Store-Build gibt es keinen Sideload-Update-Kanal. Der Single-Machine-Build wird direkt verteilt und liest zusätzlich eine Update-Definition von `app.passwordsafevault.com`; diese Definition beschreibt den Update-Bildschirm und enthält keine Tresordaten — ihr Servername ist in [data-monitor §8](data-monitor.md#8-die-erwarteten-servernamen-allow-list) aufgeführt.

**`ASR-06`** Update erhält Tresor: stabile Package-Identität, Verwahrungsänderung schreibt Wrap nicht Inhalt; weder Neuverschlüsselung noch Kauf-Invalidierung.

**`ASR-07`** Unterstützte Versionen und Fix-Policy in [SECURITY.md](SECURITY.md). Abgelöste Linie: nur kritische Fixes nach Ermessen; Ende des Supports: keine.

---

## 5. Schwachstellenbehandlung

Zusammenfassung von [SECURITY.md](SECURITY.md); dieses Dokument ist die Referenz:

- Private Meldung über GitHub Private Vulnerability Reporting in diesem Repo.
- Ziele: Bestätigung in 5 Werktagen, Bewertung in 10, Fix bei hoher Schwere in 30,
  koordinierte Offenlegung normalerweise 90 Tage nach Meldung. Ziele, keine Verträge.
- Advisories über GitHub Security Advisories; CVE wenn gerechtfertigt.
- Sicherer Hafen für Forschung in gutem Glauben im Umfang.

**`ASR-08`** Eine Schwachstelle, die einer öffentlichen Behauptung widerspricht, wird als Docs- und Code-Defekt behandelt; beides wird korrigiert.

---

## 6. Nachweise unter NDA

Wenn ein Engagement mehr braucht als dieses Repo — Plattformdetail, Schemata, Wire-Formate, Testnachweise — Teilen unter schriftlicher Vereinbarung, nie im öffentlichen Repo. Inhalt und Grenzen:

**Verfügbar unter schriftlicher Vereinbarung**

- Implementierungsdetail der Verwahrung pro Plattform und Stufe pro Geräteklasse.
- Testnachweise für Eigenschaften aus §1 und verwendete Gerätematrix.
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

| Präfix | Dokument |
|--------|----------|
| `CRY-nn` | [Kryptographie](cryptography.md) |
| `THR-nn` | [Bedrohungsmodell](threat-model.md) |
| `DAT-nn` | [Datenschutz](data-protection.md) |
| `ASR-nn` | dieses Dokument |

**`ASR-10`** Jede ID ist einmal definiert und jede Referenz löst auf. CI prüft bei jedem Push und PR automatisch: dangling oder duplizierte ID, kaputter Link oder Anker, inkonsistente Release-Tabelle, Dokument außerhalb des Offenlegungsmodells, geschrumpftes Set, das Checks leer macht, oder Commit, der ein automatisiertes Tool als Co-Author credittet.

---

## Provenance

Aus Eigenschaften-Listen und Risikoabschnitten von
[M0](milestones/m0-foundation.md#7-security-properties) bis
[M4](milestones/m4-zero-trust-transfer.md#6-security-properties), den Passkey-Eigenschaften in
[M7 §6](milestones/m7-passkeys.md#6-security-properties), den ausgelieferten 2.3.4–2.3.8-Prüfungen für
Password Autofill, Tresoreintragstypen und den SSH-Agent, den Kompatibilitätsregeln in
[offene Fragen §3](open-questions.md#3-kompatibilität-und-upgrade-regeln), und
[SECURITY.md](SECURITY.md). Keine internen Testpläne, Defektverfolgung oder Engagement-Dossiers reproduziert.
