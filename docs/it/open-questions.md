# Domande aperte e limitazioni note

Decisioni ancora aperte nel design pubblicato e limiti del prodotto già rilasciato che utenti e integratori dovrebbero conoscere. Nulla di quanto segue impedisce la lettura dei milestone.

| | |
|---|---|
| **Document status** | Public |
| **Si applica a** | Dalla 2.0 alla 2.4.1 (Shipped); le decisioni aperte riguardano la 2.5.0 |
| **Da usare con** | [assurance](assurance.md) e il [threat model](threat-model.md) |

---

## 1. Decisioni di ambito aperte

| # | Domanda | Perché conta | Orientamento attuale |
|---|---------|--------------|----------------------|
| Q3 | Un backend chiave hardware è nell’ambito per Linux? | Senza di esso, l’affermazione «hardware-sealed key» copre solo Windows, macOS, iOS e Android. | Non deciso. Fino ad allora una build Linux si appoggierebbe all’archiviazione sicura del sistema operativo e lo dichiarerebbe. |
| Q4 | Come recupera un utente un PIN dimenticato su una macchina senza gesto del sistema operativo e senza copia PIN sigillata in hardware? | Oggi questi utenti non hanno un percorso di reset. | Un recupero assistito da un peer è un’opzione; l’alternativa è dichiarare chiaramente che il recupero non è disponibile. |
| Q5 | I record account necessitano di un identificatore stabile? | Carte, voci authenticator, record crypto e passkey hanno già i propri identificatori. Gli account sono ancora indirizzati per categoria e titolo. | Rinviato finché una funzionalità non richiede collegamenti tra record o gestione dei conflitti più fine. |

Le precedenti domande sulle passkey sono state risolte dal rilascio 2.4.0: una passkey vive in uno
store proprio con un link opzionale non segreto a una voce account; l’integrazione
platform-authenticator copre Windows 11 22H2+, macOS 14+, iOS/iPadOS 17+ e Android 14+; un daemon
WebAuthn locale e un’estensione browser non sono stati realizzati — il provider di credenziali del
sistema operativo è l’unico percorso.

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
| Il provider passkey ha un requisito minimo di OS | L’integrazione platform-authenticator richiede Windows 11 22H2, macOS 14, iOS/iPadOS 17 o Android 14. Le build Android più vecchie e Windows 10 memorizzano e sincronizzano comunque le passkey senza agire da provider; la build Linux prevista si limita a memorizzarle e sincronizzarle. |
| La copertura browser delle passkey varia | Su macOS, Safari crea nuove passkey; Chrome può usare passkey già salvate; Edge e Firefox non possono creare nuove passkey. Su Windows 11 22H2+, Chrome ed Edge possono creare e usare passkey; altri browser non sono elencati. Su Android 14+, app e Chrome possono creare e usare passkey; altri browser non sono elencati. |
| La copertura di Password Autofill varia | Su Apple, il riempimento nei browser è solo Safari; altri browser non sono ancora supportati. Su Android, Chrome è il browser testato e le app associate possono essere offerte; altri browser non sono elencati. Su Windows, il riempimento automatico dei form web non è in questa build perché l’estensione browser non è ancora distribuita; oggi si usa l’auto-type integrato nell’app. L’Autofill di codici di verifica non è incluso. |
| L’SSH agent gira solo su desktop | L’SSH agent è distribuito su macOS e Windows. iOS e Android archiviano voci di chiavi SSH ma non eseguono l’agent. |
| Perdere una chiave legata all’hardware può rendere inutilizzabile un dispositivo | Se Windows Hello viene rimosso, il TPM cancellato o il profilo spostato, il vault potrebbe non aprirsi su quel PC; ripristinare da un backup esportato o sincronizzare da un altro dispositivo. Non c’è recupero da parte del vendor. |
| L’attestation delle passkey è `none` | La registrazione non dimostra quale authenticator ha creato la credenziale; una relying party che richiede attestation non è supportata. |
| Il PIN di blocco dispositivo non è una credenziale di trasferimento | La condivisione usa un PIN di sessione mostrato sul dispositivo mittente. Un ricevente non ha mai bisogno del PIN del dispositivo del mittente. |

---

## 3. Regole di compatibilità e aggiornamento

- **I client più vecchi ignorano gli elenchi di record più nuovi.** Una build anteriore a un tipo di record unisce ciò che capisce e lascia intatto il resto. Gli utenti dovrebbero aggiornare ogni dispositivo accoppiato prima di affidarsi a un nuovo tipo di record.
- **Le passkey raggiungono solo un peer alla 2.4.0 o successivo.** Un mittente omette le passkey per un peer più vecchio, che continua comunque a ricevere password e voci authenticator e a sincronizzarle.
- **I tipi di voce del vault raggiungono un peer alla 2.3.8 o successivo.** Una build anteriore ai tipi di voce preserva un tipo sconosciuto da un peer più recente e non lo tratta mai come login; aggiornate i dispositivi accoppiati prima di affidarvi a voci chiave SSH, chiave API o coppia di chiavi.
- **I contenitori di backup legacy sono rifiutati, non letti.** I formati precedenti non soddisfavano l’attuale barra di riservatezza; mantenere un lettore lascierebbe quella debolezza raggiungibile.
- **Le versioni di protocollo sono controllate.** Un peer che non dichiara il protocollo di trasferimento corrente è rifiutato prima della connessione. Non esiste un percorso di downgrade.
- **Un vault corrotto o non apribile non genera mai una nuova chiave.** L’app resta bloccata e offre un reset esplicito e confermato.
- **Il ciphertext del vault è stabile tra gli aggiornamenti.** Un cambio di custodia della chiave riscrive il wrap record, non i contenuti del vault.

---

## 4. Come leggere un'affermazione di sicurezza qui

Le affermazioni in questi documenti riguardano **dati a riposo e trasporto di rete**. Quando un documento dice che la chiave è hardware-sealed, significa che un attaccante che copia il disco o la cartella app-data non può decifrarla senza il gesto dell’utente. Non significa che il processo in esecuzione è immune all’ispezione e non copre un sistema operativo compromesso.

Se una limitazione sopra si applica a un’affermazione, vince la limitazione. Segnalate documentazione che contraddice questa sezione piuttosto che assumere la lettura più forte.