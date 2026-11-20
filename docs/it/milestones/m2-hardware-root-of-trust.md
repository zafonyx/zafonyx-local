# M2 — Radice di fiducia hardware

| | |
|---|---|
| **Release** | 2.2.7 |
| **Status** | Shipped su Windows, macOS, iOS, visionOS e Android; Linux è Planned e il web non è supportato |
| **Dipende da** | M0, M1 |
| **Sblocca** | M4 (derivazione della database key), M7 (presenza di piattaforma) |
| **Tema** | La vault key è inutilizzabile a un processo dello stesso utente senza presenza dell’utente |

---

## 1. Obiettivo

Prima di M2 la vault key riposava nello storage sicuro della piattaforma. Ciò protegge da un altro utente o da un’altra macchina, ma non da un processo già in esecuzione come utente connesso. M2 cambia dove riposa la chiave e cosa serve per rilasciarla:

- La vault key è avvolta da una chiave che **non può essere esportata** dall’hardware di sicurezza del dispositivo o dal keystore del SO.
- Il rilascio richiede **presenza utente** una volta per avvio dell’applicazione.
- Una cartella app-data copiata è inutile su una piattaforma con supporto hardware.

Il ciphertext del vault non cambia. La vault key resta di 32 byte e il formato di cifratura per segreto è invariato.

---

## 2. Problema

Lo storage sicuro protegge solo il file, non la chiave:

| Situazione | Prima di M2 |
|------------|-------------|
| Altro utente sulla stessa macchina | Protetto |
| Cartella app-data copiata su un’altra macchina | Protetto |
| Malware in esecuzione come utente connesso | **La chiave è leggibile senza alcun prompt** |
| Schermata di blocco o interruttore biometrico | **Nessun effetto — l’attaccante non apre mai l’UI** |

Le ultime due righe sono il motivo dell’esistenza di M2. Un blocco lato utente non è un confine della chiave: chiunque possa leggere la voce di secure storage come utente connesso può decifrare il vault senza mostrare un prompt.

**Requisito:** un processo in esecuzione come utente connesso non deve poter ottenere la vault key dal disco senza che l’utente sia presente.

---

## 3. Design

### 3.1 Principio

La chiave è avvolta, non memorizzata. La chiave di unwrapping vive in un confine di sicurezza che l’applicazione non può leggere, e l’operazione di unwrap è condizionata da un gesto utente o da una credenziale dispositivo.

Ne seguono tre proprietà:

1. **Wrap non esportabile.** La chiave di wrapping non esiste in una forma copiabile fuori dal dispositivo.
2. **Rilascio condizionato da presenza.** L’unwrapping richiede approvazione biometrica, credenziale dispositivo o PIN dispositivo — non una semplice lettura di un file.
3. **Ciphertext stabile.** Cambiare come la chiave è avvolta non riscrive mai il contenuto del vault.

### 3.2 Tier di capacità

Invece di un’implementazione per piattaforma, il prodotto punta a un capability tier e sceglie il migliore che il dispositivo supporta. I tier sono ordinati; un dispositivo usa sempre il più alto che può soddisfare.

| Tier | Custodia | Presenza | Cartella app-data copiata |
|------|----------|----------|---------------------------|
| A | Chip di sicurezza dispositivo | Biometrica SO o credenziale dispositivo | Non può fare unwrap |
| B | Chip di sicurezza dispositivo | Prompt credenziale dispositivo | Non può fare unwrap |
| C | Chip di sicurezza dispositivo | PIN applicazione, verificato nel chip | Non può fare unwrap; limite retry imposto dal chip |
| D | Keystore SO, senza chip | Gesto SO | Non può fare unwrap in silenzio; più debole se l’intero profilo utente è copiato |
| E | Wrap memory-hard dal PIN applicazione | PIN applicazione | Attaccabile offline; usato solo quando nulla sopra è disponibile |

**Copertura piattaforma**

| Piattaforma | Custodia disponibile |
|-------------|----------------------|
| Windows | Chip di sicurezza dove presente, con o senza gesto SO; altrimenti keystore SO; wrap PIN applicazione come livello minimo |
| macOS, iOS, visionOS | Chip di sicurezza, rilasciato dopo prompt credenziale dispositivo |
| Android | Key storage hardware-backed dove presente; wrap PIN applicazione su emulatori e dispositivi senza |
| Linux (planned) | Keystore SO, con wrap PIN applicazione come livello minimo. Un tier con chip è Planned |

