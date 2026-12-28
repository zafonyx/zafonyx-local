# Zafonyx Local — insieme di documentazione

Documentazione tecnica pubblica per **Zafonyx Local**, un vault locale per dati di sicurezza. Login,
passkey, chiavi SSH, chiavi API e coppie di chiavi restano sui dispositivi dell’utente; la
sincronizzazione e la condivisione unidirezionale avvengono sulla rete locale, e l’esportazione e
l’importazione del backup spostano un contenitore sigillato. Descrive l’architettura di sicurezza
raggiunta, le garanzie mirate e le milestone ancora aperte.

| | |
|---|---|
| **Document status** | Public |
| **Copre** | Release 2.0–2.4.1 (Shipped) e 2.5.0 (Planned) |
| **Pubblico** | Utenti, revisori sicurezza, integratori, clienti potenziali |
| **Non è** | Guida implementativa, report di audit o sostituto della vostra valutazione delle minacce |

Nuovo all’insieme? Partite dalla [pagina principale della locale](README.md) per il percorso di
valutazione in 30 minuti, o da [00-overview](milestones/00-overview.md) per tutta l’architettura in una pagina.

---

## L’insieme di documenti

| Documento | Cosa copre |
|----------|----------------|
| [cryptography](cryptography.md) | Primitive, gerarchia chiavi, tier di custodia, policy parametri, cosa non è affermato |
| [threat-model](threat-model.md) | Asset, avversari, confini di fiducia, sintesi STRIDE, rischio residuo |
| [data-protection](data-protection.md) | Inventario dati, percorsi di uscita, terze parti, conservazione, eliminazione |
| [assurance](assurance.md) | Cosa è verificato, come, cosa non è certificato, prove sotto NDA |
| [data-monitor](data-monitor.md) | Ricetta pratica per macOS e Windows per osservare il traffico di rete proprio dell’app e confrontarlo con l’affermazione |
| [enterprise-faq](enterprise-faq.md) | Risposte in forma procurement, elenco N/A, confine NDA |
| [glossary](glossary.md) | Ogni termine usato qui, definito una volta |
| [open-questions](open-questions.md) | Decisioni di ambito aperte, limitazioni note, come leggere un’affermazione |
| [milestones/00-overview](milestones/00-overview.md) | Architettura, dipendenze, invarianti trasversali |
| [milestones/](milestones/) m0–m7 | Un documento per milestone |

Tre documenti sono le risposte di primo livello che un revisore commerciale chiede per prime:
**cryptography** (il design è solido?), **data-protection** (cosa esce dal dispositivo),
**assurance** (chi ha controllato e cosa succede quando si segnala un difetto).

---

## Modello di disclosure

Questi documenti seguono il livello di disclosure che i prodotti di sicurezza commerciali usano
normalmente per materiale pubblico: sufficiente perché lettore, revisore o cliente potenziale
giudichi il design, e non sufficiente per scrivere il software o mirare un attacco a una build specifica.

**Pubblicato**

- Obiettivi prodotto e la proprietà di sicurezza che ogni milestone stabilisce.
- Threat model, design scelto e alternative scartate.
- Primitive crittografiche e parametri che influenzano garanzie user-facing.
- Quale classe di capacità hardware o OS usa una piattaforma, a livello di capacità.
- Garanzie verificabili dall’esterno dell’implementazione.
- Limitazioni note e rischio residuo.
- Timeline release e dipendenze milestone.

**Trattenuto**

- Dettaglio implementativo per piattaforma: scelte API, sequenze di chiamata, moduli e classi, bridge nativi.
- Layout repository, percorsi file, nomi funzione, percorsi test.
- Schemi database, tabelle e colonne, design indici.
- Nomi chiavi storage persistente, nomi item keystore OS, chiavi di configurazione.
- Wire format: nomi campo, layout byte, associated data, path endpoint, codici stato.
- Bundle identifier, product ID store, configurazione firma, endpoint ambiente.
- Valori esatti di tuning per costi, timeout, budget retry, limiti dimensione.
- Qualsiasi credenziale, segreto o valore per dispositivo.

**La linea tra i due**

- **Le costanti standard sono pubblicate esattamente.** Un periodo TOTP predefinito, dimensione chiave
  cipher, lunghezza tag — fissate da uno standard pubblicato e nasconderle oscurerebbe solo qualcosa già
  nel dominio pubblico.
- **I valori di tuning prodotto sono pubblicati come intervalli o affermazioni qualitative.** «Un numero
  limitato di fallimenti avvia un cooldown» è pubblicato; il numero no. Il lettore può giudicare il
  comportamento senza un budget preciso per attaccare.
- **Capacità, non configurazione.** «Si appoggia a un chip di sicurezza, rilascio dopo un gesto» è
  pubblicato; API, nome item e sequenza di chiamate no.
