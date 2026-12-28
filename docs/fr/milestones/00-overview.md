# 00 — Vue d'ensemble des jalons

**Produit:** Zafonyx Local
**Ligne de version actuelle:** 2.4.1
**Plateformes:** Windows, macOS, iOS, visionOS, Android (Linux Planned ; web non supporté)
**Modèle:** Local-first. Coffre et clé sur l'appareil ; aucun serveur ne détient l'un ou l'autre.

Voir : [cryptographie](../cryptography.md) pour la hiérarchie de clés,
[modèle de menace](../threat-model.md) pour adversaires et risque résiduel,
[protection des données](../data-protection.md) pour ce qui peut sortir,
[assurance](../assurance.md) pour ce qui est vérifié.

---

## 1. Architecture en un coup d'œil

```
┌───────────────────────────────────────────────────────────────┐
│ Interface utilisateur                                         │
│  écran verrou · comptes · authentificateur · titres           │
│  wallet (Planned) · transfert · réglages                      │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│ Services applicatifs                                          │
│  authentificateur · passkeys · cartes / crypto (Planned)    │
│  magasin chiffré · conteneur sauvegarde · session transfert  │
│  presse-papiers · score sécurité · habilitation achat       │
└───────────────┬───────────────────────────────────────────────┘
                │
┌───────────────▼───────────────────────────────────────────────┐
│ Couche clé coffre — une interface, backends par plateforme   │
│  puce sécurité · trousseau OS · enveloppe PIN application  │
│  enregistrement enveloppe · libération présence · session      │
└───────────────┬───────────────────────────────────────────────┘
                │
        clé coffre (32 octets)
        ├── chiffrement authentifié par secret
        └── dérivation par usage (ex. clé base de données)
```

**Hiérarchie de clés**

```
présence utilisateur (biométrie / geste)   ou   PIN app
        │
        ▼
clé enveloppe matériel ou OS  →  clé coffre enveloppée
        │
        ▼
clé coffre 32 octets
        ├── chiffrement authentifié : mots de passe, secrets auth., sauvegardes
        └── clé dérivée : base chiffrée
```

La clé coffre fait toujours 32 octets et le format ciphertext ne change pas. Chaque jalon change **où la clé repose** et **ce qu'elle protège**.

---

## 2. Dépendances entre jalons

```mermaid
graph LR
  M0[M0 Fondation] --> M1[M1 Coffre sûr]
  M1 --> M2[M2 Racine matérielle de confiance]
  M1 --> M3[M3 Magasin de données chiffré]
  M2 --> M4[M4 Transfert zero-trust]
  M3 --> M4
  M4 --> M5[M5 Wallet : cartes bancaires]
  M5 --> M6[M6 Wallet : cryptomonnaie]
  M2 --> M7[M7 Passkeys]
  M3 --> M7
  M4 --> M7
```

- M2 et M3 sont indépendants mais alimentent M4.
- M4 a besoin de l'enveloppe pour la clé base et de la base transactionnelle pour fusion.
- M7 a été livré en 2.4.0 et s'appuie sur le magasin chiffré et le conteneur scellé, pas sur M5.
- M5 / M6 restent additifs : ne rouvrent pas les décisions M1–M4.

---

## 3. Invariants transversaux

| # | Invariant | Conséquence |
|---|-----------|-------------|
| 1 | Clé coffre ne quitte jamais l'appareil, jamais non enveloppée au repos | Enveloppe sur disque seulement ; clé live en session native protégée |
| 2 | Secrets = octets, pas chaînes | Tampons effaçables, un propriétaire ; ciphertext peut être texte |
| 3 | Un propriétaire par tampon secret | Emprunt autorisé, effacement par propriétaire |
| 4 | Pas de secret dans journaux, plantages, diagnostic | Jetons, PIN, mots de passe, seeds, codes appariement exclus |
| 5 | Confidentialité contenu et métadonnées | Catégories, titres, notes, comptes scellés en sauvegarde / transfert |
| 6 | Pas de rétrogradation silencieuse | Pairs anciens refusés |
| 7 | Un schéma par type d'enregistrement | Comptes, auth., passkeys, cartes et sauvegardes crypto : magasins et clés sauvegarde séparés |
| 8 | Local-first | Pas de relais cloud, pas de clé serveur, pas de compte requis |
| 9 | PIN verrou appareil = identifiant appareil | Jamais transmis, jamais clé transfert, jamais en clair si matériel scelle |
| 10 | Présence requise pour libérer la clé | Processus arrière-plan ne peut pas déballer en lisant un fichier |

---

## 4. Modèle de menace

La colonne protection décrit la version actuelle. Si une menace n'était que partiellement couverte avant, le jalon qui l'a fermée est nommé.

