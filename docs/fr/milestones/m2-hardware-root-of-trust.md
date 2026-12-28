# M2 — Racine matérielle de confiance

| | |
|---|---|
| **Version** | 2.2.7 |
| **Status** | Shipped sur Windows, macOS, iOS et Android ; Linux est Planned ; le web n'est pas supporté |
| **Dépend de** | M0, M1 |
| **Débloque** | M4 (dérivation de clé base de données), M7 (présence plateforme) |
| **Thème** | La clé du coffre est inutilisable par un processus du même utilisateur sans présence |

---

## 1. Objectif

Avant M2, la clé du coffre reposait dans le stockage sécurisé de la plateforme. Cela protège contre un autre utilisateur ou une autre machine, mais pas contre un processus déjà exécuté sous l'utilisateur connecté. M2 change où la clé repose et ce qu'il faut pour la libérer :

- La clé du coffre est enveloppée par une clé qui **ne peut pas être exportée** du matériel de sécurité ou du trousseau du SE.
- La libérer exige une **présence utilisateur** une fois par démarrage de l'application.
- Un dossier de données d'application copié est inutile sur une plateforme à matériel.

Le texte chiffré du coffre ne change pas. La clé reste 32 octets et le format de chiffrement par secret est inchangé.

---

## 2. Problème

Le stockage sécurisé ne protège que le fichier, pas la clé :

| Situation | Avant M2 |
|-----------|-----------|
| Autre utilisateur sur la même machine | Protégé |
| Dossier app-data copié sur une autre machine | Protégé |
| Malware exécuté sous l'utilisateur connecté | **La clé est lisible sans aucune invite** |
| Écran de verrouillage ou bascule biométrique | **Aucun effet — l'attaquant n'ouvre jamais l'UI** |

Les deux dernières lignes expliquent M2. Un verrouillage affiché n'est pas une limite de clé : tout ce qui peut lire l'entrée de stockage sécurisé sous le même utilisateur peut déchiffrer le coffre sans invite.

**Exigence :** un processus sous l'utilisateur connecté ne doit pas pouvoir obtenir la clé du disque sans que l'utilisateur soit présent.

---

## 3. Conception

### 3.1 Principe

La clé est enveloppée, pas stockée en clair. La clé d'enveloppe vit dans une frontière de sécurité que l'application ne peut pas lire, et l'opération de déballage est contrôlée par un geste ou une identification appareil.

Trois propriétés en découlent :

1. **Enveloppe non exportable.** La clé d'enveloppe n'existe jamais sous une forme copiable hors appareil.
2. **Libération conditionnée à la présence.** Le déballage exige biométrie, identification appareil ou PIN matériel — pas seulement une lecture de fichier.
3. **Texte chiffré stable.** Changer la manière d'envelopper ne réécrit jamais le contenu du coffre.

### 3.2 Niveaux de capacité

Plutôt qu'une implémentation par plateforme, le produit vise un **niveau de capacité** et prend le meilleur que l'appareil supporte. Les niveaux sont ordonnés ; l'appareil utilise toujours le plus élevé qu'il peut satisfaire.

| Niveau | Garde | Présence | Dossier app-data copié |
|------|---------|----------|------------------------|
| A | Puce de sécurité | Biométrie ou identification OS | Impossible à déballer |
| B | Puce de sécurité | Invite identification appareil | Impossible à déballer |
| C | Puce de sécurité | PIN application, vérifié dans la puce | Impossible ; limite matérielle |
| D | Trousseau OS, sans puce | Geste OS | Pas de déballage silencieux ; plus faible si profil copié |
| E | Enveloppe PIN coûteuse en mémoire | PIN application | Attaque hors ligne ; plancher seulement |

**Couverture plateforme**

| Plateforme | Garde disponible |
|----------|-------------------|
| Windows | Puce si présente, avec ou sans geste OS ; trousseau sinon ; enveloppe PIN en plancher |
| macOS, iOS | Puce, libérée après identification appareil |
| Android | Stockage matériel si présent ; enveloppe PIN sur émulateurs ou sans matériel |
| Linux (Planned) | Trousseau OS avec enveloppe PIN. Niveau puce Planned |

La détection de capacité est en temps d'exécution, jamais sur un drapeau utilisateur. Un appareil qui annonce une puce mais ne peut pas terminer l'opération est traité comme sans puce.

### 3.3 Ce qui est stocké

Seul un **enregistrement d'enveloppe** repose sur disque :

- la clé du coffre enveloppée,
- le niveau choisi et une référence non secrète pour retrouver la clé d'enveloppe,
- lorsque le niveau le permet, une seconde copie enveloppée sous le PIN application pour réinitialiser un PIN oublié.

L'enregistrement ne contient jamais la clé en clair ni le PIN lisible. Pas de copie serveur ni d'escrow.

### 3.4 Présence et session

