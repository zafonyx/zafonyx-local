# Modèle de menace

Contre qui Zafonyx Local se défend, quels actifs il protège, où passent les limites de confiance,
et ce qu'il ne défend volontairement pas.

| | |
|---|---|
| **Document status** | Public |
| **S'applique à** | 2.0 à 2.4.1 (Shipped) ; éléments Planned indiqués |
| **Identifiants de revendication** | `THR-nn` |
| **Méthode** | Modèle par actifs avec catégories STRIDE par limite de confiance |

Résumé pour revue, pas substitut à votre propre évaluation. Si ce document et [open questions](open-questions.md) divergent, la limitation l'emporte.

---

## 1. Actifs

| Actif | Importance | Emplacement |
|-------|----------------|----------------|
| Secrets du coffre | Mots de passe de connexion, seeds d'authentificateur, clés privées SSH, secrets de clés API, clés privées des paires de clés, clés privées passkey, secrets cartes (Planned), matériel de récupération crypto (Planned) | Ciphertext sur disque ; clair seulement dans tampon effaçable à la révélation |
| Métadonnées coffre | Catégories, titres, notes, noms d'utilisateur, hôtes cibles, points de terminaison API, clés publiques, comptes | Confidentielles ; scellées dans sauvegarde |
| Clé de coffre | 32 octets ouvrant tout | Jamais au repos en clair ; libérée après présence |
| Identifiant appareil | Déverrouille l'app ; peut sceller une copie PIN | Jamais transmis, jamais identifiant de transfert |
| Phrase secrète sauvegarde | Seule clé d'un conteneur hors appareil | Connue seulement par l'utilisateur ; pas d'escrow |
| Jeton d'appariement | Entropie de session de transfert | Affiché localement, jamais transmis |
| Clés privées passkey | Authentification auprès des parties de confiance | Ciphertext au repos ; clair seulement à la signature |
| Autorisations de l'agent SSH | Approbations mémorisées pour la durée d'un processus | Mémoire seulement ; supprimées au verrouillage du coffre ou à la désactivation de l'agent |
| Copie Autofill locale (Apple) | Champs de connexion que l'extension Autofill système peut proposer | Scellée sous clé dérivée par usage sur l'appareil ; effacée au verrouillage du coffre ou à la désactivation d'Autofill |
| État d'habilitation | Surfaces payantes déverrouillées | Boutique plateforme, ou pour la build monoposte le service de paiement du vendeur ; jamais de données de coffre |

**`THR-01`** La confidentialité d'un secret couvre ses métadonnées. Un nom de catégorie ou un titre est aussi confidentiel que le mot de passe voisin.

---

## 2. Limites de confiance

```
┌──────────────────────────────────────────────────────────┐
│ Appareil                                                 │
│  ┌──────────────────────────┐   ┌─────────────────────┐  │
│  │ Processus applicatif     │   │ Frontière sécurité  │  │
│  │  clé coffre (mémoire)    │──►│  clé enveloppe      │  │
│  │  tampons secrets         │   │  non exportable     │  │
│  └──────────────────────────┘   └─────────────────────┘  │
│  ┌──────────────────────────┐                            │
│  │ Stockage local           │                            │
│  │  ciphertext · enveloppe  │                            │
│  └──────────────────────────┘                            │
└──────────────────────────────────────────────────────────┘
            │                                   │
            │ réseau non fiable                 │ boutique / service de paiement
            ▼                                   ▼
   pair d'appariement / observateur LAN    habilitation achat
```

| Limite | Franchir exige | Échec expose |
|----------|----------------------|------------------------|
| Utilisateur → app | Biométrie, identifiant appareil ou PIN application | Coffre déverrouillé pour la session |
| App → frontière sécurité | Opération de clé, jamais export | Rien : clé d'enveloppe illisible |
| App → stockage local | Rien ; tout processus utilisateur peut lire fichiers | Ciphertext et enveloppe seulement |
| App → réseau | Transfert explicite démarré par l'utilisateur, ou appel de mise à jour, de commande ou d'habilitation de la build monoposte | Charge utile scellée, usage unique ; requête de version ou d'habilitation, ou métadonnées de commande |
| App → boutique ou service de paiement | Achat ou restauration | Habilitation ; pas de données coffre |

