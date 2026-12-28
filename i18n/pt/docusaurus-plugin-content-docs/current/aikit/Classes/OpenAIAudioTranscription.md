---
id: openaiaudiotranscription
title: OpenAIAudioTranscription
---

# OpenAIAudioTranscription

A classe `OpenAIAudioTranscription` representa um objeto de resposta de transcrição de áudio, para o formato de resposta `json`.

## Propriedades

| Propriedade  | Tipo       | Descrição                                                                 |
|--------------|------------|--------------------------------------------------------------------------|
| `text`       | Text       | O texto transcrito.                                                      |
| `languages`  | Collection | Os idiomas detectados no áudio, como objetos com um `code` (com `gpt-transcribe`). |
| `logprobs`   | Collection | As probabilidades logarítmicas dos tokens (com `logprobs` em `include`). |
| `usage`      | Object     | Informações de uso, com contagem de tokens ou duração: veja [usage](OpenAIAudioTranscriptionResult.md#usage). |

## Exemplo

```4d
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe")

If ($result.success)
    var $transcription:=$result.transcription
    var $fullText:=$transcription.text
    var $language:=String($transcription.languages[0].code)  // e.g., "en"
End if
```

## Veja também

- [OpenAIAudioTranscriptionsAPI](OpenAIAudioTranscriptionsAPI.md)
- [OpenAIAudioTranscriptionResult](OpenAIAudioTranscriptionResult.md)
