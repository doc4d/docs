---
id: openaiaudiotranscriptionresult
title: OpenAIAudioTranscriptionResult
---

# OpenAIAudioTranscriptionResult

A classe `OpenAIAudioTranscriptionResult` gerencia a resposta de solicitações de transcrição de áudio (fala para texto).

Com `stream: True`, também é o resultado recebido por `onTerminate`, `onResponse` e `onError`: ela lê o fluxo de eventos, e suas propriedades `text`, `transcription` e `usage` vêm do último evento, `transcript.text.done`.

## Herda de

- [OpenAIResult](OpenAIResult.md)

## Propriedades calculadas

| Propriedade    | Tipo                                                     | Descrição                                                          |
|----------------|----------------------------------------------------------|--------------------------------------------------------------------|
| `transcription`| [OpenAIAudioTranscription](OpenAIAudioTranscription.md)  | Retorna o objeto de transcrição com todos os detalhes. `Null` se a solicitação falhar, ou com o formato `text`. |
| `text`         | Texto                                                    | O texto transcrito, qualquer que seja o `response_format`. Sem as quebras de linha finais para o formato `text`. Vazio se a solicitação falhar. |
| `textContent`  | Texto                                                    | Retorna o corpo bruto da resposta do formato `text`. |
| `usage`        | Objeto                                                   | Retorna informações de uso (herdado de [OpenAIResult](OpenAIResult.md)). `Null` com o formato `text`. |

### transcription

A propriedade `transcription` retorna um objeto [OpenAIAudioTranscription](OpenAIAudioTranscription.md) contendo:

- `text` - O texto transcrito
- `languages` - Os idiomas detectados (com `gpt-transcribe`)
- `logprobs` - As probabilidades logarítmicas dos tokens (com `logprobs` em `include`)

### textContent

Use `textContent` quando precisar do corpo exato da resposta no formato `text`.

### usage

A propriedade `usage` retorna um objeto, cujo `type` indica sua forma.

Para modelos cobrados por token, como `gpt-transcribe` (`type` é `"tokens"`):

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `type` | Texto | Sempre `"tokens"`. |
| `input_tokens` | Inteiro | Número de tokens de entrada cobrados na solicitação. |
| `output_tokens` | Inteiro | Número de tokens de saída gerados. |
| `total_tokens` | Inteiro | Total de tokens usados (entrada + saída). |
| `input_token_details` | Objeto | Detalhamento dos tokens de entrada (opcional): `audio_tokens` e `text_tokens` (os tokens do `prompt`). |

Para modelos cobrados por duração do áudio, como `whisper-1` (`type` é `"duration"`):

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `type` | Texto | Sempre `"duration"`. |
| `seconds` | Real | Duração do áudio de entrada, em segundos. |

O formato `text` não possui `usage`, e outros servidores podem não retorná-lo, como Ollama. Ao utilizar streaming, `usage` vem do evento `transcript.text.done`.

```4d
var $usage:=$result.usage
If ($usage#Null)
    If ($usage.type="tokens")
        var $tokens:=$usage.total_tokens
    Else
        var $seconds:=$usage.seconds
    End if
End if
```

## Exemplo

Uso básico:

```4d
var $audioFile:=File("/RESOURCES/audio/speech.mp3")
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe")

If ($result.success)
    var $text:=$result.text
    ALERT($text)
End if
```

Com o formato `text`:

```4d
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe"; {response_format: "text"})

var $raw:=$result.textContent  // com a quebra de linha final do servidor
var $text:=$result.text  // sem ela
```

## Veja também

- [OpenAIAudioTranscriptionsAPI](OpenAIAudioTranscriptionsAPI.md)
- [OpenAIAudioTranscriptionParameters](OpenAIAudioTranscriptionParameters.md)
- [OpenAIAudioTranscription](OpenAIAudioTranscription.md)
