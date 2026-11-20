# M4 — Zero-trust transfer

| | |
|---|---|
| **Release** | 2.3.0 |
| **Status** | Shipped |
| **Depends on** | M2 (hardware-wrapped key), M3 (transactional merge target) |
| **Unlocks** | M5 / M6 (backup-key extension), M7 (session patterns) |
| **Theme** | Un contenitore backup sigillato e una sessione di trasferimento autenticata, post-quantum |

---

## 1. Goal

- Un file di backup rubato non rivela password, metadati né vault key.
- Backup file, condivisione unidirezionale e trasferimento LAN usano un unico contenitore sigillato.
- Ogni richiesta e risposta di trasferimento è autenticata e cifrata; un osservatore passivo apprende solo dimensioni messaggio e timing.
- Il PIN di blocco dispositivo non lascia mai il dispositivo.
- Un peer vecchio è rifiutato invece di ricevere un protocollo più debole.

M4 consolida tre percorsi precedenti — backup file, condivisione one-way e trasferimento LAN — in un unico design. Ciascuno girava su macchinario proprio e barra più bassa; tutti e tre condividono ora stesso contenitore e stessa sessione.

---

## 2. Problem

Prima di 2.3.0 i tre percorsi non condividevano design e non raggiungevano la barra sopra. Quattro lacune hanno motivato la riscrittura:

| Gap | Why it was unacceptable |
|-----|-------------------------|
| Metadati fuori dal ciphertext | Chiunque abbia un backup poteva leggere nomi categoria e titoli voce |
| La chiave contenitore riposava su un segreto senza entropia sufficiente | Un file che esce dal dispositivo deve resistere ad attacco offline dal detentore |
| Il piano di controllo non era interamente sigillato | Un osservatore LAN poteva apprendere più di dimensioni e timing |
| Una credenziale dispositivo era riusata come credenziale trasferimento | Un flusso di sharing non deve chiedere il PIN di blocco dispositivo |

I percorsi precedenti sono ritirati. I dettagli interni non sono pubblicati, e i peer vecchi sono rifiutati anziché supportati.

---

## 3. Design

### 3.1 Sealed backup container

Un formato contenitore serve backup file e trasferimento LAN.

Un contenitore è un header versionato seguito da un authenticated ciphertext sull’intero documento. L’header porta solo ciò che serve per aprire il corpo — versione formato, parametri KDF e content key avvolta — e nulla sul payload. Ordine campi e encoding sono dettaglio implementativo.

Contenuto documento:

- Account: nomi categoria, titoli voce, descrizioni, timestamp e riferimenti authenticator.
- Record authenticator: label, issuer e segreto.
- Liste record opzionali aggiunte da milestone successive.

Ogni segreto nel documento è inoltre sigillato sotto una **content key** random per backup, così il ciphertext per record mantiene la forma esistente invece di apparire in plaintext nel documento. La content key è random, usata una volta e azzerata dopo l’uso.

**Key hierarchy**

```
passphrase  --memory-hard KDF-->  wrapping key
                                   │
                                   ▼
                            unwrap content key  ──►  decrypt document
```

- La wrapping key non lascia mai la memoria e non è scritta da nessuna parte.
- La passphrase per backup file è scelta dall’utente con lunghezza minima imposta; non esiste percorso di recupero.
- Per trasferimento LAN il materiale passphrase è pairing token più session PIN, così un payload catturato non si apre dal solo PIN.
- L’header è interamente autenticato: cambiare un campo header invalida il ciphertext.
- I parametri KDF dichiarati sono bounds-checked **prima** che il KDF giri, così un file forgiato non esaurisce memoria all’import.
- Il cipher non distingue passphrase errata da file corrotto; entrambi producono un solo messaggio.
- I formati contenitore precedenti sono rifiutati anziché tenuti in compatibilità read-only: non raggiungevano questa barra e un reader manterrebbe il design più debole raggiungibile.

### 3.2 Buffer discipline

- Un segreto passa da ciphertext memorizzato a buffer cancellabile, è re-sigillato direttamente da quel buffer e subito azzerato.
- Nessuna password plaintext diventa testo immutabile durante backup o restore.
- Il backup builder prende in prestito la content key; il codice che ha aperto il contenitore la possiede e la azzera.
- Gli unici valori testo nel flusso sono ciphertext e metadati, che non richiedono wipe.

