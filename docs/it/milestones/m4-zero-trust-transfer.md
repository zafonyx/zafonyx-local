# M4 — Trasferimento zero-trust

| | |
|---|---|
| **Release** | 2.3.0 |
| **Status** | Shipped |
| **Dipende da** | M2 (chiave hardware-wrapped), M3 (target di merge transazionale) |
| **Sblocca** | M5 / M6 (estensione della chiave di backup), M7 (modello di sessione) |
| **Tema** | Un contenitore backup sigillato e una sessione di trasferimento autenticata, post-quantum |

---

## 1. Obiettivo

- Un file di backup rubato non rivela password, metadati né vault key.
- Backup file, condivisione unidirezionale e trasferimento LAN usano un unico contenitore sigillato.
- Ogni richiesta e risposta di trasferimento è autenticata e cifrata; un osservatore passivo apprende solo dimensioni messaggio e timing.
- Il PIN di blocco dispositivo non lascia mai il dispositivo.
- Un peer vecchio è rifiutato invece di ricevere un protocollo più debole.

M4 consolida tre percorsi precedenti — backup file, condivisione unidirezionale e trasferimento LAN — in un unico design. Ciascuno girava su macchinario proprio e barra più bassa; tutti e tre condividono ora stesso contenitore e stessa sessione.

---

## 2. Problema

Prima di 2.3.0 i tre percorsi non condividevano design e non raggiungevano la barra sopra. Quattro lacune hanno motivato la riscrittura:

| Gap | Perché era inaccettabile |
|-----|--------------------------|
| Metadati fuori dal ciphertext | Chiunque abbia un backup poteva leggere nomi categoria e titoli voce |
| La chiave contenitore riposava su un segreto senza entropia sufficiente | Un file che esce dal dispositivo deve resistere ad attacco offline dal detentore |
| Il piano di controllo non era interamente sigillato | Un osservatore LAN poteva apprendere più di dimensioni e timing |
| Una credenziale dispositivo era riusata come credenziale trasferimento | Un flusso di sharing non deve chiedere il PIN di blocco dispositivo |

I percorsi precedenti sono ritirati. I dettagli interni non sono pubblicati, e i peer vecchi sono rifiutati anziché supportati.

---

## 3. Design

### 3.1 Contenitore di backup sigillato

Un formato contenitore serve backup file e trasferimento LAN.

Un contenitore è un header versionato seguito da un authenticated ciphertext sull’intero documento. L’header porta solo ciò che serve per aprire il corpo — versione formato, parametri KDF e content key avvolta — e nulla sul payload. Ordine campi e encoding sono dettaglio implementativo.

Contenuto documento:

- Account: nomi categoria, titoli voce, descrizioni, timestamp e riferimenti authenticator.
- Record authenticator: label, issuer e segreto.
- Liste record opzionali aggiunte da milestone successive.

Ogni segreto nel documento è inoltre sigillato sotto una **content key** random per backup, così il ciphertext per record mantiene la forma esistente invece di apparire in plaintext nel documento. La content key è random, usata una volta e azzerata dopo l’uso.

**Gerarchia delle chiavi**

```
passphrase  --KDF memory-hard-->  chiave di wrapping
                                   │
                                   ▼
                            unwrap content key  ──►  decifra documento
```

- La chiave di wrapping non lascia mai la memoria e non è scritta da nessuna parte.
- La passphrase per backup file è scelta dall’utente con lunghezza minima imposta; non esiste percorso di recupero.
- Per trasferimento LAN il materiale passphrase è pairing token più session PIN, così un payload catturato non si apre dal solo PIN.
- L’header è interamente autenticato: cambiare un campo header invalida il ciphertext.
- I parametri KDF dichiarati sono verificati nei limiti **prima** che il KDF giri, così un file forgiato non esaurisce memoria all’import.
- Il cipher non distingue passphrase errata da file corrotto; entrambi producono un solo messaggio.
- I formati contenitore precedenti sono rifiutati anziché tenuti in compatibilità in sola lettura: non raggiungevano questa barra e un lettore manterrebbe il design più debole raggiungibile.

### 3.2 Disciplina dei buffer

- Un segreto passa da ciphertext memorizzato a buffer cancellabile, è re-sigillato direttamente da quel buffer e subito azzerato.
- Nessuna password plaintext diventa testo immutabile durante backup o restore.
- Il costruttore del backup prende in prestito la content key; il codice che ha aperto il contenitore la possiede e la azzera.
- Gli unici valori testo nel flusso sono ciphertext e metadati, che non richiedono wipe.

