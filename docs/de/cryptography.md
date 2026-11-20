# Cryptography

Kryptographisches Design von Zafonyx Local: welche Primitive was schützen, wo Schlüssel ruhen, was ihre Freigabe erfordert und welche Teile unbewiesen sind.

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 2.0 through 2.3.0 (shipped); Passkey-Primitive Planned für 2.6.0 |
| **Claim identifiers** | `CRY-nn`, zitiert aus [enterprise FAQ](enterprise-faq.md) und [assurance](assurance.md) |
| **Reviewed against** | FIPS 197, FIPS 203, FIPS 180-4, RFC 9106, RFC 6238, RFC 8446, WebAuthn Level 2 |

Behauptungen hier gelten für **ruhende Daten und Transit zwischen Geräten**. Keine Runtime-Sandboxing-Claims. Hat eine Behauptung eine Grenze, steht sie in derselben Section.

---

## 1. Schlüsselhierarchie

Ein 32-Byte-Tresorschlüssel schützt den Tresor. Alles andere wrappt ihn oder leitet für genau einen Zweck ab.

```
user presence (biometrie / gerätegeste)   oder   application PIN
        │
        ▼
wrap key in plattform security boundary (nicht exportierbar)
        │
        ▼
gewrappter Tresorschlüssel  ──►  Tresorschlüssel (32 Byte, nur Speicher, nach Presence)
                              ├── authentifizierte Verschlüsselung pro Geheimnis
                              │     Passwörter · Authenticator-Geheimnisse · Kartengeheimnisse
                              │     Krypto-Recovery-Material · Passkey-Private Keys
                              └── zweckabgeleitete Schlüssel ──► Datenbankschlüssel
```

| Key | Size | Resting place | Lifetime | Protects |
|-----|------|---------------|----------|----------|
| Tresorschlüssel | 32 Byte | Nie unwrapped at rest | Prozessdauer nach Presence | Jedes Geheimnis |
| Wrapping key | Plattformdefiniert | Chip oder OS-Keystore, nicht exportierbar | Gerätedauer | Tresorschlüssel |
| Wrap record | Gewrappter Tresorschlüssel | Disk | Gerätedauer | Allein wertlos; nutzlos ohne Wrapping key |
| Database key | Vom Tresor abgeleitet | Nie at rest | Pro Store-Öffnung | Relationaler Store |
| Backup content key | Zufällig pro Backup | Nie at rest | Ein Container, dann gelöscht | Backup-Dokument |
| Passphrase wrap key | KDF-abgeleitet | Nie geschrieben | Eine Container-Öffnung | Content key |
| Session direction keys | Transfer-abgeleitet | Nie at rest | Eine Transfer-Session | Eine Richtung |
| Nonce pro Geheimnis | Zufällig pro Encrypt | Neben Ciphertext | Pro Ciphertext | Nonce-Eindeutigkeit |

**`CRY-01`** Der Tresorschlüssel verlässt nie das Gerät und wird nie unwrapped gespeichert. Nur ein Wrap record liegt auf Disk.

**`CRY-02`** Tresor-Ciphertext-Format ist versionenstabil. Verwahrungsänderung schreibt Wrap, nicht Inhalt; PIN- oder Stufenwechsel re-encryptet Einträge nicht.