Il rilevamento capability avviene in fase di esecuzione e non deriva mai da un flag impostato dall’utente. Un dispositivo che segnala un chip ma non completa l’operazione è trattato come senza chip.

### 3.3 Cosa è memorizzato

Sul disco riposa solo un **wrap record**:

- la vault key avvolta,
- quale tier è stato selezionato e un riferimento non segreto che la piattaforma usa per localizzare la chiave di wrapping,
- dove il tier lo consente, una seconda copia della vault key avvolta sotto il PIN applicazione così un PIN dimenticato può essere reimpostato.

Il record non contiene mai la vault key non avvolta e mai il PIN in forma leggibile. Il wrap record è l’unica copia persistente; non esiste copia lato server né escrow.

### 3.4 Presenza e comportamento della sessione

- **Una volta per avvio applicazione.** Il gesto è richiesto all’avvio, non a ogni sblocco UI.
- **Il lock UI mantiene la sessione.** Bloccare la finestra o riprendere dal tray non scarta la chiave e non richiede di nuovo il prompt.
- **Nuovo processo, nuovo prompt.** Un processo fresco richiede sempre presenza.
- **Nessun downgrade silenzioso.** Annullare il prompt lascia il vault bloccato. L’app non ricade su un tier più debole nello stesso tentativo.

Una volta rilasciata, la chiave non riposa nel runtime applicazione come buffer plaintext di lunga durata. Su Windows, macOS, iOS, visionOS e Android è tenuta in una sessione nativa protetta e usata per operazione; un crash dump non contiene una vault key leggibile. Su Linux, una volta Shipped, resta in memoria di processo finché non esiste un backend nativo.

### 3.5 Regole PIN

| Regola | Comportamento |
|--------|---------------|
| Formato | PIN numerico limitato, con lunghezza minima imposta |
| Quando è richiesto | Una volta per avvio applicazione; non su lock UI o ripresa da tray |
| Inserimenti errati | Dopo un numero limitato di fallimenti consecutivi, ulteriori tentativi sono rifiutati per un breve cooldown; un successo azzera il contatore |
| Limite imposto dal chip | Dove il tier usa un chip, i fallimenti ripetuti colpiscono anche il limite hardware; l’app non lo reimposta |
| Cambio del PIN | Re-wrap della stessa vault key; contenuto vault invariato |
| PIN dimenticato | Reimpostabile dove il dispositivo supporta gesto SO più copia PIN sigillata nel chip. Dove non lo supporta, l’app dichiara che il recupero non è disponibile |
| PIN memorizzato | Mai recuperabile in forma leggibile. Dove un chip può sigillarlo, esiste una copia sigillata; altrimenti non esiste copia leggibile |

La lunghezza esatta del PIN, il conteggio fallimenti e il cooldown sono valori di tuning e sono trattenuti. Ciò che l’utente osserva è il comportamento sopra, e ogni affermazione su di esso è limitata a quello.

### 3.6 Percorso di aggiornamento

Un vault creato prima di M2 viene migrato al primo avvio dopo l’upgrade:

- la chiave esistente è avvolta sotto il miglior tier disponibile **prima** che qualcosa sia cancellato;
- il nuovo wrap è verificato aprendolo e confrontandolo con la chiave esistente;
- solo allora la vecchia voce di storage è rimossa;
- se wrap o verifica falliscono, la voce vecchia è conservata e il vault resta bloccato.

Un vault non viene mai re-keyed per recuperare da un fallimento di wrapping. Un wrap record corrotto o illeggibile lascia l’app bloccata con spiegazione esplicita; non crea mai una nuova vault key sopra dati esistenti.

---

## 4. Decisioni e alternative rifiutate

