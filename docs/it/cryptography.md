# Crittografia

Il design crittografico di Zafonyx Local: quali primitive proteggono cosa, dove riposano le chiavi,
cosa serve per rilasciarle e quali parti del design non sono dimostrate.

| | |
|---|---|
| **Document status** | Public |
| **Si applica a** | 2.0–2.4.1 (Shipped); i record wallet riusano le stesse primitive |
| **Claim identifiers** | `CRY-nn`, citati da [enterprise FAQ](enterprise-faq.md) e [assurance](assurance.md) |
| **Verificato contro** | FIPS 197, FIPS 203, FIPS 180-4, RFC 9106, RFC 6238, RFC 8446, WebAuthn Level 2 |

Le affermazioni qui riguardano **dati a riposo e dati in transito tra dispositivi**. Non sono
affermazioni di sandboxing runtime. Dove un’affermazione ha un limite, il limite è nella stessa sezione.

---

## 1. Gerarchia delle chiavi

Una chiave vault da 32 byte protegge il vault. Tutto il resto è un wrapper attorno a essa o una chiave
derivata per uno scopo specifico.

```
presenza utente (biometrica / gesto dispositivo)   o   PIN applicazione
        │
        ▼
chiave di wrapping dentro il confine di sicurezza della piattaforma (non esportabile)
        │
        ▼
vault key avvolta  ──►  vault key (32 byte, solo in memoria, solo dopo presenza)
                              ├── cifratura autenticata per segreto
                              │     password · segreti authenticator
                              │     chiavi private passkey · chiavi private SSH
                              │     segreti chiave API · chiavi private coppie di chiavi
                              │     segreti carte · materiale di recupero crypto
                              └── chiavi derivate per scopo
                                      ├── chiave database
                                      └── chiave copia locale Autofill (Apple)
```

| Chiave | Dimensione | Dove riposa | Durata | Protegge |
|-----|------|----------------|----------|----------|
| Vault key | 32 byte | Mai a riposo non avvolta | Per la vita del processo, dopo la presenza | Ogni record segreto |
| Wrapping key | Definito dalla piattaforma | Dentro il security chip o il keystore del SO, non esportabile | Per la vita del dispositivo | La vault key |
| Wrap record | Contiene la vault key avvolta | Su disco | Per la vita del dispositivo | Nulla da solo; inutile senza la wrapping key |
| Database key | Derivata dalla vault key | Mai a riposo | Per ogni apertura dello store | Lo store relazionale |
| Content key del backup | Random per backup | Mai a riposo | Un contenitore, poi azzerata | Il documento di backup |
| Chiave di wrapping della passphrase | Derivata da KDF | Mai scritta | Per l’apertura di un contenitore | La content key del backup |
| Chiavi di direzione della sessione | Derivate per trasferimento | Mai a riposo | Una sessione di trasferimento | Una direzione di un trasferimento |
| Nonce per segreto | Random per cifratura | Memorizzato accanto al ciphertext | Per ciphertext | Solo unicità del nonce |

**`CRY-01`** La chiave vault non lascia il dispositivo e non è mai memorizzata unwrapped. Solo un wrap
record riposa su disco.

**`CRY-02`** Il formato ciphertext del vault è stabile tra le release. Un cambio di custodia riscrive il
wrap record, non i contenuti del vault, quindi cambiare PIN o tier di custodia non ricifra le voci.

