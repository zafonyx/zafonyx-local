# M5 — Wallet: carte bancarie

| | |
|---|---|
| **Release** | 2.4.0 |
| **Status** | Planned — design completo, implementazione non iniziata |
| **Dipende da** | M3 (storage per record), M4 (pattern della backup key) |
| **Sblocca** | M6 (record crypto sulla stessa pagina) |
| **Tema** | Dividere il vault per tipo di record invece di aggiungere «kind» agli account |

---

## 1. Obiettivo

Dare alle carte bancarie sezione, tipo record, store e backup key propri, mantenendo lo store account solo-account. Sostituire il generatore di password e le destinazioni di sicurezza separate con una pagina **Securities** unica.

Una carta non è un account. Ha numero, intestatario, scadenza, security code e PIN; metterli su una riga account fa sì che caricamento, ricerca, valutazione della sicurezza e merge trattino i dati non-password come password.

---

## 2. Problema

Il vault è una mappa categoria di voci login. Aggiungere carte costringerebbe un campo «tipo» e colonne carta su ogni voce account. Tre approcci considerati:

| Approccio | Verdetto |
|-----------|----------|
| **A — tipo nello store account** | Rifiuta. Caricamento account, ricerca, punteggio di sicurezza, conteggio profilo e merge diventano consapevoli del tipo; numeri carta sotto password |
| **B — una lista wallet condivisa con campo tipo** | Rifiuta. Due schema in una lista; decrypt carta e crypto falliscono insieme all’import; ogni release deve tollerare righe non editabili |
| **C — uno store per tipo record** | Scegli. Account, authenticator, carte e crypto hanno ciascuno uno schema e una backup key |

C segue il pattern che lo store authenticator ha già stabilito, quindi è l’estensione a minor rischio.

---

## 3. Design

### 3.1 Navigazione e architettura dell’informazione

Destinazioni in ordine:

1. **Account** — la pagina vault attuale, solo account. L’etichetta passa da Vault a Account. Categorie, edit inline, link authenticator e search come oggi.
2. **Wallet** — pagina nuova. 2.4.0 mostra carte bancarie.
3. **Securities** — generatore di password e stato di sicurezza degli account su una pagina. Generator e Security sono rimossi come destinazioni.
4. **Authenticator** — desktop mantiene la voce sidebar; mobile lo apre da Securities.
5. **Transfer**, **Settings** — invariati.
6. **Profile** — informazioni account e utilizzo.

Navigazione inferiore su mobile: Account, Wallet, Securities, Transfer, Settings.

- L’authenticator resta store proprio e non è unito a Securities.

### 3.2 Store account invariato

Lo store account resta mappa categoria di voci login: titolo, password come ciphertext, descrizione opzionale, ora di ultimo aggiornamento e riferimento authenticator opzionale.

Nessun campo kind. Nessun numero carta, security code, PIN, chiave privata o recovery words su un account. Login servizi pagamento restano account.

Lo stato di sicurezza e il conteggio password del profilo leggono solo lo store account. Una carta non deve cambiare punteggio né totale password.

Un identificatore account stabile resta fuori ambito per questa release.

### 3.3 Record carte bancarie

Le carte vivono in lista piatta propria — senza categorie.

Un record carta ha identificatore proprio, label display, nome intestatario opzionale, brand, numero carta, ultime quattro cifre per display, scadenza opzionale, security code opzionale, PIN carta opzionale, note opzionali e ora di ultimo aggiornamento.

**Numero carta, security code e PIN carta sono ciphertext.** Identificatore, label, nome intestatario, brand, ultime quattro, scadenza, note e timestamp sono metadati riservati. L’ultima quattro memorizzata è derivata al salvataggio e non contiene mai il numero intero.

Validazione:

- Numero carta: solo cifre, lunghezza limitata. Checksum fallito è avviso, non blocco.
- Security code e PIN carta, se presenti: stringhe cifre brevi, lunghezza limitata.
- L’ultima quattro memorizzata è ricalcolata quando il numero è salvato o ri-cifrato. Un valore ripristinato in disaccordo col numero decifrato non è fidato.

La riga lista mostra label, brand, numero mascherato e scadenza. Numero completo, security code e PIN restano mascherati fino a reveal. Copy passa dal clipboard service: numero come azione primaria, security code solo se esiste.

Nessun link authenticator su carta. Nessuna scansione carta, lookup emittente o tokenizzazione rete. Label suggerita se vuota: brand più ultime quattro.

### 3.4 Cifratura

Riusa vault key e lo stesso authenticated-encryption service di password e segreti authenticator:

- Carta: numero, security code, PIN.
- Account: solo password, invariato.

Regole:

- La vault key resta nel layer chiave hardware o SO.
- Decifrare solo per rivelazione, modifica, copia o ri-cifratura al restore.
- Azzera byte decifrati dopo l’uso.
- Non loggare mai numero carta, security code o PIN.
- Al restore, decifra ogni segreto presente con chiave contenitore e ri-cifra con chiave locale. Un segreto fallito fallisce quella lista; non scrivere mai lista carta parziale.
- Al load, non sostituire un segreto fallito con valore vuoto; lasciarlo e mostrarlo illeggibile.
- Segreti opzionali vuoti sono omessi, non memorizzati come ciphertext vuoto.

