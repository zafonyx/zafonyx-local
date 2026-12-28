# Zafonyx Local — documentation de sécurité publique

[Zafonyx Local](https://www.zafonyx.com) est un coffre local pour les données de sécurité sous Windows, macOS,
iOS/iPadOS et Android. Identifiants, passkeys, clés SSH, clés API et paires de clés restent sur vos appareils.
Partagez-les entre appareils, exportez une sauvegarde scellée et importez-la à nouveau. Pas de coffre cloud et
pas de synchronisation cloud. Ce dépôt en est la documentation de sécurité publique : ce que le produit protège,
comment il est conçu pour le protéger, et ce qu'il ne revendique pas.

| | |
|---|---|
| **Document status** | Public |
| **S'applique à** | Versions 2.0 à 2.4.1 (Shipped) et 2.5.0 (Planned) |
| **Public cible** | Revues de sécurité, équipes d'achat, intégrateurs, utilisateurs |
| **Licence** | [CC BY-ND 4.0](../../LICENSE) |

---

## Évaluer ce produit en 30 minutes

Vous n'avez besoin ni de NDA, ni d'appel commercial, ni de questionnaire pour une première opinion. Lisez dans
cet ordre et arrêtez-vous dès que votre standard de revue est satisfait.

| Temps | Lire | La question qu'elle traite |
|------|------|-------------------------|
| 5 min | Cette page | Qu'est-ce que c'est, et qu'est-ce que ce n'est vraiment pas ? |
| 10 min | [Cryptographie](cryptography.md) | Quelles primitives, quelles clés, où elles reposent, ce qui n'est pas prouvé |
| 5 min | [Modèle de menace](threat-model.md) | Contre qui nous défendons, et contre qui explicitement pas |
| 5 min | [Protection des données](data-protection.md) | Ce qui peut quitter l'appareil (très peu) et sous le contrôle de qui |
| 5 min | [Assurance](assurance.md) et [questions ouvertes](open-questions.md) | Ce qui est vérifié, ce qui est seulement conçu, ce qui n'est pas prouvé |

Utilisez ensuite la [FAQ entreprise](enterprise-faq.md) pour aligner ce qui précède sur un questionnaire
d'achat, et [SECURITY.md](SECURITY.md) si vous signalez une vulnérabilité.

---

## Ce qu'est le produit

- **Local-first.** Le coffre, sa clé et ses données restent sur vos appareils. Aucun serveur ne détient
  ni le coffre ni sa clé, pas de système de compte, pas de synchronisation cloud. La synchronisation
  sur réseau local et le partage unidirectionnel déplacent les données seulement entre vos propres appareils ;
  une sauvegarde scellée peut être exportée et importée par l'utilisateur.
- **Quatre plateformes** depuis une interface partagée : Windows, macOS, iOS/iPadOS et Android. Linux est
  Planned ; il n'y a pas de coffre web, et aucun n'est prévu à court terme.
- **Gratuit avec plafonds, débloqué une fois.** L'offre gratuite inclut toutes les fonctionnalités avec des
  plafonds d'éléments et de transferts ; un achat unique via les boutiques de plateforme — ou directement
  pour la build monoposte — relève les plafonds. Pas d'abonnement.
- **Shipped** jusqu'à la 2.4.1 : clé de coffre enveloppée matériel, libérée seulement après présence utilisateur ;
  magasin relationnel chiffré avec migration vérifiée ; conteneur de sauvegarde scellé ; synchronisation locale
  et partage unidirectionnel post-quantiques authentifiés ; authentificateur intégré ; types d'entrées du
  coffre (connexions, clés SSH, clés API et paires de clés publiques/privées) ; agent SSH sur macOS et Windows ;
  Password Autofill sur Apple (Safari et apps système) et Android (Chrome testé) ; et passkeys comme
  authentificateur de plateforme. Windows utilise aujourd'hui l'auto-saisie dans l'app ; l'Autofill de
  formulaires web attend une extension navigateur qui n'est pas encore livrée.
- **Planned** : une section Wallet pour les cartes bancaires et les sauvegardes de records crypto (2.5.0). Le contenu
  Planned est de la conception, pas un comportement Shipped, et est indiqué comme tel partout où il apparaît.

---

## Carte des documents

| Document | Réponses | À lire si vous êtes |
|----------|---------|--------------------|
| [cryptography.md](cryptography.md) | Primitives, paramètres, hiérarchie de clés, niveaux de garde, identifiants de revendication | Cryptographe ou architecte sécurité |
| [threat-model.md](threat-model.md) | Actifs, adversaires, limites de confiance, risque résiduel | Évaluation des risques ou revue de conception |
| [data-protection.md](data-protection.md) | Inventaire des données, chemins de sortie, tiers, rétention | DPO, responsable vie privée, revue juridique |
| [data-monitor.md](data-monitor.md) | Recette pratique de capture réseau pour comparer le trafic observé à la revendication | Qui veut vérifier les sorties lui-même |
| [assurance.md](assurance.md) | Ce qui est vérifié, comment, ce qui n'est pas certifié | Audit de nos revendications plutôt que simple lecture |
| [enterprise-faq.md](enterprise-faq.md) | Réponses format achat, liste N/A, limite NDA | Remplir un questionnaire fournisseur |
| [glossary.md](glossary.md) | Chaque terme utilisé dans ces documents | Nouveau sur le produit ou le domaine |
| [milestones/00-overview.md](milestones/00-overview.md) | Architecture, dépendances, invariants transversaux | Vue d'ensemble du système en une page |
| [milestones/](milestones/) m0–m7 | Un document par jalon : objectif, problème, conception, alternatives rejetées, propriétés, risques | Revue d'une garantie précise |
| [open-questions.md](open-questions.md) | Décisions de périmètre ouvertes, limitations connues, lecture des revendications | Étendue de chaque revendication |
| [SECURITY.md](SECURITY.md) | Comment signaler une vulnérabilité | Chercheur ou tri d'une découverte |
| [documentation-set.md](documentation-set.md) | Modèle de divulgation : ce que nous publions, ce que nous retenons, pourquoi | Vérifier la cohérence |

---

## Ce que nous publions, et ce que nous retenons

Ces documents sont rédigés au niveau que les produits de sécurité commerciaux publient habituellement : assez
pour juger la conception et décider d'y faire confiance, et pas assez pour réimplémenter
le produit ou viser une build précise.

**Publié** : objectifs produit, propriété de sécurité établie par chaque jalon, modèle de menace,
choix de conception et alternatives rejetées, primitives cryptographiques et classes de paramètres
affectant les garanties utilisateur, niveau de capacité sur lequel une plateforme s'appuie, garanties
vérifiables depuis l'extérieur de l'implémentation, limitations connues, calendrier de versions.

**Retenu** : détail d'implémentation par plateforme, disposition du dépôt, noms de fonctions ou modules,
formats de schéma et de fil, identifiants de package et de boutique, seuils de réglage et paramètres de coût
exacts, toute valeur d'identification ou par appareil.

Le modèle complet, y compris ce qui est disponible sous accord écrit, est dans
[documentation-set.md](documentation-set.md). Les valeurs de réglage produit sont publiées en plages ou
en formulations qualitatives. Les constantes fixées par une norme publiée — période par défaut d'un code à usage unique,
taille de clé de chiffrement — sont publiées exactement, car les masquer n'obscurirait qu'une
norme déjà publique.

---

## Ce que nous ne revendiquons pas

Les relecteurs doivent écarter toute lecture plus forte que cette liste :

- **Pas encore d'audit ou de certification tiers.** Pas de SOC 2, ISO/IEC 27001, FIPS 140-3,
  ni validation Common Criteria détenue ou implicite. [Assurance](assurance.md) indique ce
  qui est et n'est pas vérifié.
- **Pas de protection contre un SE compromis**, ni contre du code injecté dans le
  processus en cours pendant une opération cryptographique. L'enveloppe matérielle durcit les copies hors ligne
  et la mémoire au repos ; ce n'est pas un bac à sable d'exécution.
- **Pas de coffre cloud, pas de synchronisation cloud, pas de récupération.** Pas de coffre côté serveur, pas d'escrow de clé,
  pas de récupération par le vendeur, aucun moyen de récupérer une phrase secrète de sauvegarde oubliée. La synchronisation
  sur réseau local et le partage sont d'appareil à appareil et exigent une action de l'utilisateur. C'est une propriété de conception, pas une fonctionnalité manquante.
- **Pas de coffre détenu par un serveur, pas de licence appliquée par serveur.** Aucun serveur ne détient de
  données de coffre, de clé d'escrow ni de copie de votre coffre. La boutique de plateforme — ou, pour la build
  monoposte, le point de terminaison d'habilitation du vendeur — est consultée pour confirmer un achat ; ni l'un
  ni l'autre ne reçoit de données de coffre.
- **Les jalons Planned sont des conceptions.** M5–M6 décrivent un périmètre prévu ; ce n'est pas un comportement
  Shipped et aucune garantie n'existe tant que ce n'est pas publié.

---

## Disposition du dépôt

```
README.md                 aiguille du dépôt (toutes les locales)
SECURITY.md               aiguille sécurité du dépôt (toutes les locales)
LICENSE                   CC BY-ND 4.0
Makefile                  point d'entrée unique pour le contrôle documentation
docs/en/                  jeu de documents anglais (arbre canonique)
docs/en/README.md         cette page en anglais
docs/en/SECURITY.md       politique de divulgation des vulnérabilités en anglais
docs/en/documentation-set.md  modèle de divulgation et index des jalons
docs/en/milestones/       un document par jalon, m0 à m7
docs/{locale}/            miroirs traduits de cet arbre
tools/docs_check.py       porte de divulgation et cohérence
tools/hooks/              hook commit-msg rejetant un trailer co-auteur automatisé
.github/workflows/        exécute la porte à chaque push et pull request
```

La porte s'exécute en CI à chaque push et pull request : un document qui sort du modèle de divulgation
ou deux documents incohérents font échouer la build plutôt qu'être attrapés en revue. Elle
scanne aussi l'historique des commits et rejette un trailer co-auteur de l'outil qui écrit
les commits, pour qu'un agent ne soit jamais crédité comme contributeur. Localement, `make check`
exécute la même chose. `make self-test` prouve que les règles réagissent encore.

Le même trailer est refusé avant création du commit par le hook `commit-msg`. Activez-le une fois par
clone :

```bash
git config core.hooksPath tools/hooks
```

Un message portant le trailer est refusé net, il ne peut donc pas atteindre l'historique ni
nécessiter de réécriture ensuite.

## Signaler une vulnérabilité

N'ouvrez pas de ticket public. Voir [SECURITY.md](SECURITY.md) pour le canal privé, le périmètre et
ce qu'il faut inclure. N'envoyez jamais de vrais contenus de coffre, mots de passe, seeds ou clés privées.

## Licence

Ces documents sont sous [CC BY-ND 4.0](../../LICENSE) : vous pouvez les redistribuer
sans modification, avec attribution. Le produit lui-même est propriétaire.