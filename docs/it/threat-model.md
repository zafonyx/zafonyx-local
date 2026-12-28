# Modello di minaccia

Contro chi difende Zafonyx Local, quali asset protegge, dove cadono i confini di fiducia e cosa
deliberatamente non difende.

| | |
|---|---|
| **Document status** | Public |
| **Si applica a** | 2.0–2.4.1 (Shipped); le voci Planned sono indicate |
| **Claim identifiers** | `THR-nn` |
| **Metodo** | Modello basato sugli asset con categorie STRIDE per confine di fiducia |

Questa è una sintesi per la revisione, non un sostituto della vostra valutazione. Se questo
documento e [open questions](open-questions.md) divergono, prevale la limitazione.

---

## 1. Asset

| Asset | Perché conta | Dove vive |
|-------|--------------|-----------|
| Segreti del vault | Password di login, seed authenticator, chiavi private SSH, segreti delle chiavi API, chiavi private delle coppie di chiavi, chiavi private passkey, segreti delle carte (Planned), materiale di recupero crypto (Planned) | Ciphertext su disco; plaintext solo in buffer cancellabile alla rivelazione |
| Metadata del vault | Nomi categoria, titoli voci, note, username, target host, endpoint API, chiavi pubbliche, conteggi | Riservato, memorizzato come metadata; sigillato dentro un contenitore di backup |
| Vault key | Una chiave da 32 byte apre tutto | Mai a riposo non wrappata; rilasciata solo dopo presenza utente |
| Device credential | Sblocca l’app; può sigillare una copia del PIN | Mai trasmessa, mai usata come credenziale di trasferimento |
| Passphrase di backup | L’unica chiave di un contenitore uscito dal dispositivo | Nota solo all’utente; nessun escrow, nessun recupero |
| Pairing token | Porta l’entropia per una sessione di trasferimento | Mostrato localmente, mai trasmesso |
| Chiavi private passkey | Autenticazione verso relying party | Ciphertext a riposo; plaintext solo durante la firma |
| Concessioni SSH agent | Approvazioni memorizzate per la durata di un processo | Solo in memoria; rimosse quando il vault si blocca o l’agent viene disattivato |
| Copia Autofill locale (Apple) | Campi login che l’estensione Autofill di sistema può offrire | Sigillata sotto una chiave derivata per scopo sul dispositivo; cancellata quando il vault si blocca o Autofill viene disattivato |
| Stato entitlement | Se le superfici a pagamento sono sbloccate | Store di piattaforma, oppure per la build single-machine il servizio di pagamento del vendor; mai dati del vault |

**`THR-01`** La riservatezza di un segreto include i suoi metadata. Un nome di categoria o un titolo
di voce è trattato come riservato quanto la password accanto.

---

## 2. Confini di fiducia

```
┌──────────────────────────────────────────────────────────┐
│ Dispositivo                                              │
│  ┌──────────────────────────┐   ┌─────────────────────┐  │
│  │ Processo app             │   │ Confine di sicurezza│  │
│  │  vault key (in memoria)  │──►│  non esportabile    │  │
│  │  buffer segreti cancellabili│ │  chiave di wrapping│  │
│  └──────────────────────────┘   └─────────────────────┘  │
│  ┌──────────────────────────┐                            │
│  │ Storage locale           │                            │
│  │  ciphertext · wrap record│                            │
│  └──────────────────────────┘                            │
└──────────────────────────────────────────────────────────┘
        │                                   │
        │ rete non fidata                   │ store / servizio di pagamento
        ▼                                   ▼
   peer di pairing / osservatore LAN    entitlement di acquisto
```

| Confine | Attraversarlo richiede | Cosa espone un fallimento |
|----------|----------------------|------------------------|
| Utente → app | Biometrica OS, credenziale dispositivo o PIN applicazione | Vault sbloccato per quella sessione |
| App → confine di sicurezza | Un’operazione su chiave che il confine esegue, mai export della chiave | Nulla: la wrapping key non può essere letta |
| App → storage locale | Nulla; chiunque giri come l’utente può leggere i file | Solo ciphertext e wrap record |
| App → rete | Un trasferimento esplicito avviato dall’utente, oppure la chiamata di aggiornamento, ordine o entitlement della build single-machine | Un payload sigillato monouso; una query di versione o di entitlement, o metadata d’ordine |
| App → store di piattaforma o servizio di pagamento | Un acquisto o restore | Stato entitlement; nessun dato del vault |

---

## 3. Avversari e copertura

