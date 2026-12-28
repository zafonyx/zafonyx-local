# Cryptographie

Conception cryptographique de Zafonyx Local : quelles primitives protègent quoi, où les clés
reposent, ce qu'il faut pour les libérer, et quelles parties restent non prouvées.

| | |
|---|---|
| **Document status** | Public |
| **S'applique à** | 2.0 à 2.4.1 (Shipped) ; les enregistrements Wallet réutilisent les mêmes primitives |
| **Identifiants de revendication** | `CRY-nn`, cités dans la [FAQ entreprise](enterprise-faq.md) et [assurance](assurance.md) |
| **Vérifié par rapport à** | FIPS 197, FIPS 203, FIPS 180-4, RFC 9106, RFC 6238, RFC 8446, WebAuthn Level 2 |

Les revendications ici portent sur **les données au repos et en transit entre appareils**. Ce ne sont pas des revendications de bac à sable d'exécution. Lorsqu'une revendication a une limite, elle est dite dans la même section.

---

## 1. Hiérarchie des clés

Une clé de coffre de 32 octets protège le coffre. Tout le reste l'enveloppe ou en dérive pour un usage précis.

```
présence utilisateur (biométrie / geste appareil)   ou   PIN application
        │
        ▼
clé d'enveloppe dans la frontière sécurité plateforme (non exportable)
        │
        ▼
clé coffre enveloppée  ──►  clé coffre (32 octets, mémoire seulement, après présence)
                              ├── chiffrement authentifié par secret
                              │     mots de passe · secrets authentificateur
                              │     clés privées passkey · clés privées SSH
                              │     secrets clés API · clés privées paires de clés
                              │     secrets cartes · matériel récupération crypto
                              └── clés dérivées par usage
                                      ├── clé base de données
                                      └── clé copie Autofill locale (Apple)
```

| Clé | Taille | Repos | Durée de vie | Protège |
|-----|------|----------------|----------|----------|
| Clé coffre | 32 octets | Jamais au repos non enveloppée | Durée du processus après présence | Chaque secret |
| Clé d'enveloppe | Définie plateforme | Puce ou trousseau OS, non exportable | Durée appareil | Clé coffre |
| Enregistrement enveloppe | Clé coffre enveloppée | Disque | Durée appareil | Rien seul ; inutile sans clé d'enveloppe |
| Clé base de données | Dérivée du coffre | Jamais au repos | Par ouverture magasin | Magasin relationnel |
| Clé contenu sauvegarde | Aléatoire par sauvegarde | Jamais au repos | Un conteneur puis effacée | Document sauvegarde |
| Clé enveloppe phrase | Dérivée par KDF | Jamais écrite | Une ouverture conteneur | Clé contenu |
| Clés direction session | Dérivées par transfert | Jamais au repos | Une session transfert | Une direction |
| Nonce par secret | Aléatoire par chiffrement | À côté du ciphertext | Par ciphertext | Unicité nonce |

**`CRY-01`** La clé coffre ne quitte jamais l'appareil et n'est jamais stockée non enveloppée. Seul un enregistrement d'enveloppe repose sur disque.

**`CRY-02`** Le format ciphertext du coffre est stable entre versions. Un changement de garde réécrit l'enveloppe, pas le contenu ; changer PIN ou niveau ne rechiffre pas les entrées.

**`CRY-03`** La clé base de données n'est pas la clé coffre. Dérivée pour cet usage seul ; exposition d'une dérivée n'expose pas la clé coffre. Voir [M3 §3.1](milestones/m3-encrypted-data-store.md#31-base-de-données-et-clés).

---

## 2. Primitives

| Usage | Primitive | Classe paramètres | Norme | Revendication |
|---------|-----------|-----------------|----------|-------|
| Chiffrement secret au repos | AES-256-GCM | Clé 256 bits, nonce 96 bits, étiquette 128 bits | FIPS 197, SP 800-38D | `CRY-04` |
| Étirement phrase sauvegarde | Argon2id | Memory-hard ; paramètres dans conteneur, bornés avant usage | RFC 9106 | `CRY-05` |
| Accord clé transfert | ML-KEM-768 | KEM post-quantique, éphémère par session | FIPS 203 | `CRY-06` |
| Scellement transport session | Chiffrement authentifié, clés par direction | Une clé par direction et session | — | `CRY-07` |
| Codes à usage unique | TOTP | SHA-1, SHA-256, SHA-512 ; périodes et chiffres standard | RFC 6238 | `CRY-08` |
| Hachage intégrité | Famille SHA-2 | 256 bits et plus | FIPS 180-4 | `CRY-09` |
| Signatures passkey | ES256 sur clés COSE P-256 | Clés credentials WebAuthn | WebAuthn L2, RFC 9052 | `CRY-10` |
| Magasin relationnel chiffré | SQLCipher sur SQLite, clé base de données | Refus d'ouvrir magasin non chiffré | — | `CRY-11` |
| Aléatoire | CSPRNG OS | Toute clé, nonce, jeton, PIN session | — | `CRY-12` |

