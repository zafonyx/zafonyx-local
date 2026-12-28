# 00 — Meilenstein-Übersicht

**Produkt:** Zafonyx Local
**Aktuelle Release-Linie:** 2.4.1
**Plattformen:** Windows, macOS, iOS, visionOS, Android (Linux Planned; Web nicht unterstützt)
**Modell:** Local-first. Tresor und Schlüssel auf dem Gerät; kein Server hält beides.

Siehe: [Kryptographie](../cryptography.md) für Schlüsselhierarchie,
[Bedrohungsmodell](../threat-model.md) für Angreifer und Restrisiko,
[Datenschutz](../data-protection.md) für was ausgehen kann,
[Zusicherung](../assurance.md) für was verifiziert ist.

---

## 1. Architektur auf einen Blick

```
┌───────────────────────────────────────────────────────────────┐
│ Benutzeroberfläche                                           │
│  Sperrbildschirm · Konten · Authenticator · Titel            │
│  Wallet (Planned) · Transfer · Einstellungen                 │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│ Anwendungsdienste                                            │
│  Authenticator · Passkeys · Karten / Krypto (Planned)        │
│  verschlüsselter Store · Backup-Container · Transfer-Session │
│  Clipboard · Sicherheits-Score · Kauf-Berechtigung           │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│ Tresorschlüssel-Schicht — eine Schnittstelle, Backends pro   │
│  Plattform                                                   │
│  Security-Chip · OS-Keystore · Anwendungs-PIN-Wrap           │
│  Wrap-Datensatz · Präsenz-Freigabe · geschützte Session      │
└───────────────┬───────────────────────────────────────────────┘
                │
        Tresorschlüssel (32 Bytes)
        ├── authentifizierte Verschlüsselung pro Geheimnis
        └── Zweckableitung (z. B. Datenbankschlüssel)
```

**Schlüsselhierarchie**

```
Nutzerpräsenz (Biometrie / Geste)   oder   App-PIN
        │
        ▼
Hardware- oder OS-Wrap-Schlüssel  →  gewrappter Tresorschlüssel
        │
        ▼
32-Byte-Tresorschlüssel
        ├── authentifizierte Verschlüsselung: Passwörter, Auth-Geheimnisse, Backups
        └── abgeleiteter Schlüssel: verschlüsselte Datenbank
```

Der Tresorschlüssel bleibt 32 Byte; das Chiffretext-Format ändert sich nicht. Jeder Meilenstein ändert **wo der Schlüssel ruht** und **was er schützt**.

---

## 2. Meilenstein-Abhängigkeiten

```mermaid
graph LR
  M0[M0 Grundlage] --> M1[M1 Geheimnissicherer Tresor]
  M1 --> M2[M2 Hardware-Vertrauenswurzel]
  M1 --> M3[M3 Verschlüsselter Datenspeicher]
  M2 --> M4[M4 Zero-Trust-Transfer]
  M3 --> M4
  M4 --> M5[M5 Wallet: Bankkarten]
  M5 --> M6[M6 Wallet: Kryptowährung]
  M2 --> M7[M7 Passkeys]
  M3 --> M7
  M4 --> M7
```

- M2 und M3 sind unabhängig, speisen aber M4.
- M4 braucht Wrap für den Datenbankschlüssel und einen transaktionalen Store für Merge.
- M7 wurde in 2.4.0 ausgeliefert und baut auf dem verschlüsselten Store und dem versiegelten Container auf, nicht auf M5.
- M5 / M6 bleiben additiv: öffnen M1–M4-Entscheidungen nicht neu.

---

## 3. Übergreifende Invarianten

| # | Invariante | Konsequenz |
|---|-----------|-------------|
| 1 | Tresorschlüssel verlässt nie das Gerät, nie im Ruhezustand unverpackt | Nur Wrap auf Disk; Live-Schlüssel in geschützter nativer Session |
| 2 | Geheimnisse = Bytes, keine Strings | Löschbare Puffer, ein Owner; Chiffretext darf Text sein |
| 3 | Ein Owner pro Geheimnis-Puffer | Ausleihen erlaubt, Löschen durch Owner |
| 4 | Kein Geheimnis in Logs, Crashes, Diagnostik | Tokens, PINs, Passwörter, Seeds, Pairing-Codes ausgeschlossen |
| 5 | Inhalts- und Metadaten-Vertraulichkeit | Kategorien, Titel, Notizen, Konten in Backup/Transfer versiegelt |
| 6 | Kein stilles Downgrade | Alte Peers abgelehnt |
| 7 | Ein Schema pro Datensatztyp | Konten, Auth, Passkeys, Karten und Krypto: getrennte Stores und Backup-Schlüssel |
| 8 | Local-first | Kein Cloud-Relay, kein Serverschlüssel, kein Konto nötig |
| 9 | Gerätesperr-PIN = Geräte-Credential | Nie übertragen, nie Transfer-Schlüssel, nie Klartext wenn HW versiegelt |
| 10 | Präsenz für Schlüsselfreigabe | Hintergrundprozess kann nicht durch Dateilesen unwrappen |

---

## 4. Bedrohungsmodell

Die Spalte Schutz beschreibt den aktuellen Stand. War eine Bedrohung nur teilweise abgedeckt, wird der schließende Meilenstein genannt.

