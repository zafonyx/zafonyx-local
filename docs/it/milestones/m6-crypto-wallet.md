# M6 — Wallet: criptovalute

| | |
|---|---|
| **Release** | 2.5.0 |
| **Status** | Planned — forma del record fissata nel design Wallet, quindi non viene riaperta |
| **Dipende da** | M5 (pagina Wallet, modello store per record) |
| **Sblocca** | — |
| **Tema** | Memorizzare backup crypto senza diventare un crypto wallet |

---

## 1. Obiettivo

Permettere di tenere il materiale di recovery di un wallet crypto nello stesso vault locale, come tipo record proprio:

- Record consapevoli della rete (Bitcoin, Ethereum, BNB chain, Tron, Solana, XRP, Litecoin, Dogecoin, altro).
- Campi pubblici (email, indirizzo, memo, derivation path) leggibili senza step reveal.
- Campi segreti (recovery words, extra passphrase, chiave privata, chiave pubblica estesa) cifrati con vault key.
- Nessuna interazione chain: niente balance, send, receive, chiamate rete, key generation o address derivation.

Lo scopo è storage sicuro e recovery leggibile, non sostituire un’app wallet.

---

## 2. Problema

Il materiale di recovery crypto non si adatta né a account né a carta bancaria:

- Una recovery phrase o private key non è una password, e il record non ha username o URL.
- I wallet coprono reti diverse con forme backup diverse.
- Le informazioni pubbliche devono essere leggibili; il materiale di recovery non deve mai essere mostrato di default.
- Mettere questi campi nello store account renderebbe ogni percorso account consapevole della rete e rischierebbe di esporre una seed phrase tramite search o backup account.

M5 ha rifiutato una lista wallet condivisa con campo tipo per lo stesso motivo delle carte: due schema in una lista falliscono insieme e costringono ogni release a tollerare righe non editabili.

---

## 3. Design

### 3.1 Tipo di record

| Voce | Valore |
|------|--------|
| Archiviazione | Lista record piatta propria, stesso stile di authenticator e carte |
| Backup key | Lista opzionale propria nel payload backup |
| Merge | Re-encrypt per identificatore, dopo le carte |
| Compatibilità | Una build precedente alla 2.5.0 ignora la lista crypto; una build 2.5.0 la merge; lista vuota omessa |

### 3.2 Campi

Un record crypto ha identificatore proprio, network, nome asset opzionale, label display, email opzionale, indirizzo pubblico, memo o destination tag opzionale, derivation path opzionale e ora di ultimo aggiornamento — più fino a quattro campi segreti.

**Recovery words, extra passphrase, chiave privata e chiave pubblica estesa sono ciphertext.** Ogni altro campo è metadato riservato. Almeno uno tra recovery words, chiave privata o chiave pubblica estesa è richiesto.

Email, indirizzo, memo e derivation path sono mostrati senza reveal. Recovery words, extra passphrase, chiave privata e chiave pubblica estesa sono mascherati fino a reveal.

### 3.3 Reti

| Rete | Materiale di backup tipico |
|------|-----------------------------|
| Bitcoin | indirizzo, lista parole, passphrase opzionale, chiave privata, chiave pubblica estesa, derivation path |
| Ethereum | indirizzo, lista parole, passphrase opzionale, chiave privata o export keystore; nome asset opzionale |
| BNB chain | indirizzo, lista parole, chiave privata, memo opzionale; nome asset opzionale |
| Tron | indirizzo, lista parole o chiave privata; nome asset opzionale |
| Solana | indirizzo base58, lista parole o chiave privata |
| XRP | indirizzo più destination tag |
| Litecoin | backup in forma Bitcoin |
| Dogecoin | indirizzo, lista parole o chiave privata |
| Altro | nome fornito dall’utente, con i campi che l’utente fornisce |

Campi comuni per ogni rete: network, label, email, indirizzo, recovery words, chiave privata.

Se un record ripristinato ha un campo che l’editor nasconde normalmente, mostrare il campo comunque così il valore non resta intrappolato.

La forma dell’indirizzo è **avviso non bloccante**; il salvataggio non è mai rifiutato. Ogni rete supportata ha un hint forma leggero (prefisso o famiglia lunghezza); «altro» non ha controllo.

La voce BNB indica un wallet BNB chain, non login exchange, API key o API secret. Le credenziali exchange restano account.

### 3.4 Cifratura

- Riusa vault key e lo stesso authenticated-encryption service di password, authenticator e carte, per i quattro campi segreti.
- Decifrare solo per rivelazione, modifica, copia o ri-cifratura al restore.
- Azzera byte decifrati dopo l’uso.
- Non loggare recovery words, extra passphrase, chiave privata o chiave pubblica estesa.
- Al restore, ri-cifra ogni segreto presente con chiave locale. Un segreto fallito fallisce quella lista; non scrivere mai lista crypto parziale.
- Al load, non sostituire un segreto fallito con vuoto; mostrarlo illeggibile.
- Segreti opzionali vuoti omessi, non memorizzati come ciphertext vuoto.

