# Politica di sicurezza

Come segnalare una vulnerabilità in Zafonyx Local, cosa è in ambito e cosa succede dopo la segnalazione.

| | |
|---|---|
| **Document status** | Public |
| **Si applica a** | Release dalla 2.0 alla 2.4.1 |
| **Alternativa** | Se il canale privato non è disponibile, apri un ticket minimo in cui richiedi un contatto privato, senza includere dettagli tecnici |

---

## Segnalazione di una vulnerabilità

Segnala privatamente tramite **GitHub Private Vulnerability Reporting** su questo repository:

<https://github.com/zafonyx/zafonyx-local/security/advisories/new>

Quel canale è visibile solo a te e ai manutentori. Non aprire un ticket pubblico, una pull request
pubblica o un post sui social media che descriva una presunta vulnerabilità.

### Cosa includere

- La piattaforma e la versione dell’app in cui hai riscontrato il problema.
- Una descrizione della proprietà di sicurezza interessata, non una catena di exploit completa.
- Passaggi di riproduzione sufficienti per consentirci di confermare il comportamento.
- Se hai condiviso il reperto con qualcun altro.

### Cosa non includere

- Contenuti effettivi del vault, password, seed per codici monouso, chiavi private o parole di ripristino.
- Le tue credenziali del dispositivo o una copia del tuo vault.
- Dati personali appartenenti a soggetti diversi da te stesso.

Riproduci su un vault creato per il test. Se un proof of concept richiede un segreto, utilizza un
valore usa e getta.

---

## Ambito

**In ambito**

- Progettazione crittografica: custodia della chiave del vault, crittografia per segreto, derivazione della chiave,
  il contenitore di backup sigillato.
- Dati locali a riposo: l’archivio del vault, il wrap record e tutto ciò che rimane sul disco dopo blocco,
  ripristino o disinstallazione.
- Backup, ripristino, condivisione unidirezionale e trasferimento LAN, inclusi downgrade del protocollo e replay.
- Gestione dei segreti nell’app in esecuzione: buffer, clipboard, log, crash report, acquisizione dello schermo.
- Tipi di voce del vault e SSH agent: isolamento dei campi, archiviazione delle chiavi private, ambito degli host,
  approvazione per richiesta e cancellazione dalla memoria di lavoro.
- Password Autofill: corrispondenza di siti e app, copia sigillata di Autofill su Apple e comportamento del gate di blocco.
- Il percorso platform authenticator delle passkey: archiviazione delle credenziali, creazione, assertion e gate di presenza utente.
- Qualsiasi elemento che consenta a un processo in esecuzione come lo stesso utente di ottenere i contenuti del vault senza presenza utente,
  su una piattaforma in cui è rivendicato il livello supportato dall’hardware.

**Fuori ambito**

- Un sistema operativo compromesso, un dispositivo con root o jailbreak su cui è in esecuzione l’app, o codice
  iniettato nell’app durante un’operazione crittografica. Si tratta di un rischio residuo dichiarato, non di un
  difetto — vedi [il modello di minaccia](threat-model.md).
- Attacchi fisici contro un dispositivo sbloccato o di cui sono note le credenziali.
- Disturbo di disponibilità su una LAN mentre è aperta una finestra di pairing, senza impatto sulla
  riservatezza. Si tratta di un rischio accettato — vedi [domande aperte](open-questions.md).
- Vulnerabilità nelle librerie di terze parti o negli SDK della piattaforma. Segnalale ai fornitori; comunicacele solo
  se il modo in cui utilizziamo la libreria crea un impatto distinto.
- Funzionalità mancanti, tra cui l’assenza di sincronizzazione cloud, recupero dell’account da parte del
  vendor, riempimento automatico dei form web su Windows o applicazione delle licenze lato server. Sono
  intenzionali o lacune documentate, non difetti.
- Risultati che richiedono la modifica del pacchetto dell’app, la sua nuova firma o la disabilitazione delle protezioni del sistema operativo.

---

## Zona di sicurezza

Non intraprenderemo azioni legali e non segnaleremo l’utente a una piattaforma per attività di ricerca sulla sicurezza
che:

- rimanga nell’ambito di applicazione di cui sopra,
- utilizzi account, dispositivi e vault di tua proprietà o che sei autorizzato a testare,
- eviti violazioni della privacy, distruzione dei dati e degrado del servizio,
- ci conceda un tempo ragionevole per risolvere il problema prima della divulgazione pubblica, e
- non esfiltri dati oltre il minimo necessario per dimostrare il risultato.

Se non sei sicuro che la tua ricerca rientri in questa dichiarazione, chiedi prima tramite il
canale privato.

---

## Cosa aspettarsi

Obiettivi, non impegni contrattuali. Ratificato il 28/10/2026; revisionato annualmente.

| Fase | Obiettivo |
|------|-----------|
| Conferma della segnalazione | 5 giorni lavorativi |
| Valutazione iniziale e gravità | 10 giorni lavorativi |
| Piano di risoluzione o mitigazione per un problema confermato | 30 giorni per gravità elevata |
| Divulgazione pubblica coordinata | Di comune accordo, normalmente 90 giorni dopo la segnalazione |

Ti comunicheremo se un obiettivo non verrà raggiunto e perché. Ti citeremo nell’advisory, a meno che
tu non ci chieda di non farlo.

Gli advisory sono pubblicati tramite GitHub Security Advisories su questo repository, con un CVE
richiesto laddove il risultato lo giustifichi.

## Nessun programma di bug bounty

Al momento non esiste alcun programma di ricompense retribuite. Non vogliamo insinuare che ne esista uno. Le segnalazioni sono
comunque gradite, vengono lette dai manutentori e vengono riconosciute.

---

## Versioni supportate

| Linea di release | Stato | Correzioni di sicurezza |
|------------------|-------|-------------------------|
| 2.4.x | Corrente | Sì |
| 2.3.x | Superata | Solo correzioni critiche, a nostra discrezione |
| 2.2.x e precedenti | Fine vita | No |

Aggiorna tramite lo store della piattaforma. Una modifica della custodia delle chiavi riscrive il wrap record e mai
il contenuto del vault, quindi l’aggiornamento non comporta la nuova crittografia né rischi per le voci esistenti — vedi
[M2](milestones/m2-hardware-root-of-trust.md#36-percorso-di-aggiornamento).
