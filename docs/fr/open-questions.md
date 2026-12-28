# Questions ouvertes et limitations connues

Décisions encore ouvertes dans la conception publiée, et limites du produit livré que les utilisateurs
et intégrateurs doivent connaître. Rien ici ne bloque la lecture des jalons.

| | |
|---|---|
| **Document status** | Public |
| **S'applique à** | 2.0 à 2.4.1 (Shipped) ; les décisions ouvertes concernent 2.5.0 |
| **À utiliser avec** | [assurance](assurance.md) et le [modèle de menace](threat-model.md) |

---

## 1. Décisions de périmètre ouvertes

| # | Question | Pourquoi c'est important | Orientation actuelle |
|---|----------|-------------------------|----------------------|
| Q3 | Un backend de clé matériel est-il dans le périmètre pour Linux ? | Sans cela, la revendication « clé scellée matériel » couvre seulement Windows, macOS, iOS et Android. | Indécis. Jusqu'alors une build Linux s'appuierait sur le stockage sécurisé du SE et le dirait. |
| Q4 | Comment un utilisateur récupère-t-il un code PIN oublié sur une machine sans geste OS ni copie PIN scellée matériel ? | Ces utilisateurs n'ont aujourd'hui aucun chemin de réinitialisation. | Une récupération assistée par un pair est une option ; l'alternative est de dire clairement que la récupération est indisponible. |
| Q5 | Les enregistrements de compte ont-ils besoin d'un identifiant stable ? | Cartes, entrées d'authentificateur, crypto et passkeys ont déjà leurs identifiants. Les comptes sont encore adressés par catégorie et titre. | Reporté jusqu'à ce qu'une fonctionnalité exige des liens inter-enregistrements ou une gestion de conflits plus fine. |

Les questions passkey précédentes ont été tranchées par la version 2.4.0 : une passkey vit dans son propre magasin avec un lien optionnel non secret vers une entrée de compte ; l'intégration d'authentificateur de plateforme couvre Windows 11 22H2+, macOS 14+, iOS/iPadOS 17+ et Android 14+ ; et un daemon WebAuthn local et une extension navigateur n'ont pas été construits — le fournisseur de credentials du système d'exploitation est le seul chemin.

---

## 2. Limitations connues

| Limitation | Conséquence en pratique |
|------------|-------------------------|
| Pas de clé scellée matériel sur Linux (Planned) | Linux n'est pas encore supporté. À la livraison, la clé du coffre sera protégée uniquement par le stockage sécurisé du SE, donc un dossier de données d'application copié ne sera pas inutilisable pour le même utilisateur, contrairement aux plateformes à matériel. |
| L'enveloppe PIN seule peut être attaquée hors ligne | Utilisé seulement sur appareils sans matériel de sécurité. Un PIN court est faible hors ligne ; l'écran de configuration le dit. |
| Un processus compromis en direct est hors périmètre | L'enveloppe matérielle protège les copies hors ligne et la mémoire au repos. Elle ne vainc pas l'injection ou le hooking pendant une opération cryptographique. |
| L'entropie de la phrase secrète de sauvegarde relève de l'utilisateur | Seule une longueur minimale est imposée. Une phrase faible affaiblit le conteneur quel que soit le KDF. |
| Pas de récupération pour une phrase secrète de sauvegarde perdue | Par conception. Pas d'escrow, pas de serveur, pas de porte dérobée. |
| Un hôte sur le même réseau peut épuiser une fenêtre d'appariement avec de fausses requêtes | Gêne de disponibilité pendant l'affichage d'un code d'appariement ; aucun effet sur la confidentialité. |
| La signature silencieuse est impossible par conception | Les assertions passkey exigent un geste de présence utilisateur ; un processus en arrière-plan ne peut pas affirmer pour l'utilisateur. |
| Le fournisseur passkey a un plancher OS | L'intégration d'authentificateur de plateforme exige Windows 11 22H2, macOS 14, iOS/iPadOS 17 ou Android 14. Les builds Android plus anciennes et Windows 10 stockent et synchronisent quand même les passkeys sans agir comme fournisseur ; la build Linux Planned stocke et synchronise seulement. |
| La couverture navigateur des passkeys diffère | Sous macOS, Safari crée de nouvelles passkeys ; Chrome peut utiliser des passkeys déjà enregistrées ; Edge et Firefox ne peuvent pas créer de nouvelles passkeys. Sous Windows 11 22H2+, Chrome et Edge peuvent créer et utiliser des passkeys ; d'autres navigateurs ne sont pas listés. Sous Android 14+, les applications et Chrome peuvent créer et utiliser des passkeys ; d'autres navigateurs ne sont pas listés. |
| La couverture de Password Autofill diffère | Sur Apple, le remplissage navigateur est limité à Safari ; d'autres navigateurs ne sont pas encore supportés. Sous Android, Chrome est le navigateur testé et des applications liées peuvent être proposées ; d'autres navigateurs ne sont pas listés. Sous Windows, l'Autofill de formulaires web n'est pas dans cette build car l'extension navigateur n'est pas encore livrée ; utilisez l'auto-saisie dans l'app aujourd'hui. L'Autofill de codes de vérification n'est pas inclus. |
| L'agent SSH fonctionne sur bureau seulement | L'agent SSH est livré sur macOS et Windows. iOS et Android stockent les entrées de clés SSH mais n'exécutent pas l'agent. |
| Perdre une clé liée au matériel peut bloquer un appareil | Si Windows Hello est retiré, le TPM effacé ou le profil déplacé, le coffre peut ne pas s'ouvrir sur ce PC ; restaurez depuis une sauvegarde exportée ou synchronisez depuis un autre appareil. Il n'y a pas de récupération par le vendeur. |
| L'attestation passkey est `none` | L'enregistrement ne prouve pas quel authentificateur a créé le credential ; une partie de confiance qui exige une attestation n'est pas prise en charge. |
| Le code PIN de verrouillage de l'appareil n'est pas une identification de transfert | Le partage utilise un PIN de session affiché sur l'appareil émetteur. Un récepteur n'a jamais besoin du code PIN de l'appareil de l'émetteur. |

