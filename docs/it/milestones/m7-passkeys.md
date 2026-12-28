# M7 — Passkey

| | |
|---|---|
| **Release** | 2.4.0 |
| **Status** | Shipped |
| **Dipende da** | M2 (presenza hardware), M3 (store relazionale cifrato), M4 (backup sigillato e merge) |
| **Sblocca** | — |
| **Tema** | Memorizzare credenziali WebAuthn e agire come platform authenticator |

---

## 1. Obiettivo

Memorizzare passkey nel vault ed esporre Zafonyx Local come platform authenticator, così browser o app native possono creare e usare una passkey senza estensione browser.

Shipped nella 2.4.0. Su una piattaforma con un provider di sistema, il sistema operativo instrada una richiesta WebAuthn a Zafonyx Local, la credenziale è creata o un’assertion è firmata dal vault cifrato, e il risultato torna alla relying party. Una piattaforma senza provider memorizza e sincronizza comunque le passkey; non crea né esegue l’accesso a un sito.

---

## 2. Problema

Prima della 2.4.0 il vault memorizzava password, codici authenticator e tipi di voce ma non credenziali WebAuthn. Man mano che i servizi passano alle passkey, un password manager che non ne tiene una diventa registro parziale degli account utente.

Una passkey non è password né seed authenticator:

| Proprietà | Password / codice monouso | Passkey |
|-----------|---------------------------|---------|
| Segreto | Segreto simmetrico o seed | Chiave privata asimmetrica |
| Verifica | Il server confronta o deriva un codice | La relying party verifica la firma sulla challenge |
| Identità | Servizio più username | Identificatore della relying party più credential e user handle |
| Contatore | Nessuno | Signature counter opzionale |
| Presenza utente | Sblocco app | Gesto piattaforma al momento dell’assertion |

Le passkey richiedono anche integrazione con il sistema operativo. Un’implementazione solo Flutter non può essere platform authenticator da sola.

---

## 3. Design

### 3.1 Fondamenta (fatte nelle milestone precedenti)

- App Flutter multipiattaforma con vault locale cifrato.
- Vault key hardware-wrapped, rilasciata da gesto utente (M2).
- Store relazionale cifrato (M3).
- Contenitore backup sigillato e trasferimento locale autenticato (M4).

### 3.2 Archiviazione delle credenziali

Una passkey è un proprio tipo di record in un proprio store dentro lo store relazionale cifrato. Un
link opzionale non segreto collega una passkey a una voce account, così una passkey salvata compare
sulla voce del vault corrispondente.

Un record credenziale contiene l’identificatore pubblico della credenziale, l’identificatore della
relying party, l’user handle, la chiave pubblica, la chiave privata, un signature counter opzionale,
i transport supportati dalla credenziale, la label di visualizzazione e i timestamp di creazione e
aggiornamento.

Solo la **chiave privata è ciphertext**, decifrata durante la firma e subito azzerata. La chiave
pubblica e l’identificatore della credenziale non sono segreti; l’identificatore della relying party,
l’user handle e il counter sono metadati riservati.

Regole chiave:

- La chiave privata non è mai memorizzata in plaintext ed è azzerata subito dopo la firma.
- La chiave pubblica e l’identificatore della credenziale non sono segreti.
- L’identificatore della relying party e l’user handle sono richiesti per abbinare un’assertion al servizio e all’account giusti.
- Il signature counter è preservato attraverso backup e merge.

### 3.3 Authenticator di piattaforma

