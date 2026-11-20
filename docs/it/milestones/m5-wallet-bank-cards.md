# M5 — Wallet: bank cards

| | |
|---|---|
| **Release** | 2.4.0 |
| **Status** | Planned — design complete, implementation not started |
| **Depends on** | M3 (per-record storage), M4 (backup key pattern) |
| **Unlocks** | M6 (crypto records on the same page) |
| **Theme** | Dividere il vault per tipo di record invece di aggiungere «kind» agli account |

---

## 1. Goal

Dare alle carte bancarie sezione, tipo record, store e backup key propri, mantenendo lo store account solo-account. Sostituire password generator e destinazioni security separate con una pagina **Securities** unica.

Una carta non è un account. Ha numero, intestatario, scadenza, security code e PIN; metterli su una riga account fa sì che load, search, security scoring e merge trattino non-password come password.

---

## 2. Problem

Il vault è una mappa categoria di voci login. Aggiungere carte costringerebbe un campo «kind» e colonne carta su ogni voce account. Tre approcci considerati:

| Approach | Verdict |
|----------|---------|
| **A — kind nello store account** | Rifiuta. Load account, search, security score, conteggio profilo e merge diventano kind-aware; numeri carta sotto password |
| **B — una lista wallet condivisa con campo tipo** | Rifiuta. Due schema in una lista; decrypt carta e crypto falliscono insieme all’import; ogni release deve tollerare righe non editabili |
| **C — uno store per tipo record** | Scegli. Account, authenticator, carte e crypto hanno ciascuno uno schema e una backup key |

C segue il pattern che lo store authenticator ha già stabilito, quindi è l’estensione a minor rischio.

---

## 3. Design

### 3.1 Navigation and information architecture

Destinazioni in ordine:

1. **Account** — la pagina vault attuale, solo account. L’etichetta passa da Vault a Account. Categorie, edit inline, link authenticator e search come oggi.
2. **Wallet** — pagina nuova. 2.4.0 mostra carte bancarie.
3. **Securities** — password generator e account security health su una pagina. Generator e Security sono rimossi come destinazioni.
4. **Authenticator** — desktop mantiene la voce sidebar; mobile lo apre da Securities.
5. **Transfer**, **Settings** — invariati.
6. **Profile** — informazioni account e utilizzo.

Bottom navigation mobile: Account, Wallet, Securities, Transfer, Settings.

- L’authenticator resta store proprio e non è unito a Securities.

### 3.2 Account store unchanged

Lo store account resta mappa categoria di voci login: titolo, password come ciphertext, descrizione opzionale, ora ultimo aggiornamento e riferimento authenticator opzionale.

Nessun campo kind. Nessun numero carta, security code, PIN, chiave privata o recovery words su un account. Login servizi pagamento restano account.

Security health e conteggio password profilo leggono solo lo store account. Una carta non deve cambiare score né totale password.

Un identificatore account stabile resta fuori ambito per questa release.

### 3.3 Bank card records

Le carte vivono in lista piatta propria — senza categorie.

Un record carta ha identificatore proprio, label display, nome intestatario opzionale, brand, numero carta, ultime quattro cifre per display, scadenza opzionale, security code opzionale, PIN carta opzionale, note opzionali e ora ultimo aggiornamento.

**Numero carta, security code e PIN carta sono ciphertext.** Identificatore, label, nome intestatario, brand, ultime quattro, scadenza, note e timestamp sono metadati riservati. L’ultima quattro memorizzata è derivata al salvataggio e non contiene mai il numero intero.

Validation:

- Numero carta: solo cifre, lunghezza limitata. Checksum fallito è avviso, non blocco.
- Security code e PIN carta, se presenti: stringhe cifre brevi, lunghezza limitata.
- L’ultima quattro memorizzata è ricalcolata quando il numero è salvato o ri-cifrato. Un valore ripristinato in disaccordo col numero decifrato non è fidato.

La riga lista mostra label, brand, numero mascherato e scadenza. Numero completo, security code e PIN restano mascherati fino a reveal. Copy passa dal clipboard service: numero come azione primaria, security code solo se esiste.

Nessun link authenticator su carta. Nessuna scansione carta, lookup emittente o tokenizzazione rete. Label suggerita se vuota: brand più ultime quattro.

### 3.4 Encryption

Riusa vault key e lo stesso authenticated-encryption service di password e segreti authenticator:

- Carta: numero, security code, PIN.
- Account: solo password, invariato.

Regole:

- La vault key resta nel layer chiave hardware o SO.
- Decrypt solo per reveal, edit, copy o re-encrypt al restore.
- Azzera byte decifrati dopo l’uso.
- Non loggare mai numero carta, security code o PIN.
- Al restore, decifra ogni segreto presente con chiave contenitore e ri-cifra con chiave locale. Un segreto fallito fallisce quella lista; non scrivere mai lista carta parziale.
- Al load, non sostituire un segreto fallito con valore vuoto; lasciarlo e mostrarlo illeggibile.
- Segreti opzionali vuoti sono omessi, non memorizzati come ciphertext vuoto.

