# M6 — Wallet: cryptocurrency

| | |
|---|---|
| **Release** | 2.5.0 |
| **Status** | Planned — record shape fixed in the 2.4.0 design so it is not reopened |
| **Depends on** | M5 (Wallet page, per-record store pattern) |
| **Unlocks** | — |
| **Theme** | Memorizzare backup crypto senza diventare un crypto wallet |

---

## 1. Goal

Permettere di tenere il materiale di recovery di un wallet crypto nello stesso vault locale, come tipo record proprio:

- Record network-aware (Bitcoin, Ethereum, BNB chain, Tron, Solana, XRP, Litecoin, Dogecoin, other).
- Campi pubblici (email, address, memo, derivation path) leggibili senza step reveal.
- Campi segreti (recovery words, extra passphrase, private key, extended public key) cifrati con vault key.
- Nessuna interazione chain: niente balance, send, receive, chiamate rete, key generation o address derivation.

Lo scopo è storage sicuro e recovery leggibile, non sostituire un’app wallet.

---

## 2. Problem

Il materiale di recovery crypto non si adatta né a account né a carta bancaria:

- Una recovery phrase o private key non è una password, e il record non ha username o URL.
- I wallet coprono reti diverse con forme backup diverse.
- Le informazioni pubbliche devono essere leggibili; il materiale di recovery non deve mai essere mostrato di default.
- Mettere questi campi nello store account renderebbe ogni percorso account network-aware e rischierebbe di esporre una seed phrase tramite search o backup account.

M5 ha rifiutato una lista wallet condivisa con campo tipo per lo stesso motivo delle carte: due schema in una lista falliscono insieme e costringono ogni release a tollerare righe non editabili.

---

## 3. Design

### 3.1 Record type

| Item | Value |
|------|-------|
| Storage | Lista record piatta propria, stesso stile di authenticator e carte |
| Backup key | Lista opzionale propria nel payload backup |
| Merge | Re-encrypt per identificatore, dopo le carte |
| Compatibility | Build 2.4.0 ignora la lista crypto; build 2.5.0 la merge; lista vuota omessa |

### 3.2 Fields

Un record crypto ha identificatore proprio, network, nome asset opzionale, label display, email opzionale, indirizzo pubblico, memo o destination tag opzionale, derivation path opzionale e ora ultimo aggiornamento — più fino a quattro campi segreti.

**Recovery words, extra passphrase, private key ed extended public key sono ciphertext.** Ogni altro campo è metadato riservato. Almeno uno tra recovery words, private key o extended public key è richiesto.

Email, address, memo e derivation path sono mostrati senza reveal. Recovery words, extra passphrase, private key ed extended public key sono mascherati fino a reveal.

### 3.3 Networks

| Network | Typical backup material |
|---------|-------------------------|
| Bitcoin | address, word list, passphrase opzionale, private key, extended public key, derivation path |
| Ethereum | address, word list, passphrase opzionale, private key o keystore export; nome asset opzionale |
| BNB chain | address, word list, private key, memo opzionale; nome asset opzionale |
| Tron | address, word list o private key; nome asset opzionale |
| Solana | address base58, word list o private key |
| XRP | address più destination tag |
| Litecoin | backup in forma Bitcoin |
| Dogecoin | address, word list o private key |
| Other | nome fornito dall’utente, con i campi che l’utente fornisce |

Campi comuni per ogni network: network, label, email, address, recovery words, private key.

Se un record ripristinato ha un campo che l’editor nasconde normalmente, mostrare il campo comunque così il valore non resta intrappolato.

La forma dell’indirizzo è **avviso non bloccante**; il salvataggio non è mai rifiutato. Ogni network supportato ha un hint forma leggero (prefisso o famiglia lunghezza); «other» non ha controllo.

La voce BNB indica un wallet BNB chain, non login exchange, API key o API secret. Le credenziali exchange restano account.

### 3.4 Encryption

- Riusa vault key e lo stesso authenticated-encryption service di password, authenticator e carte, per i quattro campi segreti.
- Decrypt solo per reveal, edit, copy o re-encrypt al restore.
- Azzera byte decifrati dopo l’uso.
- Non loggare recovery words, extra passphrase, private key o extended public key.
- Al restore, ri-cifra ogni segreto presente con chiave locale. Un segreto fallito fallisce quella lista; non scrivere mai lista crypto parziale.
- Al load, non sostituire un segreto fallito con vuoto; mostrarlo illeggibile.
- Segreti opzionali vuoti omessi, non memorizzati come ciphertext vuoto.

