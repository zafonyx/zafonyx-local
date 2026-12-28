# M0 — Fondamenta e guscio del prodotto

| | |
|---|---|
| **Release** | 2.0 – 2.1 |
| **Status** | Shipped |
| **Dipende da** | — |
| **Sblocca** | M1, M2, M3 |
| **Tema** | Vault locale local-first multipiattaforma con sblocco store una tantum |

---

## 1. Obiettivo

Rilasciare un vault locale utilizzabile su Windows, macOS, iOS e Android, dove il vault è locale, i segreti
sono cifrati a riposo e lo sblocco a pagamento è un acquisto store una tantum anziché un abbonamento o un account.

M0 è la baseline che le milestone di sicurezza successive induriscono. Diversi suoi compromessi sono il
motivo per cui esistono M1–M4.

---

## 2. Problema

Il prodotto serviva un guscio funzionante prima di giustificare un’architettura di sicurezza:

- Quattro piattaforme con regole diverse per input, packaging e store.
- Un vault senza sistema di account: installabile e utilizzabile direttamente, senza sign-in né profilo remoto.
- Sblocco a pagamento che funziona offline e sopravvive alla reinstall senza server di licenza.
- Modello dati abbastanza semplice da spedire: categorie di voci login.

---

## 3. Design

### 3.1 Guscio applicativo

- Un codebase Flutter con shell di navigazione condivisa.
- Desktop si chiude nel system tray invece di uscire, con menu tray (mostra, ricerca rapida, avvia all’avvio, esci) e hotkey quick-search globale che apre una finestra di ricerca compatta.
- Avvio opzionale al login OS.
- Mobile usa bottom navigation; desktop una sidebar con le stesse destinazioni.
- UI localizzata; il prodotto spedisce 13 lingue.

### 3.2 Modello dati del vault

Mappa da nome categoria a lista ordinata di voci, persistita come documento unico.

Una voce ha titolo, password, nota opzionale e ora di ultimo aggiornamento. Solo la password è
ciphertext; titolo e nota sono metadata riservati. Un titolo è univoco nella categoria e la lunghezza
è limitata.

- L’ordine delle categorie è l’ordine delle chiavi mappa; le voci sono più recenti per prima per ora di aggiornamento.
- La prima installazione crea due categorie di esempio.

### 3.3 Crittografia e custodia delle chiavi

- Una vault key da 32 byte è generata al primo uso.
- Ogni password è cifratura autenticata con nonce random.
- La vault key era protetta da secure storage di piattaforma; hardware wrapping e presenza per uso
  arrivano in M2.

### 3.4 Insieme di funzionalità

| Area | Comportamento |
|------|---------------|
| Vault | Categorie, voci login, aggiungi / modifica / elimina, spostamento tra categorie, titoli univoci |
| Generator | Lunghezza e set caratteri regolabili, indicatore forza, copia |
| Security | Punteggio più lista password deboli / riusate / vecchie, approfondimento nella voce |
| Search | Corrispondenza multi-termine con frasi tra virgolette |
| Backup | Export JSON e merge per ora di aggiornamento |
| Lock | Schermata di blocco con PIN, biometria opzionale, blocco automatico, blocco manuale |
| Account system | Nessuno: il vault si apre direttamente, senza sign-in né profilo remoto |
| Settings | Lingua, tema, impostazioni clipboard, gestione dati |
| Profile | Informazioni di utilizzo locali e ripristino degli acquisti; nessun login account |

### 3.5 Sblocco a pagamento

- Acquisto non consumabile una tantum: tramite gli store di piattaforma, oppure direttamente per la
  build single-machine.
- Il restore è supportato, incluso uso offline di un entitlement già verificato.

### 3.6 Packaging

- Build desktop e mobile da una pipeline condivisa.
- Ogni piattaforma è distribuita tramite il proprio store e, dove applicabile, download vendor.
- Metadata store e pagine policy preparate per piattaforma.

---

## 4. Decisioni sopravvissute a M0

1. **Vault solo locale.** Nessun server memorizza vault o chiave.
2. **Modello categoria → voce.** Resta lo store delle voci di login (account); i tipi di voce del vault aggiunti nella 2.3.8 condividono lo store con campi propri, e altri tipi di record hanno store propri.
3. **Cifratura autenticata per segreto.** Resta la primitiva in ogni milestone successiva.
4. **Sblocco store una tantum.** Invariato; indurito solo lo state machine dell’entitlement.
5. **Nessun sistema di account.** Il vault si apre direttamente, senza sign-in, social login né profilo remoto.
6. **Titolo univoco per categoria.** Ancora imposto dal database cifrato in M3.
7. **13 lingue.** Ogni feature successiva aggiunge stringhe in tutte.

---

## 5. Limitazioni che hanno imposto le milestone successive

| Limitazione | Chiusa da |
|-------------|-----------|
| La vault key era protetta solo da secure storage OS | M2 — wrap hardware / OS con gesto utente |
| Le password decifrate vivevano in valori testo immutabili non azzerabili | M1 — buffer cancellabili e input protetto |
| La clipboard teneva i segreti copiati indefinitamente | M1 — auto-clear |
| L’intero vault era un documento riscritto | M3 — store relazionale cifrato |
| Il backup non raggiungeva la barra di riservatezza per un file che esce dal dispositivo | M4 — contenitore sigillato |
| Il trasferimento non raggiungeva la barra zero-trust su rete non fidata | M4 — sessione post-quantum autenticata |
| Nessun authenticator, wallet o passkey | M1, M5 / M6, M7 |

Ogni milestone successiva rimuove una debolezza concreta di M0 anziché aggiungere feature per sé.

---

## 6. Componenti

| Responsabilità | Ruolo |
|----------------|-------|
| Guscio app | Navigazione, locale, attività di avvio, integrazione desktop |
| UI vault | Lista categorie, editor voci, righe voci, ricerca |
| Servizio crittografico | Accesso vault key e cifratura per segreto |
| Servizio di blocco | Verifica PIN e stato di blocco |
| Valutazione della sicurezza | Legge solo l’account store |
| Servizi di acquisto | Acquisto in-app di piattaforma e stato entitlement |
| Localizzazione | Cataloghi stringhe condivisi per ogni lingua supportata |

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

## 8. Rischi portati in M1

- La vault key è sicura quanto il file secure-storage (M2 chiude questo).
- La gestione segreti si appoggia a testo immutabile (M1 chiude questo).
- Riscritture documento intero rischiano scritture parziali e perdita dati (M3 chiude questo).
- Il percorso backup è un gap di riservatezza (M4 chiude questo).
- L’entitlement si verifica con lo store di piattaforma, oppure per la build single-machine con
  l’endpoint di entitlement del vendor. Accettato: non c’è un servizio di licenza davanti al vault,
  quindi il prodotto vende comodità anziché abbonamento.

---

## 9. Provenance

Derivato dal comportamento Shipped delle release 2.0–2.1 e dalla cronologia release pubblica. Gli
identificatori implementativi sono trattenuti sotto il disclosure model nell’[index](../documentation-set.md).
