# M7 — Passkeys

| | |
|---|---|
| **Release** | 2.4.0 |
| **Status** | Shipped |
| **Depends on** | M2 (hardware presence), M3 (encrypted relational store), M4 (sealed backup and merge) |
| **Unlocks** | — |
| **Theme** | Store WebAuthn credentials and act as a platform authenticator |

---

## 1. Goal

Store passkeys in the vault and expose Zafonyx Local as a platform authenticator, so a browser or
native app can create and use a passkey without a browser extension.

Shipped in 2.4.0. On a platform with a system provider, the operating system routes a WebAuthn
request to Zafonyx Local, the credential is created or an assertion is signed from the encrypted
vault, and the result returns to the relying party. A platform without a provider still stores and
syncs passkeys; it does not create or sign in for a site.

---

## 2. Problem

Before 2.4.0 the vault stored passwords, authenticator codes, and entry types but not WebAuthn
credentials. As services move to passkeys, a password manager that cannot hold one becomes a
partial record of a user's accounts.

A passkey is not a password or an authenticator seed:

| Property | Password / one-time code | Passkey |
|----------|--------------------------|---------|
| Secret | Symmetric secret or seed | Asymmetric private key |
| Verification | Server compares or derives a code | Relying party verifies a signature over a challenge |
| Identity | Service plus username | Relying-party identifier plus credential and user handle |
| Counter | None | Optional signature counter |
| User presence | App unlock | Platform gesture at assertion time |

Passkeys also need an operating-system integration. A Flutter-only implementation cannot be a
platform authenticator on its own.

---

## 3. Design

### 3.1 Foundation (done in earlier milestones)

- Cross-platform Flutter app with a local encrypted vault.
- Hardware-wrapped vault key, released by a user gesture (M2).
- Encrypted relational store (M3).
- Sealed backup container and authenticated local transfer (M4).

### 3.2 Credential storage

A passkey is its own record type in its own store inside the encrypted relational store. An
optional non-secret link attaches a passkey to an account entry, so a saved passkey appears on the
matching vault entry.

A credential record holds a public credential identifier, the relying-party identifier, a user
handle, the public key, the private key, an optional signature counter, the transports the
credential supports, a display label, and created and updated timestamps.

Only the **private key is ciphertext**, decrypted while signing and cleared immediately after. The
public key and the credential identifier are not secrets; the relying-party identifier, user
handle, and counter are confidential metadata.

Key rules:

- The private key is never stored in plaintext and is cleared immediately after signing.
- The public key and credential identifier are not secrets.
- The relying-party identifier and user handle are required to match an assertion to the right service and account.
- The signature counter is preserved through backup and merge.

### 3.3 Platform authenticator

| Platform | Provider |
|----------|----------|
| Windows | Windows passkey provider on Windows 11 22H2 or later: enable the Windows passkey provider in the app under Settings → Privacy, then turn on Zafonyx Local in Windows Settings → Accounts → Passkeys → Advanced options and confirm with Windows Hello. Chrome and Edge can create and use passkeys; each create or sign-in asks to unlock with Windows Hello or the PIN. Windows 10 stores and syncs passkeys without acting as a provider |
| macOS | System credential provider on macOS 14 or later, enabled in System Settings → General → AutoFill & Passwords. Safari can create new passkeys; Chrome can use passkeys already saved. Touch ID or the device passcode unlocks a request |
| iOS / iPadOS | System credential provider on iOS/iPadOS 17 or later, enabled in Settings → General → AutoFill & Passwords. Browsers use the system sheet, so Zafonyx Local can be picked there. Face ID, Touch ID, or the device passcode unlocks a request |
| Android | Credential provider on Android 14 or later; Zafonyx Local can be chosen as a credential provider for apps and Chrome. Older Android versions store and sync passkeys without acting as a provider |

No platform-authenticator integration is claimed for Linux (planned) or visionOS. On Linux,
passkeys are stored and synced only.

**Standards work:** WebAuthn Level 2 or later, COSE key encoding, CBOR, and ES256 over P-256 keys,
using maintained libraries rather than hand-written primitives. Registration uses `none`
attestation; packed attestation is not implemented.

**Flow:**

```
browser / app → OS WebAuthn UI → Zafonyx Local credential provider
  create: validate relying-party identifier → generate a key pair
          → store the encrypted private key → return attestation
  get:    match credential and relying-party identifier
          → require user presence → sign the challenge → return assertion
```

The OS gesture is the user-presence check. A platform authenticator must not sign silently.

### 3.4 Local authentication (mostly done)

| Method | Status |
|--------|--------|
| App PIN | Done |
| Device biometrics | Done |
| Hardware security key as an unlock method | Optional, not required |

