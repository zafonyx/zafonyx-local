# FAQ enterprise

Risposte in forma di procurement per un acquirente commerciale. Ogni risposta è breve e punta al
documento che contiene il dettaglio, così un questionario si compila senza call commerciali e
senza NDA.

| | |
|---|---|
| **Document status** | Public |
| **Si applica a** | Dalla 2.0 alla 2.4.1 (Shipped); le voci Planned sono indicate |
| **Da usare con** | [cryptography](cryptography.md), [threat model](threat-model.md), [data protection](data-protection.md), [assurance](assurance.md) |

---

## 1. Da qui: che tipo di prodotto è

La maggior parte dei questionari fornitore presuppone un servizio. Questo è un’applicazione locale, quindi un ampio
blocco di domande standard è «non applicabile» anziché risposto.

| Domanda | Risposta |
|----------|--------|
| Dove sono ospitati i dati del cliente? | Sul dispositivo del cliente. Nessun servizio memorizza dati del vault — `DAT-01` |
| Quali regioni elaborano i dati del cliente? | Nessuna regione elabora dati del vault; non lasciano il dispositivo. La build single-machine registra un ordine e un entitlement con il servizio di pagamento del vendor |
| Chi sono i subprocessori? | Nessuno per i contenuti del vault. Gli store di piattaforma gestiscono gli acquisti, oppure per la build single-machine lo fa il servizio di pagamento del vendor; un crash reporter opzionale riceve solo dati di crash — `DAT-08`, `DAT-11` |
| Qual è il periodo di conservazione dei dati? | Quello che il cliente mantiene in locale. Non esiste alcuna copia lato server dei dati del vault — `DAT-09` |
| Potete accedere al nostro vault? | No. La vault key non lascia mai il dispositivo — `CRY-01` |
| Potete produrre dati su richiesta legale? | Non conserviamo dati del vault da produrre. È un fatto strutturale, non una promessa di policy — `DAT-01` |
| Quali sono RTO/RPO per un’interruzione del servizio? | Non applicabile: non esiste un servizio la cui interruzione influenzi il vault. La disponibilità è limitata dal dispositivo |

**Se una riga del questionario non può essere «non applicabile», dichiaratelo per iscritto invece di
indovinare.** Una risposta errata sul modulo è peggio di un vuoto.

---

## 2. Distribuzione e piattaforme

| Domanda | Risposta |
|----------|--------|
| Quali piattaforme? | Windows, macOS, iOS/iPadOS e Android, da un’interfaccia condivisa. Linux è planned; non esiste un vault web e nessuno è previsto nel breve periodo |
| Esiste agent, estensione browser o servizio in background? | Nessun componente server che gestite voi e nessuna estensione browser obbligatoria. Su macOS e Windows l’app include un SSH agent che firma tramite il vault dopo approvazione per richiesta. Password Autofill usa il provider del sistema operativo su Apple e Android; su Windows, i campi della voce sono predisposti per un’estensione browser non ancora distribuita, e oggi è disponibile l’auto-type integrato nell’app |
| Come si distribuisce in enterprise? | Installazione per dispositivo tramite la distribuzione app normale della piattaforma. Nessuna build MDM dedicata; vale la gestione standard della piattaforma |
| Richiede un account? | No. Non c’è sistema di account; il vault si apre direttamente, e Profile contiene informazioni di utilizzo locali più Ripristina acquisti — `DAT-07` |
| Funziona offline? | Sì, incluso lo sblocco a pagamento una volta verificato l’entitlement — dallo store di piattaforma, oppure per la build single-machine da un controllo precedente sull’endpoint di entitlement del vendor |
| C’è una console admin? | No, e non è prevista. Non esiste un punto centrale con dati del vault o elenchi utenti |
| Come arrivano gli aggiornamenti? | Tramite gli store di piattaforma, che li firmano — `ASR-05`. La build single-machine legge inoltre una definizione di aggiornamento dall’endpoint di aggiornamento del vendor |
| Possiamo bloccare una versione? | Secondo la gestione app della vostra piattaforma; una linea superata riceve solo fix critici |

