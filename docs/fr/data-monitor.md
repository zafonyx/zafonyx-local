# Moniteur de données local

Un manuel pratique pour observer ce que Zafonyx Local envoie sur le réseau, depuis l'extérieur de l'application,
avec un outil de capture de paquets que vous exécutez vous-même. C'est une recette de vérification, pas une description
des internes du produit.

| | |
|---|---|
| **Document status** | Public |
| **S'applique à** | 2.0 à 2.4.1 (Shipped) ; éléments Planned indiqués |
| **Plateforme** | macOS et Windows |
| **À lire avec** | [protection des données](data-protection.md) pour les chemins de sortie revendiqués, [assurance](assurance.md) pour ce qui est et n'est pas vérifié |

---

## 1. Ce que ce manuel montre, et ce qu'il ne montre pas

La revendication du produit est étroite et testable : aucun serveur ne stocke les données du coffre, pas d'analytique
produit, et pas de synchronisation cloud. La synchronisation sur réseau local et le partage unidirectionnel sont d'appareil à appareil seulement.
Les rapports de plantage sont optionnels et peuvent être désactivés dans Réglages.

Ce manuel vous permet d'observer le trafic réseau attribué au processus de l'application et de comparer ce que vous
voyez avec cette revendication, sur macOS ou sous Windows.

Ce qu'il **montre** :

- Quelles adresses distantes le processus de l'application contacte pendant que vous effectuez une action.
- Le nom de serveur (SNI) d'une connexion HTTPS, lorsqu'il est présent.
- Des compteurs d'octets par connexion, pour distinguer une poignée de main d'un transfert.

Ce qu'il **ne montre pas** :

- Le contenu des charges utiles. TLS n'est pas intercepté : ce sont donc uniquement des métadonnées.
- Quelle entrée du coffre, s'il y en a une, est impliquée dans une connexion.
- Si une connexion que vous n'avez pas déclenchée se serait produite selon un autre calendrier.

---

## 2. Prérequis

