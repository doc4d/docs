---
id: openaichatcompletionsmessagesparameters
title: OpenAIChatCompletionsMessagesParameters
---

# OpenAIChatCompletionsMessagesParameters

## Inherits

- [OpenAIParameters](OpenAIParameters.md)

## Propriedades

| Propriedade | Tipo    | Valor padrão | Descrição                                                                                                                                                             |
| ----------- | ------- | ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `after`     | Text    | ""           | Identifier for the last message from the previous pagination request.                                                                                 |
| `limit`     | Integer | 0            | Number of messages to retrieve.                                                                                                                       |
| `order`     | Text    | "asc"        | Sort order for messages by timestamp. Use `asc` for ascending order or `desc` for descending order. O padrão é 'asc'. |

## Funções

### body()

Substitui [`OpenAIParameters.body()`](OpenAIParameters.md#body) para adicionar os parâmetros específicos desta classe ao corpo da requisição.

## Veja também

- [OpenAIChatCompletionsMessagesAPI](OpenAIChatCompletionsMessagesAPI.md)
