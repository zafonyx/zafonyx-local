# Threat Model

Gegen wen sich Zafonyx Local verteidigt, welche Assets es schützt, wo Trust Boundaries verlaufen und was es bewusst nicht abdeckt.

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 2.0 through 2.3.0 (shipped); geplante Punkte gekennzeichnet |
| **Claim identifiers** | `THR-nn` |
| **Method** | Asset-basiertes Modell mit STRIDE-Kategorien pro Trust Boundary |

Zusammenfassung für Reviews, kein Ersatz für Ihre eigene Bewertung. Bei Widerspruch zwischen diesem Dokument und [open questions](open-questions.md) gilt die Einschränkung.

---

## 1. Assets

| Asset | Importance | Location |
|-------|------------|----------|
| Tresorgeheimnisse | Passwörter, TOTP-Seeds, Kartengeheimnisse, Krypto-Recovery-Material | Ciphertext auf Festplatte; Klartext nur in löschbarem Puffer bei Offenlegung |
| Tresor-Metadaten | Kategorien, Titel, Notizen, Konten | Vertraulich; in Backup versiegelt |
| Tresorschlüssel | 32 Bytes, öffnet alles | Nie unwrapped at rest; Freigabe nach Presence |
| Geräte-Credential | Entsperrt App; kann PIN-Kopie versiegeln | Nie übertragen, nie Transfer-Credential |
| Backup-Passphrase | Einziger Schlüssel zu off-device Container | Nur Nutzer; kein Escrow |
| Pairing token | Transfer-Session-Entropie | Lokal angezeigt, nie übertragen |
| Passkey-Private Keys (Planned) | Auth gegen vertrauenswürdige Parteien | Ciphertext at rest; Klartext nur beim Signieren |
| Berechtigungsstatus | Entsperrte kostenpflichtige Flächen | Plattform-Store; kein Lizenzserver |

**`THR-01`** Vertraulichkeit eines Geheimnisses umfasst seine Metadaten. Ein Kategoriename oder Titel ist so vertraulich wie das Nachbarpasswort.

---

## 2. Trust Boundaries

```
┌──────────────────────────────────────────────────────────┐
│ Device                                                   │
│  ┌──────────────────────────┐   ┌─────────────────────┐  │
│  │ Application process      │   │ Security boundary   │  │
│  │  vault key (memory)      │──►│  non-exportable     │  │
│  │  secret buffers          │   │  wrap key           │  │
│  └──────────────────────────┘   └─────────────────────┘  │
│  ┌──────────────────────────┐                            │
│  │ Local storage            │                            │
│  │  ciphertext · wrap       │                            │
│  └──────────────────────────┘                            │
└──────────────────────────────────────────────────────────┘
            │                                   │
            │ untrusted network                 │ platform store
            ▼                                   ▼
   paired peer / LAN observer            purchase entitlement
```

| Boundary | Crossing requires | Failure exposes |
|----------|-------------------|-----------------|
| User → app | Biometrie, Device Credential oder Application PIN | Tresor für Session entsperrt |
| App → security boundary | Key-Operation, nie Export | Nichts: wrap key nicht lesbar |
| App → local storage | Nichts; jeder User-Prozess kann Dateien lesen | Nur Ciphertext und Wrap |
| App → network | Vom Nutzer gestarteter Transfer | Versiegelte Payload, Einmalnutzung |
| App → store | Kauf oder Wiederherstellung | Berechtigung; keine Tresordaten |

---

## 3. Adversaries and coverage

| # | Adversary | Capability | Covered? | How |
|---|-----------|------------|----------|-----|
| **`THR-02`** | Gelegenheitsdieb | Gerät oder App-Daten-Kopie; keine Credentials | Ja, Stufen A–C | Wrap ohne Presence unmöglich |
| **`THR-03`** | Malware gleicher User | Liest Dateien; öffnet UI nicht | Ja, A–C | Freigabe erfordert Geste |
| **`THR-04`** | Offline PIN-Level-Angreifer | Profilkopie, PIN-Brute-Force | **Teilweise** | Teurer Wrap; kurze PIN schwach |
| **`THR-05`** | LAN-Beobachter beim Pairing | Sieht Pakete | Ja | Post-quanten-Handshake; versiegelte Bodies; Token nie übertragen |
| **`THR-06`** | Böswilliger Share-Empfänger | Gültiger Code + PIN | Ja | Einweg; Schreiben abgelehnt |
| **`THR-07`** | Dieb gestohlener Backups | Container ohne Passphrase | Ja, nach Passphrase-Entropie | Ganzdokument versiegelt; KDF bounded |
| **`THR-08`** | Peer erzwingt schwachen Austausch | Altes Protokoll, Replay | Ja | Versions-Gate; kein Fallback |
| **`THR-09`** | User-Prozess während Crypto | Injection, Hooking | **Nein** | Restrisiko; §5 |
| **`THR-10`** | Shoulder surfing | Screenshot/Foto | Teilweise | Maskierung, On-demand-Reveal, Capture-Block wo OS erlaubt |
| **`THR-11`** | Clipboard-Beobachter | Manager, OS-Historie | Teilweise | Einmal-Kopie, Auto-Clear, Historie-Purge |
| **`THR-12`** | Kompromittiertes OS/Hypervisor | Speicher- und I/O-Kontrolle | **Nein** | Außerhalb App-Scope |

