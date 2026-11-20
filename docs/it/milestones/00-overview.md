# 00 — Panoramica milestone

**Product:** Zafonyx Local
**Current release line:** 2.3.0
**Platforms:** Windows, macOS, iOS, Android (Linux Planned; web non supportato)
**Model:** Local-first. Il vault e la sua chiave restano sul dispositivo; nessun server detiene l’uno o l’altro.

Correlati: [cryptography](../cryptography.md) per la gerarchia chiavi completa,
[threat model](../threat-model.md) per copertura avversari e rischio residuo,
[data protection](../data-protection.md) per cosa può uscire dal dispositivo, e
[assurance](../assurance.md) per cosa è verificato.

---

## 1. Architettura in sintesi

```
┌───────────────────────────────────────────────────────────────┐
│ User interface                                                │
│  lock screen · accounts · authenticator · securities          │
│  wallet (planned) · transfer · settings                       │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│ Application services                                          │
│  account records · authenticator records                     │
│  card / crypto records (planned) · encrypted store            │
│  backup container · transfer session · clipboard              │
│  security scoring · purchase entitlement                      │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│ Vault key layer — one interface, per-platform backends        │
│  device security chip · OS keystore · application PIN wrap    │
│                                                               │
│  wrap record · presence-gated release · protected session      │
└───────────────┬───────────────────────────────────────────────┘
                │
        vault key (32 bytes)
        ├── authenticated encryption per secret
        └── key derivation per purpose (e.g. database key)
```

**Key hierarchy**

```
user presence (biometric / device gesture)   or   app PIN
        │
        ▼
hardware or OS wrapping key  →  wrapped vault key (wrap record)
        │
        ▼
32-byte vault key
        ├── authenticated encryption: passwords, authenticator secrets, backups
        └── purpose-derived key: encrypted database
```

La vault key è sempre 32 byte e il formato ciphertext non cambia. Ogni milestone cambia solo **dove
riposa la chiave** e **cosa protegge**.

---

## 2. Dipendenze milestone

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

- M2 e M3 sono indipendenti ma alimentano entrambi M4.
- M4 richiede il layer wrapped-key per la database key e il database cifrato come target di merge transazionale.
- M5 / M6 / M7 sono additivi: non devono riaprire decisioni storage o crypto di M1–M4.

---

## 3. Cross-cutting invariants

| # | Invariant | Consequence |
|---|-----------|-------------|
| 1 | La vault key non lascia il dispositivo e non è mai memorizzata unwrapped | Solo un wrap record su disco; la chiave live è una sessione nativa protetta, non un buffer long-lived a livello app |
| 2 | I segreti sono byte, non stringhe | Buffer cancellabili con un proprietario; il ciphertext può essere testo perché non richiede wipe |
| 3 | Ogni buffer segreto ha esattamente un proprietario | I helper borrow, i proprietari clear |
| 4 | Nessun segreto in log, crash report o output diagnostico | Token, PIN, password, seed authenticator e pairing code grezzi esclusi |
| 5 | La riservatezza copre contenuto e metadata | Nomi categoria, titoli, note e conteggi non devono trapelare nel corpo backup o trasferimento |
| 6 | Nessun downgrade silenzioso | I peer vecchi sono rifiutati anziché serviti un protocollo più debole |
| 7 | Uno schema per tipo di record | Account, item authenticator, carte e backup crypto hanno ciascuno store e chiave backup propri |
| 8 | Local-first | Nessun relay cloud, chiave lato server, account richiesto per funzione vault |
| 9 | Il PIN di blocco dispositivo è una credenziale dispositivo | Mai trasmesso, mai chiave di trasferimento, mai in plaintext dove l’hardware può sigillare |
| 10 | La presenza utente è richiesta per rilasciare la chiave | Un processo background non può unwrap il vault leggendo un file |

---

## 4. Threat model

La colonna protezione descrive la release corrente. Dove una minaccia era coperta solo in parte in release precedenti, si nomina la milestone che l’ha chiusa; la natura del gap precedente non è descritta di proposito.

| Threat | Protection |
|--------|------------|
| Disco rubato o cartella app-data copiata | Hardware wrap; una cartella copiata non si unwrap su piattaforma hardware-backed (M2) |
| Malware come utente loggato | Unwrap richiede gesto utente o PIN hardware, non lettura file (M2) |
| Crash dump o snapshot processo | Sessione nativa protetta e buffer cancellabili anziché chiave plaintext long-lived (M1, M2) |
| Osservatore LAN durante pairing o trasferimento | Handshake post-quantum; ogni corpo sigillato; il token non è trasmesso (M4) |
| File di backup rubato | Documento intero sigillato sotto chiave derivata da passphrase; nessun metadata in chiaro (M4) |
| Peer vecchio che forza scambio più debole | Versione protocollo esplicita; peer vecchi rifiutati; nessun fallback (M4) |
| Brute force offline del PIN app | Contatore hardware o wrap memory-hard (M2); rischio residuo solo su dispositivi senza hardware di sicurezza |
| Tipo di record opzionale che trapeli nei dati account | Uno store per tipo; l’account store non contiene mai carta, seed o passkey (M5–M7) |
| Uso silenzioso di passkey | Un gesto piattaforma è richiesto per ogni assertion (M7) |

