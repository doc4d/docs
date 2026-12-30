---
id: usage-history
title: Usage history
slug: /commands/usage-history
displayed_sidebar: docs
---

<!--REF #_command_.Usage history.Syntax-->**Usage history** : Collection<!-- END REF-->
<!--REF #_command_.Usage history.Params-->
<div class="no-index">

| Paramètre | Type |  | Description |
| --- | --- | --- | --- |
| Résultat | Collection | &#8592; | Un objet par heure avec les chiffres d'utilisation des licences et du trafic web de 4D Server, ou Null en dehors de 4D Server |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Historique</summary>

|Version|Changements|
|---|---|
|21 R6|Créé|

</details>
</div>

## Description

<!--REF #_command_.Usage history.Summary-->La commande **Usage history** retourne les chiffres horaires des licences 4D Client utilisées et du trafic web envoyé par 4D Server sur l'heure en cours et les 24 heures d'horloge qui la précèdent.<!-- END REF-->

Ce sont les chiffres affichés dans la [page Utilisation](../../ServerWindow/usage.md) de la fenêtre d'administration de 4D Server. Avec cette commande, vous pouvez les obtenir sur n'importe quel 4D Server, y compris un serveur exécuté en mode headless, par exemple pour les stocker ou pour les envoyer à vos propres outils de supervision.

:::note

Cette commande ne peut être exécutée que sur 4D Server, en mode interprété ou compilé : dans une procédure stockée, un process serveur ou une méthode projet ayant l'attribut [Exécuter sur serveur](../../Project/project-method-properties.md#execute-on-server). Elle retourne `Null`, sans erreur, lorsqu'elle est appelée depuis un autre contexte (4D distant, 4D monoposte, tool4d ou application fusionnée avec 4D Volume Desktop).

:::

### Heures

La commande retourne un objet par heure, triés par heure d'horloge (du plus ancien au plus récent) :

- Les heures sont des heures d'horloge (par exemple de 10:00 à 11:00) dans l'heure locale du serveur.
- L'heure en cours est partielle : ses chiffres couvrent la période allant du début de l'heure jusqu'au moment où la commande est appelée. Elle est généralement le dernier élément de la collection.
- La collection contient au maximum 25 éléments : l'heure en cours et les 24 heures d'horloge qui la précèdent. Lorsque le serveur a démarré il y a moins de 25 heures, le premier élément est l'heure pendant laquelle il a démarré, et ses chiffres commencent au démarrage du serveur.
- Les chiffres sont conservés en mémoire uniquement. Après un redémarrage du serveur, les chiffres mesurés avant le redémarrage ne sont plus retournés, sauf si un autre 4D Server est resté en cours d'exécution sur la même machine (voir [Serveurs sur la même machine](#servers-on-the-same-machine)).

Les changements de l'horloge locale sont gérés de la manière suivante :

- À la fin de l'heure d'été, l'heure d'horloge répétée constitue un seul élément, qui couvre 120 minutes.
- Au début de l'heure d'été, l'heure d'horloge sautée n'a pas d'élément.
- Après tout autre changement de l'horloge ou du fuseau horaire pendant que le serveur fonctionne, les chiffres sont affectés à l'heure de l'horloge locale courante. Les heures d'horloge sautées n'ont pas d'élément, et lorsque l'horloge revient à une heure déjà présente dans la collection, les chiffres sont ajoutés à cette heure.

### Objets retournés

Chaque objet de la collection possède les propriétés suivantes :

| Propriété | Type | Description |
| --- | --- | --- |
| time | Texte | Début de l'heure dans l'heure locale du serveur, au format ISO 8601 suivi du décalage UTC à ce début, par exemple "2026-12-15T10:00:00+01:00". Un décalage UTC nul est écrit "+00:00". |
| clients | Objet | Nombre maximal de licences utilisées simultanément pendant l'heure (voir ci-dessous) |
| clients.desktop | Numérique | Licences 4D Client utilisées par les sessions 4D distantes |
| clients.restAndSQL | Numérique | Licences 4D Client et 4D REST Only utilisées par toutes les autres sessions : sessions REST (y compris les sessions de [datastore distant](../../commands/open-datastore)), sessions SQL et sessions MCP |
| clients.writePro | Numérique | Licences 4D Write Pro utilisées par les utilisateurs 4D distants |
| clients.viewPro | Numérique | Licences 4D View Pro utilisées par les utilisateurs 4D distants |
| webBytesSent | Objet | Nombre d'octets envoyés par le serveur web pendant l'heure, par type de requête (voir ci-dessous) |
| webBytesSent.webDynamic | Numérique | Octets envoyés pour les requêtes web dynamiques : URLs `/4DACTION/` et `/4DSCRIPT/`, pages `.shtm` et `.shtml`, et requêtes traitées par la méthode base `On Web Connection` |
| webBytesSent.webStatic | Numérique | Octets envoyés pour les requêtes web statiques : fichiers du dossier web, et fichiers chargés par les pages Qodly (URLs `/$lib/` et `/$shared/`) |
| webBytesSent.rest | Numérique | Octets envoyés pour les [requêtes REST](../../REST/gettingStarted.md), y compris les requêtes de datastore distant, les appels REST des pages Qodly et les [gestionnaires de requêtes HTTP](../../WebServer/http-request-handler.md) |
| webBytesSent.soap | Numérique | Octets envoyés pour les requêtes SOAP (services web publiés par 4D) |
| webBytesSent.mcp | Numérique | Octets envoyés pour les requêtes adressées au serveur MCP de 4D |
| webBytesSent.total | Numérique | Somme des cinq types ci-dessus |