### 3.3 Condivisione unidirezionale

- Il mittente sceglie categorie e riceve un pairing code a tempo limitato più un session PIN appena generato.
- Il PIN è mostrato sullo schermo del mittente, non codificato nel pairing code.
- Il ricevente prova il PIN, recupera il contenitore, fa merge in locale e non invia mai dati indietro.
- Il payload contiene solo le categorie selezionate e solo i record authenticator collegati a voci dentro di esse.
- La garanzia unidirezionale è imposta dal mittente: il percorso di scrittura è rifiutato per l’intera sessione di condivisione, così un ricevente che ignora l’indicazione di routing non può scrivere nel vault del mittente.
- La consegna è one-shot: il primo recupero riuscito serve il payload e smette di annunciarlo. Servire ripetutamente per tutta la finestra manterrebbe un payload decifrabile raggiungibile.
- PIN errati ripetuti chiudono la finestra; il countdown del mittente termina e serve un nuovo codice.
- Il PIN di blocco dispositivo non è mai usato né confrontato.

### 3.4 Sessione di trasferimento autenticata

Entrambe le modalità trasferimento usano la stessa instaurazione della sessione.

**Ruoli:** l’host annuncia un pairing code; il dispositivo che scansiona lo legge. Entrambe le modalità usano la stessa instaurazione della sessione.

**Flusso, a livello design:** l’host offre una chiave pubblica post-quantum effimera. Il dispositivo che scansiona prova conoscenza del pairing token e del session PIN in uno scambio messaggi, poi incapsula un segreto condiviso verso l’host. L’host valida la richiesta prima di decapsulare, e ogni direzione di sessione deriva la propria chiave. Ogni corpo di richiesta e risposta successivo è sigillato sotto la chiave di direzione.

**Proprietà di sicurezza:**

- Il token è casuale ad alta entropia. Non viene mai trasmesso e autentica il pairing invece di cifrare con un valore indovinabile offline.
- Il PIN è a bassa entropia e non contribuisce mai alle chiavi di sessione. La sessione mantiene la piena forza dello scambio chiavi, e non c’è nulla da testare offline per un attaccante.
- Il materiale di scambio chiavi è effimero e usato una volta; un replay è rifiutato.
- Una sessione è short-lived e smantellata con le sue chiavi.
- Ogni rifiuto appare uguale al peer, così un attaccante non distingue token errato da PIN errato, e uno sconosciuto non può far comparire una finestra di dialogo sul dispositivo ricevente.
- Il dispositivo ricevente rifiuta una sessione se la propria credenziale di lock non è configurata.

**Nessun downgrade:** il pairing code porta una versione protocollo esplicita. Un peer che non la annuncia è rifiutato prima di connettersi, e il mittente rifiuta l’endpoint ritirato. Non esiste fallback deliberato.

### 3.5 Interfaccia utente

- Transfer offre due modalità, sync e share, dietro un gate a pagamento.
- Entrambe mostrano il session PIN generato sotto il pairing code.
- Un pairing code smette di essere pubblicizzato quando la sessione è stabilita, quando l’utente lascia la pagina, o quando si cambia modalità.
- Share richiede almeno una categoria selezionata e mostra un conto alla rovescia durante l’annuncio.
- Il risultato riporta cosa ha trasportato il trasferimento, mai la dimensione del vault locale.
- Un’azione di scansione sync accetta anche un codice share e segue il percorso di sola ricezione.

---

## 4. Decisioni e alternative rifiutate

| Decisione | Perché |
|-----------|--------|
| Un contenitore per backup file e trasferimento | Un’implementazione invece di due; un formato da auditare |
| KDF memory-hard su passphrase utente per file | Un segreto numerico non porta l’entropia necessaria offline |
| Token più session PIN per trasferimento | Nessuna passphrase digitata; il token porta l’entropia |
| Content key random per backup | Mantiene forma ciphertext per record e unwrap una volta |
| ML-KEM-768 | Post-quantum e disponibile in ogni libreria piattaforma target |
| PIN provato durante pairing, mai come materiale di chiave | Un PIN a bassa entropia non deve indebolire la sessione |
| PIN per sessione mostrato sul dispositivo mittente | Sostituisce il PIN di blocco riusabile; autorizzazione = «vede lo schermo mittente» |
| Pairing one-shot e consegna one-shot | Limita la finestra di esposizione di un codice fotografato |
| Percorso di scrittura rifiutato per tutta la sessione di condivisione | Imporre l’unidirezionalità al mittente, non dal comportamento del ricevente |
| Nessun percorso di downgrade | Un fallback più debole permetterebbe di forzare lo scambio ritirato |
| Formati contenitore ritirati rifiutati | Non raggiungevano la barra riservatezza; un lettore manterrebbe quel percorso vivo |