---

## 3. Crittografia

| Domanda | Risposta |
|----------|--------|
| Cosa protegge i segreti a riposo? | AES-256-GCM, per segreto, nonce nuovo ogni volta — incluse chiavi private SSH, segreti delle chiavi API e chiavi private delle coppie di chiavi — `CRY-04` |
| Dove vive la vault key? | Mai a riposo non avvolta; avvolta da una chiave non esportabile nel security chip del dispositivo o nel keystore del SO — `CRY-01`, `CRY-13` |
| La chiave esce senza azione utente? | No, sui livelli chip-backed. La presenza è richiesta una volta per avvio app — `CRY-13` |
| È post-quantum? | L’handshake di trasferimento usa ML-KEM-768, effimero per sessione — `CRY-06`. Il cifrario simmetrico del vault non è coinvolto in quella classe di attacco |
| Quale KDF protegge un file di backup? | Argon2id, memory-hard, parametri nel contenitore e controllati a limiti prima dell’uso — `CRY-05` |
| È validato FIPS? | No. Si seguono standard nominati; nessuna validazione dichiarata — [assurance §3](assurance.md#3-cosa-non-è-verificato) |
| Potete rifare la chiave del nostro vault? | No. La vault key è long-lived per design e non esiste escrow — `CRY-02` |
| Cosa succede se il dispositivo finisce in un lago? | I dati sono persi. Non esiste recovery path, per design |

---

## 4. Controllo accessi e autenticazione

| Domanda | Risposta |
|----------|--------|
| Come si autenticano gli utenti al vault? | Biometrica del SO, device credential o application PIN, secondo il livello supportato dal dispositivo |
| SSO o SAML disponibili? | No. Non gestiamo alcun servizio di identità e non esiste un’identità centrale da asserire |
| MFA disponibile? | Il vault non ha login remoto basato su password da proteggere. Il gate di presenza è il controllo; i codici temporali servono agli account dell’utente, non al nostro prodotto |
| Come è gestita la separazione dei privilegi? | L’app gira come l’utente; la separazione è tra utente e confine del security chip, non tra ruoli app — [threat model §2](threat-model.md#2-confini-di-fiducia) |
| Come si usano le chiavi SSH? | Archiviate come voci del vault di tipo chiave SSH. Su macOS e Windows, l’SSH agent facoltativo firma con esse dopo approvazione per richiesta e cancella la chiave dalla memoria di lavoro; gli host indicati su una voce limitano quali server ricevono quella chiave. iOS e Android archiviano voci di chiavi SSH ma non eseguono l’agent |
| Cosa succede dopo tentativi PIN falliti ripetuti? | Un numero limitato di fallimenti attiva un cooldown; un livello chip-backed rispetta anche il limite hardware di retry. Le soglie esatte sono trattenute — vedi il [modello di disclosure](documentation-set.md#modello-di-disclosure) |

---

## 5. Protezione dati e privacy

| Domanda | Risposta |
|----------|--------|
| Quali dati personali raccogliete? | Nessuno tramite il prodotto. Niente telemetria, analytics o identificatore pubblicitario — `DAT-03` |
| C’è telemetry da disabilitare? | Non c’è product analytics. Il crash reporting è attivo di default e si disattiva in Impostazioni; esclude i dati del vault — `DAT-04` |
| Come sono cifrati i dati in transito? | I payload di trasferimento sono sigillati sotto sessione post-quantum autenticata — `CRY-07` |
| Come sono cifrati i dati a riposo? | Cifratura autenticata per segreto, più store relazionale cifrato — `CRY-04`, `CRY-11` |
| Supportate requisiti di data residency? | Non esistono dati del vault su un server da collocare in una regione. I record di ordine ed entitlement della build single-machine risiedono presso il servizio di pagamento |
| Come eliminiamo i nostri dati? | In locale: eliminare record, reset esplicito o rimuovere app data. La disinstallazione può lasciare dati su alcune piattaforme: reset prima — `DAT-09` |
| Siete conformi GDPR? | Non facciamo claim di conformità in pubblico. L’architettura riduce i dati personali quasi a zero; valutatelo nel vostro regime — [data protection §7](data-protection.md#7-postura-di-conformità-dichiarata-chiaramente) |

---

## 6. Gestione vulnerabilità e assurance

| Domanda | Risposta |
|----------|--------|
| Avete una policy di disclosure? | Sì — [SECURITY.md](SECURITY.md), allineata a ISO/IEC 29147 e ISO/IEC 30111 |
| Quanto tempo per l’acknowledgment? | Target 5 giorni lavorativi; assessment 10; fix alta gravità 30. Target, non impegni — [assurance §5](assurance.md#5-gestione-delle-vulnerabilità) |
| Siete sottoposti ad audit? | Non ancora. Nessun SOC 2, ISO/IEC 27001, report penetration-test — `ASR-04` |
| Avete un bug bounty? | No, e non è implicato |
| Possiamo vedere la SBOM? | Non ancora pubblicata; su richiesta, pubblicazione pianificata — [assurance §3](assurance.md#3-cosa-non-è-verificato) |
| Seguite un secure development lifecycle? | Lo sviluppo segue il vocabolario NIST SP 800-218; nessuna certificazione dichiarata |
| Se un finding contraddice un claim pubblicato? | Si corregge la documentazione insieme al codice — `ASR-08` |

---

## 7. Cosa rispondiamo e non rispondiamo in pubblico

**Rispondiamo in pubblico, in questi documenti**: primitive e parametri a livello di classe, livelli di
custodia delle chiavi, copertura threat, egress paths, terze parti, rischio residuo, stato release.

**Rispondiamo sotto accordo scritto** — vedi
[assurance §6](assurance.md#6-prove-sotto-nda): dettaglio custodia per piattaforma, evidenze di test,
schema e wire format per integratori, percorso guidato dell’architettura, elenco dei problemi noti.

**Non rispondiamo mai**: ciò che permetterebbe di mirare una build specifica, o dichiarazioni di conformità
senza assessment.

---

## 8. Commerciale e ciclo di vita

| Domanda | Risposta |
|----------|--------|
| Modello di licenza | Piano gratuito con limiti su voci e trasferimenti; un acquisto una tantum tramite gli store di piattaforma, oppure direttamente per la build single-machine, sblocca conteggi e trasferimenti illimitati ed è ripristinabile dopo reinstall. Nessun abbonamento |
| La licenza è imposta lato server? | No. L’entitlement è verificato con lo store di piattaforma, oppure per la build single-machine con l’endpoint di entitlement del vendor; il vault stesso non dipende mai dalla riuscita di quel controllo |
| Canale di supporto | Issue tracker pubblico di questo repository per domande sulla documentazione; canale privato in [SECURITY.md](SECURITY.md) per vulnerabilità |
| Roadmap | 2.3.4 Password Autofill, 2.3.8 tipi di voce del vault e SSH agent, e 2.4.0 passkey (tutti Shipped); 2.5.0 carte bancarie wallet e record backup criptovalute (Planned) — vedi [milestones](milestones/00-overview.md) |
| Se il vendor scompare | Il vault è locale e il formato è documentato a livello design; i contenitori backup sono autocontenuti. La leggibilità a lungo termine dipende dalla stabilità del formato ciphertext e, per uno sblocco a pagamento, dalla disponibilità dello store o da un entitlement già verificato — `CRY-02` |

---

## 9. Provenance

Le risposte consolidano [cryptography](cryptography.md), [threat model](threat-model.md),
[data protection](data-protection.md), [assurance](assurance.md) e i documenti milestone.
Non si riproducono materiale commerciale, contratti o risposte interne a questionari.