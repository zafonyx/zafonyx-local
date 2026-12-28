# M1 — Vault sicuro per i segreti

| | |
|---|---|
| **Release** | 2.2.0 – 2.2.7 |
| **Status** | Shipped |
| **Dipende da** | M0 |
| **Sblocca** | M2, M3 |
| **Tema** | Non trattare i segreti plaintext come testo immutabile; aggiungere l’authenticator integrato |

---

## 1. Obiettivo

Rendere difendibile la gestione dei segreti da parte dell’app prima dell’hardware key custody:

- Password o PIN decifrati vivono in buffer byte cancellabili, non in testo immutabile.
- I segreti copiati non restano sulla clipboard indefinitamente.
- I seed authenticator hanno la stessa protezione delle password e possono collegarsi a una voce account.
- Il prodotto ha un nome sicuro da spedire.

M1 non cambia dove vive la vault key; è M2.

---

## 2. Problema

M0 teneva password decifrate in valori testo immutabili. Il testo immutabile non può essere azzerato, quindi
una password poteva sopravvivere in memoria fino al GC — e in un crash dump dopo. Tre gap concreti:

1. L’input segreto passava da widget di editing testo ordinari.
2. I segreti copiati restavano sulla clipboard indefinitamente.
3. Il vault aveva password ma non codici di verifica, quindi gli utenti usavano una seconda app authenticator.

---

## 3. Design

### 3.1 Authenticator integrato

**Modello del record** (a livello di prodotto):

Un record authenticator ha identificatore univoco, label e issuer per display, segreto come ciphertext
sotto la stessa protezione di una password, algoritmo, cifre e periodo così i codici importati
corrispondono alla fonte, riferimento opzionale a voce account collegata e ora di ultimo aggiornamento.

- I nuovi segreti usano di default i parametri TOTP standard.
- Gli account importati mantengono algoritmo, cifre e periodo propri così i codici generati
  corrispondono all’app di origine.
- I record authenticator vivono in store proprio; una voce account tiene solo un riferimento non segreto.
- Il link è bidirezionale: link, unlink, rename e move mantengono entrambe le parti coerenti. Riferimenti
  obsoleti sono puliti al load.

**Superficie di import:**

- Generare nuovo segreto, incollare segreto esistente o URI di provisioning standard.
- Scansione QR pairing su mobile; camera o scelta immagine su desktop.
- Import bulk da export di un authenticator noto, con lista review prima del commit.
- Soppressione duplicati per segreto o issuer + label.
- Account counter-based da export saltati con avviso; un segreto mezzo parsato non è mai memorizzato.

**Navigazione:**

L’authenticator è destinazione propria su desktop. Su mobile si raggiunge da Securities e generator
anziché occupare uno slot bottom-bar dedicato.

**Integrazione:**

- Una voce account può collegare, creare o scollegare un record authenticator.
- Una voce collegata può copiare il codice corrente senza aprire la schermata authenticator.
- Quick search offre seconda azione copy solo se la voce è collegata.
- Tutte le copy passano dal servizio clipboard.

### 3.2 Gestione dei segreti solo a byte

- Un segreto decifrato è in buffer byte cancellabile e azzerato quando non è più mostrato.
- Ogni buffer ha esattamente un proprietario. I helper borrow; solo il proprietario clear.
- Nessun segreto decifrato è convertito in stringa immutabile nel flusso vault.
- Il logging registra solo lifecycle ed errori, mai contenuti.

**Inserimento PIN:**

- L’inserimento PIN usa keypad cifre dedicato, non campo testo generico, così le cifre non restano
  in valore testo ordinario mentre l’utente digita.
- Le cifre sono in buffer cancellabile per la vita dell’inserimento.
- La verifica PIN lavora sui byte direttamente, non su valore testo.

**Inserimento password libero:**

- Campo password sicuro dedicato non passa il valore a campo testo ordinario durante editing.
- Toggle obscure/reveal, incolla e clear clipboard opzionale dopo incolla.
- Al salvataggio il buffer va direttamente nel percorso cifratura e viene clear subito dopo. Nessun round-trip testo.
- Schermate cloud sign-in possono ancora usare input testo ordinario; sono fuori dal vault.

**Rifiutato:** isolamento off-heap o locked-memory per input segreto. L’opzione disponibile copriva solo mobile,
mentre il prodotto è desktop-heavy. Rischio residuo accettato: il buffer è cancellabile ma non off-heap.

### 3.3 Igiene della clipboard

- Un solo servizio clipboard è l’unico percorso di copy per i segreti.
- Impostazione opzionale: sovrascrivere clipboard con testo random, poi clear dopo breve delay.
- La cronologia clipboard piattaforma è ripulita dove l’OS lo consente.
- Lo stesso servizio serve account, quick search e codici authenticator.

