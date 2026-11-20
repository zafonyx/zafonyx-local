# 00 — Meilenstein-Übersicht

**Product:** Zafonyx Local
**Current release line:** 2.3.0
**Platforms:** Windows, macOS, iOS, Android (Linux Planned; Web nicht unterstützt)
**Model:** Local-first. Tresor und Schlüssel auf dem Gerät; kein Server hält beides.

Siehe: [cryptography](../cryptography.md) für Schlüsselhierarchie,
[threat model](../threat-model.md) für Angreifer und Restrisiko,
[data protection](../data-protection.md) für was ausgehen kann,
[assurance](../assurance.md) für was verifiziert ist.

---

## 1. Architektur auf einen Blick

```
┌───────────────────────────────────────────────────────────────┐
│ User interface                                                │
│  lock screen · accounts · authenticator · titles              │
│  wallet (Planned) · transfer · settings                       │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│ Application services                                          │
│  accounts · authenticator · cards / crypto (Planned)          │
│  encrypted store · backup container · transfer session      │
│  clipboard · security score · purchase entitlement            │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│ Vault key layer — one interface, per-platform backends      │
│  security chip · OS keystore · application PIN wrap           │
│  wrap record · presence release · protected session           │
└───────────────┬───────────────────────────────────────────────┘
                │
        vault key (32 bytes)
        ├── per-secret authenticated encryption
        └── purpose derivation (e.g. database key)
```

**Key hierarchy**

```
user presence (biometrics / gesture)   or   app PIN
        │
        ▼
hardware or OS wrap key  →  wrapped vault key
        │
        ▼
32-byte vault key
        ├── authenticated encryption: passwords, auth secrets, backups
        └── derived key: encrypted database
```

Der Tresorschlüssel bleibt 32 Byte; Ciphertext-Format ändert sich nicht. Jeder Meilenstein ändert **wo der Schlüssel ruht** und **was er schützt**.

---

## 2. Meilenstein-Abhängigkeiten

```mermaid
graph LR
  M0[M0 Foundation] --> M1[M1 Secret-safe vault]
  M1 --> M2[M2 Hardware root of trust]
  M1 --> M3[M3 Encrypted data store]
  M2 --> M4[M4 Zero-trust transfer]
  M3 --> M4
  M4 --> M5[M5 Wallet: bank cards]
  M5 --> M6[M6 Crypto wallet]
  M5 --> M7[M7 Passkeys]
  M2 --> M7
```

- M2 und M3 sind unabhängig, speisen aber M4.
- M4 braucht Wrap für Database key und transaktionalen Store für Merge.
- M5 / M6 / M7 sind additiv: öffnen M1–M4-Entscheidungen nicht neu.

---

## 3. Übergreifende Invarianten

| # | Invariant | Consequence |
|---|-----------|-------------|
| 1 | Tresorschlüssel verlässt nie Gerät, nie unwrapped at rest | Nur Wrap auf Disk; Live-Key in geschützter nativer Session |
| 2 | Geheimnisse = Bytes, keine Strings | Löschbare Puffer, ein Owner; Ciphertext darf Text sein |
| 3 | Ein Owner pro Secret-Puffer | Borrow erlaubt, Clear durch Owner |
| 4 | Kein Geheimnis in Logs, Crashes, Diagnostik | Tokens, PINs, Passwörter, Seeds, Pairing-Codes ausgeschlossen |
| 5 | Inhalts- und Metadaten-Vertraulichkeit | Kategorien, Titel, Notizen, Konten in Backup/Transfer versiegelt |
| 6 | Kein stilles Downgrade | Alte Peers abgelehnt |
| 7 | Ein Schema pro Datensatztyp | Konten, Auth, Karten, Krypto: getrennte Stores und Backup-Keys |
| 8 | Local-first | Kein Cloud-Relay, kein Serverschlüssel, kein Konto nötig |
| 9 | Gerätesperr-PIN = Device Credential | Nie übertragen, nie Transfer-Key, nie Klartext wenn HW versiegelt |
| 10 | Presence für Schlüsselfreigabe | Hintergrundprozess kann nicht durch Dateilesen unwrappen |

---

## 4. Threat model

Die Spalte Protection beschreibt den aktuellen Stand. War eine Bedrohung nur teilweise abgedeckt, wird der schließende Meilenstein genannt.

| Threat | Protection |
|--------|------------|
| Gestohlene Disk oder App-Daten-Kopie | Hardware-Wrap; Kopie auf HW-Plattform unbrauchbar (M2) |
| Malware gleicher User | Unwrap erfordert Geste oder HW-PIN (M2) |
| Prozess-Dump | Geschützte native Session und löschbare Puffer (M1, M2) |
| LAN-Beobachter Pairing/Transfer | Post-quanten-Handshake; versiegelte Bodies; Token nie übertragen (M4) |
| Gestohlene Backup-Datei | Ganzdokument passphrase-sealed; keine Klartext-Metadaten (M4) |
| Peer erzwingt schwachen Austausch | Protokollversion; alte Peers abgelehnt (M4) |
| Offline-Brute-Force App-PIN | HW-Zähler oder teurer Wrap (M2) |
| Optionaler Typ in Kontodaten | Ein Store pro Typ (M5–M7) |
| Stilles Passkey-Signieren | Plattform-Geste pro Assertion (M7) |

