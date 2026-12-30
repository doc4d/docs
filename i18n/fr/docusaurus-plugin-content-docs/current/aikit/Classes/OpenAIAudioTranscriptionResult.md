---
id: openaiaudiotranscriptionresult
title: OpenAIAudioTranscriptionResult
---

# OpenAIAudioTranscriptionResult

La classe `OpenAIAudioTranscriptionResult` gère la réponse aux requêtes de transcription audio (conversion de la parole en texte).

Avec `stream: True`, c'est aussi le résultat reçu par `onTerminate`, `onResponse` et `onError`: il lit le flux d'événements, et ses propriétés `text`, `transcription` et `usage` proviennent du dernier événement, `transcript.text.done`.

## Hérite de

- [OpenAIResult](OpenAIResult.md)

## Propriétés calculées

| Propriété       | Type                                                    | Description                                                                                                                              |
| --------------- | ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `transcription` | [OpenAIAudioTranscription](OpenAIAudioTranscription.md) | Renvoie l'objet de transcription avec toutes les informations détaillées. `Null` si la requête échoue, ou au format `text`.              |
| `text`          | Text                                                    | Le texte transcrit, quel que soit le `response_format`. Sans les sauts de ligne de fin pour le format `text`. Vide si la requête échoue. |
| `textContent`   | Text                                                    | Renvoie le body brut de la réponse du format `text`.                                                                                     |
| `usage`         | Object                                                  | Renvoie des informations d'utilisation (héritées de [OpenAIResult](OpenAIResult.md)). `Null` avec le format `text`.                      |

### transcription

La propriété `transcription` renvoie un objet [OpenAIAudioTranscription](OpenAIAudioTranscription.md) contenant :

- `text` - Le texte transcrit
- `languages` - Les langues détectées (avec `gpt-transcribe`)
- `logprobs` - Les probabilités logarithmiques des tokens (avec `logprobs` dans `include`)

### textContent

Utilisez `textContent` lorsque vous avez besoin du body exact de la réponse au format `text`.

### usage

La propriété `usage` renvoie un objet dont la propriété `type` indique la forme.

Pour les modèles facturés au token, comme `gpt-transcribe` (où `type` est `"tokens"`) :

| Champ                 | Type    | Description                                                                                                |
| --------------------- | ------- | ---------------------------------------------------------------------------------------------------------- |
| `type`                | Text    | Toujours `"tokens"`.                                                                                       |
| `input_tokens`        | Integer | Nombre de tokens d'entrée facturés pour la requête.                                                        |
| `output_tokens`       | Integer | Nombre de tokens de sortie générés.                                                                        |
| `total_tokens`        | Integer | Nombre total de tokens utilisés (entrée + sortie).                                                         |
| `input_token_details` | Object  | Décomposition des tokens d'entrée (facultatif) : `audio_tokens` et `text_tokens` (les tokens du `prompt`). |

Pour les modèles facturés en fonction de la durée audio, comme `whisper-1` (où `type` est égal à `"duration"`) :

| Champ     | Type | Description                             |
| --------- | ---- | --------------------------------------- |
| `type`    | Text | Toujours `"duration"`.                  |
| `seconds` | Real | Durée de l'audio d'entrée, en secondes. |

Le format `text`n'a pas d'`usage`, et il se peut que certains serveurs, comme Ollama, ne le renvoient pas. Lors de la diffusion en continu, la variable `usage` provient de l'événement `transcript.text.done`.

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

## Exemple

Utilisation basique :

```4d
var $audioFile:=File("/RESOURCES/audio/speech.mp3")
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe")

If ($result.success)
    var $text:=$result.text
    ALERT($text)
End if
```

Avec le format `text` :

```4d
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe"; {response_format: "text"})

var $raw:=$result.textContent  // avec le retour à la ligne de fin fourni par le serveur
var $text:=$result.text  // sans celui-ci
```

## Voir également

- [OpenAIAudioTranscriptionsAPI](OpenAIAudioTranscriptionsAPI.md)
- [OpenAIAudioTranscriptionParameters](OpenAIAudioTranscriptionParameters.md)
- [OpenAIAudioTranscription](OpenAIAudioTranscription.md)
