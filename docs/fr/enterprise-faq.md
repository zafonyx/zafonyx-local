# FAQ entreprise

Réponses format achat pour un acheteur commercial. Chaque réponse est courte et renvoie au
document détaillé, pour remplir un questionnaire sans appel commercial ni NDA.

| | |
|---|---|
| **Document status** | Public |
| **S'applique à** | 2.0 à 2.3.5 (Shipped) ; éléments Planned indiqués |
| **À utiliser avec** | [cryptographie](cryptography.md), [modèle de menace](threat-model.md), [protection des données](data-protection.md), [assurance](assurance.md) |

---

## 1. Commencer ici : quel produit

La plupart des questionnaires supposent un service. Ici c'est une application locale : une grande partie des questions standard devient non applicable plutôt que répondu.

| Question | Réponse |
|----------|--------|
| Où sont hébergées les données client ? | Sur l'appareil du client. Nous n'exploitons aucun service qui les stocke — `DAT-01` |
| Quelles régions traitent les données ? | Aucune. Pas de traitement serveur à localiser |
| Quels sous-traitants ? | Aucun pour le contenu coffre. Boutiques pour achats ; plantages optionnels — `DAT-08` |
| Durée de rétention ? | Ce que le client garde localement. Pas de copie serveur — `DAT-09` |
| Pouvez-vous accéder à notre coffre ? | Non. La clé ne quitte jamais l'appareil — `CRY-01` |
| Données sous demande légale ? | Nous ne détenons pas de coffre à produire. Fait structurel — `DAT-01` |
| RTO/RPO panne service ? | N/A : pas de service. Disponibilité = appareil et boutique |

**Si une ligne ne peut pas être « non applicable », le dire par écrit plutôt que deviner.**

---

## 2. Déploiement et plateformes

| Question | Réponse |
|----------|--------|
| Quelles plateformes ? | Windows, macOS, iOS, visionOS, Android, interface partagée. Linux Planned ; web non supporté |
| Agent, extension, service arrière-plan ? | Non. L'app est le client ; pas de composant serveur ni extension obligatoire |
| Déploiement entreprise ? | Installation par appareil via distribution app plateforme. Pas de build MDM dédié |
| Compte requis ? | Non. Mode invité de premier niveau — `DAT-07` |
| Hors ligne ? | Totalement, y compris déverrouillage payant après vérification boutique |
| Console admin ? | Non, non prévue. Pas de lieu central avec données coffre ou listes utilisateurs |
| Mises à jour ? | Via boutiques, signées — `ASR-05` |
| Épingler une version ? | Selon gestion app plateforme ; ligne supplantée : correctifs critiques seulement |

---

## 3. Cryptographie

| Question | Réponse |
|----------|--------|
| Protection au repos ? | AES-256-GCM, par secret, nonce neuf — `CRY-04` |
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
| SSO / SAML ? | Non. Pas de serveur à fédérer |
| MFA ? | Pas de login distant mot de passe à protéger. Barrière présence ; codes TOTP pour comptes utilisateur, pas pour notre produit |
| Séparation privilèges ? | App sous utilisateur ; séparation utilisateur / puce — [menace §2](threat-model.md#2-limites-de-confiance) |
| Échecs PIN répétés ? | Nombre borné puis pause ; limite matérielle si puce. Seuils retenus — [modèle divulgation](documentation-set.md#modèle-de-divulgation) |

---

## 5. Protection données et vie privée

| Question | Réponse |
|----------|--------|
| Données personnelles collectées ? | Aucune via le produit. Pas de télémétrie, analytique, identifiant pub — `DAT-03` |
| Télémétrie à désactiver ? | Pas d'analytique produit. Plantages opt-out Réglages ; pas de coffre — `DAT-04` |
| Transit chiffré ? | Charges transfert scellées session post-quantique — `CRY-07` |
| Repos chiffré ? | Chiffrement authentifié par secret + magasin relationnel — `CRY-04`, `CRY-11` |
| Résidence données ? | Pas de données serveur à placer |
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
| Licence | Achat unique par boutique, restaurable. Pas d'abonnement ni serveur licence |
| Licence côté serveur ? | Pas de serveur ; habilitation via boutique |
| Support | Tracker public pour doc ; canal privé [SECURITY.md](SECURITY.md) pour vulnérabilités |
| Feuille de route | 2.4.0 cartes, 2.5.0 crypto, 2.6.0 passkeys. Conception, pas Shipped — [jalons](milestones/00-overview.md) |
| Si le vendeur disparaît ? | Coffre local, format documenté ; sauvegardes autonomes. Lisibilité long terme = boutique + stabilité format — `CRY-02` |

---

## 9. Provenance

Réponses consolident [cryptographie](cryptography.md), [modèle de menace](threat-model.md),
[protection des données](data-protection.md), [assurance](assurance.md) et jalons.
Aucun matériel commercial, contrat ou réponse questionnaire interne reproduit.