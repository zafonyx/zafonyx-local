# Crittografia

Il design crittografico di Zafonyx Local: quali primitive proteggono cosa, dove riposano le chiavi,
cosa serve per rilasciarle e quali parti del design non sono dimostrate.

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 2.0–2.3.0 (Shipped); primitive passkey Planned per 2.6.0 |
| **Claim identifiers** | `CRY-nn`, citati da [enterprise FAQ](enterprise-faq.md) e [assurance](assurance.md) |
| **Reviewed against** | FIPS 197, FIPS 203, FIPS 180-4, RFC 9106, RFC 6238, RFC 8446, WebAuthn Level 2 |

Le affermazioni qui riguardano **dati a riposo e dati in transito tra dispositivi**. Non sono
affermazioni di sandboxing runtime. Dove un’affermazione ha un limite, il limite è nella stessa sezione.

---

## 1. Gerarchia delle chiavi

Una chiave vault da 32 byte protegge il vault. Tutto il resto è un wrapper attorno a essa o una chiave
derivata per uno scopo specifico.

```
user presence (biometric / device gesture)   or   application PIN
        │
        ▼
wrapping key inside the platform security boundary (non-exportable)
        │
        ▼
wrapped vault key  ──►  vault key (32 bytes, only in memory, only after presence)
                              ├── per-secret authenticated encryption
                              │     passwords · authenticator secrets · card secrets
                              │     crypto recovery material · passkey private keys
                              └── purpose-derived keys ──► database key
```

| Key | Size | Where it rests | Lifetime | Protects |
|-----|------|----------------|----------|----------|
| Vault key | 32 bytes | Never at rest unwrapped | Process lifetime after presence | Every secret record |
| Wrapping key | Platform-defined | Inside the security chip or OS keystore, non-exportable | Device lifetime | The vault key |
| Wrap record | Contains the wrapped vault key | On disk | Device lifetime | Nothing by itself; useless without the wrapping key |
| Database key | Derived from the vault key | Never at rest | Per store open | The relational store |
| Backup content key | Random per backup | Never at rest | One container, then wiped | The backup document |
| Passphrase wrapping key | Derived by KDF | Never written | One container open | The backup content key |
| Session direction keys | Derived per transfer | Never at rest | One transfer session | One direction of a transfer |
| Per-secret nonce | Random per encryption | Stored beside the ciphertext | Per ciphertext | Nonce uniqueness only |

**`CRY-01`** La chiave vault non lascia il dispositivo e non è mai memorizzata unwrapped. Solo un wrap
record riposa su disco.

**`CRY-02`** Il formato ciphertext del vault è stabile tra le release. Un cambio di custodia riscrive il
wrap record, non i contenuti del vault, quindi cambiare PIN o tier di custodia non ricifra le voci.

