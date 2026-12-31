---
id: openaiaudiotranscriptionparameters
title: OpenAIAudioTranscriptionParameters
---

# OpenAIAudioTranscriptionParameters

La classe `OpenAIAudioSpeechParameters` est conçue pour configurer et gérer les paramètres utilisés pour la synthèse vocale (*speech-to-text*) via l'API OpenAI.

## Hérite de

- [OpenAIParameters](OpenAIParameters.md)

## Propriétés

| Nom de propriété    | Type        | Description                                                                                                                                                                                                      |
| ------------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `chunking_strategy` | Variant     | Stratégie de découpage des fichiers audio. Peut être `"auto"` ou une configuration d'activité vocale : `{type: "server_vad"; threshold: 0.5; silence_duration_ms: 300; prefix_padding_ms: 300}`.                 |
| `include`           | Collection  | Informations supplémentaires à inclure dans la réponse. Peut contenir `"logprobs"`.                                                                                                                              |
| `keywords`          | Collection  | Mots ou expressions servant de guide pour la transcription (`gpt-transcribe`).                                                                                                                                   |
| `language`          | Text        | La langue de l'audio d'entrée au format ISO 639-1 (par exemple, `"en"`, `"fr"`, `"es"`). **Ne s'applique pas à `gpt-transcribe`** : utilisez `languages`. Voir [language et languages](#language-and-languages). |
| `languages`         | Collection  | Les langues possibles de l'audio d'entrée au format ISO-639-1 (par exemple, `["en"; "fr"]`). **À utiliser avec `gpt-transcribe`**, à la place de `language`.                                                     |
| `prompt`            | Text        | Texte facultatif destiné à orienter le style du modèle ou à faire suite à un segment audio précédent.                                                                                                            |
| `response_format`   | Text        | Le format de la transcription générée (voir les formats ci-dessous). Valeur par défaut : `json`.                                                                                                                 |
| `stream`            | Boolean     | Activer la diffusion en continu de la réponse de transcription. Asynchrone : vous devez fournir une fonction de callback `onData` ; voir [transcriptions.create()](OpenAIAudioTranscriptionsAPI.md#create).      |
| `onData`            | 4D.Function | Avec `stream`, la fonction est appelée à chaque événement du flux, avec un [OpenAIAudioTranscriptionStreamResult](OpenAIAudioTranscriptionStreamResult.md). Obligatoire avec `stream`.                           |
| `temperature`       | Real        | Température d'échantillonnage comprise entre 0 et 1. N'est pas envoyé s'il n'est pas défini : la valeur par défaut du fournisseur est utilisée.                                                                  |
| `format`            | Text        | Le format audio, ex : "wav". Remplace l'extension du fichier ou le format déduit à partir de la signature d'un blob.                                                                                             |

### response_format

Les formats de sortie de transcription suivants sont pris en charge par OpenAI, en fonction du modèle :

| Format | Description                       | Propriété résultante à utiliser |
| ------ | --------------------------------- | ------------------------------- |
| `json` | JSON simple avec texte transcrit. | `text`, `transcription`         |
| `text` | Sortie en texte brut.             | `text`, `textContent`           |

### language et languages

Le fait d'indiquer la langue source au format ISO-639-1 peut améliorer la précision et réduire le temps de réponse. Le choix du paramètre à utiliser dépend du modèle :

- `gpt-transcribe` prend `languages`, une collection d'une ou plusieurs langues possibles. Il ne prend pas en charge `language`.
- Les modèles d'OpenAI plus anciens (qui sont retirés le 26 février 2027) et d'autres serveurs tels que whisper.cpp acceptent un seul langage, indiqué par le paramètre `language`.

N'envoyez pas les deux.

```4d
// gpt-transcribe
var $params:=cs.AIKit.OpenAIAudioTranscriptionParameters.new({languages: ["fr"]})
// autres modèles et serveurs
var $params:=cs.AIKit.OpenAIAudioTranscriptionParameters.new({language: "fr"})
```

Voici quelques codes de langue communs :
- `en` - Anglais
- `fr` - Français
- `es` - Espagnol
- `de` - allemand
- `it` - Italien
- `pt` - Portugais
- `zh` - Chinois
- `ja` - japonais

## Exemple

Transcription de base :

```4d
var $params:=cs.AIKit.OpenAIAudioTranscriptionParameters.new({languages: ["en"]})
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe"; $params)
```

Avec des mots attendus :

```4d
var $params:=cs.AIKit.OpenAIAudioTranscriptionParameters.new({keywords: ["4D"; "AIKit"]; languages: ["en"; "fr"]})
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe"; $params)
```

Texte brut :

```4d
var $params:=cs.AIKit.OpenAIAudioTranscriptionParameters.new({response_format: "text"})
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe"; $params)

var $text:=$result.textContent
```

## Voir également

- [OpenAIAudioTranscriptionsAPI](OpenAIAudioTranscriptionsAPI.md)
- [OpenAIAudioTranscriptionResult](OpenAIAudioTranscriptionResult.md)
- [OpenAIAudioTranscription](OpenAIAudioTranscription.md)
