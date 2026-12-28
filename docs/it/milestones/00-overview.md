# 00 — Panoramica milestone

**Prodotto:** Zafonyx Local
**Linea di release corrente:** 2.4.1
**Piattaforme:** Windows, macOS, iOS/iPadOS, Android (Linux Planned; nessun vault web)
**Modello:** Local-first. Il vault e la sua chiave restano sul dispositivo; nessun server detiene l’uno o l’altro.

Correlati: [cryptography](../cryptography.md) per la gerarchia chiavi completa,
[threat model](../threat-model.md) per copertura avversari e rischio residuo,
[data protection](../data-protection.md) per cosa può uscire dal dispositivo, e
[assurance](../assurance.md) per cosa è verificato.

---

## 1. Architettura in sintesi

```
┌───────────────────────────────────────────────────────────────┐
│ Interfaccia utente                                            │
│  schermata di blocco · voci vault · authenticator · securities│
│  wallet (planned) · trasferimento · impostazioni              │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│ Servizi applicativi                                           │
│  tipi di voce del vault · SSH agent · Password Autofill       │
│  record authenticator · record passkey                        │
│  record carte / crypto (planned) · store cifrato              │
│  contenitore di backup · sessione di trasferimento · clipboard│
│  security scoring · entitlement di acquisto                   │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│ Layer vault key — una interfaccia, backend per piattaforma    │
│  chip di sicurezza dispositivo · keystore OS · wrap PIN app   │
│                                                               │
│  wrap record · rilascio condizionato da presenza · sessione protetta │
└───────────────┬───────────────────────────────────────────────┘
                │
        vault key (32 byte)
        ├── cifratura autenticata per segreto
        └── derivazione chiave per scopo (es. chiave database)
```

**Gerarchia delle chiavi**

```
presenza utente (biometrica / gesto dispositivo)   o   PIN app
        │
        ▼
chiave di wrapping hardware o SO  →  vault key wrappata (wrap record)
        │
        ▼
vault key da 32 byte
        ├── cifratura autenticata: password, segreti authenticator, chiavi private
        │   passkey e SSH, segreti chiave API, chiavi private coppie di chiavi, backup
        └── chiavi derivate per scopo: database cifrato, copia locale Autofill (Apple)
```

La vault key è sempre 32 byte e il formato ciphertext non cambia. Ogni milestone cambia solo **dove
riposa la chiave** e **cosa protegge**.

---

## 2. Dipendenze milestone

```mermaid
graph LR
  M0[M0 Fondamenta] --> M1[M1 Vault sicuro per i segreti]
  M1 --> M2[M2 Radice di fiducia hardware]
  M1 --> M3[M3 Archivio dati cifrato]
  M2 --> M4[M4 Trasferimento zero-trust]
  M3 --> M4
  M4 --> M5[M5 Wallet: carte bancarie]
  M5 --> M6[M6 Wallet: criptovalute]
  M2 --> M7[M7 Passkey]
  M3 --> M7
  M4 --> M7
```

- M2 e M3 sono indipendenti ma alimentano entrambi M4.
- M4 richiede il layer wrapped-key per la database key e il database cifrato come target di merge transazionale.
- M7 è stata Shipped nella 2.4.0 e si basa sullo store cifrato e sul contenitore sigillato, non su M5.
- M5 / M6 restano additive: non devono riaprire decisioni storage o crypto di M1–M4.

---

## 3. Invarianti trasversali

| # | Invariante | Conseguenza |
|---|------------|-------------|
| 1 | La vault key non lascia il dispositivo e non è mai memorizzata unwrapped | Solo un wrap record su disco; la chiave live è una sessione nativa protetta, non un buffer long-lived a livello app |
| 2 | I segreti sono byte, non stringhe | Buffer cancellabili con un proprietario; il ciphertext può essere testo perché non richiede wipe |
| 3 | Ogni buffer segreto ha esattamente un proprietario | I helper borrow, i proprietari clear |
| 4 | Nessun segreto in log, crash report o output diagnostico | Token, PIN, password, seed authenticator, chiavi private, segreti API e pairing code grezzi esclusi |
| 5 | La riservatezza copre contenuto e metadata | Nomi categoria, titoli, note, host, endpoint, chiavi pubbliche e conteggi non devono trapelare nel corpo backup o trasferimento |
| 6 | Nessun downgrade silenzioso | I peer vecchi sono rifiutati anziché serviti un protocollo più debole |
| 7 | I tipi di record sono isolati | I tipi di voce del vault (login, chiave SSH, chiave API, coppia di chiavi) condividono lo store delle voci del vault ma mantengono i propri insiemi di campi; item authenticator, passkey, carte e backup crypto hanno ciascuno store e chiave backup propri |
| 8 | Local-first | Nessun relay cloud, chiave lato server, nessun sistema di account; sincronizzazione e condivisione sulla rete locale sono dispositivo-to-dispositivo |
| 9 | Il PIN di blocco dispositivo è una credenziale dispositivo | Mai trasmesso, mai chiave di trasferimento, mai in plaintext dove l’hardware può sigillare |
| 10 | La presenza utente è richiesta per rilasciare la chiave | Un processo background non può unwrap il vault leggendo un file |