### 3.5 Backup e trasferimento

- Il payload backup mantiene documento account e lista authenticator, e può aggiungere lista carte.
- Una lista carte vuota è omessa.
- Ordine restore: account, poi authenticator, poi carte.
- Merge match solo su identificatore: stesso identificatore tiene il timestamp più recente; identificatore sconosciuto è append; le carte non sono mai matchate per label; campi sconosciuti su carta sono preservati.
- Una build più vecchia che importa file più nuovo fa merge di account e authenticator e ignora lista carte. Le carte sincronizzano solo tra build che le conoscono; si consiglia upgrade di ogni dispositivo accoppiato prima di affidarsi a voci Wallet.
- Una lista record sconosciuta non è mai assorbita nei dati account.

### 3.6 Pagina Wallet

Segue la pagina authenticator, non la riga account inline:

- Titolo dell’intestazione Wallet.
- Add apre editor carta vuoto.
- Lista, dettaglio ed editor per un record.
- Search filtra label, intestatario, brand, ultime quattro e scadenza; **non** decifra il numero.
- Delete rimuove solo la carta; non tocca account o record authenticator.

### 3.7 Pagina Securities

Una destinazione, due blocchi su uno scroll (o due segmenti se il telefono è troppo corto):

1. **Generator** — il password generator attuale; mantieni link authenticator mobile.
2. **Security** — il report sullo stato attuale (punteggio, deboli, riusate, vecchie); legge ancora solo lo store account; l’approfondimento su un problema apre quella voce account.

Generator e Security non esistono più come destinazioni; compaiono solo dentro Securities. L’authenticator mantiene route propria, così nessuna pagina mostra uno dei due senza l’altro.

Quick search account resta solo-account. Le carte si copiano da Wallet.

---

## 4. Decisioni e alternative rifiutate

| Decisione | Perché |
|-----------|--------|
| Store carta separato | Un schema, un dominio failure, merge e backup key indipendenti |
| Store account resta solo-account | Valutazione della sicurezza, ricerca e merge mantengono il significato esistente |
| Display mascherato, rivelazione su richiesta | Una lista carte a schermo è il rischio principale di sguardi indiscreti |
| Solo ultime quattro cifre in lista | Basta per riconoscere senza esporre il numero |
| Checksum fallito è avviso | Un numero valido ma insolito non deve essere non salvabile |
| Preserva campi sconosciuti su record | Un campo client più nuovo non deve essere strappato da un save più vecchio |

Rifiutato: campo kind su account, lista wallet condivisa, numero carta in plaintext, scansione carta o tokenizzazione rete in questa release.

---

## 5. Componenti

| Responsabilità | Ruolo |
|----------------|-------|
| Record carte | Campi, validazione, derivazione ultime quattro, preservazione campi sconosciuti |
| Store carte | Caricamento, salvataggio, esportazione, ri-cifratura al restore, merge per identificatore |
| Integrazione backup | Lista carta opzionale nel payload, ordine restore |
| Navigazione app | Destinazioni Account / Wallet / Securities e mappatura dell’indice |
| UI Wallet | Lista, dettaglio, editor, rivelazione e copia |
| UI Securities | Ospita il generatore e il report di sicurezza |
| Localizzazione | Nuove stringhe in ogni lingua supportata |

---

## 6. Security properties

- [ ] La destinazione account è etichettata Account ed edita solo record account.
- [ ] Generator e Security sono una destinazione Securities; l’authenticator resta raggiungibile.
- [ ] Le carte vivono in un insieme di record proprio, non nello store account.
- [ ] Numero, security code e PIN sono ciphertext; le liste mostrano solo le ultime quattro.
- [ ] Backup e transfer portano la lista carte e ri-cifrano i segreti carta.
- [ ] Il merge account è invariato; il punteggio di sicurezza e il conteggio password ignorano le carte.
- [ ] Una build precedente a Wallet può ancora importare account e authenticator da file che contiene anche carte.
- [ ] Eliminare una carta non tocca account o record authenticator.
- [ ] Search non decifra mai un numero carta.
- [ ] Una build più vecchia ignora la lista carta senza riscriverla.

---

## 7. Rischi e voci aperte

| Rischio | Mitigazione |
|---------|-------------|
| Metadati carta (label, intestatario, ultime quattro, scadenza) sono plaintext a riposo | Accettato, stesso modello dei titoli voce; i segreti sono cifrati |
| Un fallimento restore potrebbe perdere campi futuri sconosciuti | Preserva campi sconosciuti; non ricostruire mai la lista da modello parziale |
| Client più vecchi ignorano silenziosamente la lista carte | Nota release: aggiornare tutti i dispositivi accoppiati prima di affidarsi a Wallet |
| Riuso index navigazione dopo rimozione Generator / Security | Mappa o reset dell’index memorizzato |
| Nessun identificatore account stabile ancora | Le carte usano identificatore proprio e non dipendono da identità account |

---

## 8. Provenance

Riassume l’ambito 2.4.0 come Planned. Storage key, ubicazioni sorgente e identificatori interni sono trattenuti sotto il disclosure model nell’[index](../documentation-set.md).