| Prérequis | macOS | Windows |
|-------------|-------|---------|
| Système d'exploitation | Tout macOS actuel | Tout Windows actuel |
| `rustnet` | Moniteur réseau en terminal tiers et open source. Installez-le depuis son propre projet : [guide d'installation](https://github.com/domcyrus/rustnet/blob/main/INSTALL.md), [中文安装指南](https://github.com/domcyrus/rustnet/blob/main/INSTALL.zh-CN.md) | Même outil et mêmes options d'installation ; nécessite Npcap pour la capture (voir ci-dessous) |
| Pilote de capture de paquets | aucun — l'interface de capture intégrée est utilisée | **Npcap**, installé séparément depuis son propre projet. Les réglages Npcap par défaut sont pris en charge par les versions actuelles |
| `jq` | Homebrew | Scoop, Chocolatey ou winget |
| Terminal élevé | `sudo` | Un terminal élevé peut être requis, selon les options choisies lors de l'installation de Npcap |
| Zafonyx Local | En cours d'exécution, au moins déverrouillé, pour que le processus existe | Idem |

`rustnet` ne fait pas partie de Zafonyx Local, n'est pas livré avec lui et n'est pas approuvé par lui. Sa sortie n'est
que aussi précise que son attribution des processus.

---

## 3. Trouver l'interface qui porte votre trafic

Le nom de l'appareil n'est pas toujours celui que vous attendez : vérifiez plutôt que de supposer.

### 3.1 macOS

```bash
networksetup -listallhardwareports
```

Cherchez le bloc `Hardware Port: Wi-Fi` et lisez la valeur `Device:` à côté — par exemple
`en1` plutôt que `en0`.

Recoupez avec la route par défaut :

```bash
route -n get default
```

```text
 route to: default
destination: default
       mask: default
    gateway: 192.168.1.1
  interface: en1
      flags: <UP,GATEWAY,DONE,STATIC,PRCLONING,GLOBAL>
 recvpipe  sendpipe  ssthresh  rtt,msec    rttvar  hopcount      mtu     expire
       0         0         0         0         0         0      1500         0
```

La valeur `interface:` de cette sortie est celle à passer à l'outil de capture.

### 3.2 Windows

Listez les adaptateurs et leur état :

```powershell
Get-NetAdapter | Select-Object Name, InterfaceDescription, Status
```

La colonne `Name` est le nom convivial de l'adaptateur, par exemple `Wi-Fi`. L'outil de capture accepte
ce nom convivial ou le nom d'appareil sous lequel le pilote de capture enregistre l'adaptateur, et
résout le nom convivial pour vous.

Pour voir les interfaces que l'outil lui-même considère capturables, et comment il les nomme :

```powershell
rustnet --list-interfaces
```

Passez le nom choisi à `-i`, entre guillemets s'il contient une espace.

---

## 4. Ne capturer que les connexions de l'application

L'expression `--filter` ne conserve que les connexions attribuées au processus de l'application ; les autres
options rendent la sortie lisible par machine et prévisible.

Les options sont les mêmes sur les deux plateformes. Seule la syntaxe de continuation du shell et l'invite
élevée diffèrent.

### 4.1 macOS

Remplacez `en1` par votre interface :

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns
```

### 4.2 Windows

Remplacez `Wi-Fi` par le nom de votre adaptateur, et démarrez le terminal en mode élevé si Npcap a été installé
pour restreindre la capture aux administrateurs :

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns
```

Le caractère de continuation de ligne de PowerShell est un backtick en fin de ligne, pas une barre oblique inversée :

```powershell
rustnet -i "Wi-Fi" `
  --headless `
  --filter "process:zafonyx" `
  --output jsonl-delta `
  --refresh-interval 5000 `
  --no-resolve-dns
```

### 4.3 Ce que font les options

- `--headless` — pas d'interface interactive, adapté au pipe.
- `--filter 'process:zafonyx'` — se limite au processus de l'application. La correspondance est une
  sous-chaîne insensible à la casse comparée au nom du processus ; elle correspond donc au nom de
  l'exécutable Windows comme au nom du processus macOS.
- `--output jsonl-delta` — un objet JSON par événement, émettant les changements plutôt que des instantanés complets.
- `--refresh-interval 5000` — une cadence de rapport de cinq secondes.
- `--no-resolve-dns` — les adresses restent numériques, pour qu'aucun trafic DNS supplémentaire ne soit généré par
  le moniteur lui-même.

---

## 5. Réduire le flux aux enregistrements qui comptent

Le programme `jq` ci-dessous est identique sur les deux plateformes ; seule la commande de capture placée devant change.
Sur macOS :

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

Sous Windows, la même chose en une ligne dans PowerShell :

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}'
```

Un enregistrement n'est affiché que lorsque les trois conditions sont réunies :

1. `type` vaut `delta` ou `snapshot`.
2. `connection_count` est supérieur à zéro.
3. Le tableau `connections` n'est pas vide — un second garde-fou, pour qu'un compteur et un tableau qui
   divergent ne produisent jamais de ligne vide.

Champs de chaque enregistrement émis :

| Champ | Signification |
|-------|---------|
| `type` | `snapshot` ou `delta` |
| `ts` | Horodatage de l'événement |
| `connection_count` | Connexions comptées dans cet événement |
| `pid`, `process` | Processus auquel la connexion est attribuée |
| `remote` | Adresse distante et port |
| `sni` | Nom de serveur pour HTTPS, lorsqu'il est présent |
| `proto` | Protocole de transport |
| `bytes_sent`, `bytes_recv` | Compteurs d'octets de cette connexion |

---

## 6. Garder une trace de la session

Ajoutez les enregistrements réduits à un fichier scratch pour pouvoir revoir la session ensuite.

macOS :

```bash
sudo rustnet -i en1 \
  --headless \
  --filter 'process:zafonyx' \
  --output jsonl-delta \
  --refresh-interval 5000 \
  --no-resolve-dns \
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}' \
>> /tmp/zafonyx_only.jsonl
```

Windows :

```powershell
rustnet -i "Wi-Fi" --headless --filter "process:zafonyx" --output jsonl-delta --refresh-interval 5000 --no-resolve-dns | jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0) | {type, ts:.timestamp, connection_count, connections:[.connections[]? | {pid,process,remote,sni,proto,bytes_sent,bytes_recv}]}' | Add-Content -Encoding utf8 "$env:TEMP\zafonyx_only.jsonl"
```

Le fichier scratch n'est pas chiffré et ne contient aucun contenu de coffre, mais il enregistre les adresses
contactées par votre appareil. Supprimez-le une fois la revue terminée.

---

## 7. Se restreindre aux connexions HTTPS avec un nom de serveur

Si seules les connexions nommant un serveur vous intéressent, ajoutez un terme à `select` :

```bash
| jq -c 'select((.type=="delta" or .type=="snapshot") and .connection_count > 0 and ((.connections//[])|length) > 0 and (.connections[]?.sni != null))'
```

Attendez-vous à ce que cela masque les connexions sans nom de serveur, y compris le DNS en clair et certaines
connexions épinglées ou vers une adresse IP littérale. Un résultat vide avec ce filtre n'est pas une preuve qu'aucun trafic
ne s'est produit — vérifiez le fichier non filtré avant de tirer cette conclusion.

---

## 8. Les noms de serveur attendus (liste autorisée)

Un enregistrement dont le `sni` est l'un des noms ci-dessous correspond à un trafic attendu. Un enregistrement portant
tout autre nom de serveur, attribué au processus de l'application, n'est pas attendu et mérite d'être signalé via le
canal de [SECURITY.md](SECURITY.md).

La liste dépend de la version que vous avez installée. La version boutique (compte) contacte uniquement le serveur
sentry.io, et uniquement tant que les rapports de plantage sont activés dans Réglages. La version monoposte
contacte les quatre ci-dessous.

### 8.1 Version boutique (compte)

| Nom de serveur (`sni`) | Rôle | Reçoit |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | Rapports de plantage : activés par défaut, envoyés uniquement tant que vous les laissez activés | Détails techniques du plantage ; jamais votre coffre |

C'est le seul nom de serveur que la version boutique (compte) contacte.

### 8.2 Version monoposte

| Nom de serveur (`sni`) | Rôle | Reçoit |
|---------------------|---------|------------------|
| `o4512069812748288.ingest.us.sentry.io` | Rapports de plantage : activés par défaut, envoyés uniquement tant que vous les laissez activés | Détails techniques du plantage ; jamais votre coffre |
| `app.passwordsafevault.com` | Vérification des mises à jour : demande s’il existe une version plus récente | Aucune donnée du coffre |
| `api.circlecoin.me` | Commandes et paiements : les détails de votre achat | Aucune donnée du coffre |
| `app.circlecoin.me` | Vérification de licence : confirme que cet appareil a payé | Aucune donnée du coffre |

La version boutique ne contacte que le serveur sentry.io ; la version monoposte contacte les quatre. Aucun ne
reçoit votre coffre, les titres de vos entrées ni la clé du coffre. Si autre chose apparaît au nom de
l’application, dites-le-nous via le canal de [SECURITY.md](SECURITY.md).

L’hôte des rapports de plantage est publié par son nom seulement. Rien sur la configuration de l’application pour
ce service n’est publié — le modèle de divulgation dans [documentation-set.md](documentation-set.md) retient le
détail de configuration et les valeurs par appareil. Une capture vous montre l’hôte quoi qu’il en soit.

### 8.3 Transfert sur réseau local (pas un serveur public)

La synchronisation sur réseau local et le partage unidirectionnel sont de pair à pair entre deux appareils sur le même réseau
local (Ethernet ou Wi-Fi). Ils ne contactent aucun serveur public : aucun nom de serveur n'apparaît donc dans une
capture pour ce trafic — le pair est une adresse du sous-réseau local, pas un `sni` public.

L'appareil récepteur n'écoute que pendant qu'une fenêtre d'appairage de synchronisation ou de partage est ouverte, et uniquement sur
l'interface réseau locale. Ce n'est pas un serveur ouvert : il n'est pas joignable depuis Internet, et il
cesse d'écouter quand la fenêtre se ferme.

Le transfert utilise une poignée de main de session post-quantique et un chiffrement authentifié de chaque corps de message
(voir [cryptographie](cryptography.md)). Aucun contenu de coffre, aucune métadonnée d'entrée ni clé de coffre ne
circule en clair, et rien n'est envoyé sur Internet. Une version de protocole héritée retirée est
refusée plutôt qu'acceptée.

### 8.4 Résumer ce que l'application a réellement contacté

Collectez les noms de serveur distincts vus pendant une session :

```bash
jq -r '.connections[]?.sni' /tmp/zafonyx_only.jsonl | sort -u
```

Sous Windows, sur le fichier scratch écrit par la commande PowerShell du §6 :

```powershell
jq -r '.connections[]?.sni' "$env:TEMP\zafonyx_only.jsonl" | Sort-Object -Unique
```

Comparez le résultat avec les tableaux ci-dessus. Les entrées vides correspondent à des connexions sans
nom de serveur — DNS en clair, ou connexion faite à une adresse plutôt qu'à un nom — et ne constituent pas une preuve
concernant l'application dans un sens ou dans l'autre.

---

## 9. Une session comparable à la revendication

1. Démarrez la capture dans un terminal, en écrivant dans le fichier scratch.
2. Verrouillez l'application et laissez-la verrouillée une minute. Rien ne doit être envoyé pendant qu'elle reste au repos.
3. Déverrouillez, révélez une entrée et laissez rouler un code à usage unique. Chacun de ces gestes ne doit contacter
   rien ; il n'y a aucun serveur à contacter.
4. Déclenchez une action utilisant délibérément le réseau — une vérification de mise à jour, une vérification
   d'habilitation ou un rapport de plantage activé — et confirmez que le nom de serveur figure parmi les noms attendus du §8,
   et que c'est le seul type d'événement produisant un enregistrement.
5. Arrêtez la capture et lisez le fichier scratch.

---

## 10. Lire le résultat honnêtement

- **Rien capturé n'est une preuve de rien envoyé.** Une session courte échantillonne une fenêtre ; un
  calendrier que vous n'avez pas déclenché tombe en dehors.
- **Une connexion à une boutique de plateforme est attendue là où la plateforme en exige une.** L'habilitation
  est vérifiée auprès de la boutique qui l'a émise, comme décrit dans
  [protection des données](data-protection.md). La version monoposte vérifie en plus l'habilitation et les mises à jour
  auprès de ses propres points de terminaison, listés au §8.2.
- **Les rapports de plantage sont contrôlés par l'utilisateur.** Si vous les avez activés, un plantage peut produire une connexion
  qu'une session propre ne produirait pas.
- **Le moniteur n'est pas l'application.** L'attribution dépend de la lecture correcte de la table des processus
  par l'outil de capture ; une adresse étiquetée comme processus de l'application est une déclaration de cet outil.
- **L'attribution des processus diffère selon la plateforme.** Sur macOS, l'outil utilise l'interface de capture qui
  porte les métadonnées de processus. Sous Windows, il privilégie Event Tracing for Windows et se replie sur les
  tables de connexions du système lorsque le traçage n'est pas disponible — dans ce repli, un processus de très courte durée
  peut être manqué entre deux instantanés de table, et des lignes sans propriétaire de socket peuvent apparaître sans
  nom de processus. Un enregistrement sans nom de processus ne constitue pas une preuve concernant l'application dans un sens ou dans l'autre.
- **Ceci ne remplace pas le modèle de menace.** Voir [modèle de menace](threat-model.md) pour ce que
  le produit défend et ne défend pas.
