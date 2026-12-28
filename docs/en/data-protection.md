# Data protection

What Zafonyx Local stores, where it stores it, what can leave the device, and which third
parties are involved. Written for a privacy officer or legal reviewer assessing a local-first
product, not a cloud service.

| | |
|---|---|
| **Document status** | Public |
| **Applies to** | 2.0 through 2.4.1 (shipped); planned items marked |
| **Claim identifiers** | `DAT-nn` |
| **Key point** | No service stores vault data, so most vendor-privacy questions resolve to "not applicable"; the single-machine build has order and entitlement endpoints that hold records, never vault content — `DAT-11` |

This document describes how the product is designed to handle data. It is not a legal opinion,
and the absence of a certification is stated rather than glossed — see [assurance](assurance.md).

---

## 1. The structural position

**`DAT-01`** The product operates no server that stores vault data, secrets, or account data.
There is no account system, no cloud vault, no cloud sync, no server-side key, no escrow, no
vendor recovery, and no remote backup. Local-network sync and one-way sharing move data only
between the user's own devices. The organisation that makes Zafonyx Local therefore does not
hold, process, or have access to a customer's vault, and cannot produce it on request —
including a request from us to a customer, or from a customer to us.

A small set of service endpoints does exist for the single-machine build — an update definition,
an order and payment API, and a device entitlement check. They hold order and entitlement
records, never vault content. They are listed by host in
[data-monitor §8](data-monitor.md#8-the-expected-server-names-allow-list) and in §3 below.

Three consequences follow, and they are the answer to a large share of a standard vendor
questionnaire:

1. There is no data processor acting on vault content, because no vault content is transmitted.
2. There is no cross-border transfer of vault data, because there is no transfer.
3. There is no server-side retention period for vault data, because there is no server-side
   copy. Retention of a vault is whatever the user keeps on their own device. Order and
   entitlement records held by the payment endpoint have their own retention — see §5.

**`DAT-02`** The organisation is not a controller or processor of the vault contents. The user
holds their own data; the vault key never leaves their device.

---

## 2. Data inventory

| Data | Stored on device | Encrypted | Can leave the device |
|------|------------------|-----------|----------------------|
| Passwords, one-time-code seeds, passkey private keys, SSH private keys, API key secrets, private keys of key pairs, card secrets (planned), crypto recovery material (planned) | Yes | Yes, per record | Only inside a sealed container the user creates or sends |
| Category names, entry titles, notes, usernames, SSH host targets, API endpoints, public keys | Yes | Confidential metadata, not individually encrypted at rest | Only inside a sealed container |
| Local Autofill copy (Apple platforms, used by the system Autofill extension) | Yes | Sealed under a purpose-derived key; limited to the login fields needed to offer and fill | Never; cleared when the vault locks or Autofill is turned off |
| Vault key | No — memory only after presence | n/a | Never |
| Wrap record | Yes | Contains only the wrapped key | Never |
| Application PIN | No readable copy | Sealed by hardware where available | Never |
| Backup passphrase | No | Never stored | Never |
| Pairing token | Displayed, not stored | n/a | Never transmitted |
| Purchase entitlement | Store builds: held by the platform store. Single-machine build: held by the device, confirmed against the vendor entitlement endpoint | n/a | Store builds: only to the store that issued it. Single-machine build: an entitlement query to `app.circlecoin.me` |
| Crash and diagnostic data | On by default; user may opt out in Settings | Contains no vault data | Yes, to the crash-reporting provider when enabled |
| Usage analytics | **None collected** | n/a | n/a |

**`DAT-03`** No product analytics is collected. There is no product analytics SDK, no
behaviour tracking, and no advertising identifier use.

**`DAT-04`** Crash reporting is optional, on by default, and can be turned off in Settings.
It excludes vault contents, passwords, private keys, API secrets, clipboard contents, PINs,
seeds, and metadata. Its payload is limited to what is needed to reproduce a crash.

---

## 3. Egress paths

Seven paths exist: user-initiated actions (backup export, LAN transfer or one-way share),
default-enabled crash reporting (Settings opt-out), platform-mandated store purchase flows, and
the single-machine build's own service calls — an update definition, an order and payment API, and
a device entitlement check. Nothing else leaves the device.

| Path | Trigger | Content | Protection |
|------|---------|---------|------------|
| Backup file export | User action | Whole sealed container | Sealed under a passphrase-derived key; no metadata in the clear; the user chooses where it goes |
| LAN transfer or one-way share | User action, per session | Selected categories and their records, including their secrets | Authenticated post-quantum session; one-shot delivery; one-way enforced by the sender |
| Platform purchase | User action | Store transaction, as for any paid app | Handled entirely by the platform store under its own terms |
| Crash report | Default on; user may opt out | Stack and environment data, no vault data | Provider is the only third party that receives anything |
| Update definition (single-machine build) | When an update is checked, or the update screen is loaded | A version query; no vault data | HTTPS request to `app.passwordsafevault.com`; the response only describes the update screen |
| Order and payment (single-machine build) | User action, when the app is bought | Order and payment metadata; no vault data | HTTPS request to `api.circlecoin.me`; the payment flow is that service's own |
| Entitlement check (single-machine build) | When the app checks whether this device has paid | A device-entitlement query; no vault data | HTTPS request to `app.circlecoin.me` |

**`DAT-05`** The device lock PIN is never transmitted, never used as a transfer credential, and
never stored in readable form. Sharing uses a per-session PIN displayed on the sending device.

**`DAT-06`** A backup file is under the user's control the moment it is written. Where it is
stored, who can read it, and how long it is kept are the user's decisions, not ours. A weak
passphrase weakens the container regardless of the KDF.

---

## 4. Third parties

| Party | Role | Data received |
|-------|------|---------------|
| Apple App Store, Google Play, Microsoft Store | Process the one-time purchase and restore | Transaction and entitlement data, as for any paid app |
| Optional crash-reporting provider | Receives crash payloads while reporting is enabled (default on; Settings opt-out) | Technical crash data, never vault data |
| Order and payment service (single-machine build) | Processes the order, takes payment, and records entitlement | Order and entitlement metadata, as for any direct purchase; never vault data |
| Update-definition endpoint (single-machine build) | Serves the update-screen definition | The version query; never vault data |

**`DAT-07`** There is no account system and no social sign-in. The vault opens directly, and
Profile is used for local usage information and Restore Purchases, not as a Zafonyx Local login.
Where a purchase uses a platform store account, that account is between the user and the platform
store and is used only for payment and restore; no identity provider receives data from the
product.

**`DAT-08`** No other third party is involved beyond the rows above. There is no analytics vendor,
no advertising network, no data broker, and no sub-processor handling vault content.

**`DAT-11`** The complete set of server names the app contacts is published in
[data-monitor §8](data-monitor.md#8-the-expected-server-names-allow-list). None of them receives
vault contents, entry metadata, or the vault key. A connection attributed to the app process
that names any other server is unexpected and should be reported through
[SECURITY.md](SECURITY.md).

---

## 5. Retention and deletion

| Situation | What happens |
|-----------|--------------|
| Normal use | Data stays on the device until the user deletes it |
| Deleting an entry or record | That record is removed from the store |
| Password Autofill copy | On Apple platforms, cleared when the vault locks or Autofill is turned off; on Android, Autofill requires unlock while the vault is locked; removed with app data |
| Explicit reset | The user is asked to confirm, then the vault and its wrap record are removed |
| Uninstalling the app | Whether app data is also removed depends on the platform; treat it as not guaranteed and reset before uninstalling |
| Crash reports | Retained by the provider under its own policy; we do not receive vault data to retain |
| Server-side data | No vault data exists. Order and entitlement records for the single-machine build are held by the service that processed the order |

**`DAT-09`** There is no silent wipe and no automatic deletion of a vault. A corrupt or
unopenable vault produces an explanation and an explicit, confirmed reset — never an automatic
one. See [M3 §3.5](milestones/m3-encrypted-data-store.md#35-failure-and-reset).

---

## 6. Rights and requests

Because the organisation holds no customer vault data, the usual subject-access workflow does not
apply to vault contents:

- **Access** — the user already has the data, on their own device.
- **Erasure** — performed locally: delete records, reset the vault, or remove app data.
- **Portability** — the backup container is the export. It is a sealed document, not a plaintext
  dump, by design.
- **Rectification** — the user edits their own records.
- **Objection to processing** — there is no processing of vault content to object to.

**`DAT-10`** A request we cannot fulfil is a request about data we do not hold. Where a request
concerns the limited data we do handle — a purchase record at a platform store, an order record at
the payment service, or a crash report sent while reporting was enabled — the fastest route is
the platform store, the payment service, or the crash-reporting provider's own request process.

---

## 7. Compliance posture, stated plainly

- **No certification is claimed.** No SOC 2 report, no ISO/IEC 27001 certificate, no FIPS 140-3
  validation. See [assurance](assurance.md).
- **The design is data-minimising by architecture**, not by policy: no server holds vault data or
  a key, so there is no vault database to breach and no key to subpoena. The order and
  entitlement endpoints hold records, never vault content.
- **A customer's own obligations** — records of processing, transfer impact assessments, vendor
  registers — are usually satisfied by "no data leaves the device except by explicit user
  action", but you should confirm that against your own regime rather than rely on this page.
- **We do not describe the product as compliant with a specific regulation.** Any such statement
  belongs in a signed agreement, not in a public document.

---

## 8. Provenance

Consolidates the data-flow facts published per milestone — notably
[M0 §3.4](milestones/m0-foundation.md#34-feature-set) for the no-account stance,
[M1 §3.3](milestones/m1-secret-safe-vault.md#33-clipboard-hygiene) for clipboard handling,
[M2](milestones/m2-hardware-root-of-trust.md) for the PIN and hardware key custody,
[M4](milestones/m4-zero-trust-transfer.md) for the two egress paths,
[M7](milestones/m7-passkeys.md) for passkey private keys, and the shipped 2.3.4–2.3.8 features
(Password Autofill, vault entry types, SSH agent) — plus the local-first invariant in [00-overview §3](milestones/00-overview.md#3-cross-cutting-invariants). No internal
data-flow diagram or vendor contract is reproduced.
