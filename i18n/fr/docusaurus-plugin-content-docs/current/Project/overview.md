---
id: overview
title: 4D en un coup d'œil
slug: /GettingStarted/overview
---

Un projet 4D contient l'intégralité du code source d'une application 4D, quel que soit son type de déploiement (web, mobile ou desktop), de la structure de la base de données à l'interface utilisateur, en passant par le code, les formulaires, les menus, les paramètres utilisateur ou n'importe quelle ressource requise. Un projet 4D est principalement constitué de fichiers texte.

## Fichiers du projet

Les fichiers de projet 4D sont ouverts et édités à l'aide des applications standard de la plate-forme 4D (4D ou 4D Server) sous Windows ou macOS. Avec 4D, vous disposez d'éditeurs complets pour gérer vos fichiers, notamment un [éditeur de code](../code-editor/write-class-method.md), un [générateur d'interfaces web (4D Qodly Pro)](https://developer.4d.com/qodly/), un [éditeur de formulaires](../FormEditor/formEditor.md), un [éditeur de structure](../Develop/structure-editor.md) et un [éditeur de menus](../Menus/overview.md)...

Les projets étant stockés dans des fichiers en texte brut lisibles par l'utilisateur (JSON, XML, etc.), ils peuvent être consultés ou modifiés manuellement par les développeurs à l'aide de n'importe quel éditeur de code, par exemple [VS Code](https://github.com/4d/4D-Analyzer-VSCode).

De plus, les fichiers de projet 4D facilitent la programmation générique, la création de modèles d'application et le partage de code. Les projets sont organisés en interne dans des [fichiers et dossiers](../Project/architecture.md).

## Développement

Les projets 4D sont développés à l'aide de l'application **4D**. Elle fournit un Environnement de Développement Intégré (IDE) pour les projets 4D ainsi qu'un serveur web, un constructeur d'interface web, un générateur d'application mobile, et un environnement d'exécution d'application, permettant de développer, tester et déboguer tout type de projet.

Au cours d'une session de développement, les fichiers du projet sont automatiquement [enregistrés ou rechargés](../GettingStarted/creating.md#saving-changes) par l'IDE 4D lorsque l'application **passe au premier plan ou à l'arrière-plan**.

### Contrôle des sources

Le développement multi-utilisateur est géré via des outils de **source control** standard (Perforce, Git, SVN, etc.), permettant aux développeurs de travailler sur différentes branches et de comparer, fusionner ou annuler des modifications.

### Mode développement sur 4D Server

Si vous êtes une petite équipe de développement et que vous ne voulez pas utiliser un outil de contrôle des sources, vous pouvez utiliser le [**mode développement**](../Desktop/cs-connect.md#development-mode) de 4D Server, permettant aux développeurs de travailler en ligne sur le même projet avec 4D en mode distant. Notez que ce mode alternatif doit être utilisé dans des cas spécifiques ; une organisation basée sur les outils de contrôle des sources est généralement recommandé.

## Déploiement

Les fichiers du projet peuvent être [compilés](compiler.md) et facilement déployés. 4D vous permet de créer plusieurs types d'applications à partir de vos projets, y compris des applications [web](WebServer/webServer.md), des applications [desktop](Desktop/building.md) (client/serveur ou mono-utilisateur) ou des [applications mobiles](https://developer.4d.com/go-mobile/).

Les applications back end peuvent être déployées à l'aide de 4D Server, 4D ou [fusionnées avec 4D Volume Desktop](../Desktop/building.md).

## 4D Server

4D Server est le serveur de données et d'applications multi-utilisateurs et multiplateforme de 4D.

Avec 4D Server, vous pouvez créer et utiliser des projets multi-utilisateurs ainsi que des applications personnalisées dans une architecture client/serveur. L'architecture client/serveur indépendante de plateforme gère de manière transparente les projets destinés aux clients 4D sous Windows et macOS (4D en mode distant). 4D Server intègre des outils de développement de niveau professionnel, une évolutivité totale, la sécurité des données et des options de connectivité adaptées aux systèmes d'entreprise.

4D Server offre une architecture entièrement intégrée dans laquelle le client et le serveur utilisent tous deux une seule et même application 4D. 4D Server évite aux développeurs d'avoir à concevoir des applications distinctes pour le front-end et le back-end. De plus, 4D Server est un [serveur zéro administration](../ServerWindow/overview.md). Il est facile à installer, à utiliser et à gérer, et présente un excellent rapport qualité-prix.

4D Server comble le fossé entre les systèmes d'entrée de gamme basés sur le partage de fichiers et les SGBDR complexes basés sur SQL. Toute application 4D Server s'intègre parfaitement aux bases de données d'entreprise existantes. 4D Server répond aux besoins des groupes de travail au sein d'entreprises de toutes tailles.