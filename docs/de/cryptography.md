# Kryptographie

Kryptographisches Design von Zafonyx Local: welche Primitive was schützen, wo Schlüssel ruhen, was ihre Freigabe erfordert und welche Teile unbewiesen sind.

| | |
|---|---|
| **Document status** | Public |
| **Gilt für** | 2.0 bis 2.4.1 (ausgeliefert); Wallet-Datensätze nutzen dieselben Primitive |
| **Claim-Kennungen** | `CRY-nn`, zitiert aus [Enterprise-FAQ](enterprise-faq.md) und [Zusicherung](assurance.md) |
| **Geprüft gegen** | FIPS 197, FIPS 203, FIPS 180-4, RFC 9106, RFC 6238, RFC 8446, WebAuthn Level 2 |

Behauptungen hier gelten für **ruhende Daten und Transit zwischen Geräten**. Keine Laufzeit-Sandboxing-Behauptungen. Hat eine Behauptung eine Grenze, steht sie im selben Abschnitt.

---

## 1. Schlüsselhierarchie

Ein 32-Byte-Tresorschlüssel schützt den Tresor. Alles andere wrappt ihn oder leitet für genau einen Zweck ab.

```
Nutzerpräsenz (Biometrie / Gerätegeste)   oder   Anwendungs-PIN
        │
        ▼
Wrap-Schlüssel in Plattform-Sicherheitsgrenze (nicht exportierbar)
        │
        ▼
gewrappter Tresorschlüssel  ──►  Tresorschlüssel (32 Byte, nur Speicher, nach Präsenz)
                              ├── authentifizierte Verschlüsselung pro Geheimnis
                              │     Passwörter · Authenticator-Geheimnisse
                              │     Passkey-Private-Keys · SSH-Private-Keys
                              │     API-Key-Geheimnisse · Private Keys von Schlüsselpaaren
                              │     Kartengeheimnisse · Krypto-Recovery-Material
                              └── zweckabgeleitete Schlüssel
                                      ├── Datenbankschlüssel
                                      └── Schlüssel für lokale Autofill-Kopie (Apple)
```

| Schlüssel | Größe | Ruheort | Lebensdauer | Schützt |
|-----|------|---------------|----------|----------|
| Tresorschlüssel | 32 Byte | Nie im Ruhezustand unverpackt | Prozessdauer nach Präsenz | Jedes Geheimnis |
| Wrap-Schlüssel | Plattformdefiniert | Chip oder OS-Keystore, nicht exportierbar | Gerätedauer | Tresorschlüssel |
| Wrap-Datensatz | Gewrappter Tresorschlüssel | Disk | Gerätedauer | Allein wertlos; nutzlos ohne Wrap-Schlüssel |
| Datenbankschlüssel | Vom Tresor abgeleitet | Nie im Ruhezustand | Pro Store-Öffnung | Relationaler Store |
| Backup-Content-Schlüssel | Zufällig pro Backup | Nie im Ruhezustand | Ein Container, dann gelöscht | Backup-Dokument |
| Passphrasen-Wrap-Schlüssel | KDF-abgeleitet | Nie geschrieben | Eine Container-Öffnung | Content-Schlüssel |
| Session-Richtungsschlüssel | Transfer-abgeleitet | Nie im Ruhezustand | Eine Transfer-Session | Eine Richtung |
| Nonce pro Geheimnis | Zufällig pro Verschlüsselung | Neben Chiffretext | Pro Chiffretext | Nonce-Eindeutigkeit |

**`CRY-01`** Der Tresorschlüssel verlässt nie das Gerät und wird nie unverpackt gespeichert. Nur ein Wrap-Datensatz liegt auf Disk.

**`CRY-02`** Tresor-Chiffretext-Format ist versionenstabil. Verwahrungsänderung schreibt Wrap, nicht Inhalt; PIN- oder Stufenwechsel verschlüsselt Einträge nicht neu.