---

## 4. Modello di minaccia

La colonna protezione descrive la release corrente. Dove una minaccia era coperta solo in parte in release precedenti, si nomina la milestone che l’ha chiusa; la natura del gap precedente non è descritta di proposito.

| Minaccia | Protezione |
|----------|------------|
| Disco rubato o cartella app-data copiata | Hardware wrap; una cartella copiata non si unwrap su piattaforma hardware-backed (M2) |
| Malware come utente loggato | Unwrap richiede gesto utente o PIN hardware, non lettura file (M2) |
| Crash dump o snapshot processo | Sessione nativa protetta e buffer cancellabili anziché chiave plaintext long-lived (M1, M2) |
| Osservatore LAN durante pairing o trasferimento | Handshake post-quantum; ogni corpo sigillato; il token non è trasmesso (M4) |
| File di backup rubato | Documento intero sigillato sotto chiave derivata da passphrase; nessun metadata in chiaro (M4) |
| Peer vecchio che forza scambio più debole | Versione protocollo esplicita; peer vecchi rifiutati; nessun fallback (M4) |
| Brute force offline del PIN app | Contatore hardware o wrap memory-hard (M2); rischio residuo solo su dispositivi senza hardware di sicurezza |
| Una voce o record non-login che trapela nei dati di login | I tipi di voce del vault mantengono insiemi di campi separati e solo le voci login sono offerte da Autofill e Quick Search; i record authenticator, passkey, carte e crypto hanno store propri (M7 Shipped; M5–M6 Planned) |
| Uso silenzioso di passkey o chiave SSH | Un gesto piattaforma è richiesto per ogni assertion passkey; la firma SSH chiede approvazione per richiesta (M7; 2.3.8) |
| Copia Password Autofill che resta su disco | La copia Autofill Apple è sigillata e cancellata al blocco o quando Autofill viene disattivato (2.3.4) |

**Rischio residuo accettato:** un processo che è già lo stesso utente e può osservare l’app durante un’operazione crittografica. L’hardware wrapping indurisce copie offline e memoria a riposo; non sconfigge l’iniezione di codice. Vedere [open-questions.md](../open-questions.md) §4 per l’estensione di ogni affermazione.

---

## 5. Stack tecnologico

| Layer | Scelta | Note |
|-------|--------|------|
| UI | Flutter / Dart | 13 lingue |
| Cifrario vault | AES-256-GCM | Cifratura autenticata per segreto |
| Database | SQLCipher | Store relazionale cifrato |
| KDF passphrase | Argon2id | Memory-hard; parametri viaggiano col contenitore |
| KEM post-quantum | ML-KEM-768 | Effimero per sessione di trasferimento |
| Custodia chiave | OS keystore o device security chip | Rilascio solo dopo presenza utente; vedere M2 |
| Tipi di voce del vault | Login, chiave SSH, chiave API, coppia di chiavi | Campi specifici per tipo; solo login offerte da Autofill e Quick Search (2.3.8) |
| SSH agent | macOS e Windows | Approvazione per richiesta; chiavi con ambito host; chiave di firma cancellata dalla memoria (2.3.8) |
| Password Autofill | Provider di sistema Apple e Android | Safari su Apple; Chrome testato e app associate su Android; Windows memorizza campi per una futura estensione e usa l’auto-type (2.3.4) |
| Clipboard | Cancellazione limitata per tipo e interruttore clipboard-off | Tipi di consegna armata su Windows senza scrivere nella clipboard (2.3.3) |
| Codici monouso | RFC 6238 | Algoritmi multipli, cifre e periodi |
| Scansione codici | QR | Pairing e import authenticator |
| Sblocco store | acquisto in-app di piattaforma | Gratuito con limiti; un acquisto una tantum sblocca conteggi e trasferimenti illimitati |
| Crash reporting | Servizio terzo opzionale, opt-out | Nessun contenuto vault, segreti o clipboard |

---

## 6. Cronologia delle release

