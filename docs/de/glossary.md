# Glossar

Jeder in diesen Dokumenten verwendete Begriff, einmal definiert, mit Verweis auf die ausführliche Stelle.

| | |
|---|---|
| **Document status** | Public |
| **Gilt für** | Alle Dokumente in diesem Repository |

---

## Schlüssel und Kryptographie

**Tresorschlüssel** — Der einzige 32-Byte-Symmetrieschlüssel, der Tresorinhalte schützt. Verlässt nie das
Gerät und wird nie unverpackt gespeichert. [Kryptographie §1](cryptography.md#1-schlüsselhierarchie)

**Wrap-Schlüssel** — Schlüssel in Security-Chip oder OS-Keystore, der nicht exportiert werden kann. Wrappt den Tresorschlüssel, damit dieser nicht im Klartext ruht.
[M2](milestones/m2-hardware-root-of-trust.md)

**Wrap-Datensatz** — Die einzige dauerhafte Kopie des Tresorschlüssels: gewrappter Schlüssel plus Verwahrungsstufe, die ihn erzeugt hat. Ohne Wrap-Schlüssel wertlos.

**Hardware-versiegelt** — Von einem Schlüssel gewrappt, der den Chip nicht verlässt, Freigabe nur nach Nutzerpräsenz. Nur Windows, macOS, iOS und Android. Linux Planned; Web nicht unterstützt.
[Kryptographie §3](cryptography.md#3-schlüssel-verwahrungsstufen)

**Versiegelt** — Authentifiziert verschlüsselt unter einem Schlüssel, den nur die vorgesehene Partei ableiten kann. Für Geheimnisse und Container, nicht zur Gerätebeschreibung.

**Content-Schlüssel** — Zufälliger Schlüssel, einmal pro Backup-Container, der jeden Chiffretext im Dokument wrappt. Nach Gebrauch gelöscht.

**Datenbankschlüssel** — Vom Tresorschlüssel nur zum Öffnen des verschlüsselten relationalen Stores abgeleitet. Er ist nicht der Tresorschlüssel. [M3 §3.1](milestones/m3-encrypted-data-store.md#31-datenbank-und-schlüssel)

**Zweckgebundener Schlüssel** — Vom Tresorschlüssel für genau einen Zweck abgeleiteter Schlüssel, sodass seine Kompromittierung den Tresorschlüssel nicht preisgibt.

**Geschützte Session** — Native Session auf chip-gestützten Plattformen, die den freigegebenen Tresorschlüssel hält und Operationen ausführt, ohne lang lebenden Klartextschlüssel in der App.

**KDF (Schlüsselableitungsfunktion)** — Bewusst langsame Funktion, die eine Passphrase in einen Schlüssel verwandelt. Dieses Produkt nutzt eine memory-hard KDF für Backups. [Kryptographie §2](cryptography.md#2-primitive)

**Nonce** — Zufallswert, einmal pro Verschlüsselung. Wiederverwendung unter demselben Schlüssel ist bei authentifizierter Verschlüsselung katastrophal; jede Verschlüsselung erhält einen neuen.

**Authentifizierte Verschlüsselung** — Verschlüsselung mit Integritätserkennung: manipulierter Chiffretext wird verworfen statt zu Müll entschlüsselt.

**CSPRNG** — Kryptographisch sicherer Zufallsgenerator des OS; einzige Quelle für Schlüsselmaterial, Nonces, Tokens und Session-PINs hier.

---

## Verwahrung und Zugriff

**Verwahrungsstufe** — Gerankte Fähigkeitsstufe zum Halten des Tresorschlüssels, vom chip-gestützten Präsenz-Gate bis zum Anwendungs-PIN-Wrap. Das Gerät nutzt die höchste erreichbare Stufe. [Kryptographie §3](cryptography.md#3-schlüssel-verwahrungsstufen)

**Nutzerpräsenz** — Nachweis, dass ein Mensch am Gerät ist: Biometrie, Geräte-Credential oder im Chip verifizierte PIN. Erforderlich zur Freigabe des Tresorschlüssels; ein Hintergrundprozess kann sie nicht liefern. [Kryptographie §1](cryptography.md#1-schlüsselhierarchie)

**Anwendungs-PIN** — Geräte-Credential zum Entsperren der App. Nie übertragen, nie Transfer-Credential, nie im Klartext gespeichert.

**Geräte-Credential** — Biometrie oder Sperre des OS, getrennt von der Anwendungs-PIN.

---

## Datensätze und Speicher

**Datensatztyp** — Klasse gespeicherter Einträge mit eigenem Store und eigenem Backup-Schlüssel: Login-Einträge, Authenticator-Einträge, Passkeys, Bankkarten (Planned), Krypto-Datensätze (Planned). Datensatztypen teilen nie eine Liste.
[M5 §3.1](milestones/m5-wallet-bank-cards.md#31-navigation-und-informationsarchitektur)

**Tresoreintragstyp** — Einer der Eintragstypen im Tresor: Login, SSH-Schlüssel, API-Schlüssel oder öffentliches/privates Schlüsselpaar. Jeder Typ hat seinen eigenen Feldsatz und sein eigenes Geheimnisgrößenlimit; nur Login-Einträge werden von Password Autofill und Quick Search angeboten. Ein unbekannter Typ aus einem neueren Build wird erhalten und nie als Login behandelt.

**SSH-Agent** — Das optionale Feature unter macOS und Windows, das SSH-Challenges mit im Tresor gespeicherten SSH-Private-Keys signiert. Jede Anfrage verlangt eine Freigabe; optionale Host-Ziele begrenzen, welche Server einen Schlüssel erhalten; der Schlüssel wird nur zum Signieren verwendet und danach aus dem Arbeitsspeicher gelöscht. iOS und Android speichern SSH-Schlüsseleinträge, führen den Agenten aber nicht aus.

**Password Autofill** — Das Plattform-Feature, das gespeicherte Login-Benutzernamen und Passwörter Apps und Browsern über den System-Autofill-Provider ohne Clipboard anbietet. Verfügbar unter Apple (Safari und Apps, die System-Autofill nutzen) und Android (Chrome getestet und gebundene Apps). Nur Login-Einträge mit passender Website oder gebundener Android-App werden angeboten; Verifikationscode-Autofill ist nicht enthalten. Unter Windows speichern Einträge den Benutzernamen und nackte Hosts für eine noch nicht ausgelieferte Browser-Erweiterung; stattdessen ist Auto-Type in der App verfügbar.

**Autofill-Kopie** — Unter Apple-Plattformen die versiegelte On-Device-Kopie von Login-Feldern, die die System-Autofill-Erweiterung nach Nutzerpräsenz liest. Gelöscht, wenn der Tresor gesperrt oder Autofill ausgeschaltet wird.

**Passkey** — Ein WebAuthn-Credential, gespeichert in eigener Datensatzmenge innerhalb des verschlüsselten Tresors. Der private Schlüssel ist Chiffretext und wird nur nach einer Nutzerpräsenz-Geste zum Signieren freigegeben; ein optionaler nicht-geheimer Link hängt ihn an einen Login-Eintrag. [M7](milestones/m7-passkeys.md)

**Konten-Store** — Ursprüngliches Kategorie-zu-Einträgen-Modell für Login-Einträge. Nichts anderes und kein Kontosystem; das Produkt hat keinen Login und kein Remote-Konto.

**Verschlüsselter relationaler Store** — Einzelne verschlüsselte Datenbank, die Ganzdokument-Speicher ersetzt, mit Schreibvorgängen pro Datensatz und Store-Einschränkungen.
[M3](milestones/m3-encrypted-data-store.md)

**Metadaten** — Kategorienamen, Titel, Notizen, Zähler. Vertraulich; in Backup oder Transfer wie ein Geheimnis versiegelt. [Bedrohungsmodell §1](threat-model.md#1-assets)

**Löschbarer Puffer** — Byte-Puffer, der auf Null gesetzt werden kann, für jedes entschlüsselte Geheimnis statt unveränderlichem String — damit Geheimnisse nicht bis GC oder Crash-Dump überleben. [M1 §3.2](milestones/m1-secret-safe-vault.md#32-byte-basierte-geheimnisbehandlung)

---

## Backup und Transfer

**Container** — Einziges Backup-Format: versionierter Header plus ein authentifizierter Chiffretext über das ganze Dokument. Für Datei-Backup und LAN-Transfer.
[M4 §3.1](milestones/m4-zero-trust-transfer.md#31-versiegelter-backup-container)

**Pairing-Token** — High-Entropy-Daten, out-of-band zum Autorisieren eines Transfers ausgetauscht. Nie über das Netz.

**Session-PIN** — Niedrig-entropische PIN pro Freigabe, auf dem sendenden Gerät angezeigt. Beweist, dass der Empfänger den Sender-Bildschirm sieht; trägt nicht zu Session-Schlüsseln bei.

**Einweg-Freigabe** — Freigabe, bei der der Empfänger nur abrufen kann. Erzwingt der Sender durch Ablehnen des Schreibpfads für die ganze Session.

**Kein stilles Downgrade** — Alter Peer wird abgelehnt statt schwächeres Protokoll. Kein Fallback-Pfad.

**Einmal-Auslieferung** — Transfer-Payload wird einmal ausgeliefert und danach nicht mehr angeboten.

**Merge** — Empfangene Datensätze in lokalen Tresor übernehmen: gleiche Kennung behält neueres Update, unbekannte wird angehängt, unbekannter Datensatztyp unberührt gelassen.

---

## Zusicherung

**Claim-Kennung** — Stabiles Label wie `CRY-04` oder `THR-09`, einmal definiert und zitierbar. [Zusicherung §7](assurance.md#7-rückverfolgbarkeit)

**Sicherheitseigenschaft** — Aussage über Verhalten, von außerhalb der Implementierung prüfbar, einschließlich Negativfällen.

**Restrisiko** — Verbleibende Exposition nach dem Design, ausdrücklich akzeptiert. [Bedrohungsmodell §5](threat-model.md#5-restrisiko)

**Offenlegungsmodell** — Regeln, was diese Dokumente veröffentlichen oder zurückhalten, und warum. [documentation-set.md](documentation-set.md#offenlegungsmodell)
