# M7 — Passkey

| | |
|---|---|
| **Release** | 2.6.0 |
| **Status** | Planned — solo roadmap, nessuna implementazione |
| **Dipende da** | M2 (presenza hardware), M4 (backup sigillato e merge), M5 (modello store per record) |
| **Sblocca** | — |
| **Tema** | Memorizzare credenziali WebAuthn e agire come platform authenticator |

---

## 1. Obiettivo

Memorizzare passkey nel vault ed esporre Zafonyx Local come platform authenticator, così browser o app native possono creare e usare una passkey senza estensione browser.

Il successo significa: un utente registra una passkey su un sito, il sistema operativo instrada la richiesta a Zafonyx Local, la credenziale è creata o un’assertion è firmata dal vault cifrato, e il risultato torna alla relying party.

---

## 2. Problema

Il vault memorizza password e codici authenticator ma non credenziali WebAuthn. Man mano che i servizi passano alle passkey, un password manager che non ne tiene una diventa registro parziale degli account utente.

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

Record concettuale:

Un record credenziale contiene l’identificatore pubblico della credenziale, l’identificatore della
relying party, l’user handle, la chiave pubblica, la chiave privata, un signature counter opzionale,
il transport supportato dalla credenziale, la label di visualizzazione e i timestamp di creazione e
aggiornamento.

Solo la **chiave privata è ciphertext**, decifrata durante la firma e subito azzerata. La chiave
pubblica e l’identificatore della credenziale non sono segreti; l’identificatore della relying party,
l’user handle e il counter sono metadati riservati.

Regole chiave:

- La chiave privata non è mai memorizzata in plaintext ed è azzerata subito dopo la firma.
- La chiave pubblica e l’identificatore della credenziale non sono segreti.
- L’identificatore della relying party e l’user handle sono richiesti per abbinare un’assertion al servizio e all’account giusti.
- Il signature counter è preservato attraverso backup e merge.

**Il posizionamento storage è una decisione aperta.** Una proposta iniziale attaccava una passkey a una voce account. Ciò confligge con l’invariante un tipo di record per store che authenticator, carte e crypto seguono. La forma raccomandata è store passkey separato e lista passkey nel payload backup, con link opzionale non segreto a voce account. Qualsiasi scelta va chiusa prima dell’implementazione; vedi [open-questions.md](../open-questions.md).

### 3.3 Authenticator di piattaforma

| Piattaforma | Approccio |
|-------------|-----------|
| Windows | Registrarsi come OS passkey provider così prompt di sistema e browser possono instradare all’app |
| macOS | Fornire integrazione system credential-provider |
| Linux (planned) | Nessun provider passkey OS uniforme oggi; fuori ambito 2.6.0 |
| iOS / Android | Decisione ambito in sospeso — vedi [open-questions.md](../open-questions.md) |

**Lavoro sugli standard:** WebAuthn Level 2 o successivo, encoding chiave COSE, CBOR e suite firma ES256/EdDSA, usando librerie mantenute anziché primitive scritte a mano.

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

Le passkey devono viaggiare nello stesso contenitore backup sigillato di account e authenticator, ri-cifrate sotto la chiave destinazione. Il pattern merge è quello che M4 ha stabilito: stesso identificatore, vince il timestamp più recente.

### 3.6 Daemon locale ed estensione browser (opzionale, ultimo)

Solo se l’authenticator di sistema risultasse insufficiente per un browser o SO supportato si considererebbe
un bridge locale, con estensione browser companion. Aggiungerebbe superficie attacco rete locale e
manutenzione per browser, quindi è differito finché il platform authenticator non è Shipped e la lacuna
è reale. Nessun bridge è progettato o schedulato.

---

## 4. Decisioni e alternative rifiutate

| Decisione | Perché |
|-----------|--------|
| Platform authenticator di sistema, non extension-first | Esperienza nativa, nessuna install per browser, presenza mediata dal SO |
| Chiave privata cifrata sotto vault key | Stesso modello a riposo di password e seed authenticator |
| Firma solo dopo gesto OS | Un platform authenticator non deve assertare senza presenza utente |
| Estensione browser differita | Il daemon è fallback, non l’architettura |
| Le passkey viaggiano nel contenitore sigillato esistente | Nessun trasporto nuovo; ri-cifratura per identificatore |

Rifiutato: prodotto solo estensione, chiave privata plaintext, firma senza presenza utente e servizio cloud sync passkey separato.

**Aperto:** se le passkey vivono in uno store separato o incorporate in una voce account, e quali piattaforme sono in ambito per 2.6.0.

---

## 5. Componenti

| Responsabilità | Ruolo |
|----------------|-------|
| Record passkey | Campi, chiavi di corrispondenza, merge, lista backup |
| Integrazione store cifrato | Nuovo insieme di record e aggiornamento schema |
| Motore WebAuthn | Gestione challenge, encoding, costruzione assertion |
| Provider di piattaforma | Registrazione OS e bridge nell’app, per piattaforma |
| Backup e trasferimento | Lista passkey opzionale, ri-cifratura al restore |
| UI | Lista passkey, dettaglio, opzione di collegamento account |

---

## 6. Security properties

- [ ] Una passkey può essere creata da browser o app nativa tramite prompt OS, con l’app come provider.
- [ ] La chiave privata è ciphertext a riposo e plaintext solo durante la firma.
- [ ] Un’assertion richiede gesto user-presence; nessun percorso di firma silenziosa.
- [ ] Match relying-party e user-handle impediscono uso credenziale per altro servizio.
- [ ] Il signature counter si aggiorna dopo l’assertion e sopravvive a backup e merge.
- [ ] Una passkey completa andata e ritorno nel contenitore backup sigillato e nel trasferimento locale con ri-cifratura.
- [ ] Ogni piattaforma supportata documenta il proprio percorso provider; una piattaforma non supportata mostra stato chiaro invece di fallire opacamente.
- [ ] Nessuna estensione browser è richiesta per il percorso primario.

---

## 7. Rischi e voci aperte

| Rischio | Mitigazione |
|---------|-------------|
| Le API OS authenticator differiscono e possono richiedere registrazione o firma privilegiate | Prototipare presto i percorsi Windows e macOS; mantenere stretta l’interfaccia verso l’app |
| Linux non ha API platform-authenticator uniforme | Limitare 2.6.0 a Windows e macOS; rivedere Linux quando la piattaforma è Shipped |
| Attestation e validazione relying-party sono facili da sbagliare | Preferire API piattaforma; testare con servizi reali |
| Le passkey sono alto valore e difficili da backupare | Includerle nel backup sigillato e trasferimento dal giorno uno |
| Store separato rispetto a record incorporato | Decidere prima del lavoro schema; il resto dell’architettura favorisce store separato |
| La firma richiede vault sbloccato | Definire flusso unlock e presenza; non tenere mai vault key in buffer plaintext di lunga durata |
| Lacune copertura browser | Daemon ed estensione sono fallback, non il piano |

---

## 8. Provenance

Riassume l’ambito 2.6.0 come Planned; nessuna parte è implementata. Superfici API piattaforma, bundle identifier e ubicazioni sorgente sono trattenuti sotto il disclosure model nell’[index](../documentation-set.md).
