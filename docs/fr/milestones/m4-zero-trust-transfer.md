# M4 — Transfert zero-trust

| | |
|---|---|
| **Version** | 2.3.0 |
| **Status** | Shipped |
| **Dépend de** | M2 (clé enveloppée), M3 (cible fusion) |
| **Débloque** | M5 / M6 (extension clés sauvegarde), M7 (motifs session) |
| **Thème** | Un conteneur sauvegarde scellé et session transfert authentifiée post-quantique |

---

## 1. Objectif

- Fichier sauvegarde volé : pas de mots de passe, métadonnées ni clé coffre.
- Sauvegarde fichier, partage unidirectionnel et LAN : un conteneur scellé.
- Requêtes et réponses authentifiées et chiffrées ; observateur passif voit surtout tailles et timing.
- PIN verrou appareil ne quitte jamais l'appareil.
- Pair ancien refusé, pas de protocole plus faible.

M4 unifie trois anciens chemins — sauvegarde, partage unidirectionnel, LAN — sous une conception et une barre unique.

---

## 2. Problème

Avant 2.3.0 les trois chemins ne partageaient pas la conception ni la barre. Quatre écarts :

| Écart | Inacceptable car |
|-----|-------------------------|
| Métadonnées hors ciphertext | Lecture catégories et titres depuis fichier |
| Clé conteneur sur secret sans entropie suffisante | Fichier sortant doit résister hors ligne |
| Plan de contrôle pas entièrement scellé | Observateur LAN apprend trop |
| Identifiant appareil réutilisé comme identifiant transfert | Partage ne doit pas demander PIN verrou appareil |

Anciens chemins retirés ; pairs anciens refusés.

---

## 3. Conception

### 3.1 Conteneur de sauvegarde scellé

Un format pour fichier et LAN : en-tête versionné + ciphertext authentifié sur tout le document. En-tête : version, paramètres KDF, clé contenu enveloppée — rien sur la charge utile.

Contenu : comptes (catégories, titres, descriptions, horodatages, liens auth.), enregistrements auth., listes types futurs.

Chaque secret reste scellé sous **clé contenu** aléatoire par sauvegarde ; clé usage unique, effacée après.

**Hiérarchie**

```
phrase secrète  --KDF memory-hard-->  clé enveloppe
                                        │
                                        ▼
                                 déballage clé contenu  ──►  document
```

- Clé enveloppe jamais écrite.
- Phrase fichier : choix utilisateur, longueur minimale ; pas de récupération.
- LAN : jeton + PIN session ; PIN seul n'ouvre pas charge utile capturée.
- En-tête authentifié intégralement.
- Paramètres KDF bornés avant exécution.
- Mauvaise phrase et corruption indistinguables côté chiffrement.
- Formats antérieurs refusés.

### 3.2 Discipline tampons

- Ciphertext → tampon effaçable → re-scellage → effacement immédiat.
- Pas de texte immuable en sauvegarde / restauration.
- Propriétaire unique de la clé contenu après ouverture.

### 3.3 Partage unidirectionnel

- Émetteur choisit catégories ; code appariement limité dans le temps + PIN session neuf.
- PIN affiché à l'écran émetteur, pas dans le code.
- Récepteur prouve PIN, récupère conteneur, fusionne ; n'envoie rien.
- Charge : catégories choisies et auth. liés aux entrées dedans.
- Unidirectionnel imposé émetteur : écriture refusée toute la session.
- Livraison unique ; échecs PIN répétés ferment la fenêtre.
- Jamais le PIN verrou appareil.

### 3.4 Session de transfert authentifiée

Mêmes rôles et établissement pour sync et partage : clé publique ML-KEM éphémère, preuve jeton + PIN, clés par direction, corps scellés.

**Security properties:**

- Jeton haute entropie, jamais transmis.
- PIN faible entropie, pas dans clés session.
- Matériel échange éphémère ; rejeu refusé.
- Session courte, clés détruites à la fin.
- Rejets identiques pour mauvais jeton ou PIN.
- Récepteur refuse session sans identifiant verrou local.
- Version protocole explicite ; pas de repli ; endpoint retiré refusé.

