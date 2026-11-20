# M0 — Foundation and product shell

| | |
|---|---|
| **Releases** | 2.0 – 2.1 |
| **Status** | Shipped |
| **Depends on** | — |
| **Unlocks** | M1, M2, M3 |
| **Theme** | Password manager local-first multipiattaforma con sblocco store una tantum |

---

## 1. Goal

Rilasciare un password manager utilizzabile su Windows, macOS, iOS e Android con vault locale, segreti
cifrati a riposo e sblocco a pagamento come acquisto store una tantum anziché abbonamento o account.

M0 è la baseline che le milestone di sicurezza successive induriscono. Diversi suoi compromessi sono il
motivo per cui esistono M1–M4.

---

## 2. Problem

Il prodotto serviva un guscio funzionante prima di giustificare un’architettura di sicurezza:

- Quattro piattaforme con regole diverse per finestra, tray, packaging e store.
- Vault utilizzabile senza account, con social sign-in opzionale.
- Sblocco a pagamento che funziona offline e sopravvive alla reinstall senza server di licenza.
- Modello dati abbastanza semplice da spedire: categorie di voci login.

---

## 3. Design

### 3.1 Application shell

- Un codebase Flutter con shell di navigazione condivisa.
- Desktop si chiude nel system tray invece di uscire, con menu tray (show, quick search, launch at startup, quit) e hotkey quick-search globale che apre una finestra di ricerca compatta.
- Avvio opzionale al login OS.
- Mobile usa bottom navigation; desktop una sidebar con le stesse destinazioni.
- UI localizzata; il prodotto spedisce 13 lingue.

### 3.2 Vault data model

Mappa da nome categoria a lista ordinata di voci, persistita come documento unico.

Una voce ha titolo, password, nota opzionale e ora ultimo aggiornamento. Solo la password è
ciphertext; titolo e nota sono metadata riservati. Un titolo è univoco nella categoria e la lunghezza
è limitata.

- L’ordine delle categorie è l’ordine delle chiavi mappa; le voci sono più recenti per prima per updated time.
- La prima installazione crea due categorie di esempio.

### 3.3 Cryptography and key storage

- Una vault key da 32 byte è generata al primo uso.
- Ogni password è cifratura autenticata con nonce random.
- La vault key era protetta da secure storage di piattaforma; hardware wrapping e presenza per uso
  arrivano in M2.

### 3.4 Feature set

| Area | Behaviour |
|------|-----------|
| Vault | Categorie, add / edit / delete, spostamento tra categorie, titoli univoci |
| Generator | Lunghezza e set caratteri regolabili, indicatore forza, copy |
| Security | Score più lista password deboli / riusate / vecchie, drill nella voce |
| Search | Match multi-termine con frasi tra virgolette |
| Backup | Export JSON e merge per updated time |
| Lock | Lock screen PIN, biometrics opzionale, auto-lock, lock manuale |
| Accounts | Email, Google, Apple, guest mode |
| Settings | Lingua, tema, comportamento clipboard, gestione dati |
| Profile | Informazioni account e utilizzo |

### 3.5 Paid unlock

- Acquisto non consumable una tantum tramite gli store di piattaforma.
- Il restore è supportato, incluso uso offline di un entitlement già verificato.

### 3.6 Packaging

- Build desktop e mobile da una pipeline condivisa.
- Ogni piattaforma è distribuita tramite il proprio store e, dove applicabile, download vendor.
- Metadata store e pagine policy preparate per piattaforma.

---

## 4. Decisions that survived M0

1. **Vault solo locale.** Nessun server memorizza vault o chiave.
2. **Modello categoria → voce.** Resta l’account store in M5; altri tipi di record hanno store propri.
3. **Cifratura autenticata per segreto.** Resta la primitiva in ogni milestone successiva.
4. **Sblocco store una tantum.** Invariato; indurito solo lo state machine dell’entitlement.
5. **Uso senza account.** Guest mode resta percorso di primo livello.
6. **Titolo univoco per categoria.** Ancora enforced dal database cifrato in M3.
7. **13 lingue.** Ogni feature successiva aggiunge stringhe in tutte.

---

## 5. Limitations that forced later milestones

| Limitation | Closed by |
|------------|-----------|
| La vault key era protetta solo da secure storage OS | M2 — wrap hardware / OS con gesto utente |
| Le password decifrate vivevano in valori testo immutabili non azzerabili | M1 — buffer cancellabili e input protetto |
| La clipboard teneva i segreti copiati indefinitamente | M1 — auto-clear |
| L’intero vault era un documento riscritto | M3 — store relazionale cifrato |
| Il backup non raggiungeva la barra di riservatezza per un file che esce dal dispositivo | M4 — contenitore sigillato |
| Il trasferimento non raggiungeva la barra zero-trust su rete non fidata | M4 — sessione post-quantum autenticata |
| Nessun authenticator, wallet o passkey | M1, M5 / M6, M7 |

Ogni milestone successiva rimuove una debolezza concreta di M0 anziché aggiungere feature per sé.

---

## 6. Components

| Responsibility | Role |
|---------------|------|
| App shell | Navigazione, locale, task avvio, integrazione desktop |
| Vault UI | Lista categorie, editor voci, righe voci, ricerca |
| Cryptographic service | Accesso vault key e cifratura per segreto |
| Lock service | Verifica PIN e stato lock |
| Security scoring | Legge solo l’account store |
| Purchase services | In-app purchase piattaforma e stato entitlement |
| Localization | Cataloghi stringhe condivisi per ogni lingua supportata |

---

## 7. Security properties

- [x] L’utente può creare categorie e voci, modificarle e spostarle tra categorie.
- [x] Le password sono ciphertext a riposo e si decifrano solo alla rivelazione.
- [x] L’app si blocca su richiesta e dopo il periodo di inattività configurato.
- [x] Il vault si comporta allo stesso modo sulle quattro piattaforme Shipped con lo stesso modello dati.
- [x] Un acquisto store sblocca le superfici a pagamento e può essere ripristinato.
- [x] Nessun account è richiesto per l’uso guest.
- [x] Tutte le stringhe visibili esistono nelle lingue supportate.

Le proprietà M0 sono storiche: descrivono cosa è Shipped, non un nuovo piano di test.

---

## 8. Risks carried into M1

- La vault key è sicura quanto il file secure-storage (M2 chiude questo).
- La gestione segreti si appoggia a testo immutabile (M1 chiude questo).
- Riscritture documento intero rischiano scritture parziali e perdita dati (M3 chiude questo).
- Il percorso backup è un gap di riservatezza (M4 chiude questo).
- L’entitlement si verifica con lo store di piattaforma. Accettato: nessun server, quindi nessun
  enforcement licenza lato server; il prodotto vende comodità anziché abbonamento.

---

## 9. Provenance

Derivato dal comportamento Shipped delle release 2.0–2.1 e dalla cronologia release pubblica. Gli
identificatori implementativi sono trattenuti sotto il disclosure model nell’[index](../documentation-set.md).