**`CRY-04`** Chaque enregistrement secret — y compris les mots de passe de connexion, les secrets d'authentificateur, les clés privées passkey, les clés privées SSH, les secrets de clés API et les clés privées des paires de clés — est chiffré authentifié individuellement sous la clé coffre avec un nonce aléatoire neuf. Jamais de réutilisation de nonce sous la même clé.

**`CRY-05`** Phrase sauvegarde étirée par KDF memory-hard ; paramètres lus du conteneur et bornés *avant* exécution du KDF, pour qu'un fichier forgé ne puisse pas épuiser la mémoire.

**`CRY-06`** Sessions transfert avec KEM post-quantique éphémère : session enregistrée non ouvrable plus tard par adversaire quantique ; aucune clé long terme exposée par une session.

**`CRY-07`** Chaque direction de session a sa clé. Les deux côtés refusent message rejoué ou hors session.

**`CRY-08`** Codes TOTP RFC 6238. Paramètres par enregistrement conservés à l'import.

**`CRY-09`** Intégrité SHA-2 à 256 bits minimum. Ni MD5 ni SHA-1 pour décision d'intégrité.

**`CRY-10`** Les signatures passkey utilisent ES256 sur des clés COSE P-256 avec des bibliothèques maintenues, pas des primitives maison. L'enregistrement utilise l'attestation `none`. Une partie de confiance qui exige une attestation n'est pas prise en charge. Shipped en 2.4.0.

**`CRY-11`** Magasin chiffré sous clé base de données dérivée. Build ne pouvant confirmer la couche de chiffrement refuse d'ouvrir plutôt que d'écrire en clair.

**`CRY-12`** Tout matériel de clé, nonces, jetons et PIN session proviennent du CSPRNG OS. Pas de PRNG applicatif pour l'essentiel sécurité.