### 3.3 One-way sharing

- Il mittente sceglie categorie e riceve un pairing code a tempo limitato più un session PIN appena generato.
- Il PIN è mostrato sullo schermo del mittente, non codificato nel pairing code.
- Il ricevente prova il PIN, recupera il contenitore, fa merge in locale e non invia mai dati indietro.
- Il payload contiene solo le categorie selezionate e solo i record authenticator collegati a voci dentro di esse.
- La garanzia one-way è enforced dal mittente: il write path è rifiutato per l’intera sessione share, così un ricevente che ignora l’hint routing non può scrivere nel vault del mittente.
- La consegna è one-shot: il primo fetch riuscito serve il payload e smette di fare advertising. Servire ripetutamente per tutta la finestra manterrebbe un payload decifrabile raggiungibile.
- PIN errati ripetuti chiudono la finestra; il countdown del mittente termina e serve un nuovo codice.
- Il PIN di blocco dispositivo non è mai usato né confrontato.

### 3.4 Authenticated transfer session

Entrambe le modalità trasferimento usano la stessa session establishment.

**Roles:** l’host fa advertising di un pairing code; il dispositivo che scansiona lo legge. Entrambe le modalità usano la stessa establishment.

**Flow, a livello design:** l’host offre una chiave pubblica post-quantum effimera. Il dispositivo che scansiona prova conoscenza del pairing token e del session PIN in uno scambio messaggi, poi incapsula un shared secret verso l’host. L’host valida la richiesta prima di decapsulare, e ogni direzione di sessione deriva la propria chiave. Ogni corpo request e response successivo è sigillato sotto la chiave di direzione.

**Security properties:**

- Il token è random ad alta entropia. Non viene mai trasmesso e autentica il pairing invece di cifrare con un valore indovinabile offline.
- Il PIN è a bassa entropia e non contribuisce mai alle session key. La sessione mantiene la piena forza dello scambio chiavi, e non c’è nulla da testare offline per un attaccante.
- Il materiale key exchange è effimero e usato una volta; un replay è rifiutato.
- Una sessione è short-lived e smantellata con le sue chiavi.
- Ogni rifiuto appare uguale al peer, così un attaccante non distingue token errato da PIN errato, e uno sconosciuto non può far comparire un dialog sul dispositivo ricevente.
- Il dispositivo ricevente rifiuta una sessione se la propria credenziale di lock non è configurata.

**No downgrade:** il pairing code porta una versione protocollo esplicita. Un peer che non la annuncia è rifiutato prima di connettersi, e il mittente rifiuta l’endpoint ritirato. Non esiste fallback deliberato.

### 3.5 User interface

- Transfer offre due modalità, sync e share, dietro paid gate.
- Entrambe mostrano il session PIN generato sotto il pairing code.
- Un pairing code smette di essere pubblicizzato quando la sessione è stabilita, quando l’utente lascia la pagina, o quando si cambia modalità.
- Share richiede almeno una categoria selezionata e mostra countdown durante advertising.
- Il risultato riporta cosa ha trasportato il trasferimento, mai la dimensione del vault locale.
- Un’azione sync scan accetta anche un share code e segue il percorso receive-only.

---

## 4. Decisions and rejected alternatives

| Decision | Why |
|----------|-----|
| Un contenitore per backup file e trasferimento | Un’implementazione invece di due; un formato da auditare |
| KDF memory-hard su passphrase utente per file | Un segreto numerico non porta l’entropia necessaria offline |
| Token più session PIN per trasferimento | Nessuna passphrase digitata; il token porta l’entropia |
| Content key random per backup | Mantiene forma ciphertext per record e unwrap una volta |
| ML-KEM-768 | Post-quantum e disponibile in ogni libreria piattaforma target |
| PIN provato durante pairing, mai come key material | Un PIN a bassa entropia non deve indebolire la sessione |
| PIN per sessione mostrato sul dispositivo mittente | Sostituisce il PIN di blocco riusabile; autorizzazione = «vede lo schermo mittente» |
| Pairing one-shot e consegna one-shot | Limita la finestra di esposizione di un codice fotografato |
| Write path rifiutato per tutta la sessione share | Enforce one-way al mittente, non dal comportamento ricevente |
| Nessun downgrade path | Un fallback più debole permetterebbe di forzare lo scambio ritirato |
| Formati contenitore ritirati rifiutati | Non raggiungevano la barra riservatezza; un reader manterrebbe quel percorso vivo |