| Bedrohung | Schutz |
|--------|------------|
| Gestohlene Disk oder App-Daten-Kopie | Hardware-Wrap; Kopie auf HW-Plattform unbrauchbar (M2) |
| Malware gleicher Nutzer | Unwrap erfordert Geste oder HW-PIN (M2) |
| Prozess-Dump | Geschützte native Session und löschbare Puffer (M1, M2) |
| LAN-Beobachter Pairing/Transfer | Post-quanten-Handshake; versiegelte Bodies; Token nie übertragen (M4) |
| Gestohlene Backup-Datei | Ganzdokument passphrasen-versiegelt; keine Klartext-Metadaten (M4) |
| Peer erzwingt schwachen Austausch | Protokollversion; alte Peers abgelehnt (M4) |
| Offline-Brute-Force App-PIN | HW-Zähler oder teurer Wrap (M2) |
| Optionaler Typ in Kontodaten | Ein Store pro Typ; der Konten-Store hält nie eine Karte, einen Seed oder einen Passkey (M7 Shipped; M5–M6 Planned) |
| Stilles Passkey-Signieren | Plattform-Geste pro Assertion (M7) |

**Akzeptiertes Restrisiko:** gleicher Nutzer beobachtet App während einer Krypto-Operation. Siehe [open-questions.md](../open-questions.md) §4.

---

## 5. Technologie-Stack

| Schicht | Wahl | Anmerkungen |
|-------|--------|-------|
| UI | Flutter / Dart | 13 Sprachen |
| Tresor-Verschlüsselung | AES-256-GCM | Pro Geheimnis |
| Datenbank | SQLCipher | Verschlüsselter relationaler Store |
| Passphrasen-KDF | Argon2id | Memory-hard; Parameter im Container |
| Post-Quanten-KEM | ML-KEM-768 | Ephemer pro Transfer-Session |
| Schlüsselverwahrung | OS-Keystore oder Chip | Nach Präsenz; M2 |
| Einmal-Codes | RFC 6238 | Algorithmen, Ziffern, Perioden |
| Scannen | QR | Pairing und Auth-Import |
| Entsperrung | In-App-Kauf | Einmalkauf |
| Crashes | Optionaler Dritt-Crash-Service, Opt-out | Kein Tresor, Geheimnisse, Clipboard |

---

## 6. Release-Zeitplan

| Release | Meilenstein | Status | Schlagzeile |
|---------|-----------|--------|----------|
| 2.0 – 2.1 | M0 | Shipped | App-Shell, lokaler Tresor, Store-Entsperrung |
| 2.2.0 | M1 | Shipped | Integrierter Authenticator |
| 2.2.2 | M1 | Shipped | Byte-Geheimnisse, Clipboard, Stabilität |
| 2.2.6 | M1 | Shipped | Produktumbenennung |
| 2.2.7 | M2 | Shipped | Chip-Schlüsselverwahrung, Präsenz |
| 2.2.8 | M3 | Shipped | Verschlüsselter relationaler Store |
| 2.3.0 | M4 | Shipped | Versiegeltes Backup, Einweg-Freigabe, PQ-Pairing |
| 2.4.0 | M7 | Shipped | Passkey-Speicher, Plattform-Authenticator, Import, Sync |
| 2.5.0 | M5, M6 | Planned | Account / Wallet / Securities, Bankkarten und Krypto-Backup-Datensätze |

---

## 7. Was jeder Meilenstein freischaltet

| Meilenstein | Nutzerergebnis | Architektonisches Ergebnis |
|-----------|--------------|----------------------|
| M0 | Lokaler Manager fünf Plattformen | Kategorien/Einträge, Verschlüsselung pro Geheimnis, Sperre |
| M1 | Auth-Codes in App; sichereres Kopieren | Separater Auth-Store; Byte-Geheimnisse |
| M2 | Gesten-Entsperrung; Chip-versiegelter Schlüssel | Verwahrungs-Schicht; Wrap; geschützte Session |
| M3 | Transaktionaler Tresor; expliziter Reset | Relationaler Store; verifizierte Migration |
| M4 | Passphrase-Backup; Einweg-Freigabe; LAN | Versiegelter Container; Transfer-Session |
| M5 | Karten im Wallet-Bereich | Stores pro Typ; additive Backup-Schlüssel |
| M6 | Krypto-Datensätze im Wallet | Nur-Speicher-Schema |
| M7 | Passkeys ohne Browser-Erweiterung | Plattform-Authenticator |

---

## 8. Nicht-Ziele (alle Meilensteine)

- Cloud-Sync, Server-Tresor, servergestützte Wiederherstellung.
- Tresor-Chiffre- oder Tresorschlüssel-Rotation als Feature.
- Karten, Krypto, Passkeys im Konten-Store.
- Live kompromittierten Prozess schlagen (Injektion während einer Krypto-Operation).
- Bluetooth-Transfer, Cloud-Relay, Multi-Empfänger-Freigabe.
- Vergessene Backup-Passphrase wiederherstellen.
- Implementierungs-IDs, Schemata, Wire-Formate hier veröffentlichen.

---

## 9. Wie man ein Meilenstein-Dokument hinzufügt oder ändert

1. **Snapshot** — Version, Status, Abhängigkeiten, Freischaltungen.
2. **Ziel** — Eigenschaft, die etabliert wird.
3. **Problem** — was der vorherige Zustand nicht garantierte.
4. **Design** — Modell und Garantien auf Fähigkeitsebene.
5. **Entscheidungen und verworfene Alternativen.**
6. **Komponenten** — Verantwortlichkeiten, keine Codestruktur.
7. **Security properties** — von außen prüfbar, Negativfälle.
8. **Risiken** — Restexposition und offene Punkte.
9. **Provenance** — eine Zeile, ausgeliefertes Verhalten, keine internen Artefakte.

Vor Detail das [Offenlegungsmodell](../documentation-set.md) anwenden. Test:

- *Was* garantiert oder *wie* gebaut? Nur Ersteres hier.
- Hilft, eine Build zu zielen? Auf Fähigkeitsebene verallgemeinern.
- Internes Artefakt oder Person? Entfernen.
- Parameter, Schema, Schlüsselname, Wire-Feld? Entfernen.
