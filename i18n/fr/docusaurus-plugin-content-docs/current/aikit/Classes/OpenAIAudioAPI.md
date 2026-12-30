---
id: openaiaudioapi
title: OpenAIAudioAPI
---

# OpenAIAudioAPI

La classe `OpenAIAudioAPI` offre des fonctionnalités de traitement audio via l'API d'OpenAI, notamment la synthèse vocale et la transcription de la parole en texte.

https://developers.openai.com/api/reference/resources/audio

## Propriétés

| Propriété        | Type                                                            | Description                                                            |
| ---------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `transcriptions` | [OpenAIAudioTranscriptionsAPI](OpenAIAudioTranscriptionsAPI.md) | Transcrire un fichier audio ou vidéo en texte (reconnaissance vocale). |
| `speech`         | [OpenAIAudioSpeechAPI](OpenAIAudioSpeechAPI.md)                 | Générer un fichier audio à partir d'un texte (synthèse vocale).        |

```4d
var $text:=$client.audio.transcriptions.create(File("/RESOURCES/audio/meeting.mp3"); "gpt-transcribe").text
$client.audio.speech.create("Hello"; "speech"; "alloy").saveToDisk(File("/PACKAGE/hello.mp3"))  // "speech" : alias du modèle, voir provider-model-aliases.md
```

## Serveurs locaux

Définissez la propriété `baseURL` du client, ou utilisez les [alias de fournisseur et de modèle](../provider-model-aliases.md) pour utiliser un autre serveur. Testé avec :

| Server                                                                             | baseURL                   | `transcriptions.create()` | `speech.create()` |
| ---------------------------------------------------------------------------------- | ------------------------- | ------------------------- | ----------------- |
| [Ollama](https://docs.ollama.com/api/openai-compatibility)                         | http://127.0.0.1:11434/v1 | ✅                         | ✅                 |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp/tree/master/examples/server) | http://127.0.0.1:8080/v1  | ✅                         | ❌                 |

Lancez `whisper-server` avec l'option `--inference-path /v1/audio/transcriptions`, sinon cette URL renvoie une erreur 404.

```4d
var $client:=cs.AIKit.OpenAI.new({baseURL: "http://127.0.0.1:11434/v1"})  // ollama
var $result:=$client.audio.speech.create("Hello"; "phonon"; "Zoey"; {response_format: "wav"})
```

## Modèles OpenAI obsolètes

OpenAI a annoncé l'arrêt de ces modèles :

| Date d'arrêt    | Obsolète                                                                                | Remplacement OpenAI                                                                 |
| --------------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| 6 janvier 2027  | `tts-1`, `tts-1-hd`, `gpt-4o-mini-tts`                                                  | `gpt-realtime-2.1-mini`, via l'API Realtime (non disponible avec `speech.create()`) |
| 26 février 2027 | `whisper-1`, `gpt-4o-transcribe`, `gpt-4o-mini-transcribe`, `gpt-4o-transcribe-diarize` | `gpt-transcribe` ou `gpt-live-transcribe` via l'API Realtime                        |

L'API Realtime n'est pas disponible dans ce composant. Consultez la [page consacrée aux fonctionnalités obsolètes](https://developers.openai.com/api/docs/deprecations).
Ces dates ne concernent qu'OpenAI : les mêmes fonctionnalités continuent de fonctionner avec un [serveur local](#local-servers).

## Voir également

- [OpenAIAudioTranscriptionsAPI](OpenAIAudioTranscriptionsAPI.md)
- [OpenAIAudioSpeechAPI](OpenAIAudioSpeechAPI.md)
- [OpenAIAudioSpeechParameters](OpenAIAudioSpeechParameters.md)
- [OpenAIAudioSpeechResult](OpenAIAudioSpeechResult.md)
- [OpenAIAudioTranscriptionParameters](OpenAIAudioTranscriptionParameters.md)
- [OpenAIAudioTranscriptionResult](OpenAIAudioTranscriptionResult.md)
- [OpenAIAudioTranscription](OpenAIAudioTranscription.md)
