# Monitor dei dati locale

Un manuale pratico per osservare cosa invia Zafonyx Local sulla rete, dall’esterno dell’app, con
uno strumento di cattura pacchetti che eseguite voi. È una ricetta di verifica, non una descrizione
degli interni del prodotto.

| | |
|---|---|
| **Document status** | Public |
| **Si applica a** | 2.0–2.4.1 (Shipped); le voci Planned sono indicate |
| **Piattaforma** | macOS e Windows |
| **Da leggere con** | [protezione dei dati](data-protection.md) per i percorsi di egress dichiarati, [assurance](assurance.md) per cosa è e non è verificato |

---

## 1. Cosa mostra questo manuale, e cosa non mostra

La dichiarazione del prodotto è ristretta e verificabile: non esiste un server che memorizza dati
del vault, nessuna analytics di prodotto e nessuna sincronizzazione cloud. La sincronizzazione sulla
rete locale e la condivisione unidirezionale sono solo dispositivo-to-dispositivo. Il crash reporting
è opzionale e può essere disattivato in Impostazioni.

Questo manuale permette di osservare il traffico di rete attribuito al processo dell’app e
confrontare ciò che vedete con quella dichiarazione, su macOS o su Windows.

Cosa **mostra**:

- Quali indirizzi remoti contatta il processo dell’app mentre eseguite un’azione.
- Il nome server (SNI) di una connessione HTTPS, quando presente.
- Contatori di byte per connessione, così potete distinguere un handshake da un trasferimento.

Cosa **non mostra**:

- Il contenuto dei payload. TLS non viene intercettato, quindi si tratta solo di metadata.
- Quale voce del vault, se ve n’è una, è coinvolta in una connessione.
- Se una connessione che non avete avviato sarebbe avvenuta con una pianificazione diversa.

---

## 2. Prerequisiti