**Akzeptiertes Restrisiko:** gleicher User beobachtet App während Crypto-Op. Siehe [open-questions.md](../open-questions.md) §4.

---

## 5. Technology stack

| Layer | Choice | Notes |
|-------|--------|-------|
| UI | Flutter / Dart | 13 Sprachen |
| Vault encryption | AES-256-GCM | Pro Geheimnis |
| Database | SQLCipher | Verschlüsselter relationaler Store |
| Passphrase KDF | Argon2id | Memory-hard; Parameter im Container |
| Post-quantum KEM | ML-KEM-768 | Ephemer pro Transfer-Session |
| Key custody | OS keystore or chip | Nach Presence; M2 |
| One-time codes | RFC 6238 | Algorithmen, Ziffern, Perioden |
| Scanning | QR | Pairing und Auth-Import |
| Unlock | In-app purchase | Einmalkauf |
| Crashes | Optionaler Dritt-Crash-Service, Opt-out | Kein Tresor, Geheimnisse, Clipboard |

---

## 6. Release timeline

| Release | Milestone | Status | Headline |
|---------|-----------|--------|----------|
| 2.0 – 2.1 | M0 | Shipped | App-Shell, lokaler Tresor, Store-Unlock |
| 2.2.0 | M1 | Shipped | Integrierter Authenticator |
| 2.2.2 | M1 | Shipped | Byte-Secrets, Clipboard, Stabilität |
| 2.2.6 | M1 | Shipped | Produktumbenennung |
| 2.2.7 | M2 | Shipped | Chip-Key-Custody, Presence |
| 2.2.8 | M3 | Shipped | Verschlüsselter relationaler Store |
| 2.3.0 | M4 | Shipped | Versiegeltes Backup, Einweg-Share, PQ-Pairing |
| 2.4.0 | M5 | Planned | Account / Wallet / Securities, Karten |
| 2.5.0 | M6 | Planned | Krypto-Backups |
| 2.6.0 | M7 | Planned | Passkeys |

---

## 7. What each milestone unlocks

| Milestone | User outcome | Architectural outcome |
|-----------|--------------|----------------------|
| M0 | Lokaler Manager vier Plattformen | Kategorien/Einträge, Verschlüsselung pro Geheimnis, Lock |
| M1 | Auth-Codes in App; sichereres Kopieren | Separater Auth-Store; Byte-Secrets |
| M2 | Geste-Unlock; chip-sealed Key | Custody-Layer; Wrap; geschützte Session |
| M3 | Transaktionaler Tresor; expliziter Reset | Relationaler Store; verifizierte Migration |
| M4 | Passphrase-Backup; Einweg-Share; LAN | Versiegelter Container; Transfer-Session |
| M5 | Karten im Wallet-Bereich | Stores pro Typ; additive Backup-Keys |
| M6 | Krypto-Datensätze im Wallet | Nur-Speicher-Schema |
| M7 | Passkeys ohne Browser-Extension | Plattform-Authenticator |

---

## 8. Non-goals (all milestones)

- Cloud-Sync, Server-Tresor, server-assistierte Recovery.
- Tresor-Cipher- oder Tresorschlüssel-Rotation als Feature.
- Karten, Krypto, Passkeys im Konten-Store.
- Live kompromittierten Prozess schlagen (Injection während Crypto).
- Bluetooth-Transfer, Cloud-Relay, Multi-Empfänger-Share.
- Vergessene Backup-Passphrase wiederherstellen.
- Implementierungs-IDs, Schemata, Wire-Formate hier veröffentlichen.

---

## 9. How to add or change a milestone document

1. **Snapshot** — Version, Status, Abhängigkeiten, Freischaltungen.
2. **Objective** — Property, die etabliert wird.
3. **Problem** — was der vorherige Zustand nicht garantierte.
4. **Design** — Modell und Garantien auf Fähigkeitsebene.
5. **Decisions and rejected alternatives.**
6. **Components** — Verantwortlichkeiten, keine Codestruktur.
7. **Security properties** — von außen prüfbar, Negativfälle.
8. **Risks** — Restexposition und offene Punkte.
9. **Provenance** — eine Zeile, shipped Verhalten, keine internen Artefakte.

Vor Detail das [Offenlegungsmodell](../documentation-set.md) anwenden. Test:

- *Was* garantiert oder *wie* gebaut? Nur Ersteres hier.
- Hilft, eine Build zu zielen? Auf Fähigkeitsebene verallgemeinern.
- Internes Artefakt oder Person? Entfernen.
- Parameter, Schema, Key-Name, Wire-Feld? Entfernen.