---
id: general
title: Page Général
---

La page Général contient des options permettant de configurer les paramètres génériques du projet 4D.

## Développeur

Cette zone comporte l'option **Afficher la barre d'outils**. Lorsqu'elle est cochée, la barre d'outils 4D est affichée dans l'environnement de Développement.

## Général

Cette zone vous permet de personnaliser diverses options relatives au démarrage et au fonctionnement du projet.

### Mode de démarrage

Ce menu permet de sélectionner le mode dans lequel vous souhaitez que la base soit ouverte par défaut : **Développement** ou **Application**. A moins que vous ne le spécifiiez, 4D s'ouvre par défaut en mode Développement s’il n’y a pas de mots de passe en contrôlant l’accès.

## Composant

Cette zone permet aux [développeurs de composants](../Extensions/develop-components.md) de configurer la manière dont les classes et les fonctions de leurs composants seront exposées dans l'éditeur de méthodes 4D une fois que le composant sera installé.

### Namespace du composant dans le class store

Utilisez cette zone pour déclarer un espace de nommage pour les classes et les fonctions du composant dans le code des projets hôtes. Voir [Déclaration du namespace du composant](../Extensions/develop-components.md#declaring-the-component-namespace).

### Générer le fichier de syntaxe pour l'auto-complétion à la compilation

Lorsque vous cochez cette option, un fichier de syntaxe (format JSON) est automatiquement créé lors de la phase de compilation. Voir [Complétion de code pour les composants compilés](../Extensions/develop-components.md#code-completion-for-compiled-components).

## Écriture du code

Cette section vous permet de définir le format utilisé pour écrire les [fichiers source](../Project/architecture.md#sources) de votre projet (classes, méthodes projet, méthodes formulaire, méthodes objet, méthodes base, triggers et formules stockées dans les [fichiers de formulaire](../FormEditor/form.md)) ; si vous le souhaitez, vous pouvez réécrire tous les fichiers source existants dans ce format.

:::note

Cette zone n'apparaît que dans **4D mono-utilisateur** et **4D Server**, lorsque le projet s'exécute en **mode interprété**. Elle est masquée dans 4D client (distant), les bases de données binaires et les projets compilés.

:::

### Format

Utilisez ce menu pour sélectionner le format d'écriture des fichiers source :

- **Avec tokenisation** (par défaut) : les [tokens](../Concepts/methods.md#language-tokens) sont stockés avec les commandes, les constantes, les tables et les champs (exemple : `ALERT:C41("Hello")`).
- **Sans tokens** : le code est écrit en texte brut, ce qui le rend plus lisible avec un système de contrôle de version (VCS) ou des éditeurs de code externes (exemple : `ALERT("Hello")`).

La valeur sélectionnée est enregistrée dans la clé `tokenizedText` du [fichier `.4DProject`](../Project/architecture.md#applicationname4dproject-file) (`true` pour "Avec tokenisation", `false` pour "Sans tokenisation" ; si la clé est absente, le format par défaut est "Avec tokenisation"). La valeur est enregistrée lorsque vous validez la boîte de dialogue des Propriétés de structure en cliquant sur **OK**.

La modification du format à l'aide de cette option n'affecte que les fichiers enregistrés par la suite : les fichiers source existants restent inchangés jusqu'à ce qu'ils soient enregistrés à nouveau, sauf si vous demandez leur réécriture en cochant l'option **Réécrire tous les fichiers source...** (voir ci-dessous).

### Réécrire tous les fichiers source lors de la validation des propriétés

:::note

Cette option n'est disponible que dans **4D mono-utilisateur**. Avec 4D Server, vous pouvez réécrire les fichiers source à l'aide de l'argument de ligne de commande [`--rewrite-code`](../Admin/cli.md#rewriting-project-source-files).

:::

Lorsque cette option est cochée, tous les fichiers source de votre projet sont réécrits au format sélectionné une fois la boîte de dialogue "Propriétés de structure" validée. Une boîte de dialogue d'alerte vous informe que 4D va enregistrer et fermer les fenêtres ouvertes de l'éditeur de code et de l'éditeur de formulaires avant de lancer l'opération de réécriture, et que cette opération peut prendre un certain temps. La case à cocher n'est jamais stockée : elle est décochée à chaque fois que la boîte de dialogue s'ouvre.

Pendant l'opération, vous pouvez cliquer sur le bouton **Stop** pour y mettre fin. Les fichiers qui ont déjà été réécrits ne sont pas restaurés à leur version précédente ; les autres fichiers ne sont pas modifiés. L'opération s'arrête également automatiquement si vous quittez 4D ou fermez le projet. Si un fichier ne peut pas être traité (fichier manquant, verrouillé, en lecture seule, code non convertible, etc.), il reste inchangé et l'opération se poursuit avec le fichier suivant. Si le [journal de diagnostic](../Debugging/debugLogFiles.md#4ddiagnosticlogtxt) est activé, l'erreur (chemin d'accès du fichier et cause) y est consignée.

:::tip Article(s) de blog sur le sujet

[Rendre votre code 4D lisible dans des éditeurs de code externes](https://blog.4d.com/make-your-4d-code-readable-in-external-code-editors)

:::