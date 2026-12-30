---
id: openaistreamresult
title: OpenAIStreamResult
---

# OpenAIStreamResult

The `OpenAIStreamResult` class is the result of one event of a stream (server-sent events), received by the `onData` callback when `stream` is `True`. Each streaming API has its own subclass, which gives access to the content of its events.

## Hereda

- [OpenAIResult](OpenAIResult.md)

## Clases heredadas

- [OpenAIChatCompletionsStreamResult](OpenAIChatCompletionsStreamResult.md): a chunk of a streamed chat completion
- [OpenAIAudioTranscriptionStreamResult](OpenAIAudioTranscriptionStreamResult.md): an event of a streamed transcription

## Propiedades

| Propiedad | Tipo   | Descripción                                      |
| --------- | ------ | ------------------------------------------------ |
| `data`    | Object | The event sent by the server, decoded from JSON. |

### Propiedades sobreescritas

| Propiedad     | Tipo       | Descripción                                                                                        |
| ------------- | ---------- | -------------------------------------------------------------------------------------------------- |
| `success`     | Boolean    | Returns `True` if the event was successfully decoded as an object.                                 |
| `terminated`  | Boolean    | Un booleano que indica si la petición HTTP fue terminada. es decir, `onTerminate` ha sido llamado. |
| `utilización` | Object     | Returns the usage information of the event, if any (usually the last event of the stream).         |
| `errors`      | Collection | Returns a collection of errors found in the event, the request, or the decoding step.              |

:::note On the final result, `errors` can be filled while `success` is `True`. This happens when some SSE packets could not be decoded: they are skipped instead of interrupting the stream, so the accumulated content may be incomplete. Check `errors` even on success if you rely on the streamed content.

:::