| # | Avversario | Capacità | Coperto? | Come |
|---|-----------|-----------|----------|-----|
| **`THR-02`** | Ladro opportunista | Ha il dispositivo o una copia della cartella app-data; nessuna credenziale | Sì, su tier A–C | Il wrap record non si unwrap senza presenza |
| **`THR-03`** | Malware come utente loggato | Legge ogni file che l’utente può leggere; non apre l’UI | Sì, su tier A–C | Rilasciare la chiave richiede un gesto che il malware non può forgiare |
| **`THR-04`** | Attaccante offline con tier PIN app | Copia il profilo e forza il PIN | **In parte** | Solo wrap memory-hard; un PIN corto è debole. Dichiarato alla configurazione |
| **`THR-05`** | Osservatore LAN durante pairing o trasferimento | Vede ogni pacchetto | Sì | Handshake post-quantum; ogni corpo sigillato; il token non è trasmesso |
| **`THR-06`** | Ricevente malevolo di una condivisione | Ha codice pairing e PIN validi | Sì | Unidirezionale imposto dal mittente; percorso di scrittura rifiutato per la sessione |
| **`THR-07`** | Detentore di backup rubato | Ha il contenitore, non la passphrase | Sì, salvo entropia passphrase | Documento intero sigillato; nessun metadata in chiaro; KDF bounded |
| **`THR-08`** | Peer che forza uno scambio più debole | Vecchia versione protocollo, messaggi ripetuti | Sì | Gate di versione esplicito, nessun fallback; replay rifiutato |
| **`THR-09`** | Processo stesso utente durante un’operazione crypto | Inietta o aggancia con vault aperto | **No** | Rischio residuo dichiarato; vedere §5 |
| **`THR-10`** | Shoulder surfer | Fotografa lo schermo | In parte | Visualizzazione mascherata, rivelazione su richiesta, cattura schermo bloccata dove l’OS lo consente |
| **`THR-11`** | Osservatore clipboard e cronologia | Legge manager clipboard e cronologia OS | In parte | Unico percorso di copia, cancellazione limitata per tipo, cancellazione al ritorno nell’app, interruttore clipboard-off; cronologia piattaforma ripulita dove consentito, e su Windows la consegna armata digita il segreto senza scrivere nella clipboard |
| **`THR-12`** | OS o hypervisor compromesso | Controllo completo di memoria e I/O | **No** | Fuori ambito per qualsiasi design a livello applicazione |
| **`THR-14`** | Processo locale che richiede una firma SSH | Gira come l’utente loggato; chiede all’SSH agent di firmare | Sì, subordinato allo stato del vault | Il vault deve essere sbloccato; ogni richiesta chiede approvazione nell’app e conferma l’identità con l’autenticazione OS/dispositivo dove disponibile; l’approvazione memorizzata è solo in memoria fino al blocco; host facoltativi sulla voce limitano quali server ricevono la chiave; la chiave è usata solo per firmare e cancellata dopo |
| **`THR-15`** | App o sito malevolo che richiede Password Autofill | Presenta un’identità di sito o app al provider Autofill di sistema | In parte | Solo le voci login con un sito corrispondente o un’app associata sono offerte; il provider di sistema consegna il riempimento; è richiesta la presenza utente; nessuna clipboard; bloccare il vault ferma i riempimenti; i domini web falsificati non sono considerati attendibili al posto dell’allowlist del browser, e i suffissi pubblici multi-etichetta corrispondono solo in modo esatto |

---

## 4. Sintesi STRIDE

| Categoria | Esempio contro questo prodotto | Controllo |
|----------|------------------------------|---------|
| Falsificazione | Un peer falso che risponde a una richiesta di pairing | Pairing token più PIN di sessione; ogni rifiuto appare identico al peer |
| Manomissione | Alterare header di backup o corpo di trasferimento | Header interamente autenticato; ogni direzione con chiave propria; ogni modifica rifiutata |
| Ripudio | — | Non applicabile: nessuna azione lato server che tocchi il vault da ripudiare |
| Divulgazione di informazioni | Metadata in un backup; segreti in log o crash dump | Metadata sigillati con il contenuto; buffer solo byte; logging esclude i contenuti |
| Negazione del servizio | Esaurire memoria con header KDF craftato; occupare finestra pairing | Parametri verificati prima dell’uso; squatting accettato come disturbo di disponibilità |
| Elevazione dei privilegi | Leggere il wrap record per la chiave; firma passkey silenziosa | Wrapping key non esportabile; gate di presenza; nessun percorso di assertion silenziosa |

