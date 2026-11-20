# Domande aperte e limitazioni note

Decisioni ancora aperte nel design pubblicato e limiti del prodotto già rilasciato che utenti e integratori dovrebbero conoscere. Nulla di quanto segue impedisce la lettura dei milestone.

| | |
|---|---|
| **Document status** | Public |
| **Si applica a** | Dalla 2.0 alla 2.3.5 (Shipped); le decisioni aperte riguardano dalla 2.4.0 alla 2.6.0 |
| **Da usare con** | [assurance](assurance.md) e il [threat model](threat-model.md) |

---

## 1. Decisioni di ambito aperte

| # | Domanda | Perché conta | Orientamento attuale |
|---|---------|--------------|----------------------|
| Q1 | Una passkey vive in un proprio store o è collegata a una voce account? | Una decisione di schema è costosa da invertire e influisce su backup e merge. | Store passkey separato, elenco passkey nel payload di backup e collegamento opzionale non segreto a una voce account. Collegare le passkey alle voci account è in conflitto con l’invariante un tipo di record per store. |
| Q2 | Quali piattaforme sono nell’ambito del primo rilascio passkey? | Il lavoro di integrazione con il sistema operativo differisce molto per piattaforma. | Windows e macOS per primi; mobile dopo; Linux solo tramite un bridge locale opzionale e solo quando la piattaforma sarà rilasciata. |
| Q3 | Un backend chiave hardware è nell’ambito per Linux? | Senza di esso, l’affermazione «hardware-sealed key» copre solo Windows, macOS, iOS, visionOS e Android. | Non deciso. Fino ad allora una build Linux si appoggierebbe all’archiviazione sicura del sistema operativo e lo dichiarerebbe. |
| Q4 | Come recupera un utente un PIN dimenticato su una macchina senza gesto del sistema operativo e senza copia PIN sigillata in hardware? | Oggi questi utenti non hanno un percorso di reset. | Un recupero assistito da un peer è un’opzione; l’alternativa è dichiarare chiaramente che il recupero non è disponibile. |
| Q5 | I record account necessitano di un identificatore stabile? | Carte, voci authenticator, record crypto e passkey hanno già i propri identificatori. Gli account sono ancora indirizzati per categoria e titolo. | Rinviato finché una funzionalità non richiede collegamenti tra record o gestione dei conflitti più fine. |
| Q6 | Il bridge locale e l’estensione browser per le passkey saranno mai realizzati? | Aggiunge un servizio in loopback e manutenzione per browser. | Solo come ripiego se l’authenticator di piattaforma non può coprire un browser o un sistema operativo supportato. |

---

## 2. Limitazioni note

| Limitazione | Significato in pratica |
|-------------|-------------------------|
| Nessuna chiave hardware-sealed su Linux (planned) | Linux non è ancora supportato. Quando sarà rilasciato, la chiave del vault sarà protetta solo dall’archiviazione sicura del sistema operativo; una cartella app-data copiata non sarà inutilizzabile per lo stesso utente lì, a differenza delle piattaforme con supporto hardware. |
| Il wrap solo PIN è attaccabile offline | Usato solo su dispositivi senza hardware di sicurezza. Un PIN corto è debole sotto attacco offline; la schermata di configurazione lo dice. |
| Un processo già compromesso in esecuzione è fuori ambito | Il wrapping hardware protegge copie offline e memoria a riposo. Non sconfigge l’iniezione di codice o l’hooking durante un’operazione crittografica. |
| L’entropia della passphrase di backup è responsabilità dell’utente | È imposta solo una lunghezza minima. Una passphrase debole indebolisce il contenitore indipendentemente dalla KDF. |
| Nessun recupero per una passphrase di backup persa | Per design. Non esiste escrow, server né back door. |
| Un host sulla stessa rete può esaurire una finestra di pairing con richieste fasulle | Fastidio di disponibilità mentre è mostrato un codice di pairing; nessun effetto sulla riservatezza. |
| La firma silenziosa è impossibile per design | Le asserzioni passkey richiedono un gesto di presenza utente; un processo in background non può asserire per conto dell’utente. |
| Il PIN di blocco dispositivo non è una credenziale di trasferimento | La condivisione usa un PIN di sessione mostrato sul dispositivo mittente. Un ricevente non ha mai bisogno del PIN del dispositivo del mittente. |

---

## 3. Regole di compatibilità e aggiornamento

- **I client più vecchi ignorano gli elenchi di record più nuovi.** Una build anteriore a un tipo di record unisce ciò che capisce e lascia intatto il resto. Gli utenti dovrebbero aggiornare ogni dispositivo accoppiato prima di affidarsi a un nuovo tipo di record.
- **I contenitori di backup legacy sono rifiutati, non letti.** I formati precedenti non soddisfavano l’attuale barra di riservatezza; mantenere un lettore lascierebbe quella debolezza raggiungibile.
- **Le versioni di protocollo sono controllate.** Un peer che non dichiara il protocollo di trasferimento corrente è rifiutato prima della connessione. Non esiste un percorso di downgrade.
- **Un vault corrotto o non apribile non genera mai una nuova chiave.** L’app resta bloccata e offre un reset esplicito e confermato.
- **Il ciphertext del vault è stabile tra gli aggiornamenti.** Un cambio di custodia della chiave riscrive il wrap record, non i contenuti del vault.

---

## 4. Come leggere un'affermazione di sicurezza qui

Le affermazioni in questi documenti riguardano **dati a riposo e trasporto di rete**. Quando un documento dice che la chiave è hardware-sealed, significa che un attaccante che copia il disco o la cartella app-data non può decifrarla senza il gesto dell’utente. Non significa che il processo in esecuzione è immune all’ispezione e non copre un sistema operativo compromesso.

Se una limitazione sopra si applica a un’affermazione, vince la limitazione. Segnalate documentazione che contraddice questa sezione piuttosto che assumere la lettura più forte.