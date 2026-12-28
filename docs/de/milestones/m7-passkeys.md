# M7 — Passkeys

| | |
|---|---|
| **Version** | 2.4.0 |
| **Status** | Shipped |
| **Hängt ab von** | M2 (Hardware-Präsenz), M3 (verschlüsselter relationaler Store), M4 (versiegelter Backup und Merge) |
| **Schaltet frei** | — |
| **Thema** | WebAuthn-Credentials speichern und als Plattform-Authenticator agieren |

---

## 1. Ziel

Passkeys im Tresor speichern und Zafonyx Local als Plattform-Authenticator bereitstellen, damit ein Browser oder eine native App einen Passkey ohne Browser-Erweiterung erstellen und nutzen kann.

Ausgeliefert in 2.4.0. Auf einer Plattform mit System-Provider leitet das Betriebssystem eine WebAuthn-Anfrage an Zafonyx Local weiter, das Credential wird erstellt oder eine Assertion wird aus dem verschlüsselten Tresor signiert, und das Ergebnis kehrt zur Relying Party zurück. Eine Plattform ohne Provider speichert und synchronisiert Passkeys trotzdem; sie erstellt nicht und meldet sich nicht für eine Website an.

---

## 2. Problem

Vor 2.4.0 speicherte der Tresor Passwörter, Authenticator-Codes und Eintragstypen, aber keine WebAuthn-Credentials. Da Dienste zu Passkeys übergehen, wird ein Passwort-Manager, der keinen halten kann, zu einer unvollständigen Aufzeichnung der Konten eines Nutzers.

Ein Passkey ist weder ein Passwort noch ein Authenticator-Seed:

| Eigenschaft | Passwort / Einmalcode | Passkey |
|----------|--------------------------|---------|
| Secret | Symmetrisches Secret oder Seed | Asymmetrischer privater Schlüssel |
| Verifikation | Server vergleicht oder leitet einen Code ab | Relying Party verifiziert eine Signatur über eine Challenge |
| Identität | Dienst plus Benutzername | Relying-Party-ID plus Credential und User-Handle |
| Zähler | Keiner | Optionaler Signaturzähler |
| User-Presence | App-Entsperrung | Plattform-Geste zum Assertionszeitpunkt |

Passkeys benötigen außerdem eine Betriebssystem-Integration. Eine reine Flutter-Implementierung kann allein kein Plattform-Authenticator sein.

---

## 3. Design

### 3.1 Grundlage (in früheren Meilensteinen erledigt)

- Plattformübergreifende Flutter-App mit lokalem verschlüsseltem Tresor.
- Hardware-gewrappter Tresorschlüssel, durch eine Nutzergeste freigegeben (M2).
- Verschlüsselter relationaler Store (M3).
- Versiegelter Backup-Container und authentifizierter lokaler Transfer (M4).

### 3.2 Credential-Speicherung

Ein Passkey ist sein eigener Datensatztyp in seinem eigenen Store innerhalb des verschlüsselten relationalen Stores. Ein optionaler nicht-geheimer Link hängt einen Passkey an einen Kontoeintrag, sodass ein gespeicherter Passkey beim passenden Tresoreintrag erscheint.

Ein Credential-Datensatz enthält eine öffentliche Credential-ID, die Relying-Party-ID, ein User-Handle, den öffentlichen Schlüssel, den privaten Schlüssel, einen optionalen Signaturzähler, die vom Credential unterstützten Transports, ein Anzeige-Label sowie Zeitstempel für Erstellung und Aktualisierung.

Nur der **private Schlüssel ist Chiffretext**, wird beim Signieren entschlüsselt und unmittelbar danach gelöscht. Öffentlicher Schlüssel und Credential-ID sind keine Secrets; Relying-Party-ID, User-Handle und Zähler sind vertrauliche Metadaten.

Wesentliche Regeln:

- Der private Schlüssel wird nie im Klartext gespeichert und unmittelbar nach dem Signieren gelöscht.
- Öffentlicher Schlüssel und Credential-ID sind keine Secrets.
- Relying-Party-ID und User-Handle sind erforderlich, um eine Assertion dem richtigen Dienst und Konto zuzuordnen.
- Der Signaturzähler bleibt durch Backup und Merge erhalten.

### 3.3 Plattform-Authenticator