- **Il test per ogni frase**: descrive *cosa è garantito* o *come è costruito*? Aiuterebbe a mirare una
  build specifica? Nomina un artefatto interno, documento o persona? Una frase che fallisce una di queste
  è riscritta o tagliata.

**Su richiesta**

Materiale implementativo più profondo non è pubblicato. Dove un impegno lo richiede davvero, si condivide
solo sotto accordo scritto e mai in un repository pubblico — vedere
[assurance §6](assurance.md#6-prove-sotto-nda).

**Segnalazioni di sicurezza**

Se credete di aver trovato una vulnerabilità, segnalatela in privato tramite il canale in
[SECURITY.md](SECURITY.md). Non aprite un issue pubblico. Indicate piattaforma e versione e non
includete mai contenuti reali del vault.

---

## Milestone

| # | Milestone | Release | Status | Tema |
|---|-----------|---------|--------|-------|
| M0 | [Fondamenta e guscio del prodotto](milestones/m0-foundation.md) | 2.0 – 2.1 | Shipped | App multipiattaforma, vault locale, sblocco store una tantum |
| M1 | [Vault sicuro per i segreti](milestones/m1-secret-safe-vault.md) | 2.2.0 – 2.2.7 | Shipped | Codici authenticator, segreti cancellabili, igiene clipboard |
| M2 | [Radice di fiducia hardware](milestones/m2-hardware-root-of-trust.md) | 2.2.7 | Shipped su quattro piattaforme | Chiave vault hardware-wrapped, rilasciata solo con presenza utente |
| M3 | [Archivio dati cifrato](milestones/m3-encrypted-data-store.md) | 2.2.8 | Shipped | Store relazionale cifrato con migrazione verificata |
| M4 | [Trasferimento zero-trust](milestones/m4-zero-trust-transfer.md) | 2.3.0 | Shipped | Contenitore backup sigillato, condivisione unidirezionale, pairing post-quantum |
| M5 | [Wallet: carte bancarie](milestones/m5-wallet-bank-cards.md) | 2.5.0 | Planned | Divisione Account / Wallet / Securities, record carte |
| M6 | [Wallet: criptovalute](milestones/m6-crypto-wallet.md) | 2.5.0 | Planned | Record backup crypto solo storage |
| M7 | [Passkey](milestones/m7-passkeys.md) | 2.4.0 | Shipped | Storage passkey e authenticator di piattaforma |

Leggere [open-questions.md](open-questions.md) per decisioni di ambito aperte e limiti di ogni affermazione.

## Legenda degli status

| Status | Significato |
|--------|---------|
| Shipped | Disponibile in una build rilasciata |
| In progress | Parzialmente disponibile; non completo su ogni piattaforma supportata |
| Planned | Il design esiste, l’implementazione non è iniziata |

## Regole di base

1. **Le proprietà di sicurezza sono invarianti, non feature.** Le regole in
   [00-overview](milestones/00-overview.md#3-invarianti-trasversali) valgono per ogni milestone.
   Indebolirne una richiede un record di decisione esplicito.
2. **I segreti sono byte, non testo.** Un segreto decifrato non è mai tenuto come stringa immutabile;
   vive in un buffer cancellabile con un solo proprietario.
3. **Nessun downgrade silenzioso.** I gate di versione e protocollo rifiutano un peer vecchio anziché
   ricadere su un percorso più debole.
4. **I metadata sono dati.** Nomi categoria, titoli voci e note sono riservati quanto i segreti accanto.
5. **I tipi di record sono isolati.** I tipi di voce del vault (login, chiave SSH, chiave API,
   coppia di chiavi pubblico/private) condividono lo store delle voci del vault ma mantengono i
   propri insiemi di campi; item authenticator, passkey, carte e backup crypto non condividono con
   loro lista né schema.
6. **Le affermazioni sono scoping.** Una garanzia qui copre dati a riposo e trasporto di rete. Non
   afferma di sopravvivere a un OS compromesso o a un processo live iniettato.

## Convenzioni

- «Vault key» indica la chiave simmetrica da 32 byte che protegge i contenuti del vault.
- «Sealed» indica cifratura autenticata sotto una chiave che solo la parte prevista può derivare.
- «Hardware-sealed» indica che la chiave del vault è wrappata da una chiave non esportabile da chip o
  keystore OS, e il rilascio richiede presenza utente.
- «Tipo di voce del vault» indica login, chiave SSH, chiave API o coppia di chiavi pubblico/private.
  Ogni tipo mostra solo i campi di cui ha bisogno; solo le voci login sono offerte da Password
  Autofill e Quick Search.
- I numeri di release si riferiscono alle versioni pubbliche dell’app.
- Gli identificatori di affermazione (`CRY-nn`, `THR-nn`, `DAT-nn`, `ASR-nn`) sono definiti una volta e
  citabili. La CI verifica che nessuno resti dangling.