---

## 4. STRIDE summary

| Category | Example | Control |
|----------|---------|---------|
| Spoofing | Fake Peer beim Pairing | Token + Session PIN; identische Ablehnungen |
| Tampering | Backup-Header oder Transfer-Body | Authentifizierter Header; Bodies pro Richtung; Änderung abgelehnt |
| Repudiation | — | N/A: keine Server-Aktion |
| Information disclosure | Backup-Metadaten; Secrets in Logs | Metadaten versiegelt; Byte-Puffer; keine Inhalte in Logs |
| Denial of service | Böswilliger KDF-Header; Pairing-Fenster-Flooding | Bounded Parameter; Squatting als Verfügbarkeits-Belästigung akzeptiert |
| Elevation | Wrap lesen; stilles Passkey-Signieren | Nicht exportierbarer Key; Presence; kein stiller Pfad |

---

## 5. Residual risk

Akzeptiert, dokumentiert, nicht als Defekt behandelt.

| Risk | Scope | Why accepted |
|------|-------|--------------|
| Kompromittierter Live-Prozess während Crypto-Op | Alle Plattformen | Wrap härter gegen Offline-Kopien und ruhenden Speicher, nicht gegen beobachtete Ausführung |
| Stufe E (nur PIN) hält offline nur durch KDF-Kosten | Ohne Hardware | Setup-Bildschirm sagt das |
| Keine Chip-Stufe auf Linux (Planned) | Linux | Bekannte Lücke; Hardware-Claim begrenzt |
| Backup-Passphrase-Entropie = Nutzerverantwortung | Dateien | Nur Mindestlänge |
| Verlorene Passphrase unrecoverable | Backups | By design |
| LAN-Host blockiert Pairing-Fenster | LAN | Verfügbarkeits-Belästigung; keine Vertraulichkeit |
| Klartext-Metadaten auf Gerät | Lokaler Speicher | Wie Titel-Modell; Geheimnisse verschlüsselt |
| Kompromittiertes OS schlägt alles oben | Alle | Kein App-Control überlebt |

**`THR-13`** Jede Behauptung hier gilt für ruhende Daten und Netzwerktransport. Keine überlebt kompromittiertes OS oder live injizierten Prozess.

---

## 6. Coverage by milestone

| Milestone | Threat closed or reduced |
|-----------|--------------------------|
| M0 | Basis: lokaler Tresor, Verschlüsselung pro Geheimnis, PIN-Lock |
| M1 | Secret-Lebensdauer im Speicher, Clipboard, Crash-Dumps |
| M2 | Key-File-Diebstahl und Malware ohne Presence (`THR-02`, `THR-03`) |
| M3 | Ganzdokument-Korruption und Teilwrites; transaktionale Integrität |
| M4 | Backup- und Transfer-Vertraulichkeit, Downgrade, Replay (`THR-05`–`THR-08`) |
| M5–M7 (Planned) | Isolation pro Typ; Wallet- und Passkey-Geheimnisse; stilles Signieren |

---

## 7. Reading a claim

- Eine Behauptung benennt die property, nicht den Mechanismus. Mechanismus zur Entscheidung → schriftliche Vereinbarung — [assurance](assurance.md#6-nachweise-unter-nda).
- Nicht genannte Plattform → Behauptung deckt sie nicht.
- „Hardware-sealed“ = Umfang vier Plattformen in [cryptography §3](cryptography.md#3-schlüssel-verwahrungsstufen).
- Dokumentation wirkt stärker als dieser Abschnitt → melden, nicht maximale Lesart annehmen.

---

## Provenance

Konsolidiert veröffentlichtes Threat-Material aus Meilensteinen — [M2 §2](milestones/m2-hardware-root-of-trust.md#2-problem),
[M4 §1](milestones/m4-zero-trust-transfer.md#1-ziel), [open questions §4](open-questions.md#4-wie-man-hier-eine-sicherheitsbehauptung-liest)
— und Invarianten in [00-overview §3](milestones/00-overview.md#3-übergreifende-invarianten).
Keine internen Threat-Model-Artefakte zitiert oder reproduziert.