Les constantes fixées par norme publiée sont citées exactement ci-dessus. Réglages produit — tentatives, pauses, coût KDF, délais — publiés en plages ou qualitativement ; politique dans [documentation-set.md](documentation-set.md#modèle-de-divulgation).

---

## 3. Niveaux de garde de clé

Le produit vise un **niveau de capacité** et utilise le plus élevé que l'appareil peut satisfaire. Détection en temps d'exécution, jamais sur drapeau utilisateur. Appareil annonçant une puce mais incapacité d'opération = traité sans puce.

| Niveau | Garde | Libération clé | Dossier app-data copié |
|------|---------|-----------------------|------------------------|
| A | Puce sécurité | Biométrie ou identifiant OS | Déballage impossible |
| B | Puce | Invite identifiant appareil | Déballage impossible |
| C | Puce | PIN application, vérifié dans puce | Impossible ; limite matérielle |
| D | Trousseau OS, sans puce | Geste OS | Pas silencieux ; plus faible si profil entier copié |
| E | Enveloppe PIN memory-hard | PIN application | Attaque hors ligne ; plancher seulement |

**Couverture plateforme**

| Plateforme | Meilleur niveau |
|----------|---------------------|
| Windows | TPM 2.0 avec Windows Hello si présent (A/B/C), trousseau sinon (D), enveloppe PIN plancher (E) |
| macOS, iOS | Secure Enclave, libéré après identification appareil (A/B) |
| Android | Android Keystore / StrongBox si présent (A/B/C), enveloppe PIN émulateurs/sans matériel (E) |
| Linux (Planned) | Trousseau OS (D), enveloppe PIN (E) ; niveau puce Planned |

**`CRY-13`** Sur plateforme où A, B ou C est utilisé, un processus du même utilisateur ne peut pas obtenir la clé disque sans approbation utilisateur.

**`CRY-14`** « Hardware-sealed » = Windows, macOS, iOS, Android seulement. Sur Linux Shipped, clé protégée par stockage sécurisé OS ; copie app-data pas inutilisable pour le même utilisateur. Limite répétée partout.

Détail niveaux et PIN : [M2](milestones/m2-hardware-root-of-trust.md).

---

## 4. Gestion des secrets en mémoire

**`CRY-15`** Secret déchiffré dans tampon d'octets effaçable, un propriétaire, effacé hors affichage. Jamais de chaîne immuable dans le flux coffre.

**`CRY-16`** Matériel secret déchiffré jamais écrit dans journal, plantage, diagnostic ou corps réseau. Seulement métadonnées cycle de vie et erreur.

**`CRY-18`** La signature de l'agent SSH libère une clé privée SSH seulement pour l'opération de signature, après approbation par requête. La clé sert uniquement à signer et est effacée de la mémoire de travail immédiatement après ; elle ne quitte jamais le coffre en clair. Des hôtes optionnels sur l'entrée SSH limitent les hôtes qui peuvent recevoir cette clé.

**`CRY-19`** Lorsque l'extension Apple Autofill conserve une copie locale des enregistrements de connexion, cette copie est scellée sous une clé dérivée par usage, ne détient que les champs nécessaires pour proposer et remplir une connexion, et est effacée lorsque le coffre se verrouille ou qu'Autofill est désactivé.

Lacunes résiduelles — IME, collage, presse-papiers, pas d'isolation hors tas — dans [open questions](open-questions.md#2-limitations-connues).

---

## 5. Chiffrement d'enveloppe pour sauvegarde et transfert

Sauvegarde = en-tête versionné + un ciphertext authentifié sur tout le document.

```
phrase secrète ──KDF memory-hard──► clé enveloppe ──► déballage clé contenu ──► déchiffrement document
```

- Clé contenu aléatoire, usage unique, effacée après.
- Chaque secret garde son ciphertext, re-scellé sous clé contenu : rien en clair dans document sortant.
- En-tête : version, paramètres KDF, clé contenu enveloppée ; champs authentifiés.
- Transfert LAN : matériel phrase = jeton + PIN session ; jeton haute entropie jamais transmis ; PIN ne contribue pas aux clés session.

**`CRY-17`** Sauvegarde volée ne donne ni mots de passe, ni catégories, ni titres, ni clé coffre.

Conception complète : [M4](milestones/m4-zero-trust-transfer.md).

---

## 6. Cartographie des normes

Pour comparer vocabulaire et sources reconnues.

| Domaine | Norme | Lien avec la conception |
|------|----------|-------------------------|
| Chiffrement symétrique | FIPS 197, NIST SP 800-38D | AES-256-GCM construction standard |
| Vocabulaire gestion clés | NIST SP 800-57 Part 1 | « Wrap », « derived key », « lifetime » au sens standard |
| KEM post-quantique | FIPS 203 (ML-KEM) | ML-KEM-768 |
| Hachage mot de passe / KDF | RFC 9106 (Argon2) | Argon2id memory-hard |
| Mots de passe à usage unique | RFC 6238 (TOTP) | Paramètres conservés à l'import |
| Auth transport | Vocabulaire RFC 8446 | Pas TLS ; modèle enregistrement authentifié similaire |
| Credentials WebAuthn | WebAuthn L2, RFC 9052 (COSE), RFC 8949 (CBOR) | Shipped, M7 |
| Vulnérabilités | ISO/IEC 29147, ISO/IEC 30111 | Référencé dans [SECURITY.md](SECURITY.md) |

Nommer une norme décrit la construction ; **pas** validation, certification ou homologation. Voir [assurance](assurance.md).

---

## 7. Ce qui n'est pas revendiqué

- **Pas de validation FIPS 140-3.** Modules validés non utilisés ni revendiqués.
- **Pas de vérification formelle.** Conception revue, pas prouvée.
- **Pas encore d'audit cryptographique tiers.** Voir [assurance](assurance.md).
- **Pas de protection SE compromis** ni code injecté pendant opération crypto. Niveau E : pas de protection hors ligne sur PIN.
- **Pas de forward secrecy pour contenu coffre.** Clé coffre longue durée ; éphémère limité aux sessions transfert.
- **Pas de chiffrement déniaable ni volume caché.** Un coffre, tel qu'annoncé.
- **Pas d'Autofill de codes de vérification.** Password Autofill remplit uniquement les identifiants et mots de passe de connexion ; les codes à usage unique restent dans l'authentificateur intégré.
- **Pas d'agent SSH sur iOS ni Android.** Ces plateformes stockent les entrées de clés SSH mais n'exécutent pas l'agent ; l'agent SSH est livré sur macOS et Windows seulement.

---

## 8. Provenance

Dérivé du comportement cryptographique Shipped 2.0–2.4.1 décrit dans
[M0](milestones/m0-foundation.md#33-cryptographie-et-stockage-de-clé),
[M1](milestones/m1-secret-safe-vault.md#32-gestion-des-secrets-uniquement-en-octets),
[M2](milestones/m2-hardware-root-of-trust.md),
[M3](milestones/m3-encrypted-data-store.md), [M4](milestones/m4-zero-trust-transfer.md), avec
[M7](milestones/m7-passkeys.md) pour la suite de signatures passkey, et les fonctionnalités Shipped 2.3.4 et 2.3.8 (Password Autofill, types d'entrées du coffre et signature par l'agent SSH). API plateforme, noms trousseau, formats fil et paramètres de coût retenus sous [modèle de divulgation](documentation-set.md#modèle-de-divulgation).