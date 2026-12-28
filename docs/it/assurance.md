# Assurance

Cosa è verificato su Zafonyx Local, come si verifica e cosa non è verificato affatto. Questo
documento consente a un revisore di separare una garanzia testata da un’intenzione di progetto — e
di tenere le lacune in evidenza anziché scoprirle in un questionario.

| | |
|---|---|
| **Document status** | Public |
| **Si applica a** | 2.0–2.4.1 (Shipped); le voci Planned sono indicate |
| **Claim identifiers** | `ASR-nn` |
| **Da leggere con** | [open questions](open-questions.md) per i limiti di ogni affermazione |

---

## 1. Cosa è verificato

Ogni proprietà di sicurezza Shipped è controllata da un test che fallisce se la proprietà si rompe.
Le proprietà sono elencate per milestone; questa tabella indica come vengono verificate.

| Proprietà | Verifica | Milestone |
|----------|-------|-----------|
| I segreti sono ciphertext a riposo e si decifrano solo alla rivelazione | Round-trip e ispezione a riposo | M0, M1 |
| Una cartella app-data copiata non restituisce la chiave del vault su piattaforma con hardware | Tentativo copia-e-apertura su dispositivi reali | M2 |
| Rilasciare la chiave richiede presenza; annullare lascia il vault bloccato | Test negativo per tier | M2 |
| Correggere un wrap fallito non re-chiave né isola un vault | Iniezione di guasti durante l’upgrade del wrap | M2 |
| La migrazione porta ogni record e cancella il vecchio formato solo dopo verifica | Confronto completo, poi rollback su guasto iniettato | M3 |
| Titoli duplicati e link orfani sono rifiutati dallo store | Tentativo da ogni percorso di scrittura | M3 |
| Un contenitore si apre solo con la passphrase corretta e rifiuta ogni manomissione | Round-trip, corruzione di un bit su corpo e header | M4 |
| Un trasferimento richiede token di pairing e PIN di sessione | Test negativi a coppie: token giusto/PIN sbagliato, token sbagliato/PIN giusto | M4 |
| Token e PIN errati falliscono allo stesso modo | Confronto del comportamento osservabile | M4 |
| Una vecchia versione di protocollo è rifiutata prima della connessione | Tentativo di downgrade di versione | M4 |
| Il ricevente non può scrivere nel vault del mittente | Tentativo di scrittura durante una sessione di condivisione | M4 |
| I codici monouso importati corrispondono all’app di origine | Confronto con generatori di riferimento | M1 |
| Una chiave privata passkey è ciphertext a riposo e viene rilasciata per la firma solo dopo presenza utente | Ispezione a riposo e test negativo che annulla il prompt di presenza | M7 |
| Un’assertion richiede un gesto di presenza utente; non esiste un percorso di firma silenziosa | Tentativo di assertion senza gesto e con il vault bloccato | M7 |
| Le passkey fanno round-trip attraverso backup e trasferimento, ri-cifrate; un peer più vecchio riceve solo password e codici | Controlli round-trip e cross-version tra peer | M7 |
| I tipi di voce del vault mantengono separati campi e segreti; solo le voci login sono offerte da Autofill e Quick Search | Round-trip per tipo e controlli negativi di visibilità | 2.3.8 |
| Le chiavi private SSH sono ciphertext a riposo e vengono rilasciate per firmare solo dopo approvazione per richiesta; una richiesta rifiutata, annullata o bloccata non firma nulla | Ispezione a riposo, test negativi di approvazione e blocco, e test di ambito degli host | 2.3.8 |
| Password Autofill offre solo voci login corrispondenti, richiede un vault sbloccato e cancella la copia di Autofill Apple al blocco | Fixture corrispondenti, test negativi del gate di blocco e ispezione a riposo della copia | 2.3.4 |

**`ASR-01`** Una proprietà di sicurezza è trattata come Shipped solo quando un test può fallire su di essa.
Proprietà senza controllo eseguibile sono descritte come progettate, non come garantite.

**`ASR-02`** La custodia delle chiavi è verificata su hardware reale per ogni tier supportato, incluso un
dispositivo senza chip di sicurezza, così il percorso degradato è esercitato anziché assunto.

---

## 2. Come avviene la verifica

Al livello che un revisore richiede, senza pubblicare un piano di test che sarebbe una mappa
dell’implementazione:

- **Round-trip e ispezione a riposo** per ogni tipo di record cifrato.
- **Test negativi** per ogni gate: credenziale errata, prompt annullato, input manomesso,
  peer degradato, messaggio ripetuto, richiesta di firma SSH rifiutata e richiesta Autofill con vault bloccato.
- **Iniezione di guasti** nei due punti in cui un fallimento potrebbe perdere dati: upgrade del wrap e
  migrazione dello store.
- **Matrice dispositivi** per i tier di custodia, su hardware ed emulatori, incluso il percorso senza chip.
- **Confronto comportamentale** dove la garanzia riguarda l’indistinguibilità — un token errato deve
  apparire esattamente come un PIN errato al peer.
- **Controlli su piattaforma e browser** per la creazione e l’assertion delle passkey attraverso i
  provider del sistema operativo supportati, non solo un mock relying party.

**`ASR-03`** I test coprono il percorso di fallimento, non solo quello di successo. Una garanzia che
regge solo quando nulla va storto non è una garanzia.

---

## 3. Cosa non è verificato

Detto chiaramente, perché un revisore lo scoprirà comunque e una sorpresa costa più fiducia
di una lacuna dichiarata.

