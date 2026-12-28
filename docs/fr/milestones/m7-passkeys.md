# M7 — Passkeys

| | |
|---|---|
| **Version** | 2.4.0 |
| **Status** | Shipped |
| **Dépend de** | M2 (présence matérielle), M3 (magasin relationnel chiffré), M4 (sauvegarde scellée et fusion) |
| **Débloque** | — |
| **Thème** | Stocker credentials WebAuthn et agir en authentificateur de plateforme |

---

## 1. Objectif

Stocker les passkeys dans le coffre et exposer Zafonyx Local comme authentificateur de plateforme, pour qu'un navigateur ou une
application native puisse créer et utiliser une passkey sans extension navigateur.

Livré en 2.4.0. Sur une plateforme dotée d'un fournisseur système, le système d'exploitation route une requête WebAuthn
vers Zafonyx Local, le credential est créé ou une assertion est signée depuis le coffre chiffré,
et le résultat retourne à la partie de confiance. Une plateforme sans fournisseur stocke et
synchronise quand même les passkeys ; elle ne crée ni ne signe pour un site.

---

## 2. Problème

Avant la 2.4.0, le coffre stockait mots de passe, codes d'authentificateur et types d'entrées, mais pas les credentials WebAuthn.
À mesure que les services passent aux passkeys, un gestionnaire de mots de passe qui ne peut pas en détenir devient une trace partielle des comptes d'un utilisateur.

Une passkey n'est ni un mot de passe ni une seed d'authentificateur :

| Propriété | Mot de passe / code à usage unique | Passkey |
|----------|--------------------------|---------|
| Secret | Secret symétrique ou seed | Clé privée asymétrique |
| Vérification | Le serveur compare ou dérive un code | La partie de confiance vérifie une signature sur un challenge |
| Identité | Service plus nom d'utilisateur | Identifiant de partie de confiance plus credential et user handle |
| Compteur | Aucun | Compteur de signature optionnel |
| Présence utilisateur | Déverrouillage de l'app | Geste plateforme au moment de l'assertion |

Les passkeys exigent aussi une intégration au système d'exploitation. Une implémentation Flutter seule ne peut pas être un
authentificateur de plateforme.

---

## 3. Conception

### 3.1 Fondations (réalisées dans les jalons précédents)

- Application Flutter multiplateforme avec coffre local chiffré.
- Clé de coffre enveloppée matériel, libérée par un geste utilisateur (M2).
- Magasin relationnel chiffré (M3).
- Conteneur de sauvegarde scellé et transfert local authentifié (M4).

### 3.2 Stockage des credentials

Une passkey est son propre type d'enregistrement dans son propre magasin à l'intérieur du magasin relationnel chiffré. Un
lien optionnel non secret rattache une passkey à une entrée de compte, pour qu'une passkey enregistrée apparaisse sur
l'entrée de coffre correspondante.

Un enregistrement de credential détient un identifiant public de credential, l'identifiant de partie de confiance, un user
handle, la clé publique, la clé privée, un compteur de signature optionnel, les transports supportés par le
credential, un libellé d'affichage, et des horodatages de création et de mise à jour.

Seule la **clé privée est en ciphertext**, déchiffrée pendant la signature et effacée immédiatement après. La
clé publique et l'identifiant de credential ne sont pas des secrets ; l'identifiant de partie de confiance, le user
handle et le compteur sont des métadonnées confidentielles.

Règles clés :

- La clé privée n'est jamais stockée en clair et est effacée immédiatement après la signature.
- La clé publique et l'identifiant de credential ne sont pas des secrets.
- L'identifiant de partie de confiance et le user handle sont requis pour faire correspondre une assertion au bon service et au bon compte.
- Le compteur de signature est conservé à travers sauvegarde et fusion.

### 3.3 Authentificateur de plateforme