| Requisito | macOS | Windows |
|-------------|-------|---------|
| Sistema operativo | Qualsiasi macOS attuale | Qualsiasi Windows attuale |
| `rustnet` | Un monitor di rete da terminale open-source di terze parti. Installatelo dal suo progetto: [guida all’installazione](https://github.com/domcyrus/rustnet/blob/main/INSTALL.md), [中文安装指南](https://github.com/domcyrus/rustnet/blob/main/INSTALL.zh-CN.md) | Stesso strumento e stesse opzioni di installazione; richiede Npcap per la cattura (vedere sotto) |
| Driver di cattura pacchetti | nessuno — si usa l’interfaccia di cattura integrata | **Npcap**, installato separatamente dal proprio progetto. Le impostazioni predefinite di Npcap sono supportate dalle release correnti |
| `jq` | Homebrew | Scoop, Chocolatey o winget |
| Terminale con privilegi elevati | `sudo` | Può essere richiesto un terminale con privilegi elevati, a seconda delle opzioni scelte durante l’installazione di Npcap |
| Zafonyx Local | In esecuzione, almeno sbloccata, così il processo esiste | Lo stesso |

`rustnet` non fa parte di Zafonyx Local, non è distribuito con esso e non è approvato da esso. Il
suo output è accurato solo quanto la sua attribuzione dei processi.

---

## 3. Trovare l’interfaccia che trasporta il traffico

Il nome del dispositivo non è sempre quello atteso, quindi verificatelo invece di presumerlo.

### 3.1 macOS

```bash
networksetup -listallhardwareports
```

Cercate il blocco `Hardware Port: Wi-Fi` e leggete il valore `Device:` accanto — per esempio
`en1` invece di `en0`.

Incrociate con la route predefinita:

```bash
route -n get default
```

```text
 route to: default
destination: default
       mask: default
    gateway: 192.168.1.1
  interface: en1
      flags: <UP,GATEWAY,DONE,STATIC,PRCLONING,GLOBAL>
 recvpipe  sendpipe  ssthresh  rtt,msec    rttvar  hopcount      mtu     expire
       0         0         0         0         0         0      1500         0
```

Il valore `interface:` in quell’output è quello da passare allo strumento di cattura.

### 3.2 Windows

Elencate gli adattatori e il loro stato:

```powershell
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status
```

La colonna `Name` è il nome descrittivo dell’adattatore, per esempio `Wi-Fi`. Lo strumento di
cattura accetta sia quel nome descrittivo sia il nome dispositivo con cui il driver di cattura
registra l’adattatore, e risolve il nome descrittivo per voi.

Per vedere le interfacce che lo strumento stesso considera catturabili, e come le chiama:

```powershell
rustnet --list-interfaces
```

Passate il nome scelto a `-i`, tra virgolette se contiene uno spazio.

---

## 4. Catturare solo le connessioni dell’app

L’espressione `--filter` mantiene solo le connessioni attribuite al processo dell’app; le opzioni
rimanenti rendono l’output leggibile dalla macchina e prevedibile.

I flag sono gli stessi su entrambe le piattaforme. Differiscono solo la sintassi di continuazione
della shell e il prompt elevato.

### 4.1 macOS

Sostituite `en1` con la vostra interfaccia:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns
```

### 4.2 Windows

Sostituite `Wi-Fi` con il nome del vostro adattatore e avviate il terminale con privilegi elevati se
Npcap è stato installato per limitare la cattura agli amministratori:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns
```

Il carattere di continuazione di riga di PowerShell è un backtick alla fine della riga, non un
backslash:

```powershell
rustnet -i "Wi-Fi" `
  --headless `
  --filter "process:zafonyx" `
  --output jsonl-delta `
  --refresh-interval 5000 `
  --no-resolve-dns
```

### 4.3 Cosa fanno i flag

- `--headless` — nessuna interfaccia interattiva, adatto al piping.
- `--filter 'process:zafonyx'` — limita al processo dell’app. Il match è una sottostringa
  case-insensitive sul nome del processo, quindi corrisponde sia al nome dell’eseguibile Windows
  sia al nome del processo macOS.
- `--output jsonl-delta` — un oggetto JSON per evento, che emette cambiamenti anziché snapshot completi.
- `--refresh-interval 5000` — cadenza di reporting di cinque secondi.
- `--no-resolve-dns` — gli indirizzi restano numerici, così il monitor stesso non genera traffico
  DNS aggiuntivo.

---

## 5. Ridurre il flusso ai record che contano

Il programma `jq` seguente è identico su entrambe le piattaforme; cambia solo il comando di cattura
che lo precede. Su macOS:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

Su Windows, la stessa cosa su una riga in PowerShell:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

Un record viene stampato solo quando valgono tutte e tre le condizioni:

1. `type` è `delta` o `snapshot`.
2. `connection_count` è maggiore di zero.
3. L’array `connections` non è vuoto — una seconda protezione, così un conteggio e un array in
   disaccordo non producono mai una riga vuota.

Campi in ogni record emesso:

| Campo | Significato |
|-------|---------|
| `type` | `snapshot` o `delta` |
| `ts` | Timestamp dell’evento |
| `connection_count` | Connessioni conteggiate in questo evento |
| `pid`, `process` | Processo a cui è attribuita la connessione |
| `remote` | Indirizzo e porta remoti |
| `sni` | Nome server per HTTPS, quando presente |
| `proto` | Protocollo di trasporto |
| `bytes_sent`, `bytes_recv` | Contatori di byte per questa connessione |

---

## 6. Conservare un registro della sessione

Accodate i record ridotti a un file temporaneo così la sessione può essere rivista in seguito.

macOS:

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}' \
>> /tmp/zafonyx_only.jsonl
```

Windows:

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}' | Add-Content -Encoding utf8 "$env:TEMP\zafonyx_only.jsonl"
```

Il file temporaneo non è cifrato e non contiene contenuti del vault, ma registra gli indirizzi
contattati dal vostro dispositivo. Eliminatelo quando la revisione è conclusa.

---

## 7. Restringere alle connessioni HTTPS con un nome server

Se vi interessano solo le connessioni che nominano un server, aggiungete un termine alla `select`:

```bash
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0 and (.connections[]?.sni != null))'
```

Aspettatevi che questo nasconda le connessioni che non portano un nome server, incluso DNS in
chiaro e alcune connessioni pinned o con IP letterale. Un risultato vuoto sotto questo filtro non è
prova che non sia avvenuto traffico — controllate il file non filtrato prima di trarre quella
conclusione.

---

## 8. I nomi server attesi (allow-list)

Un record il cui `sni` è uno dei nomi seguenti è traffico atteso. Un record con qualsiasi altro
nome server, attribuito al processo dell’app, non è atteso e merita di essere segnalato tramite il
canale in [SECURITY.md](SECURITY.md).

La lista dipende dalla versione che hai installato. La versione Store (account) contatta solo il server
sentry.io, e solo mentre il crash reporting è attivo in Impostazioni. La versione single-machine contatta
tutti e quattro qui sotto.

### 8.1 Versione Store (account)

| Nome server (`sni`) | Scopo | Cosa riceve |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | Segnalazioni di crash, attive per impostazione predefinita, inviate solo se le lasci attive | Dettagli tecnici del crash; mai il tuo vault |

Questo è l’unico nome server contattato dalla versione Store (account).

### 8.2 Versione single-machine

| Nome server (`sni`) | Scopo | Cosa riceve |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | Segnalazioni di crash, attive per impostazione predefinita, inviate solo se le lasci attive | Dettagli tecnici del crash; mai il tuo vault |
| `app.passwordsafevault.com` | Controllo aggiornamenti, per sapere se esiste una versione più recente | Nessun dato del vault |
| `api.circlecoin.me` | Ordini e pagamenti, con i dettagli del tuo acquisto | Nessun dato del vault |
| `app.circlecoin.me` | Controllo della licenza, per confermare che questo dispositivo ha pagato | Nessun dato del vault |

La versione Store contatta solo il server sentry.io; la versione single-machine li contatta tutti e quattro.
Nessuno di loro riceve il tuo vault, i titoli delle voci o la chiave del vault. Se compare qualcos’altro a nome
dell’app, segnalacelo tramite il canale in [SECURITY.md](SECURITY.md).

L’host delle segnalazioni di crash è pubblicato solo per nome. Nulla sulla configurazione dell’app per quel
servizio viene pubblicato — il modello di disclosure in [documentation-set.md](documentation-set.md) trattiene
dettagli di configurazione e valori per dispositivo. Una cattura ti mostra comunque l’host.

### 8.3 Trasferimento sulla rete locale (non un server pubblico)

La sincronizzazione di rete locale e la condivisione unidirezionale sono peer-to-peer tra due
dispositivi sulla stessa rete locale (Ethernet o Wi-Fi). Non contattano alcun server pubblico, quindi
nessun nome server compare in una cattura per questo traffico — il peer è un indirizzo sulla subnet
locale, non un `sni` pubblico.

Il dispositivo ricevente ascolta solo mentre è aperta una finestra di pairing per sync o
condivisione, e solo sull’interfaccia di rete locale. Non è un server aperto: non è raggiungibile
da internet e smette di ascoltare quando la finestra termina.

Il trasferimento usa un handshake di sessione post-quantum e cifratura autenticata di ogni corpo di
messaggio (vedere [crittografia](cryptography.md)). Nessun contenuto del vault, metadata delle voci
o chiave del vault viaggia in chiaro, e nulla è inviato a internet. Una versione di protocollo
legacy ritirata viene rifiutata anziché accettata.

### 8.4 Riassumere cosa l’app ha effettivamente contattato

Raccogliete i nomi server distinti visti in una sessione:

```bash
jq -r '.connections[]?.sni' /tmp/zafonyx_only.jsonl | sort -u
```

Su Windows, sul file temporaneo scritto dal comando PowerShell del §6:

```powershell
jq -r '.connections[]?.sni' "$env:TEMP\zafonyx_only.jsonl" | Sort-Object -Unique
```

Confrontate il risultato con le tabelle sopra. Le righe vuote sono connessioni che non portano un
nome server — DNS in chiaro, o una connessione fatta a un indirizzo anziché a un nome — e non sono
prova né a favore né contro l’app.

---

## 9. Una sessione confrontabile con la dichiarazione

1. Avviate la cattura in un terminale, scrivendo sul file temporaneo.
2. Bloccate l’app e lasciatela bloccata per un minuto. Non dovrebbe essere inviato nulla mentre è a
   riposo.
3. Sbloccate, rivelate una voce e lasciate scorrere un codice monouso. Ognuna di queste azioni non
   dovrebbe contattare nulla; non c’è un server da contattare.
4. Avviate un’azione deliberatamente di rete — un controllo aggiornamenti, un controllo di
   entitlement o un crash report abilitato — e confermate che il nome server sia uno di quelli
   attesi nel §8, e che questo sia l’unico tipo di evento che produce un record.
5. Fermate la cattura e leggete il file temporaneo.

---

## 10. Leggere il risultato in modo onesto

- **Niente catturato non è prova che nulla sia stato inviato.** Una sessione breve campiona una
  finestra; una pianificazione che non avete avviato cade fuori.
- **Una connessione a uno store di piattaforma è attesa dove la piattaforma la richiede.**
  L’entitlement è verificato con lo store che l’ha emesso, come descritto in
  [protezione dei dati](data-protection.md). La versione single-machine verifica inoltre entitlement e
  aggiornamenti con i propri endpoint, elencati nel §8.2.
- **Il crash reporting è controllato dall’utente.** Se l’avete abilitato, un crash può produrre una
  connessione che una sessione pulita non produrrebbe.
- **Il monitor non è l’app.** L’attribuzione dipende dalla lettura corretta della tabella dei
  processi da parte dello strumento di cattura; un indirizzo etichettato con il processo dell’app è
  una dichiarazione di quello strumento.
- **L’attribuzione dei processi differisce per piattaforma.** Su macOS lo strumento usa
  l’interfaccia di cattura che porta i metadata del processo. Su Windows preferisce Event Tracing
  for Windows e ripiega sulle tabelle di connessione del sistema quando il tracing non è disponibile
  — in quel ripiego, un processo molto breve può sfuggire tra gli snapshot delle tabelle, e righe
  senza proprietario della socket possono comparire senza nome di processo. Un record senza nome di
  processo non è prova né a favore né contro l’app.
- **Questo non sostituisce il threat model.** Vedere [threat model](threat-model.md) per cosa il
  prodotto difende e cosa non difende.
