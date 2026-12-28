# Protection des données

Ce que Zafonyx Local stocke, où, ce qui peut quitter l'appareil, et quels tiers
sont impliqués. Pour un DPO ou un juriste évaluant un produit local-first, pas un service cloud.

| | |
|---|---|
| **Document status** | Public |
| **S'applique à** | 2.0 à 2.4.1 (Shipped) ; éléments Planned indiqués |
| **Identifiants de revendication** | `DAT-nn` |
| **Point clé** | Aucun service ne stocke les données du coffre : la plupart des questions fournisseur = « non applicable » ; la build monoposte dispose de points de terminaison de commande et d'habilitation qui détiennent des enregistrements, jamais de contenu de coffre — `DAT-11` |

Ce document décrit la conception prévue du traitement des données. Ce n'est pas un avis juridique ;
l'absence de certification est dite clairement — voir [assurance](assurance.md).

---

## 1. Position structurelle

**`DAT-01`** Le produit n'exploite aucun serveur stockant coffre, secrets ou données de compte.
Pas de système de compte, pas de coffre cloud, pas de synchronisation cloud, pas de clé serveur, pas d'escrow,
pas de récupération par le vendeur ni de sauvegarde distante. La synchronisation sur réseau local et le partage
unidirectionnel ne déplacent des données qu'entre les appareils de l'utilisateur. L'organisation
derrière Zafonyx Local ne détient, ne traite ni n'accède donc au coffre client,
et ne peut pas le produire sur demande — y compris de nous vers un client ou inversement.