| Plateforme | Fournisseur |
|----------|----------|
| Windows | Fournisseur passkey Windows sur Windows 11 22H2 ou ultérieur : activez le fournisseur passkey Windows dans l'application sous Réglages → Confidentialité, puis activez Zafonyx Local dans Paramètres Windows → Comptes → Passkeys → Options avancées et confirmez avec Windows Hello. Chrome et Edge peuvent créer et utiliser des passkeys ; chaque création ou connexion demande à déverrouiller avec Windows Hello ou le PIN. Windows 10 stocke et synchronise les passkeys sans agir comme fournisseur |
| macOS | Fournisseur de credentials système sur macOS 14 ou ultérieur, activé dans Réglages Système → Général → Remplissage automatique et mots de passe. Safari peut créer de nouvelles passkeys ; Chrome peut utiliser les passkeys déjà enregistrées. Touch ID ou le code d'accès de l'appareil déverrouille une requête |
| iOS / iPadOS | Fournisseur de credentials système sur iOS/iPadOS 17 ou ultérieur, activé dans Réglages → Général → Remplissage automatique et mots de passe. Les navigateurs utilisent la feuille système, où Zafonyx Local peut être choisi. Face ID, Touch ID ou le code d'accès de l'appareil déverrouille une requête |
| Android | Fournisseur de credentials sur Android 14 ou ultérieur ; Zafonyx Local peut être choisi comme fournisseur de credentials pour les applications et Chrome. Les versions Android plus anciennes stockent et synchronisent les passkeys sans agir comme fournisseur |

Aucune intégration d'authentificateur de plateforme n'est revendiquée pour Linux (Planned) ni visionOS. Sous Linux,
les passkeys sont seulement stockées et synchronisées.

**Travail normatif :** WebAuthn Level 2 ou ultérieur, encodage de clés COSE, CBOR, et ES256 sur clés P-256,
avec des bibliothèques maintenues plutôt que des primitives maison. L'enregistrement utilise l'attestation `none` ;
l'attestation packed n'est pas implémentée.

**Flux :**

```
browser / app → OS WebAuthn UI → Zafonyx Local credential provider
  create: validate relying-party identifier → generate a key pair
          → store the encrypted private key → return attestation
  get:    match credential and relying-party identifier
          → require user presence → sign the challenge → return assertion
```

Le geste du SE constitue le contrôle de présence utilisateur. Un authentificateur de plateforme ne doit pas signer silencieusement.

### 3.4 Authentification locale (en grande partie réalisée)

| Méthode | Statut |
|--------|--------|
| PIN application | Fait |
| Biométrie de l'appareil | Fait |
| Clé de sécurité matérielle comme méthode de déverrouillage | Optionnelle, non requise |

### 3.5 Transfert

Les passkeys voyagent dans le même conteneur de sauvegarde scellé que comptes et entrées d'authentificateur — synchronisation
locale, partage unidirectionnel et export fichier les transportent tous — rechiffrées sous la clé de destination. Une
passkey restaurée est associée à son entrée de compte sur l'appareil récepteur.

Un appareil en 2.4.0 ou ultérieur reçoit les passkeys ; une build plus ancienne synchronise quand même mots de passe et
entrées d'authentificateur.

### 3.6 Import et ré-enregistrement guidé

- **Import système :** sur Apple, iOS 26 ou macOS 26 permet d'exporter depuis l'app Mots de passe vers
  Zafonyx Local, mots de passe, codes de vérification et passkeys passant ensemble. Sur
  Android 14 ou ultérieur, import depuis Google Password Manager.
- **Import fichier :** Apple Passwords (appareils Apple seulement), 1Password, Bitwarden, Chrome / Edge et
  LastPass. Mots de passe et codes de vérification arrivent dans une catégorie nommée d'après le vendeur. Un fichier
  d'export n'est pas chiffré et doit être supprimé après import.
- Le ré-enregistrement guidé met des sites en file pour qu'une nouvelle passkey puisse être créée avec Zafonyx Local sélectionné. Il
  ne porte aucun matériel de clé privée ; l'utilisateur crée la nouvelle passkey sur chaque site et supprime
  l'ancienne copie seulement après que la nouvelle est enregistrée.

### 3.7 Daemon local et extension navigateur (non construits)

Un daemon WebAuthn local et une extension navigateur compagnon ont été rejetés comme architecture.
Le fournisseur de credentials du système d'exploitation est le seul chemin passkey ; aucun service WebAuthn en boucle locale ni
extension navigateur n'est Shipped ou Planned.

---

## 4. Décisions et alternatives rejetées

