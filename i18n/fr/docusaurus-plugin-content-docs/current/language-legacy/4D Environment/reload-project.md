---
id: reload-project
title: RELOAD PROJECT
slug: /commands/reload-project
displayed_sidebar: docs
---

<!--REF #_command_.RELOAD PROJECT.Syntax-->**RELOAD PROJECT** ( {*sync* : Boolean} )<!-- END REF-->
<!--REF #_command_.RELOAD PROJECT.Params-->
<div class="no-index">

| Paramètre | Type |  | Description |
| --- | --- | --- | --- |
| sync | Boolean | &#8594; | Vrai pour attendre que le projet soit rechargé (par défaut Faux : exécution asynchrone) |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Historique</summary>

|Version|Changements|
|---|---|
|21 R6|Prise en charge du paramètre *sync* et rechargement des composants éditables|
|18 R4|Créé|

</details>
</div>

## Description 

<!--REF #_command_.RELOAD PROJECT.Summary-->La commande **RELOAD PROJECT** recharge les définitions du fichier source (méthodes, formulaires, etc.) à partir du disque, pour le projet en cours d'exécution et tous ses composants éditables chargés (le cas échéant) dans l'environnement 4D courant<!-- END REF-->. 


Cette commande peut être utilisée uniquement avec des projets 4D exécutés en **mode interprété**. Les [composants éditables](../../Extensions/develop-components.md#editing-components) rechargés sont les composants chargés en mode interprété dont le code source est disponible et stocké localement. Les autres composants (compilés, .4dz ou téléchargés par le gestionnaire de dépendances) ne sont pas rechargés.


Généralement, un projet est [automatiquement rechargé](../../GettingStarted/creating.md#saving-changes) lorsque l'IDE 4D détecte des modifications dans les fichiers source. L'appel de la commande **RELOAD PROJECT** est nécessaire lorsque les mécanismes de rechargement automatique du projet ne s'appliquent pas, c'est-à-dire, dans les contextes suivants : 

* Le projet est exécuté par le 4D Server ou 4D Developer et les fichiers source sont modifiés par un moyen externe, tel qu'une action *pull* depuis un répertoire de gestion de version ; et vous ne pouvez pas (ou vous ne souhaitez pas) déplacer manuellement la fenêtre de l'application, car vous souhaitez, par exemple, que l'exécution soit automatique.
* le projet est exécuté par 4D Server en [mode headless](../../Admin/cli.md) et les fichiers source ont été modifiés.


:::note

**RELOAD PROJECT** ne recharge pas les définitions de structure de la base de données. Si un nouveau champ a été ajouté par exemple, vous devez redémarrer le projet pour que la modification soit prise en compte.

:::

Par défaut, l'exécution de la commande est asynchrone. Si vous passez **True** dans le paramètre *sync*, la commande attend que le projet et tous ses composants soient rechargés avant de rendre la main. Ce mode d'exécution permet notamment de s'assurer que le code exécuté ensuite utilise les versions à jour des composants.  


Si l'environnement de développement (Design) n'est pas disponible (par exemple si le projet a été démarré en mode Application), la commande ne fait que vider le cache de toutes les méthodes chargées ; elles sont ensuite rechargées la prochaine fois qu'elles sont appelées. Les fichiers et formulaires ajoutés ou supprimés ne sont pas pris en compte. Dans ce contexte, la commande est toujours synchrone (le paramètre *sync* est ignoré). 

Lorsque la commande est appelée depuis :

* un 4D connecté à un 4D Server sur la même machine, elle est d'abord exécutée sur 4D Server, puis côté 4D. Si *sync* est True, la commande attend que 4D Server ait rechargé le projet, puis que le rechargement local soit terminé.
* un 4D connecté à distance à un 4D Server, elle est exécutée uniquement sur 4D Server. Si *sync* est True, la commande attend que 4D Server ait rechargé le projet.
* un 4D monoposte ou un 4D Server, elle est exécutée localement. Si *sync* est True, la commande attend que le projet et ses composants éditables soient rechargés.

## Voir aussi 

[RELOAD PROJECT now reloads your editable components](https://blog.4d.com/reload-project-now-reloads-your-editable-components) (article de blog)   
[Création ou ouverture d'un projet](../../GettingStarted/creating.md)  
[Aperçu du développement](../../Project/overview.md#development)  

## Propriétés

|  |  |
| --- | --- |
| Numéro de commande | 1739 |
| Thread safe | yes |


