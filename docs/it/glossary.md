# Glossario

Ogni termine usato in questi documenti, definito una volta, con il punto in cui è spiegato per intero.

| | |
|---|---|
| **Document status** | Public |
| **Si applica a** | Tutti i documenti in questo repository |

---

## Chiavi e crittografia

**Vault key** — L’unica chiave simmetrica da 32 byte che protegge i contenuti del vault. Non lascia mai il
dispositivo e non è mai memorizzata non avvolta. [Cryptography §1](cryptography.md#1-gerarchia-delle-chiavi)

**Wrapping key** — Chiave nel security chip del dispositivo o nel keystore del SO che non può essere
esportata. Cifra (avvolge) la vault key così che questa non riposi in forma leggibile.
[M2](milestones/m2-hardware-root-of-trust.md)

**Wrap record** — L’unica copia durevole della vault key: la chiave avvolta, più il livello di custodia
che l’ha prodotta. Inutile senza la wrapping key.

**Hardware-sealed** — Avvolta da una chiave che non può uscire da un security chip, rilasciata solo dopo
presenza utente. Vale per Windows, macOS, iOS, visionOS e Android. Linux è planned; il web non è supportato.
[Cryptography §3](cryptography.md#3-tier-di-custodia-delle-chiavi)

**Sealed** — Cifrato con authenticated encryption sotto una chiave che solo la parte prevista può derivare. Usato per
segreti e contenitori, non per descrivere un dispositivo.

**Content key** — Chiave casuale, una per contenitore di backup, che avvolge il ciphertext di ogni record
nel documento. Cancellata dopo l’uso.

**Database key** — Chiave derivata dalla vault key solo per aprire lo store relazionale cifrato.
Non è la vault key. [M3 §3.1](milestones/m3-encrypted-data-store.md#31-database-e-chiavi)

**Purpose-derived key** — Qualsiasi chiave derivata dalla vault key per un solo uso, così che la sua
esposizione non esponga la vault key.

**Protected session** — Sessione nativa, sulle piattaforme con chip, che conserva la vault key rilasciata ed esegue operazioni, senza chiave plaintext di lunga vita nell’app.

**KDF (funzione di derivazione delle chiavi)** — Funzione deliberatamente lenta che trasforma una passphrase in chiave.
Questo prodotto usa una KDF memory-hard per i backup. [Cryptography §2](cryptography.md#2-primitive)

**Nonce** — Valore casuale usato una volta per cifratura. Il riuso sotto la stessa chiave è catastrofico per
l’authenticated encryption; ogni cifratura ha un nonce nuovo.

**Cifratura autenticata** — Cifratura che rileva anche manomissioni: un ciphertext modificato è
rifiutato invece di essere decifrato in dati inconsistenti.

**CSPRNG** — Generatore casuale crittograficamente sicuro del sistema operativo; unica fonte qui di
materiale di chiave, nonce, token e session PIN.

---

## Custodia e accesso

**Custody tier** — Livello di capability che un dispositivo raggiunge per conservare la vault key, da un
gate di presenza su chip fino a un wrap con application PIN. Il dispositivo usa il livello più alto che può
soddisfare. [Cryptography §3](cryptography.md#3-tier-di-custodia-delle-chiavi)

**User presence** — Prova che un umano è al dispositivo: biometrica, device credential o
PIN verificato dentro un chip. Richiesta per rilasciare la vault key; un processo in background non può fornirla.
[Cryptography §1](cryptography.md#1-gerarchia-delle-chiavi)

**Application PIN** — Credenziale dispositivo per sbloccare l’app. Mai trasmessa, mai usata come
credenziale di trasferimento, mai memorizzata in forma leggibile.

**Device credential** — Biometrica o credenziale di blocco del sistema operativo, distinta
dall’application PIN.

---

## Record e archiviazione

**Record type** — Classe di elemento memorizzato con proprio store e propria chiave di backup: account,
voci authenticator, passkey, carte bancarie (Planned), record crypto (Planned). I tipi non
condividono un elenco.
[M5 §3.1](milestones/m5-wallet-bank-cards.md#31-navigazione-e-architettura-dellinformazione)

**Passkey** — Una credenziale WebAuthn memorizzata in un proprio insieme di record dentro il vault
cifrato. La chiave privata è ciphertext, rilasciata per la firma solo dopo un gesto di presenza
utente; un link opzionale non segreto la collega a una voce account.
[M7](milestones/m7-passkeys.md)

**Account store** — Il modello originale categoria → voci con i login. Non contiene altro.

**Encrypted relational store** — L’unico database cifrato che ha sostituito l’archiviazione a documento intero,
abilitando scritture per record e vincoli imposti dallo store.
[M3](milestones/m3-encrypted-data-store.md)

**Metadata** — Nomi categoria, titoli, note, conteggi. Riservati; sigillati in un backup o in un
payload di trasferimento come se fossero un segreto. [Threat model §1](threat-model.md#1-asset)

**Wipeable buffer** — Buffer di byte azzerabile, usato per ogni segreto decifrato al posto di
una stringa immutabile, così il segreto non sopravvive a garbage collection o crash dump.
[M1 §3.2](milestones/m1-secret-safe-vault.md#32-gestione-dei-segreti-solo-a-byte)

---

## Backup e trasferimento

**Container** — L’unico formato di backup: intestazione versionata più un ciphertext autenticato
sull’intero documento. Usato per backup su file e trasferimento LAN.
[M4 §3.1](milestones/m4-zero-trust-transfer.md#31-contenitore-di-backup-sigillato)

**Pairing token** — Dati ad alta entropia scambiati out of band per autorizzare un trasferimento. Mai
trasmessi in rete, quindi non intercettabili in volo.

**Session PIN** — PIN a bassa entropia generato per ogni share e mostrato sul dispositivo mittente.
Dimostra che il ricevente vede lo schermo mittente; non contribuisce alle chiavi di sessione.

**One-way sharing** — Condivisione in cui il ricevente può solo scaricare. Imposta il mittente rifiutando
la via di scrittura per l’intera sessione, non il comportamento del ricevente.

**No silent downgrade** — Rifiuto di un peer vecchio invece di servirgli un protocollo più debole. Non esiste
percorso di fallback.

**One-shot delivery** — Il payload di trasferimento viene servito una volta e poi non è più annunciato.

**Merge** — Unione di record ricevuti nel vault locale: stesso identificatore mantiene l’aggiornamento più recente,
identificatore sconosciuto viene aggiunto, tipo di record sconosciuto resta intatto.

---

## Assurance

**Claim identifier** — Etichetta stabile come `CRY-04` o `THR-09`, definita una volta e citabile da
un questionario o una nota di revisione. [Assurance §7](assurance.md#7-tracciabilità)

**Security property** — Affermazione sul comportamento verificabile dall’esterno
dell’implementazione, inclusi i casi negativi.

**Residual risk** — Esposizione che resta dopo il design, accettata formalmente anziché
lasciata implicita. [Threat model §5](threat-model.md#5-rischio-residuo)

**Disclosure model** — Insieme di regole su cosa questi documenti pubblicano e cosa trattenono, e
perché. [documentation-set.md](documentation-set.md#modello-di-disclosure)