**`CRY-03`** Database key ist nicht der Tresorschlüssel. Nur für diesen Zweck abgeleitet; Kompromittierung einer Ableitung gibt den Tresorschlüssel nicht preis. Siehe [M3 §3.1](milestones/m3-encrypted-data-store.md#31-database-and-keys).

---

## 2. Primitive

| Use | Primitive | Parameter class | Standard | Claim |
|---------|-----------|-----------------|----------|-------|
| Secret encryption at rest | AES-256-GCM | 256-bit key, 96-bit nonce, 128-bit tag | FIPS 197, SP 800-38D | `CRY-04` |
| Backup passphrase stretching | Argon2id | Memory-hard; Parameter im Container, vor Nutzung bounded | RFC 9106 | `CRY-05` |
| Transfer key agreement | ML-KEM-768 | Post-quantum KEM, ephemer pro Session | FIPS 203 | `CRY-06` |
| Session transport sealing | Authenticated encryption, direction keys | Ein Schlüssel pro Richtung und Session | — | `CRY-07` |
| One-time codes | TOTP | SHA-1, SHA-256, SHA-512; Standardperioden und -ziffern | RFC 6238 | `CRY-08` |
| Integrity hashing | SHA-2 family | 256 bits and up | FIPS 180-4 | `CRY-09` |
| Elliptic-curve signatures (Planned) | ES256 and EdDSA on COSE keys | WebAuthn credential keys | WebAuthn L2, RFC 9052 | `CRY-10` |
| Encrypted relational store | SQLCipher on SQLite, database key | Weigert unverschlüsselten Store | — | `CRY-11` |
| Randomness | OS CSPRNG | Jeder Schlüssel, Nonce, Token, Session PIN | — | `CRY-12` |

**`CRY-04`** Jedes Geheimnis authentifiziert unter Tresorschlüssel mit frischer Zufalls-Nonce. Nie Nonce-Wiederverwendung unter demselben Schlüssel.

**`CRY-05`** Backup-Passphrase memory-hard KDF; Parameter aus Container gelesen und *vor* KDF bounded, damit gefälschte Datei Speicher nicht erschöpft.

**`CRY-06`** Transfer-Sessions mit ephemerem post-quantum KEM: aufgezeichnete Session später nicht von Quantenangreifer öffenbar; keine Langzeitschlüssel durch eine Session exponiert.

**`CRY-07`** Jede Session-Richtung eigener Schlüssel. Beide Seiten lehnen Replay oder Out-of-session ab.

**`CRY-08`** TOTP RFC 6238. Parameter pro Datensatz beim Import erhalten.

**`CRY-09`** SHA-2-Integrität mindestens 256 Bit. Weder MD5 noch SHA-1 für Integritätsentscheidungen.

**`CRY-10`** Passkey-Signaturen ES256 und EdDSA auf COSE mit gepflegten Bibliotheken, keine Eigenbau-Primitive. Planned M7; nichts Shipped.

**`CRY-11`** Store unter abgeleitetem Database key verschlüsselt. Build ohne bestätigte Verschlüsselungsschicht weigert Öffnen statt Klartext zu schreiben.

**`CRY-12`** Gesamtes Schlüsselmaterial, Nonces, Tokens und Session PINs aus OS CSPRNG. Kein App-PRNG für Security-kritisches.

Standardkonstanten aus veröffentlichten Normen oben exakt. Produkt-Tuning — Versuche, Pausen, KDF-Kosten, Timeouts — als Bereich oder qualitativ; Policy in [documentation-set.md](documentation-set.md#offenlegungsmodell).

---

## 3. Schlüssel-Verwahrungsstufen

Das Produkt zielt auf eine **Fähigkeitsstufe** und nutzt die höchste, die das Gerät erfüllen kann. Runtime-Erkennung, nie User-Flag. Gerät mit Chip aber ohne Key-Op = ohne Chip behandelt.

| Tier | Custody | Key release | Copied app-data folder |
|------|---------|-------------|------------------------|
| A | Security chip | Biometrie oder OS-Credential | Unwrap unmöglich |
| B | Chip | Device credential prompt | Unwrap unmöglich |
| C | Chip | Application PIN, im Chip verifiziert | Unmöglich; Hardware-Limit |
| D | OS keystore, ohne Chip | OS-Geste | Nicht still; schwächer wenn ganzes Profil kopiert |
| E | Memory-hard PIN wrap | Application PIN | Offline-Angriff; nur Floor |

**Plattformabdeckung**

| Platform | Best tier |
|----------|-----------|
| Windows | Chip wenn vorhanden (A/B/C), Keystore sonst (D), PIN-wrap Floor (E) |
| macOS, iOS | Chip nach Device identification (A/B) |
| Android | Hardware storage wenn vorhanden (A/B/C), PIN-wrap Emulatoren/ohne HW (E) |
| Linux (Planned) | OS keystore (D), PIN wrap (E); Chip-Stufe Planned |

**`CRY-13`** Auf Plattform mit A, B oder C kann kein User-Prozess den Disk-Schlüssel ohne User-Genehmigung erhalten.

**`CRY-14`** „Hardware-sealed“ = nur Windows, macOS, iOS, Android. Auf shipped Linux Schlüssel durch OS Secure Storage; App-Daten-Kopie für denselben User nicht nutzlos. Grenze überall wiederholt.

Stufen- und PIN-Detail: [M2](milestones/m2-hardware-root-of-trust.md).

---

## 4. Secret handling in memory

**`CRY-15`** Entschlüsseltes Geheimnis in löschbarem Byte-Puffer, ein Owner, gelöscht außerhalb Anzeige. Nie unveränderlicher String im Tresorfluss.

**`CRY-16`** Entschlüsseltes Secret-Material nie in Log, Crash, Diagnostik oder Netzwerk-Body. Nur Lebenszyklus-Metadaten und Fehler.

Restlücken — IME, Paste, Clipboard, keine Off-Heap-Isolation — in [open questions](open-questions.md#2-bekannte-grenzen).

---

## 5. Envelope encryption for backup and transfer

Backup = versionierter Header + ein authentifizierter Ciphertext über das ganze Dokument.

```
passphrase ──memory-hard KDF──► wrap key ──► content key unwrap ──► document decrypt
```

- Zufälliger Content key, Einmalnutzung, danach gelöscht.
- Jedes Geheimnis behält Ciphertext, re-sealed unter Content key: nichts Klartext im Exportdokument.
- Header: Version, KDF-Parameter, gewrappter Content key; authentifizierte Felder.
- LAN-Transfer: Passphrase-Material = Token + Session PIN; High-Entropy-Token nie übertragen; PIN trägt nicht zu Session-Keys bei.

**`CRY-17`** Gestohlenes Backup gibt weder Passwörter noch Kategorien noch Titel noch Tresorschlüssel.

Vollständiges Design: [M4](milestones/m4-zero-trust-transfer.md).

---

## 6. Standards mapping

Vergleich von Vokabular mit anerkannten Quellen.

| Domain | Standard | Link to design |
|--------|----------|----------------|
| Symmetric encryption | FIPS 197, NIST SP 800-57 Part 1 | AES-256-GCM standard construction |
| Key management vocabulary | NIST SP 800-57 Part 1 | „Wrap“, „derived key“, „lifetime“ in standard sense |
| Post-quantum KEM | FIPS 203 (ML-KEM) | ML-KEM-768 |
| Password hash / KDF | RFC 9106 (Argon2) | Argon2id memory-hard |
| One-time passwords | RFC 6238 (TOTP) | Parameter retained on import |
| Transport auth | RFC 8446 vocabulary | Not TLS; similar authenticated record model |
| WebAuthn credentials | WebAuthn L2, RFC 9052 (COSE), RFC 8949 (CBOR) | Planned, M7 |
| Vulnerabilities | ISO/IEC 29147, ISO/IEC 30111 | Referenced in [SECURITY.md](SECURITY.md) |

Eine Norm zu nennen beschreibt die Konstruktion; **nicht** Validierung, Zertifizierung oder Approval. Siehe [assurance](assurance.md).

---

## 7. What is not claimed

- **Keine FIPS 140-3-Validierung.** Validierte Module weder genutzt noch beansprucht.
- **Keine formale Verifikation.** Design reviewed, nicht bewiesen.
- **Noch kein Third-Party-Crypto-Audit.** Siehe [assurance](assurance.md).
- **Kein Schutz bei kompromittiertem OS** oder Injection während Crypto-Op. Stufe E: keine Offline-Härtung der PIN.
- **Keine Forward Secrecy für Tresorinhalt.** Lang lebender Tresorschlüssel; Ephemeral nur Transfer-Sessions.
- **Keine verleugnungsfähige Verschlüsselung oder versteckte Volumes.** Ein Tresor, wie angekündigt.

---

## Provenance

Abgeleitet vom shipped kryptographischen Verhalten 2.0–2.3.0 in
[M0](milestones/m0-foundation.md#33-cryptography-and-key-storage),
[M1](milestones/m1-secret-safe-vault.md#32-byte-only-secret-handling),
[M2](milestones/m2-hardware-root-of-trust.md),
[M3](milestones/m3-encrypted-data-store.md), [M4](milestones/m4-zero-trust-transfer.md), M7 für geplante Signatur-Suites. Plattform-APIs, Keystore-Namen, Wire-Formate und Kostenparameter unter [Offenlegungsmodell](documentation-set.md#offenlegungsmodell) zurückgehalten.