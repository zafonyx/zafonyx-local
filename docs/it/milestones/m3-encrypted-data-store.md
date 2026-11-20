# M3 — Archivio dati cifrato

| | |
|---|---|
| **Release** | 2.2.8 |
| **Status** | Shipped |
| **Dipende da** | M0, M1 |
| **Sblocca** | M4 (target di merge transazionale), M5 / M6 (store per record) |
| **Tema** | Sostituire un vault a documento intero con uno store relazionale cifrato e una migrazione verificata |

---

## 1. Obiettivo

Spostare il vault da due documenti cifrati a uno store cifrato con scritture per record e migrazione una sola volta verificata. Dopo la migrazione lo store è l’unica fonte di verità e i vecchi documenti sono rimossi.

Il formato segreto non cambia: password e segreti authenticator restano authenticated ciphertext sotto la vault key. Cambia solo il contenitore.

---

## 2. Problema

Account e voci authenticator erano ciascuno un singolo documento memorizzato.

| Problema | Conseguenza |
|----------|-------------|
| Ogni salvataggio riscriveva l’intero vault | Ogni scrittura parziale rischiava l’intero vault |
| Nessuna transazione | Un edit fallito poteva lasciare voci e link inconsistenti |
| Due documenti indipendenti | Link account, voce e authenticator potevano divergere |
| Nessuna query per record | Load e search materializzavano tutto |
| Nessun vincolo | Titoli duplicati e link orfani erano imposti solo nel codice app |

Lo store ha anche bisogno di una propria chiave, derivata solo per questo scopo, così la database key non è la vault key.

---

## 3. Design

### 3.1 Database e chiavi

- Un singolo file database cifrato per dispositivo.
- Una build che non può confermare il layer di cifratura rifiuta di aprire lo store anziché scrivere un vault non cifrato.
- La database key **non** è la vault key. È derivata dalla vault key solo per questo scopo, così una chiave derivata non espone l’altra.
- La derivazione avviene nel platform key layer ovunque sia disponibile un security chip, così la vault key non entra nel runtime applicazione per questo scopo. Su Linux, una volta Shipped, avviene in process.

### 3.2 Modello dati

Un insieme di record per tipo di record, più metadata versione schema che registra anche se la migrazione è completata.

Proprietà chiave:

- Categorie, voci e authenticator sono record separati anziché un documento, così una scrittura tocca solo ciò che è cambiato.
- Una categoria ha identificatore stabile, così riordino o rename dell’albero non ri-punta le voci sotto di essa.
- I titoli voce sono unici nella categoria, imposti dallo store anziché dal codice app.
- Un record authenticator si riferisce ad al massimo una voce, così rename categoria o spostamento voce non richiede follow-up write.
- Eliminare una voce stacca il record authenticator invece di cancellarlo.
- L’integrità referenziale è imposta dallo store: nessun record orfano e nessun titolo duplicato da alcun code path.

Definizioni colonne, indici e encoding identificatori sono trattenuti sotto il disclosure model.

### 3.3 Layer di accesso

- Letture e scritture passano da un unico livello di accesso; nessuna schermata o percorso import tocca direttamente il motore storage.
- Il layer espone operazioni categoria, voce e authenticator e mantiene gli invarianti sopra.
- Dopo la migrazione non esiste fallback read/write al formato pre-2.2.8.

### 3.4 Migrazione

La migrazione dal formato pre-2.2.8 è un’operazione **verificata, reversibile, eseguita una sola volta**. Parte all’apertura dello store e segue tre regole:

1. **Import in una transazione.** Un import parziale è impossibile.
2. **Verifica prima di fidarsi.** Il contenuto importato è riletto e confrontato con la sorgente. Solo un match completo conta come successo.
3. **Conserva la sorgente fino al successo.** Se la verifica fallisce, l’import è scartato e il formato precedente resta fonte di verità, così la prossima apertura riprova invece di perdere dati.

Il formato precedente è cancellato solo dopo verifica riuscita. Una migrazione incompleta lascia l’app sul formato vecchio e segnala la condizione invece di degradare in silenzio.

