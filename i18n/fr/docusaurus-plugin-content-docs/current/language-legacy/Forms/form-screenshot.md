---
id: form-screenshot
title: FORM SCREENSHOT
slug: /commands/form-screenshot
displayed_sidebar: docs
---

<!--REF #_command_.FORM SCREENSHOT.Syntax-->**FORM SCREENSHOT** ( {{*laTable* : Table ;} *nomFormulaire* : Text ;} *imageForm* : Picture {; *pageNum* : Integer} )<!-- END REF-->
<!--REF #_command_.FORM SCREENSHOT.Params-->
<div class="no-index">

| Paramètre | Type |  | Description |
| --- | --- | --- | --- |
| laTable | Table | &#8594;  | Table du formulaire |
| nomFormulaire | Text | &#8594;  | Nom du formulaire |
| imageForm | Picture | &#8592; | Image du formulaire en exécution si premier(s) paramètre(s) omis, ou <br/>Image du formulaire dans l'éditeur de formulaires si un nom de formulaire est passé |
| pageNum | Integer | &#8594;  | Numéro de page du formulaire |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Historique</summary>

|Version|Changements|
|---|---|
|21 R6|Prise en charge du [rendu Fluent UI](../../FormEditor/forms.md#fluent-ui-rendering)|
|12.2|Créé|

</details>
</div>

## Description 

<!--REF #_command_.FORM SCREENSHOT.Summary-->La commande **FORM SCREENSHOT** retourne un formulaire sous forme d'image.<!-- END REF--> Cette commande admet deux syntaxes différentes : en fonction de la syntaxe utilisée, vous pouvez obtenir soit l'image d'un formulaire exécuté (*capture en exécution*), soit l'image du formulaire dans l'éditeur de formulaires (*capture de l'éditeur de formulaires*). 

* FORM SCREENSHOT ( *imageForm* )  
Cette syntaxe vous permet d'obtenir une capture écran du formulaire en cours d'exécution (**capture en exécution**) : l'image retournée dans le paramètre *imageForm* contient les objets visibles de la fenêtre active, tels qu'ils sont affichés, avec les valeurs courantes des champs et des variables du formulaire, les sous-formulaires, etc. L'image a la taille de la fenêtre telle qu'elle est affichée : un formulaire plus grand que sa fenêtre est tronqué. La fenêtre active n'est pas nécessairement au premier plan de l'écran.  
S'il n'y a pas de fenêtre active, aucune erreur n'est retournée, *imageForm* n'est pas affecté et conserve sa valeur précédente (il est vide pour une nouvelle variable).

* FORM SCREENSHOT ( {*laTable* ;} *nomFormulaire* ; *imageForm* {; *pageNum*} )  
Cette syntaxe vous permet d'obtenir une capture écran d'un "modèle" de formulaire (**capture de l'éditeur de formulaires**). Le formulaire est retourné intégralement, sans tenir compte de la taille d'une quelconque fenêtre. Le contexte du formulaire n'est pas chargé : les objets sont dessinés sans données et sans les effets du code (par exemple, le code de l'événement formulaire `On Load` n'est pas exécuté). Tous les objets de la page, de la page 0 et du formulaire hérité sont dessinés, y compris les objets dont la propriété [Visibilité](../../FormObjects/properties_Display.md#visibility) est définie sur *Masqué*.  
Si vous souhaitez capturer un formulaire table, passez la table du formulaire dans le paramètre *laTable* puis son nom sous forme de chaîne dans *nomFormulaire*. Pour un formulaire projet, passez directement le nom du formulaire dans *nomFormulaire*.  
Par défaut, la commande capture la page 1 du formulaire. Si vous souhaitez capturer uniquement la page 0 ou une autre page du formulaire, passez son numéro dans le paramètre *pageNum*.


### Notes sur le rendu

- **Fluent UI** : sous Windows (pour les deux syntaxes), l'image reflète le [rendu](../../FormEditor/forms.md#fluent-ui-rendering) que 4D utilise réellement pour afficher le formulaire (*Fluent UI* ou *Classic UI*). Avec la capture en exécution, lorsque le rendu Fluent UI est utilisé, l'image contient les objets tels qu'ils sont affichés, dans leur état courant ; le focus est dessiné, mais l'état de survol, les animations (indicateurs de progression, spinners) et les listes déroulantes ouvertes ne sont pas dessinés.
- **Schéma de couleurs** : sous macOS et sous Windows avec Fluent UI, l'image utilise le schéma de couleurs que 4D applique au formulaire, c'est-à-dire le schéma de couleurs de l'application (défini dans la [page Interface des Propriétés](../../settings/interface.md#color-scheme) ou via la commande [`SET APPLICATION COLOR SCHEME`](../commands/set-application-color-scheme)) ou la propriété [Schéma de couleurs](../../FormEditor/properties_FormProperties.md#color-scheme) du formulaire. 
- **Zones Web** : sous macOS et sous Windows avec la capture en exécution, les [zones Web](../../FormObjects/webArea_overview.md) et les zones [4D View Pro](../../ViewPro/getting-started) (qui sont basées sur une zone Web) ne sont pas dessinées dans la capture écran retournée : leur rectangle a un fond transparent.



:::tip Article de blog lié

[Your Form Screenshots Now Look Exactly Like Your Fluent UI Forms](https://blog.4d.com/your-form-screenshots-now-look-exactly-like-your-fluent-ui-forms)

:::


## Exemple

Vous souhaitez enregistrer sur disque une image du formulaire courant :

```4d
var $pict : Picture
FORM SCREENSHOT($pict)  // la fenêtre active, telle qu'affichée
WRITE PICTURE FILE(Folder(fk desktop folder).file("Invoice.png").platformPath; $pict)
```

## Propriétés

|  |  |
| --- | --- |
| Numéro de commande | 940 |
| Thread safe | no |


