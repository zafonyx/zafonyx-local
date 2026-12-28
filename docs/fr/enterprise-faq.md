# FAQ entreprise

Réponses format achat pour un acheteur commercial. Chaque réponse est courte et renvoie au
document détaillé, pour remplir un questionnaire sans appel commercial ni NDA.

| | |
|---|---|
| **Document status** | Public |
| **S'applique à** | 2.0 à 2.4.1 (Shipped) ; éléments Planned indiqués |
| **À utiliser avec** | [cryptographie](cryptography.md), [modèle de menace](threat-model.md), [protection des données](data-protection.md), [assurance](assurance.md) |

---

## 1. Commencer ici : quel produit

La plupart des questionnaires supposent un service. Ici c'est une application locale : une grande partie des questions standard devient non applicable plutôt que répondu.

| Question | Réponse |
|----------|--------|
| Où sont hébergées les données client ? | Sur l'appareil du client. Aucun service ne stocke les données du coffre — `DAT-01` |
| Quelles régions traitent les données ? | Aucune région ne traite les données du coffre ; elles ne quittent pas l'appareil. La build monoposte enregistre une commande et une habilitation auprès du service de paiement du vendeur |
| Quels sous-traitants ? | Aucun pour le contenu du coffre. Les boutiques gèrent les achats, ou pour la build monoposte le service de paiement du vendeur ; un rapporteur de plantages optionnel ne reçoit que des données de plantage — `DAT-08`, `DAT-11` |
| Durée de rétention ? | Ce que le client garde localement. Aucune copie serveur des données du coffre n'existe — `DAT-09` |
| Pouvez-vous accéder à notre coffre ? | Non. La clé ne quitte jamais l'appareil — `CRY-01` |
| Données sous demande légale ? | Nous ne détenons pas de coffre à produire. Fait structurel — `DAT-01` |
| RTO/RPO panne service ? | N/A : aucun service dont la panne affecte le coffre. Disponibilité bornée par l'appareil |

**Si une ligne ne peut pas être « non applicable », le dire par écrit plutôt que deviner.**

---

## 2. Déploiement et plateformes

| Question | Réponse |
|----------|--------|
| Quelles plateformes ? | Windows, macOS, iOS/iPadOS et Android, interface partagée. Linux Planned ; il n'y a pas de coffre web, et aucun n'est prévu à court terme |
| Agent, extension, service arrière-plan ? | Pas de composant serveur que vous exploitez ni d'extension navigateur obligatoire. Sur macOS et Windows, l'app inclut un agent SSH qui signe via le coffre après approbation par requête. Password Autofill utilise le fournisseur OS sur Apple et Android ; sous Windows, les champs d'entrée sont préparés pour une extension navigateur qui n'est pas encore livrée, et l'auto-saisie dans l'app est disponible aujourd'hui |
| Déploiement entreprise ? | Installation par appareil via distribution app plateforme. Pas de build MDM dédié |
| Compte requis ? | Non. Pas de système de compte ; le coffre s'ouvre directement, et Profil sert aux informations d'usage locales plus Restaurer les achats — `DAT-07` |
| Hors ligne ? | Totalement, y compris le déverrouillage payant une fois l'habilitation vérifiée — par la boutique plateforme, ou pour la build monoposte par une vérification préalable auprès du point de terminaison d'habilitation du vendeur |
| Console admin ? | Non, non prévue. Pas de lieu central avec données coffre ou listes utilisateurs |
| Mises à jour ? | Via les boutiques, qui les signent — `ASR-05`. La build monoposte lit en plus une définition de mise à jour depuis le point de terminaison de mise à jour du vendeur |
| Épingler une version ? | Selon gestion app plateforme ; ligne supplantée : correctifs critiques seulement |

---

## 3. Cryptographie