### 3.4 Hardening di schermo e diagnostica

- Screenshot e screen recording bloccati dove l’OS lo consente, inclusa anteprima recent-app su mobile.
- Le build release rifiutano di avviarsi con un debugger collegato; il controllo avviene prima di aprire il vault o qualsiasi chiave memorizzata.
- Crash reporting opzionale ed esclude contenuti vault, password, clipboard e PIN.
- Nessun segreto in log, crash report o file diagnostico.

### 3.5 Lavoro di qualità release

- Auto-start al login OS.
- Canale supporto in-app.
- **2.2.6 — rinomina del prodotto.** Il nome rivolto all’utente è cambiato. L’identità pacchetto è preservata così
  gli update mantengono dati vault e acquisti.
- **2.3.3 — controlli clipboard.** La consegna armata protegge la copia automatica su Windows senza
  scrivere nella clipboard; le durate della clipboard sono limitate per tipo di copia e un interruttore
  clipboard-off ferma la copia; quick search impara quali tipi di voce e identificatori nascondere.

---

## 4. Decisioni e alternative rifiutate

| Decisione | Perché |
|-----------|--------|
| Record authenticator separati, non campi su voce account | Un segreto può esistere senza voce; la voce serve solo riferimento non segreto |
| Parametri importati rispettati per record | Altrimenti i codici importati divergono silenziosamente dall’app sorgente |
| Nessun nuovo tab mobile bottom | La barra è già piena; link da Securities e generator bastano |
| Segreti solo byte, non isolamento off-heap | Off-heap non copriva desktop; rischio residuo documentato |
| Migrazione authenticator solo import | Export verso altre app fuori ambito |
| Sovrascrivere poi clear clipboard | Un clear semplice può lasciare il valore recuperabile dai clipboard manager |
| Rename senza cambiare identità pacchetto | Preservare update in-place, acquisti e continuità vault |

---

## 5. Componenti

| Responsabilità | Ruolo |
|----------------|-------|
| Record authenticator | Modello record, manutenzione link, merge, re-cifratura all’import |
| Generazione e parsing dei codici | Algoritmi TOTP standard e URI di provisioning |
| Acquisizione QR | Camera su mobile, camera o immagine su desktop |
| UI authenticator | Lista, dettaglio, editor, revisione import |
| Buffer sicuri | Buffer byte e cifre cancellabili, un proprietario ciascuno |
| Input protetto | PIN pad e campo password sicuro |
| Servizio di blocco | Verifica PIN su byte |
| Servizio clipboard | Unico percorso di copia dei segreti, con auto-clear |
| Navigazione | Destinazioni e indici |

---

## 6. Security properties

- [x] L’utente può generare un segreto, incollare segreto o URI provisioning, scansionare QR e import bulk da authenticator noto.
- [x] Gli account importati producono gli stessi codici dell’app sorgente per algoritmo, cifre e periodo non default.
- [x] Import bulk mostra lista review; duplicati e account counter-based saltati con avviso; segreto mezzo parsato mai memorizzato.
- [x] I segreti authenticator sono ciphertext a riposo; un codice generato esiste solo in memoria o su clipboard.
- [x] Desktop raggiunge authenticator dalla sidebar; mobile da Securities o generator.
- [x] Una voce account può linkare e unlinkare record authenticator; voce collegata espone codice corrente.
- [x] Import, merge e transfer preservano segreti authenticator e li ricifrano sotto la chiave destinazione.
- [x] Un segreto decifrato non è mai tenuto come stringa immutabile nel flusso vault.
- [x] Auto-clear clipboard può essere abilitato; cronologia clipboard piattaforma ripulita dove l’OS consente.
- [x] La build rinominata aggiorna in-place e mantiene dati vault esistenti.

---

## 7. Rischi e lacune residue

| Rischio | Stato |
|---------|-------|
| Un valore input-method esiste brevemente come testo con focus sul campo | Accettato; fuori controllo app |
| Incolla o generazione password creano brevi copie testo | Accettato e documentato |
| Tastiera OS, accessibilità e clipboard manager sono fuori app | Accettato |
| Buffer sicuri cancellabili ma non off-heap | Accettato |
| I record authenticator vivevano ancora in documento unico | Chiuso da M3 |
| La vault key era ancora leggibile da processo stesso utente | Chiuso da M2 |

---

## 8. Provenance

Derivato dal comportamento Shipped delle release 2.2.0–2.2.7 e dalla cronologia release pubblica, incluso
il lavoro sicurezza su input segreto e clipboard. Gli identificatori implementativi sono trattenuti sotto il
disclosure model nell’[index](../documentation-set.md).
