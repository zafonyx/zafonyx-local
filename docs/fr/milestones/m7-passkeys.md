# M7 — Passkeys

| | |
|---|---|
| **Version** | 2.6.0 |
| **Status** | Planned — feuille de route seulement |
| **Dépend de** | M2 (présence matérielle), M4 (sauvegarde scellée et fusion), M5 (magasin par type) |
| **Débloque** | — |
| **Thème** | Stocker credentials WebAuthn et agir en authentificateur de plateforme |

---

## 1. Objectif

Stocker passkeys et exposer Zafonyx Local comme authentificateur plateforme pour création et usage sans extension navigateur.

Succès : enregistrement sur site, OS route vers l'app, credential créé ou assertion signée depuis coffre chiffré, résultat au relying party.

---

## 2. Problème

Pas de stockage WebAuthn aujourd'hui. Passkey ≠ mot de passe / TOTP : clé asymétrique, signature challenge, relying party ID, compteur, présence à l'assertion. Intégration OS requise — Flutter seul insuffisant.

---

## 3. Conception

### 3.1 Fondations (réalisées dans les jalons précédents)

App Flutter, coffre chiffré, clé enveloppée M2, magasin M3, conteneur et transfert M4.

### 3.2 Stockage des credentials

Enregistrement : ID credential, RP ID, user handle, clé publique, **clé privée ciphertext**, compteur, transports, libellé, horodatages. Clé privée effacée après signature. **Emplacement stockage ouvert** : magasin passkey séparé recommandé — voir [open-questions.md](../open-questions.md).

### 3.3 Authentificateur de plateforme

| Plateforme | Approche |
|----------|----------|
| Windows | Fournisseur passkey OS |
| macOS | Intégration credential provider |
| Linux (Planned) | Pas de fournisseur uniforme en 2.6.0 |
| iOS / Android | Décision périmètre — open questions |

WebAuthn L2+, COSE, CBOR, ES256/EdDSA, bibliothèques maintenues. Flux create/get avec présence OS ; pas de signature silencieuse.

### 3.4 Authentification locale (en grande partie réalisée)

Verrou app et présence M2 pour libérer clé avant assertion.

### 3.5 Transfert

Liste passkeys dans sauvegarde ; fusion comme autres types ; Planned.

---

## 4. Décisions et alternatives rejetées

Magasin séparé vs rattachement compte (Q1). Pas d'extension navigateur sauf repli open questions.

---

## 5. Composants

Magasin passkeys, pont OS auth. plateforme, UI gestion credentials.

---

## 6. Security properties

- [ ] Clé privée jamais au repos en clair ; présence à chaque assertion.
- [ ] (Planned)

---

## 7. Risques et points ouverts

Périmètre plateforme Q2 ; Linux pont local Q6.

---

## 8. Provenance

Conception Planned 2.6.0 ; CRY-10 primitives signature. Détails OS retenus.