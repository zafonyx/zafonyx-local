# Politique de sécurité

Comment signaler une vulnérabilité dans Zafonyx Local, ce qui est dans le périmètre, et ce qui se
passe après votre signalement.

| | |
|---|---|
| **Document status** | Public |
| **S'applique à** | Versions 2.0 à 2.4.1 |
| **Alternative** | Si le canal privé n'est pas disponible, ouvrez un ticket minimal demandant un contact privé, sans détail technique |

---

## Signaler une vulnérabilité

Signalez en privé via **GitHub Private Vulnerability Reporting** sur ce dépôt :

<https://github.com/zafonyx/zafonyx-local/security/advisories/new>

Ce canal n'est visible que par vous et les mainteneurs. N'ouvrez pas de ticket public, de pull
request public ni de publication sur les réseaux sociaux décrivant une vulnérabilité suspectée.

### Ce qu'il faut inclure

- La plateforme et la version de l'application où vous avez observé le problème.
- Une description de la propriété de sécurité affectée, pas une chaîne d'exploitation complète.
- Des étapes de reproduction suffisantes pour que nous confirmions le comportement.
- Si vous avez partagé la découverte avec quelqu'un d'autre.

### Ce qu'il ne faut pas inclure

- De vrais contenus de coffre, mots de passe, seeds de codes à usage unique, clés privées ou mots
  de récupération.
- Vos identifiants d'appareil ou une copie de votre coffre.
- Des données personnelles appartenant à quelqu'un d'autre que vous.

Reproduisez sur un coffre créé pour les tests. Si une preuve de concept nécessite un secret, utilisez
une valeur jetable.

---

## Périmètre

**Dans le périmètre**

- Conception cryptographique : garde de la clé du coffre, chiffrement par secret, dérivation de clés,
  conteneur de sauvegarde scellé.
- Données locales au repos : le magasin du coffre, l'enregistrement d'enveloppe, et tout ce qui
  reste sur disque après verrouillage, réinitialisation ou désinstallation.
- Sauvegarde, restauration, partage unidirectionnel et transfert sur LAN, y compris rétrogradation de
  protocole et rejeu.
- Traitement des secrets dans l'application en cours d'exécution : tampons, presse-papiers, journaux,
  rapports de plantage, capture d'écran.
- Les types d'entrées du coffre et l'agent SSH : isolement des champs, stockage des clés privées,
  portée par hôte, approbation par requête et effacement de la mémoire de travail.
- Password Autofill : correspondance site et application, copie Apple Autofill scellée et
  comportement de la barrière de verrouillage.
- Le chemin d'authentificateur de plateforme des passkeys : stockage des credentials, création, assertion et
  barrière de présence utilisateur.
- Tout ce qui permet à un processus exécuté sous le même utilisateur d'obtenir le contenu du coffre
  sans présence de l'utilisateur, sur une plateforme où le niveau soutenu par le matériel est revendiqué.

**Hors périmètre**

- Un système d'exploitation compromis, un appareil rooté ou jailbreaké avec l'application en cours
  d'exécution, ou du code injecté dans l'application pendant une opération cryptographique. C'est un
  risque résiduel déclaré, pas un défaut — voir [le modèle de menace](threat-model.md).
- Attaques physiques contre un appareil déverrouillé ou dont l'identifiant est connu.
- Gêne de disponibilité sur un LAN pendant une fenêtre d'appariement, sans impact sur la
  confidentialité. Risque accepté — voir [questions ouvertes](open-questions.md).
- Vulnérabilités dans des bibliothèques tierces ou des SDK de plateforme. Signalez-les en amont ;
  indiquez-nous seulement si notre utilisation de la bibliothèque crée un impact distinct.
- Fonctionnalités manquantes, y compris l'absence de synchronisation cloud, de récupération de
  compte par le vendeur, d'Autofill de formulaires web sous Windows ou d'application de licence côté serveur.
  Ce sont des choix délibérés ou des lacunes documentées, pas des défauts.
- Des constatations qui exigent de modifier le bundle de l'application, de le re-signer ou de
  désactiver les protections du SE.

---

## Safe harbour

Nous n'engagerons pas de poursuites et ne vous signalerons pas à une plateforme pour une recherche
en sécurité qui :

- reste dans le périmètre ci-dessus,
- utilise des comptes, appareils et coffres que vous possédez ou êtes autorisé à tester,
- évite les violations de la vie privée, la destruction de données et la dégradation de service,
- nous laisse un délai raisonnable pour corriger avant divulgation publique, et
- n'exfiltre pas de données au-delà du minimum nécessaire pour démontrer la constatation.

Si vous n'êtes pas sûr que votre recherche entre dans cette déclaration, demandez d'abord via le
canal privé.

---

## À quoi s'attendre

Objectifs, pas engagements contractuels. Ratifié le 2026-10-28 ; révisé annuellement.

| Étape | Objectif |
|-------|----------|
| Accusé de réception du signalement | 5 jours ouvrables |
| Évaluation initiale et gravité | 10 jours ouvrables |
| Correctif ou plan d'atténuation pour un problème confirmé | 30 jours pour gravité élevée |
| Divulgation publique coordonnée | D'accord commun, normalement 90 jours après le signalement |

Nous vous informerons si un objectif ne sera pas tenu, et pourquoi. Nous vous créditerons dans
l'avis sauf si vous nous demandez de ne pas le faire.

Les avis sont publiés via GitHub Security Advisories sur ce dépôt, avec demande de CVE lorsque la
constatation le justifie.

## Pas de bug bounty

Il n'y a pas de programme de primes payantes pour l'instant. Nous ne voulons pas laisser croire
qu'il en existe un. Les signalements restent les bienvenus, sont lus par les mainteneurs et font
l'objet d'un crédit.

---

## Versions prises en charge

| Ligne de version | Status | Correctifs de sécurité |
|------------------|--------|-------------------------|
| 2.4.x | Current | Oui |
| 2.3.x | Superseded | Correctifs critiques seulement, à notre discrétion |
| 2.2.x et antérieurs | End of life | Non |

Mettez à jour via la boutique de la plateforme. Un changement de garde de clé réécrit
l'enregistrement d'enveloppe et jamais le contenu du coffre : la mise à niveau ne rechiffre pas et
ne met pas en danger les entrées existantes — voir
[M2](milestones/m2-hardware-root-of-trust.md#36-chemin-de-mise-à-niveau).