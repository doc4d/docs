---
id: openaiaudiotranscriptionsapi
title: OpenAIAudioTranscriptionsAPI
---

# OpenAIAudioTranscriptionsAPI

`OpenAIAudioTranscriptionsAPI` transcrit des fichiers audio ou vidéo en texte (synthèse vocale).

Elle est disponible avec `$client.audio.transcriptions`.

https://developers.openai.com/api/reference/resources/audio/subresources/transcriptions

## Fonctions

### create()

**create**(*file* : 4D.File, 4D.Blob ou Blob; *model* : Text; *parameters* : OpenAIAudioTranscriptionParameters) : OpenAIAudioTranscriptionResult

Transcrit l'audio dans la langue de destination (synthèse vocale).

| Paramètres              | Type                                                                        | Description                                                                                                                                                                 |
| ----------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| *file*                  | 4D.File, 4D.Blob ou Blob                                                    | Le fichier audio à transcrire. OpenAI accepte les fichiers d'une taille maximale de 25 Mo, aux formats `flac`, `mp3`, `mp4`, `mpeg`, `mpga`, `m4a`, `ogg`, `wav` ou `webm`. |
| *model*                 | Text                                                                        | L'ID du modèle, `provider:model`, ou un [alias de modèle](../provider-model-aliases.md) (voir ci-dessous la liste des modèles disponibles).                                 |
| *parameters*            | [OpenAIAudioTranscriptionParameters](OpenAIAudioTranscriptionParameters.md) | Paramètres facultatifs pour la transcription.                                                                                                                               |
| Résultat de la fonction | [OpenAIAudioTranscriptionResult](OpenAIAudioTranscriptionResult.md)         | Le résultat contenant la transcription.                                                                                                                                     |

Une erreur est levée si *file* n'est ni un fichier ni un blob, si *model* est vide, ou si `stream` est défini sur `True` sans fonction de callback `onData`. Un *file* qui n'existe pas sur le disque génère une erreur de fichier 4D lors de sa lecture : aucune requête n'est envoyée et les fonctions de callback ne sont pas appelées.

Le serveur identifie le format audio à partir de l'extension du nom de fichier. Le paramètre `format` (par exemple `"wav"`) spécifie ce format. Sinon, il s'agit de l'extension du fichier ou, pour un blob, du format déduit de la signature du contenu (`wav`, `ogg`, `flac`, `m4a`, `webm`, sinon `mp3`).

#### Modèles disponibles

| Model            | Description                                                                                 |
| ---------------- | ------------------------------------------------------------------------------------------- |
| `gpt-transcribe` | Recommandé par OpenAI. Prend en charge `keywords` et `languages`. Formats `json` et `text`. |

Les autres modèles de transcription d'OpenAI sont retirés le 26 février 2027 : voir [Modèles OpenAI obsolètes](OpenAIAudioAPI.md#deprecated-openai-models).

https://developers.openai.com/api/reference/resources/audio/subresources/transcriptions/methods/create

#### Exemple

```4d
var $audioFile:=File("/RESOURCES/audio/meeting.mp3")
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe")

If ($result.success)
    var $text:=$result.text
End if
```

Remarque concernant la langue : `gpt-transcribe` utilise la collection `languages`, et non `language` (voir [language et languages](OpenAIAudioTranscriptionParameters.md#language-and-languages)) :

```4d
var $params:=cs.AIKit.OpenAIAudioTranscriptionParameters.new({languages: ["fr"]})
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe"; $params)
```

Avec des mots attendus :

```4d
var $params:=cs.AIKit.OpenAIAudioTranscriptionParameters.new({keywords: ["4D"; "AIKit"]; languages: ["en"; "fr"]})
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe"; $params)
```

Transcrire un blob :

```4d
var $result:=$client.audio.transcriptions.create($audioBlob; "gpt-transcribe"; {format: "m4a"})
```

Streamer le texte au fur et à mesure de sa transcription (voir [appel asynchrone](../asynchronous-call.md)) :

```4d
$client.audio.transcriptions.create($audioFile; "gpt-transcribe"; {stream: True; \
    onData: Formula(MyDelta($1)); \
    onTerminate: Formula(MyEnd($1))})
```

`onData` reçoit un objet [OpenAIAudioTranscriptionStreamResult](OpenAIAudioTranscriptionStreamResult.md) pour chaque événement : un `transcript.text.delta` pour chaque fragment de texte, puis un `transcript.text.done` contenant le texte complet.

```4d
// MyDelta
#DECLARE($event : cs.AIKit.OpenAIAudioTranscriptionStreamResult)
If ($event.type="transcript.text.delta")
    Form.text+=$event.delta
End if
```

`onTerminate`, `onResponse` et `onError` reçoivent un objet [OpenAIAudioTranscriptionResult](OpenAIAudioTranscriptionResult.md), tout comme l'appel synchrone : les paramètres `text`, `transcription` et `usage` proviennent de l'événement `transcript.text.done`.

```4d
// MyEnd
#DECLARE($result : cs.AIKit.OpenAIAudioTranscriptionResult)
If ($result.success)
    Form.text:=$result.text  // le texte complet
    Form.usage:=$result.usage  // si le serveur l'envoie
End if
```

:::note Un serveur qui ignore `stream`, comme whisper.cpp, n'appelle que `onTerminate`, ce qui donne le même résultat. Si le flux est interrompu avant la fin, `text` correspond au texte reçu jusqu'à ce moment.

:::

## Voir également

- [OpenAIAudioAPI](OpenAIAudioAPI.md)
- [OpenAIAudioTranscriptionParameters](OpenAIAudioTranscriptionParameters.md)
- [OpenAIAudioTranscriptionResult](OpenAIAudioTranscriptionResult.md)
- [OpenAIAudioTranscription](OpenAIAudioTranscription.md)