Chaque propriété de `clients` et de `webBytesSent` est toujours présente et contient un nombre (0 lorsque rien n'a été utilisé ou envoyé).

#### clients

Les valeurs de `clients` sont des pics, et non des totaux cumulés : pour chaque heure, une valeur est le nombre maximal de licences de son type utilisées simultanément à un moment quelconque de cette heure. Une licence utilisée pendant l'heure est comptée, même si elle a été prise avant le début de l'heure ou libérée avant sa fin.

- Une licence 4D Write Pro (ou 4D View Pro) est utilisée lorsqu'un utilisateur 4D distant ouvre un formulaire contenant une zone 4D Write Pro (ou 4D View Pro).
- Une session SQL qui utilise un produit serveur SQL de la licence au lieu d'une licence 4D Client n'est pas comptée.
- Le chiffre "4D Client (total)" de la [page Utilisation](../../ServerWindow/usage.md) n'est pas retourné : il correspond à `desktop` + `restAndSQL` de l'heure (voir l'[exemple 5](#example-5)).

#### webBytesSent

Les valeurs de `webBytesSent` sont uniquement les octets envoyés *pendant* l'heure. Pour obtenir les octets envoyés sur plusieurs heures, additionnez les valeurs de ces heures (voir l'[exemple 2](#example-2)).

- Les octets comptés pour une réponse sont tous les octets que 4D écrit pour elle : ligne de statut, en-têtes et corps (y compris un corps chunked). Pour une réponse compressée, c'est la taille compressée qui est comptée ; en HTTPS, les octets sont comptés avant le chiffrement.
- Les octets reçus ne sont pas comptés.
- Une requête rejetée (par exemple avec le statut 401, 403, 404, 429 ou 503, ou une requête rejetée par une [règle HTTP](../../WebServer/http-rules.md)) est comptée dans le type de son URL, comme une requête acceptée. Une requête portant sur un fichier auquel le serveur web statique ne peut pas répondre (sauf une URL `/$lib/` ou `/$shared/`, voir ci-dessous) est comptée dans `webDynamic` lorsque la méthode base `On Web Authentication` ou `On Web Connection` existe, et dans `webStatic` sinon.
- Une requête utilisant une méthode HTTP que 4D ne connaît pas (par exemple `FOO`), que 4D rejette avec le statut 501, est comptée dans le type déterminé par sa seule URL : par exemple `rest` pour `/rest/$catalog`, `webDynamic` pour `/4DACTION/...`, `mcp` pour une URL MCP, et `webStatic` pour toute autre URL, même lorsque la méthode base `On Web Connection` existe.
- Toute réponse à une URL `/$lib/` ou `/$shared/` (le moteur de rendu et les autres fichiers que les pages Qodly chargent depuis le serveur) est comptée dans `webStatic`, y compris pour un fichier manquant (404), que la méthode base `On Web Authentication` ou `On Web Connection` existe ou non et quelle que soit la licence web (voir l'[exemple 7](#example-7)). Les appels REST des pages Qodly sont comptés dans `rest`.
- Les serveurs web des composants sont comptés avec le serveur web du projet hôte.
- Les octets envoyés par les connexions client/serveur des applications 4D distantes, par les connexions SQL, par le Web Administration Server, par le débogueur distant et par les connexions WebSocket (y compris la requête qui les ouvre) ne sont pas comptés.

:::note

Lorsqu'une méthode base web existe et que la licence web accepte le client, la [collecte des données](../../Admin/data-collect.md) compte une réponse 404 à une URL `/$lib/` ou `/$shared/` dans son compteur `webServer`, tandis que la commande `Usage history` la compte dans `webStatic`.

:::

### Serveurs sur la même machine {#servers-on-the-same-machine}

Plusieurs applications 4D Server de même version majeure et de même type de release (R ou LTS) exécutées sur la même machine partagent leurs chiffres. Sur chacun de ces serveurs, la commande retourne les chiffres de tous ces serveurs additionnés, dans une seule collection (elle ne retourne pas de chiffres par serveur) :

- Les valeurs de `webBytesSent` sont la somme des octets envoyés par tous les serveurs.
- Les valeurs de `clients` sont le nombre maximal de licences utilisées simultanément par l'ensemble des serveurs.
- Les heures d'un serveur qui a été quitté restent dans les chiffres tant qu'elles se trouvent dans la fenêtre de 25 heures. Il en va de même pour l'exécution précédente d'un serveur redémarré, tant qu'un autre serveur est resté en cours d'exécution entre-temps. Un serveur démarré après les autres retourne également les heures antérieures à son propre démarrage.
- Les chiffres des heures complètes sont identiques sur tous ces serveurs au plus tard 5 secondes après la fin de l'heure. Pour l'heure en cours, les chiffres des autres serveurs datent d'au plus 5 secondes.
- Lorsque le dernier serveur en cours d'exécution est quitté, les chiffres partagés sont perdus : le prochain serveur qui démarre ne retourne que ses propres chiffres.

Un serveur ne retourne que ses propres chiffres lorsqu'il est seul sur la machine, lorsqu'il est généré en tant qu'[application d'évaluation](../../Desktop/building.md#evaluation-application) ou lorsqu'il ne peut pas accéder aux chiffres partagés. Les serveurs des releases antérieures ne sont jamais comptés.

## Exemple 1

Vous souhaitez lire les chiffres de l'heure en cours :

```4d
var $history:=Usage history
If ($history#Null)  // Null when not called on 4D Server
	var $current : Object:=$history[$history.length-1]
	// $current.time is, for example, "2026-12-15T10:00:00+01:00"
	// $current.clients.desktop: highest number of remote 4D licenses used at the same time since 10:00
	// $current.webBytesSent.rest: bytes sent for REST requests since 10:00
End if
```

## Exemple 2 {#example-2}

Vous souhaitez obtenir le trafic REST et le pic de licences REST et SQL sur les heures retournées :

```4d
var $history:=Usage history
var $restBytes:=$history.sum("webBytesSent.rest")  // bytes sent for REST requests over the window
var $restPeak:=$history.max("clients.restAndSQL")  // highest hourly peak of REST, SQL and MCP licenses
```

## Exemple 3

Vous souhaitez obtenir les chiffres depuis un 4D distant. Vous créez une méthode projet `GetUsageHistory` ayant l'attribut [Exécuter sur serveur](../../Project/project-method-properties.md#execute-on-server) :

```4d
// GetUsageHistory project method (Execute on Server)
#DECLARE() : Collection
return Usage history
```

Sur le 4D distant, vous appelez la méthode. Appeler `Usage history` directement sur le 4D distant retournerait `Null` :

```4d
var $history:=GetUsageHistory  // the figures of the server
```

## Exemple 4

Vous souhaitez conserver les chiffres au-delà de 24 heures. Dans une procédure stockée exécutée sur le serveur, vous enregistrez dans un fichier l'heure qui vient de se terminer :

```4d
var $history:=Usage history
If ($history.length>1)
	var $lastHour : Object:=$history[$history.length-2]  // the last complete hour
	var $file:=File("/LOGS/usageHistory.jsonl")
	var $content:=$file.exists ? $file.getText() : ""
	$file.setText($content+JSON Stringify($lastHour)+"\n")
End if
```

## Exemple 5 {#example-5}

Vous souhaitez obtenir la valeur "4D Client (total)" de chaque heure, telle qu'affichée dans la page Utilisation :

```4d
var $history:=Usage history
var $hour : Object
For each ($hour; $history)
	$hour.clientsTotal:=$hour.clients.desktop+$hour.clients.restAndSQL  // for example 14 + 6 = 20
End for each
```

## Exemple 6

Vous souhaitez obtenir le trafic REST cumulé de chaque heure, tel que dessiné dans la catégorie **Trafic web** de la page Utilisation :

```4d
var $history:=Usage history
var $cumulated:=0
var $hour : Object
For each ($hour; $history)
	$cumulated+=$hour.webBytesSent.rest
	$hour.restCumulated:=$cumulated  // bytes sent for REST from the first hour to this one
End for each
```

## Exemple 7 {#example-7}

Dans une procédure stockée sur le serveur, vous vérifiez qu'une requête portant sur un fichier Qodly manquant est comptée dans le trafic web statique, même lorsque la méthode base `On Web Connection` existe :

```4d
var $before:=Usage history
var $response : Text
var $status:=HTTP Get("http://localhost/$lib/missing.js"; $response)  // $status is 404
var $after:=Usage history
var $added:=$after[$after.length-1].webBytesSent.webStatic-$before[$before.length-1].webBytesSent.webStatic
// $added is the size of the 404 response; webBytesSent.webDynamic is unchanged
```

## Voir également

[Page Utilisation](../../ServerWindow/usage.md)<br/>
[License info](../../commands/license-info)<br/>
[License usage](../../commands/license-usage)<br/>
[WEB Get server info](../../commands/web-get-server-info)

## Propriétés

|  |  |
| --- | --- |
| Numéro de commande | 1873 |
| Thread safe | yes |
