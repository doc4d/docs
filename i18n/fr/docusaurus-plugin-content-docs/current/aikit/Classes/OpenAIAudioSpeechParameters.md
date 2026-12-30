---
id: openaiaudiospeechparameters
title: OpenAIAudioSpeechParameters
---

# OpenAIAudioSpeechParameters

La classe `OpenAIAudioSpeechParameters` est conçue pour configurer et gérer les paramètres utilisés pour la synthèse vocale via l'API OpenAI.

## Hérite de

- [OpenAIParameters](OpenAIParameters.md)

## Propriétés

| Nom de propriété  | Type | Valeur par défaut | Description                                                                                                                                                                                        |
| ----------------- | ---- | ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `instructions`    | Text |                   | Instructions supplémentaires pour la voix. Ne fonctionne pas avec `tts-1` et `tts-1-hd`. OpenAI accepte jusqu'à 4096 caractères.                                                                   |
| `response_format` | Text | `mp3`             | Format audio à générer : `mp3`, `opus`, `aac`, `flac`, `wav`, `pcm`.                                                                                                                               |
| `speed`           | Real | 1.0               | Vitesse de la séquence audio générée. OpenAI accepte des valeurs comprises entre 0,25 et 4,0.                                                                                                      |
| `stream_format`   | Text | `audio`           | Format du flux : `audio` ou `sse`. Avec `sse`, la réponse est une liste d'événements contenant des fragments audio encodés en Base64 (texte), et non un fichier audio : `asBlob()` renvoie `Null`. |

### response_format

Les formats audio suivants sont pris en charge par OpenAI. Les valeurs ne sont pas vérifiées avant l'envoi : un serveur compatible pourrait prendre en charge d'autres formats, ou seulement certains d'entre eux (par exemple, Ollama ne prend en charge que les formats `wav` et `pcm`, et utilise `wav` par défaut).

| Format | Description                                                                                     |
| ------ | ----------------------------------------------------------------------------------------------- |
| `mp3`  | MPEG Audio Layer III : largement pris en charge, bonne compression.                             |
| `opus` | Codec Opus : idéal pour le streaming et offrant une faible latence.                             |
| `aac`  | Advanced Audio Coding : bonne qualité, largement pris en charge.                                |
| `flac` | Free Lossless Audio Codec - compression sans perte.                                             |
| `wav`  | Waveform Audio - non compressé, grande taille de fichier.                                       |
| `pcm`  | Modulation par impulsions codées (Pulse-Code Modulation) - données audio brutes, sans en-têtes. |

### instructions

La propriété `instructions` vous permet de fournir des indications supplémentaires au modèle TTS sur la manière de prononcer le texte. Cette fonctionnalité n'est **pas disponible avec les modèles `tts-1` et `tts-1-hd`**.

Exemples d'instructions :
- "Parle avec un ton joyeux et enthousiaste"
- "Utilise une voix calme et professionnelle"
- "Parle lentement et clairement, comme si tu donnais un cours"

## Exemple

```4d
var $params:=cs.AIKit.OpenAIAudioSpeechParameters.new()
$params.response_format:="wav"
$params.speed:=0.9

var $result:=$client.audio.speech.create("Hello world"; "speech"; "alloy"; $params)
```

Avec des instructions :

```4d
var $params:=cs.AIKit.OpenAIAudioSpeechParameters.new({
    instructions: "Speak with excitement and energy";
    response_format: "mp3"
})

var $result:=$client.audio.speech.create("Great news everyone!"; "speech"; "coral"; $params)
```

## Voir également

- [OpenAIAudioAPI](OpenAIAudioAPI.md)
- [OpenAIAudioSpeechResult](OpenAIAudioSpeechResult.md)
