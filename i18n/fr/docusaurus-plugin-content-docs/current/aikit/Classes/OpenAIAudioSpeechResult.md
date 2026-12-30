---
id: openaiaudiospeechresult
title: OpenAIAudioSpeechResult
---

# OpenAIAudioSpeechResult

La classe `OpenAIAudioSpeechResult` gère la réponse aux requêtes de synthèse vocale.

## Hérite de

- [OpenAIResult](OpenAIResult.md)

## Propriétés calculées

| Propriété  | Type | Description                                                         |
| ---------- | ---- | ------------------------------------------------------------------- |
| `mimeType` | Text | Renvoie le type de contenu de la réponse, par exemple `audio/mpeg`. |

## Fonctions

### asBlob()

**asBlob**() : 4D.Blob

Retourne l'audio généré sous la forme d'un blob, ou `Null` s'il n'y a pas d'audio, c'est à dire si la requête échoue.

| Paramètres              | Type    | Description                                      |
| ----------------------- | ------- | ------------------------------------------------ |
| Résultat de la fonction | 4D.Blob | Les données audio sous forme de blob, ou `Null`. |

#### Exemple

```4d
var $result:=$client.audio.speech.create("Hello world"; "speech"; "alloy")

var $blob:=$result.asBlob()
```

---

### saveToDisk()

**saveToDisk**(*file* : 4D.File) : Boolean

Enregistre le fichier audio généré sur le disque.

| Paramètres              | Type    | Description                                                                      |
| ----------------------- | ------- | -------------------------------------------------------------------------------- |
| *file*                  | 4D.File | Le fichier dans lequel l'audio sera enregistré.                                  |
| Résultat de la fonction | Boolean | Renvoie `True` si l'audio a bien été enregistré, `False` s'il n'y a pas d'audio. |

#### Exemple

```4d
var $result:=$client.audio.speech.create("Welcome to our application"; "speech"; "nova")

If ($result.success)
    var $saved:=$result.saveToDisk(Folder(fk desktop folder).file("welcome.mp3"))
    If ($saved)
        ALERT("Audio saved successfully!")
    End if
End if
```

Avec un format personnalisé :

```4d
var $params:=cs.AIKit.OpenAIAudioSpeechParameters.new({response_format: "wav"})
var $result:=$client.audio.speech.create("Test audio"; "speech"; "echo"; $params)

$result.saveToDisk(Folder(fk desktop folder).file("test.wav"))
```

## Voir également

- [OpenAIAudioAPI](OpenAIAudioAPI.md)
- [OpenAIAudioSpeechParameters](OpenAIAudioSpeechParameters.md)