### 3.5 UI Wallet

La pagina Wallet guadagna controllo **Bank cards | Crypto**. Il cambio non modifica l’altro store.

- Aggiungere un record crypto parte da network picker; l’editor mostra poi i campi per quella rete.
- Riga lista: nome rete, label, email, indirizzo troncato e memo se impostato.
- Search filtra rete, nome asset, label, email, indirizzo e memo; non decifra segreti.
- Copia indirizzo e memo dalla riga; copia campi segreti solo dall’editor revealed, via clipboard service.
- Label suggerita se vuota: nome rete più indirizzo troncato.
- Eliminare un record crypto lo rimuove solo; non tocca carte, account o authenticator.

### 3.6 Comportamento di merge

- Stesso identificatore: vince il timestamp più recente.
- Identificatore sconosciuto: append.
- Mai match per label o indirizzo.
- Preserva campi sconosciuti su record così un campo più nuovo non è strappato da save più vecchio.
- Ordine restore: account, authenticator, carte, record crypto.

---

## 4. Decisioni e alternative rifiutate

| Decisione | Perché |
|-----------|--------|
| Store crypto separato | Un schema, un dominio failure, merge e backup key indipendenti |
| Separato dallo store carte | Sensibilità diversa e flusso di modifica diverso |
| Network è valore memorizzato, non label libera | Bitcoin, Ethereum e BNB devono essere tipi reali che l’UI rende correttamente |
| Campi pubblici plaintext, segreti cifrati | Indirizzo e memo devono essere leggibili; recovery non deve esserlo |
| Solo storage | Feature chain aggiungerebbero chiamate rete, derivation e superficie attacco molto più ampia |
| Derivation path e chiave pubblica estesa come testo | L’utente incolla un backup; l’app non calcola né valida un wallet |
| Disaccordo indirizzo è avviso | Un indirizzo valido ma insolito non deve essere bloccato |

Rifiutato: kind account, lista wallet condivisa, generazione seed, display balance, send e receive, QR pagamento, lookup name-service, RPC di rete, validazione wordlist e calcolo indirizzo da materiale memorizzato.

---

## 5. Componenti

| Responsabilità | Ruolo |
|----------------|-------|
| Record crypto | Campi, metadata network, avvisi di validazione |
| Store crypto | Caricamento, salvataggio, esportazione, ri-cifratura al restore, merge per identificatore |
| Integrazione backup | Lista crypto opzionale dopo carte |
| UI Wallet | Selettore Bank cards / Crypto, selezione rete, editor, rivelazione e copia |
| Localizzazione | Nomi rete ed etichette campo in ogni lingua supportata |

---

## 6. Security properties

- [ ] I record crypto vivono in un insieme di record proprio, non nella lista carte né nello store account.
- [ ] Record Bitcoin, Ethereum e BNB si salvano con network impostato e mostrano quella rete.
- [ ] Recovery words, extra passphrase, chiave privata e chiave pubblica estesa sono ciphertext a riposo.
- [ ] Email, indirizzo, memo e derivation path sono mostrati come plaintext.
- [ ] Almeno uno tra recovery words, chiave privata o chiave pubblica estesa è richiesto.
- [ ] L’app non genera chiavi, non deriva indirizzi né mostra balance.
- [ ] Backup e transfer portano la lista crypto e ri-cifrano quei segreti.
- [ ] Una build precedente a Wallet ignora la lista crypto senza corrompere i propri record.
- [ ] Eliminare un record crypto non tocca carte, account o authenticator.
- [ ] Search non decifra mai un campo segreto.

---

## 7. Rischi e voci aperte

| Rischio | Mitigazione |
|---------|-------------|
| Recovery phrase o chiave privata è il segreto dal valore più alto nell’app | Cifra a riposo, maschera di default, rivelazione su richiesta, mai log, wipe buffer |
| Segreti ripristinati possono essere ciphertext sotto chiave altro dispositivo | Re-encrypt al restore; fallisci l’intera lista anziché scrivere parziale |
| Gli utenti possono aspettarsi funzionalità wallet | Copy UI dichiara solo storage; nessun controllo balance, send o receive |
| Derivation path può essere scambiato per path validato | Etichettalo come testo fornito dall’utente; non derivare mai indirizzi |
| Nessun identificatore account stabile ancora | I record crypto usano identificatore proprio e non dipendono da identità account |

---

## 8. Provenance

Riassume l’ambito 2.5.0 come Planned, insieme alle carte bancarie nella stessa release Wallet. Storage key e ubicazioni sorgente sono trattenuti sotto il disclosure model nell’[index](../documentation-set.md).
