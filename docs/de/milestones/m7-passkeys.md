# M7 — Passkeys

| | |
|---|---|
| **Release** | 2.6.0 |
| **Status** | Planned — nur Roadmap |
| **Depends on** | M2 (hardware presence), M4 (sealed backup and merge), M5 (store per type) |
| **Unlocks** | — |
| **Theme** | WebAuthn-Credentials speichern und als Plattform-Authenticator agieren |

---

## 1. Ziel

Passkeys speichern und Zafonyx Local als Plattform-Authenticator für Erstellung und Nutzung ohne Browser-Extension exponieren.

Erfolg: Registrierung auf Website, OS routed zur App, Credential erstellt oder Assertion aus verschlüsseltem Tresor signiert, Ergebnis an Relying Party.

---

## 2. Problem

Heute kein WebAuthn-Speicher. Passkey ≠ Passwort / TOTP: asymmetrischer Key, Challenge-Signatur, relying party ID, Counter, Presence bei Assertion. OS-Integration nötig — Flutter allein reicht nicht.

---

## 3. Design

### 3.1 Foundation (done in earlier milestones)

Flutter-App, verschlüsselter Tresor, M2-Wrap, M3-Store, M4-Container und Transfer.

### 3.2 Credential storage

Datensatz: credential ID, RP ID, user handle, public key, **private key ciphertext**, counter, transports, label, timestamps. Private key nach Signatur gelöscht. **Speicherort offen**: separater Passkey-Store empfohlen — siehe [open-questions.md](../open-questions.md).

### 3.3 Platform authenticator

| Platform | Approach |
|----------|----------|
| Windows | OS passkey provider |
| macOS | Credential provider integration |
| Linux (Planned) | Kein einheitlicher Provider in 2.6.0 |
| iOS / Android | Scope-Entscheidung — open questions |

WebAuthn L2+, COSE, CBOR, ES256/EdDSA, gepflegte Bibliotheken. Create/get flows mit OS-Presence; kein stilles Signieren.

### 3.4 Local authentication (mostly done)

App-Lock und M2-Presence zum Freigeben des Schlüssels vor Assertion.

### 3.5 Transfer

Passkey-Liste im Backup; Merge wie andere Typen; Planned.

---

## 4. Decisions and rejected alternatives

Separater Store vs. Konto-Anhang (Q1). Keine Browser-Extension außer Fallback open questions.

---

## 5. Components

Passkey-Store, Plattform-Auth-OS-Bridge, Credential-Management-UI.

---

## 6. Security properties

- [ ] Private key nie unwrapped at rest; Presence bei jeder Assertion.
- [ ] (Planned)

---

## 7. Risks and open items

Plattform-Scope Q2; Linux lokale Bridge Q6.

---

## Provenance

Planned 2.6.0-Design; CRY-10 Signatur-Primitive. OS-Details zurückgehalten.