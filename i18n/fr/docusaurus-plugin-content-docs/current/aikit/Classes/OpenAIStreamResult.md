---
id: openaistreamresult
title: OpenAIStreamResult
---

# OpenAIStreamResult

La classe `OpenAIStreamResult` correspond au résultat d'un événement d'un flux (événements envoyés par le serveur), reçu par la fonction de callback `onData` lorsque `stream` vaut `True`. Chaque API de streaming dispose de sa propre sous-classe, qui permet d'accéder au contenu de ses événements.

## Hérite de

- [OpenAIResult](OpenAIResult.md)

## Classes héritées

- [OpenAIChatCompletionsStreamResult](OpenAIChatCompletionsStreamResult.md) : un segment d'une complétion de chat diffusée en continu
- [OpenAIAudioTranscriptionStreamResult](OpenAIAudioTranscriptionStreamResult.md) : événement lié à une transcription en continu

## Propriétés

| Propriété | Type   | Description                                                        |
| --------- | ------ | ------------------------------------------------------------------ |
| `data`    | Object | L'événement envoyé par le serveur, décodé à partir du format JSON. |

### Propriétés surchargées

| Propriété    | Type       | Description                                                                                                            |
| ------------ | ---------- | ---------------------------------------------------------------------------------------------------------------------- |
| `success`    | Boolean    | Renvoie `True` si l'événement a été décodé avec succès sous forme d'objet.                                             |
| `terminated` | Boolean    | Un booléen indiquant si la requête HTTP a été close. c'est-à-dire si `onTerminate` a été appelé.                       |
| `usage`      | Object     | Renvoie les informations d'usage de l'événement, le cas échéant (il s'agit généralement du dernier événement du flux). |
| `errors`     | Collection | Renvoie une collection des erreurs détectées à l'étape de l'événement, de la requête ou du décodage.                   |

:::note Dans le résultat final, `errors` peut être rempli alors que `success` vaut `True`. Cela se produit lorsque certains paquets SSE n'ont pas pu être décodés : ils sont ignorés au lieu d'interrompre le flux, donc le contenu accumulé peut être incomplet. Vérifiez `errors` même en cas de réussite si vous vous fiez au contenu diffusé en continu.

:::