### 3.5 Backup and transfer

- Il payload backup mantiene documento account e lista authenticator, e può aggiungere lista carte.
- Una lista carte vuota è omessa.
- Ordine restore: account, poi authenticator, poi carte.
- Merge match solo su identificatore: stesso identificatore tiene il timestamp più recente; identificatore sconosciuto è append; le carte non sono mai matchate per label; campi sconosciuti su carta sono preservati.
- Una build più vecchia che importa file più nuovo fa merge di account e authenticator e ignora lista carte. Le carte sincronizzano solo tra build che le conoscono; si consiglia upgrade di ogni dispositivo accoppiato prima di affidarsi a voci Wallet.
- Una lista record sconosciuta non è mai assorbita nei dati account.

### 3.6 Wallet page

Segue la pagina authenticator, non la riga account inline:

- Titolo header Wallet.
- Add apre editor carta vuoto.
- Lista, dettaglio ed editor per un record.
- Search filtra label, intestatario, brand, ultime quattro e scadenza; **non** decifra il numero.
- Delete rimuove solo la carta; non tocca account o record authenticator.

### 3.7 Securities page

Una destinazione, due blocchi su uno scroll (o due segmenti se il telefono è troppo corto):

1. **Generator** — il password generator attuale; mantieni link authenticator mobile.
2. **Security** — il report health attuale (score, weak, reused, old); legge ancora solo lo store account; drill su un issue apre quella voce account.

Generator e Security non esistono più come destinazioni; compaiono solo dentro Securities. L’authenticator mantiene route propria, così nessuna pagina mostra uno dei due senza l’altro.

Quick search account resta solo-account. Le carte si copiano da Wallet.

---

## 4. Decisions and rejected alternatives

| Decision | Why |
|----------|-----|
| Store carta separato | Un schema, un dominio failure, merge e backup key indipendenti |
| Store account resta solo-account | Security scoring, search e merge mantengono significato esistente |
| Display mascherato, reveal on demand | Una lista carte a schermo è il rischio principale shoulder-surfing |
| Solo ultime quattro cifre in lista | Basta per riconoscere senza esporre il numero |
| Checksum fallito è avviso | Un numero valido ma insolito non deve essere non salvabile |
| Preserva campi sconosciuti su record | Un campo client più nuovo non deve essere strappato da un save più vecchio |

Rifiutato: campo kind su account, lista wallet condivisa, numero carta in plaintext, scansione carta o tokenizzazione rete in questa release.

---

## 5. Components

| Responsibility | Role |
|---------------|------|
| Card records | Campi, validation, derivazione ultime quattro, preservazione campi sconosciuti |
| Card store | Load, save, export, re-encryption al restore, merge per identificatore |
| Backup integration | Lista carta opzionale nel payload, ordine restore |
| App navigation | Destinazioni Account / Wallet / Securities e mapping index |
| Wallet UI | Lista, dettaglio, editor, reveal e copy |
| Securities UI | Ospita generator e report security |
| Localization | Nuove stringhe in ogni lingua supportata |

---

## 6. Security properties

- [ ] La destinazione account è etichettata Account ed edita solo record account.
- [ ] Generator e Security sono una destinazione Securities; l’authenticator resta raggiungibile.
- [ ] Le carte vivono in record set proprio, non nello store account.
- [ ] Numero, security code e PIN sono ciphertext; le liste mostrano solo le ultime quattro.
- [ ] Backup e transfer portano la lista carte e ri-cifrano i segreti carta.
- [ ] Il merge account è invariato; security score e conteggio password ignorano le carte.
- [ ] Una build precedente a Wallet può ancora importare account e authenticator da file che contiene anche carte.
- [ ] Eliminare una carta non tocca account o record authenticator.
- [ ] Search non decifra mai un numero carta.
- [ ] Una build più vecchia ignora la lista carta senza riscriverla.

---

## 7. Risks and open items

| Risk | Mitigation |
|------|------------|
| Metadati carta (label, intestatario, ultime quattro, scadenza) sono plaintext a riposo | Accettato, stesso modello dei titoli voce; i segreti sono cifrati |
| Un fallimento restore potrebbe perdere campi futuri sconosciuti | Preserva campi sconosciuti; non ricostruire mai la lista da modello parziale |
| Client più vecchi ignorano silenziosamente la lista carte | Nota release: aggiornare tutti i dispositivi accoppiati prima di affidarsi a Wallet |
| Riuso index navigazione dopo rimozione Generator / Security | Mappa o reset dell’index memorizzato |
| Nessun identificatore account stabile ancora | Le carte usano identificatore proprio e non dipendono da identità account |

---

## 8. Provenance

Riassume l’ambito 2.4.0 come Planned. Storage key, ubicazioni sorgente e identificatori interni sono trattenuti sotto il disclosure model nell’[index](../documentation-set.md).