| Non fatto | Cosa significa per voi |
|----------|----------------------|
| **Nessun audit di sicurezza di terze parti** | Nessuna società indipendente ha revisionato questo design o questa implementazione. Tutta l’assurance qui è di prima parte |
| **Nessun report di penetration test** | Non esiste nulla da condividere, pubblicamente o sotto NDA |
| **Nessuna certificazione** | Nessun SOC 2, ISO/IEC 27001, FIPS 140-3 o Common Criteria. Qualsiasi certificato visto per un prodotto dal nome simile non è questo prodotto |
| **Nessuna verifica formale** | Il design è revisionato e testato, non dimostrato |
| **Nessun bug bounty** | Le segnalazioni sono benvenute e accreditate; non sono retribuite |
| **Nessun SBOM pubblicato** | Non ancora prodotto; disponibile su richiesta e previsto per una release futura |
| **Nessuna affermazione di build riproducibile** | Le build store sono distribuite tramite gli store di piattaforma; non rivendichiamo una build verificabile |
| **Nessuna affermazione di sandbox runtime** | Un processo live iniettato è fuori ambito; vedere il [threat model](threat-model.md#5-rischio-residuo) |

**`ASR-04`** L’assenza di un audit è dichiarata, non insinuata. Dove una garanzia si appoggia solo a test
di prima parte, questo documento lo dice.

---

## 4. Distribuzione e aggiornamenti

**`ASR-05`** Le build store sono distribuite tramite gli store di piattaforma, che firmano e
consegnano gli aggiornamenti. Non c’è un canale di aggiornamento sideload per una build store. La
build single-machine è distribuita direttamente e legge inoltre una definizione di aggiornamento da
`app.passwordsafevault.com`; tale definizione descrive la schermata di aggiornamento e non porta
dati del vault — il suo nome server è elencato in
[data-monitor §8](data-monitor.md#8-i-nomi-server-attesi-allow-list).

**`ASR-06`** Un aggiornamento preserva il vault: l’identità del pacchetto è stabile tra le release e un
cambio di custodia riscrive il wrap record anziché i contenuti del vault, quindi l’upgrade non
ricifra le voci né invalida un acquisto.

**`ASR-07`** Le versioni supportate e la policy di fix sono in [SECURITY.md](SECURITY.md).
Una linea superata riceve solo fix critici, a nostra discrezione; le linee a fine vita non ne ricevono.

---

## 5. Gestione delle vulnerabilità

Sintesi da [SECURITY.md](SECURITY.md), che fa fede:

- Segnalazione privata tramite GitHub Private Vulnerability Reporting su questo repository.
- Obiettivi: conferma entro 5 giorni lavorativi, valutazione entro 10, fix ad alta gravità entro 30,
  divulgazione coordinata di norma 90 giorni dopo la segnalazione. Obiettivi, non impegni contrattuali.
- Advisory pubblicati come GitHub Security Advisories, con CVE richiesto ove appropriato.
- Safe harbour per ricerca in buona fede nell’ambito dichiarato.

**`ASR-08`** Una vulnerabilità segnalata che contraddice un’affermazione pubblicata è trattata come difetto
anche nella documentazione e nel codice, e entrambi sono corretti.

---

## 6. Prove sotto NDA

Dove un impegno richiede davvero più di quanto contiene questo repository — dettaglio per piattaforma,
schemi, layout wire, prove di test — si condivide solo sotto accordo scritto e mai in un repository
pubblico. Cosa copre e cosa no:

**Disponibile sotto accordo scritto**

- Dettaglio implementativo della custodia per piattaforma e il tier di ogni classe di dispositivo.
- Prove di test per le proprietà del §1 e la matrice dispositivi usata.
- Documentazione di schema e wire format, per un integratore che deve interoperare.
- Percorso guidato dell’architettura con i manutentori.
- Elenco corrente di problemi noti e stato della remediation.

**Non disponibile sotto alcun accordo**

- La chiave del vault, i dati di un cliente o qualsiasi valore per dispositivo.
- Pareri di audit che non esistono. Un NDA non crea prove.
- Un’affermazione di conformità a cui non siamo stati valutati.

**`ASR-09`** Nulla di trattenuto lo è per proteggere la reputazione del prodotto. È trattenuto per non
pubblicare una mappa d’attacco. Tutto ciò che è materiale per una decisione di fiducia è già in questo
repository.

---

## 7. Tracciabilità

Le affermazioni portano identificatori così un revisore può citarle e questo repository può controllarsi:

| Prefisso | Documento |
|--------|----------|
| `CRY-nn` | [cryptography](cryptography.md) |
| `THR-nn` | [threat model](threat-model.md) |
| `DAT-nn` | [data protection](data-protection.md) |
| `ASR-nn` | questo documento |

**`ASR-10`** Ogni identificatore è definito esattamente una volta e ogni riferimento si risolve. Il
controllo è automatizzato e gira in CI a ogni push e pull request: fallisce su identificatore dangling o
duplicato, link o anchor rotto, tabella release incoerente, documento fuori dal modello di disclosure,
insieme di documenti ridotto che farebbe passare il controllo in modo vacuo, o commit che accredita uno
strumento automatizzato come co-autore.

---

## 8. Provenance

Costruito dalle liste di proprietà e dalle sezioni rischio di
[M0](milestones/m0-foundation.md#7-security-properties) fino a
[M4](milestones/m4-zero-trust-transfer.md#6-security-properties), le proprietà passkey in
[M7 §6](milestones/m7-passkeys.md#6-security-properties), i controlli Shipped 2.3.4–2.3.8 per
Password Autofill, i tipi di voce del vault e l’SSH agent, le regole di compatibilità in
[open questions §3](open-questions.md#3-regole-di-compatibilità-e-aggiornamento) e
[SECURITY.md](SECURITY.md). Nessun piano di test interno, tracker difetti o registro di impegno è riprodotto.