---

## 3. Adversaires et couverture

| # | Adversaire | Capacité | Couvert ? | Comment |
|---|-----------|-----------|----------|-----|
| **`THR-02`** | Voleur opportuniste | Appareil ou copie app-data ; pas d'identifiants | Oui, niveaux A–C | Enveloppe impossible sans présence |
| **`THR-03`** | Malware même utilisateur | Lit fichiers ; n'ouvre pas l'UI | Oui, A–C | Libération exige geste |
| **`THR-04`** | Attaquant hors ligne niveau PIN | Copie profil, force PIN | **Partiellement** | Enveloppe coûteuse ; PIN court faible |
| **`THR-05`** | Observateur LAN pendant appariement | Voit paquets | Oui | Poignée post-quantique ; corps scellés ; jeton jamais transmis |
| **`THR-06`** | Récepteur malveillant du partage | Code + PIN valides | Oui | Unidirectionnel ; écriture refusée |
| **`THR-07`** | Détenteur sauvegarde volée | Conteneur sans phrase | Oui, selon entropie phrase | Document entier scellé ; KDF borné |
| **`THR-08`** | Pair imposant échange faible | Vieux protocole, rejeu | Oui | Barrière version ; pas de repli |
| **`THR-09`** | Processus même utilisateur pendant crypto | Injection, hook | **Non** | Risque résiduel ; §5 |
| **`THR-10`** | Regard par-dessus l'épaule | Photo écran | Partiel | Masquage, révélation à la demande, bloc capture où le SE le permet |
| **`THR-11`** | Observateur presse-papiers | Gestionnaires, historique OS | Partiel | Copie unique, effacement borné par type, effacement au retour dans l'app, interrupteur de désactivation du presse-papiers ; purge de l'historique plateforme où permis, et sur Windows les types à livraison armée saisissent le secret sans écrire le presse-papiers |
| **`THR-12`** | SE ou hyperviseur compromis | Contrôle mémoire et E/S | **Non** | Hors périmètre applicatif |
| **`THR-14`** | Processus local demandant une signature SSH | S'exécute sous l'utilisateur connecté ; demande à l'agent SSH de signer | Oui, selon l'état du coffre | Le coffre doit être déverrouillé ; chaque requête demande une approbation dans l'app et confirme l'identité avec l'authentification OS/appareil lorsqu'elle est disponible ; l'approbation mémorisée est en mémoire seulement jusqu'au verrouillage ; des hôtes optionnels sur l'entrée limitent les serveurs qui reçoivent la clé ; la clé sert uniquement à signer et est effacée ensuite |
| **`THR-15`** | Application ou site malveillant demandant Password Autofill | Présente une identité de site ou d'application au fournisseur Autofill système | Partiellement | Seules les entrées de connexion avec un site correspondant ou une application liée sont proposées ; le fournisseur système effectue le remplissage ; la présence utilisateur est requise ; pas de presse-papiers ; verrouiller le coffre arrête les remplissages ; les domaines web usurpés ne sont pas approuvés au-delà de la liste autorisée du navigateur, et les suffixes publics multilabels ne correspondent qu'à l'identique |

---

## 4. Synthèse STRIDE

| Catégorie | Exemple | Contrôle |
|----------|------------------------------|---------|
| Usurpation | Faux pair à l'appariement | Jeton + PIN session ; rejets identiques côté pair |
| Altération | En-tête sauvegarde ou corps transfert | En-tête authentifié ; corps par direction ; changement rejeté |
| Déni | — | Non applicable : pas d'action serveur touchant le coffre à répudier |
| Divulgation | Métadonnées sauvegarde ; secrets dans journaux | Métadonnées scellées ; tampons octets ; journaux sans contenu |
| Déni de service | En-tête KDF malicieux ; saturation fenêtre appariement | Paramètres bornés ; squat accepté comme gêne disponibilité |
| Élévation | Lire enveloppe ; signature passkey silencieuse | Clé non exportable ; présence ; pas de chemin silencieux |