**`CRY-03`** La database key non è la vault key. È derivata dalla vault key solo per quello scopo, così
l’esposizione di una chiave derivata non espone la vault key. Vedere
[M3 §3.1](milestones/m3-encrypted-data-store.md#31-database-and-keys).

---

## 2. Primitive

| Purpose | Primitive | Parameter class | Standard | Claim |
|---------|-----------|-----------------|----------|-------|
| Secret encryption at rest | AES-256-GCM | 256-bit key, 96-bit nonce, 128-bit tag | FIPS 197, SP 800-38D | `CRY-04` |
| Backup passphrase stretching | Argon2id | Memory-hard; parameters travel with the container and are bounded-checked before use | RFC 9106 | `CRY-05` |
| Transfer key agreement | ML-KEM-768 | Post-quantum KEM, ephemeral per session | FIPS 203 | `CRY-06` |
| Session transport sealing | Authenticated encryption with per-direction keys | One key per direction per session | — | `CRY-07` |
| One-time codes | TOTP | SHA-1, SHA-256, SHA-512; standard digit counts and periods | RFC 6238 | `CRY-08` |
| Integrity hashing | SHA-2 family | 256-bit and above | FIPS 180-4 | `CRY-09` |
| Elliptic-curve signatures (planned) | ES256 and EdDSA over COSE keys | WebAuthn credential keys | WebAuthn L2, RFC 9052 | `CRY-10` |
| Encrypted relational store | SQLCipher over SQLite, keyed by the database key | Build refuses to open an unencrypted store | — | `CRY-11` |
| Randomness | OS CSPRNG | Every key, nonce, token, and session PIN | — | `CRY-12` |

**`CRY-04`** Ogni record segreto è cifrato autenticato singolarmente sotto la vault key con nonce
random fresco. Un nonce non è mai riusato sotto la stessa chiave.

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

**`CRY-10`** Le firme passkey useranno ES256 e EdDSA su chiavi COSE con librerie mantenute, non primitive
scritte a mano. Planned per M7; nessuna parte è Shipped.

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
è a runtime e non deriva da un flag utente. Un dispositivo che riporta un chip di sicurezza ma non
completa l’operazione è trattato come senza chip.

| Tier | Custody | What releases the key | Copied app-data folder |
|------|---------|-----------------------|------------------------|
| A | Device security chip | OS biometric or device credential | Cannot unwrap |
| B | Device security chip | Device credential prompt | Cannot unwrap |
| C | Device security chip | Application PIN, verified inside the chip | Cannot unwrap; chip-enforced retry limit |
| D | OS keystore, no chip | OS gesture | Cannot unwrap silently; weaker if the whole user profile is copied |
| E | Memory-hard wrap from the application PIN | Application PIN | Can be attacked offline; used only when nothing above is available |

**Platform coverage**

| Platform | Best available tier |
|----------|---------------------|
| Windows | Chip-backed where present (A/B/C), OS keystore otherwise (D), PIN wrap as the floor (E) |
| macOS, iOS | Chip-backed, released after a device-credential prompt (A/B) |
| Android | Hardware-backed storage where present (A/B/C), PIN wrap on emulators and devices without it (E) |
| Linux (planned) | OS keystore (D) with PIN wrap as the floor (E); a chip-backed tier is planned |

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

Le lacune residue — testo input method, percorsi incolla, clipboard manager, assenza di isolamento
off-heap — sono elencate in [open questions](open-questions.md#2-limitazioni-note) anziché in nota a
piè di pagina.

---

## 5. Cifratura a busta per backup e trasferimento

Un backup è un header versionato più un ciphertext autenticato sull’intero documento.

```
passphrase ──memory-hard KDF──► wrapping key ──► unwrap content key ──► decrypt document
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

| Area | Standard | How this design relates |
|------|----------|-------------------------|
| Symmetric encryption | FIPS 197, NIST SP 800-38D | AES-256-GCM nella costruzione standard |
| Key management vocabulary | NIST SP 800-57 Part 1 | «Wrap», «derived key» e «key lifetime» nel senso standard |
| Post-quantum KEM | FIPS 203 (ML-KEM) | ML-KEM-768 |
| Password hashing / KDF | RFC 9106 (Argon2) | Argon2id, memory-hard |
| One-time passwords | RFC 6238 (TOTP) | Per-record parameters preserved on import |
| Transport authentication | RFC 8446 vocabulary | Non TLS; il pattern di sealing segue lo stesso modello a record autenticati |
| WebAuthn credentials | WebAuthn Level 2, RFC 9052 (COSE), RFC 8949 (CBOR) | Planned, M7 |
| Vulnerability handling | ISO/IEC 29147, ISO/IEC 30111 | Riferito in [SECURITY.md](SECURITY.md) |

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

---

## 8. Provenance

Derivato dal comportamento crittografico Shipped da 2.0 a 2.3.0 come descritto in
[M0](milestones/m0-foundation.md#33-cryptography-and-key-storage),
[M1](milestones/m1-secret-safe-vault.md#32-byte-only-secret-handling),
[M2](milestones/m2-hardware-root-of-trust.md),
[M3](milestones/m3-encrypted-data-store.md), e
[M4](milestones/m4-zero-trust-transfer.md), con M7 per le suite di firma Planned. Scelte API per
piattaforma, nomi keystore, layout wire e parametri di costo esatti sono trattenuti sotto il
[disclosure model](documentation-set.md#modello-di-disclosure).