**`CRY-03`** La database key non è la vault key. È derivata dalla vault key solo per quello scopo, così
l’esposizione di una chiave derivata non espone la vault key. Vedere
[M3 §3.1](milestones/m3-encrypted-data-store.md#31-database-e-chiavi).

---

## 2. Primitive

| Scopo | Primitiva | Classe di parametro | Standard | Claim |
|---------|-----------|-----------------|----------|-------|
| Cifratura dei segreti a riposo | AES-256-GCM | Chiave a 256 bit, nonce a 96 bit, tag a 128 bit | FIPS 197, SP 800-38D | `CRY-04` |
| Allungamento della passphrase di backup | Argon2id | Memory-hard; i parametri viaggiano col contenitore e sono verificati nei limiti prima dell’uso | RFC 9106 | `CRY-05` |
| Accordo chiave di trasferimento | ML-KEM-768 | KEM post-quantum, effimero per sessione | FIPS 203 | `CRY-06` |
| Sigillatura del trasporto di sessione | Cifratura autenticata con chiavi per direzione | Una chiave per direzione per sessione | — | `CRY-07` |
| Codici monouso | TOTP | SHA-1, SHA-256, SHA-512; conteggi cifre e periodi standard | RFC 6238 | `CRY-08` |
| Hashing di integrità | Famiglia SHA-2 | 256 bit e oltre | FIPS 180-4 | `CRY-09` |
| Firme passkey | ES256 su chiavi COSE P-256 | Chiavi credenziali WebAuthn | WebAuthn L2, RFC 9052 | `CRY-10` |
| Store relazionale cifrato | SQLCipher su SQLite, con chiave database | La build rifiuta di aprire uno store non cifrato | — | `CRY-11` |
| Casualità | CSPRNG del SO | Ogni chiave, nonce, token e PIN di sessione | — | `CRY-12` |

**`CRY-04`** Ogni record segreto — incluse le password di login, i segreti dell’authenticator, le
chiavi private passkey, le chiavi private SSH, i segreti delle chiavi API e le chiavi private delle
coppie di chiavi — è cifrato autenticato singolarmente sotto la vault key con nonce random fresco. Un
nonce non è mai riusato sotto la stessa chiave.

**`CRY-05`** Una passphrase di backup è allungata con un KDF memory-hard i cui parametri dichiarati sono
letti dal contenitore e verificati nei limiti *prima* che il KDF giri, così un file craftato non può
esaurire la memoria del dispositivo.

**`CRY-06`** Le sessioni di trasferimento usano un KEM post-quantum effimero, così una sessione registrata
non può essere aperta dopo da un avversario quantistico, e nessuna chiave a lungo termine è esposta da
una singola sessione.

**`CRY-07`** Ogni direzione di una sessione di trasferimento ha la propria chiave. Entrambi i lati
rifiutano un messaggio ripetuto o fuori sessione.

**`CRY-08`** I codici monouso seguono RFC 6238. I parametri per record sono preservati all’import, così un
codice generato corrisponde all’app di origine.

**`CRY-09`** L’hashing di integrità usa SHA-2 a 256 bit e oltre. Né MD5 né SHA-1 sono usati per una
decisione di integrità.

**`CRY-10`** Le firme passkey usano ES256 su chiavi COSE P-256 con librerie mantenute, non primitive
scritte a mano. La registrazione usa attestation `none`. Una relying party che richiede attestation
non è supportata. Shipped nella 2.4.0.

**`CRY-11`** Lo store relazionale è cifrato sotto la database key derivata per scopo. Una build che non
può confermare il layer di cifratura attivo rifiuta di aprire lo store anziché scrivere un vault non cifrato.

**`CRY-12`** Tutto il materiale chiave, nonce, pairing token e PIN di sessione provengono dal CSPRNG del
sistema operativo. Nessun PRNG a livello applicazione per nulla di security-relevant.

I parametri fissati da uno standard pubblicato sono citati esattamente sopra, perché trattenerli
oscurerebbe solo uno standard già nel dominio pubblico. Valori di tuning prodotto — conteggi retry,
cooldown, costo KDF, timeout — sono pubblicati come intervalli o affermazioni qualitative; policy e
rationale sono in [documentation-set.md](documentation-set.md#modello-di-disclosure).

---

## 3. Tier di custodia delle chiavi

Il prodotto punta a un **tier di capacità** e usa il più alto che il dispositivo soddisfa. Il rilevamento
è in fase di esecuzione e non deriva da un flag utente. Un dispositivo che riporta un chip di sicurezza ma non
completa l’operazione è trattato come senza chip.

| Tier | Custodia | Cosa rilascia la chiave | Cartella app-data copiata |
|------|---------|-----------------------|------------------------|
| A | Chip di sicurezza dispositivo | Biometrica SO o credenziale dispositivo | Non può fare unwrap |
| B | Chip di sicurezza dispositivo | Prompt credenziale dispositivo | Non può fare unwrap |
| C | Chip di sicurezza dispositivo | PIN applicazione, verificato nel chip | Non può fare unwrap; limite retry imposto dal chip |
| D | Keystore SO, senza chip | Gesto SO | Non può fare unwrap in silenzio; più debole se l’intero profilo utente è copiato |
| E | Wrap memory-hard dal PIN applicazione | PIN applicazione | Attaccabile offline; usato solo quando nulla sopra è disponibile |

**Copertura piattaforma**

| Piattaforma | Miglior tier disponibile |
|----------|---------------------|
| Windows | TPM 2.0 con Windows Hello dove presente (A/B/C), altrimenti keystore SO (D), wrap PIN applicazione come livello minimo (E) |
| macOS, iOS | Secure Enclave, rilasciato dopo prompt credenziale dispositivo (A/B) |
| Android | Android Keystore / StrongBox dove presente (A/B/C), wrap PIN applicazione su emulatori e dispositivi senza (E) |
| Linux (planned) | Keystore SO (D) con wrap PIN applicazione come livello minimo (E); un tier con chip è Planned |

**`CRY-13`** Su ogni piattaforma dove è in uso il tier A, B o C, un processo che gira come utente loggato
non può ottenere la vault key da disco senza che l’utente approvi un rilascio.

**`CRY-14`** L’affermazione «hardware-sealed» vale solo per Windows, macOS, iOS e Android. Su Linux, una
volta rilasciato, la vault key è protetta da secure storage OS, e una cartella app-data copiata non è
inutile allo stesso utente. Questo limite è ripetuto ovunque compaia l’affermazione.

Comportamento completo dei tier, durata sessione e gestione PIN: [M2](milestones/m2-hardware-root-of-trust.md).

---

## 4. Gestione dei segreti in memoria

**`CRY-15`** Un segreto decifrato è tenuto in un buffer byte cancellabile con un solo proprietario e viene
azzerato quando non è più mostrato. Un segreto non è mai convertito in stringa immutabile nel flusso
vault, così non sopravvive al garbage collection né in un crash dump.

**`CRY-16`** Il materiale segreto decifrato non è mai scritto in log, crash report, file diagnostico o
corpo di rete. Solo metadata di ciclo di vita ed errore sono loggati.

**`CRY-18`** La firma tramite SSH agent rilascia una chiave privata SSH solo per l’operazione di firma,
dopo approvazione per richiesta. La chiave è usata solo per firmare e viene cancellata dalla memoria di
lavoro immediatamente dopo; non lascia mai il vault in plaintext. Target di host facoltativi sulla voce
SSH limitano quali host possono ricevere quella chiave.

**`CRY-19`** Dove l’estensione Autofill di Apple conserva una copia locale dei record di login, quella
copia è sigillata sotto una chiave derivata per scopo, contiene solo i campi necessari per offrire e
compilare un login, e viene cancellata quando il vault si blocca o Autofill viene disattivato.

Le lacune residue — testo input method, percorsi incolla, clipboard manager, assenza di isolamento
off-heap — sono elencate in [open questions](open-questions.md#2-limitazioni-note) anziché in nota a
piè di pagina.

---

## 5. Cifratura a busta per backup e trasferimento

Un backup è un header versionato più un ciphertext autenticato sull’intero documento.

```
passphrase ──KDF memory-hard──► chiave di wrapping ──► unwrap della content key ──► decifra documento
```

- La content key è random, usata una volta e azzerata dopo l’uso.
- Ogni segreto nel documento mantiene il proprio ciphertext, ri-sigillato sotto la content key, così
  nessun segreto appare in plaintext in un documento che esce dal dispositivo.
- L’header porta solo ciò che serve per aprire il corpo: versione formato, parametri KDF e content key
  wrappata. I campi header sono autenticati; modificarne uno invalida il corpo.
- Per il trasferimento LAN il materiale passphrase è pairing token più PIN di sessione. Il token è ad alta
  entropia e non è trasmesso; il PIN è a bassa entropia e non contribuisce alle chiavi di sessione, quindi
  non c’è nulla da testare offline per un attaccante.

**`CRY-17`** Un file di backup rubato non restituisce password, nomi categoria, titoli voci né vault key.

Design completo e alternative scartate: [M4](milestones/m4-zero-trust-transfer.md).

---

## 6. Mappatura standard

Fornita così un revisore può confrontare il nostro vocabolario con fonti riconosciute.

| Area | Standard | Come si collega questo design |
|------|----------|-------------------------|
| Cifratura simmetrica | FIPS 197, NIST SP 800-38D | AES-256-GCM nella costruzione standard |
| Vocabolario di gestione delle chiavi | NIST SP 800-57 Part 1 | «Wrap», «derived key» e «key lifetime» nel senso standard |
| KEM post-quantum | FIPS 203 (ML-KEM) | ML-KEM-768 |
| Hashing password / KDF | RFC 9106 (Argon2) | Argon2id, memory-hard |
| Password monouso | RFC 6238 (TOTP) | Parametri per record preservati all’import |
| Autenticazione del trasporto | Vocabolario RFC 8446 | Non TLS; il pattern di sealing segue lo stesso modello a record autenticati |
| Credenziali WebAuthn | WebAuthn Level 2, RFC 9052 (COSE), RFC 8949 (CBOR) | Shipped, M7 |
| Gestione delle vulnerabilità | ISO/IEC 29147, ISO/IEC 30111 | Riferito in [SECURITY.md](SECURITY.md) |

Citare uno standard descrive la costruzione che implementiamo. **Non** significa che il prodotto sia
validato, certificato o approvato sotto quello standard. Vedere [assurance](assurance.md).

---

## 7. Cosa non è affermato

- **Nessuna validazione FIPS 140-3.** Moduli validati non sono usati né affermati. AES-256-GCM e il KEM
  post-quantum seguono gli standard nominati; non è una certificazione.
- **Nessuna verifica formale.** Il design è stato revisionato, non verificato da macchina né dimostrato.
- **Nessun audit crittografico di terze parti ancora.** Vedere [assurance](assurance.md).
- **Nessuna protezione contro un OS compromesso**, né contro codice iniettato nel processo durante
  un’operazione crittografica. Sul tier E, nessuna protezione contro attacco offline sul PIN.
- **Nessuna forward secrecy per i contenuti del vault.** La vault key è long-lived per design;
  l’effimero per sessione vale solo alle sessioni di trasferimento.
- **Nessuna cifratura negabile né volume nascosto.** C’è un vault e è ciò che dice di essere.
- **Nessun Autofill di codici di verifica.** Password Autofill compila solo username e password di login;
  i codici monouso restano nell’authenticator integrato.
- **Nessun SSH agent su iOS o Android.** Quelle piattaforme archiviano voci di chiavi SSH ma non
  eseguono l’agent; l’SSH agent è distribuito solo su macOS e Windows.

---

## 8. Provenance

Derivato dal comportamento crittografico Shipped da 2.0 alla 2.4.1 come descritto in
[M0](milestones/m0-foundation.md#33-crittografia-e-custodia-delle-chiavi),
[M1](milestones/m1-secret-safe-vault.md#32-gestione-dei-segreti-solo-a-byte),
[M2](milestones/m2-hardware-root-of-trust.md),
[M3](milestones/m3-encrypted-data-store.md), e
[M4](milestones/m4-zero-trust-transfer.md), con
[M7](milestones/m7-passkeys.md) per la suite di firma passkey, e le funzionalità Shipped 2.3.4 e 2.3.8
(Password Autofill, tipi di voce del vault e firma con SSH agent). Scelte API per
piattaforma, nomi keystore, layout wire e parametri di costo esatti sono trattenuti sotto il
[disclosure model](documentation-set.md#modello-di-disclosure).