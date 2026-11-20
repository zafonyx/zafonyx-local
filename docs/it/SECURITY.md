# Politica di sicurezza

Come segnalare una vulnerabilità in Zafonyx Local, cosa è nell’ambito e cosa succede dopo la segnalazione.

| | |
|---|---|
| **Document status** | Public |
|SI APPLICA A|Versioni dalla 2.0 alla 2.3.0|
|alternativa|Se il canale privato non è disponibile, apri un ticket minimo in cui richiedi un contatto privato, senza includere dettagli tecnici.|

---

##Segnalazione di una vulnerabilità

Segnala privatamente tramite **Segnalazione privata di vulnerabilità su GitHub** su questo repository:

<https://github.com/zafonyx/zafonyx-local/security/advisories/new>

Quel canale è visibile solo a te e ai manutentori. Non apra un ticket pubblico, una
pull request pubblica o un post sui social media che descriva una presunta vulnerabilità.

###COSA INCLUDERE

- La piattaforma e la versione dell'app in cui hai riscontrato il problema.
- Una descrizione della proprietà di sicurezza interessata, non una catena di exploit completa.
- Passaggi di riproduzione sufficienti per consentirci di confermare il comportamento.
- Se ha condiviso il reperto con qualcun altro.

###Cosa non includere

- Contenuti effettivi del vault, password, seed per codici monouso, chiavi private o parole di ripristino.
- Le tue credenziali del dispositivo o una copia del tuo vault.
- Dati personali appartenenti a soggetti diversi da voi stessi.

Riproduci su un vault creato per il test. Se un proof of concept richiede un segreto, utilizza un
valore usa e getta.

---

##Ambito

in ambito

- Progettazione crittografica: custodia della chiave del vault, crittografia per segreto, derivazione della chiave,
contenitore di backup.
- Dati locali a riposo: l'archivio di vaulting, il record di wrap e tutto ciò che rimane sul disco dopo il blocco,
ripristino o disinstallazione.
- Backup, ripristino, condivisione unidirezionale e trasferimento LAN, inclusi downgrade del protocollo e replay.
- Gestione dei dati riservati nell'app in esecuzione: buffer, appunti, registri, rapporti sugli arresti anomali, acquisizione dello schermo.
- Il percorso dell'autenticatore della piattaforma, una volta rilasciato il supporto per le chiavi di accesso.
- Qualsiasi elemento che consenta a un processo in esecuzione come lo stesso utente di ottenere i contenuti del vault senza l'utente
su una piattaforma in cui viene rivendicato il livello supportato dall'hardware.

ESULANDO DALLA FINALITÀ DEL PROGETTO

- Un sistema operativo compromesso, un dispositivo con root o jailbreak su cui è in esecuzione l'app o il codice
iniettato nell'app durante un'operazione crittografica. Si tratta di un rischio residuo dichiarato, non di un
  difetto — vedi [il modello di minaccia](threat-model.md).
- Attacchi fisici contro un dispositivo sbloccato o di cui sono note le credenziali.
- Problema di disponibilità su una LAN mentre è aperta una finestra di accoppiamento, senza riservatezza
impatto. Si tratta di un rischio accettato: consulta [Domande aperte](open-questions.md).
- Vulnerabilità nelle librerie di terze parti o negli SDK della piattaforma. Segnalatele ai fornitori; comunicatecele solo
se il modo in cui utilizziamo la libreria crea un impatto distinto.
- Funzionalità mancanti, tra cui l'assenza di sincronizzazione cloud, ripristino dell'account o
l'applicazione delle licenze. Sono intenzionali.
- Risultati che richiedono la modifica del pacchetto dell'app, la sua nuova firma o la disabilitazione delle protezioni del sistema operativo.

---

##zona di sicurezza

Non intraprenderemo azioni legali e non segnaleremo l'utente a una piattaforma per attività di ricerca sulla sicurezza
che:

- rimanga nell'ambito di applicazione di cui sopra,
- utilizza account, dispositivi e vault di tua proprietà o che sei autorizzato a testare,
- evita violazioni della privacy, distruzione dei dati e degrado del servizio,
- ci conceda un tempo ragionevole per risolvere il problema prima della divulgazione pubblica, e
- non esfiltri dati oltre il minimo necessario per dimostrare il risultato.

Se non siete sicuri che la vostra ricerca rientri in questa dichiarazione, chiedete prima tramite il
canale privato.

---

##Cosa aspettarsi

Obiettivi, non impegni contrattuali. Ratificato il 28/10/2026; revisionato annualmente.

|Fase|Target|
|-------|--------|
|Conferma la segnalazione|5 giorni lavorativi|
|Valutazione iniziale e gravità|10 ore lavorative|
|Piano di risoluzione o mitigazione per un problema confermato|30 giorni per gravità elevata|
|Divulgazione pubblica coordinata|Di comune accordo, normalmente 90 giorni dopo la relazione|

Vi comunicheremo se un obiettivo non verrà raggiunto e perché. Vi citeremo nel rapporto, a meno che
ci chiedete di non farlo.

Gli avvisi sono pubblicati tramite gli Avvisi di sicurezza di GitHub su questo repository, con un CVE
richiesto laddove il risultato lo giustifichi.

##Nessun programma di bug bounty

Al momento non esiste alcun programma di ricompense retribuite. Non vogliamo insinuare che ne esista uno. Le segnalazioni sono
comunque gradite, vengono lette dai manutentori e vengono riconosciute.

---

##Tutte le versioni supportate

|Rilascia riga|Stato|Correzioni di sicurezza|
|--------------|--------|----------------|
|2.3.x|Aggiornato|Sì|
|2.2.x|Rimpiazzato|Solo correzioni critiche, a nostra discrezione|
|2,0 – 2,1|Fine vita|No|

Aggiorna tramite lo store della piattaforma. Una modifica della custodia delle chiavi riscrive il record di wrap e mai
contenuto del vault, quindi l'aggiornamento non comporta la nuova crittografia o il rischio per le voci esistenti — vedere
[M2](milestones/m2-hardware-root-of-trust.md#36-upgrade-path).