- **Une fois par démarrage.** Le geste est demandé au lancement, pas à chaque déverrouillage UI.
- **Le verrou UI garde la session.** Verrouiller la fenêtre ou reprendre depuis la barre système ne jette pas la clé ni ne redemande.
- **Nouveau processus, nouvelle invite.**
- **Pas de rétrogradation silencieuse.** Annuler laisse le coffre verrouillé ; pas de repli vers un niveau plus faible sur la même tentative.

Une fois libérée, la clé ne reste pas en clair durable dans le runtime. Sur Windows, macOS, iOS et Android elle vit dans une session native protégée ; un dump ne contient pas la clé lisible. Sur Linux, en mémoire processus jusqu'à backend natif.

### 3.5 Règles PIN

| Règle | Comportement |
|------|-----------|
| Format | PIN numérique borné, longueur minimale imposée |
| Quand demandé | Une fois par démarrage ; pas sur verrou UI ou reprise barre |
| Échecs | Après un nombre borné d'échecs consécutifs, pause courte ; succès remet le compteur à zéro |
| Limite puce | Sur niveau puce, les échecs atteignent aussi la limite matérielle |
| Changer le PIN | Re-enveloppe la même clé ; contenu inchangé |
| PIN oublié | Réinitialisable avec geste OS + copie scellée si supporté ; sinon message explicite d'indisponibilité |
| PIN stocké | Jamais lisible. Copie scellée si la puce le permet |

Longueur, nombre d'échecs et délais sont des réglages retenus. Les revendications portent sur le comportement décrit ci-dessus.

### 3.6 Chemin de mise à niveau

Un coffre créé avant M2 est migré au premier lancement après mise à niveau :

- la clé existante est enveloppée au meilleur niveau **avant** toute suppression ;
- le nouvel enveloppement est vérifié par déballage et comparaison ;
- seulement alors l'ancienne entrée est supprimée ;
- en cas d'échec, l'ancienne entrée reste et le coffre reste verrouillé.

Un coffre n'est jamais re-clé pour récupérer d'un échec d'enveloppe. Un enregistrement corrompu laisse l'app verrouillée sans créer une nouvelle clé sur les données existantes.

---

## 4. Décisions et alternatives rejetées

| Rejeté | Pourquoi |
|--------|----------|
| Sceller la clé sans autorisation | Tout processus au boot pourrait déballer |
| Trousseau lisible par tout processus du même utilisateur | C'est exactement la menace visée |
| Drapeau biométrique « réussi » comme barrière | Ne lie pas la clé |
| Primitive qui signe seulement | Ne peut pas déballer |
| Clé en clair durable dans le runtime | Exposée aux dumps |
| Chiffrer en mémoire avec un autre secret app | Clé et déchiffrement co-localisés |
| Repli PIN après geste annulé | Permet contournement local |
| Stocker le PIN dans une entrée coffre | Mélange identifiant appareil et données |

---

## 5. Composants

Niveau responsabilité, pas structure de code :

| Responsabilité | Rôle |
|----------------|------|
| Détection capacité | Niveau satisfaisable à l'exécution |
| Enveloppement clé | Envelopper et déballer dans la frontière plateforme |
| Session protégée | Tenir la clé sans copie lisible durable |
| Garde PIN | Définir, changer, vérifier, réinitialiser sans stockage lisible |
| Cycle de vie | Démarrage, migration, échec, verrouillage |
| Service verrouillage | État, limites, messages utilisateur |

Structure interne par plateforme non publiée.

---

## 6. Security properties

- [x] Disque volé ou dossier app-data copié ne donne pas la clé sur plateforme à matériel.
- [x] Un processus du même utilisateur ne peut pas obtenir la clé sans approbation.
- [x] Annuler la présence laisse le coffre verrouillé, sans repli plus faible sur cette tentative.
- [x] Après démarrage réussi, verrou UI ou reprise barre ne repromptent pas ni ne jettent la clé.
- [x] La clé ne repose pas en clair lisible dans le runtime sur plateforme matérielle.
- [x] Puce absente ou en échec dégrade vers un niveau documenté sans casser l'app.
- [x] Enveloppe corrompue garde le coffre verrouillé sans clé de remplacement.
- [x] Changer le PIN préserve le coffre sans l'interrompre.
- [x] Chaque version est testée sur appareils réels pour chaque niveau, y compris sans puce.

---

## 7. Risques et points ouverts

| Risque / lacune | Status |
|------------|--------|
| Processus déjà compromis pendant une opération | **Accepté hors périmètre** |
| Niveau PIN seul attaquable hors ligne | Accepté sans matériel ; écran de configuration |
| Pas de niveau puce sur Linux (Planned) | Lacune connue ; la revendication « hardware-sealed » s'applique à Windows, macOS, iOS et Android seulement |
| Présence retirée après inscription | Repli vers ce que l'appareil supporte maintenant |
| PIN oublié sans geste OS ni copie scellée | Non récupérable ; message explicite |
| SE compromis | Hors périmètre |

---

## 8. Provenance

Dérivé du comportement Shipped de la version 2.2.7 et de l'historique public. Choix d'API, structure interne, noms de trousseau et séquences natives retenus sous le [modèle de divulgation](../documentation-set.md).