---

## 5. Rischio residuo

Accettato, documentato e non trattato come difetto. Ognuno è dichiarato nel prodotto dove un utente
altrimenti assumerebbe il contrario.

| Rischio | Portata | Perché accettato |
|------|-------|--------------|
| Un processo compromesso live può interferire durante un’operazione crittografica | Ogni piattaforma | L’hardware wrapping indurisce copie offline e memoria a riposo, non un runtime osservato dall’interno; le build release rifiutano di avviarsi con un debugger collegato, il che restringe ma non chiude questa via |
| Tier E (solo PIN) resiste all’attacco offline solo per costo KDF | Dispositivi senza hardware di sicurezza | La schermata di setup lo dice e raccomanda un gesto OS |
| Nessun tier con chip su Linux (Planned) | Linux | Lacuna nota per la piattaforma prevista; l’affermazione hardware-sealed è scoping di conseguenza |
| L’entropia della passphrase di backup è responsabilità dell’utente | Backup file | Solo lunghezza minima imposta; nessun indicatore di forza |
| Passphrase di backup persa è irrecuperabile | Backup file | Per design: nessun escrow, nessun servizio di recupero, nessuna back door |
| Perdere una chiave legata all’hardware (Windows Hello rimosso, TPM cancellato o profilo spostato) può rendere il vault non apribile su quel PC | Piattaforme hardware-bound | Ripristinare da un backup esportato o sincronizzare da un altro dispositivo; nessun recupero da parte del vendor |
| Un host sulla stessa rete può occupare una finestra di pairing | Trasferimento LAN | Disturbo di disponibilità; nessun impatto sulla riservatezza |
| I metadata sono plaintext a riposo sul dispositivo | Storage locale | Stesso modello dei titoli voce; i segreti sono ciò che è cifrato e il confine è il dispositivo |
| Un OS compromesso vanifica tutto quanto sopra | Ogni piattaforma | Nessun controllo a livello applicazione sopravvive |

**`THR-13`** Ogni affermazione qui copre dati a riposo e trasporto di rete. Nessuna affermazione qui
sopravvive a un sistema operativo compromesso o a un processo live iniettato.

---

## 6. Copertura per milestone

| Milestone | Minaccia chiusa o ridotta |
|-----------|----------------------------|
| M0 | Baseline: vault locale, cifratura per segreto, blocco PIN |
| M1 | Durata dei segreti in memoria, esposizione clipboard, esposizione crash dump |
| M2 | Furto chiave a livello file e malware stesso utente senza presenza (`THR-02`, `THR-03`) |
| M3 | Corruzione documento intero e scritture parziali; integrità transazionale |
| M4 | Riservatezza backup, riservatezza trasferimento, downgrade e replay (`THR-05`–`THR-08`) |
| 2.3.4 (Shipped) | Password Autofill: ciclo di vita della copia locale, gate di blocco, corrispondenza di siti e app |
| 2.3.8 (Shipped) | Isolamento dei campi per tipo di voce del vault; archiviazione delle chiavi private SSH e approvazione della firma per richiesta (`THR-14`) |
| M7 (2.4.0) | Storage passkey, chiavi private cifrate, assertion condizionata dalla presenza |
| M5–M6 (Planned) | Isolamento dei record wallet; segreti di carte bancarie e recupero crypto |

---

## 7. Leggere un’affermazione

- Un’affermazione nomina la proprietà, non il meccanismo. Se servono i meccanismi per decidere,
  è una questione per un accordo scritto — vedere [assurance](assurance.md#6-prove-sotto-nda).
- Se una piattaforma non è nominata in un’affermazione, l’affermazione non la copre.
- «Hardware-sealed» significa sempre l’ambito delle quattro piattaforme in
  [cryptography §3](cryptography.md#3-tier-di-custodia-delle-chiavi).
- Documentazione che sembra affermare più di quanto consenta questa sezione va segnalata, non
  interpretata nella lettura più forte.

---

## 8. Provenance

Consolida il materiale sulle minacce pubblicato per milestone — [M2 §2](milestones/m2-hardware-root-of-trust.md#2-problema),
[M4 §1](milestones/m4-zero-trust-transfer.md#1-obiettivo), [M7](milestones/m7-passkeys.md),
[open questions §4](open-questions.md#4-come-leggere-unaffermazione-di-sicurezza-qui)
— e gli invarianti trasversali in [00-overview §3](milestones/00-overview.md#3-invarianti-trasversali).
Nessun artefatto interno di threat model è citato o riprodotto.