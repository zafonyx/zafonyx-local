# Zafonyx Local — jeu de documentation

Documentation technique publique pour **Zafonyx Local**, un coffre local pour les données de sécurité. Identifiants,
passkeys, clés SSH, clés API et paires de clés restent sur les appareils de l'utilisateur ; la synchronisation et le partage unidirectionnel
passent par le réseau local, et l'export et l'import de sauvegarde déplacent un conteneur scellé. Ce jeu
décrit l'architecture de sécurité atteinte, les garanties visées et les jalons restants.

| | |
|---|---|
| **Document status** | Public |
| **Couvre** | Versions 2.0 à 2.4.1 (Shipped) et 2.5.0 (Planned) |
| **Public cible** | Utilisateurs, revues de sécurité, intégrateurs, prospects |
| **N'est pas** | Guide d'implémentation, rapport d'audit, ni substitut à votre propre évaluation des menaces |

Nouveau sur le jeu ? Commencez par la [page d'accueil locale](README.md) pour le parcours d'évaluation
en 30 minutes, ou par [00-overview](milestones/00-overview.md) pour l'architecture complète en une page.

---

## Le jeu de documents

| Document | Contenu |
|----------|----------------|
| [cryptography](cryptography.md) | Primitives, hiérarchie de clés, niveaux de garde, politique de paramètres, ce qui n'est pas revendiqué |
| [threat-model](threat-model.md) | Actifs, adversaires, limites de confiance, synthèse STRIDE, risque résiduel |
| [data-protection](data-protection.md) | Inventaire des données, chemins de sortie, tiers, rétention, suppression |
| [assurance](assurance.md) | Ce qui est vérifié, comment, ce qui n'est pas certifié, preuves sous NDA |
| [data-monitor](data-monitor.md) | Recette pratique macOS et Windows pour observer le trafic réseau propre à l'application et le comparer à la revendication |
| [enterprise-faq](enterprise-faq.md) | Réponses format achat, liste non applicable, limite NDA |
| [glossary](glossary.md) | Chaque terme défini une fois |
| [open-questions](open-questions.md) | Décisions de périmètre ouvertes, limitations, lecture des revendications |
| [milestones/00-overview](milestones/00-overview.md) | Architecture, dépendances, invariants transversaux |
| [milestones/](milestones/) m0–m7 | Un document par jalon |

Trois documents répondent d'abord aux questions commerciales : **cryptography** (la conception est-elle solide), **data-protection** (ce qui quitte l'appareil),
et **assurance** (qui a vérifié, et que se passe-t-il lors d'un signalement).

---

## Modèle de divulgation

Niveau de divulgation habituel des produits de sécurité commerciaux pour du matériel public : assez pour juger la conception,
pas assez pour écrire le logiciel ou viser une build précise.

**Publié**

- Objectifs produit et propriété de sécurité établie par chaque jalon.
- Modèle de menace, conception choisie, alternatives rejetées.
- Primitives et paramètres affectant les garanties utilisateur.
- Classe de capacité matérielle ou OS par plateforme, au niveau capacité.
- Garanties vérifiables depuis l'extérieur de l'implémentation.
- Limitations connues et risque résiduel.
- Calendrier de versions et dépendances entre jalons.

**Retenu**

- Détail d'implémentation par plateforme : choix d'API, séquences d'appels, modules, ponts natifs.
- Disposition du dépôt, chemins, noms de fonctions, chemins de tests.
- Schémas de base de données, tables, colonnes, index.
- Noms de clés persistées, éléments de trousseau OS, clés de configuration.
- Formats fil : champs, dispositions d'octets, données associées, chemins, codes d'état.
- Identifiants de bundle, produits boutique, signature, endpoints d'environnement.
- Valeurs de réglage exactes : coûts, délais, budgets de nouvelle tentative, tailles.
- Toute valeur d'identification, secret ou par appareil.

**La ligne entre les deux**

- **Les constantes standard sont publiées exactement.** Période par défaut d'un code à usage unique, taille de clé,
  longueur d'étiquette — fixées par une norme publiée ; les masquer n'obscurirait qu'une chose déjà publique.
- **Les réglages produit sont publiés en plages ou qualitativement.** « Un nombre borné d'échecs déclenche une pause » est publié ; le nombre ne l'est pas.
- **Capacité, pas configuration.** « S'appuie sur une puce, libérée après un geste » est publié ; API, nom d'élément et séquence d'appels ne le sont pas.
- **Test pour chaque phrase** : garantit-elle *quoi* ou *comment c'est construit* ? Aide-t-elle à viser une build ? Nomme-t-elle un artefact interne ? Si oui, réécrire ou supprimer.

**Sur demande**

Le matériel d'implémentation plus profond n'est pas publié. Lorsqu'un engagement en a besoin, il est
partagé seulement sous accord écrit, jamais dans un dépôt public — voir
[assurance §6](assurance.md#6-preuves-sous-nda).

**Signalements de sécurité**

Si vous croyez avoir trouvé une vulnérabilité, signalez-la en privé via le canal de
[SECURITY.md](SECURITY.md). N'ouvrez pas de ticket public. Indiquez plateforme et
version, sans jamais inclure de vrais contenus de coffre.

---

## Jalons

| # | Jalon | Release | Status | Thème |
|---|-----------|---------|--------|-------|
| M0 | [Fondation et enveloppe produit](milestones/m0-foundation.md) | 2.0 – 2.1 | Shipped | Application multiplateforme, coffre local, déverrouillage boutique unique |
| M1 | [Coffre sûr pour secrets](milestones/m1-secret-safe-vault.md) | 2.2.0 – 2.2.7 | Shipped | Codes authentificateur, secrets effaçables, hygiène presse-papiers |
| M2 | [Racine matérielle de confiance](milestones/m2-hardware-root-of-trust.md) | 2.2.7 | Shipped on four platforms | Clé de coffre enveloppée matériel, présence requise |
| M3 | [Magasin de données chiffré](milestones/m3-encrypted-data-store.md) | 2.2.8 | Shipped | Magasin relationnel chiffré avec migration vérifiée |
| M4 | [Transfert zero-trust](milestones/m4-zero-trust-transfer.md) | 2.3.0 | Shipped | Conteneur sauvegarde scellé, partage unidirectionnel, appariement post-quantique |
| M5 | [Wallet : cartes bancaires](milestones/m5-wallet-bank-cards.md) | 2.5.0 | Planned | Séparation Account / Wallet / Securities, records cartes |
| M6 | [Wallet : cryptomonnaie](milestones/m6-crypto-wallet.md) | 2.5.0 | Planned | Sauvegardes crypto stockage seul |
| M7 | [Passkeys](milestones/m7-passkeys.md) | 2.4.0 | Shipped | Stockage passkeys et authentificateur de plateforme |

Voir [open-questions.md](open-questions.md) pour les décisions de périmètre ouvertes et les limites de chaque revendication.

## Légende des statuts

| Status | Signification |
|--------|---------|
| Shipped | Disponible dans une build publiée |
| In progress | Partiellement disponible ; pas complet sur chaque plateforme supportée |
| Planned | Conception existante ; implémentation non démarrée |

## Règles fondamentales

1. **Les propriétés de sécurité sont des invariants, pas des fonctionnalités.** Les règles dans
   [00-overview](milestones/00-overview.md#3-invariants-transversaux) s'appliquent à chaque jalon.
   Les affaiblir exige une décision enregistrée.
2. **Les secrets sont des octets, pas du texte.** Un secret déchiffré n'est jamais tenu dans un type chaîne immuable ;
   il vit dans un tampon effaçable avec un seul propriétaire.
3. **Pas de rétrogradation silencieuse.** Les barrières de version et de protocole refusent un pair ancien au lieu d'un chemin plus faible.
4. **Les métadonnées sont des données.** Noms de catégories, titres et notes sont aussi confidentiels que les secrets.
5. **Les types d'enregistrement sont isolés.** Les types d'entrées du coffre (connexion, clé SSH, clé API, paire de clés publiques/privées) partagent le magasin d'entrées du coffre mais gardent leurs propres ensembles de champs ; les entrées d'authentificateur, passkeys, cartes et sauvegardes crypto ne partagent ni liste ni schéma avec eux.
6. **Les revendications sont bornées.** Une garantie ici couvre données au repos et transport réseau. Elle ne survit pas à un SE compromis ni à un processus injecté en direct.

## Conventions

- « Vault key » : clé symétrique de 32 octets protégeant le contenu du coffre.
- « Sealed » : chiffrement authentifié sous une clé que seule la partie visée peut dériver.
- « Hardware-sealed » : clé de coffre enveloppée par une clé non exportable de puce ou trousseau OS, libération après présence utilisateur.
- « Vault entry type » : connexion, clé SSH, clé API ou paire de clés publiques/privées. Chaque type n'affiche que les champs nécessaires ; seules les entrées de connexion sont proposées par Password Autofill et la recherche rapide.
- Les numéros de version renvoient aux versions publiques de l'app.
- Les identifiants de revendication (`CRY-nn`, `THR-nn`, `DAT-nn`, `ASR-nn`) sont définis une fois et citables.
  La CI vérifie qu'aucun ne pend.