---
id: openaiaudiospeechapi
title: OpenAIAudioSpeechAPI
---

# OpenAIAudioSpeechAPI

`OpenAIAudioSpeechAPI` génère du son à partir de texte (synthèse vocale).

Elle est disponible avec `$client.audio.speech`.

https://developers.openai.com/api/reference/resources/audio/subresources/speech

## Fonctions

### create()

**create**(*input* : Text; *model* : Text; *voice* : Text ou Object; *parameters* : OpenAIAudioSpeechParameters) : OpenAIAudioSpeechResult

Génère un audio à partir d'un texte passé en entrée (synthèse vocale).

| Paramètres              | Type                                                          | Description                                                                              |
| ----------------------- | ------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| *input*                 | Text                                                          | Le texte à convertir en audio. OpenAI accepte jusqu'à 4096 caractères.                   |
| *model*                 | Text                                                          | L'ID du modèle, `provider:model`, ou un [alias de modèle](../provider-model-aliases.md). |
| *voice*                 | Text, Object                                                  | Le nom de la voix, ou une voix personnalisée sous la forme `{id: "voice_1234"}`.         |
| *parameters*            | [OpenAIAudioSpeechParameters](OpenAIAudioSpeechParameters.md) | Paramètres facultatifs pour la synthèse vocale.                                          |
| Résultat de la fonction | [OpenAIAudioSpeechResult](OpenAIAudioSpeechResult.md)         | Le résultat contenant l'audio généré.                                                    |

Une erreur est générée si *input*, *model* ou *voice* est vide. Les autres limites sont vérifiées par le serveur, qui renvoie alors une [erreur](OpenAIError.md) dans le résultat : elles dépendent du modèle et du serveur.

:::note OpenAI met fin à tous les modèles `/audio/speech` (`tts-1`, `tts-1-hd`, `gpt-4o-mini-tts`) le 6 janvier 2027 et annonce qu'aucun nouveau modèle ne sera proposé pour cette fonctionnalité : son remplaçant, `gpt-realtime-2.1-mini`, n'est disponible que via l'API Realtime, qui n'est pas incluse dans ce composant. Après cette date, la fonction `speech.create()` ne fonctionnera qu'avec un autre serveur fournissant un modèle de reconnaissance vocale, comme [Ollama](OpenAIAudioAPI.md#serveurs-locaux). Les exemples utilisent un [alias de modèle](../provider-model-aliases.md) nommé `speech`, défini dans `AIProviders.json`, ce qui permet de modifier le modèle sans avoir à modifier le code.

:::

#### Voix disponibles

`alloy`, `ash`, `ballad`, `cedar`, `coral`, `echo`, `fable`, `marin`, `nova`, `onyx`, `sage`, `shimmer`, `verse`

https://developers.openai.com/api/reference/resources/audio/subresources/speech/methods/create

#### Exemple

```4d
var $result:=$client.audio.speech.create("Hello, welcome to 4D AIKit!"; "speech"; "alloy")  // "speech": alias de modèle

If ($result.success)
    $result.saveToDisk(Folder(fk desktop folder).file("welcome.mp3"))
End if
```

Avec des paramètres :

```4d
var $params:=cs.AIKit.OpenAIAudioSpeechParameters.new({response_format: "wav"; speed: 1.2})
var $result:=$client.audio.speech.create("Fast speech in WAV format"; "speech"; "nova"; $params)
```

Utilisation d'instructions (avec OpenAI : non disponible avec `tts-1` et `tts-1-hd`) :

```4d
var $params:=cs.AIKit.OpenAIAudioSpeechParameters.new({instructions: "Speak in a cheerful and enthusiastic tone"})
var $result:=$client.audio.speech.create("Welcome to our podcast!"; "speech"; "coral"; $params)
```

En utilisant une [voix personnalisée](https://developers.openai.com/api/docs/guides/custom-voices) que vous avez déjà créée, à l'aide de son identifiant :

```4d
var $result:=$client.audio.speech.create("Hello"; "speech"; {id: "voice_1234"})
```

## Voir également

- [OpenAIAudioAPI](OpenAIAudioAPI.md)
- [OpenAIAudioSpeechParameters](OpenAIAudioSpeechParameters.md)
- [OpenAIAudioSpeechResult](OpenAIAudioSpeechResult.md)
