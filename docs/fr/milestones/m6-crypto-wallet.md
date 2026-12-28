# M6 — Wallet : cryptomonnaie

| | |
|---|---|
| **Version** | 2.5.0 |
| **Status** | Planned — forme d'enregistrement fixée en conception Wallet pour ne pas être rouverte |
| **Dépend de** | M5 (page Wallet, magasin par type) |
| **Débloque** | — |
| **Thème** | Stocker sauvegardes crypto sans devenir un wallet crypto |

---

## 1. Objectif

Conserver matériel de récupération wallet crypto dans le coffre local, type d'enregistrement dédié :

- Réseaux (Bitcoin, Ethereum, BNB chain, Tron, Solana, XRP, Litecoin, Dogecoin, autre).
- Champs publics lisibles sans révélation ; secrets (mots récupération, passphrase, clé privée, xpub) chiffrés.
- Aucune interaction chaîne : pas solde, envoi, réseau, dérivation.

Stockage et récupération lisible, pas remplacement d'une app wallet.

---

## 2. Problème

Ni compte ni carte : phrase seed, réseaux multiples, champs publics vs secrets. M5 a rejeté liste wallet mixte pour les mêmes raisons que cartes.

---

## 3. Conception

### 3.1 Type d'enregistrement

Liste plate propre, clé sauvegarde propre, fusion après cartes ; une build antérieure à 2.5.0 ignore la liste crypto, une build 2.5.0 la fusionne, une liste vide est omise.

### 3.2 Champs

Identifiant, réseau, actif, libellé, e-mail, adresse, mémo, chemin dérivation, horodatage ; secrets : mots récupération, passphrase, clé privée, xpub — **ciphertext**. Au moins un secret requis.

### 3.3 Réseaux

Table par réseau du matériel typique ; forme adresse = avertissement non bloquant ; BNB = chaîne BNB, pas login exchange (reste comptes).

### 3.4 Chiffrement

Même service que mots de passe/cartes ; pas de log secrets ; restauration tout-ou-rien par liste.

### 3.5 Interface Wallet

Section crypto sur page Wallet ; éditeur par réseau ; masquage champs secrets.

---

## 4. Décisions et alternatives rejetées

Magasin séparé ; pas stockage actif chaîne.

---

## 5. Composants

Service records crypto, UI Wallet, sauvegarde.

---

## 6. Security properties

- [ ] Secrets crypto ciphertext ; adresse visible sans révélation secrets.
- [ ] (Planned)

---

## 7. Risques et points ouverts

Utilisateur confond stockage et wallet actif — libellés UI.

---

## 8. Provenance

Résume le périmètre Planned 2.5.0, aux côtés des cartes bancaires dans la même version Wallet. Clés de stockage et emplacements source retenus sous [modèle de divulgation](../documentation-set.md).