| Question | Réponse |
|----------|--------|
| Protection au repos ? | AES-256-GCM, par secret, nonce neuf — y compris clés privées SSH, secrets de clés API et clés privées de paires de clés — `CRY-04` |
| Où vit la clé coffre ? | Jamais non enveloppée au repos ; enveloppée par clé non exportable puce ou trousseau — `CRY-01`, `CRY-13` |
| Libération sans action utilisateur ? | Non sur niveaux puce. Présence requise au démarrage app — `CRY-13` |
| Post-quantique ? | Poignée transfert ML-KEM-768, éphémère par session — `CRY-06`. Chiffrement symétrique coffre inchangé pour cette classe d'attaque |
| KDF fichier sauvegarde ? | Argon2id memory-hard, paramètres dans conteneur, bornés — `CRY-05` |
| FIPS validé ? | Non. Normes nommées suivies ; pas de validation — [assurance §3](assurance.md#3-ce-qui-nest-pas-vérifié) |
| Re-clé notre coffre ? | Non. Clé longue durée, pas d'escrow — `CRY-02` |
| Appareil perdu ? | Données perdues. Pas de récupération, par conception |

---

## 4. Contrôle d'accès et authentification

| Question | Réponse |
|----------|--------|
| Auth au coffre ? | Biométrie OS, identifiant appareil ou PIN application selon niveau |
| SSO / SAML ? | Non. Nous n'exploitons aucun service d'identité, et il n'y a pas d'identité centrale à affirmer |
| MFA ? | Pas de login distant mot de passe à protéger. Barrière présence ; codes TOTP pour comptes utilisateur, pas pour notre produit |
| Séparation privilèges ? | App sous utilisateur ; séparation utilisateur / puce — [menace §2](threat-model.md#2-limites-de-confiance) |
| Comment les clés SSH sont-elles utilisées ? | Stockées comme entrées de clés SSH du coffre. Sur macOS et Windows, l'agent SSH optionnel signe avec elles après approbation par requête et efface la clé de la mémoire de travail ; les hôtes sur une entrée limitent les serveurs qui reçoivent cette clé. iOS et Android stockent les entrées de clés SSH mais n'exécutent pas l'agent |
| Échecs PIN répétés ? | Nombre borné puis pause ; limite matérielle si puce. Seuils retenus — [modèle divulgation](documentation-set.md#modèle-de-divulgation) |

---

## 5. Protection données et vie privée

| Question | Réponse |
|----------|--------|
| Données personnelles collectées ? | Aucune via le produit. Pas de télémétrie, analytique, identifiant pub — `DAT-03` |
| Télémétrie à désactiver ? | Pas d'analytique produit. Plantages opt-out Réglages ; pas de coffre — `DAT-04` |
| Transit chiffré ? | Charges transfert scellées session post-quantique — `CRY-07` |
| Repos chiffré ? | Chiffrement authentifié par secret + magasin relationnel — `CRY-04`, `CRY-11` |
| Résidence données ? | Aucune donnée de coffre sur un serveur à placer dans une région. Les enregistrements de commande et d'habilitation de la build monoposte résident chez le service de paiement |
| Suppression ? | Local : supprimer, réinitialiser, retirer app-data. Désinstaller peut laisser données — réinitialiser d'abord — `DAT-09` |
| GDPR conforme ? | Pas de revendication conformité publique. Architecture minimise données ; évaluez votre régime — [protection §7](data-protection.md#7-posture-de-conformité-énoncée-clairement) |

---

## 6. Vulnérabilités et assurance

| Question | Réponse |
|----------|--------|
| Politique divulgation ? | Oui — [SECURITY.md](SECURITY.md), aligné ISO/IEC 29147 et 30111 |
| Délai accusé ? | Cible 5 jours ouvrables ; évaluation 10 ; correctif gravité haute 30. Cibles, pas engagements — [assurance §5](assurance.md#5-traitement-des-vulnérabilités) |
| Audité ? | Pas encore. Pas SOC 2, ISO 27001, pentest — `ASR-04` |
| Bug bounty ? | Non, non implicite |
| SBOM ? | Pas publié ; sur demande, publication Planned — [assurance §3](assurance.md#3-ce-qui-nest-pas-vérifié) |
| SDL sécurisé ? | Vocabulaire NIST SP 800-218 ; pas de certification ni processus d'exception publié |
| Constatation vs revendication ? | Documentation corrigée avec le code — `ASR-08` |

---

## 7. Ce que nous répondons ou non publiquement

**Réponse publique dans ces documents** : primitives et paramètres au niveau classe, niveaux garde, couverture menace, sorties, tiers, risque résiduel, statut version.

**Sous accord écrit** — [assurance §6](assurance.md#6-preuves-sous-nda) : garde par plateforme, preuves test, schémas et formats fil intégrateur, revue architecture, problèmes connus.

**Jamais** : ce qui permettrait de viser une build précise ; conformité non évaluée.

---

## 8. Commercial et cycle de vie

| Question | Réponse |
|----------|--------|
| Licence | Offre gratuite avec plafonds d'éléments et de transferts ; un achat unique via les boutiques de plateforme, ou directement pour la build monoposte, débloque des compteurs et transferts illimités et est restaurable après réinstallation. Pas d'abonnement |
| Licence côté serveur ? | Non. L'habilitation est vérifiée auprès de la boutique plateforme, ou pour la build monoposte auprès du point de terminaison d'habilitation du vendeur ; le coffre lui-même ne dépend jamais du succès de cette vérification |
| Support | Tracker public pour doc ; canal privé [SECURITY.md](SECURITY.md) pour vulnérabilités |
| Feuille de route | 2.3.4 Password Autofill, 2.3.8 types d'entrées du coffre et agent SSH, et 2.4.0 passkeys (tous Shipped) ; 2.5.0 cartes bancaires Wallet et sauvegardes de records crypto (Planned) — [jalons](milestones/00-overview.md) |
| Si le vendeur disparaît ? | Coffre local, format documenté au niveau conception ; sauvegardes autonomes. Lisibilité long terme = stabilité du format ciphertext, et pour un déverrouillage payant disponibilité de la boutique ou habilitation déjà vérifiée — `CRY-02` |

---

## 9. Provenance

Réponses consolident [cryptographie](cryptography.md), [modèle de menace](threat-model.md),
[protection des données](data-protection.md), [assurance](assurance.md) et jalons.
Aucun matériel commercial, contrat ou réponse questionnaire interne reproduit.