Un petit ensemble de points de terminaison de service existe pour la build monoposte — une définition
de mise à jour, une API de commande et de paiement, et une vérification d'habilitation d'appareil. Ils
détiennent des enregistrements de commande et d'habilitation, jamais de contenu de coffre. Ils sont
listés par hôte dans [data-monitor §8](data-monitor.md#8-les-noms-de-serveur-attendus-liste-autorisée)
et au §3 ci-dessous.

Trois conséquences, réponse à une large part des questionnaires fournisseur :

1. Pas de sous-traitant sur le contenu du coffre : rien n'est transmis.
2. Pas de transfert transfrontalier des données coffre : pas de transfert.
3. Pas de durée de rétention serveur pour les données du coffre : pas de copie serveur. La rétention
   d'un coffre est ce que l'utilisateur garde sur son appareil. Les enregistrements de commande et
   d'habilitation détenus par le point de terminaison de paiement ont leur propre rétention — voir §5.

**`DAT-02`** L'organisation n'est ni responsable de traitement ni sous-traitant du contenu du coffre. L'utilisateur détient ses données ; la clé ne quitte jamais son appareil.

---

## 2. Inventaire des données

| Données | Sur appareil | Chiffré | Peut quitter l'appareil |
|------|------------------|-----------|----------------------|
| Mots de passe, seeds TOTP, clés privées passkey, clés privées SSH, secrets de clés API, clés privées des paires de clés, secrets cartes (Planned), matériel récupération crypto (Planned) | Oui | Oui, par enregistrement | Seulement dans conteneur scellé créé ou envoyé par l'utilisateur |
| Catégories, titres, notes, noms d'utilisateur, hôtes cibles SSH, points de terminaison API, clés publiques | Oui | Métadonnées confidentielles, pas chiffrement individuel au repos | Seulement dans conteneur scellé |
| Copie Autofill locale (plateformes Apple, utilisée par l'extension Autofill système) | Oui | Scellée sous clé dérivée par usage ; limitée aux champs de connexion nécessaires pour proposer et remplir | Jamais ; effacée au verrouillage du coffre ou à la désactivation d'Autofill |
| Clé de coffre | Non — mémoire après présence | n/a | Jamais |
| Enregistrement d'enveloppe | Oui | Contient seulement la clé enveloppée | Jamais |
| PIN application | Pas de copie lisible | Scellé matériel si disponible | Jamais |
| Phrase secrète sauvegarde | Non | Jamais stockée | Jamais |
| Jeton d'appariement | Affiché, non stocké | n/a | Jamais transmis |
| Habilitation achat | Builds boutique : détenue par la boutique plateforme. Build monoposte : détenue par l'appareil, confirmée auprès du point de terminaison d'habilitation du vendeur | n/a | Builds boutique : seulement vers la boutique émettrice. Build monoposte : une requête d'habilitation vers `app.circlecoin.me` |
| Données plantage / diagnostic | Activé par défaut ; opt-out Réglages | Pas de données coffre | Oui, vers fournisseur plantages si activé |
| Analytique d'usage | **Aucune collecte** | n/a | n/a |

**`DAT-03`** Aucune analytique produit. Pas de SDK analytique, pas de suivi comportement, pas d'identifiant publicitaire.

**`DAT-04`** Rapports de plantage optionnels, activés par défaut, désactivables dans Réglages.
Excluent coffre, mots de passe, clés privées, secrets API, presse-papiers, PIN, seeds et métadonnées. Charge utile limitée à la reproduction d'un plantage.

---

## 3. Chemins de sortie

Sept chemins : actions utilisateur (export de sauvegarde, transfert LAN ou partage unidirectionnel),
rapports de plantage activés par défaut (opt-out Réglages), flux d'achat imposés par la plateforme, et
les appels de service propres à la build monoposte — une définition de mise à jour, une API de commande
et de paiement, et une vérification d'habilitation d'appareil. Rien d'autre ne quitte l'appareil.

| Chemin | Déclencheur | Contenu | Protection |
|------|---------|---------|------------|
| Export fichier sauvegarde | Action utilisateur | Conteneur scellé entier | Scellé sous clé dérivée phrase ; pas de métadonnées en clair |
| Transfert LAN ou partage unidirectionnel | Action utilisateur, par session | Catégories et leurs enregistrements sélectionnés, y compris leurs secrets | Session post-quantique authentifiée ; livraison unique ; unidirectionnel côté émetteur |
| Achat plateforme | Action utilisateur | Transaction boutique | Entièrement sous conditions de la boutique |
| Rapport plantage | Défaut on ; opt-out | Pile et environnement, pas coffre | Seul tiers recevant quoi que ce soit |
| Définition de mise à jour (build monoposte) | Lorsqu'une mise à jour est vérifiée, ou que l'écran de mise à jour est chargé | Une requête de version ; aucune donnée de coffre | Requête HTTPS vers `app.passwordsafevault.com` ; la réponse décrit seulement l'écran de mise à jour |
| Commande et paiement (build monoposte) | Action utilisateur, lors de l'achat de l'application | Métadonnées de commande et de paiement ; aucune donnée de coffre | Requête HTTPS vers `api.circlecoin.me` ; le flux de paiement est celui de ce service |
| Vérification d'habilitation (build monoposte) | Lorsque l'application vérifie si cet appareil a payé | Une requête d'habilitation d'appareil ; aucune donnée de coffre | Requête HTTPS vers `app.circlecoin.me` |

**`DAT-05`** Le PIN de verrouillage appareil n'est jamais transmis, jamais identifiant de transfert, jamais stocké lisiblement. Le partage utilise un PIN de session affiché sur l'appareil émetteur.

**`DAT-06`** Un fichier sauvegarde est sous contrôle utilisateur dès écriture. Stockage, lecteurs et durée = décisions utilisateur. Une phrase faible affaiblit le conteneur quel que soit le KDF.

---

## 4. Tiers

| Partie | Rôle | Données reçues |
|-------|------|---------------|
| Apple App Store, Google Play, Microsoft Store | Achat unique et restauration | Transaction et habilitation, comme toute app payante |
| Fournisseur plantages optionnel | Plantages tant que reporting activé | Données techniques, jamais coffre |
| Service de commande et de paiement (build monoposte) | Traite la commande, encaisse le paiement et enregistre l'habilitation | Métadonnées de commande et d'habilitation, comme pour tout achat direct ; jamais de données de coffre |
| Point de terminaison de définition de mise à jour (build monoposte) | Sert la définition de l'écran de mise à jour | La requête de version ; jamais de données de coffre |

**`DAT-07`** Il n'y a pas de système de compte ni de connexion sociale. Le coffre s'ouvre directement, et
Profil sert aux informations d'usage locales et à Restaurer les achats, pas de connexion à Zafonyx Local.
Lorsqu'un achat utilise un compte de boutique de plateforme, ce compte est entre l'utilisateur et la boutique
de plateforme et sert uniquement au paiement et à la restauration ; aucun fournisseur d'identité ne reçoit de
données du produit.

**`DAT-08`** Aucun autre tiers au-delà des lignes ci-dessus. Pas de fournisseur d'analytique, de réseau publicitaire, de courtier de données, ni de sous-traitant traitant le contenu du coffre.

**`DAT-11`** L'ensemble complet des noms de serveur que l'application contacte est publié dans
[data-monitor §8](data-monitor.md#8-les-noms-de-serveur-attendus-liste-autorisée). Aucun d'eux ne reçoit
le contenu du coffre, les métadonnées des entrées ni la clé du coffre. Une connexion attribuée au processus
de l'application qui nomme tout autre serveur est inattendue et doit être signalée via
[SECURITY.md](SECURITY.md).

---

## 5. Rétention et suppression

| Situation | Effet |
|-----------|--------------|
| Usage normal | Données sur appareil jusqu'à suppression par l'utilisateur |
| Suppression entrée | Retrait du magasin |
| Copie Password Autofill | Sur plateformes Apple, effacée au verrouillage du coffre ou à la désactivation d'Autofill ; sur Android, Autofill exige le déverrouillage pendant que le coffre est verrouillé ; supprimée avec les données de l'app |
| Réinitialisation explicite | Confirmation puis suppression coffre et enveloppe |
| Désinstallation | Nettoyage app-data selon plateforme ; pas garanti — réinitialiser avant |
| Rapports plantage | Rétention selon politique fournisseur ; nous ne recevons pas de coffre |
| Données serveur | Aucune donnée de coffre n'existe. Les enregistrements de commande et d'habilitation de la build monoposte sont détenus par le service qui a traité la commande |

**`DAT-09`** Pas d'effacement silencieux ni suppression automatique. Coffre corrompu → explication et réinitialisation explicite confirmée. Voir [M3 §3.5](milestones/m3-encrypted-data-store.md#35-échec-et-réinitialisation).

---

## 6. Droits et demandes

Comme l'organisation ne détient pas le coffre client, le flux d'accès classique ne s'applique pas au contenu :

- **Accès** — l'utilisateur a déjà les données sur son appareil.
- **Effacement** — local : supprimer entrées, réinitialiser coffre, retirer app-data.
- **Portabilité** — conteneur sauvegarde = export scellé, pas dump clair, par conception.
- **Rectification** — l'utilisateur édite ses enregistrements.
- **Opposition** — pas de traitement du contenu coffre à objecter.

**`DAT-10`** Demande impossible = données non détenues. Pour une demande portant sur les données limitées
que nous traitons — un enregistrement d'achat chez une boutique plateforme, un enregistrement de commande
chez le service de paiement, ou un rapport de plantage envoyé pendant que les rapports étaient activés —
la voie la plus rapide est la boutique plateforme, le service de paiement ou le processus de demande propre
du fournisseur de plantages.

---

## 7. Posture de conformité, énoncée clairement

- **Aucune certification revendiquée.** Pas de SOC 2, ISO/IEC 27001, FIPS 140-3. Voir [assurance](assurance.md).
- **Conception minimisant les données par architecture**, pas par politique : aucun serveur ne détient de données de coffre ni de clé, donc pas de base de coffre à violer ni de clé à subpoéner. Les points de terminaison de commande et d'habilitation détiennent des enregistrements, jamais de contenu de coffre.
- **Obligations propres du client** — registres, analyses d'impact, registres fournisseurs — souvent satisfaites par « rien ne quitte l'appareil sauf action utilisateur », à confirmer selon votre régime.
- **Nous ne qualifions pas le produit conforme à un texte précis.** Toute telle déclaration appartient à un accord signé, pas à un document public.

---

## 8. Provenance

Consolide les faits de flux publiés par jalon — notamment [M0 §3.4](milestones/m0-foundation.md#34-jeu-de-fonctionnalités) pour la position sans compte,
[M1 §3.3](milestones/m1-secret-safe-vault.md#33-hygiène-du-presse-papiers) presse-papiers,
[M2](milestones/m2-hardware-root-of-trust.md) pour le PIN et la garde matérielle de la clé,
[M4](milestones/m4-zero-trust-transfer.md) pour les deux chemins de sortie,
[M7](milestones/m7-passkeys.md) pour les clés privées passkey, et les fonctionnalités Shipped 2.3.4–2.3.8
(Password Autofill, types d'entrées du coffre, agent SSH) — plus l'invariant local-first dans [00-overview §3](milestones/00-overview.md#3-invariants-transversaux). Aucun schéma de flux interne ni contrat fournisseur reproduit.