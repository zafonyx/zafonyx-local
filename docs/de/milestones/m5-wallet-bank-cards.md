# M5 — Wallet: Bankkarten

| | |
|---|---|
| **Release** | 2.4.0 |
| **Status** | Planned — vollständiges Design, Implementierung nicht gestartet |
| **Depends on** | M3 (per-record storage), M4 (backup key model) |
| **Unlocks** | M6 (crypto records on same page) |
| **Theme** | Tresor nach Datensatztyp trennen statt „kinds“ zu Konten hinzuzufügen |

---

## 1. Ziel

Karten eigene Section, Typ, Store und Backup-Key geben; Konten-Store nur Konten. Generator und Security-Score zu **Securities** zusammenführen.

Eine Karte ist kein Konto (Nummer, Name, Ablauf, CVV, PIN); sie in eine Kontenzeile zu legen verfälscht Load, Suche, Score und Merge.

---

## 2. Problem

Tresor = Karte von Login-Kategorien. Karten hinzuzufügen würde kind + Kartenspalten überall erzwingen. Drei Ansätze:

| Approach | Verdict |
|----------|---------|
| **A — kinds im Konten-Store** | Verworfen. Alles kind-aware; Nummern neben Passwörtern |
| **B — geteilte Wallet-Liste + type** | Verworfen. Zwei Schemata, verknüpfte Import-Fehler, Releases tolerieren nicht editierbare Zeilen |
| **C — ein Store pro Typ** | Gewählt. Konten, Auth, Karten, Krypto: je Schema und Backup-Key |

C erweitert den bestehenden Auth-Store.

---

## 3. Design

### 3.1 Navigation and information architecture

Account (ehem. Vault), Wallet (Karten 2.4.0), Securities (Generator + Health), Auth (Desktop-Sidebar), Transfer, Settings, Profile. Mobile Tab Bar: Account, Wallet, Securities, Transfer, Settings.

### 3.2 Account store unchanged

Login-Kategorien-Karte unverändert: kein kind, keine Karten/Krypto-Felder am Konto. Security Score und Passwort-Zähler nur Konten-Store. Stabile Konto-ID außerhalb 2.4.0-Scope.

### 3.3 Bank card records

Flache Kartenliste: Label, Name, Brand, Nummer, letzte vier, Ablauf, CVV, optionale PIN, Notizen. **Nummer, CVV, PIN = ciphertext**; Rest = vertrauliche Metadaten. Längenvalidierung; Checksum-Warnung. Kopie über Clipboard-Service. Kein Auth-Link, kein Issuer-Scan.

### 3.4 Encryption

Gleicher Tresorschlüssel und Crypto-Service wie Passwörter; Clear nach Nutzung; Restore-Fehler = Listenfehler, kein Teilwrite.

### 3.5 Backup and transfer

Kartenliste optional in Backup-Payload; eigener Key; Merge nach Konten und Auth; ignoriert auf älteren Builds.

---

## 4. Decisions and rejected alternatives

Separater Store (C), nicht kind (A), nicht gemischte Liste (B).

---

## 5. Components

Account UI, Wallet-Karten, Securities, Kartenservice, Backup-Integration.

---

## 6. Security properties

- [ ] Karten nicht im Konten-Store; Score unverändert durch Karten.
- [ ] Nummer, CVV, PIN ciphertext; Metadaten vertraulich.
- [ ] Restore re-encryptet oder scheitert ganz pro Liste.
- [ ] (Planned bis Release)

---

## 7. Risks and open items

Neue Wallet-UX; keine stabile Konto-ID für Kartenlinks (Q5 open questions).

---

## Provenance

Planned 2.4.0-Design; hängt von M3/M4 ab. Schemata unter [Offenlegungsmodell](../documentation-set.md) zurückgehalten.