| Piattaforma | Provider |
|-------------|----------|
| Windows | Windows passkey provider su Windows 11 22H2 o successivo: abilita il Windows passkey provider nell’app in Impostazioni → Privacy, poi attiva Zafonyx Local in Impostazioni di Windows → Account → Passkey → Opzioni avanzate e conferma con Windows Hello. Chrome ed Edge possono creare e usare passkey; ogni creazione o sign-in chiede di sbloccare con Windows Hello o il PIN. Windows 10 memorizza e sincronizza le passkey senza agire da provider |
| macOS | System credential provider su macOS 14 o successivo, abilitato in Impostazioni di Sistema → Generali → Compilazione automatica e password. Safari può creare nuove passkey; Chrome può usare passkey già salvate. Touch ID o il codice del dispositivo sblocca una richiesta |
| iOS / iPadOS | System credential provider su iOS/iPadOS 17 o successivo, abilitato in Impostazioni → Generali → Compilazione automatica e password. I browser usano il foglio di sistema, quindi Zafonyx Local può essere scelto lì. Face ID, Touch ID o il codice del dispositivo sblocca una richiesta |
| Android | Credential provider su Android 14 o successivo; Zafonyx Local può essere scelto come credential provider per app e Chrome. Le versioni Android più vecchie memorizzano e sincronizzano le passkey senza agire da provider |

Nessuna integrazione platform-authenticator è rivendicata per Linux (planned) o visionOS. Su Linux,
le passkey sono solo memorizzate e sincronizzate.

**Lavoro sugli standard:** WebAuthn Level 2 o successivo, encoding chiave COSE, CBOR ed ES256 su chiavi P-256,
usando librerie mantenute anziché primitive scritte a mano. La registrazione usa attestation `none`;
l’attestation packed non è implementata.

**Flusso:**

```
browser / app → UI WebAuthn del SO → provider di credenziali Zafonyx Local
  create: valida l’identificatore della relying party → genera una coppia di chiavi
          → memorizza la chiave privata cifrata → restituisce l’attestation
  get:    abbina credenziale e identificatore della relying party
          → richiede presenza utente → firma la challenge → restituisce l’assertion
```

Il gesto OS è il controllo della presenza utente. Un platform authenticator non deve firmare in silenzio.

### 3.4 Autenticazione locale (per lo più fatta)

| Metodo | Stato |
|--------|-------|
| PIN app | Fatto |
| Biometria dispositivo | Fatto |
| Chiave di sicurezza hardware come metodo di sblocco | Opzionale, non richiesto |

### 3.5 Trasferimento

Le passkey viaggiano nello stesso contenitore backup sigillato di account e voci authenticator —
sincronizzazione locale, condivisione unidirezionale ed esportazione file le trasportano tutte —
ri-cifrate sotto la chiave destinazione. Una passkey ripristinata viene abbinata alla sua voce
account sul dispositivo ricevente.

Un dispositivo alla 2.4.0 o successivo riceve le passkey; una build più vecchia continua a
sincronizzare password e voci authenticator.

### 3.6 Import e ri-registrazione guidata

- **Import di sistema:** su Apple, iOS 26 o macOS 26 consente di esportare dall’app Passwords verso
  Zafonyx Local, con password, codici di verifica e passkey che passano insieme. Su Android 14 o
  successivo, importa da Google Password Manager.
- **Import da file:** Apple Passwords (solo dispositivi Apple), 1Password, Bitwarden, Chrome / Edge e
  LastPass. Password e codici di verifica finiscono in una categoria chiamata come il vendor. Un file
  di export non è cifrato e va eliminato dopo l’import.
- La ri-registrazione guidata mette in coda i siti così una nuova passkey può essere creata con
  Zafonyx Local selezionato. Non porta materiale di chiave privata; l’utente crea la nuova passkey su
  ciascun sito e rimuove la vecchia copia solo dopo che la nuova è salvata.

### 3.7 Daemon locale ed estensione browser (non costruita)

Un daemon WebAuthn locale e un’estensione browser companion sono stati rifiutati come architettura.
Il provider di credenziali del sistema operativo è l’unico percorso passkey; nessun servizio WebAuthn
in loopback né estensione browser è Shipped o Planned.

---

## 4. Decisioni e alternative rifiutate

