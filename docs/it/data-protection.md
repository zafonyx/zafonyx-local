# Protezione dei dati

Cosa memorizza Zafonyx Local, dove, cosa può uscire dal dispositivo e quali terze parti sono
coinvolte. Scritto per un responsabile privacy o revisore legale che valuta un prodotto local-first,
non un servizio cloud.

| | |
|---|---|
| **Document status** | Public |
| **Si applica a** | 2.0–2.3.5 (Shipped); le voci Planned sono indicate |
| **Claim identifiers** | `DAT-nn` |
| **Punto chiave** | Non esiste un servizio che memorizza dati cliente, quindi gran parte delle domande privacy vendor si risolvono con «non applicabile» |

Questo documento descrive come il prodotto è progettato per gestire i dati. Non è un parere legale,
e l’assenza di certificazione è dichiarata anziché attenuata — vedere [assurance](assurance.md).

---

## 1. Posizione strutturale

**`DAT-01`** Il prodotto non opera alcun server che memorizzi dati del vault, segreti o dati account.
Non c’è sync cloud, chiave lato server, escrow né backup remoto. L’organizzazione che produce
Zafonyx Local quindi non detiene, non elabora e non ha accesso al vault di un cliente, e non può
produrlo su richiesta — inclusa una richiesta da noi a un cliente, o da un cliente a noi.

Ne seguono tre conseguenze, risposta a una grande quota di un questionario vendor standard:

1. Non esiste un responsabile del trattamento sul contenuto del vault, perché nessun contenuto del vault è trasmesso.
2. Non esiste trasferimento transfrontaliero dei dati del vault, perché non esiste trasferimento.
3. Non esiste periodo di conservazione lato server, perché non esiste copia lato server. La conservazione
   è ciò che l’utente mantiene sul proprio dispositivo.

**`DAT-02`** L’organizzazione non è titolare né responsabile del trattamento dei contenuti del vault. L’utente detiene
i propri dati; la chiave del vault non lascia mai il suo dispositivo.

---

## 2. Inventario dati

| Dato | Memorizzato sul dispositivo | Cifrato | Può uscire dal dispositivo |
|------|------------------|-----------|----------------------|
| Password, seed TOTP, segreti carte, materiale recupero crypto | Sì | Sì, per record | Solo dentro un contenitore sigillato creato o inviato dall’utente |
| Nomi categoria, titoli voci, note | Sì | Metadata riservati, non cifrati singolarmente a riposo | Solo dentro un contenitore sigillato |
| Vault key | No — solo in memoria dopo presenza | n/a | Mai |
| Wrap record | Sì | Contiene solo la chiave wrappata | Mai |
| Application PIN | Nessuna copia leggibile | Sigillato da hardware dove disponibile | Mai |
| Backup passphrase | No | Mai memorizzata | Mai |
| Pairing token | Mostrato, non memorizzato | n/a | Mai trasmesso |
| Purchase entitlement | Detenuto dallo store di piattaforma | n/a | Solo allo store che l’ha emesso |
| Crash e dati diagnostici | Attivi di default; opt-out in Impostazioni | Nessun dato del vault | Sì, al provider crash se abilitato |
| Usage analytics | **Nessuna raccolta** | n/a | n/a |

**`DAT-03`** Nessuna analytics di prodotto è raccolta. Nessun SDK analytics prodotto, nessun
tracciamento del comportamento, nessun identificatore pubblicitario.

**`DAT-04`** Il crash reporting è opzionale, attivo di default, disattivabile in Impostazioni.
Esclude contenuti vault, password, clipboard, PIN, seed e metadata. Il payload è limitato a quanto
serve a riprodurre un crash.

---

## 3. Percorsi di uscita

Esistono quattro percorsi: azioni avviate dall’utente, crash reporting attivo di default (opt-out in
Impostazioni), o flussi acquisto store imposti dalla piattaforma. Nulla altro esce dal dispositivo.

