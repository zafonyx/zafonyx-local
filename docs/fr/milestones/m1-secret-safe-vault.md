# M1 — Coffre sûr pour secrets

| | |
|---|---|
| **Versions** | 2.2.0 – 2.2.7 |
| **Status** | Shipped |
| **Dépend de** | M0 |
| **Débloque** | M2, M3 |
| **Thème** | Ne plus traiter les secrets en clair comme texte immuable ; authentificateur intégré |

---

## 1. Objectif

Rendre la manipulation des secrets défendable avant garde matérielle :

- Mot de passe ou PIN déchiffré dans tampon d'octets effaçable, pas chaîne immuable.
- Secrets copiés ne restent pas indéfiniment au presse-papiers.
- Seeds auth. protégés comme mots de passe, liables aux comptes.
- Nom produit sûr à publier.

M1 ne change pas où repose la clé coffre (M2).

---

## 2. Problème

M0 gardait mots de passe en texte immuable (non effaçable, survie GC et dumps). Trois écarts : saisie via widgets texte, presse-papiers permanent, pas de codes TOTP dans l'app.

---

## 3. Conception

### 3.1 Authentificateur intégré

Modèle enregistrement : identifiant, libellé, émetteur, secret chiffré, algorithme/chiffres/période (import fidèle), lien entrée optionnel, horodatage. Magasin auth. séparé ; lien bidirectionnel maintenu.

Import : génération, collage, URI provisioning, QR mobile, image bureau, import bulk format connu avec revue, déduplication, compteurs ignorés avec avis.

Navigation : destination bureau ; mobile depuis Securities et générateur.

### 3.2 Gestion des secrets uniquement en octets

- Tampon effaçable, un propriétaire, zéro conversion chaîne immuable dans le flux coffre.
- PIN : pavé dédié, chiffres en tampon, vérification sur octets.
- Mot de passe : champ sécurisé, collage, effacement après sauvegarde.
- Rejeté : mémoire hors tas (couverture mobile seulement).

### 3.3 Hygiène du presse-papiers

- Un service presse-papiers ; option écraser puis effacer ; purge historique OS si possible.

### 3.4 Durcissement écran et diagnostic

- Bloc capture écran où permis ; builds release refusent de démarrer sous débogueur, contrôle avant ouverture du coffre ; plantages sans coffre ni presse-papiers.

### 3.5 Travail qualité version

- Auto-démarrage ; support intégré ; **2.2.6** renommage produit, identité package préservée.
- **2.3.3 — contrôles du presse-papiers.** La livraison armée protège la copie automatique sous Windows sans
  écrire le presse-papiers ; les durées de vie du presse-papiers sont bornées par type de copie, et un interrupteur
  de désactivation du presse-papiers arrête la copie ; la recherche rapide apprend quels types d'entrées et identifiants masquer.

---

## 4. Décisions et alternatives rejetées

| Décision | Pourquoi |
|----------|-----|
| Enregistrements auth. séparés | Secret sans entrée ; référence non secrète sur compte |
| Paramètres import honorés | Codes identiques à l'app source |
| Pas nouvel onglet mobile | Liens depuis Securities suffisent |
| Octets seulement, pas hors tas | Off-heap incomplet bureau |
| Presse-papiers écraser puis effacer | Effacement seul laisse gestionnaires |

---

## 5. Composants

Auth., génération codes, QR, UI auth., tampons sécurisés, saisie protégée, verrou, presse-papiers, navigation.

---

## 6. Security properties

- [x] Génération, import, QR, bulk avec revue et rejet doublons/compteurs.
- [x] Codes importés = source pour algo/chiffres/période non défaut.
- [x] Secrets auth. ciphertext au repos ; codes en mémoire ou presse-papiers seulement.
- [x] Lien compte ↔ auth. ; copie code depuis entrée liée.
- [x] Jamais chaîne immuable pour secret déchiffré dans flux coffre.
- [x] Auto-effacement presse-papiers ; mise à jour in-place après renommage.

---

## 7. Risques et lacunes résiduelles

IME texte bref, collage, gestionnaires OS hors app acceptés. Tampons effaçables pas hors tas accepté. Document unique auth. fermé en M3 ; clé lisible même utilisateur fermée en M2.

---

## 8. Provenance

Dérivé du comportement Shipped 2.2.0–2.2.7, travail saisie et presse-papiers. Identifiants retenus sous [modèle de divulgation](../documentation-set.md).