| Décision | Pourquoi |
|----------|-----|
| Authentificateur de plateforme système, pas extension d'abord | Expérience native, pas d'installation par navigateur, présence utilisateur médiée par le SE |
| Clé privée chiffrée sous la clé du coffre | Même modèle au repos que mots de passe et seeds d'authentificateur |
| Signature seulement après un geste du SE | Un authentificateur de plateforme ne doit pas affirmer sans présence utilisateur |
| Magasin passkey séparé avec lien optionnel vers une entrée de compte | Respecte l'invariant un type d'enregistrement par magasin tout en gardant la passkey visible sur son entrée de coffre |
| Les passkeys voyagent via le conteneur scellé existant | Pas de nouveau transport ; rechiffrement par identifiant |
| Fournisseurs de plateforme seulement, pas de pont local | Pas de service en boucle locale ni de maintenance par navigateur ; le fournisseur OS est la frontière de sécurité |
| Attestation `none` | Aucune clé ni certificat d'attestation n'est émis ; une partie de confiance qui exige une attestation est hors périmètre |

Rejetés : un produit uniquement en extension, une clé privée en clair, la signature sans présence utilisateur, un
service cloud de synchronisation passkey séparé, et un daemon WebAuthn local.

---

## 5. Composants

| Responsabilité | Rôle |
|----------------|------|
| Enregistrements passkey | Champs, clés de correspondance, fusion, liste de sauvegarde |
| Intégration magasin chiffré | Nouvel ensemble d'enregistrements, mise à niveau de schéma, rechiffrement à la restauration, fusion par identifiant |
| Moteur WebAuthn | Traitement des challenges, encodage COSE et CBOR, génération de clés ES256, signature d'assertion |
| Fournisseurs de plateforme | Intégration du fournisseur de credentials OS pour Windows, macOS, iOS/iPadOS et Android |
| Import et migration | Import système et depuis fichiers vendeur, file de ré-enregistrement guidé |
| Sauvegarde et transfert | Liste passkey en synchronisation, partage et export ; rechiffrement à la restauration |
| UI | Affichage passkey sur l'entrée de coffre correspondante, écrans d'import et de ré-enregistrement |

---

## 6. Security properties

- [x] Une passkey peut être créée depuis un navigateur ou une application native via l'invite OS, avec l'app comme fournisseur, sur Windows 11 22H2+, macOS 14+, iOS/iPadOS 17+ et Android 14+.
- [x] La clé privée est en ciphertext au repos et en clair seulement pendant la signature.
- [x] Une assertion exige un geste de présence utilisateur ; pas de chemin de signature silencieuse.
- [x] La correspondance partie de confiance et user handle empêche qu'un credential serve à un autre service.
- [x] Le compteur de signature se met à jour après une assertion et survit à sauvegarde et fusion.
- [x] Une passkey fait l'aller-retour via le conteneur de sauvegarde scellé et le transfert local avec rechiffrement.
- [x] Une plateforme sans fournisseur stocke et synchronise les passkeys sans offrir création ni connexion.
- [x] Aucune extension navigateur n'est requise pour le chemin principal.

---

## 7. Risques et lacunes résiduelles

| Risque | Statut |
|------|--------|
| Les API d'authentificateur OS diffèrent par plateforme et exigent l'enregistrement d'un fournisseur | Shipped par plateforme ; l'interface côté app reste étroite |
| Pas d'intégration d'authentificateur de plateforme sous Linux (Planned) ni visionOS | Lacune connue ; l'intégration d'authentificateur de plateforme n'est revendiquée sur ni l'un ni l'autre, et Linux stocke et synchronise seulement les passkeys |
| L'attestation est `none` | Accepté ; une partie de confiance qui exige une attestation n'est pas prise en charge |
| Les passkeys ont une grande valeur et sont difficiles à sauvegarder | Inclues dans la sauvegarde scellée et le transfert dès le départ |
| La signature exige un coffre déverrouillé | Barrière de présence avant signature ; la clé du coffre n'est jamais gardée dans un tampon clair de longue durée |
| Les builds plus anciennes ne reçoivent pas les passkeys lors d'un transfert | Un appareil en 2.4.0 ou ultérieur reçoit les passkeys ; une build plus ancienne synchronise quand même mots de passe et entrées d'authentificateur |
| La couverture navigateur diffère par plateforme | Documentée par plateforme au §3.3 ; Chrome sous macOS utilise les passkeys enregistrées, Safari les crée |

---

## 8. Provenance

Dérivé du comportement Shipped de la version 2.4.0 et de l'historique public des versions. Surfaces d'API plateforme,
identifiants de bundle et emplacements source sont retenus selon le [modèle de divulgation](../documentation-set.md).