---

## 3. Compatibilité et règles de mise à niveau

- **Les clients plus anciens ignorent les listes d'enregistrements plus récentes.** Une build antérieure à un type d'enregistrement fusionne ce qu'elle comprend et laisse le reste intact. Les utilisateurs doivent mettre à niveau chaque appareil jumelé avant de s'appuyer sur un nouveau type d'enregistrement.
- **Les passkeys n'atteignent qu'un pair en 2.4.0 ou plus récent.** Un émetteur omet les passkeys pour un pair plus ancien, qui reçoit quand même mots de passe et entrées d'authentificateur et continue de les synchroniser.
- **Les types d'entrées du coffre atteignent un pair en 2.3.8 ou plus récent.** Une build antérieure aux types d'entrées préserve un type inconnu provenant d'un pair plus récent et ne le traite jamais comme une connexion ; mettez à niveau les appareils jumelés avant de s'appuyer sur les entrées clé SSH, clé API ou paire de clés.
- **Les conteneurs de sauvegarde hérités sont refusés, non lus.** Les formats antérieurs n'atteignaient pas la barre de confidentialité actuelle ; conserver un lecteur garderait cette faiblesse accessible.
- **Les versions de protocole sont contrôlées.** Un pair qui n'annonce pas le protocole de transfert actuel est refusé avant connexion. Il n'y a pas de chemin de rétrogradation.
- **Un coffre corrompu ou impossible à ouvrir ne crée jamais une nouvelle clé.** L'application reste verrouillée et propose une réinitialisation explicite et confirmée.
- **Le texte chiffré du coffre est stable entre mises à niveau.** Un changement de garde de clé réécrit l'enregistrement d'enveloppe, pas le contenu du coffre.

---

## 4. Comment lire une revendication de sécurité ici

Les revendications de ces documents portent sur **les données au repos et le transport réseau**. Quand un document dit que la clé est scellée matériel, cela signifie qu'un attaquant qui copie le disque ou le dossier de données d'application ne peut pas la déballer sans le geste de l'utilisateur. Cela ne signifie pas que le processus en cours d'exécution est à l'abri de l'inspection, et cela ne couvre pas un système d'exploitation compromis.

Lorsqu'une limitation ci-dessus s'applique à une revendication, la limitation l'emporte. Signalez une documentation qui contredit cette section plutôt que de supposer la lecture la plus forte.