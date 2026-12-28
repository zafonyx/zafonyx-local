# Zafonyx Local — Öffentliche Sicherheitsdokumentation

[Zafonyx Local](https://www.zafonyx.com) ist ein lokaler Tresor für Sicherheitsdaten unter Windows, macOS,
iOS/iPadOS und Android. Logins, Passkeys, SSH-Schlüssel, API-Schlüssel und Schlüsselpaare bleiben auf Ihren Geräten.
Teilen Sie sie zwischen Geräten, exportieren Sie ein versiegeltes Backup und importieren Sie es zurück. Es gibt keinen Cloud-Tresor und
keinen Cloud-Sync. Dieses Repository ist die öffentliche Sicherheitsdokumentation des Produkts: was das Produkt schützt,
wie es dafür ausgelegt ist, und was es nicht behauptet.

| | |
|---|---|
| **Document status** | Public |
| **Gilt für** | Versionen 2.0 bis 2.4.1 (ausgeliefert) und 2.5.0 (geplant) |
| **Zielgruppe** | Sicherheitsprüfer, Beschaffungsteams, Integratoren, Nutzer |
| **Lizenz** | [CC BY-ND 4.0](../../LICENSE) |

---

## Dieses Produkt in 30 Minuten bewerten

Sie brauchen weder eine NDA noch ein Verkaufsgespräch noch einen Fragebogen, um zu einer ersten Einschätzung zu kommen. Lesen Sie in
dieser Reihenfolge und stoppen Sie, sobald Ihr Prüfstandard erfüllt ist.

| Zeit | Lesen | Die beantwortete Frage |
|------|-------|------------------------|
| 5 Min | Diese Seite | Was ist es, und was ist es ehrlich nicht? |
| 10 Min | [Kryptographie](cryptography.md) | Welche Primitive, welche Schlüssel, wo sie ruhen, was unbewiesen ist |
| 5 Min | [Bedrohungsmodell](threat-model.md) | Gegen wen wir uns verteidigen, und gegen wen ausdrücklich nicht |
| 5 Min | [Datenschutz](data-protection.md) | Was das Gerät verlassen kann (sehr wenig) und unter wessen Kontrolle |
| 5 Min | [Zusicherung](assurance.md) und [offene Fragen](open-questions.md) | Was verifiziert ist, was nur entworfen ist, was unbewiesen ist |

Nutzen Sie anschließend die [Enterprise-FAQ](enterprise-faq.md), um das oben Genannte auf einen Beschaffungsfragebogen
abzubilden, und [SECURITY.md](SECURITY.md), wenn Sie eine Schwachstelle melden.

---

## Was das Produkt ist

- **Lokal zuerst.** Tresor, Schlüssel und Daten bleiben auf Ihren Geräten. Es gibt keinen Server, der
  den Tresor oder seinen Schlüssel hält, kein Kontosystem und keinen Cloud-Sync. Lokaler Netzwerk-Sync und
  Einweg-Freigabe bewegen Daten nur zwischen Ihren eigenen Geräten; ein versiegeltes Backup kann vom Nutzer exportiert und
  importiert werden.
- **Vier Plattformen** mit einer gemeinsamen Benutzeroberfläche: Windows, macOS, iOS/iPadOS und Android.
  Linux ist Planned; es gibt keinen Web-Tresor, und keiner ist kurzfristig geplant.
- **Kostenlos mit Grenzen, einmalig freigeschaltet.** Der kostenlose Plan enthält jede Funktion mit Eintrags- und
  Übertragungsgrenzen; ein Einmalkauf über die Plattform-Stores — oder direkt für den Single-Machine-Build —
  hebt die Grenzen auf. Es gibt kein Abonnement.
- **Shipped** bis 2.4.1: hardware-umschlossener Tresorschlüssel, der erst nach Anwesenheit des Nutzers freigegeben wird,
  verschlüsselter relationaler Speicher mit verifizierter Migration, versiegelter Backup-Container, authentifizierter
  post-quantenfähiger lokaler Sync und Einweg-Freigabe, integrierter Authenticator, Tresoreintragstypen (Logins,
  SSH-Schlüssel, API-Schlüssel und öffentliche/private Schlüsselpaare), SSH-Agent unter macOS und Windows, Password
  Autofill unter Apple (Safari und System-Apps) und Android (Chrome getestet), und Passkeys als
  Plattform-Authenticator. Windows nutzt derzeit Auto-Type in der App; Web-Formular-Autofill wartet auf eine
  Browser-Erweiterung, die noch nicht ausgeliefert ist.
- **Planned**: ein Wallet-Bereich für Bankkarten und Kryptowährungs-Backup-Datensätze (2.5.0). Geplantes Material ist Design, kein ausgeliefertes
  Verhalten, und ist überall entsprechend gekennzeichnet.

---

## Dokumentenkarte

| Dokument | Beantwortet | Lesen, wenn Sie … |
|----------|-------------|-------------------|
| [cryptography.md](cryptography.md) | Primitive, Parameter, Schlüsselhierarchie, Verwahrungsstufen, Claim-IDs | Kryptograph oder Sicherheitsarchitekt sind |
| [threat-model.md](threat-model.md) | Vermögenswerte, Angreifer, Vertrauensgrenzen, verbleibendes Risiko | Risikobewertung oder Design-Review durchführen |
| [data-protection.md](data-protection.md) | Datenbestand, Ausgangspfade, Dritte, Aufbewahrung | Datenschutzbeauftragter, DPO oder Rechtsprüfer sind |
| [data-monitor.md](data-monitor.md) | Praktische Anleitung zur Paketaufzeichnung, um beobachteten Verkehr mit der Behauptung zu vergleichen | Wer den Ausgangsverkehr selbst prüfen will |
| [assurance.md](assurance.md) | Was verifiziert ist, wie, und was nicht zertifiziert ist | Unsere Behauptungen prüfen statt nur lesen |
| [enterprise-faq.md](enterprise-faq.md) | Beschaffungsantworten, N/A-Liste, NDA-Grenze | Einen Lieferantenfragebogen ausfüllen |
| [glossary.md](glossary.md) | Jeder Begriff in diesen Dokumenten | Neu im Produkt oder in der Domäne |
| [milestones/00-overview.md](milestones/00-overview.md) | Architektur, Abhängigkeiten, übergreifende Invarianten | Das Gesamtsystem auf einer Seite wollen |
| [milestones/](milestones/) m0–m7 | Ein Dokument pro Meilenstein: Ziel, Problem, Design, verworfene Alternativen, Eigenschaften, Risiken | Eine bestimmte Garantie prüfen |
| [open-questions.md](open-questions.md) | Offene Umfangsentscheidungen, bekannte Grenzen, Behauptungen lesen | Entscheiden, wie weit jede Behauptung reicht |
| [SECURITY.md](SECURITY.md) | So melden Sie eine Schwachstelle | Forscher oder Triage eines Findings |
| [documentation-set.md](documentation-set.md) | Offenlegungsmodell: was wir veröffentlichen, zurückhalten und warum | Prüfen, ob wir konsistent sind |

---

## Was wir veröffentlichen und was wir zurückhalten

Diese Dokumente sind auf dem Niveau verfasst, den kommerzielle Sicherheitsprodukte üblicherweise veröffentlichen: genug,
damit Leser das Design beurteilen und entscheiden können, ob sie ihm vertrauen — und nicht genug, um das Produkt nachzubauen
oder einen Angriff auf einen bestimmten Build zu zielen.

**Veröffentlicht**: Produktziele, die Sicherheitseigenschaft jedes Meilensteins, Bedrohungsmodell,
Designentscheidungen und verworfene Alternativen, kryptographische Primitive und Parameterklassen,
die nutzerseitige Garantien beeinflussen, die Fähigkeitsstufe einer Plattform, Garantien, die
von außerhalb der Implementierung prüfbar sind, bekannte Grenzen und die Release-Zeitleiste.

**Zurückgehalten**: plattformspezifische Implementierungsdetails, Repository-Layout, Funktions- und Modulnamen,
Schema- und Wire-Formate, Paket- und Store-IDs, exakte Tuning-Schwellen und Kostenparameter
sowie jeder Credential- oder gerätespezifische Wert.

Das vollständige Modell, einschließlich dessen, was unter schriftlicher Vereinbarung verfügbar ist, steht in
[documentation-set.md](documentation-set.md). Produkttuning-Werte werden als Bereiche oder als
qualitative Aussagen veröffentlicht. Durch einen veröffentlichten Standard festgelegte Konstanten — Standard-
TOTP-Periode, Schlüssellänge einer Chiffre — werden exakt genannt, weil deren Zurückhaltung nur einen
bereits öffentlichen Standard verschleiern würde.

---

## Was wir nicht behaupten

Prüfer sollten jede Lesart stärker als diese Liste verwerfen:

- **Noch keine externe Sicherheitsprüfung oder Zertifizierung.** Es wird weder SOC 2, ISO/IEC 27001, FIPS 140-3
  noch Common Criteria innehaben noch impliziert. [Zusicherung](assurance.md) legt fest,
  was verifiziert ist und was nicht.
- **Kein Schutz gegen ein kompromittiertes Betriebssystem**, noch gegen Code, der während einer
  kryptographischen Operation in den laufenden Prozess injiziert wird. Hardware-Umschließung härter Offline-Kopien
  und ruhenden Speicher; sie ist kein Laufzeit-Sandbox.
- **Kein Cloud-Tresor, kein Cloud-Sync, keine Wiederherstellung.** Es gibt keinen serverseitigen Tresor, kein Schlüssel-Escrow,
  keine Anbieter-Wiederherstellung und keinen Weg, eine vergessene Backup-Passphrase wiederherzustellen. Lokaler Netzwerk-Sync und
  Freigabe erfolgen Gerät-zu-Gerät und erfordern Nutzeraktion. Das ist eine Design-Eigenschaft, kein fehlendes Feature.
- **Kein serverseitig gehaltener Tresor, keine serverseitig erzwungene Lizenz.** Kein Server hält Tresordaten, einen Escrow-Schlüssel
  oder eine Kopie Ihres Tresors. Der Plattform-Store — oder für den Single-Machine-Build der Berechtigungs-Endpunkt des
  Anbieters — wird zur Kaufbestätigung konsultiert; keiner von beiden erhält Tresordaten.
- **Geplante Meilensteine sind Designs.** M5–M6 beschreiben beabsichtigten Umfang; sie sind kein ausgeliefertes
  Verhalten und geben keine Garantie, bis sie veröffentlicht sind.

---

## Repository-Layout

```
README.md                 Repository-Schaltzentrale (alle Locales)
SECURITY.md               Repository-Sicherheitsschaltzentrale (alle Locales)
LICENSE                   CC BY-ND 4.0
Makefile                  einzelner Einstieg für den Dokumentations-Check
docs/en/                  englisches Dokumentenset (Referenzbaum)
docs/en/README.md         englische Ausgangsseite
docs/en/SECURITY.md       englische Schwachstellen-Offenlegungsrichtlinie
docs/en/documentation-set.md  Offenlegungsmodell und Meilenstein-Index
docs/en/milestones/       ein Dokument pro Meilenstein, m0 bis m7
docs/{locale}/            übersetzte Spiegel dieses Baums
tools/docs_check.py       Offenlegungs- und Konsistenz-Gate
tools/hooks/              commit-msg-Hook, der einen automatischen Co-Author-Trailer ablehnt
.github/workflows/        führt das Gate bei jedem Push und Pull Request aus
```

Das Gate läuft in CI bei jedem Push und Pull Request. Ein Dokument, das das Offenlegungsmodell verlässt —
oder zwei Dokumente, die widersprechen — bricht den Build, statt erst im Review aufzufallen. Es
scannt auch die Commit-Historie und lehnt einen Co-Author-Trailer der Commits schreibenden Tooling ab,
damit ein Agent nie als Mitwirkender dieses Repositorys geführt wird. Lokal führt `make check`
dasselbe aus. `make self-test` beweist, dass die Regeln noch greifen.

Derselbe Trailer wird vor dem Commit durch den `commit-msg`-Hook abgewiesen. Einmal pro
Klon aktivieren:

```bash
git config core.hooksPath tools/hooks
```

Eine Message mit dem Trailer wird rundweg abgelehnt, damit sie nicht in die Historie gelangt und
nicht nachträglich umgeschrieben werden muss.

## Schwachstelle melden

Öffnen Sie kein öffentliches Issue. Siehe [SECURITY.md](SECURITY.md) für den privaten Kanal, Umfang und
was beizufügen ist. Senden Sie niemals echte Tresorinhalte, Passwörter, Seeds oder private Schlüssel.

## Lizenz

Diese Dokumente stehen unter [CC BY-ND 4.0](../../LICENSE): Sie dürfen sie unverändert
weitergeben, mit Namensnennung. Das Produkt selbst ist proprietär.