Rifiutato: derivare la chiave contenitore dalle chiavi di sessione di trasferimento. Rimuoverebbe il costo KDF ma richiede un design contenitore proprio.

---

## 5. Componenti

| Responsabilità | Ruolo |
|----------------|-------|
| Container service | Sigillare, aprire, validare parametri dichiarati, autenticare header |
| Payload builder | Re-sigillare segreti record da vault key a content key e ritorno |
| Dialoghi passphrase | Ingresso backup e restore, con conferma all’export |
| Transfer service | Annuncio, durata sessione, applicazione del vincolo unidirezionale |
| Session layer | Scambio chiavi effimero, prova di pairing, sigillatura per direzione |
| Merge service | Aprire contenitore, ri-cifrare nel vault locale, riportare sommario |
| UI transfer | Segmenti sync e share, scansione, stati di avanzamento e risultato |

---

## 6. Security properties

**Contenitore**

- [x] Un contenitore sigillato su un dispositivo si apre su un altro con la stessa passphrase, e solo con quella passphrase.
- [x] L’header non porta metadati payload: nomi categoria e titoli non compaiono fuori dal ciphertext.
- [x] I segreti record nel documento restano ciphertext, non plaintext.
- [x] Qualsiasi modifica a ciphertext o header è rilevata e rifiutata.
- [x] I parametri di costo dichiarati sono verificati nei limiti prima di lavoro costoso, così un file forgiato non esaurisce memoria.
- [x] Formati ritirati e input malformato sono rifiutati anziché letti a metà.

**Restore e trasferimento**

- [x] Un payload di trasferimento si apre solo con pairing token e session PIN.
- [x] Token errato e PIN errato producono lo stesso fallimento osservabile.
- [x] Nomi categoria, titoli e segreti non compaiono in alcun corpo request o response.
- [x] I segreti ripristinati sono ri-cifrati sotto la chiave del dispositivo destinazione.
- [x] Un peer che non annuncia la versione protocollo corrente è rifiutato prima di connettersi.
- [x] L’endpoint ritirato è rifiutato.

**Condivisione**

- [x] Il session PIN è generato per share e il PIN di blocco dispositivo non è accettato.
- [x] PIN errati ripetuti chiudono la finestra.
- [x] Un ricevente non può scrivere nel vault del mittente, anche ignorando il segnale unidirezionale.
- [x] Il payload contiene esattamente le categorie selezionate e i record authenticator collegati.
- [x] La consegna è one-shot; il payload non è offerto di nuovo dopo un recupero riuscito.

---

## 7. Rischi e lacune residue

| Rischio | Stato |
|---------|-------|
| Un host sulla stessa rete può occupare una finestra pairing con richieste fasulle | Disturbo di disponibilità accettato; nessun impatto riservatezza |
| L’entropia passphrase è il limite reale per backup file | Solo lunghezza minima imposta; nessun indicatore di forza |
| Nessun recupero per passphrase backup persa | Per design; dichiarato nella finestra di dialogo |
| Plaintext esiste brevemente in memoria durante backup | Inevitabile con cifratura per record; un record alla volta, buffer azzerato |
| Un contenitore significa un raggio di impatto | Accettato; la manomissione e le proprietà di andata e ritorno sopra sono la guardia |
| Costo KDF memory-hard su telefoni vecchi | I parametri viaggiano col contenitore e sono dimensionati per hardware mid-range più vecchio |
| Condivisione e sync condividono un design di sessione | Accettato; un difetto colpisce entrambi, per cui le proprietà sopra coprono entrambi |

---

## 8. Provenance

Derivato dal comportamento Shipped della release 2.3.0 e dalla cronologia release pubblica. Layout wire, nomi campo, percorsi endpoint, stringhe di dati associati, codici di stato e ubicazioni sorgente sono trattenuti sotto il disclosure model nell’[index](../documentation-set.md).
