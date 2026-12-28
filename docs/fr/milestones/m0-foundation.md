# M0 — Fondation et enveloppe produit

| | |
|---|---|
| **Versions** | 2.0 – 2.1 |
| **Status** | Shipped |
| **Dépend de** | — |
| **Débloque** | M1, M2, M3 |
| **Thème** | Coffre local-first multiplateforme avec déverrouillage boutique unique |

---

## 1. Objectif

Livrer un coffre local utilisable sur Windows, macOS, iOS et Android : coffre local, secrets chiffrés au repos, déverrouillage payant en achat unique boutique, pas d'abonnement ni de compte.

M0 est la base que les jalons suivants durcissent. Plusieurs raccourcis M0 motivent M1–M4.

---

## 2. Problème

Il fallait une coque fonctionnelle avant de justifier une architecture de sécurité :

- Quatre plateformes aux règles d’entrée, d’empaquetage et de boutique différentes.
- Un coffre sans système de compte : installation et usage directs, sans connexion ni profil distant.
- Déverrouillage payant hors ligne, survivant à la réinstallation sans serveur de licence.
- Modèle de données simple : catégories d'entrées de connexion.

---

## 3. Conception

### 3.1 Enveloppe applicative

- Une base Flutter, navigation partagée.
- Bureau : fermeture vers barre système, menu (afficher, recherche rapide, lancement au démarrage, quitter), raccourci recherche globale.
- Lancement optionnel à la connexion OS.
- Mobile : navigation basse ; bureau : barre latérale, mêmes destinations.
- Interface localisée ; 13 langues.

### 3.2 Modèle de données coffre

Carte nom de catégorie → liste ordonnée d'entrées, un seul document persisté.

Une entrée : titre, mot de passe, note optionnelle, dernière mise à jour. Seul le mot de passe est ciphertext ; titre et note = métadonnées confidentielles. Titre unique dans la catégorie, longueur bornée.

- Ordre des catégories = ordre des clés ; entrées les plus récentes d'abord.
- Première installation : deux catégories d'exemple.

### 3.3 Cryptographie et stockage de clé

- Clé coffre 32 octets générée au premier usage.
- Chaque mot de passe : chiffrement authentifié, nonce aléatoire.
- Clé protégée par stockage sécurisé plateforme ; enveloppe matérielle et présence arrivent en M2.

### 3.4 Jeu de fonctionnalités

| Domaine | Comportement |
|------|-----------|
| Coffre | Catégories, entrées de connexion, ajout / édition / suppression, déplacement, titres uniques |
| Générateur | Longueur et jeux de caractères, indicateur de force, copie |
| Sécurité | Score + listes faible / réutilisé / ancien, accès à l'entrée |
| Recherche | Correspondance multi-termes, guillemets |
| Sauvegarde | Export JSON, fusion par date de mise à jour |
| Verrou | Écran PIN, biométrie optionnelle, auto-verrouillage, verrou manuel |
| Système de compte | Aucun : le coffre s'ouvre directement, sans connexion ni profil distant |
| Réglages | Langue, thème, réglages du presse-papiers, gestion des données |
| Profil | Informations d'usage locales et restauration d'achat ; pas de connexion de compte |

### 3.5 Déverrouillage payant

- Achat non consommable unique : via les boutiques de plateforme, ou directement pour la build monoposte.
- Restauration supportée, usage hors ligne après habilitation vérifiée.

### 3.6 Empaquetage

- Builds bureau et mobile depuis un pipeline partagé.
- Distribution boutique native et, si applicable, téléchargement éditeur.
- Métadonnées et pages politique par plateforme.

---

## 4. Décisions qui survivent à M0

1. **Coffre local uniquement.** Aucun serveur ne stocke coffre ou clé.
2. **Modèle catégorie → entrée.** Toujours le magasin d'entrées de connexion (comptes) ; les types d'entrées du coffre ajoutés en 2.3.8 partagent le magasin avec leurs propres champs, et les autres types d'enregistrement ont leurs propres magasins.
3. **Chiffrement authentifié par secret.** Primitive inchangée ensuite.
4. **Déverrouillage boutique unique.** Machine d'état habilitation durcie seulement.
5. **Pas de système de compte.** Le coffre s'ouvre directement, sans connexion, connexion sociale ni profil distant.
6. **Titre unique par catégorie.** Toujours imposé par la base chiffrée en M3.
7. **13 langues.** Chaque fonctionnalité ajoute des chaînes partout.

---

## 5. Limitations ayant forcé les jalons suivants

| Limitation | Fermée par |
|------------|-----------|
| Clé protégée seulement par stockage sécurisé OS | M2 — enveloppe matériel / OS + geste |
| Mots de passe en texte immuable non effaçable | M1 — tampons effaçables, saisie protégée |
| Presse-papiers conservait les secrets indéfiniment | M1 — auto-effacement |
| Coffre entier réécrit comme un document | M3 — magasin relationnel chiffré |
| Sauvegarde sous barre confidentialité pour fichier sortant | M4 — conteneur scellé |
| Transfert sous barre zero-trust sur réseau non fiable | M4 — session post-quantique authentifiée |
| Pas d'authentificateur, wallet, passkeys | M1, M5 / M6, M7 |

Chaque jalon suivant enlève une faiblesse M0 concrète.

---

## 6. Composants

| Responsabilité | Rôle |
|---------------|------|
| Enveloppe app | Navigation, locale, tâches démarrage, intégration bureau |
| UI coffre | Liste catégories, éditeur, lignes, recherche |
| Service cryptographique | Accès clé coffre, chiffrement par secret |
| Service verrou | Vérification PIN, état verrouillage |
| Score sécurité | Lit le magasin comptes seulement |
| Services achat | Achat intégré et habilitation |
| Localisation | Catalogues de chaînes toutes langues |

---

## 7. Security properties

- [x] Catégories et entrées, édition, déplacement entre catégories.
- [x] Mots de passe ciphertext au repos, déchiffrement à la révélation seulement.
- [x] Verrouillage à la demande et après inactivité configurée.
- [x] Comportement identique sur les quatre plateformes Shipped.
- [x] Achat boutique déverrouille les surfaces payantes, restaurable.
- [x] Pas de compte requis pour l'invité.
- [x] Toutes chaînes visibles dans les langues supportées.

Propriétés M0 historiques : comportement Shipped, pas nouveau plan de test.

---

## 8. Risques reportés vers M1

- Clé aussi sûre que le fichier stockage sécurisé (M2).
- Secrets en texte immuable (M1).
- Réécritures document entier → écritures partielles (M3).
- Chemin sauvegarde = trou confidentialité (M4).
- Habilitation vérifiée auprès de la boutique plateforme, ou pour la build monoposte auprès du point de terminaison d'habilitation du vendeur. Accepté : pas de service de licence devant le coffre, donc le produit vend de la commodité plutôt qu'un abonnement.

---

## 9. Provenance

Dérivé du comportement Shipped 2.0–2.1 et de l'historique public. Identifiants d'implémentation retenus selon le [modèle de divulgation](../documentation-set.md).