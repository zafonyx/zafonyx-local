# Assurance

Ce qui est vérifié pour Zafonyx Local, comment, et ce qui ne l'est pas. Ce document
permet à un relecteur de séparer une garantie testée d'une intention de conception — et de laisser les lacunes sur dossier plutôt que dans un questionnaire.

| | |
|---|---|
| **Document status** | Public |
| **S'applique à** | 2.0 à 2.4.1 (Shipped) ; éléments Planned indiqués |
| **Identifiants de revendication** | `ASR-nn` |
| **À lire avec** | [questions ouvertes](open-questions.md) pour les limites de chaque revendication |

---

## 1. Ce qui est vérifié

Chaque propriété de sécurité Shipped est contrôlée par un test qui échoue si la propriété casse.
Les propriétés sont listées par jalon ; ce tableau indique comment elles sont contrôlées.

| Propriété | Contrôle | Jalon |
|----------|-------|-----------|
| Secrets en ciphertext au repos, déchiffrés seulement à la révélation | Aller-retour et inspection au repos | M0, M1 |
| Copie du dossier app-data ne donne pas la clé sur plateforme à matériel | Tentative copier-ouvrir sur appareils réels | M2 |
| Libération de clé exige présence ; annulation laisse le coffre verrouillé | Test négatif par niveau | M2 |
| Correction d'enveloppe échouée ne re-clé ni ne bloque un coffre | Injection de faute pendant mise à niveau enveloppe | M2 |
| Migration transporte chaque enregistrement et supprime l'ancien format après vérification | Comparaison complète puis rollback sur échec injecté | M3 |
| Titres dupliqués et liens orphelins refusés par le magasin | Tentative depuis chaque chemin d'écriture | M3 |
| Conteneur s'ouvre seulement avec la bonne phrase secrète et rejette toute altération | Aller-retour, corruption d'un bit corps et en-tête | M4 |
| Transfert exige jeton d'appariement et PIN de session | Tests négatifs par paires | M4 |
| Mauvais jeton et mauvais PIN échouent de façon identique | Comparaison de comportement observable | M4 |
| Ancienne version de protocole refusée avant connexion | Tentative de rétrogradation | M4 |
| Récepteur ne peut pas écrire dans le coffre émetteur | Tentative d'écriture pendant partage | M4 |
| Codes importés correspondent à l'app source | Vérification croisée avec générateurs de référence | M1 |
| Une clé privée passkey est en ciphertext au repos et libérée pour la signature seulement après présence utilisateur | Inspection au repos et test négatif annulant l'invite de présence | M7 |
| Une assertion exige un geste de présence utilisateur ; pas de chemin de signature silencieuse | Tentative d'assertion sans geste et coffre verrouillé | M7 |
| Les passkeys font l'aller-retour via sauvegarde et transfert, rechiffrées ; un pair plus ancien reçoit seulement mots de passe et codes | Contrôles d'aller-retour et de pair entre versions | M7 |
| Les types d'entrées du coffre gardent leurs champs et secrets séparés ; seules les entrées de connexion sont proposées par Autofill et la recherche rapide | Aller-retour par type et contrôles négatifs de visibilité | 2.3.8 |
| Les clés privées SSH sont en ciphertext au repos et libérées pour signer seulement après approbation par requête ; une requête refusée, annulée ou verrouillée ne signe rien | Inspection au repos, tests négatifs d'approbation et de verrouillage, et tests de portée par hôte | 2.3.8 |
| Password Autofill ne propose que les entrées de connexion correspondantes, exige un coffre déverrouillé et efface la copie Apple Autofill au verrouillage | Jeux de correspondance, tests négatifs de barrière de verrouillage et inspection de la copie au repos | 2.3.4 |

**`ASR-01`** Une propriété de sécurité n'est Shipped que si un test peut échouer dessus. Sans test exécutable, elle est **conçue**, pas garantie.

**`ASR-02`** La garde de clé est testée sur matériel réel pour chaque niveau supporté, y compris sans puce, pour exercer le chemin dégradé.

---

## 2. Comment le contrôle est fait

Au niveau utile à un relecteur, sans publier un plan de test cartographiant l'implémentation :

- **Aller-retour et inspection au repos** pour chaque type d'enregistrement chiffré.
- **Tests négatifs** pour chaque barrière : mauvais identifiant, invite annulée, entrée altérée, pair dégradé, message rejoué, requête de signature SSH refusée et requête Autofill avec coffre verrouillé.
- **Injection de fautes** aux deux points pouvant perdre des données : mise à niveau enveloppe et migration magasin.
- **Matrice d'appareils** pour les niveaux de garde, matériel et émulateurs, y compris sans puce.
- **Comparaison comportementale** pour l'indistinguabilité — un mauvais jeton doit ressembler à un mauvais PIN pour le pair.
- **Contrôles plateforme et navigateur** pour la création et l'assertion de passkeys via les fournisseurs du système d'exploitation supportés, pas seulement une RP simulée.

**`ASR-03`** Les tests couvrent l'échec, pas seulement le succès.

---

## 3. Ce qui n'est pas vérifié

Énoncé clairement : un relecteur découvrira ces lacunes ; la surprise coûte plus de confiance qu'un vide déclaré.

