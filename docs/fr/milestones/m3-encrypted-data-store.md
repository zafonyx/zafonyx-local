# M3 — Magasin de données chiffré

| | |
|---|---|
| **Version** | 2.2.8 |
| **Status** | Shipped |
| **Dépend de** | M0, M1 |
| **Débloque** | M4 (cible fusion transactionnelle), M5 / M6 (magasins par enregistrement) |
| **Thème** | Remplacer un coffre document entier par un magasin relationnel chiffré et migration vérifiée |

---

## 1. Objectif

Passer de deux documents chiffrés à un magasin chiffré avec écritures par enregistrement et migration unique vérifiée. Après migration, le magasin est la seule source de vérité et les anciens documents sont supprimés.

Le format secret ne change pas : mots de passe et secrets auth. restent ciphertext authentifié sous la clé coffre. Seul le conteneur change.

---

## 2. Problème

Comptes et authentificateur étaient chacun un document stocké unique.

| Problème | Conséquence |
|---------|-------------|
| Chaque sauvegarde réécrivait tout le coffre | Écriture partielle risquait tout le coffre |
| Pas de transactions | Édition échouée → liens incohérents |
| Deux documents indépendants | Liens compte / entrée / auth. pouvaient diverger |
| Pas de requête par enregistrement | Chargement et recherche matérialisaient tout |
| Pas de contraintes | Titres dupliqués et liens orphelins seulement dans le code app |

Le magasin a aussi sa clé dérivée pour cet usage seul : la clé base ≠ clé coffre.

---

## 3. Conception

### 3.1 Base de données et clés

- Un fichier base chiffrée par appareil.
- Build ne pouvant pas confirmer le chiffrement refuse d'ouvrir plutôt que d'écrire en clair.
- Clé base **pas** la clé coffre ; dérivée pour cet usage seul.
- Dérivation dans la couche clé plateforme si puce disponible, pour ne pas faire entrer la clé coffre dans le runtime app (Linux : en processus une fois livré).

### 3.2 Modèle de données

Un jeu d'enregistrements par type, plus métadonnée version schéma et état migration.

Propriétés :

- Catégories, entrées, authentificateur = enregistrements séparés ; une écriture ne touche que ce qui change.
- Catégorie : identifiant stable ; renommage / réordonnancement sans re-pointer les entrées.
- Titres uniques dans une catégorie, imposés par le magasin.
- Enregistrement auth. : au plus une entrée liée ; renommage / déplacement sans écriture de suivi.
- Suppression entrée : détache auth. sans la supprimer.
- Intégrité référentielle par le magasin.

Définitions colonnes, index, encodage identifiants : retenus.

### 3.3 Couche d'accès

- Toutes lectures/écritures passent par une couche ; aucun écran ou import n'accède au moteur directement.
- Opérations catégorie, entrée, auth. avec invariants ci-dessus.
- Après migration : pas de repli lecture/écriture format pré-2.2.8.

### 3.4 Migration

Migration pré-2.2.8 : **vérifiée, réversible, unique** à l'ouverture du magasin.

1. **Import en une transaction.** Import partiel impossible.
2. **Vérifier avant de faire confiance.** Relecture et comparaison intégrale à la source.
3. **Garder la source jusqu'au succès.** Échec → import annulé, ancien format autoritaire, prochaine ouverture réessaie.

Ancien format supprimé seulement après vérification réussie. Migration incomplète : ancien format conservé, condition signalée.

Étapes de vérification, identifiants, ordre : détail retenu.

### 3.5 Échec et réinitialisation

- Magasin ou clé illisible : écran verrou explique et propose réinitialisation explicite confirmée.
- Réinitialisation initiée par l'utilisateur ; pas d'effacement silencieux ni automatique.
- Magasin corrompu ne crée jamais une clé de remplacement sur données existantes.

---

## 4. Décisions et alternatives rejetées

| Décision | Pourquoi |
|----------|-----|
| Enregistrements normalisés | Écritures ciblées, contraintes magasin, liens transactionnels |
| Identifiants catégorie stables | Renommages sans re-pointer entrées |
| Unicité titre par magasin | Règle impossible à violer depuis tout chemin |
| Lien auth. un-à-un | Renommages / déplacements sans suivi |
| Dérivation par usage | Clé base ≠ clé coffre |
| Dérivation dans couche clé si puce | Clé coffre hors runtime app |
| Import vérifié puis purge | Ancien format autoritaire jusqu'à preuve |
| Dialogue reset explicite | Magasin corrompu ne bloque pas silencieusement |

Rejeté : garder anciens documents en repli lecture ; migrer champs auth. inline hérités.

---

## 5. Composants

| Responsabilité | Rôle |
|---------------|------|
| Service magasin | Ouverture, clés, version schéma, migration, signal reset |
| Dérivation clé | Dérivation usage depuis clé coffre |
| Couche accès | Opérations avec invariants |
| Dialogue reset | Explique coffre illisible, confirme reset |
| UI comptes | Lit/écrit via couche accès |

---

## 6. Security properties

- [x] Premier lancement pré-2.2.8 importe toutes catégories, entrées et auth. dans le magasin chiffré.
- [x] Contenu nouveau magasin = source (compte, titres, ciphertext, liens, ordre).
- [x] Ancien format supprimé seulement après vérification réussie.
- [x] Échec vérification : ancien format autoritaire, pas de perte.
- [x] Magasin non chiffré ne s'ouvre pas.
- [x] Clé base ≠ clé coffre.
- [x] Titres dupliqués rejetés quel que soit le chemin.
- [x] Renommage / déplacement ne casse pas lien auth.
- [x] Magasin illisible → explication et reset explicite, jamais effacement silencieux.

---

## 7. Risques et points ouverts

| Risque | Atténuation |
|------|------------|
| Bug migration perd données | Transaction unique, vérification complète, rollback, source conservée |
| Titres dupliqués ancien format | Plus récent gagne ; collision signalée |
| Couche chiffrement absente | Refus d'ouverture |
| Changement clé base orpheline coffre | Dérivation depuis clé coffre |
| Linux : dérivation en processus | Accepté Planned ; clé coffre brièvement en mémoire |
| Évolution schéma | Version magasin ; mises à niveau additives transactionnelles |

---

## 8. Provenance

Dérivé du comportement Shipped 2.2.8 et historique public. Schémas, clés stockage et code migration retenus sous [modèle de divulgation](../documentation-set.md).