### 3.5 Transfer

Passkeys travel in the same sealed backup container as accounts and authenticator items — local
sync, one-way share, and file export all carry them — re-encrypted under the destination key. A
restored passkey is matched to its account entry on the receiving device.

A device on 2.4.0 or later receives passkeys; an older build still syncs passwords and
authenticator items.

### 3.6 Import and guided re-register

- **System import:** on Apple, iOS 26 or macOS 26 lets you export from the Passwords app to
  Zafonyx Local, with passwords, verification codes, and passkeys coming across together. On
  Android 14 or later, import from Google Password Manager.
- **File import:** Apple Passwords (Apple devices only), 1Password, Bitwarden, Chrome / Edge, and
  LastPass. Passwords and verification codes land in a category named after the vendor. An export
  file is not encrypted and should be deleted after importing.
- Guided re-register queues sites so a new passkey can be created with Zafonyx Local selected. It
  carries no private key material; the user creates the new passkey at each site and removes the
  old copy only after the new one is saved.

### 3.7 Local daemon and browser extension (not built)

A local WebAuthn daemon and a companion browser extension were rejected as the architecture. The
operating-system credential provider is the only passkey path; no loopback WebAuthn service or
browser extension is shipped or planned.

---

## 4. Decisions and rejected alternatives

| Decision | Why |
|----------|-----|
| System platform authenticator, not extension-first | Native experience, no per-browser install, OS-mediated user presence |
| Private key encrypted under the vault key | Same at-rest model as passwords and authenticator seeds |
| Sign only after an OS gesture | A platform authenticator must not assert without user presence |
| Separate passkey store with an optional link to an account entry | Matches the one-record-type-per-store invariant while keeping a passkey visible on its vault entry |
| Passkeys travel through the existing sealed container | No new transport; re-encrypt by identifier |
| Platform providers only, no local bridge | No loopback service and no per-browser maintenance; the OS provider is the security boundary |
| `none` attestation | No attestation key or certificate is issued; a relying party that requires attestation is out of scope |

Rejected: an extension-only product, a plaintext private key, signing without user presence, a
separate cloud passkey sync service, and a local WebAuthn daemon.

---

## 5. Components

| Responsibility | Role |
|----------------|------|
| Passkey records | Fields, matching keys, merge, backup list |
| Encrypted store integration | New record set, schema upgrade, re-encryption on restore, merge by identifier |
| WebAuthn engine | Challenge handling, COSE and CBOR encoding, ES256 key generation, assertion signing |
| Platform providers | OS credential-provider integration for Windows, macOS, iOS/iPadOS, and Android |
| Import and migration | System and vendor-file import, guided re-register queue |
| Backup and transfer | Passkey list in sync, share, and export; re-encryption on restore |
| UI | Passkey display on the matching vault entry, import and re-register screens |

---

## 6. Security properties

- [x] A passkey can be created from a browser or native app through the OS prompt, with the app as the provider, on Windows 11 22H2+, macOS 14+, iOS/iPadOS 17+, and Android 14+.
- [x] The private key is ciphertext at rest and plaintext only while signing.
- [x] An assertion requires a user-presence gesture; there is no silent signing path.
- [x] Relying-party and user-handle matching prevent a credential from being used for another service.
- [x] The signature counter updates after an assertion and survives backup and merge.
- [x] A passkey round-trips through the sealed backup container and local transfer with re-encryption.
- [x] A platform without a provider stores and syncs passkeys without offering create or sign-in.
- [x] No browser extension is required for the primary path.

---

## 7. Risks and residual gaps

| Risk | Status |
|------|--------|
| OS authenticator APIs differ per platform and require provider registration | Shipped per platform; the app-facing interface stays narrow |
| No platform-authenticator integration on Linux (planned) or visionOS | Known gap; platform-authenticator integration is not claimed on either, and Linux stores and syncs passkeys only |
| Attestation is `none` | Accepted; a relying party that requires attestation is not supported |
| Passkeys are high-value and hard to back up | Included in the sealed backup and transfer from day one |
| Signing requires an unlocked vault | Presence gate before signing; the vault key is never kept in a long-lived plaintext buffer |
| Older builds do not receive passkeys in a transfer | A device on 2.4.0 or later receives passkeys; an older build still syncs passwords and authenticator items |
| Browser coverage differs per platform | Documented per platform in §3.3; Chrome on macOS uses saved passkeys, Safari creates them |

---

## 8. Provenance

Derived from the shipped behaviour of the 2.4.0 release and the public release history. Platform
API surfaces, bundle identifiers, and source locations are withheld under the disclosure model in
the [index](../documentation-set.md).
