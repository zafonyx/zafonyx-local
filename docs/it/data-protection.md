# Protezione dei dati

Cosa memorizza Zafonyx Local, dove, cosa può uscire dal dispositivo e quali terze parti sono
coinvolte. Scritto per un responsabile privacy o revisore legale che valuta un prodotto local-first,
non un servizio cloud.

| | |
|---|---|
| **Document status** | Public |
| **Si applica a** | 2.0–2.4.1 (Shipped); le voci Planned sono indicate |
| **Claim identifiers** | `DAT-nn` |
| **Punto chiave** | Nessun servizio memorizza dati del vault, quindi gran parte delle domande privacy vendor si risolvono con «non applicabile»; la build single-machine ha endpoint di ordine ed entitlement che conservano record, mai contenuti del vault — `DAT-11` |

Questo documento descrive come il prodotto è progettato per gestire i dati. Non è un parere legale,
e l’assenza di certificazione è dichiarata anziché attenuata — vedere [assurance](assurance.md).

---

## 1. Posizione strutturale

**`DAT-01`** Il prodotto non opera alcun server che memorizzi dati del vault, segreti o dati account.
Non c’è sistema di account, vault cloud, sincronizzazione cloud, chiave lato server, escrow, recupero
da parte del vendor né backup remoto. La sincronizzazione sulla rete locale e la condivisione
unidirezionale spostano dati solo tra i dispositivi dell’utente. L’organizzazione che produce
Zafonyx Local quindi non detiene, non elabora e non ha accesso al vault di un cliente, e non può
produrlo su richiesta — inclusa una richiesta da noi a un cliente, o da un cliente a noi.