| Menace | Protection |
|--------|------------|
| Disque volé ou dossier app-data copié | Enveloppe matérielle ; copie inutilisable sur plateforme matérielle (M2) |
| Malware même utilisateur | Déballage exige geste ou PIN matériel (M2) |
| Dump processus | Session native protégée et tampons effaçables (M1, M2) |
| Observateur LAN appariement / transfert | Poignée post-quantique ; corps scellés ; jeton jamais transmis (M4) |
| Fichier sauvegarde volé | Document entier scellé phrase ; pas de métadonnées claires (M4) |
| Pair imposant échange faible | Version protocole ; refus pairs anciens (M4) |
| Force brute hors ligne PIN app | Compteur matériel ou enveloppe coûteuse (M2) |
| Type optionnel dans données compte | Un magasin par type ; le magasin comptes ne détient jamais carte, seed ou passkey (M7 Shipped ; M5–M6 Planned) |
| Usage passkey silencieux | Geste plateforme pour chaque assertion (M7) |

**Risque résiduel accepté :** processus même utilisateur observant l'app pendant une opération crypto. Voir [open-questions.md](../open-questions.md) §4.

---

## 5. Pile technologique

| Couche | Choix | Notes |
|-------|--------|-------|
| UI | Flutter / Dart | 13 locales |
| Chiffrement coffre | AES-256-GCM | Par secret |
| Base | SQLCipher | Magasin relationnel chiffré |
| KDF phrase | Argon2id | Memory-hard ; paramètres dans conteneur |
| KEM post-quantique | ML-KEM-768 | Éphémère par session transfert |
| Garde clé | Trousseau OS ou puce | Après présence ; M2 |
| Codes usage unique | RFC 6238 | Algorithmes, chiffres, périodes |
| Scan | QR | Appariement et import auth. |
| Déverrouillage | Achat intégré | Achat unique |
| Plantages | Service tiers optionnel, opt-out | Pas coffre, secrets, presse-papiers |

---

## 6. Calendrier de versions

| Version | Jalon | Status | Titre |
|---------|-----------|--------|----------|
| 2.0 – 2.1 | M0 | Shipped | Coque app, coffre local, déverrouillage boutique |
| 2.2.0 | M1 | Shipped | Authentificateur intégré |
| 2.2.2 | M1 | Shipped | Secrets octets, presse-papiers, stabilité |
| 2.2.6 | M1 | Shipped | Renommage produit |
| 2.2.7 | M2 | Shipped | Garde clé puce, présence |
| 2.2.8 | M3 | Shipped | Base relationnelle chiffrée |
| 2.3.0 | M4 | Shipped | Sauvegarde scellée, partage unidirectionnel, appariement PQ |
| 2.4.0 | M7 | Shipped | Stockage passkeys, authentificateur plateforme, import, synchronisation |
| 2.5.0 | M5, M6 | Planned | Account / Wallet / Securities, cartes bancaires et sauvegardes crypto |

---

## 7. Ce que chaque jalon débloque

| Jalon | Résultat utilisateur | Résultat architectural |
|-----------|----------------------|-----------------------|
| M0 | Gestionnaire local cinq plateformes | Catégories/entrées, chiffrement par secret, verrou |
| M1 | Codes auth. dans l'app ; copie plus sûre | Magasin auth. séparé ; secrets en octets |
| M2 | Déverrouillage geste ; clé scellée puce | Couche garde ; enveloppe ; session protégée |
| M3 | Coffre transactionnel ; reset explicite | Magasin relationnel ; migration vérifiée |
| M4 | Sauvegarde phrase ; partage unidirectionnel ; LAN | Conteneur scellé ; session transfert |
| M5 | Cartes section Wallet | Magasins par type ; clés sauvegarde additives |
| M6 | Records crypto Wallet | Schéma stockage seul |
| M7 | Passkeys sans extension navigateur | Authentificateur plateforme |

---

## 8. Non-objectifs tous jalons

- Sync cloud, coffre serveur, récupération assistée serveur.
- Rotation format chiffrement coffre ou clé coffre comme fonctionnalité.
- Cartes, crypto, passkeys dans magasin comptes.
- Vaincre processus compromis en direct (injection pendant crypto).
- Transfert Bluetooth, relais cloud, partage multi-récepteur.
- Récupérer phrase sauvegarde oubliée.
- Publier identifiants implémentation, schémas, formats fil ici.

---

## 9. Comment ajouter ou modifier un document jalon

1. **Aperçu** — version, Status, dépendances, déblocage.
2. **Objectif** — propriété établie.
3. **Problème** — ce que l'état précédent ne garantissait pas.
4. **Conception** — modèle et garanties, niveau capacité.
5. **Décisions et alternatives rejetées.**
6. **Composants** — responsabilités, pas structure code.
7. **Security properties** — vérifiables de l'extérieur, cas négatifs.
8. **Risques** — exposition résiduelle et points ouverts.
9. **Provenance** — une ligne, comportement Shipped, pas artefacts internes.

Avant d'ajouter du détail, appliquer le [modèle de divulgation](../documentation-set.md). Test :

- *Quoi* garanti ou *comment* construit ? Seul le premier ici.
- Aide à viser une build ? Généraliser au niveau capacité.
- Artefact interne ou personne ? Retirer.
- Paramètre, schéma, nom de clé, champ fil ? Retirer.