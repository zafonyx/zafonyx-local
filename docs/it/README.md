# Zafonyx Local — Documentazione di sicurezza pubblica

[Zafonyx Local](https://www.zafonyx.com) è un vault locale per dati di sicurezza su Windows, macOS,
iOS/iPadOS e Android. Login, passkey, chiavi SSH, chiavi API e coppie di chiavi restano sui vostri dispositivi.
Condivideteli tra dispositivi, esportate un backup sigillato e reimportatelo. Non c’è un vault cloud né
sincronizzazione cloud. Questo repository ne contiene la documentazione di sicurezza pubblica: cosa protegge il prodotto, come è progettato per proteggerlo e cosa non dichiara.

| | |
|---|---|
| **Document status** | Public |
| **Si applica a** | Release dalla 2.0 alla 2.4.1 (Shipped) e 2.5.0 (Planned) |
| **Destinatari** | Revisori di sicurezza, team procurement, integratori, utenti |
| **Licence** | [CC BY-ND 4.0](../../LICENSE) |

---

## Valutare questo prodotto in 30 minuti

Non servono NDA, call commerciali o questionari per un’opinione di primo livello. Leggete in
quest’ordine e fermatevi quando il vostro standard di revisione è soddisfatto.

| Tempo | Da leggere | La domanda a cui risponde |
|------|------|-------------------------|
| 5 min | Questa pagina | Cos’è e cosa onestamente non è? |
| 10 min | [Cryptography](cryptography.md) | Quali primitive, quali chiavi, dove riposano, cosa non è dimostrato |
| 5 min | [Threat model](threat-model.md) | Contro chi difendiamo e contro chi esplicitamente non difendiamo |
| 5 min | [Data protection](data-protection.md) | Cosa può uscire dal dispositivo (molto poco) e sotto il controllo di chi |
| 5 min | [Assurance](assurance.md) e [open questions](open-questions.md) | Cosa è verificato, cosa è solo progettato, cosa non è dimostrato |

Poi usate la [enterprise FAQ](enterprise-faq.md) per mappare quanto sopra su un questionario
di procurement, e [SECURITY.md](SECURITY.md) se segnalate una vulnerabilità.

---

## Cos’è il prodotto

- **Local-first.** Il vault, la sua chiave e i suoi dati restano sui vostri dispositivi. Non c’è un server
  che conservi il vault o la sua chiave, nessun sistema di account e nessuna sincronizzazione cloud.
  La sincronizzazione sulla rete locale e la condivisione unidirezionale spostano dati solo tra i
  vostri dispositivi; un backup sigillato può essere esportato e importato dall’utente.
- **Quattro piattaforme** da un’interfaccia condivisa: Windows, macOS, iOS/iPadOS e Android. Linux è
  planned; non esiste un vault web e nessuno è previsto nel breve periodo.
- **Gratuito con limiti, sbloccato una volta.** Il piano gratuito include ogni funzionalità con limiti
  su voci e trasferimenti; un acquisto una tantum tramite gli store di piattaforma — oppure
  direttamente per la build single-machine — rimuove i limiti. Nessun abbonamento.
- **Shipped** fino alla 2.4.1: chiave del vault avvolta in hardware rilasciata solo dopo presenza
  utente, store relazionale cifrato con migrazione verificata, contenitore di backup sigillato,
  sincronizzazione locale e condivisione unidirezionale post-quantum autenticate, authenticator
  integrato, tipi di voce del vault (login, chiavi SSH, chiavi API e coppie di chiavi
  pubblico/private), SSH agent su macOS e Windows, Password Autofill su Apple (Safari e app di
  sistema) e Android (Chrome testato), e passkey come platform authenticator. Windows usa oggi
  l’auto-type integrato nell’app; il riempimento automatico nei form web attende un’estensione per
  browser non ancora distribuita.
- **Planned**: una sezione Wallet per carte bancarie e record di backup di criptovalute (2.5.0). Il
  materiale Planned è design, non comportamento Shipped, ed è etichettato come tale ovunque compaia.

---

## Mappa dei documenti

| Documento | Risponde a | Leggetelo se siete |
|----------|---------|--------------------|
| [cryptography.md](cryptography.md) | Primitive, parametri, gerarchia delle chiavi, livelli di custodia, identificatori di claim | Un crittografo o un architetto della sicurezza |
| [threat-model.md](threat-model.md) | Asset, avversari, confini di fiducia, rischio residuo | Una valutazione del rischio o una revisione del design |
| [data-protection.md](data-protection.md) | Inventario dati, percorsi di egress, terze parti, conservazione | Un responsabile privacy, DPO o revisore legale |
| [data-monitor.md](data-monitor.md) | Ricetta pratica di cattura di rete per confrontare il traffico osservato con l'affermazione | Chi vuole verificare da sé il traffico in uscita |
| [assurance.md](assurance.md) | Cosa è verificato, come e cosa non è certificato | Chi controlla le nostre affermazioni anziché leggerle |
| [enterprise-faq.md](enterprise-faq.md) | Risposte in forma di procurement, elenco N/A, limite NDA | Compilare un questionario fornitore |
| [glossary.md](glossary.md) | Ogni termine usato in questi documenti | Nuovi al prodotto o al dominio |
| [milestones/00-overview.md](milestones/00-overview.md) | Architettura, dipendenze, invarianti trasversali | Voler vedere l’intero sistema in una pagina |
| [milestones/](milestones/) m0–m7 | Un documento per milestone: obiettivo, problema, design, alternative scartate, proprietà, rischi | Esaminare una garanzia specifica |
| [open-questions.md](open-questions.md) | Decisioni di ambito aperte, limitazioni note, come leggere un claim | Decidere fin dove arriva ogni affermazione |
| [SECURITY.md](SECURITY.md) | Come segnalare una vulnerabilità | Un ricercatore, o triage di un finding |
| [documentation-set.md](documentation-set.md) | Il modello di disclosure: cosa pubblichiamo, cosa tratteniamo e perché | Verificare che siamo coerenti |

---

## Cosa pubblichiamo e cosa tratteniamo

Questi documenti sono scritti al livello che i prodotti di sicurezza commerciali pubblicano
normalmente: abbastanza perché un lettore giudichi il design e decida se fidarsi, e non abbastanza
per reimplementare il prodotto o mirare un attacco a una build specifica.

**Pubblicato**: obiettivi di prodotto, la security property che ogni milestone stabilisce, threat model,
scelte di design e alternative rifiutate, primitive crittografiche e classi di parametri che
influenzano le garanzie rivolte all’utente, il livello di capability su cui si appoggia una piattaforma,
garanzie verificabili dall’esterno dell’implementazione, limitazioni note e timeline di release.

**Trattenuto**: dettagli di implementazione per piattaforma, layout del repository, nomi di funzioni e moduli,
schema e formati in transito, identificatori di pacchetti e store, soglie di tuning e parametri di costo esatti,
e qualsiasi credenziale o valore per dispositivo.

Il modello completo, incluso ciò che è disponibile sotto accordo scritto, è in
[documentation-set.md](documentation-set.md). I valori di tuning di prodotto sono pubblicati come intervalli o come
affermazioni qualitative. Le costanti fissate da uno standard pubblicato — un periodo predefinito per codici monouso,
una dimensione di chiave del cifrario — sono pubblicate esattamente, perché nasconderle oscurerebbe solo
uno standard già nel dominio pubblico.

---

## Cosa non dichiariamo

I revisori dovrebbero scontare qualsiasi lettura più forte di questo elenco:

- **Nessun audit di sicurezza di terze parti né certificazione per ora.** Nessuna validazione SOC 2, ISO/IEC 27001, FIPS 140-3
  o Common Criteria posseduta o implicita. [Assurance](assurance.md) indica cosa
  è e non è verificato.
- **Nessuna protezione contro un sistema operativo compromesso**, né contro codice iniettato nel
  processo in esecuzione durante un’operazione crittografica. Il wrapping hardware indurisce le copie offline
  e la memoria a riposo; non è una sandbox di runtime.
- **Nessun vault cloud, nessuna sincronizzazione cloud, nessun recupero.** Non c’è vault lato server,
  escrow di chiavi, recupero da parte del vendor né modo di recuperare una passphrase di backup
  dimenticata. La sincronizzazione e la condivisione sulla rete locale sono dispositivo-to-dispositivo
  e richiedono un’azione dell’utente. È una proprietà di design, non una funzione mancante.
- **Nessun vault su server, nessuna licenza imposta dal server.** Nessun server detiene dati del
  vault, una chiave in escrow o una copia del vostro vault. Lo store di piattaforma — o, per la
  build single-machine, l’endpoint di entitlement del vendor — viene consultato per confermare un
  acquisto; nessuno dei due riceve dati del vault.
- **Le milestone Planned sono design.** M5–M6 descrivono l’ambito previsto; non sono comportamento
  Shipped e non portano garanzia fino al rilascio.

---

## Layout del repository

```
README.md                 switchboard del repository (tutte le lingue)
SECURITY.md               switchboard di sicurezza del repository (tutte le lingue)
LICENSE                   CC BY-ND 4.0
Makefile                  unico punto di ingresso per il controllo della documentazione
docs/en/                  insieme di documenti in inglese
docs/en/README.md         questa pagina (in inglese)
docs/en/SECURITY.md       policy di divulgazione delle vulnerabilità in inglese
docs/en/documentation-set.md  modello di disclosure e indice delle milestone
docs/en/milestones/       un documento per milestone, da m0 a m7
docs/{locale}/            specchi tradotti di questo albero
tools/docs_check.py       gate di disclosure e coerenza
tools/hooks/              hook commit-msg che rifiuta un trailer co-author automatizzato
.github/workflows/        esegue il gate a ogni push e pull request
```

Il gate gira in CI su ogni push e pull request: un documento che esce dal modello di disclosure
— o due documenti che dissentono — fa fallire la build anziché essere colti in review. Esamina
anche la cronologia dei commit e rifiuta un trailer co-author dallo strumento che scrive i
commit, così un agente non viene mai accreditato come collaboratore di questo repository. In locale, `make check`
esegue la stessa cosa. `make self-test` dimostra che le regole scattano ancora.

Lo stesso trailer è rifiutato prima che esista un commit dall’hook `commit-msg`. Abilitatelo una volta per
clone:

```bash
git config core.hooksPath tools/hooks
```

Un messaggio che porta il trailer è rifiutato, così non può entrare nella cronologia e non va
riscritto dopo.

## Segnalare una vulnerabilità

Non aprite un issue pubblico. Vedete [SECURITY.md](SECURITY.md) per il canale privato, l’ambito e
cosa includere. Non inviate mai contenuti reali del vault, password, seed o chiavi private.

## Licenza

Questi documenti sono concessi in licenza [CC BY-ND 4.0](../../LICENSE): potete ridistribuirli
invariati, con attribuzione. Il prodotto stesso è proprietario.