| Release | Milestone | Status | Titolo |
|---------|-----------|--------|--------|
| 2.0 – 2.1 | M0 | Shipped | Guscio app, vault locale, sblocco store |
| 2.2.0 | M1 | Shipped | Authenticator integrato |
| 2.2.2 | M1 | Shipped | Segreti solo byte, clear clipboard, fix stabilità |
| 2.2.6 | M1 | Shipped | Rinomina prodotto |
| 2.2.7 | M2 | Shipped | Custodia chiave condizionata da presenza con chip di sicurezza |
| 2.2.8 | M3 | Shipped | Database relazionale cifrato |
| 2.3.0 | M4 | Shipped | Contenitore backup passphrase, condivisione unidirezionale, pairing post-quantum |
| 2.3.3 | — | Shipped | Consegna clipboard armata, durate clipboard limitate, interruttore clipboard-off |
| 2.3.4 | — | Shipped | Password Autofill su Apple e Android; gate di blocco di AutoFill |
| 2.3.8 | — | Shipped | Tipi di voce del vault (login, chiave SSH, chiave API, coppia di chiavi); SSH agent su macOS e Windows |
| 2.4.0 | M7 | Shipped | Storage passkey, authenticator di piattaforma, import, sync |
| 2.4.1 | — | Shipped | Linea di release corrente |
| 2.5.0 | M5, M6 | Planned | Account / Wallet / Securities, carte bancarie e record backup criptovalute |

---

## 7. Cosa sblocca ogni milestone

| Milestone | Risultato visibile all’utente | Risultato architetturale |
|-----------|-------------------------------|--------------------------|
| M0 | Vault locale su quattro piattaforme | Modello categoria/voce, cifratura per segreto, lock screen |
| M1 | Codici authenticator nell’app; copy e input più sicuri | Store authenticator separato; gestione segreti a livello byte |
| M2 | Sblocco con gesto dispositivo; chiave sigillata nel chip | Layer custody chiavi; wrap record; sessione protetta |
| M3 | Vault transazionale più veloce; reset esplicito anziché corruzione | Store relazionale; migrazione verificata dal vecchio formato |
| M4 | Backup protetto da passphrase; condivisione unidirezionale; trasferimento LAN sicuro | Un contenitore sigillato; sessione trasferimento autenticata |
| M5 | Carte bancarie in sezione Wallet separata | Store per tipo record; chiavi backup additive |
| M6 | Record backup crypto in Wallet | Schema crypto solo storage |
| M7 | Passkey senza estensione browser | Integrazione authenticator di piattaforma |

Capacità post-milestone distribuite sulla stessa architettura:

- **2.3.3–2.3.4** — consegna clipboard armata e durate clipboard limitate; Password Autofill su Apple
  e Android.
- **2.3.8** — tipi di voce del vault (login, chiave SSH, chiave API, coppia di chiavi) e SSH agent
  su macOS e Windows.
- **2.4.0–2.4.1** — passkey (M7) e la linea di release corrente.

---

## 8. Non-goals su tutte le milestone

- Cloud sync, un vault cloud, un sistema di account del vendor o recovery account assistita da server.
- Cambiare il formato cipher del vault o ruotare la vault key come parte di una feature.
- Memorizzare carte, backup crypto o passkey dentro lo store delle voci di login.
- Sconfiggere un processo live completamente compromesso (injection, hooking durante operazione crypto).
- Trasferimento Bluetooth, relay cloud o condivisione multi-ricevente.
- Recuperare una passphrase di backup dimenticata o una chiave persa legata all’hardware senza un
  backup o un altro dispositivo sincronizzato.
- Pubblicare identificatori implementativi, schemi o layout wire in questi documenti.

---

## 9. Come aggiungere o modificare un documento milestone

1. **Snapshot** — release, status, dipendenze, cosa sblocca.
2. **Obiettivo** — la proprietà che la milestone stabilisce.
3. **Problema** — cosa lo stato precedente non poteva garantire, senza dettaglio sfruttabile.
4. **Design** — modello e garanzie a livello di capacità, non implementazione.
5. **Decisioni e alternative rifiutate** — perché questo design e cosa non è stato costruito di proposito.
6. **Componenti** — responsabilità, non struttura codice.
7. **Security properties** — affermazioni verificabili dall’esterno, casi negativi inclusi.
8. **Rischi** — esposizione residua e voci aperte.
9. **Provenance** — una riga che dice che la sintesi deriva dal comportamento Shipped, senza citare artefatti interni.

Prima di aggiungere dettaglio, applicare il [disclosure model](../documentation-set.md#modello-di-disclosure). Il test per ogni frase:

- Descrive *cosa è garantito* o *come è costruito*? Qui appartiene solo il primo.
- Permetterebbe di mirare una build piattaforma specifica? Se sì, generalizzare al tier di capacità.
- Identifica progetto, documento o persona interni? Rimuoverlo.
- È valore parametro, schema, nome chiave o campo wire? Rimuoverlo.