### 3.5 Wallet UI

La pagina Wallet guadagna controllo **Bank cards | Crypto**. Il cambio non modifica l’altro store.

- Aggiungere un record crypto parte da network picker; l’editor mostra poi i campi per quella network.
- Riga lista: nome network, label, email, indirizzo troncato e memo se impostato.
- Search filtra network, nome asset, label, email, address e memo; non decifra segreti.
- Copia address e memo dalla riga; copia campi segreti solo dall’editor revealed, via clipboard service.
- Label suggerita se vuota: nome network più indirizzo troncato.
- Eliminare un record crypto lo rimuove solo; non tocca carte, account o authenticator.

### 3.6 Merge behaviour

- Stesso identificatore: vince il timestamp più recente.
- Identificatore sconosciuto: append.
- Mai match per label o address.
- Preserva campi sconosciuti su record così un campo più nuovo non è strappato da save più vecchio.
- Ordine restore: account, authenticator, carte, record crypto.

---

## 4. Decisions and rejected alternatives

| Decision | Why |
|----------|-----|
| Store crypto separato | Un schema, un dominio failure, merge e backup key indipendenti |
| Separato dallo store carte | Sensibilità diversa e flusso edit diverso |
| Network è valore memorizzato, non label libera | Bitcoin, Ethereum e BNB devono essere tipi reali che l’UI rende correttamente |
| Campi pubblici plaintext, segreti cifrati | Address e memo devono essere leggibili; recovery non deve esserlo |
| Solo storage | Feature chain aggiungerebbero chiamate rete, derivation e superficie attacco molto più ampia |
| Derivation path ed extended public key come testo | L’utente incolla un backup; l’app non calcola né valida un wallet |
| Disaccordo address è avviso | Un address valido ma insolito non deve essere bloccato |

Rifiutato: kind account, lista wallet condivisa, generazione seed, display balance, send e receive, QR pagamento, lookup name-service, RPC di rete, validazione wordlist e calcolo address da materiale memorizzato.

---

## 5. Components

| Responsibility | Role |
|---------------|------|
| Crypto records | Campi, metadata network, avvisi validation |
| Crypto store | Load, save, export, re-encryption al restore, merge per identificatore |
| Backup integration | Lista crypto opzionale dopo carte |
| Wallet UI | Switch Bank cards / Crypto, network picker, editor, reveal e copy |
| Localization | Nomi network ed etichette campo in ogni lingua supportata |

---

## 6. Security properties

- [ ] I record crypto vivono in record set proprio, non nella lista carte né nello store account.
- [ ] Record Bitcoin, Ethereum e BNB si salvano con network impostato e mostrano quella network.
- [ ] Recovery words, extra passphrase, private key ed extended public key sono ciphertext a riposo.
- [ ] Email, address, memo e derivation path sono mostrati come plaintext.
- [ ] Almeno uno tra recovery words, private key o extended public key è richiesto.
- [ ] L’app non genera chiavi, non deriva address né mostra balance.
- [ ] Backup e transfer portano la lista crypto e ri-cifrano quei segreti.
- [ ] Una build precedente a Wallet ignora la lista crypto senza corrompere i propri record.
- [ ] Eliminare un record crypto non tocca carte, account o authenticator.
- [ ] Search non decifra mai un campo segreto.

---

## 7. Risks and open items

| Risk | Mitigation |
|------|------------|
| Recovery phrase o private key è il segreto dal valore più alto nell’app | Cifra a riposo, maschera by default, reveal on demand, mai log, wipe buffer |
| Segreti ripristinati possono essere ciphertext sotto chiave altro dispositivo | Re-encrypt al restore; fallisci l’intera lista anziché scrivere parziale |
| Gli utenti possono aspettarsi funzionalità wallet | Copy UI dichiara solo storage; nessun controllo balance, send o receive |
| Derivation path può essere scambiato per path validato | Etichettalo come testo fornito dall’utente; non derivare mai address |
| Nessun identificatore account stabile ancora | I record crypto usano identificatore proprio e non dipendono da identità account |

---

## 8. Provenance

Riassume l’ambito 2.5.0 come Planned. Storage key e ubicazioni sorgente sono trattenuti sotto il disclosure model nell’[index](../documentation-set.md).