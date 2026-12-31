---
id: openaichatcompletionsstreamresult
title: OpenAIChatCompletionsStreamResult
---

# OpenAIChatCompletionsStreamResult

## Hérite de

- [OpenAIStreamResult](OpenAIStreamResult.md) : `data`, `success`, `terminated`, `usage` et `errors`

Un fragment de réponse issue d'un chat en continu, reçu par `onData` : ses choix contiennent des messages `delta`.

## Propriétés calculées

| Propriété | Type                            | Description                                                                                                   |
| --------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `choice`  | [OpenAIChoice](OpenAIChoice.md) | Renvoie une donnée `choice`, avec un message `delta`.                                         |
| `choices` | Collection                      | Renvoie une collection de données [OpenAIChoice](OpenAIChoice.md), avec des messages `delta`. |

### usage

La propriété `usage` retourne un objet contenant des informations d'utilisation de tokens, disponible uniquement dans le bloc final de streaming lorsque activé via `stream_options. nclude_usage: True` dans les paramètres de la requête.

La structure est la même que [OpenAIChatCompletionsResult](OpenAIChatCompletionsResult.md#usage) :

| Champ                       | Type    | Description                                                                        |
| --------------------------- | ------- | ---------------------------------------------------------------------------------- |
| `prompt_tokens`             | Integer | Nombre de tokens dans l'invite.                                    |
| `completion_tokens`         | Integer | Nombre de tokens dans la réponse.                                  |
| `total_tokens`              | Integer | Total des tokens utilisés (invite + réponse).   |
| `prompt_tokens_details`     | Object  | Répartition des tokens d'invite (facultatif).   |
| `completion_tokens_details` | Object  | Répartition des tokens de réponse (facultatif). |

> **Note :** Pour recevoir des informations d'utilisation dans les réponses de streaming, vous devez définir `stream_options: {include_usage: True}` dans vos paramètres de votre requête. Voir [OpenAIChatCompletionsParameters](OpenAIChatCompletionsParameters.md) pour plus de détails.
