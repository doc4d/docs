---
id: openaiaudiotranscriptionstreamresult
title: OpenAIAudioTranscriptionStreamResult
---

# OpenAIAudioTranscriptionStreamResult

A classe `OpenAIAudioTranscriptionStreamResult` é um evento de uma transcrição transmitida, recebida pelo callback `onData` de [transcriptions.create()](OpenAIAudioTranscriptionsAPI.md#create) com `stream: True`.

O servidor envia um evento `transcript.text.delta` para cada trecho de texto, depois um evento `transcript.text.done` com o texto completo. `onTerminate`, `onResponse` e `onError` recebem um [OpenAIAudioTranscriptionResult](OpenAIAudioTranscriptionResult.md), como na chamada síncrona.

## Herda de

- [OpenAIStreamResult](OpenAIStreamResult.md)

## Propriedades calculadas

| Propriedade | Tipo       | Descrição |
|-------------|------------|-----------|
| `type`      | Text       | O tipo do evento: `transcript.text.delta`, `transcript.text.done` ou `transcript.text.segment` (com o formato `diarized_json`). |
| `delta`     | Text       | O trecho de texto adicionado por um evento `transcript.text.delta`. Vazio para os outros eventos. |
| `text`      | Text       | O texto completo do evento `transcript.text.done`, ou o texto de um evento `transcript.text.segment`. Vazio para um delta. |
| `done`      | Boolean    | `True` para o último evento, `transcript.text.done`. |
| `logprobs`  | Collection | As probabilidades logarítmicas dos tokens do evento, com `include: ["logprobs"]`. `Null` caso contrário. |
| `languages` | Collection | Os idiomas detectados no áudio, como objetos com um `code`, no evento `transcript.text.done`. `Null` caso contrário. |
| `segmentId` | Text       | O identificador do segmento diarizado de um delta, ou de um evento `transcript.text.segment`. Vazio caso contrário. |
| `usage`     | Object     | O uso, no evento `transcript.text.done`: veja [usage](OpenAIAudioTranscriptionResult.md#usage). Herdado. |

O próprio evento está na propriedade `data`.

## Exemplo

```4d
// MyDelta: mostra o texto enquanto é transcrito
#DECLARE($event : cs.AIKit.OpenAIAudioTranscriptionStreamResult)
If ($event.type="transcript.text.delta")
    Form.text+=$event.delta
End if
```

## Veja também

- [OpenAIAudioTranscriptionsAPI](OpenAIAudioTranscriptionsAPI.md)
- [OpenAIAudioTranscriptionResult](OpenAIAudioTranscriptionResult.md)
