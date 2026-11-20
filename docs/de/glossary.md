# Glossar

Jeder in diesen Dokumenten verwendete Begriff, einmal definiert, mit Verweis auf die ausführliche Stelle.

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | All documents in this repository |

---

## Schlüssel und Kryptographie

**Vault key** — Der einzige 32-Byte-Symmetrieschlüssel, der Tresorinhalte schützt. Verlässt nie das
Gerät und wird nie unwrapped gespeichert. [Cryptography §1](cryptography.md#1-schlüsselhierarchie)

**Wrapping key** — Schlüssel in Security-Chip oder OS-Keystore, der nicht exportiert werden kann. Wrappt den Tresorschlüssel, damit dieser nicht im Klartext ruht.
[M2](milestones/m2-hardware-root-of-trust.md)

**Wrap record** — Die einzige durable Kopie des Tresorschlüssels: wrapped key plus Verwahrungsstufe, die sie erzeugt hat. Ohne Wrapping key wertlos.

**Hardware-sealed** — Von einem Schlüssel gewrappt, der den Chip nicht verlässt, Freigabe nur nach User Presence. Nur Windows, macOS, iOS und Android. Linux Planned; Web nicht unterstützt.
[Cryptography §3](cryptography.md#3-schlüssel-verwahrungsstufen)

**Sealed** — Authentifiziert verschlüsselt unter einem Schlüssel, den nur die vorgesehene Partei ableiten kann. Für Geheimnisse und Container, nicht zur Gerätebeschreibung.

**Content key** — Zufälliger Schlüssel, einmal pro Backup-Container, der jeden Ciphertext im Dokument wrappt. Nach Gebrauch gelöscht.

**Database key** — Vom Tresorschlüssel nur zum Öffnen des verschlüsselten relationalen Stores abgeleitet. Er ist nicht der Tresorschlüssel. [M3 §3.1](milestones/m3-encrypted-data-store.md#31-database-and-keys)

**Purpose-derived key** — Vom Tresorschlüssel für genau einen Zweck abgeleiteter Schlüssel, sodass seine Kompromittierung den Tresorschlüssel nicht preisgibt.

**Protected session** — Native Session auf chip-gestützten Plattformen, die den freigegebenen Tresorschlüssel hält und Operationen ausführt, ohne lang lebenden Klartextschlüssel in der App.

**KDF (key derivation function)** — Bewusst langsame Funktion, die eine Passphrase in einen Schlüssel verwandelt. Dieses Produkt nutzt eine memory-hard KDF für Backups. [Cryptography §2](cryptography.md#2-primitive)

**Nonce** — Zufallswert, einmal pro Verschlüsselung. Wiederverwendung unter demselben Schlüssel ist bei authentifizierter Verschlüsselung katastrophal; jede Verschlüsselung erhält einen neuen.

**Authenticated encryption** — Verschlüsselung mit Integritätserkennung: manipulierter Ciphertext wird verworfen statt zu Müll entschlüsselt.

**CSPRNG** — Kryptographisch sicherer Zufallsgenerator des OS; einzige Quelle für Schlüsselmaterial, Nonces, Tokens und Session-PINs hier.

---

## Verwahrung und Zugriff

**Custody tier** — Gerankte Fähigkeitsstufe zum Halten des Tresorschlüssels, vom chip-gestützten Presence-Gate bis zum Application-PIN-Wrap. Das Gerät nutzt die höchste erreichbare Stufe. [Cryptography §3](cryptography.md#3-schlüssel-verwahrungsstufen)

**User presence** — Nachweis, dass ein Mensch am Gerät ist: Biometrie, Device Credential oder im Chip verifizierte PIN. Erforderlich zur Freigabe des Tresorschlüssels; ein Hintergrundprozess kann sie nicht liefern. [Cryptography §1](cryptography.md#1-schlüsselhierarchie)

**Application PIN** — Geräte-Credential zum Entsperren der App. Nie übertragen, nie Transfer-Credential, nie im Klartext gespeichert.

**Device credential** — Biometrie oder Sperre des OS, getrennt von der Application PIN.

---

## Datensätze und Speicher

**Record type** — Klasse gespeicherter Einträge mit eigenem Store und eigenem Backup-Schlüssel: Konten, Authenticator-Einträge, Bankkarten, Krypto-Datensätze, Passkeys. Typen teilen nie eine Liste.
[M5 §3.1](milestones/m5-wallet-bank-cards.md#31-navigation-and-information-architecture)

**Account store** — Ursprüngliches Kategorie-zu-Einträgen-Modell für Logins. Nichts anderes.

**Encrypted relational store** — Einzelne verschlüsselte Datenbank, die Ganzdokument-Speicher ersetzt, mit Schreibvorgängen pro Datensatz und Store-Constraints.
[M3](milestones/m3-encrypted-data-store.md)

**Metadata** — Kategorienamen, Titel, Notizen, Zähler. Vertraulich; in Backup oder Transfer wie ein Geheimnis versiegelt. [Threat model §1](threat-model.md#1-assets)

**Wipeable buffer** — Byte-Puffer, der auf Null gesetzt werden kann, für jedes entschlüsselte Geheimnis statt unveränderlichem String — damit Geheimnisse nicht bis GC oder Crash-Dump überleben. [M1 §3.2](milestones/m1-secret-safe-vault.md#32-byte-only-secret-handling)

---

## Backup und Transfer

**Container** — Einziges Backup-Format: versionierter Header plus ein authentifizierter Ciphertext über das ganze Dokument. Für Datei-Backup und LAN-Transfer.
[M4 §3.1](milestones/m4-zero-trust-transfer.md#31-sealed-backup-container)

**Pairing token** — High-Entropy-Daten, out-of-band zum Autorisieren eines Transfers ausgetauscht. Nie über das Netz.

**Session PIN** — Niedrig-entropische PIN pro Freigabe, auf dem sendenden Gerät angezeigt. Beweist, dass der Empfänger den Sender-Bildschirm sieht; trägt nicht zu Session-Schlüsseln bei.

**One-way sharing** — Freigabe, bei der der Empfänger nur abrufen kann. Erzwingt der Sender durch Ablehnen des Schreibpfads für die ganze Session.

**No silent downgrade** — Alter Peer wird abgelehnt statt schwächeres Protokoll. Kein Fallback-Pfad.

**One-shot delivery** — Transfer-Payload wird einmal ausgeliefert und danach nicht mehr angeboten.

**Merge** — Empfangene Datensätze in lokalen Tresor übernehmen: gleiche Kennung behält neueres Update, unbekannte wird angehängt, unbekannter Datensatztyp unberührt gelassen.

---

## Assurance

**Claim identifier** — Stabiles Label wie `CRY-04` oder `THR-09`, einmal definiert und zitierbar. [Assurance §7](assurance.md#7-rückverfolgbarkeit)

**Security property** — Aussage über Verhalten, von außerhalb der Implementierung prüfbar, einschließlich Negativfällen.

**Residual risk** — Verbleibende Exposition nach dem Design, ausdrücklich akzeptiert. [Threat model §5](threat-model.md#5-residual-risk)

**Disclosure model** — Regeln, was diese Dokumente veröffentlichen oder zurückhalten, und warum. [documentation-set.md](documentation-set.md#offenlegungsmodell)