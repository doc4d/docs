---
id: openaiaudiospeechresult
title: OpenAIAudioSpeechResult
---

# OpenAIAudioSpeechResult

The `OpenAIAudioSpeechResult` class handles the response from text-to-speech generation requests.

## Hereda

- [OpenAIResult](OpenAIResult.md)

## Propiedades calculadas

| Propiedad  | Tipo | Descripción                                                 |
| ---------- | ---- | ----------------------------------------------------------- |
| `mimeType` | Text | Returns the content type of the response, ie. `audio/mpeg`. |

## Funciones

### asBlob()

**asBlob**() : 4D.Blob

Returns the generated audio as a blob, or `Null` if there is no audio, ie. if the request fails.

| Parámetros | Tipo    | Descripción                          |
| ---------- | ------- | ------------------------------------ |
| Resultado  | 4D.Blob | The audio data as a blob, or `Null`. |

#### Ejemplo

```4d
var $result:=$client.audio.speech.create("Hello world"; "speech"; "alloy")

var $blob:=$result.asBlob()
```

---

### saveToDisk()

**saveToDisk**(*file* : 4D.File) : Boolean

Saves the generated audio to disk.

| Parámetros | Tipo    | Descripción                                                                      |
| ---------- | ------- | -------------------------------------------------------------------------------- |
| *file*     | 4D.File | The file where the audio will be saved.                                          |
| Resultado  | Boolean | Returns `True` if the audio is successfully saved, `False` if there is no audio. |

#### Ejemplo

```4d
var $result:=$client.audio.speech.create("Welcome to our application"; "speech"; "nova")

If ($result.success)
    var $saved:=$result.saveToDisk(Folder(fk desktop folder).file("welcome.mp3"))
    If ($saved)
        ALERT("Audio saved successfully!")
    End if
End if
```

Con formato personalizado:

```4d
var $params:=cs.AIKit.OpenAIAudioSpeechParameters.new({response_format: "wav"})
var $result:=$client.audio.speech.create("Test audio"; "speech"; "echo"; $params)

$result.saveToDisk(Folder(fk desktop folder).file("test.wav"))
```

## Ver también

- [OpenAIAudioAPI](OpenAIAudioAPI.md)
- [OpenAIAudioSpeechParameters](OpenAIAudioSpeechParameters.md)
