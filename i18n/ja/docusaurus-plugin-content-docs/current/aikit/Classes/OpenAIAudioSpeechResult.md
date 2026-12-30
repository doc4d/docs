---
id: openaiaudiospeechresult
title: OpenAIAudioSpeechResult
---

# OpenAIAudioSpeechResult

The `OpenAIAudioSpeechResult` class handles the response from text-to-speech generation requests.

## 継承元

- [OpenAIResult](OpenAIResult.md)

## 計算プロパティ

| プロパティ      | 型    | 説明                                                          |
| ---------- | ---- | ----------------------------------------------------------- |
| `mimeType` | Text | Returns the content type of the response, ie. `audio/mpeg`. |

## 関数

### asBlob()

**asBlob**() : 4D.Blob

Returns the generated audio as a blob, or `Null` if there is no audio, ie. if the request fails.

| 引数  | 型       | 説明                                   |
| --- | ------- | ------------------------------------ |
| 戻り値 | 4D.Blob | The audio data as a blob, or `Null`. |

#### 例題

```4d
var $result:=$client.audio.speech.create("Hello world"; "speech"; "alloy")

var $blob:=$result.asBlob()
```

---

### saveToDisk()

**saveToDisk**(*file* : 4D.File) : Boolean

Saves the generated audio to disk.

| 引数     | 型       | 説明                                                                               |
| ------ | ------- | -------------------------------------------------------------------------------- |
| *ファイル* | 4D.File | The file where the audio will be saved.                                          |
| 戻り値    | Boolean | Returns `True` if the audio is successfully saved, `False` if there is no audio. |

#### 例題

```4d
var $result:=$client.audio.speech.create("Welcome to our application"; "speech"; "nova")

If ($result.success)
    var $saved:=$result.saveToDisk(Folder(fk desktop folder).file("welcome.mp3"))
    If ($saved)
        ALERT("Audio saved successfully!")
    End if
End if
```

With custom format:

```4d
var $params:=cs.AIKit.OpenAIAudioSpeechParameters.new({response_format: "wav"})
var $result:=$client.audio.speech.create("Test audio"; "speech"; "echo"; $params)

$result.saveToDisk(Folder(fk desktop folder).file("test.wav"))
```

## 参照

- [OpenAIAudioAPI](OpenAIAudioAPI.md)
- [OpenAIAudioSpeechParameters](OpenAIAudioSpeechParameters.md)
