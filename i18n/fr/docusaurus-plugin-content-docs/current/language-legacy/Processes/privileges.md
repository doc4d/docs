---
id: privileges
title: Privileges
slug: /commands/privileges
displayed_sidebar: docs
---

<!-- REF #_command_.Privileges.Syntax -->**Privileges** : 4D.Privileges<!-- END REF -->
<!-- REF #_command_.Privileges.Params -->
<div class="no-index">

| Paramètre | Type |  | Description |
| --- | --- | --- | --- |
| Résultat | [4D.Privileges](../../API/PrivilegesClass.md) | &#8592; | Objet Privileges de l'application |
</div>
<!-- END REF -->

<div class="no-index">
<details><summary>Historique</summary>

|Version|Changements|
|---|---|
|21 R6|Créé|

</details>
</div>

## Description

<!-- REF #_command_.Privileges.Summary -->La commande **Privileges** retourne l'objet `4D.Privileges` de l'application.<!-- END REF -->

Utilisez cet objet pour définir des [privilèges, rôles et permissions](../../ORDA/privileges.md) par code, en plus de ceux du fichier [`roles.json`](../../ORDA/privileges.md#rolesjson-file), et pour lire la définition en vigueur :

- [`Privileges.setDefinition()`](../../API/PrivilegesClass.md#setdefinition)
- [`Privileges.getDefinition()`](../../API/PrivilegesClass.md#getdefinition)

Il existe un seul objet `4D.Privileges` par application : la commande retourne toujours le même objet, quel que soit le process appelant ou la session appelante. Lorsqu'elle est appelée depuis le code d'un composant, l'objet gère la définition de l'application hôte.

:::note

Les fonctions de l'objet `4D.Privileges` ne peuvent pas être appelées sur un client 4D distant (une erreur est retournée). Appelez-les depuis du code exécuté sur 4D Server ou sur 4D monoposte.

:::

## Exemple

Vous souhaitez autoriser uniquement les sessions disposant du privilège "Accounting" à lire la dataclass *Invoice* :

```4d
var $definition : Object:={}
$definition.privileges:=[{privilege: "Accounting"; includes: []}]
$definition.permissions:={allowed: [{applyTo: "Invoice"; type: "dataclass"; read: ["Accounting"]}]}

Privileges.setDefinition($definition)
```

## Voir aussi

[Définir les permissions par code](../../ORDA/privileges.md#defining-permissions-by-code)  
[API Privileges](../../API/PrivilegesClass.md)  
[Session](../commands/session)  

## Propriétés

|  |  |
| --- | --- |
| Numéro de commande | 1873 |
| Thread safe | oui |
