# Zafonyx Local — Dokumentensatz

Öffentliche technische Dokumentation für **Zafonyx Local**, einen lokalen Tresor für Sicherheitsdaten. Logins, Passkeys, SSH-Schlüssel, API-Schlüssel und Schlüsselpaare bleiben auf den Geräten des Nutzers; Sync und Einweg-Freigabe laufen über das lokale Netzwerk, und Backup-Export und -Import bewegen einen versiegelten Container. Der Satz beschreibt die erreichte Sicherheitsarchitektur, die angestrebten Garantien und die verbleibenden Meilensteine.

| | |
|---|---|
| **Document status** | Public |
| **Umfasst** | Versionen 2.0 bis 2.4.1 (ausgeliefert) und 2.5.0 (geplant) |
| **Zielgruppe** | Nutzer, Security-Reviewer, Integratoren, Interessenten |
| **Nicht** | Implementierungsleitfaden, Audit-Bericht oder Ersatz für Ihre eigene Bedrohungsbewertung |

Neu im Set? Starten Sie auf der [Startseite](README.md) mit dem 30-Minuten-Evaluierungspfad oder mit [00-Übersicht](milestones/00-overview.md) für die gesamte Architektur auf einer Seite.

---

## Der Dokumentensatz

| Dokument | Was es abdeckt |
|----------|----------------|
| [Kryptographie](cryptography.md) | Primitive, Schlüsselhierarchie, Verwahrungsstufen, Parameterpolitik, was nicht beansprucht wird |
| [Bedrohungsmodell](threat-model.md) | Assets, Angreifer, Vertrauensgrenzen, STRIDE-Zusammenfassung, Restrisiko |
| [Datenschutz](data-protection.md) | Dateninventar, Ausgabepfade, Dritte, Aufbewahrung, Löschung |
| [Zusicherung](assurance.md) | Was verifiziert ist, wie, was nicht zertifiziert ist, Nachweise unter NDA |
| [data-monitor](data-monitor.md) | Praktische macOS- und Windows-Anleitung, um den eigenen Netzwerkverkehr der App zu beobachten und mit der Behauptung zu vergleichen |
| [Enterprise-FAQ](enterprise-faq.md) | Antworten im Beschaffungsformat, N/A-Liste, NDA-Grenze |
| [Glossar](glossary.md) | Jeder hier verwendete Begriff, einmal definiert |
| [Offene Fragen](open-questions.md) | Offene Umfangsentscheidungen, bekannte Grenzen, wie man eine Behauptung liest |
| [milestones/00-overview](milestones/00-overview.md) | Architektur, Abhängigkeiten, übergreifende Invarianten |
| [milestones/](milestones/) m0–m7 | Ein Dokument pro Meilenstein |

Drei Dokumente beantworten zuerst die Fragen kommerzieller Reviewer: **Kryptographie** (ist das Design solide?), **Datenschutz** (was verlässt das Gerät?) und **Zusicherung** (wer hat geprüft, und was passiert bei einer Meldung?).

---

## Offenlegungsmodell

Diese Dokumente folgen dem Offenlegungsniveau, das kommerzielle Security-Produkte für öffentliches Material üblicherweise verwenden: genug, um das Design zu beurteilen — nicht genug, um die Software zu schreiben oder einen Angriff auf eine konkrete Build zu zielen.

**Veröffentlicht**

- Produktziele und die Sicherheitseigenschaft, die jeder Meilenstein etabliert.
- Bedrohungsmodell, gewähltes Design, verworfene Alternativen.
- Kryptographische Primitive und Parameter mit Nutzerbezug.
- Welche Hardware- oder OS-Fähigkeitsklasse eine Plattform nutzt, auf Fähigkeitsebene.
- Garantien, die von außerhalb der Implementierung prüfbar sind.
- Bekannte Grenzen und Restrisiko.
- Release-Zeitplan und Meilenstein-Abhängigkeiten.

**Zurückgehalten**

- Plattformspezifische Implementierungsdetails: API-Wahl, Aufrufsequenzen, Module, native Bridges.
- Repository-Layout, Pfade, Funktionsnamen, Testpfade.
- Datenbankschemata, Tabellen, Spalten, Indizes.
- Persistente Speicherschlüssel, OS-Keystore-Einträge, Konfigurationsschlüssel.
- Wire-Formate: Felder, Byte-Layouts, Associated Data, Endpunkte, Statuscodes.
- Bundle-IDs, Store-Produkt-IDs, Signierung, Umgebungs-Endpunkte.
- Exakte Tuning-Werte: Kosten, Timeouts, Retry-Budgets, Größenlimits.
- Jeder Credential-, Geheimnis- oder Gerätewert.

**Die Grenze zwischen beiden**

- **Standardkonstanten werden exakt veröffentlicht.** Standard-TOTP-Periode, Schlüssellänge, Tag-Länge — durch veröffentlichte Standards festgelegt; sie zu verbergen würde nur Bekanntes verschleiern.
- **Produkt-Tuning wird als Bereich oder qualitativ veröffentlicht.** „Eine begrenzte Anzahl Fehlversuche löst Cooldown aus“ ist veröffentlicht; die Zahl nicht.
- **Fähigkeit, nicht Konfiguration.** „Stützt sich auf Security-Chip, Freigabe nach Geste“ ist veröffentlicht; API, Item-Name und Aufrufsequenz nicht.
- **Test für jeden Satz**: beschreibt er *was garantiert ist* oder *wie es gebaut ist*? Hilft er, eine Build zu zielen? Nennt er ein internes Artefakt? Wenn ja — umschreiben oder streichen.

