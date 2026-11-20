# M7 — Passkeys

| | |
|---|---|
| **Release** | 2.6.0 |
| **Status** | Planned — roadmap only, no implementation |
| **Depends on** | M2 (hardware presence), M4 (sealed backup and merge), M5 (per-record store pattern) |
| **Unlocks** | — |
| **Theme** | Memorizzare credenziali WebAuthn e agire come platform authenticator |

---

## 1. Goal

Memorizzare passkey nel vault ed esporre Zafonyx Local come platform authenticator, così browser o app native possono creare e usare una passkey senza estensione browser.

Il successo significa: un utente registra una passkey su un sito, il sistema operativo instrada la richiesta a Zafonyx Local, la credenziale è creata o un’assertion è firmata dal vault cifrato, e il risultato torna alla relying party.

---

## 2. Problem

Il vault memorizza password e codici authenticator ma non credenziali WebAuthn. Man mano che i servizi passano alle passkey, un password manager che non ne tiene una diventa registro parziale degli account utente.

Una passkey non è password né seed authenticator:

| Property | Password / one-time code | Passkey |
|----------|--------------------------|---------|
| Secret | Segreto simmetrico o seed | Chiave privata asimmetrica |
| Verification | Il server confronta o deriva un codice | La relying party verifica firma su challenge |
| Identity | Servizio più username | Relying-party identifier più credential e user handle |
| Counter | Nessuno | Signature counter opzionale |
| User presence | Sblocco app | Gesto piattaforma al momento assertion |

Le passkey richiedono anche integrazione con il sistema operativo. Un’implementazione solo Flutter non può essere platform authenticator da sola.

---

## 3. Design

### 3.1 Foundation (done in earlier milestones)

- App Flutter multipiattaforma con vault locale cifrato.
- Vault key hardware-wrapped, rilasciata da gesto utente (M2).
- Store relazionale cifrato (M3).
- Contenitore backup sigillato e trasferimento locale autenticato (M4).

### 3.2 Credential storage

Record concettuale:

Un record credenziale tiene public credential identifier, relying-party identifier, user handle,
public key, private key, signature counter opzionale, transport che la credenziale supporta, label
display e timestamp creato e aggiornato.

Solo la **private key è ciphertext**, decifrata durante la firma e subito azzerata. Public key e
credential identifier non sono segreti; relying-party identifier, user handle e counter sono metadati
riservati.

Regole chiave:

- La private key non è mai memorizzata in plaintext ed è azzerata subito dopo la firma.
- Public key e credential identifier non sono segreti.
- Relying-party identifier e user handle sono richiesti per abbinare un’assertion al servizio e account giusti.
- Il signature counter è preservato attraverso backup e merge.

**Il posizionamento storage è una decisione aperta.** Una proposta iniziale attaccava una passkey a una voce account. Ciò confligge con l’invariante one-record-type-per-store che authenticator, carte e crypto seguono. La forma raccomandata è store passkey separato e lista passkey nel payload backup, con link opzionale non segreto a voce account. Qualsiasi scelta va chiusa prima dell’implementazione; vedi [open-questions.md](../open-questions.md).

### 3.3 Platform authenticator

| Platform | Approach |
|----------|----------|
| Windows | Registrarsi come OS passkey provider così prompt di sistema e browser possono instradare all’app |
| macOS | Fornire integrazione system credential-provider |
| Linux (planned) | Nessun provider passkey OS uniforme oggi; fuori ambito 2.6.0 |
| iOS / Android | Decisione ambito in sospeso — vedi [open-questions.md](../open-questions.md) |

**Standards work:** WebAuthn Level 2 o successivo, encoding chiave COSE, CBOR e suite firma ES256/EdDSA, usando librerie mantenute anziché primitive scritte a mano.

**Flow:**

```
browser / app → OS WebAuthn UI → Zafonyx Local credential provider
  create: validate relying-party identifier → generate a key pair
          → store the encrypted private key → return attestation
  get:    match credential and relying-party identifier
          → require user presence → sign the challenge → return assertion
```

Il gesto OS è il controllo user-presence. Un platform authenticator non deve firmare in silenzio.

### 3.4 Local authentication (mostly done)