**`CRY-03`** Datenbankschlüssel ist nicht der Tresorschlüssel. Nur für diesen Zweck abgeleitet; Kompromittierung einer Ableitung gibt den Tresorschlüssel nicht preis. Siehe [M3 §3.1](milestones/m3-encrypted-data-store.md#31-datenbank-und-schlüssel).

---

## 2. Primitive

| Verwendung | Primitiv | Parameterklasse | Standard | Claim |
|---------|-----------|-----------------|----------|-------|
| Geheimnis-Verschlüsselung im Ruhezustand | AES-256-GCM | 256-Bit-Schlüssel, 96-Bit-Nonce, 128-Bit-Tag | FIPS 197, SP 800-38D | `CRY-04` |
| Backup-Passphrasen-Streckung | Argon2id | Memory-hard; Parameter im Container, vor Nutzung begrenzt | RFC 9106 | `CRY-05` |
| Transfer-Schlüsselvereinbarung | ML-KEM-768 | Post-Quanten-KEM, ephemer pro Session | FIPS 203 | `CRY-06` |
| Session-Transport-Versiegelung | Authentifizierte Verschlüsselung, Richtungsschlüssel | Ein Schlüssel pro Richtung und Session | — | `CRY-07` |
| Einmal-Codes | TOTP | SHA-1, SHA-256, SHA-512; Standardperioden und -ziffern | RFC 6238 | `CRY-08` |
| Integritäts-Hashing | SHA-2-Familie | 256 Bit und mehr | FIPS 180-4 | `CRY-09` |
| Passkey-Signaturen | ES256 auf P-256-COSE-Schlüsseln | WebAuthn-Credential-Schlüssel | WebAuthn L2, RFC 9052 | `CRY-10` |
| Verschlüsselter relationaler Store | SQLCipher auf SQLite, Datenbankschlüssel | Weigert unverschlüsselten Store | — | `CRY-11` |
| Zufall | OS CSPRNG | Jeder Schlüssel, jede Nonce, jedes Token, jede Session-PIN | — | `CRY-12` |

**`CRY-04`** Jeder Geheimnis-Datensatz — einschließlich Login-Passwörter, Authenticator-Geheimnisse, Passkey-Private-Keys, SSH-Private-Keys, API-Key-Geheimnisse und die privaten Schlüssel von Schlüsselpaaren — ist einzeln authentifiziert unter dem Tresorschlüssel mit einer frischen Zufalls-Nonce verschlüsselt. Nie Nonce-Wiederverwendung unter demselben Schlüssel.

**`CRY-05`** Backup-Passphrase memory-hard KDF; Parameter aus Container gelesen und *vor* dem KDF begrenzt, damit eine gefälschte Datei den Speicher nicht erschöpft.

**`CRY-06`** Transfer-Sessions mit ephemerem Post-Quanten-KEM: aufgezeichnete Session später nicht von einem Quantenangreifer zu öffnen; keine Langzeitschlüssel durch eine Session exponiert.

**`CRY-07`** Jede Session-Richtung eigener Schlüssel. Beide Seiten lehnen Replay oder Außerhalb-der-Session ab.

**`CRY-08`** TOTP RFC 6238. Parameter pro Datensatz beim Import erhalten.

**`CRY-09`** SHA-2-Integrität mindestens 256 Bit. Weder MD5 noch SHA-1 für Integritätsentscheidungen.

**`CRY-10`** Passkey-Signaturen nutzen ES256 auf P-256-COSE-Schlüsseln mit gepflegten Bibliotheken, keine Eigenbau-Primitive. Registrierung nutzt None-Attestation. Eine Relying Party, die Attestation verlangt, wird nicht unterstützt. Ausgeliefert in 2.4.0.

**`CRY-11`** Store unter abgeleitetem Datenbankschlüssel verschlüsselt. Build ohne bestätigte Verschlüsselungsschicht weigert Öffnen statt Klartext zu schreiben.

**`CRY-12`** Gesamtes Schlüsselmaterial, Nonces, Tokens und Session-PINs aus OS CSPRNG. Kein App-PRNG für Security-kritisches.

Standardkonstanten aus veröffentlichten Normen oben exakt. Produkt-Tuning — Versuche, Pausen, KDF-Kosten, Timeouts — als Bereich oder qualitativ; Policy in [documentation-set.md](documentation-set.md#offenlegungsmodell).

---

## 3. Schlüssel-Verwahrungsstufen

Das Produkt zielt auf eine **Fähigkeitsstufe** und nutzt die höchste, die das Gerät erfüllen kann. Laufzeit-Erkennung, nie Nutzer-Flag. Gerät mit Chip, aber ohne Schlüssel-Operation = ohne Chip behandelt.

| Stufe | Verwahrung | Schlüsselfreigabe | Kopierter App-Daten-Ordner |
|------|---------|-------------|------------------------|
| A | Security-Chip | Biometrie oder OS-Credential | Unwrap unmöglich |
| B | Chip | Geräte-Credential-Abfrage | Unwrap unmöglich |
| C | Chip | Anwendungs-PIN, im Chip verifiziert | Unmöglich; Hardware-Limit |
| D | OS-Keystore, ohne Chip | OS-Geste | Nicht still; schwächer, wenn das ganze Profil kopiert wird |
| E | Memory-hard-PIN-Wrap | Anwendungs-PIN | Offline-Angriff; nur Untergrenze |

**Plattformabdeckung**

| Plattform | Beste Stufe |
|----------|-----------|
| Windows | TPM 2.0 mit Windows Hello wenn vorhanden (A/B/C), sonst Keystore (D), PIN-Wrap-Untergrenze (E) |
| macOS, iOS | Secure Enclave, Freigabe nach Geräte-Credential-Abfrage (A/B) |
| Android | Android Keystore / StrongBox wenn vorhanden (A/B/C), PIN-Wrap auf Emulatoren/ohne HW (E) |
| Linux (Planned) | OS-Keystore (D), PIN-Wrap (E); Chip-Stufe Planned |

**`CRY-13`** Auf einer Plattform mit A, B oder C kann kein Nutzer-Prozess den Disk-Schlüssel ohne Nutzer-Genehmigung erhalten.

**`CRY-14`** „Hardware-versiegelt“ = nur Windows, macOS, iOS und Android. Auf ausgeliefertem Linux Schlüssel durch OS Secure Storage; App-Daten-Kopie für denselben Nutzer nicht nutzlos. Grenze überall wiederholt.

Stufen- und PIN-Detail: [M2](milestones/m2-hardware-root-of-trust.md).

---

## 4. Geheimnisbehandlung im Speicher

**`CRY-15`** Entschlüsseltes Geheimnis in löschbarem Byte-Puffer, ein Owner, gelöscht außerhalb Anzeige. Nie unveränderlicher String im Tresorfluss.

**`CRY-16`** Entschlüsseltes Geheimmaterial nie in Log, Crash, Diagnostik oder Netzwerk-Body. Nur Lebenszyklus-Metadaten und Fehler.

**`CRY-18`** Der SSH-Agent gibt einen SSH-Private-Key nur für die Signieroperation frei, nach Freigabe pro Anfrage. Der Schlüssel wird nur zum Signieren verwendet und unmittelbar danach aus dem Arbeitsspeicher gelöscht; er verlässt den Tresor nie als Klartext. Optionale Host-Ziele am SSH-Eintrag begrenzen, welche Hosts diesen Schlüssel erhalten dürfen.

**`CRY-19`** Wo die Apple-Autofill-Erweiterung eine lokale Kopie von Login-Datensätzen hält, ist diese Kopie unter einem zweckabgeleiteten Schlüssel versiegelt, enthält nur die Felder, die zum Anbieten und Ausfüllen eines Logins nötig sind, und wird gelöscht, wenn der Tresor gesperrt oder Autofill ausgeschaltet wird.

Restlücken — IME, Paste, Clipboard, keine Off-Heap-Isolation — in [offene Fragen](open-questions.md#2-bekannte-grenzen).

---

## 5. Umschlagverschlüsselung für Backup und Transfer

Backup = versionierter Header + ein authentifizierter Chiffretext über das ganze Dokument.

```
Passphrase ──memory-hard KDF──► Wrap-Schlüssel ──► Content-Schlüssel entpacken ──► Dokument entschlüsseln
```

- Zufälliger Content-Schlüssel, Einmalnutzung, danach gelöscht.
- Jedes Geheimnis behält Chiffretext, neu versiegelt unter Content-Schlüssel: nichts im Klartext im Exportdokument.
- Header: Version, KDF-Parameter, gewrappter Content-Schlüssel; authentifizierte Felder.
- LAN-Transfer: Passphrasen-Material = Token + Session-PIN; High-Entropy-Token nie übertragen; PIN trägt nicht zu Session-Schlüsseln bei.

**`CRY-17`** Gestohlenes Backup gibt weder Passwörter noch Kategorien noch Titel noch Tresorschlüssel.

Vollständiges Design: [M4](milestones/m4-zero-trust-transfer.md).

---

## 6. Normenzuordnung

Vergleich von Vokabular mit anerkannten Quellen.

| Domäne | Standard | Bezug zum Design |
|--------|----------|----------------|
| Symmetrische Verschlüsselung | FIPS 197, NIST SP 800-57 Part 1 | AES-256-GCM-Standardkonstruktion |
| Schlüsselverwaltungs-Vokabular | NIST SP 800-57 Part 1 | „Wrap“, „abgeleiteter Schlüssel“, „Lebensdauer“ im Standard-Sinn |
| Post-Quanten-KEM | FIPS 203 (ML-KEM) | ML-KEM-768 |
| Passwort-Hash / KDF | RFC 9106 (Argon2) | Argon2id memory-hard |
| Einmal-Passwörter | RFC 6238 (TOTP) | Parameter beim Import erhalten |
| Transport-Authentifizierung | RFC 8446-Vokabular | Nicht TLS; ähnliches authentifiziertes Datensatzmodell |
| WebAuthn-Credentials | WebAuthn L2, RFC 9052 (COSE), RFC 8949 (CBOR) | Shipped, M7 |
| Schwachstellen | ISO/IEC 29147, ISO/IEC 30111 | Verweist auf [SECURITY.md](SECURITY.md) |

Eine Norm zu nennen beschreibt die Konstruktion; **nicht** Validierung, Zertifizierung oder Zulassung. Siehe [Zusicherung](assurance.md).

---

## 7. Was nicht beansprucht wird

- **Keine FIPS 140-3-Validierung.** Validierte Module weder genutzt noch beansprucht.
- **Keine formale Verifikation.** Design geprüft, nicht bewiesen.
- **Noch kein unabhängiges Krypto-Audit.** Siehe [Zusicherung](assurance.md).
- **Kein Schutz bei kompromittiertem OS** oder Injektion während einer Krypto-Operation. Stufe E: keine Offline-Härtung der PIN.
- **Keine Forward Secrecy für Tresorinhalt.** Lang lebender Tresorschlüssel; Ephemer nur Transfer-Sessions.
- **Keine verleugnungsfähige Verschlüsselung oder versteckte Volumes.** Ein Tresor, wie angekündigt.
- **Kein Verifikationscode-Autofill.** Password Autofill füllt nur Login-Benutzernamen und Passwörter; Einmalcodes bleiben im integrierten Authenticator.
- **Kein SSH-Agent unter iOS oder Android.** Diese Plattformen speichern SSH-Schlüsseleinträge, führen den Agenten aber nicht aus; der SSH-Agent wird nur unter macOS und Windows ausgeliefert.

---

## Provenance

Abgeleitet vom ausgelieferten kryptographischen Verhalten 2.0–2.4.1 in
[M0](milestones/m0-foundation.md#33-kryptographie-und-schlüsselspeicherung),
[M1](milestones/m1-secret-safe-vault.md#32-byte-basierte-geheimnisbehandlung),
[M2](milestones/m2-hardware-root-of-trust.md),
[M3](milestones/m3-encrypted-data-store.md) und [M4](milestones/m4-zero-trust-transfer.md), mit
[M7](milestones/m7-passkeys.md) für die Passkey-Signatur-Suite und die ausgelieferten 2.3.4- und
2.3.8-Funktionen (Password Autofill, Tresoreintragstypen und SSH-Agent-Signieren). Plattform-APIs, Keystore-Namen, Wire-Formate und Kostenparameter unter [Offenlegungsmodell](documentation-set.md#offenlegungsmodell) zurückgehalten.