| Plattform | Provider |
|----------|----------|
| Windows | Windows-Passkey-Provider unter Windows 11 22H2 oder neuer: Den Windows-Passkey-Provider in der App unter Einstellungen → Datenschutz aktivieren, dann Zafonyx Local in den Windows-Einstellungen → Konten → Passkeys → Erweiterte Optionen einschalten und mit Windows Hello bestätigen. Chrome und Edge können Passkeys erstellen und nutzen; jedes Erstellen oder Anmelden fragt nach Entsperren mit Windows Hello oder der PIN. Windows 10 speichert und synchronisiert Passkeys, ohne als Provider zu agieren |
| macOS | System-Credential-Provider unter macOS 14 oder neuer, aktiviert in den Systemeinstellungen → Allgemein → AutoFill & Passwörter. Safari kann neue Passkeys erstellen; Chrome kann bereits gespeicherte Passkeys nutzen. Touch ID oder der Gerätecode entsperrt eine Anfrage |
| iOS / iPadOS | System-Credential-Provider unter iOS/iPadOS 17 oder neuer, aktiviert in Einstellungen → Allgemein → AutoFill & Passwörter. Browser nutzen das System-Sheet, sodass Zafonyx Local dort gewählt werden kann. Face ID, Touch ID oder der Gerätecode entsperrt eine Anfrage |
| Android | Credential-Provider unter Android 14 oder neuer; Zafonyx Local kann als Credential-Provider für Apps und Chrome gewählt werden. Ältere Android-Versionen speichern und synchronisieren Passkeys, ohne als Provider zu agieren |

Für Linux (geplant) oder visionOS wird keine Plattform-Authenticator-Integration beansprucht. Auf Linux werden Passkeys nur gespeichert und synchronisiert.

**Standardarbeit:** WebAuthn Level 2 oder höher, COSE-Schlüsselkodierung, CBOR sowie ES256 auf P-256-Schlüsseln, unter Verwendung gepflegter Bibliotheken statt handgeschriebener Primitive. Die Registrierung nutzt `none`-Attestation; Packed-Attestation ist nicht implementiert.

**Ablauf:**

```
Browser / App → OS-WebAuthn-UI → Zafonyx-Local-Credential-Provider
  create: Relying-Party-ID validieren → Schlüsselpaar erzeugen
          → verschlüsselten privaten Schlüssel speichern → Attestierung zurückgeben
  get:    Credential und Relying-Party-ID abgleichen
          → User-Presence verlangen → Challenge signieren → Assertion zurückgeben
```

Die OS-Geste ist die User-Presence-Prüfung. Ein Plattform-Authenticator darf nicht stillschweigend signieren.

### 3.4 Lokale Authentifizierung (größtenteils erledigt)

| Methode | Status |
|--------|--------|
| App-PIN | Erledigt |
| Geräte-Biometrie | Erledigt |
| Hardware-Sicherheitsschlüssel als Entsperrmethode | Optional, nicht erforderlich |

### 3.5 Transfer

Passkeys reisen im selben versiegelten Backup-Container wie Konten und Authenticator-Einträge — lokaler Sync, Einweg-Freigabe und Datei-Export transportieren sie alle — unter dem Zielschlüssel neu verschlüsselt. Ein wiederhergestellter Passkey wird auf dem Empfängergerät seinem Kontoeintrag zugeordnet.

Ein Gerät ab 2.4.0 erhält Passkeys; ein älterer Build synchronisiert weiterhin Passwörter und Authenticator-Einträge.

### 3.6 Import und geführte Neu-Registrierung

- **System-Import:** Auf Apple-Geräten erlaubt iOS 26 oder macOS 26 den Export aus der Passwörter-App nach Zafonyx Local, wobei Passwörter, Bestätigungscodes und Passkeys gemeinsam übergehen. Unter Android 14 oder neuer Import aus dem Google Passwortmanager.
- **Datei-Import:** Apple Passwörter (nur Apple-Geräte), 1Password, Bitwarden, Chrome / Edge und LastPass. Passwörter und Bestätigungscodes landen in einer Kategorie, die nach dem Anbieter benannt ist. Eine Exportdatei ist nicht verschlüsselt und sollte nach dem Import gelöscht werden.
- Die geführte Neu-Registrierung stellt Websites in eine Warteschlange, damit ein neuer Passkey mit ausgewähltem Zafonyx Local erstellt werden kann. Sie enthält kein privates Schlüsselmaterial; der Nutzer erstellt den neuen Passkey auf jeder Website und entfernt die alte Kopie erst, nachdem die neue gespeichert ist.

### 3.7 Lokaler Daemon und Browser-Erweiterung (nicht gebaut)

Ein lokaler WebAuthn-Daemon und eine begleitende Browser-Erweiterung wurden als Architektur verworfen. Der Credential-Provider des Betriebssystems ist der einzige Passkey-Pfad; weder ein Loopback-WebAuthn-Dienst noch eine Browser-Erweiterung werden ausgeliefert oder sind geplant.

---

## 4. Entscheidungen und verworfene Alternativen