| Method | Status |
|--------|--------|
| App PIN | Done |
| Device biometrics | Done |
| Hardware security key come metodo unlock | Opzionale, non richiesto |

### 3.5 Transfer

Le passkey devono viaggiare nello stesso contenitore backup sigillato di account e authenticator, ri-cifrate sotto la chiave destinazione. Il pattern merge è quello che M4 ha stabilito: stesso identificatore, vince il timestamp più recente.

### 3.6 Local daemon and browser extension (optional, last)

Solo se l’authenticator di sistema risultasse insufficiente per un browser o SO supportato si considererebbe
un bridge locale, con estensione browser companion. Aggiungerebbe superficie attacco rete locale e
manutenzione per browser, quindi è differito finché il platform authenticator non è Shipped e la lacuna
è reale. Nessun bridge è progettato o schedulato.

---

## 4. Decisions and rejected alternatives

| Decision | Why |
|----------|-----|
| Platform authenticator di sistema, non extension-first | Esperienza nativa, nessuna install per browser, presenza mediata dal SO |
| Private key cifrata sotto vault key | Stesso modello a riposo di password e seed authenticator |
| Firma solo dopo gesto OS | Un platform authenticator non deve assertare senza presenza utente |
| Estensione browser differita | Il daemon è fallback, non l’architettura |
| Le passkey viaggiano nel contenitore sigillato esistente | Nessun transport nuovo; re-encrypt per identificatore |

Rifiutato: prodotto solo estensione, private key plaintext, firma senza presenza utente e servizio cloud sync passkey separato.

**Open:** se le passkey vivono in store separato o embedded su voce account, e quali piattaforme sono in ambito per 2.6.0.

---

## 5. Components

| Responsibility | Role |
|---------------|------|
| Passkey records | Campi, chiavi di match, merge, lista backup |
| Encrypted store integration | Nuovo record set e upgrade schema |
| WebAuthn engine | Gestione challenge, encoding, costruzione assertion |
| Platform providers | Registrazione OS e bridge nell’app, per piattaforma |
| Backup and transfer | Lista passkey opzionale, re-encryption al restore |
| UI | Lista passkey, dettaglio, affordance link account |

---

## 6. Security properties

- [ ] Una passkey può essere creata da browser o app nativa tramite prompt OS, con l’app come provider.
- [ ] La private key è ciphertext a riposo e plaintext solo durante la firma.
- [ ] Un’assertion richiede gesto user-presence; nessun percorso di firma silenziosa.
- [ ] Match relying-party e user-handle impediscono uso credenziale per altro servizio.
- [ ] Il signature counter si aggiorna dopo assertion e sopravvive a backup e merge.
- [ ] Una passkey fa round-trip nel contenitore backup sigillato e trasferimento locale con re-encryption.
- [ ] Ogni piattaforma supportata documenta il proprio percorso provider; una piattaforma non supportata mostra stato chiaro invece di fallire opacamente.
- [ ] Nessuna estensione browser è richiesta per il percorso primario.

---

## 7. Risks and open items

| Risk | Mitigation |
|------|------------|
| Le API OS authenticator differiscono e possono richiedere registrazione o firma privilegiate | Prototipare presto i percorsi Windows e macOS; mantenere stretta l’interfaccia verso l’app |
| Linux non ha API platform-authenticator uniforme | Limitare 2.6.0 a Windows e macOS; rivedere Linux quando la piattaforma è Shipped |
| Attestation e validazione relying-party sono facili da sbagliare | Preferire API piattaforma; testare con servizi reali |
| Le passkey sono alto valore e difficili da backupare | Includerle nel backup sigillato e trasferimento dal giorno uno |
| Store separato vs record embedded | Decidere prima del lavoro schema; il resto dell’architettura favorisce store separato |
| La firma richiede vault sbloccato | Definire flusso unlock e presenza; non tenere mai vault key in buffer plaintext di lunga durata |
| Lacune copertura browser | Daemon ed estensione sono fallback, non il piano |

---

## 8. Provenance

Riassume l’ambito 2.6.0 come Planned; nessuna parte è implementata. Superfici API piattaforma, bundle identifier e ubicazioni sorgente sono trattenuti sotto il disclosure model nell’[index](../documentation-set.md).