| Non fait | Conséquence pour vous |
|----------|----------------------|
| **Pas d'audit sécurité tiers** | Aucune société indépendante n'a revu conception ou implémentation. Toute assurance ici est first-party |
| **Pas de rapport de test d'intrusion** | Aucun à partager, public ou sous NDA |
| **Pas de certification** | Pas de SOC 2, ISO/IEC 27001, FIPS 140-3 ou Common Criteria |
| **Pas de vérification formelle** | Conception revue et testée, pas prouvée |
| **Pas de bug bounty** | Signalements bienvenus et crédités ; non payés |
| **Pas de SBOM publié** | Non produit ; sur demande ; publication Planned |
| **Pas de revendication de build reproductible** | Les builds boutique sont distribuées via les boutiques plateforme ; nous ne revendiquons pas de build vérifiable |
| **Pas de bac à sable d'exécution** | Processus injecté en direct hors périmètre — [modèle de menace](threat-model.md#5-risque-résiduel) |

**`ASR-04`** L'absence d'audit est divulguée. Lorsqu'une garantie repose sur des tests first-party seulement, ce document le dit.

---

## 4. Distribution et mises à jour

**`ASR-05`** Les builds boutique sont distribuées via les boutiques de plateforme, qui signent et livrent les mises à jour. Il n'y a pas de canal de mise à jour side-load pour une build boutique. La build monoposte est distribuée directement et lit en plus une définition de mise à jour depuis `app.passwordsafevault.com` ; cette définition décrit l'écran de mise à jour et ne porte aucune donnée de coffre — son nom de serveur est listé dans [data-monitor §8](data-monitor.md#8-les-noms-de-serveur-attendus-liste-autorisée).

**`ASR-06`** Une mise à jour préserve le coffre : identité de package stable, changement de garde réécrivant l'enveloppe pas le contenu ; ni rechiffrement ni invalidation d'achat.

**`ASR-07`** Versions supportées et politique de correctifs dans [SECURITY.md](SECURITY.md). Ligne supplantée : correctifs critiques seulement, à notre discrétion ; fin de vie : aucun.

---

## 5. Traitement des vulnérabilités

Synthèse de [SECURITY.md](SECURITY.md), document faisant foi :

- Signalement privé via GitHub Private Vulnerability Reporting sur ce dépôt.
- Objectifs : accusé en 5 jours ouvrables, évaluation en 10, correctif gravité élevée en 30,
  divulgation coordonnée normalement 90 jours après le signalement. Objectifs, pas engagements contractuels.
- Avis via GitHub Security Advisories, CVE demandé si justifié.
- Safe harbour pour recherche de bonne foi dans le périmètre.

**`ASR-08`** Une vulnérabilité contredisant une revendication publiée est traitée comme défaut de documentation et de code ; les deux sont corrigés.

---

## 6. Preuves sous NDA

Lorsqu'un engagement a besoin de plus que ce dépôt — détail par plateforme, schémas, formats fil, preuves de test — partage sous accord écrit, jamais en dépôt public. Contenu et limites :

**Disponible sous accord écrit**

- Détail d'implémentation de garde par plateforme et niveau par classe d'appareil.
- Preuves de test pour les propriétés du §1 et matrice d'appareils utilisée.
- Documentation schéma et format fil pour intégrateur devant interopérer.
- Revue d'architecture avec les mainteneurs.
- Liste des problèmes connus et état de remédiation.

**Indisponible sous tout accord**

- Clé de coffre, données client, toute valeur par appareil.
- Avis d'audit inexistants. Un NDA ne crée pas de preuve.
- Déclaration de conformité non évaluée.

**`ASR-09`** Rien de retenu ne protège la réputation du produit. C'est retenu pour éviter une carte d'attaque. Tout élément matériel pour une décision de confiance est déjà dans ce dépôt.

---

## 7. Traçabilité

Les revendications portent des identifiants pour citation et vérification automatique :

| Préfixe | Document |
|--------|----------|
| `CRY-nn` | [cryptographie](cryptography.md) |
| `THR-nn` | [modèle de menace](threat-model.md) |
| `DAT-nn` | [protection des données](data-protection.md) |
| `ASR-nn` | ce document |

**`ASR-10`** Chaque identifiant est défini une fois et chaque référence résout. Le contrôle est automatisé en CI à chaque push et pull request : échec sur identifiant pendouillant ou dupliqué, lien ou ancre cassé, tableau de versions incohérent, document sortant du modèle de divulgation, jeu rétréci rendant le contrôle vide, ou commit créditant un outil automatisé comme co-auteur.

---

## 8. Provenance

Construit à partir des listes de propriétés et sections risque de
[M0](milestones/m0-foundation.md#7-security-properties) à
[M4](milestones/m4-zero-trust-transfer.md#6-security-properties), les propriétés passkey dans
[M7 §6](milestones/m7-passkeys.md#6-security-properties), les contrôles livrés 2.3.4–2.3.8 pour
Password Autofill, les types d'entrées du coffre et l'agent SSH, les règles de compatibilité dans
[questions ouvertes §3](open-questions.md#3-compatibilité-et-règles-de-mise-à-niveau), et
[SECURITY.md](SECURITY.md). Aucun plan de test interne, suivi de défauts ni dossier d'engagement n'est reproduit.