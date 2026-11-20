# Protection des données

Ce que Zafonyx Local stocke, où, ce qui peut quitter l'appareil, et quels tiers
sont impliqués. Pour un DPO ou un juriste évaluant un produit local-first, pas un service cloud.

| | |
|---|---|
| **Document status** | Public |
| **S'applique à** | 2.0 à 2.3.0 (Shipped) ; éléments Planned indiqués |
| **Identifiants de revendication** | `DAT-nn` |
| **Point clé** | Aucun service ne stocke les données client : la plupart des questions fournisseur = « non applicable » |

Ce document décrit la conception prévue du traitement des données. Ce n'est pas un avis juridique ;
l'absence de certification est dite clairement — voir [assurance](assurance.md).

---

## 1. Position structurelle

**`DAT-01`** Le produit n'exploite aucun serveur stockant coffre, secrets ou données de compte.
Pas de sync cloud, pas de clé serveur, pas d'escrow ni sauvegarde distante. L'organisation
derrière Zafonyx Local ne détient, ne traite ni n'accède au coffre client,
et ne peut pas le produire sur demande — y compris de nous vers un client ou inversement.

Trois conséquences, réponse à une large part des questionnaires fournisseur :

1. Pas de sous-traitant sur le contenu du coffre : rien n'est transmis.
2. Pas de transfert transfrontalier des données coffre : pas de transfert.
3. Pas de durée de rétention serveur : pas de copie serveur. La rétention est ce que l'utilisateur garde sur son appareil.

**`DAT-02`** L'organisation n'est ni responsable de traitement ni sous-traitant du contenu du coffre. L'utilisateur détient ses données ; la clé ne quitte jamais son appareil.

---

## 2. Inventaire des données

| Données | Sur appareil | Chiffré | Peut quitter l'appareil |
|------|------------------|-----------|----------------------|
| Mots de passe, seeds TOTP, secrets cartes, matériel récupération crypto | Oui | Oui, par enregistrement | Seulement dans conteneur scellé créé ou envoyé par l'utilisateur |
| Catégories, titres, notes | Oui | Métadonnées confidentielles, pas chiffrement individuel au repos | Seulement dans conteneur scellé |
| Clé de coffre | Non — mémoire après présence | n/a | Jamais |
| Enregistrement d'enveloppe | Oui | Contient seulement la clé enveloppée | Jamais |
| PIN application | Pas de copie lisible | Scellé matériel si disponible | Jamais |
| Phrase secrète sauvegarde | Non | Jamais stockée | Jamais |
| Jeton d'appariement | Affiché, non stocké | n/a | Jamais transmis |
| Habilitation achat | Détenue par boutique plateforme | n/a | Seulement vers la boutique émettrice |
| Données plantage / diagnostic | Activé par défaut ; opt-out Réglages | Pas de données coffre | Oui, vers fournisseur plantages si activé |
| Analytique d'usage | **Aucune collecte** | n/a | n/a |

**`DAT-03`** Aucune analytique produit. Pas de SDK analytique, pas de suivi comportement, pas d'identifiant publicitaire.

**`DAT-04`** Rapports de plantage optionnels, activés par défaut, désactivables dans Réglages.
Excluent coffre, mots de passe, presse-papiers, PIN, seeds et métadonnées. Charge utile limitée à la reproduction d'un plantage.

---

## 3. Chemins de sortie

Quatre chemins : actions utilisateur, plantages (opt-out Réglages), ou achats imposés par la plateforme. Rien d'autre ne quitte l'appareil.

| Chemin | Déclencheur | Contenu | Protection |
|------|---------|---------|------------|
| Export fichier sauvegarde | Action utilisateur | Conteneur scellé entier | Scellé sous clé dérivée phrase ; pas de métadonnées en clair |
| Transfert LAN ou partage unidirectionnel | Action utilisateur, par session | Catégories et secrets sélectionnés | Session post-quantique authentifiée ; livraison unique ; unidirectionnel côté émetteur |
| Achat plateforme | Action utilisateur | Transaction boutique | Entièrement sous conditions de la boutique |
| Rapport plantage | Défaut on ; opt-out | Pile et environnement, pas coffre | Seul tiers recevant quoi que ce soit |

