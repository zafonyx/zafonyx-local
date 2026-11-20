# M6 — Wallet: Kryptowährung

| | |
|---|---|
| **Release** | 2.5.0 |
| **Status** | Planned — Datensatzform in 2.4.0-Design festgelegt |
| **Depends on** | M5 (Wallet page, store per type) |
| **Unlocks** | — |
| **Theme** | Krypto-Backups speichern ohne Krypto-Wallet zu werden |

---

## 1. Ziel

Wallet-Recovery-Material im lokalen Tresor halten, dedizierter Datensatztyp:

- Netzwerke (Bitcoin, Ethereum, BNB chain, Tron, Solana, XRP, Litecoin, Dogecoin, other).
- Öffentliche Felder ohne Secret-Reveal lesbar; Secrets (Recovery words, passphrase, private key, xpub) verschlüsselt.
- Keine On-Chain-Interaktion: kein Saldo, Senden, Netzwerk, Derivation.

Speicher und lesbare Recovery, kein Wallet-App-Ersatz.

---

## 2. Problem

Weder Konto noch Karte: Seed phrase, mehrere Netzwerke, öffentliche vs. geheime Felder. M5 verworf gemischte Wallet-Liste aus denselben Gründen wie Karten.

---

## 3. Design

### 3.1 Record type

Eigene flache Liste, eigener Backup-Key, Merge nach Karten, 2.4.0-Builds ignorieren Krypto-Liste.

### 3.2 Fields

ID, network, asset, label, email, address, memo, derivation path, timestamp; secrets: recovery words, passphrase, private key, xpub — **ciphertext**. Mindestens ein Secret erforderlich.

### 3.3 Networks

Tabelle typischen Materials pro Netzwerk; Adressform = nicht blockierende Warnung; BNB = BNB chain, kein Exchange-Login (bleibt Konten).

### 3.4 Encryption

Gleicher Service wie Passwörter/Karten; keine Secret-Logs; All-or-nothing-Restore pro Liste.

### 3.5 Wallet UI

Krypto-Section auf Wallet-Seite; Editor pro Netzwerk; Secret-Felder maskiert.

---

## 4. Decisions and rejected alternatives

Separater Store; kein On-Chain-Asset-Speicher.

---

## 5. Components

Krypto-Record-Service, Wallet UI, Backup.

---

## 6. Security properties

- [ ] Krypto-Secrets ciphertext; Adresse sichtbar ohne Secret-Reveal.
- [ ] (Planned)

---

## 7. Risks and open items

Nutzer verwechselt Speicher mit aktivem Wallet — UI-Labels.

---

## Provenance

Planned 2.5.0-Design. Schema-Details zurückgehalten.