### 3.5 Interface utilisateur

- Deux modes sync et partage derrière porte payante.
- PIN session sous code appariement.
- Arrêt publicité à session établie, sortie page ou changement mode.
- Partage : catégorie sélectionnée, compte à rebours.
- Résultat : contenu transféré, pas taille coffre local.
- Scan sync accepte aussi code partage.

---

## 4. Décisions et alternatives rejetées

| Décision | Pourquoi |
|----------|-----|
| Un conteneur fichier et transfert | Une implémentation, un format à auditer |
| KDF memory-hard + phrase fichier | Secret numérique insuffisant hors ligne |
| Jeton + PIN session | Entropie dans jeton, pas saisie phrase |
| Clé contenu aléatoire par sauvegarde | Forme ciphertext par enregistrement |
| ML-KEM-768 | Post-quantique, bibliothèques cibles |
| PIN prouvé à l'appariement, pas matériel clé | PIN faible ne doit pas affaiblir session |
| PIN session par partage à l'écran émetteur | Remplace PIN verrou réutilisable |
| Appariement et livraison uniques | Fenêtre d'exposition limitée |
| Écriture refusée toute session partage | Unidirectionnel côté émetteur |
| Pas de rétrogradation | Évite forcer échange retiré |
| Formats conteneur retirés refusés | Ne pas garder chemin faible |

Rejeté : dériver clé conteneur des clés session (autre conception requise).

---

## 5. Composants

| Responsabilité | Rôle |
|----------------|------|
| Service conteneur | Sceller, ouvrir, valider paramètres, authentifier en-tête |
| Constructeur charge | Re-sceller depuis clé coffre vers clé contenu et retour |
| Dialogues phrase | Export sauvegarde / restauration |
| Service transfert | Annonce, durée session, unidirectionnel |
| Couche session | Échange éphémère, preuve appariement, scellement par direction |
| Service fusion | Ouvrir, rechiffrer localement, résumé |
| UI transfert | Sync, partage, scan, progression |

---

## 6. Security properties

**Conteneur**

- [x] Ouverture inter-appareils avec phrase seulement ; rejet altération.
- [x] En-tête sans métadonnées charge utile en clair.
- [x] Secrets en ciphertext dans le document.
- [x] Paramètres coût bornés avant travail coûteux.
- [x] Formats retirés et entrées malformées refusés.

**Restauration et transfert**

- [x] Charge utile : jeton **et** PIN session.
- [x] Mauvais jeton et mauvais PIN : échec identique observable.
- [x] Catégories, titres, secrets absents des corps requête/réponse.
- [x] Secrets restaurés rechiffrés sous clé destination.
- [x] Pair sans version actuelle refusé avant connexion.

**Partage**

- [x] PIN session par partage ; PIN verrou appareil non accepté.
- [x] Échecs PIN répétés ferment fenêtre.
- [x] Récepteur ne peut pas écrire coffre émetteur.
- [x] Charge = catégories choisies + auth. liés.
- [x] Livraison unique après fetch réussi.

---

## 7. Risques et lacunes résiduelles

| Risque | Status |
|------|--------|
| Hôte réseau occupe fenêtre appariement | Gêne disponibilité acceptée |
| Entropie phrase = limite sauvegardes fichier | Longueur minimale seulement |
| Phrase perdue irrécupérable | Par conception |
| Clair bref en mémoire à la sauvegarde | Inévitable ; tampon effacé |
| Un conteneur = un rayon d'effet | Accepté |
| Coût KDF sur anciens téléphones | Paramètres dimensionnés appareils milieu de gamme |
| Sync et partage partagent session | Propriétés couvrent les deux |

---

## 8. Provenance

Dérivé du comportement Shipped 2.3.0 et historique public. Dispositions fil, noms champs, chemins, codes état retenus sous [modèle de divulgation](../documentation-set.md).