Rifiutato: derivare la chiave contenitore dalle session key di trasferimento. Rimuoverebbe il costo KDF ma richiede un design contenitore proprio.

---

## 5. Components

| Responsibility | Role |
|----------------|------|
| Container service | Sigillare, aprire, validare parametri dichiarati, autenticare header |
| Payload builder | Re-sigillare segreti record da vault key a content key e ritorno |
| Passphrase dialogs | Ingresso backup e restore, con conferma all’export |
| Transfer service | Advertising, lifetime sessione, enforcement one-way |
| Session layer | Key exchange effimera, pairing proof, sigillatura per direzione |
| Merge service | Aprire contenitore, ri-cifrare nel vault locale, riportare sommario |
| Transfer UI | Segmenti sync e share, scanning, stati progresso e risultato |

---

## 6. Security properties

**Container**

- [x] Un contenitore sigillato su un dispositivo si apre su un altro con la stessa passphrase, e solo con quella passphrase.
- [x] L’header non porta metadati payload: nomi categoria e titoli non compaiono fuori dal ciphertext.
- [x] I segreti record nel documento restano ciphertext, non plaintext.
- [x] Qualsiasi modifica a ciphertext o header è rilevata e rifiutata.
- [x] I parametri di costo dichiarati sono bounds-checked prima di lavoro costoso, così un file forgiato non esaurisce memoria.
- [x] Formati ritirati e input malformato sono rifiutati anziché half-read.

**Restore and transfer**

- [x] Un payload di trasferimento si apre solo con pairing token e session PIN.
- [x] Token errato e PIN errato producono lo stesso fallimento osservabile.
- [x] Nomi categoria, titoli e segreti non compaiono in alcun corpo request o response.
- [x] I segreti ripristinati sono ri-cifrati sotto la chiave del dispositivo destinazione.
- [x] Un peer che non annuncia la versione protocollo corrente è rifiutato prima di connettersi.
- [x] L’endpoint ritirato è rifiutato.

**Sharing**

- [x] Il session PIN è generato per share e il PIN di blocco dispositivo non è accettato.
- [x] PIN errati ripetuti chiudono la finestra.
- [x] Un ricevente non può scrivere nel vault del mittente, anche ignorando il segnale one-way.
- [x] Il payload contiene esattamente le categorie selezionate e i record authenticator collegati.
- [x] La consegna è one-shot; il payload non è offerto di nuovo dopo un fetch riuscito.

---

## 7. Risks and residual gaps

| Risk | Status |
|------|--------|
| Un host sulla stessa rete può occupare una finestra pairing con richieste fasulle | Nuisance di disponibilità accettata; nessun impatto riservatezza |
| L’entropia passphrase è il limite reale per backup file | Solo lunghezza minima imposta; nessun strength meter |
| Nessun recupero per passphrase backup persa | Per design; dichiarato nel dialog |
| Plaintext esiste brevemente in memoria durante backup | Inevitabile con cifratura per record; un record alla volta, buffer azzerato |
| Un contenitore significa un blast radius | Accettato; tamper e proprietà round-trip sopra sono la guardia |
| Costo KDF memory-hard su telefoni vecchi | I parametri viaggiano col contenitore e sono dimensionati per hardware mid-range più vecchio |
| Sharing e sync condividono un design sessione | Accettato; un difetto colpisce entrambi, per cui le proprietà sopra coprono entrambi |

---

## 8. Provenance

Derivato dal comportamento Shipped della release 2.3.0 e dalla cronologia release pubblica. Layout wire, nomi campo, path endpoint, stringhe associated-data, status code e ubicazioni sorgente sono trattenuti sotto il disclosure model nell’[index](../documentation-set.md).