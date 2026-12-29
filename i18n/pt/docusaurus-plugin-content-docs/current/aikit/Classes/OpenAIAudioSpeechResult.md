---
id: openaiaudiospeechresult
title: OpenAIAudioSpeechResult
---

# OpenAIAudioSpeechResult

A classe `OpenAIAudioSpeechResult` gerencia a resposta das solicitações de geração de texto para fala.

## Herda de

- [OpenAIResult](OpenAIResult.md)

## Propriedades calculadas

| Propriedade | Tipo  | Descrição                                                    |
|-------------|-------|-------------------------------------------------------------|
| `mimeType`  | Texto | Retorna o tipo de conteúdo da resposta, ou seja, `audio/mpeg`. |

## Funções

### asBlob()

**asBlob**() : 4D.Blob

Retorna o áudio gerado como um blob, ou `Null` se não houver áudio, ou seja, se a solicitação falhar.

| Parâmetro        | Tipo     | Descrição                              |
|------------------|----------|----------------------------------------|
| Resultado da função | 4D.Blob  | Os dados de áudio como um blob, ou `Null`. |

#### Exemplo

```4d
var $result:=$client.audio.speech.create("Hello world"; "speech"; "alloy")

var $blob:=$result.asBlob()
```

---

### saveToDisk()

**saveToDisk**(*file* : 4D.File) : Boolean

Salva o áudio gerado em disco.

| Parâmetro        | Tipo      | Descrição                                              |
|------------------|-----------|--------------------------------------------------------|
| *file*           | 4D.File   | O arquivo onde o áudio será salvo.                     |
| Resultado da função | Boolean   | Retorna `True` se o áudio for salvo com sucesso, `False` se não houver áudio. |

#### Exemplo

```4d
var $result:=$client.audio.speech.create("Welcome to our application"; "speech"; "nova")

If ($result.success)
    var $saved:=$result.saveToDisk(Folder(fk desktop folder).file("welcome.mp3"))
    If ($saved)
        ALERT("Audio saved successfully!")
    End if
End if
```

Com formato personalizado:

```4d
var $params:=cs.AIKit.OpenAIAudioSpeechParameters.new({response_format: "wav"})
var $result:=$client.audio.speech.create("Test audio"; "speech"; "echo"; $params)

$result.saveToDisk(Folder(fk desktop folder).file("test.wav"))
```

## Veja também

- [OpenAIAudioAPI](OpenAIAudioAPI.md)
- [OpenAIAudioSpeechParameters](OpenAIAudioSpeechParameters.md)