| Percorso | Attivatore | Contenuto | Protezione |
|------|---------|---------|------------|
| Esportazione file backup | Azione utente | Contenitore intero sigillato | Sigillato sotto chiave derivata da passphrase; nessun metadata in chiaro; destinazione scelta dall’utente |
| Trasferimento LAN o condivisione unidirezionale | Azione utente, per sessione | Categorie selezionate e i loro segreti | Sessione post-quantum autenticata; consegna monouso; unidirezionale imposto dal mittente |
| Acquisto piattaforma | Azione utente | Transazione store, come per ogni app a pagamento | Interamente dallo store sotto i suoi termini |
| Crash report | Attivo di default; opt-out utente | Stack e dati ambiente, nessun dato vault | Unico terzo che riceve qualcosa |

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
| Provider social sign-in opzionali (Google, Apple) | Solo se l’utente sceglie quel sign-in per la superficie profilo | Il fatto del sign-in e il profilo base che il provider condivide |

**`DAT-07`** Il social sign-in è opzionale e riguarda solo account e superficie profilo. Il vault
funziona pienamente in modalità ospite e nessuna funzione vault dipende da un account connesso. Un utente
che non si connette non invia nulla a un identity provider.

**`DAT-08`** Nessun’altra terza parte è coinvolta. Nessun fornitore di analytics, rete pubblicitaria,
intermediario di dati o sub-responsabile del trattamento sul contenuto del vault.

---

## 5. Conservazione ed eliminazione

| Situazione | Cosa succede |
|-----------|--------------|
| Uso normale | I dati restano sul dispositivo finché l’utente non li cancella |
| Eliminazione voce o record | Il record è rimosso dallo store |
| Reset esplicito | L’utente conferma, poi vault e wrap record sono rimossi |
| Disinstallazione app | Se i dati app vengono rimossi dipende dalla piattaforma; trattatelo come non garantito e resettate prima di disinstallare |
| Crash report | Conservati dal provider secondo la sua policy; noi non riceviamo dati vault da conservare |
| Dati lato server | Non esistono |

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

**`DAT-10`** Una richiesta che non possiamo soddisfare riguarda dati che non deteniamo. Per i dati
limitati che gestiamo — un record acquisto nello store, o un crash inviato con reporting attivo —
la via più rapida è lo store di piattaforma o il processo del provider crash.

---

## 7. Postura di conformità, dichiarata chiaramente

- **Nessuna certificazione è rivendicata.** Nessun report SOC 2, certificato ISO/IEC 27001, validazione
  FIPS 140-3. Vedere [assurance](assurance.md).
- **Il design è data-minimising per architettura**, non per policy: nessun server da misconfigurare,
  nessun database da violare, nessuna chiave da citare in subpoena.
- **Gli obblighi propri del cliente** — registri di trattamento, DPIA, registri vendor — di solito
  si soddisfano con «nessun dato esce dal dispositivo salvo azione esplicita utente», ma va verificato
  sul proprio regime anziché affidarsi a questa pagina.
- **Non descriviamo il prodotto come conforme a una normativa specifica.** Qualsiasi affermazione del
  genere appartiene a un accordo firmato, non a un documento pubblico.

---

## 8. Provenance

Consolida i fatti sul flusso dati pubblicati per milestone — in particolare
[M0 §3.4](milestones/m0-foundation.md#34-insieme-di-funzionalità) per la superficie account opzionale,
[M1 §3.3](milestones/m1-secret-safe-vault.md#33-igiene-della-clipboard) per la clipboard,
[M2](milestones/m2-hardware-root-of-trust.md) per il PIN, e
[M4](milestones/m4-zero-trust-transfer.md) per i due percorsi di uscita — più l’invariante local-first
in [00-overview §3](milestones/00-overview.md#3-invarianti-trasversali). Nessun diagramma interno
né contratto vendor è riprodotto.