Passi di verifica, identificatori e garanzie d’ordine sono dettaglio implementativo e sono trattenuti.

### 3.5 Guasti e reset

- Se lo store o la sua chiave non si aprono, la lock screen spiega perché e offre un reset esplicito confermato invece di lasciare l’app inutilizzabile.
- Il reset è avviato dall’utente. Nessun wipe silenzioso e non parte mai automaticamente.
- Uno store corrotto non fa mai creare all’app una chiave sostitutiva sopra dati esistenti.

---

## 4. Decisioni e alternative rifiutate

| Decisione | Perché |
|-----------|--------|
| Record normalizzati, non un documento memorizzato | Scritture per record, vincoli imposti dallo store, aggiornamenti link transazionali |
| Identificatori categoria stabili | Rename e riordino non ri-puntano le voci |
| Unicità titolo imposta dallo store | La regola prodotto diventa impossibile da violare da qualsiasi code path |
| Link authenticator one-to-one | Rename e spostamenti non richiedono follow-up write |
| Derivazione chiave per scopo | La database key non è la vault key |
| Derivazione nel key layer dove esiste chip | Tiene la vault key fuori dal runtime applicazione |
| Import verificato, poi purge | Il formato vecchio resta autorevole finché il nuovo store è provato corretto |
| Dialog reset esplicito | Uno store illeggibile non deve brickare l’app in silenzio |

Rifiutato: conservare i vecchi documenti come fallback read dopo migrazione (due fonti di verità), e migrare campi authenticator legacy inline (lo store separato li possiede già).

---

## 5. Componenti

| Responsabilità | Ruolo |
|----------------|-------|
| Servizio store | Apertura, gestione chiave, versionamento schema, stato migrazione, segnalazione reset |
| Derivazione chiave | Derivazione per scopo dalla vault key |
| Livello di accesso | Operazioni categoria, voce e authenticator con invarianti record |
| Dialog di reset | Spiega vault illeggibile e conferma reset |
| UI account | Lettura e scrittura tramite il livello di accesso |

---

## 6. Security properties

- [x] Un primo avvio sul formato pre-2.2.8 porta ogni categoria, voce e record authenticator nello store cifrato.
- [x] Il contenuto del nuovo store corrisponde alla sorgente in conteggio record, titoli, ciphertext, link e ordine.
- [x] Il formato precedente è rimosso solo dopo verifica riuscita.
- [x] Una verifica fallita lascia il formato precedente autorevole e nessun dato è perso.
- [x] Un record store non cifrato non può aprirsi; l’app non scrive mai un vault non cifrato.
- [x] La database key differisce dalla vault key.
- [x] Titoli duplicati in una categoria sono rifiutati indipendentemente dal code path.
- [x] Rename o spostamento non rompe un link authenticator.
- [x] Uno store illeggibile produce spiegazione e reset esplicito, mai wipe silenzioso.

---

## 7. Rischi e voci aperte

| Rischio | Mitigazione |
|---------|-------------|
| Un bug di migrazione perde dati vault | Una transazione, verifica completa, rollback, sorgente conservata a ogni fallimento |
| Titoli duplicati nel formato vecchio in una categoria | Vince il più recente; la collisione è mostrata anziché risolta in silenzio |
| Layer cifratura assente o sostituito in una build | Lo store rifiuta di aprirsi anziché scrivere plaintext |
| Cambio database key orfanerebbe il vault | La chiave deriva dalla vault key, quindi cambia solo con la vault key |
| Linux (planned) deriva la database key in process | Accettato per la piattaforma prevista; stesso output, vault key brevemente in memoria |
| Evoluzione schema futuro | Store versionato; upgrade devono essere additivi e transazionali |

---

## 8. Provenance

Derivato dal comportamento Shipped della release 2.2.8 e dalla cronologia release pubblica. Definizioni schema, storage key e codice migrazione sono trattenuti sotto il disclosure model nell’[index](../documentation-set.md).
