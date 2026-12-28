# Glossaire

Chaque terme utilisé dans ces documents, défini une fois, avec le lieu où il est détaillé.

| | |
|---|---|
| **Document status** | Public |
| **S'applique à** | Tous les documents de ce dépôt |

---

## Clés et cryptographie

**Vault key** — Clé symétrique unique de 32 octets protégeant le contenu du coffre. Ne quitte jamais
l'appareil et n'est jamais stockée non enveloppée. [Cryptographie §1](cryptography.md#1-hiérarchie-des-clés)

**Wrapping key** — Clé dans une puce de sécurité ou un trousseau OS non exportable. Enveloppe la clé du coffre pour qu'elle ne repose pas en clair.
[M2](milestones/m2-hardware-root-of-trust.md)

**Wrap record** — Seule copie durable de la clé du coffre : clé enveloppée et niveau de garde qui l'a produite. Inutile sans clé d'enveloppe.

**Hardware-sealed** — Enveloppée par une clé ne quittant pas la puce, libérée seulement après présence utilisateur. Windows, macOS, iOS et Android seulement. Linux Planned ; web non supporté.
[Cryptographie §3](cryptography.md#3-niveaux-de-garde-de-clé)

**Sealed** — Chiffrement authentifié sous une clé que seule la partie visée peut dériver. Pour secrets et conteneurs, pas pour décrire un appareil.

**Content key** — Clé aléatoire, une fois par conteneur de sauvegarde, enveloppant chaque ciphertext dans le document. Effacée après usage.

**Database key** — Clé dérivée du coffre uniquement pour ouvrir le magasin relationnel chiffré. Ce n'est pas la clé du coffre. [M3 §3.1](milestones/m3-encrypted-data-store.md#31-base-de-données-et-clés)

**Purpose-derived key** — Toute clé dérivée du coffre pour un usage précis, afin qu'une exposition n'expose pas la clé du coffre.

**Protected session** — Session native, sur plateformes à puce, détenant la clé libérée et exécutant les opérations sans clé en clair durable dans l'app.

**KDF (key derivation function)** — Fonction délibérément lente transformant une phrase secrète en clé. Ce produit utilise une fonction memory-hard pour les sauvegardes. [Cryptographie §2](cryptography.md#2-primitives)

**Nonce** — Valeur aléatoire utilisée une fois par chiffrement. Réutilisation sous la même clé est catastrophique ; chaque chiffrement en obtient un neuf.

**Authenticated encryption** — Chiffrement détectant aussi l'altération : ciphertext modifié rejeté plutôt que déchiffré en charabia.

**CSPRNG** — Générateur aléatoire cryptographique du SE ; seule source de clés, nonces, jetons et PIN de session ici.

---

## Garde et accès

**Custody tier** — Niveau de capacité classé pour détenir la clé du coffre, de la barrière présence+puc jusqu'à l'enveloppe PIN application. L'appareil utilise le plus haut niveau satisfaisable. [Cryptographie §3](cryptography.md#3-niveaux-de-garde-de-clé)

**User presence** — Preuve qu'un humain est à l'appareil : biométrie, identifiant appareil ou PIN vérifié dans une puce. Requis pour libérer la clé ; un processus arrière-plan ne peut pas la fournir. [Cryptographie §1](cryptography.md#1-hiérarchie-des-clés)

**Application PIN** — Identifiant pour déverrouiller l'app. Jamais transmis, jamais identifiant de transfert, jamais stocké lisiblement.

**Device credential** — Biométrie ou verrouillage du SE, distinct du PIN application.

---

## Enregistrements et stockage

**Record type** — Classe d'élément stocké avec son magasin et sa clé de sauvegarde : entrées de connexion, authentificateur, passkeys, cartes (Planned), records crypto (Planned). Les types d'enregistrement ne partagent jamais une liste.
[M5 §3.1](milestones/m5-wallet-bank-cards.md#31-navigation-et-architecture-de-linformation)

**Vault entry type** — L'un des types d'entrée stockés dans le coffre : connexion, clé SSH, clé API ou paire de clés publiques/privées. Chaque type a son propre ensemble de champs et sa propre limite de taille de secret ; seules les entrées de connexion sont proposées par Password Autofill et la recherche rapide. Un type inconnu provenant d'une build plus récente est préservé et jamais traité comme une connexion.

**SSH agent** — Fonctionnalité optionnelle macOS et Windows qui signe les défis SSH avec les clés privées SSH stockées dans le coffre. Chaque requête demande une approbation ; des hôtes cibles optionnels limitent les serveurs qui reçoivent une clé ; la clé sert uniquement à signer et est effacée de la mémoire de travail ensuite. iOS et Android stockent les entrées de clés SSH mais n'exécutent pas l'agent.

**Password Autofill** — Fonctionnalité de plateforme qui propose les identifiants et mots de passe de connexion enregistrés aux applications et navigateurs via le fournisseur Autofill système, sans le presse-papiers. Disponible sur Apple (Safari et applications utilisant l'Autofill système) et Android (Chrome testé et applications liées). Seules les entrées de connexion correspondant à un site, ou à une application Android liée, sont proposées ; l'Autofill de codes de vérification n'est pas inclus. Sous Windows, les entrées stockent le nom d'utilisateur et des hôtes nus pour une extension navigateur qui n'est pas encore livrée ; l'auto-saisie dans l'app est disponible à la place.

**Autofill copy** — Sur plateformes Apple, copie locale scellée des champs de connexion que l'extension Autofill système lit après présence utilisateur. Effacée au verrouillage du coffre ou à la désactivation d'Autofill.

**Passkey** — Credential WebAuthn stocké dans son propre ensemble d'enregistrements à l'intérieur du coffre chiffré. La clé privée est en ciphertext, libérée pour signature seulement après un geste de présence utilisateur ; un lien optionnel non secret le rattache à une entrée de connexion. [M7](milestones/m7-passkeys.md)

**Account store** — Modèle catégorie → entrées pour les entrées de connexion. Ne détient rien d'autre et n'est pas un système de compte ; le produit n'a ni connexion ni compte distant.

**Encrypted relational store** — Base chiffrée unique remplaçant le stockage document entier, permettant écritures par enregistrement et contraintes magasin.
[M3](milestones/m3-encrypted-data-store.md)

**Metadata** — Noms de catégories, titres, notes, comptes. Confidentielles ; scellées en sauvegarde ou transfert comme un secret. [Modèle de menace §1](threat-model.md#1-actifs)

**Wipeable buffer** — Tampon d'octets pouvant être mis à zéro pour chaque secret déchiffré au lieu d'une chaîne immuable, évitant survie jusqu'au GC ou dump de plantage. [M1 §3.2](milestones/m1-secret-safe-vault.md#32-gestion-des-secrets-uniquement-en-octets)

---

## Sauvegarde et transfert

**Container** — Format unique : en-tête versionné plus un ciphertext authentifié sur tout le document. Sauvegarde fichier et transfert LAN.
[M4 §3.1](milestones/m4-zero-trust-transfer.md#31-conteneur-de-sauvegarde-scellé)

**Pairing token** — Données à haute entropie échangées hors bande pour autoriser un transfert. Jamais sur le réseau.

**Session PIN** — PIN faible entropie par partage, affiché sur l'appareil émetteur. Prouve que le récepteur voit l'écran émetteur ; ne contribue pas aux clés de session.

**One-way sharing** — Partage où le récepteur ne peut que récupérer. Imposé par l'émetteur refusant l'écriture pour toute la session.

**No silent downgrade** — Refus d'un pair ancien plutôt qu'un protocole plus faible. Pas de chemin de repli.

**One-shot delivery** — Charge utile de transfert servie une fois puis plus annoncée.

**Merge** — Fusion d'enregistrements reçus : même identifiant garde la mise à jour la plus récente, inconnu ajouté, type inconnu laissé intact.

---

## Assurance

**Claim identifier** — Étiquette stable comme `CRY-04` ou `THR-09`, définie une fois et citable. [Assurance §7](assurance.md#7-traçabilité)

**Security property** — Énoncé de comportement vérifiable depuis l'extérieur de l'implémentation, cas négatifs inclus.

**Residual risk** — Exposition restant après la conception, acceptée au dossier. [Modèle de menace §5](threat-model.md#5-risque-résiduel)

**Disclosure model** — Règles de ce que ces documents publient ou retiennent, et pourquoi. [documentation-set.md](documentation-set.md#modèle-de-divulgation)