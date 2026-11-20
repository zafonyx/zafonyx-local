# M7 — Passkeys

| | |
|---|---|
| **Version** | 2.6.0 |
| **Status** | Planned — nur Roadmap, keine Implementierung |
| **Hängt ab von** | M2 (Hardware-Präsenz), M4 (versiegelter Backup und Merge), M5 (Store-Muster pro Datensatz) |
| **Schaltet frei** | — |
| **Thema** | WebAuthn-Credentials speichern und als Plattform-Authenticator agieren |

---

## 1. Ziel

Passkeys im Tresor speichern und Zafonyx Local als Plattform-Authenticator bereitstellen, damit ein Browser oder eine native App einen Passkey ohne Browser-Erweiterung erstellen und nutzen kann.

Erfolg bedeutet: Ein Nutzer registriert einen Passkey auf einer Website, das Betriebssystem leitet die Anfrage an Zafonyx Local weiter, das Credential wird erstellt oder eine Assertion wird aus dem verschlüsselten Tresor signiert, und das Ergebnis kehrt zur Relying Party zurück.

---

## 2. Problem

Der Tresor speichert Passwörter und Authenticator-Codes, aber keine WebAuthn-Credentials. Da Dienste zu Passkeys übergehen, wird ein Passwort-Manager, der keinen halten kann, zu einer unvollständigen Aufzeichnung der Konten eines Nutzers.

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

Konzeptioneller Datensatz:

Ein Credential-Datensatz enthält eine öffentliche Credential-ID, die Relying-Party-ID, ein User-Handle, den öffentlichen Schlüssel, den privaten Schlüssel, einen optionalen Signaturzähler, die vom Credential unterstützten Transports, ein Anzeige-Label sowie Zeitstempel für Erstellung und Aktualisierung.

Nur der **private Schlüssel ist Chiffretext**, wird beim Signieren entschlüsselt und unmittelbar danach gelöscht. Öffentlicher Schlüssel und Credential-ID sind keine Secrets; Relying-Party-ID, User-Handle und Zähler sind vertrauliche Metadaten.

Wesentliche Regeln:

- Der private Schlüssel wird nie im Klartext gespeichert und unmittelbar nach dem Signieren gelöscht.
- Öffentlicher Schlüssel und Credential-ID sind keine Secrets.
- Relying-Party-ID und User-Handle sind erforderlich, um eine Assertion dem richtigen Dienst und Konto zuzuordnen.
- Der Signaturzähler bleibt durch Backup und Merge erhalten.

**Die Speicherplatzierung ist eine offene Entscheidung.** Ein früher Vorschlag hängte einen Passkey an einen Kontoeintrag. Das kollidiert mit der Invariante „ein Datensatztyp pro Store“, der Authenticator-Einträge, Karten und Krypto-Datensätze folgen. Die empfohlene Form ist ein separater Passkey-Store und eine Passkey-Liste in der Backup-Nutzlast, mit einem optionalen, nicht geheimen Link zu einem Kontoeintrag. Beide Optionen müssen vor der Implementierung entschieden werden; siehe [open-questions.md](../open-questions.md).

### 3.3 Plattform-Authenticator

| Plattform | Ansatz |
|----------|----------|
| Windows | Beim OS-Passkey-Provider registrieren, damit System- und Browser-Aufforderungen zur App routen können |
| macOS | Die System-Credential-Provider-Integration bereitstellen |
| Linux (geplant) | Heute kein einheitlicher OS-Passkey-Provider; nicht im 2.6.0-Umfang |
| iOS / Android | Umfangsentscheidung ausstehend — siehe [open-questions.md](../open-questions.md) |

**Standardarbeit:** WebAuthn Level 2 oder höher, COSE-Schlüsselkodierung, CBOR sowie ES256/EdDSA-Signatursuiten, unter Verwendung gepflegter Bibliotheken statt handgeschriebener Primitive.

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

Passkeys müssen im selben versiegelten Backup-Container wie Konten und Authenticator-Einträge reisen, unter dem Zielschlüssel neu verschlüsselt. Das Merge-Muster ist das von M4 etablierte: gleiche ID, neuere Aktualisierungszeit gewinnt.

### 3.6 Lokaler Daemon und Browser-Erweiterung (optional, zuletzt)

Nur wenn sich der System-Authenticator für einen unterstützten Browser oder ein Betriebssystem als unzureichend erweist, würde eine lokale Brücke in Betracht gezogen, gepaart mit einer begleitenden Browser-Erweiterung. Sie würde eine lokale Netzwerk-Angriffsfläche und Wartung pro Browser hinzufügen, daher wird sie zurückgestellt, bis der Plattform-Authenticator ausgeliefert ist und die Lücke real ist. Es ist keine Brücke entworfen oder geplant.