| Entscheidung | Warum |
|----------|-----|
| System-Plattform-Authenticator, nicht Extension-first | Native Erfahrung, keine Installation pro Browser, OS-vermittelte User-Presence |
| Privater Schlüssel unter dem Tresorschlüssel verschlüsselt | Gleiches Ruhezustands-Modell wie Passwörter und Authenticator-Seeds |
| Signieren nur nach einer OS-Geste | Ein Plattform-Authenticator darf ohne User-Presence nicht assertieren |
| Separater Passkey-Store mit optionalem Link zu einem Kontoeintrag | Entspricht der Invariante „ein Datensatztyp pro Store“ und hält den Passkey gleichzeitig auf seinem Tresoreintrag sichtbar |
| Passkeys reisen durch den bestehenden versiegelten Container | Kein neuer Transport; Neu-Verschlüsselung über die ID |
| Nur Plattform-Provider, keine lokale Brücke | Kein Loopback-Dienst und keine Wartung pro Browser; der OS-Provider ist die Sicherheitsgrenze |
| `none`-Attestation | Kein Attestation-Schlüssel und kein Zertifikat werden ausgestellt; eine Relying Party, die Attestation verlangt, liegt außerhalb des Umfangs |

Verworfen: ein reines Erweiterungs-Produkt, ein privater Schlüssel im Klartext, Signieren ohne User-Presence, ein separater Cloud-Passkey-Sync-Dienst und ein lokaler WebAuthn-Daemon.

---

## 5. Komponenten

| Verantwortung | Rolle |
|----------------|------|
| Passkey-Datensätze | Felder, Abgleichschlüssel, Merge, Backup-Liste |
| Integration des verschlüsselten Stores | Neue Datensatzmenge, Schema-Upgrade, Neu-Verschlüsselung bei Wiederherstellung, Merge über ID |
| WebAuthn-Engine | Challenge-Verarbeitung, COSE- und CBOR-Kodierung, ES256-Schlüsselerzeugung, Assertionssignierung |
| Plattform-Provider | OS-Credential-Provider-Integration für Windows, macOS, iOS/iPadOS und Android |
| Import und Migration | System- und Anbieterdatei-Import, Warteschlange für geführte Neu-Registrierung |
| Backup und Transfer | Passkey-Liste in Sync, Freigabe und Export; Neu-Verschlüsselung bei Wiederherstellung |
| UI | Passkey-Anzeige beim passenden Tresoreintrag, Import- und Neu-Registrierungs-Bildschirme |

---

## 6. Security properties

- [x] Ein Passkey kann aus einem Browser oder einer nativen App über die OS-Aufforderung erstellt werden, mit der App als Provider, auf Windows 11 22H2+, macOS 14+, iOS/iPadOS 17+ und Android 14+.
- [x] Der private Schlüssel ist im Ruhezustand Chiffretext und nur beim Signieren Klartext.
- [x] Eine Assertion erfordert eine User-Presence-Geste; es gibt keinen stillen Signierpfad.
- [x] Relying-Party- und User-Handle-Abgleich verhindern, dass ein Credential für einen anderen Dienst genutzt wird.
- [x] Der Signaturzähler aktualisiert sich nach einer Assertion und übersteht Backup und Merge.
- [x] Ein Passkey macht einen Round-Trip durch den versiegelten Backup-Container und lokalen Transfer mit Neu-Verschlüsselung.
- [x] Eine Plattform ohne Provider speichert und synchronisiert Passkeys, ohne Erstellen oder Anmelden anzubieten.
- [x] Für den primären Pfad ist keine Browser-Erweiterung erforderlich.

---

## 7. Risiken und verbleibende Lücken

| Risiko | Status |
|------|--------|
| OS-Authenticator-APIs unterscheiden sich pro Plattform und erfordern eine Provider-Registrierung | Pro Plattform ausgeliefert; die App-seitige Schnittstelle bleibt schmal |
| Keine Plattform-Authenticator-Integration unter Linux (geplant) oder visionOS | Bekannte Lücke; Plattform-Authenticator-Integration wird für keines von beiden beansprucht, und Linux speichert und synchronisiert Passkeys nur |
| Attestation ist `none` | Akzeptiert; eine Relying Party, die Attestation verlangt, wird nicht unterstützt |
| Passkeys sind wertvoll und schwer zu sichern | Von Tag eins an in versiegeltes Backup und Transfer aufgenommen |
| Signieren erfordert einen entsperrten Tresor | Präsenz-Gate vor dem Signieren; der Tresorschlüssel wird nie in einem langlebigen Klartext-Puffer gehalten |
| Ältere Builds erhalten bei einem Transfer keine Passkeys | Ein Gerät ab 2.4.0 erhält Passkeys; ein älterer Build synchronisiert weiterhin Passwörter und Authenticator-Einträge |
| Browser-Abdeckung unterscheidet sich pro Plattform | Pro Plattform in §3.3 dokumentiert; Chrome unter macOS nutzt gespeicherte Passkeys, Safari erstellt sie |

---

## 8. Provenance

Abgeleitet vom ausgelieferten Verhalten der 2.4.0-Veröffentlichung und der öffentlichen Release-Historie. Plattform-API-Oberflächen, Bundle-IDs und Quellorte werden unter dem [Offenlegungsmodell](../documentation-set.md) zurückgehalten.