---

## 5. Risque résiduel

Accepté, documenté, non traité comme défaut.

| Risque | Portée | Pourquoi accepté |
|------|-------|--------------|
| Processus compromis en direct pendant une opération crypto | Toutes plateformes | Enveloppe durcit copies hors ligne et mémoire au repos, pas exécution observée de l'intérieur ; les builds release refusent de démarrer sous débogueur, ce qui réduit sans fermer cette voie |
| Niveau E (PIN seul) résiste hors ligne seulement par coût KDF | Sans matériel | Écran de configuration le dit |
| Pas de niveau puce sur Linux (Planned) | Linux | Lacune connue ; revendication matérielle bornée |
| Entropie phrase sauvegarde = responsabilité utilisateur | Fichiers | Longueur minimale seulement |
| Phrase perdue irrécupérable | Sauvegardes | Par conception : pas d'escrow, pas de service de récupération, pas de porte dérobée |
| Perdre une clé liée au matériel (Windows Hello retiré, TPM effacé ou profil déplacé) peut rendre le coffre inouvrable sur ce PC | Plateformes liées au matériel | Restaurer depuis une sauvegarde exportée ou synchroniser depuis un autre appareil ; pas de récupération par le vendeur |
| Hôte réseau local occupe fenêtre d'appariement | LAN | Gêne disponibilité ; pas de confidentialité |
| Métadonnées en clair sur appareil | Stockage local | Même modèle que titres ; secrets chiffrés |
| SE compromis vainc tout ci-dessus | Toutes | Aucun contrôle applicatif ne survit |

**`THR-13`** Chaque revendication ici couvre données au repos et transport réseau. Aucune ne survit à un SE compromis ou un processus injecté en direct.

---

## 6. Couverture par jalon

| Jalon | Menace fermée ou réduite |
|-----------|----------------------------|
| M0 | Base : coffre local, chiffrement par secret, verrou PIN |
| M1 | Durée secrets en mémoire, presse-papiers, dumps de plantage |
| M2 | Vol fichier clé et malware sans présence (`THR-02`, `THR-03`) |
| M3 | Corruption document entier et écritures partielles ; intégrité transactionnelle |
| M4 | Confidentialité sauvegarde et transfert, rétrogradation, rejeu (`THR-05`–`THR-08`) |
| 2.3.4 (shipped) | Password Autofill : cycle de vie de la copie locale, barrière de verrouillage, correspondance site et application |
| 2.3.8 (shipped) | Isolement des champs par type d'entrée du coffre ; stockage des clés privées SSH et approbation de signature par requête (`THR-14`) |
| M7 (2.4.0) | Stockage passkeys, clés privées chiffrées, assertion avec présence requise |
| M5–M6 (planned) | Isolement des enregistrements Wallet ; secrets cartes bancaires et récupération crypto |

---

## 7. Lire une revendication

- Une revendication nomme la propriété, pas le mécanisme. Le mécanisme pour décider → accord écrit — [assurance](assurance.md#6-preuves-sous-nda).
- Plateforme non nommée → revendication ne la couvre pas.
- « Hardware-sealed » = périmètre quatre plateformes dans [cryptographie §3](cryptography.md#3-niveaux-de-garde-de-clé).
- Documentation paraissant plus forte que cette section → signaler, ne pas supposer la lecture maximale.

---

## 8. Provenance

Consolide le matériel menace publié par jalon — [M2 §2](milestones/m2-hardware-root-of-trust.md#2-problème),
[M4 §1](milestones/m4-zero-trust-transfer.md#1-objectif), [M7](milestones/m7-passkeys.md),
[questions ouvertes §4](open-questions.md#4-comment-lire-une-revendication-de-sécurité-ici)
— et invariants dans [00-overview §3](milestones/00-overview.md#3-invariants-transversaux).
Aucun artefact interne de modèle de menace n'est cité ou reproduit.