---

## 4. Entscheidungen und verworfene Alternativen

| Entscheidung | Warum |
|----------|-----|
| System-Plattform-Authenticator, nicht Extension-first | Native Erfahrung, keine Installation pro Browser, OS-vermittelte User-Presence |
| Privater Schlüssel unter dem Tresorschlüssel verschlüsselt | Gleiches Ruhezustands-Modell wie Passwörter und Authenticator-Seeds |
| Signieren nur nach einer OS-Geste | Ein Plattform-Authenticator darf ohne User-Presence nicht assertieren |
| Browser-Erweiterung zurückgestellt | Der Daemon ist ein Fallback, nicht die Architektur |
| Passkeys reisen durch den bestehenden versiegelten Container | Kein neuer Transport; Neu-Verschlüsselung über die ID |

Verworfen: ein reines Erweiterungs-Produkt, ein privater Schlüssel im Klartext, Signieren ohne User-Presence und ein separater Cloud-Passkey-Sync-Dienst.

**Offen:** ob Passkeys in einem separaten Store liegen oder in einen Kontoeintrag eingebettet sind, und welche Plattformen im 2.6.0-Umfang sind.

---

## 5. Komponenten

| Verantwortung | Rolle |
|---------------|------|
| Passkey-Datensätze | Felder, Abgleichschlüssel, Merge, Backup-Liste |
| Integration des verschlüsselten Stores | Neue Datensatzmenge und ein Schema-Upgrade |
| WebAuthn-Engine | Challenge-Verarbeitung, Kodierung, Assertionsaufbau |
| Plattform-Provider | OS-Registrierung und die Brücke in die App, je Plattform |
| Backup und Transfer | Optionale Passkey-Liste, Neu-Verschlüsselung bei Wiederherstellung |
| UI | Passkey-Liste, Detail, Konto-Link-Möglichkeit |

---

## 6. Security properties

- [ ] Ein Passkey kann aus einem Browser oder einer nativen App über die OS-Aufforderung erstellt werden, mit der App als Provider.
- [ ] Der private Schlüssel ist im Ruhezustand Chiffretext und nur beim Signieren Klartext.
- [ ] Eine Assertion erfordert eine User-Presence-Geste; es gibt keinen stillen Signierpfad.
- [ ] Relying-Party- und User-Handle-Abgleich verhindern, dass ein Credential für einen anderen Dienst genutzt wird.
- [ ] Der Signaturzähler aktualisiert sich nach einer Assertion und übersteht Backup und Merge.
- [ ] Ein Passkey macht einen Round-Trip durch den versiegelten Backup-Container und lokalen Transfer mit Neu-Verschlüsselung.
- [ ] Jede unterstützte Plattform dokumentiert ihren Provider-Pfad; eine nicht unterstützte Plattform zeigt einen klaren Zustand statt opak zu scheitern.
- [ ] Für den primären Pfad ist keine Browser-Erweiterung erforderlich.

---

## 7. Risiken und offene Punkte

| Risiko | Minderung |
|------|------------|
| OS-Authenticator-APIs unterscheiden sich und können privilegierte Registrierung oder Signierung erfordern | Windows- und macOS-Pfade früh prototypisieren; die App-seitige Schnittstelle schmal halten |
| Linux hat keine einheitliche Plattform-Authenticator-API | 2.6.0 auf Windows und macOS beschränken; Linux erneut prüfen, wenn die Plattform ausgeliefert ist |
| Attestierung und Relying-Party-Validierung sind leicht falsch zu machen | Plattform-APIs bevorzugen; mit echten Diensten testen |
| Passkeys sind wertvoll und schwer zu sichern | Sie von Tag eins an in versiegeltes Backup und Transfer aufnehmen |
| Separater Store vs. eingebetteter Datensatz | Vor der Schema-Arbeit entscheiden; der Rest der Architektur begünstigt einen separaten Store |
| Signieren erfordert einen entsperrten Tresor | Entsperr- und Presence-Ablauf definieren; den Tresorschlüssel nie in einem langlebigen Klartext-Puffer halten |
| Browser-Abdeckungslücken | Daemon und Erweiterung sind der Fallback, nicht der Plan |

---

## Provenance

Fasst den 2.6.0-Umfang wie geplant zusammen; kein Teil davon ist implementiert. Plattform-API-Oberflächen, Bundle-IDs und Quellorte werden unter dem [Offenlegungsmodell](../documentation-set.md) zurückgehalten.