**Accepted residual risk:** un processo che è già lo stesso utente e può osservare l’app durante un’operazione crittografica. L’hardware wrapping indurisce copie offline e memoria a riposo; non sconfigge l’iniezione di codice. Vedere [open-questions.md](../open-questions.md) §4 per l’estensione di ogni affermazione.

---

## 5. Technology stack

| Layer | Choice | Notes |
|-------|--------|-------|
| UI | Flutter / Dart | 13 locale |
| Vault cipher | AES-256-GCM | Cifratura autenticata per segreto |
| Database | SQLCipher | Store relazionale cifrato |
| Passphrase KDF | Argon2id | Memory-hard; parametri viaggiano col contenitore |
| Post-quantum KEM | ML-KEM-768 | Effimero per sessione di trasferimento |
| Key custody | OS keystore o device security chip | Rilascio solo dopo presenza utente; vedere M2 |
| One-time codes | RFC 6238 | Algoritmi multipli, cifre e periodi |
| Code scanning | QR | Pairing e import authenticator |
| Store unlock | Platform in-app purchase | Sblocco una tantum |
| Crash reporting | Servizio terzo opzionale, opt-out | Nessun contenuto vault, segreti o clipboard |

---

## 6. Release timeline

| Release | Milestone | Status | Headline |
|---------|-----------|--------|----------|
| 2.0 – 2.1 | M0 | Shipped | App shell, vault locale, store unlock |
| 2.2.0 | M1 | Shipped | Authenticator integrato |
| 2.2.2 | M1 | Shipped | Segreti solo byte, clear clipboard, fix stabilità |
| 2.2.6 | M1 | Shipped | Rinomina prodotto |
| 2.2.7 | M2 | Shipped | Custodia chiave gated da presenza con chip di sicurezza |
| 2.2.8 | M3 | Shipped | Database relazionale cifrato |
| 2.3.0 | M4 | Shipped | Contenitore backup passphrase, condivisione unidirezionale, pairing post-quantum |
| 2.4.0 | M5 | Planned | Account / Wallet / Securities, carte bancarie |
| 2.5.0 | M6 | Planned | Record backup criptovalute |
| 2.6.0 | M7 | Planned | Passkeys |

---

## 7. Cosa sblocca ogni milestone

| Milestone | User-visible outcome | Architectural outcome |
|-----------|----------------------|-----------------------|
| M0 | Password manager locale su quattro piattaforme | Modello categoria/voce, cifratura per segreto, lock screen |
| M1 | Codici authenticator nell’app; copy e input più sicuri | Store authenticator separato; gestione segreti a livello byte |
| M2 | Sblocco con gesto dispositivo; chiave sigillata nel chip | Layer custody chiavi; wrap record; sessione protetta |
| M3 | Vault transazionale più veloce; reset esplicito anziché corruzione | Store relazionale; migrazione verificata dal vecchio formato |
| M4 | Backup protetto da passphrase; condivisione unidirezionale; trasferimento LAN sicuro | Un contenitore sigillato; sessione trasferimento autenticata |
| M5 | Carte bancarie in sezione Wallet separata | Store per tipo record; chiavi backup additive |
| M6 | Record backup crypto in Wallet | Schema crypto solo storage |
| M7 | Passkey senza estensione browser | Integrazione authenticator di piattaforma |

---

## 8. Non-goals su tutte le milestone

- Cloud sync, vault lato server o recovery account assistita da server.
- Cambiare il formato cipher del vault o ruotare la vault key come parte di una feature.
- Memorizzare carte, backup crypto o passkey dentro l’account store.
- Sconfiggere un processo live completamente compromesso (injection, hooking durante operazione crypto).
- Trasferimento Bluetooth, relay cloud o condivisione multi-ricevente.
- Recuperare una passphrase di backup dimenticata.
- Pubblicare identificatori implementativi, schemi o layout wire in questi documenti.

---

## 9. Come aggiungere o modificare un documento milestone

1. **Snapshot** — release, status, dipendenze, cosa sblocca.
2. **Goal** — la proprietà che la milestone stabilisce.
3. **Problem** — cosa lo stato precedente non poteva garantire, senza dettaglio sfruttabile.
4. **Design** — modello e garanzie a livello di capacità, non implementazione.
5. **Decisions and rejected alternatives** — perché questo design e cosa non è stato costruito di proposito.
6. **Components** — responsabilità, non struttura codice.
7. **Security properties** — affermazioni verificabili dall’esterno, casi negativi inclusi.
8. **Risks** — esposizione residua e voci aperte.
9. **Provenance** — una riga che dice che la sintesi deriva dal comportamento Shipped, senza citare artefatti interni.

Prima di aggiungere dettaglio, applicare il [disclosure model](../documentation-set.md#modello-di-disclosure). Il test per ogni frase:

- Descrive *cosa è garantito* o *come è costruito*? Qui appartiene solo il primo.
- Permetterebbe di mirare una build piattaforma specifica? Se sì, generalizzare al tier di capacità.
- Identifica progetto, documento o persona interni? Rimuoverlo.
- È valore parametro, schema, nome chiave o campo wire? Rimuoverlo.