**`DAT-05`** Le PIN de verrouillage appareil n'est jamais transmis, jamais identifiant de transfert, jamais stocké lisiblement. Le partage utilise un PIN de session affiché sur l'appareil émetteur.

**`DAT-06`** Un fichier sauvegarde est sous contrôle utilisateur dès écriture. Stockage, lecteurs et durée = décisions utilisateur. Une phrase faible affaiblit le conteneur quel que soit le KDF.

---

## 4. Tiers

| Partie | Rôle | Données reçues |
|-------|------|---------------|
| Apple App Store, Google Play, Microsoft Store | Achat unique et restauration | Transaction et habilitation, comme toute app payante |
| Fournisseur plantages optionnel | Plantages tant que reporting activé | Données techniques, jamais coffre |
| Connexion sociale optionnelle (Google, Apple) | Si choisie pour la surface profil | Fait de connexion et profil de base partagé |

**`DAT-07`** Connexion sociale optionnelle, surface compte/profil seulement. Coffre pleinement utilisable en invité ; aucune fonction coffre ne dépend d'un compte connecté.

**`DAT-08`** Aucun autre tiers. Pas d'analytique, publicité, courtier de données, ni sous-traitant sur le contenu du coffre.

---

## 5. Rétention et suppression

| Situation | Effet |
|-----------|--------------|
| Usage normal | Données sur appareil jusqu'à suppression par l'utilisateur |
| Suppression entrée | Retrait du magasin |
| Réinitialisation explicite | Confirmation puis suppression coffre et enveloppe |
| Désinstallation | Nettoyage app-data selon plateforme ; pas garanti — réinitialiser avant |
| Rapports plantage | Rétention selon politique fournisseur ; nous ne recevons pas de coffre |
| Données serveur | Aucune |

**`DAT-09`** Pas d'effacement silencieux ni suppression automatique. Coffre corrompu → explication et réinitialisation explicite confirmée. Voir [M3 §3.5](milestones/m3-encrypted-data-store.md#35-échec-et-réinitialisation).

---

## 6. Droits et demandes

Comme l'organisation ne détient pas le coffre client, le flux d'accès classique ne s'applique pas au contenu :

- **Accès** — l'utilisateur a déjà les données sur son appareil.
- **Effacement** — local : supprimer entrées, réinitialiser coffre, retirer app-data.
- **Portabilité** — conteneur sauvegarde = export scellé, pas dump clair, par conception.
- **Rectification** — l'utilisateur édite ses enregistrements.
- **Opposition** — pas de traitement du contenu coffre à objecter.

**`DAT-10`** Demande impossible = données non détenues. Pour achat boutique ou plantage envoyé pendant reporting activé → boutique ou processus du fournisseur plantages.

---

## 7. Posture de conformité, énoncée clairement

- **Aucune certification revendiquée.** Pas de SOC 2, ISO/IEC 27001, FIPS 140-3. Voir [assurance](assurance.md).
- **Conception minimisant les données par architecture**, pas par politique : pas de serveur à mal configurer, pas de base à violer, pas de clé à subpoéner.
- **Obligations propres du client** — registres, analyses d'impact, registres fournisseurs — souvent satisfaites par « rien ne quitte l'appareil sauf action utilisateur », à confirmer selon votre régime.
- **Nous ne qualifions pas le produit conforme à un texte précis.** Toute telle déclaration appartient à un accord signé, pas à un document public.

---

## 8. Provenance

Consolide les faits de flux publiés par jalon — [M0 §3.4](milestones/m0-foundation.md#34-jeu-de-fonctionnalités) surface compte optionnelle,
[M1 §3.3](milestones/m1-secret-safe-vault.md#33-hygiène-du-presse-papiers) presse-papiers,
[M2](milestones/m2-hardware-root-of-trust.md) pour le PIN,
[M4](milestones/m4-zero-trust-transfer.md) pour les deux chemins de sortie — plus l'invariant local-first dans [00-overview §3](milestones/00-overview.md#3-invariants-transversaux). Aucun schéma de flux interne ni contrat fournisseur reproduit.