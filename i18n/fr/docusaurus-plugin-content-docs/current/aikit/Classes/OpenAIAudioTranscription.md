---
id: openaiaudiotranscription
title: OpenAIAudioTranscription
---

# OpenAIAudioTranscription

La classe `OpenAIAudioTranscription` représente un objet de réponse de transcription audio, pour le format de réponse `json`.

## Propriétés

| Propriété   | Type       | Description                                                                                                                   |
| ----------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `text`      | Text       | Le texte transcrit.                                                                                                           |
| `languages` | Collection | Les langues détectées dans le fichier audio, sous forme d'objets dotés d'un `code` (avec `gpt-transcribe`).                   |
| `logprobs`  | Collection | Les probabilités logarithmiques des tokens (avec `logprobs` dans `include`).                                                  |
| `usage`     | Object     | Informations sur l'utilisation, avec le nombre de tokens ou la durée : voir [usage](OpenAIAudioTranscriptionResult.md#usage). |

## Exemple

```4d
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe")

If ($result.success)
    var $transcription:=$result.transcription
    var $fullText:=$transcription.text
    var $language:=String($transcription.languages[0].code)  // ex : "en"
End if
```

## Voir également

- [OpenAIAudioTranscriptionsAPI](OpenAIAudioTranscriptionsAPI.md)
- [OpenAIAudioTranscriptionResult](OpenAIAudioTranscriptionResult.md)