**Auf Anfrage**

Tieferes Implementierungsmaterial wird nicht veröffentlicht. Wo ein Engagement es wirklich braucht, wird es nur unter schriftlicher Vereinbarung geteilt — nie in einem öffentlichen Repository — siehe [Zusicherung §6](assurance.md#6-nachweise-unter-nda).

**Security-Meldungen**

Wenn Sie eine Schwachstelle vermuten, melden Sie sie vertraulich über den Kanal in [SECURITY.md](SECURITY.md). Öffnen Sie kein öffentliches Issue. Nennen Sie Plattform und Version — niemals echte Tresorinhalte.

---

## Meilensteine

| # | Meilenstein | Release | Status | Thema |
|---|-----------|---------|--------|-------|
| M0 | [Grundlage und Produkt-Shell](milestones/m0-foundation.md) | 2.0 – 2.1 | Shipped | Plattformübergreifende App, lokaler Tresor, einmalige Store-Entsperrung |
| M1 | [Geheimnissicherer Tresor](milestones/m1-secret-safe-vault.md) | 2.2.0 – 2.2.7 | Shipped | Authenticator-Codes, löschbare Geheimnisse, Clipboard-Hygiene |
| M2 | [Hardware-Vertrauenswurzel](milestones/m2-hardware-root-of-trust.md) | 2.2.7 | Shipped auf vier Plattformen | Hardware-gewrappter Tresorschlüssel, präsenzgesteuert |
| M3 | [Verschlüsselter Datenspeicher](milestones/m3-encrypted-data-store.md) | 2.2.8 | Shipped | Verschlüsselter relationaler Store mit verifizierter Migration |
| M4 | [Zero-Trust-Transfer](milestones/m4-zero-trust-transfer.md) | 2.3.0 | Shipped | Versiegelter Backup-Container, Einweg-Freigabe, post-quanten Pairing |
| M5 | [Wallet: Bankkarten](milestones/m5-wallet-bank-cards.md) | 2.5.0 | Planned | Account / Wallet / Securities-Split, Kartendatensätze |
| M6 | [Wallet: Kryptowährung](milestones/m6-crypto-wallet.md) | 2.5.0 | Planned | Nur-Speicher-Krypto-Backup-Datensätze |
| M7 | [Passkeys](milestones/m7-passkeys.md) | 2.4.0 | Shipped | Passkey-Speicher und Plattform-Authenticator |

Siehe [open-questions.md](open-questions.md) für offene Umfangsentscheidungen und Grenzen jeder Behauptung.

## Status-Legende

| Status | Bedeutung |
|--------|-----------|
| Shipped | In einer veröffentlichten Build verfügbar |
| In progress | Teilweise verfügbar; nicht auf jeder unterstützten Plattform vollständig |
| Planned | Design existiert; Implementierung nicht gestartet |

## Grundregeln

1. **Sicherheitseigenschaften sind Invarianten, keine Features.** Die Regeln in [00-Übersicht](milestones/00-overview.md#3-übergreifende-invarianten) gelten für jeden Meilenstein. Abschwächung erfordert eine dokumentierte Entscheidung.
2. **Geheimnisse sind Bytes, kein Text.** Ein entschlüsseltes Geheimnis wird nie als unveränderlicher String gehalten; es lebt in einem löschbaren Puffer mit genau einem Owner.
3. **Kein stilles Downgrade.** Versions- und Protokoll-Gates lehnen alte Peers ab statt auf schwächere Pfade zurückzufallen.
4. **Metadaten sind Daten.** Kategorienamen, Titel und Notizen sind so vertraulich wie die Geheimnisse daneben.
5. **Datensatztypen sind isoliert.** Tresoreintragstypen (Login, SSH-Schlüssel, API-Schlüssel, öffentliches/privates Schlüsselpaar) teilen sich den Tresoreintrags-Store, behalten aber eigene Feldsätze; Authenticator-Einträge, Passkeys, Karten und Krypto-Backups teilen keine Liste und kein Schema mit ihnen.
6. **Behauptungen sind begrenzt.** Eine Garantie hier gilt für ruhende Daten und Netzwerktransport — nicht für kompromittiertes OS oder live injizierten Prozess.

## Konventionen

- „Tresorschlüssel": der 32-Byte-Symmetrieschlüssel, der Tresorinhalte schützt.
- „Versiegelt": authentifizierte Verschlüsselung unter einem Schlüssel, den nur die vorgesehene Partei ableiten kann.
- „Hardware-versiegelt": Tresorschlüssel von einem nicht exportierbaren Chip- oder OS-Keystore-Schlüssel gewrappt, Freigabe erfordert Nutzerpräsenz.
- „Tresoreintragstyp“ meint Login, SSH-Schlüssel, API-Schlüssel oder öffentliches/privates Schlüsselpaar. Jeder Typ zeigt nur die Felder, die er braucht; nur Login-Einträge werden von Password Autofill und Quick Search angeboten.
- Release-Nummern beziehen sich auf öffentliche App-Versionen.
- Claim-Kennungen (`CRY-nn`, `THR-nn`, `DAT-nn`, `ASR-nn`) sind einmal definiert und zitierbar. CI prüft, dass keiner fehlt.
