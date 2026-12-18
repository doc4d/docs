---
id: cs-overview
title: Client/Serveur
slug: /Desktop/client-server
---

Les applications 4D Desktop peuvent être utilisées en configuration client/serveur, soit sous forme d'applications client/serveur fusionnées, soit en tant que projets distants.

- Les **applications client/serveur fusionnées** sont générées par le [Générateur d'application](building.md#clientserver-page). Elles sont utilisées pour les déploiements d'applications.

- Les **projets distants** sont des fichiers [.4DProject](../Project/architecture.md) ouverts par 4D Server et accessibles avec 4D en mode distant. Le serveur envoie une version .4dz du projet ([format compressé](building.md#build-compiled-structure)) au 4D distant, donc les fichiers de structure sont en lecture seule. Cette configuration est généralement utilisée pour les tests d'application.

  ![](../assets/en/getStart/localremote.png)

> La connexion depuis un client 4D à un projet 4D Server [**depuis la même machine que le serveur**](./cs-connect.md#using-4d-and-4d-server-on-the-same-machine) ou [**en mode développement**](./cs-connect.md#development-mode) sont des fonctionnalités spécifiques qui vous permettent de modifier les fichiers du projet.