| Decisione | Perché |
|-----------|--------|
| Platform authenticator di sistema, non extension-first | Esperienza nativa, nessuna install per browser, presenza mediata dal SO |
| Chiave privata cifrata sotto vault key | Stesso modello a riposo di password e seed authenticator |
| Firma solo dopo gesto OS | Un platform authenticator non deve assertare senza presenza utente |
| Store passkey separato con link opzionale a una voce account | Rispetta l’invariante un tipo di record per store mantenendo la passkey visibile sulla sua voce vault |
| Le passkey viaggiano nel contenitore sigillato esistente | Nessun trasporto nuovo; ri-cifratura per identificatore |
| Solo provider di piattaforma, nessun bridge locale | Nessun servizio in loopback e nessuna manutenzione per browser; il provider OS è il confine di sicurezza |
| Attestation `none` | Nessuna chiave o certificato di attestation viene emesso; una relying party che richiede attestation è fuori ambito |

Rifiutato: prodotto solo estensione, chiave privata plaintext, firma senza presenza utente, servizio
cloud sync passkey separato e un daemon WebAuthn locale.

---

## 5. Componenti

| Responsabilità | Ruolo |
|----------------|-------|
| Record passkey | Campi, chiavi di corrispondenza, merge, lista backup |
| Integrazione store cifrato | Nuovo insieme di record, aggiornamento schema, ri-cifratura al restore, merge per identificatore |
| Motore WebAuthn | Gestione challenge, encoding COSE e CBOR, generazione chiavi ES256, firma assertion |
| Provider di piattaforma | Integrazione credential-provider del SO per Windows, macOS, iOS/iPadOS e Android |
| Import e migrazione | Import da sistema e da file vendor, coda di ri-registrazione guidata |
| Backup e trasferimento | Lista passkey in sync, share ed export; ri-cifratura al restore |
| UI | Visualizzazione passkey sulla voce vault corrispondente, schermate di import e ri-registrazione |

---

## 6. Security properties

- [x] Una passkey può essere creata da browser o app nativa tramite prompt OS, con l’app come provider, su Windows 11 22H2+, macOS 14+, iOS/iPadOS 17+ e Android 14+.
- [x] La chiave privata è ciphertext a riposo e plaintext solo durante la firma.
- [x] Un’assertion richiede gesto user-presence; nessun percorso di firma silenziosa.
- [x] Match relying-party e user-handle impediscono uso credenziale per altro servizio.
- [x] Il signature counter si aggiorna dopo l’assertion e sopravvive a backup e merge.
- [x] Una passkey completa andata e ritorno nel contenitore backup sigillato e nel trasferimento locale con ri-cifratura.
- [x] Una piattaforma senza provider memorizza e sincronizza le passkey senza offrire creazione o sign-in.
- [x] Nessuna estensione browser è richiesta per il percorso primario.

---

## 7. Rischi e lacune residue

| Rischio | Stato |
|---------|--------|
| Le API OS authenticator differiscono per piattaforma e richiedono registrazione del provider | Shipped per piattaforma; l’interfaccia verso l’app resta stretta |
| Nessuna integrazione platform-authenticator su Linux (planned) o visionOS | Lacuna nota; l’integrazione platform-authenticator non è rivendicata su nessuno dei due, e Linux memorizza e sincronizza solo passkey |
| L’attestation è `none` | Accettato; una relying party che richiede attestation non è supportata |
| Le passkey sono alto valore e difficili da backupare | Incluse nel backup sigillato e trasferimento dal giorno uno |
| La firma richiede vault sbloccato | Gate di presenza prima della firma; la vault key non è mai tenuta in un buffer plaintext di lunga durata |
| Le build più vecchie non ricevono passkey in un trasferimento | Un dispositivo alla 2.4.0 o successivo riceve le passkey; una build più vecchia continua a sincronizzare password e voci authenticator |
| La copertura browser differisce per piattaforma | Documentata per piattaforma nel §3.3; Chrome su macOS usa le passkey salvate, Safari le crea |

---

## 8. Provenance

Derivato dal comportamento Shipped della release 2.4.0 e dalla cronologia release pubblica. Superfici
API piattaforma, bundle identifier e ubicazioni sorgente sono trattenuti sotto il disclosure model
nell’[index](../documentation-set.md).