| Rifiutata | Perché |
|-----------|--------|
| Sigillare la chiave al chip senza autorizzazione | Qualsiasi processo a quel boot potrebbe fare unwrap, violando il requisito |
| Credential store SO leggibile da ogni processo stesso utente | È esattamente la minaccia che M2 affronta |
| Flag biometrico «passed» come gate | Un booleano non lega la chiave; può essere segnalato senza rilascio chiave |
| Primitiva piattaforma che può solo firmare, non decifrare | Non può fare unwrap di una chiave avvolta |
| Vault key plaintext di lunga durata nel runtime | Esposta a crash dump e ispezione memoria |
| Cifrare la chiave in memoria con altro segreto app | Ciphertext e mezzi di unwrap viaggiano insieme; nessuna protezione dump |
| Ricadere sul PIN dopo gesto annullato | Permetterebbe a un attaccante locale di chiudere il prompt e indovinare il PIN |
| Memorizzare il PIN in una voce vault | Mescola credenziale dispositivo con dati vault |

---

## 5. Componenti

Pubblicato a livello di responsabilità, non struttura codice:

| Responsabilità | Ruolo |
|----------------|-------|
| Rilevamento capability | Determinare quale tier il dispositivo può soddisfare, in fase di esecuzione |
| Avvolgimento chiave | Avvolgere e aprire la vault key nel confine di sicurezza piattaforma |
| Sessione protetta | Tenere la chiave rilasciata per la vita del processo senza copia leggibile a riposo |
| Custodia PIN | Impostare, cambiare, verificare e — dove supportato — reimpostare il PIN senza memorizzarlo in chiaro |
| Ciclo di vita | Avvio a freddo, migrazione, stati di fallimento e blocco |
| Servizio di blocco | Stato di blocco, limiti di tentativi e messaggi di recupero lato utente |

La struttura interna di ogni implementazione piattaforma non è pubblicata.

---

## 6. Security properties

Queste sono le garanzie che M2 deve fornire, enunciate in modo verificabile dall’esterno:

- [x] Un disco rubato, o la cartella app-data copiata su un’altra macchina, non cede la vault key su piattaforma hardware-backed.
- [x] Un processo come utente connesso non può ottenere la vault key senza che l’utente approvi la richiesta.
- [x] Annullare il prompt di presenza lascia il vault bloccato, senza fallback più debole in quel tentativo.
- [x] Dopo un avvio riuscito, bloccare l’UI o riprendere dal tray non richiede di nuovo prompt né scarta la chiave.
- [x] La chiave non riposa nel runtime applicazione come plaintext leggibile su alcuna piattaforma hardware-backed.
- [x] Un chip assente o guasto degrada a un tier inferiore documentato invece di rompere l’app o indebolire silenziosamente il vault.
- [x] Un wrap record corrotto mantiene il vault bloccato e non crea mai una chiave sostitutiva.
- [x] Cambiare il PIN preserva il vault e non può lasciarlo a metà modifica.
- [x] Ogni release è verificata su dispositivi reali per ogni tier, inclusa macchina senza security chip.

---

## 7. Rischi e voci aperte

| Rischio / gap | Stato |
|---------------|-------|
| Un processo live già compromesso potrebbe interferire durante un’operazione | **Accettato e fuori ambito.** Il wrapping hardware indurisce copie offline e memoria a riposo; non sconfigge injection di codice |
| Il tier solo PIN è attaccabile offline | Accettato dove non esiste hardware di sicurezza; la schermata di setup lo dice e raccomanda un gesto SO |
| Nessun tier chip-backed su Linux (planned) | Lacuna nota per la piattaforma prevista; l’affermazione «hardware-sealed» si applica solo a Windows, macOS, iOS, visionOS e Android |
| Presenza rimossa dopo enrollment (gesto o chip non disponibile) | L’app ricade su ciò che il dispositivo supporta ora e lo comunica |
| PIN dimenticato senza gesto SO e senza copia sigillata | Non recuperabile; l’app lo dichiara invece di offrire un percorso irraggiungibile |
| Sistema operativo compromesso | Fuori ambito; nessun controllo a livello applicazione sopravvive |

---

## 8. Provenance

Derivato dal comportamento Shipped della release 2.2.7 e dalla cronologia release pubblica. Scelte API per piattaforma, struttura moduli interna, nomi voce key-store e sequenze chiamate native sono trattenuti sotto il disclosure model nell’[index](../documentation-set.md).
