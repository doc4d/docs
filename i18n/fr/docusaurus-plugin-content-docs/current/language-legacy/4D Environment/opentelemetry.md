---
id: opentelemetry
title: OpenTelemetry
slug: /commands/opentelemetry
displayed_sidebar: docs
---

<!-- REF #_command_.OpenTelemetry.Syntax -->**OpenTelemetry** : 4D.OpenTelemetry<!-- END REF -->
<!--REF #_command_.OpenTelemetry.Params-->
<div class="no-index">

| Paramètres | Type |  | Description |
| --- | --- | --- | --- |
| Résultat | [4D.OpenTelemetry](../../API/OpenTelemetryClass.md) | &#8592; | Connecteur OpenTelemetry |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Historique</summary>

|Release|Modifications|
|---|---|
|21 R6|Créée|

</details>
</div>

## Description

La commande `OpenTelemetry` <!-- REF #_command_.OpenTelemetry.Summary -->retourne l'objet `4D.OpenTelemetry` qui contrôle le connecteur OpenTelemetry de l'application<!-- END REF -->.

Le connecteur OpenTelemetry envoie des traces de l'application (appels à la base de données, appels de méthodes et de commandes, appels HTTP sortants, requêtes client/serveur, requêtes REST et web) à un collecteur OpenTelemetry ou dans un fichier. Pour une présentation générale, voir [Connecteur OpenTelemetry](../../Debugging/opentelemetry.md).

Avec l'objet [`4D.OpenTelemetry`](../../API/OpenTelemetryClass.md), vous pouvez :

- démarrer le connecteur avec une configuration, ou remplacer la configuration du connecteur en cours d'exécution ([`.start()`](../../API/OpenTelemetryClass.md#start)),
- arrêter le connecteur ([`.stop()`](../../API/OpenTelemetryClass.md#stop)) et savoir s'il est en cours d'exécution ([`.isRunning`](../../API/OpenTelemetryClass.md#isrunning)),
- créer vos propres spans ([`.startSpan()`](../../API/OpenTelemetryClass.md#startspan)) et ajouter des attributs au span courant ([`.setAttributes()`](../../API/OpenTelemetryClass.md#setattributes)).

Le connecteur est disponible avec 4D et 4D Server. Sur un 4D distant, `.start()` retourne une erreur.

## Exemple 1

Vous souhaitez tracer les requêtes REST et les appels à la base de données de l'application, et écrire les spans dans un fichier :

```4d
var $result : Object
$result:=OpenTelemetry.start({exporter: "file"; categories: {rest: True; database: True}})
If ($result.success)
	// the spans are written in the 4DOpenTelemetry.jsonl file of the Logs folder
End if
```

## Exemple 2

Vous souhaitez mesurer la création d'une facture dans un span dédié :

```4d
var $span : 4D.Span:=OpenTelemetry.startSpan("invoice"; {customerID: $customerID})
// ... code that creates the invoice
$span.end()
```

## Voir également

- [Classe OpenTelemetry](../../API/OpenTelemetryClass.md)
- [Classe Span](../../API/SpanClass.md)
- [Connecteur OpenTelemetry](../../Debugging/opentelemetry.md)
- [Fichiers d'historique](../../Debugging/debugLogFiles.md)

## Propriétés

|  |  |
| --- | --- |
| Numéro de commande | 1873 |
| Thread safe | oui |
