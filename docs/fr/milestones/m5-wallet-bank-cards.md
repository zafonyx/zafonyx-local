# M5 — Wallet : cartes bancaires

| | |
|---|---|
| **Release** | 2.4.0 |
| **Status** | Planned — conception complète, implémentation non démarrée |
| **Depends on** | M3 (stockage par enregistrement), M4 (modèle clé sauvegarde) |
| **Unlocks** | M6 (records crypto sur la même page) |
| **Theme** | Séparer le coffre par type d'enregistrement au lieu d'ajouter des « kinds » aux comptes |

---

## 1. Objectif

Donner aux cartes leur section, type, magasin et clé sauvegarde, en gardant le magasin comptes réservé aux comptes. Fusionner générateur et analyse sécurité en une page **Securities**.

Une carte n'est pas un compte (numéro, titulaire, expiration, CVV, PIN) ; la mettre sur une ligne compte fausse chargement, recherche, score et fusion.

---

## 2. Problème

Coffre = carte catégories de connexions. Ajouter cartes imposerait kind + colonnes carte partout. Trois approches :

| Approche | Verdict |
|----------|---------|
| **A — kinds dans magasin comptes** | Rejet. Tout devient kind-aware ; numéros à côté mots de passe |
| **B — liste wallet partagée + type** | Rejet. Deux schémas, échecs import liés, releases tolèrent lignes non éditables |
| **C — un magasin par type** | Choix. Comptes, auth., cartes, crypto : schéma et clé sauvegarde chacun |

C prolonge le magasin auth. existant.

---

## 3. Conception

### 3.1 Navigation and information architecture

Account (ex-Vault), Wallet (cartes 2.4.0), Securities (générateur + santé), Auth. (bureau barre latérale), Transfer, Settings, Profile. Barre mobile : Account, Wallet, Securities, Transfer, Settings.

### 3.2 Account store unchanged

Carte catégories connexions inchangée : pas de kind, pas de champs carte/crypto sur compte. Score sécurité et compteur mots de passe = magasin comptes seulement. Identifiant stable compte hors périmètre 2.4.0.

### 3.3 Bank card records

Liste plate cartes : libellé, titulaire, marque, numéro, quatre derniers, expiration, CVV, PIN optionnels, notes. **Numéro, CVV, PIN = ciphertext** ; reste = métadonnées confidentielles. Validation longueurs ; checksum avertissement. Copie via presse-papiers service. Pas de lien auth. ni scan émetteur.

### 3.4 Encryption

Même clé coffre et service chiffrement que mots de passe ; effacement après usage ; échec restauration = échec liste, pas écriture partielle.

### 3.5 Backup and transfer

Liste cartes optionnelle dans charge sauvegarde ; clé propre ; fusion après comptes et auth. ; ignore sur builds antérieures.

---

## 4. Décisions et alternatives rejetées

Magasin séparé (C), pas kind (A), pas liste mixte (B).

---

## 5. Components

UI Account, Wallet cartes, Securities, service cartes, intégration sauvegarde.

---

## 6. Security properties

- [ ] Cartes absentes du magasin comptes ; score inchangé par cartes.
- [ ] Numéro, CVV, PIN ciphertext ; métadonnées confidentielles.
- [ ] Restauration rechiffre ou échoue entièrement par liste.
- [ ] (Planned jusqu'à release)

---

## 7. Risks and open items

UX Wallet nouvelle ; pas d'identifiant stable compte pour liens cartes (Q5 open questions).

---

## 8. Provenance

Conception Planned 2.4.0 ; dépend M3/M4. Schémas retenus sous [modèle de divulgation](../documentation-set.md).