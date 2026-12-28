---
id: quotas
title: Quotas & Usage
---

Les applications web peuvent recevoir des requêtes provenant d'un grand nombre de clients différents, ce qui génère divers niveaux de trafic et de consommation de ressources. En l'absence de limites, une activité excessive de la part d'un ou plusieurs clients peut nuire aux performances et à la disponibilité du serveur Web.
Les quotas du serveur Web vous permettent de contrôler l'utilisation des ressources en limitant le trafic, les requêtes, les sessions actives, les sessions guest et les entity set REST. Les quotas peuvent être configurés au niveau global du serveur web (pour l'ensemble des sessions), au niveau des sessions par défaut (pour chaque nouvelle session) ou au niveau de la session REST en cours.

Setting relevant quotas requires knowing how your web server is actually used. To help you with this, 4D can measure the web server activity over the last 30 days: inbound and outbound data volumes, request counts, and peaks of active sessions, Guest sessions and REST entity sets. By analyzing these [usage measures](#recording-web-usage) over time, you can identify traffic peaks and typical volumes, and [define finer, better-calibrated quotas](#defining-quotas-from-web-usage) that protect the server without blocking legitimate traffic.

:::tip Articles de blog liés

[A 4D web server that knows when to say No](https://blog.4d.com/a-4d-web-server-that-knows-when-to-say-no/)  
[From real web traffic to the right web server quotas](https://blog.4d.com/from-real-web-traffic-to-the-right-web-server-quotas)

:::

## Conditions requises

Quota configuration and usage measurements require [scalable sessions](./sessions.md#enabling-web-sessions) to be enabled.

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

To choose appropriate values, you can [record the web server usage](#recording-web-usage) and analyze the traffic peaks and volumes observed over the last 30 days. You can then [derive recommended quotas from these measures](#defining-quotas-from-web-usage).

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

To reset a quota value, pass *Null* in the property, for example:

```4d
WEB Server.quotas.inBytesPerHour:=Null //resets the quota
```

Les compteurs de quotas sont stockés en mémoire pour chaque instance de 4D Server et ne sont pas partagés entre plusieurs instances du serveur.

### Serveurs Web des composants

Les quotas configurés pour le serveur Web d'un composant s'appliquent uniquement à ce serveur et sont indépendants des quotas configurés pour le serveur Web hôte ou pour d'autres serveurs Web de composants.

Le fichier de configuration [**HTTPQuotas.json**](#using-an-httpquotasjson-file) s'applique uniquement au serveur Web hôte. Les serveurs Web des composants doivent être configurés avec la propriété [`.quotas`](../API/WebServerClass.md#quotas) du serveur Web et/ou la propriété [`.quotas`](../API/SessionClass.md#quotas) de la session.

## Web usage

Usage measures are the basis for [defining your quotas](#defining-quotas-from-web-usage): they show the volumes and peaks actually reached by your web server, so that quotas can be set above normal activity and below the level that would overload the server.

### Recording web usage

Web usage recording is optional, and is disabled by default. To enable it, pass `recordUsage: True` in the *settings* parameter of the [`WebServer.start()`](../API/WebServerClass.md#start) function. When this option is set, usage is computed while the web server is running and is regularly saved on disk in JSON format, so that it is not lost when the web server is stopped or restarted.

```4d
var $settings:={recordUsage: True}
WEB Server.start($settings)
```

Web usage can be recorded for the host web server and for [component web servers](./webServerObject.md).

:::note

- Sent data volumes are computed **before** compression.
- If the usage file cannot be saved (read-only folder, no more disk space...), the same rules as for log files apply.
- If the persisted usage file is invalid or partially written when loaded at startup, it is rejected and an empty usage model is created.

:::

### Reading web usage

Call the [`WebServer.getUsage()`](../API/WebServerClass.md#getusage) function to get a `WebUsage` object. Usage can be read at any time, including when the web server is not launched.

```4d
var $usage:=WEB Server.getUsage()
```

### WebUsage object

The `WebUsage` object covers the **last 30 days**. It contains a `serverUsage` collection of 30 *day* objects, each of them containing an `hours` collection of 24 *hour* objects.

- Days and hours are ordered from the **oldest to the most recent**: the last day is at index 29 and the last hour is at index 23.
- Periods with no activity are kept, with zero values.

#### Day object

A day object provides the global activity of the day. These values are the sum of the 24 hour objects.

| Propriété                   | Type       | Description                            |
| --------------------------- | ---------- | -------------------------------------- |
| in.bytes    | Number     | Total bytes received during the day    |
| in.requests | Number     | Total requests received during the day |
| out.bytes   | Number     | Total bytes sent during the day        |
| hours                       | Collection | Collection of 24 hour objects          |

#### Hour object

An hour object provides the detailed activity of the hour.

| Propriété                             | Type   | Description                                                            |
| ------------------------------------- | ------ | ---------------------------------------------------------------------- |
| in.bytes              | Number | Total bytes received by the server                                     |
| in.requests           | Number | Total requests received by the server                                  |
| in.sessionBytes       | Number | Highest total of bytes received by a single session                    |
| in.sessionRequests    | Number | Highest total of requests received by a single session                 |
| in.peakMinuteBytes    | Number | Peak of bytes received during any one-minute interval                  |
| in.peakMinuteRequests | Number | Peak of requests received during any one-minute interval               |
| out.bytes             | Number | Total bytes sent by the server                                         |
| out.sessionBytes      | Number | Highest total of bytes sent by a single session                        |
| out.peakMinuteBytes   | Number | Peak of bytes sent during any one-minute interval                      |
| peakSessionEntitySetCount             | Number | Highest number of active entity sets observed in a single REST session |
| activeSessionsPeak                    | Number | Peak of active sessions                                                |
| activeGuestSessionsPeak               | Number | Peak of Guest sessions                                                 |

#### Exemple

Only 2 days out of 30 are represented.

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

## Defining quotas from web usage

Usage measures over the last 30 days let you analyze traffic volumes and peaks (per hour, per minute, per session) and therefore set quotas more precisely. Each usage value helps you set a quota:

| Web usage                   | Related quota                                                                                                                                                                    |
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

The [`WEB Quotas from usage`](../commands/web-quotas-from-usage) command analyzes a `WebUsage` object and returns recommended quotas, that you can then apply to the web server:

### Exemples

- You want to apply some selected quotas:

```4d
var $webServer:=WEB Server
var $usage:=$webServer.getUsage()

// Recommended quotas with a 20% safety margin
var $recommended:=WEB Quotas from usage($usage; 1.2)

$webServer.quotas.inBytesPerHour:=$recommended.inBytesPerHour
$webServer.quotas.nbSessions:=$recommended.nbSessions
```

- You want to automatically apply all recommended quotas:

```4d
var $usage; $recommendedQuotas: Object
var $prop: Text

$usage:=WEB Server.getUsage()
$recommendedQuotas:=WEB Quotas from usage($usage; 1.1)

For each($prop; $recommendedQuotas)
    WEB Server.quotas[$prop]:=$recommendedQuotas[$prop]
End for each
```

:::note

It is recommended that you set the quotas at web server startup (e.g. through the *settings* parameter of the [`start()`](../API/WebServerClass.md#start) function) once you have determined their optimal values by monitoring web usage.

:::

## Voir également

- [`WebServer.getUsage()`](../API/WebServerClass.md#getusage)
- [`WEB Quotas from usage`](../commands/web-quotas-from-usage)
- [`WebServer.quotas`](../API/WebServerClass.md#quotas)
- [`WebServer.start()`](../API/WebServerClass.md#start)
- [`Session.quotas`](../API/SessionClass.md#quotas)
- [`4D.QuotaManager`](../API/QuotaManagerClass.md)