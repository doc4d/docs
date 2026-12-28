---
id: openaistreamresult
title: OpenAIStreamResult
---

# OpenAIStreamResult

A classe `OpenAIStreamResult` é o resultado de um evento de um stream (eventos enviados pelo servidor), recebido pelo callback `onData` quando `stream` é `True`. Cada API de streaming possui sua própria subclasse, que dá acesso ao conteúdo de seus eventos.

## Herda de

- [OpenAIResult](OpenAIResult.md)

## Classes herdadas

- [OpenAIChatCompletionsStreamResult](OpenAIChatCompletionsStreamResult.md): um fragmento de uma conclusão de chat transmitida
- [OpenAIAudioTranscriptionStreamResult](OpenAIAudioTranscriptionStreamResult.md): um evento de uma transcrição transmitida

## Propriedades

| Propriedade | Tipo   | Descrição                                         |
|-------------|--------|---------------------------------------------------|
| `data`      | Object | O evento enviado pelo servidor, decodificado de JSON. |

### Propriedades sobrescritas

| Propriedade   | Tipo       | Descrição                                                                 |
|---------------|------------|---------------------------------------------------------------------------|
| `success`     | Boolean    | Retorna `True` se o evento foi decodificado com sucesso como um objeto.   |
| `terminated`  | Boolean    | Um Boolean indicando se a requisição HTTP foi terminada, ou seja, `onTerminate` chamado. |
| `usage`       | Object     | Retorna as informações de uso do evento, se houver (geralmente o último evento do stream). |
| `errors`      | Collection | Retorna uma coleção de erros encontrados no evento, na requisição ou na etapa de decodificação. |

:::note No resultado final, `errors` pode estar preenchido mesmo quando `success` é `True`. Isso acontece quando alguns pacotes SSE não puderam ser decodificados: eles são ignorados ao invés de interromper o stream, então o conteúdo acumulado pode estar incompleto. Verifique `errors` mesmo em caso de sucesso se você depende do conteúdo transmitido.

:::
