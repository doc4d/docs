---
id: openaiaudiotranscriptionresult
title: OpenAIAudioTranscriptionResult
---

# OpenAIAudioTranscriptionResult

The `OpenAIAudioTranscriptionResult` class handles the response from audio transcription (speech-to-text) requests.

With `stream: True`, it is also the result received by `onTerminate`, `onResponse` and `onError`: it reads the event stream, and its `text`, `transcription` and `usage` come from the last event, `transcript.text.done`.

## Hereda

- [OpenAIResult](OpenAIResult.md)

## Propiedades calculadas

| Propiedad       | Tipo                                                    | Descripción                                                                                                                              |
| --------------- | ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `transcription` | [OpenAIAudioTranscription](OpenAIAudioTranscription.md) | Returns the transcription object with full details. `Null` if the request fails, or with the `text` format.                              |
| `text`          | Text                                                    | The transcribed text, whatever the `response_format`. Without the trailing line feeds for the `text` format. Empty if the request fails. |
| `textContent`   | Text                                                    | Returns the raw response body of the `text` format.                                                                                      |
| `utilización`   | Object                                                  | Returns usage information (inherited from [OpenAIResult](OpenAIResult.md)). `Null` with the `text` format.                               |

### transcripción

The `transcription` property returns an [OpenAIAudioTranscription](OpenAIAudioTranscription.md) object containing:

- `text` - The transcribed text
- `languages` - The detected languages (with `gpt-transcribe`)
- `logprobs` - The log probabilities of the tokens (with `logprobs` in `include`)

### textContent

Use `textContent` when you need the exact response body of the `text` response format.

### utilización

The `usage` property returns an object, whose `type` gives its form.

For models billed by token, like `gpt-transcribe` (`type` is `"tokens"`):

| Campo                 | Tipo    | Descripción                                                                                              |
| --------------------- | ------- | -------------------------------------------------------------------------------------------------------- |
| `tipo`                | Text    | Siempre `"tokens"`.                                                                                      |
| `input_tokens`        | Integer | Number of input tokens billed for the request.                                                           |
| `output_tokens`       | Integer | Number of output tokens generated.                                                                       |
| `total_tokens`        | Integer | Total tokens used (input + output).                                                                      |
| `input_token_details` | Object  | Breakdown of the input tokens (optional): `audio_tokens` and `text_tokens` (the tokens of the `prompt`). |

For models billed by audio duration, like `whisper-1` (`type` is `"duration"`):

| Campo     | Tipo | Descripción                              |
| --------- | ---- | ---------------------------------------- |
| `tipo`    | Text | Siempre `"duration"`.                    |
| `seconds` | Real | Duration of the input audio, in seconds. |

The `text` format has no `usage`, and other servers may not return it, like Ollama. When streaming, `usage` comes from the `transcript.text.done` event.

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

## Ejemplo

Uso básico:

```4d
var $audioFile:=File("/RESOURCES/audio/speech.mp3")
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe")

If ($result.success)
    var $text:=$result.text
    ALERT($text)
End if
```

With the `text` format:

```4d
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe"; {response_format: "text"})

var $raw:=$result.textContent  // with the trailing line feed of the server
var $text:=$result.text  // without it
```

## Ver también

- [OpenAIAudioTranscriptionsAPI](OpenAIAudioTranscriptionsAPI.md)
- [OpenAIAudioTranscriptionParameters](OpenAIAudioTranscriptionParameters.md)
- [OpenAIAudioTranscription](OpenAIAudioTranscription.md)
