---
id: quotas
title: Quotas & Utilisation
---

Les applications web peuvent recevoir des requêtes provenant d'un grand nombre de clients différents, ce qui génère divers niveaux de trafic et de consommation de ressources. En l'absence de limites, une activité excessive de la part d'un ou plusieurs clients peut nuire aux performances et à la disponibilité du serveur Web.
Les quotas du serveur Web vous permettent de contrôler l'utilisation des ressources en limitant le trafic, les requêtes, les sessions actives, les sessions guest et les entity set REST. Les quotas peuvent être configurés au niveau global du serveur web (pour l'ensemble des sessions), au niveau des sessions par défaut (pour chaque nouvelle session) ou au niveau de la session REST en cours.

Pour définir des quotas adaptés, il faut connaître l'utilisation réelle de votre serveur web. Pour vous aider dans cette tâche, 4D peut mesurer l'activité du serveur web au cours des 30 derniers jours : volumes de données entrantes et sortantes, nombre de requêtes, ainsi que pics de sessions actives, de sessions Guest et d'entity sets REST. En analysant ces [mesures d'usage](#recording-web-usage) au fil du temps, vous pouvez identifier les pics de trafic et les volumes habituels, et [définir des quotas plus précis et mieux adaptés](#defining-quotas-from-web-usage) qui protègent le serveur sans bloquer le trafic légitime.

:::tip Articles de blog liés

[Un serveur web 4D qui sait quand dire non](https://blog.4d.com/fr/a-4d-web-server-that-knows-when-to-say-no/)  
[Du trafic web réel aux quotas adaptés pour les serveurs web](https://blog.4d.com/fr/from-real-web-traffic-to-the-right-web-server-quotas)

:::

## Conditions requises

La configuration des quotas et la mesure de l'utilisation du serveur Web nécessitent l'activation des [sessions évolutives](./sessions.md#enabling-web-sessions).

## Configurer les quotas

### Au démarrage

Au démarrage, vous pouvez configurer les quotas via la propriété `quotas` passée à [`WebServer.start()`](../API/WebServerClass.md#start) pour le serveur Web hôte ou un serveur Web de composant. Pour le serveur Web hôte uniquement, vous pouvez également charger les quotas à partir d'un fichier **HTTPQuotas.json** stocké dans le dossier [`Project/Sources`](../Project/architecture.md#sources).

#### Utilisation de la propriété `quotas`

Les quotas peuvent être définis à l'aide de la propriété `quotas` du paramètre *settings* transmis à la fonction [`start()`](../API/WebServerClass.md#start).

```4d

var $quotas:={}
$quotas.inBytesPerMin:=20000000

WEB Server().start({quotas: $quotas})
```

#### Utilisation d'un fichier HTTPQuotas.json

Pour le serveur Web hôte, vous pouvez créer un fichier **HTTPQuotas.json** et l'enregistrer dans le dossier [`Project/Sources`](../Project/architecture.md#sources). Ce fichier est chargé au démarrage par le serveur Web hôte. Le fichier doit contenir un objet JSON dont les propriétés sont les [noms des propriétés de quotas](../API/QuotaManagerClass.md) :

```json title="/Project/Sources/HTTPQuotas.json"
{
    "inBytesPerHour": 100000000,
    "inBytesPerHourPerSession": 10000000,
    "nbRequestsPerMin": 1000,
    "nbRequestsPerMinPerSession": 100
}
```

Si le fichier **HTTPQuotas.json** contient du code JSON mal formé, le serveur Web ne démarre pas et renvoie l'erreur *551 - JSON malformed*.

Si `settings.quotas` est fourni au démarrage du serveur Web, le fichier **HTTPQuotas.json** est ignoré.

### A l'exécution

Dans un serveur Web en cours d'exécution, vous pouvez modifier les quotas via la propriété [`WebServer.quotas`](../API/WebServerClass.md#quotas). Les modifications s'appliquent à l'activité ultérieure du serveur Web ; les quotas par défaut des sessions s'appliquent aux nouvelles sessions créées après la mise à jour de la valeur du quota.

### Quotas de session REST courante

La propriété [`Session.quotas`](../API/SessionClass.md#quotas) permet de configurer les quotas pour la session REST courante. Elle fournit les valeurs d'utilisation courantes et vous permet de configurer les limites des entity sets et les délais d'expiration de la session REST. Ces quotas sont distincts des quotas par défaut des sessions configurés via [`WebServer.quotas`](../API/WebServerClass.md#quotas), qui s'appliquent lors de la création de nouvelles sessions Web.

### Exemple

L'exemple suivant permet de configurer les quotas du serveur web au démarrage pour une application interne utilisée par une vingtaine de personnes de manière occasionnelle :

```4d

var $quotas:={}
var $webServer : Object:=WEB Server

// Nombre maximal d'octets en entrée acceptés par fenêtre d'une minute sur le serveur web
$quotas.inBytesPerMin:=20000000

// Nombre maximal d’octets en sortie envoyés par session au cours d’une fenêtre d’une minute
$quotas.outBytesPerMinPerSession:=10000000

// Nombre maximal de sessions actives sur le serveur web
$quotas.nbSessions:=50

// Nombre maximal de sessions non authentifiées sur le serveur web
$quotas.nbGuestSessions:=10

// Nombre maximal de requêtes acceptées par minute sur le serveur web
$quotas.nbRequestsPerMin:=500

// Nombre maximal de requêtes acceptées par le serveur web sur une période d’une heure
$quotas.nbRequestsPerHour:=20000

// Démarrage du serveur web
$webServer.start({quotas: $quotas})
```

Pour choisir des valeurs adaptées, vous pouvez [enregistrer l'activité du serveur web](#recording-web-usage) et analyser les pics et les volumes de trafic observés au cours des 30 derniers jours. Vous pouvez ensuite [déterminer les quotas recommandés à partir de ces indicateurs](#defining-quotas-from-web-usage).

## Application des quotas

Pour chaque requête entrante, le serveur Web vérifie les quotas lors du prétraitement, avant l'appel de la méthode base [`On Web Connection`](./httpRequests.md#on-web-connection) (si elle est définie) :

1. Si un quota de session est configuré, c'est celui-ci qui est vérifié en premier.
2. Si la requête est acceptée, le quota global du serveur est vérifié.
3. Si les deux vérifications sont satisfaites, la demande est traitée.

Si l'un ou l'autre de ces quotas est dépassé, la requête est rejetée avec une réponse **HTTP 429 Too Many Requests**. Aucun process Web n'est créé et la méthode [`On Web Connection`](./httpRequests.md#on-web-connection) n'est pas appelée (si elle est définie).

Si le quota d'octets de sortie est dépassé pendant l'envoi d'une réponse, la requête en cours est interrompue. Les règles de prétraitement ci-dessus s'appliquent à la requête suivante dans la même fenêtre temporelle.

### Réponses de limitation de débit

Les quotas de limitation de débit s'appuient sur des fenêtres horaires définies. Lorsqu'un quota est atteint, les requêtes suivantes sont rejetées jusqu'à la fin de la fenêtre courante d'une minute ou d'une heure. La réponse **HTTP 429 Too Many Requests** comprend un en-tête `Retry-After` indiquant le délai à respecter avant d'envoyer une nouvelle requête.

Lorsqu'un des quotas simultanés (`nbSessions`, `nbGuestSessions` et `nbEntitySetsPerSession`) est atteint, la réponse comprend un en-tête `Retry-After` vide jusqu'à ce que le quota ne soit plus atteint.

Les limites d'octets en entrée s'appliquent à l'ensemble des données reçues pour une requête, y compris ses en-têtes et son corps. Les limites d'octets en sortie sont calculées par rapport à la taille non compressée de la réponse, quels que soient les paramètres de compression du serveur Web.

### Valeurs des quotas

Les limites de quota doivent être des nombres entiers positifs. Une valeur *Undefined* signifie que le quota n'est pas configuré et n'est pas appliqué. Si vous définissez une valeur de quota égale à zéro ou à un nombre négatif, une erreur se produit et la valeur de quota existante reste inchangée.

Pour réinitialiser la valeur d'un quota, attribuez la valeur *Null* à la propriété, par exemple :

```4d
WEB Server.quotas.inBytesPerHour:=Null // réinitialise le quota
```

Les compteurs de quotas sont stockés en mémoire pour chaque instance de 4D Server et ne sont pas partagés entre plusieurs instances du serveur.

### Serveurs Web des composants

Les quotas configurés pour le serveur Web d'un composant s'appliquent uniquement à ce serveur et sont indépendants des quotas configurés pour le serveur Web hôte ou pour d'autres serveurs Web de composants.

Le fichier de configuration [**HTTPQuotas.json**](#using-an-httpquotasjson-file) s'applique uniquement au serveur Web hôte. Les serveurs Web des composants doivent être configurés avec la propriété [`.quotas`](../API/WebServerClass.md#quotas) du serveur Web et/ou la propriété [`.quotas`](../API/SessionClass.md#quotas) de la session.

## Usage Web

Les mesures de l'usage servent de base à la [définition de vos quotas](#defining-quotas-from-web-usage) : elles indiquent les volumes et les pics réellement atteints par votre serveur web, ce qui permet de fixer des quotas supérieurs à l'activité normale et inférieurs au niveau susceptible de surcharger le serveur.

### Enregistrement de l'activité du serveur Web

L'enregistrement de l'activité du serveur web est facultatif et désactivé par défaut. Pour l'activer, passez `recordUsage: True` dans le paramètre *settings* de la fonction [`WebServer.start()`](../API/WebServerClass.md#start). Lorsque cette option est activée, les statistiques d'utilisation sont calculées pendant le fonctionnement du serveur web et régulièrement enregistrées sur le disque au format JSON, afin qu'elles ne soient pas perdues en cas d'arrêt ou de redémarrage du serveur web.

```4d
var $settings:={recordUsage: True}
WEB Server.start($settings)
```

L'activité Web peut être enregistrée pour le serveur Web hôte et pour les [serveurs Web des composants](./webServerObject.md).

:::note

- Les volumes de données envoyées sont calculés **avant** compression.
- Si le fichier d'utilisation ne peut pas être enregistré (dossier en lecture seule, espace disque insuffisant...), les mêmes règles que pour les fichiers journaux s'appliquent.
- Si le fichier d'utilisation persistant n'est pas valide ou n'est que partiellement écrit lors de son chargement au démarrage, il est rejeté et un fichier d'utilisation vide est créé.

:::

### Lecture de l'usage Web

Appelez la fonction [`WebServer.getUsage()`](../API/WebServerClass.md#getusage) pour obtenir un objet `WebUsage`. Il est possible de consulter les statistiques d'utilisation à tout moment, même lorsque le serveur Web n'est pas démarré.

```4d
var $usage:=WEB Server.getUsage()
```

### Objet WebUsage

L'objet `WebUsage` couvre les **30 derniers jours**. Il contient une collection `serverUsage` de 30 objets *jour*, chacun d'entre eux contenant une collection `hours` de 24 objets *heure*.

- Les jours et les heures sont classés du **plus ancien au plus récent** : le dernier jour se trouve à l'indice 29 et la dernière heure à l'indice 23.
- Les périodes sans activité sont conservées, avec des valeurs égales à zéro.

#### Objet jour

Un objet jour fournit l'activité globale de la journée. Ces valeurs correspondent à la somme des objets sur 24 heures.

| Propriété                   | Type       | Description                                            |
| --------------------------- | ---------- | ------------------------------------------------------ |
| in.bytes    | Number     | Nombre total d'octets reçus au cours de la journée     |
| in.requests | Number     | Nombre total de requêtes reçues au cours de la journée |
| out.bytes   | Number     | Nombre total d'octets envoyés au cours de la journée   |
| hours                       | Collection | Collection de 24 objets heures                         |

#### Objet heure

Un objet heure fournit l'activité détaillée de l'heure.

| Propriété                             | Type   | Description                                                                    |
| ------------------------------------- | ------ | ------------------------------------------------------------------------------ |
| in.bytes              | Number | Nombre total d'octets reçus par le serveur                                     |
| in.requests           | Number | Nombre total de requêtes reçues par le serveur                                 |
| in.sessionBytes       | Number | Nombre maximal d'octets reçus au cours d'une même session                      |
| in.sessionRequests    | Number | Nombre maximal de requêtes reçues au cours d'une seule session                 |
| in.peakMinuteBytes    | Number | Pic du nombre d'octets reçus au cours d'un intervalle d'une minute             |
| in.peakMinuteRequests | Number | Pic du nombre de requêtes reçues au cours d'un intervalle d'une minute         |
| out.bytes             | Number | Nombre total d'octets envoyés par le serveur                                   |
| out.sessionBytes      | Number | Nombre maximal d'octets envoyés au cours d'une même session                    |
| out.peakMinuteBytes   | Number | Pic d'octets envoyés pendant n'importe quel intervalle d'une minute            |
| peakSessionEntitySetCount             | Number | Nombre maximal d'entity sets actifs observés au cours d'une seule session REST |
| activeSessionsPeak                    | Number | Pic de sessions actives                                                        |
| activeGuestSessionsPeak               | Number | Pic des sessions guest                                                         |

#### Exemple

Seuls 2 jours sur 30 sont représentés.

```json
{
  "serverUsage": [
    {
      "in": {
        "bytes": 200000,
        "requests": 450
      },
      "out": {
        "bytes": 250000
      },
      "hours": [
        {
          "in": {
            "bytes": 1000,
            "sessionBytes": 10,
            "requests": 50,
            "sessionRequests": 10,
            "peakMinuteBytes": 50,
            "peakMinuteRequests": 5
          },
          "out": {
            "bytes": 2000,
            "sessionBytes": 10,
            "peakMinuteBytes": 500
          },
          "peakSessionEntitySetCount": 2000,
          "activeSessionsPeak": 100,
          "activeGuestSessionsPeak": 10
        },
        {
          "in": {
            "bytes": 1052,
            "sessionBytes": 10,
            "requests": 50,
            "sessionRequests": 10,
            "peakMinuteBytes": 52,
            "peakMinuteRequests": 5
          },
          "out": {
            "bytes": 2100,
            "sessionBytes": 10,
            "peakMinuteBytes": 525
          },
          "peakSessionEntitySetCount": 500,
          "activeSessionsPeak": 5,
          "activeGuestSessionsPeak": 2
        }
        // ... Until hour 24
      ]
    },
    {
      "in": {
        "bytes": 50000,
        "requests": 4000
      },
      "out": {
        "bytes": 300000
      },
      "hours": [
        {
          "in": {
            "bytes": 3000,
            "sessionBytes": 10,
            "requests": 100,
            "sessionRequests": 10,
            "peakMinuteBytes": 100,
            "peakMinuteRequests": 5
          },
          "out": {
            "bytes": 1000,
            "sessionBytes": 10,
            "peakMinuteBytes": 30
          },
          "peakSessionEntitySetCount": 200,
          "activeSessionsPeak": 200,
          "activeGuestSessionsPeak": 10
        },
        {
          "in": {
            "bytes": 2150,
            "sessionBytes": 10,
            "requests": 100,
            "sessionRequests": 10,
            "peakMinuteBytes": 105,
            "peakMinuteRequests": 5
          },
          "out": {
            "bytes": 1050,
            "sessionBytes": 10,
            "peakMinuteBytes": 31
          },
          "peakSessionEntitySetCount": 1000,
          "activeSessionsPeak": 5,
          "activeGuestSessionsPeak": 3
        }
                // ... Until hour 24
      ]
    }
    // ... Until day 30
  ]
}
```

## Définition des quotas à partir de l'usage Web

Les mesure de l'usage des 30 derniers jours vous permettent d'analyser les volumes de trafic et les pics (par heure, par minute, par session) et, par conséquent, de définir des quotas avec plus de précision. Chaque valeur d'usage vous aide à définir un quota :

| Usage Web                   | Quota correspondant                                                                                                                                                              |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `in.bytes`                  | [`inBytesPerHour`](../API/QuotaManagerClass.md#inbytesperhour)                                                                                                                   |
| `in.peakMinuteBytes`        | [`inBytesPerMin`](../API/QuotaManagerClass.md#inbytespermin)                                                                                                                     |
| `out.bytes`                 | [`outBytesPerHour`](../API/QuotaManagerClass.md#outbytesperhour)                                                                                                                 |
| `out.peakMinuteBytes`       | [`outBytesPerMin`](../API/QuotaManagerClass.md#outbytespermin)                                                                                                                   |
| `in.requests`               | [`nbRequestsPerHour`](../API/QuotaManagerClass.md#nbrequestsperhour)                                                                                                             |
| `in.peakMinuteRequests`     | [`nbRequestsPerMin`](../API/QuotaManagerClass.md#nbrequestspermin)                                                                                                               |
| `activeSessionsPeak`        | [`nbSessions`](../API/QuotaManagerClass.md#nbsessions)                                                                                                                           |
| `activeGuestSessionsPeak`   | [`nbGuestSessions`](../API/QuotaManagerClass.md#nbguestsessions)                                                                                                                 |
| `in.sessionBytes`           | [`inBytesPerHourPerSession`](../API/QuotaManagerClass.md#inbytesperhourpersession), [`inBytesPerMinPerSession`](../API/QuotaManagerClass.md#inbytesperminpersession)             |
| `out.sessionBytes`          | [`outBytesPerHourPerSession`](../API/QuotaManagerClass.md#outbytesperhourpersession), [`outBytesPerMinPerSession`](../API/QuotaManagerClass.md#outbytesperminpersession)         |
| `in.sessionRequests`        | [`nbRequestsPerHourPerSession`](../API/QuotaManagerClass.md#nbrequestsperhourpersession), [`nbRequestsPerMinPerSession`](../API/QuotaManagerClass.md#nbrequestsperminpersession) |
| `peakSessionEntitySetCount` | [`nbEntitySetsPerSession`](../API/QuotaManagerClass.md#nbentitysetspersession)                                                                                                   |

La commande [`WEB Quotas from usage`](../commands/web-quotas-from-usage) analyse un objet `WebUsage` et retourne les quotas recommandés, que vous pouvez ensuite appliquer au serveur web :

### Exemples

- Vous souhaitez appliquer automatiquement tous les quotas recommandés :

```4d
var $usage; $recommendedQuotas: Object

$usage:=WEB Server.getUsage()
$recommendedQuotas:=WEB Quotas from usage($usage; 1.5)

WEB Server.start({quotas: $recommendedQuotas})

```

- Vous souhaitez appliquer certains quotas uniquement :

```4d
var $usage; $recommendedQuotas: Object

$usage:=WEB Server.getUsage()

// Quotas recommandés avec une marge de sécurité de 20 %
var $recommendedQuotas:=WEB Quotas from usage($usage; 1.2)

WEB Server.quotas.inBytesPerHour:=$recommendedQuotas.inBytesPerHour
WEB Server.quotas.nbSessions:=$recommendedQuotas.nbSessions
```

:::note

Il est recommandé de définir les quotas au démarrage du serveur web (par exemple via le paramètre *settings* de la fonction [`start()`](../API/WebServerClass.md#start)) une fois que vous aurez déterminé leurs valeurs optimales en surveillant l'utilisation du site web.

:::

## Voir également

- [`WebServer.getUsage()`](../API/WebServerClass.md#getusage)
- [`WEB Quotas from usage`](../commands/web-quotas-from-usage)
- [`WebServer.quotas`](../API/WebServerClass.md#quotas)
- [`WebServer.start()`](../API/WebServerClass.md#start)
- [`Session.quotas`](../API/SessionClass.md#quotas)
- [`4D.QuotaManager`](../API/QuotaManagerClass.md)