Per la build single-machine esiste un piccolo insieme di endpoint di servizio — una definizione di
aggiornamento, un’API di ordine e pagamento e un controllo di entitlement del dispositivo.
Conservano record di ordine ed entitlement, mai contenuti del vault. Sono elencati per host in
[data-monitor §8](data-monitor.md#8-i-nomi-server-attesi-allow-list) e nel §3 seguente.

Ne seguono tre conseguenze, risposta a una grande quota di un questionario vendor standard:

1. Non esiste un responsabile del trattamento sul contenuto del vault, perché nessun contenuto del vault è trasmesso.
2. Non esiste trasferimento transfrontaliero dei dati del vault, perché non esiste trasferimento.
3. Non esiste periodo di conservazione lato server per i dati del vault, perché non esiste copia
   lato server. La conservazione di un vault è ciò che l’utente mantiene sul proprio dispositivo. I
   record di ordine ed entitlement conservati dall’endpoint di pagamento hanno una propria
   conservazione — vedere §5.

**`DAT-02`** L’organizzazione non è titolare né responsabile del trattamento dei contenuti del vault. L’utente detiene
i propri dati; la chiave del vault non lascia mai il suo dispositivo.

---

## 2. Inventario dati

| Dato | Memorizzato sul dispositivo | Cifrato | Può uscire dal dispositivo |
|------|------------------|-----------|----------------------|
| Password, seed TOTP, chiavi private passkey, chiavi private SSH, segreti chiave API, chiavi private di coppie di chiavi, segreti carte (Planned), materiale recupero crypto (Planned) | Sì | Sì, per record | Solo dentro un contenitore sigillato creato o inviato dall’utente |
| Nomi categoria, titoli voci, note, username, target host SSH, endpoint API, chiavi pubbliche | Sì | Metadata riservati, non cifrati singolarmente a riposo | Solo dentro un contenitore sigillato |
| Copia locale Autofill (piattaforme Apple, usata dall’estensione Autofill di sistema) | Sì | Sigillata sotto una chiave derivata per scopo; limitata ai campi login necessari per offrire e compilare | Mai; cancellata quando il vault si blocca o Autofill viene disattivato |
| Vault key | No — solo in memoria dopo presenza | n/a | Mai |
| Wrap record | Sì | Contiene solo la chiave wrappata | Mai |
| Application PIN | Nessuna copia leggibile | Sigillato da hardware dove disponibile | Mai |
| Backup passphrase | No | Mai memorizzata | Mai |
| Pairing token | Mostrato, non memorizzato | n/a | Mai trasmesso |
| Purchase entitlement | Build store: detenuto dallo store di piattaforma. Build single-machine: detenuto dal dispositivo, confermato con l’endpoint di entitlement del vendor | n/a | Build store: solo allo store che l’ha emesso. Build single-machine: una query di entitlement a `app.circlecoin.me` |
| Crash e dati diagnostici | Attivi di default; opt-out in Impostazioni | Nessun dato del vault | Sì, al provider crash se abilitato |
| Usage analytics | **Nessuna raccolta** | n/a | n/a |

**`DAT-03`** Nessuna analytics di prodotto è raccolta. Nessun SDK analytics prodotto, nessun
tracciamento del comportamento, nessun identificatore pubblicitario.

**`DAT-04`** Il crash reporting è opzionale, attivo di default, disattivabile in Impostazioni.
Esclude contenuti vault, password, chiavi private, segreti API, clipboard, PIN, seed e metadata. Il
payload è limitato a quanto serve a riprodurre un crash.

---

## 3. Percorsi di uscita

Esistono sette percorsi: azioni avviate dall’utente (esportazione backup, trasferimento LAN o
condivisione unidirezionale), crash reporting attivo di default (opt-out in Impostazioni), flussi
acquisto store imposti dalla piattaforma e chiamate ai servizi propri della build single-machine —
una definizione di aggiornamento, un’API di ordine e pagamento e un controllo di entitlement del
dispositivo. Nulla altro esce dal dispositivo.

| Percorso | Attivatore | Contenuto | Protezione |
|------|---------|---------|------------|
| Esportazione file backup | Azione utente | Contenitore intero sigillato | Sigillato sotto chiave derivata da passphrase; nessun metadata in chiaro; destinazione scelta dall’utente |
| Trasferimento LAN o condivisione unidirezionale | Azione utente, per sessione | Categorie selezionate e i loro record, inclusi i loro segreti | Sessione post-quantum autenticata; consegna monouso; unidirezionale imposto dal mittente |
| Acquisto piattaforma | Azione utente | Transazione store, come per ogni app a pagamento | Interamente dallo store sotto i suoi termini |
| Crash report | Attivo di default; opt-out utente | Stack e dati ambiente, nessun dato vault | Unico terzo che riceve qualcosa |
| Definizione di aggiornamento (build single-machine) | Al controllo di un aggiornamento o al caricamento della schermata di aggiornamento | Una query di versione; nessun dato del vault | Richiesta HTTPS a `app.passwordsafevault.com`; la risposta descrive solo la schermata di aggiornamento |
| Ordine e pagamento (build single-machine) | Azione utente, all’acquisto dell’app | Metadata di ordine e pagamento; nessun dato del vault | Richiesta HTTPS a `api.circlecoin.me`; il flusso di pagamento è quello proprio di quel servizio |
| Controllo di entitlement (build single-machine) | Al controllo da parte dell’app se questo dispositivo ha pagato | Una query di entitlement del dispositivo; nessun dato del vault | Richiesta HTTPS a `app.circlecoin.me` |

**`DAT-05`** Il PIN di blocco dispositivo non è trasmesso, non è credenziale di trasferimento e non è
memorizzato in forma leggibile. La condivisione usa un PIN di sessione per share mostrato sul
dispositivo mittente.

**`DAT-06`** Un file di backup è sotto controllo utente nel momento in cui è scritto. Dove è conservato,
chi può leggerlo e per quanto tempo sono decisioni dell’utente, non nostre. Una passphrase debole
indebolisce il contenitore indipendentemente dal KDF.

---

## 4. Terze parti

| Parte | Ruolo | Dati ricevuti |
|-------|------|---------------|
| Apple App Store, Google Play, Microsoft Store | Elaborano l’acquisto una tantum e il restore | Dati transazione e entitlement, come per ogni app a pagamento |
| Provider crash reporting opzionale | Riceve payload crash mentre il reporting è attivo (attivo di default; opt-out Impostazioni) | Dati tecnici crash, mai dati vault |
| Servizio di ordine e pagamento (build single-machine) | Elabora l’ordine, riscuote il pagamento e registra l’entitlement | Metadata di ordine ed entitlement, come per qualsiasi acquisto diretto; mai dati del vault |
| Endpoint della definizione di aggiornamento (build single-machine) | Serve la definizione della schermata di aggiornamento | La query di versione; mai dati del vault |

**`DAT-07`** Non c’è sistema di account né social sign-in. Il vault si apre direttamente, e Profile
serve per informazioni di utilizzo locali e Ripristina acquisti, non come login a Zafonyx Local.
Dove un acquisto usa un account dello store di piattaforma, quell’account è tra l’utente e lo store
di piattaforma ed è usato solo per pagamento e ripristino; nessun identity provider riceve dati dal
prodotto.

**`DAT-08`** Nessun’altra terza parte è coinvolta oltre alle righe precedenti. Nessun fornitore di
analytics, rete pubblicitaria, intermediario di dati o sub-responsabile del trattamento sul
contenuto del vault.

**`DAT-11`** L’insieme completo dei nomi server contattati dall’app è pubblicato in
[data-monitor §8](data-monitor.md#8-i-nomi-server-attesi-allow-list). Nessuno di essi riceve
contenuti del vault, metadata delle voci o la chiave del vault. Una connessione attribuita al
processo dell’app che nomini qualsiasi altro server è inattesa e va segnalata tramite
[SECURITY.md](SECURITY.md).

---

## 5. Conservazione ed eliminazione

| Situazione | Cosa succede |
|-----------|--------------|
| Uso normale | I dati restano sul dispositivo finché l’utente non li cancella |
| Eliminazione voce o record | Il record è rimosso dallo store |
| Copia Password Autofill | Su piattaforme Apple, cancellata quando il vault si blocca o Autofill viene disattivato; su Android, Autofill richiede lo sblocco mentre il vault è bloccato; rimossa con i dati dell’app |
| Reset esplicito | L’utente conferma, poi vault e wrap record sono rimossi |
| Disinstallazione app | Se i dati app vengono rimossi dipende dalla piattaforma; trattatelo come non garantito e resettate prima di disinstallare |
| Crash report | Conservati dal provider secondo la sua policy; noi non riceviamo dati vault da conservare |
| Dati lato server | Non esistono dati del vault. I record di ordine ed entitlement per la build single-machine sono detenuti dal servizio che ha elaborato l’ordine |

**`DAT-09`** Non c’è wipe silenzioso né cancellazione automatica del vault. Un vault corrotto o non
apribile produce una spiegazione e un reset esplicito confermato — mai automatico. Vedere
[M3 §3.5](milestones/m3-encrypted-data-store.md#35-guasti-e-reset).

---

## 6. Diritti e richieste

Poiché l’organizzazione non detiene dati vault cliente, il flusso di accesso soggetto usuale non
si applica ai contenuti del vault:

- **Accesso** — l’utente ha già i dati sul proprio dispositivo.
- **Cancellazione** — locale: cancellare record, resettare il vault o rimuovere dati app.
- **Portabilità** — il contenitore di backup è l’export. È un documento sigillato, non un dump
  plaintext, per design.
- **Rettifica** — l’utente modifica i propri record.
- **Opposizione al trattamento** — non c’è elaborazione del contenuto vault a cui opporsi.

**`DAT-10`** Una richiesta che non possiamo soddisfare riguarda dati che non deteniamo. Quando una
richiesta concerne i dati limitati che gestiamo — un record acquisto presso uno store di
piattaforma, un record d’ordine presso il servizio di pagamento o un crash inviato con reporting
attivo — la via più rapida è lo store di piattaforma, il servizio di pagamento o il processo del
provider crash.

---

## 7. Postura di conformità, dichiarata chiaramente

- **Nessuna certificazione è rivendicata.** Nessun report SOC 2, certificato ISO/IEC 27001, validazione
  FIPS 140-3. Vedere [assurance](assurance.md).
- **Il design è data-minimising per architettura**, non per policy: nessun server detiene dati del
  vault o una chiave, quindi non ci sono database del vault da violare né chiavi da citare in
  subpoena. Gli endpoint di ordine ed entitlement conservano record, mai contenuti del vault.
- **Gli obblighi propri del cliente** — registri di trattamento, DPIA, registri vendor — di solito
  si soddisfano con «nessun dato esce dal dispositivo salvo azione esplicita utente», ma va verificato
  sul proprio regime anziché affidarsi a questa pagina.
- **Non descriviamo il prodotto come conforme a una normativa specifica.** Qualsiasi affermazione del
  genere appartiene a un accordo firmato, non a un documento pubblico.

---

## 8. Provenance

Consolida i fatti sul flusso dati pubblicati per milestone — in particolare
[M0 §3.4](milestones/m0-foundation.md#34-insieme-di-funzionalità) per la posizione senza account,
[M1 §3.3](milestones/m1-secret-safe-vault.md#33-igiene-della-clipboard) per la gestione clipboard,
[M2](milestones/m2-hardware-root-of-trust.md) per il PIN e la custodia hardware delle chiavi,
[M4](milestones/m4-zero-trust-transfer.md) per i due percorsi di uscita,
[M7](milestones/m7-passkeys.md) per le chiavi private passkey, e le funzionalità Shipped 2.3.4–2.3.8
(Password Autofill, tipi di voce del vault, SSH agent) — più l’invariante local-first
in [00-overview §3](milestones/00-overview.md#3-invarianti-trasversali). Nessun diagramma interno
né contratto vendor è riprodotto.