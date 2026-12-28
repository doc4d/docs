---
id: openaiaudiospeechapi
title: OpenAIAudioSpeechAPI
---

# OpenAIAudioSpeechAPI

O `OpenAIAudioSpeechAPI` gera áudio a partir de texto (texto para fala).

Está disponível com `$client.audio.speech`.

https://developers.openai.com/api/reference/resources/audio/subresources/speech

## Funções

### create()

**create**(*input* : Text; *model* : Text; *voice* : Text ou Object; *parameters* : OpenAIAudioSpeechParameters) : OpenAIAudioSpeechResult

Gera áudio a partir do texto de entrada (texto para fala).

| Parâmetro      | Tipo                                                     | Descrição                                                        |
|----------------|----------------------------------------------------------|------------------------------------------------------------------|
| *input*        | Text                                                     | O texto para gerar o áudio. A OpenAI aceita até 4096 caracteres. |
| *model*        | Text                                                     | O ID do modelo, `provider:model`, ou um [alias de modelo](../provider-model-aliases.md). |
| *voice*        | Text ou Object                                           | O nome da voz, ou uma voz personalizada como `{id: "voice_1234"}`.  |
| *parameters*   | [OpenAIAudioSpeechParameters](OpenAIAudioSpeechParameters.md) | Parâmetros opcionais para geração de fala.                    |
| Resultado da função| [OpenAIAudioSpeechResult](OpenAIAudioSpeechResult.md)    | O resultado contendo o áudio gerado.                         |

Um erro é lançado se *input*, *model* ou *voice* estiverem vazios. Os outros limites são verificados pelo servidor, que então retorna um [erro](OpenAIError.md) no resultado: eles dependem do modelo e do servidor.

:::note A OpenAI encerrará todos os modelos de `/audio/speech` (`tts-1`, `tts-1-hd`, `gpt-4o-mini-tts`) em 6 de janeiro de 2027, e não anunciou nenhum novo para essa finalidade: seu substituto, `gpt-realtime-2.1-mini`, está disponível apenas pela Realtime API, que não faz parte deste componente. Após essa data, `speech.create()` só funcionará com outro servidor que forneça um modelo de fala, como o [Ollama](OpenAIAudioAPI.md#local-servers). Os exemplos usam um [alias de modelo](../provider-model-aliases.md) chamado `speech`, definido em `AIProviders.json`, para que o modelo possa ser alterado sem modificar o código.

:::

#### Vozes Disponíveis

`alloy`, `ash`, `ballad`, `cedar`, `coral`, `echo`, `fable`, `marin`, `nova`, `onyx`, `sage`, `shimmer`, `verse`

https://developers.openai.com/api/reference/resources/audio/subresources/speech/methods/create

#### Exemplo

```4d
var $result:=$client.audio.speech.create("Hello, welcome to 4D AIKit!"; "speech"; "alloy")  // "speech": model alias

If ($result.success)
    $result.saveToDisk(Folder(fk desktop folder).file("welcome.mp3"))
End if
```

Com parâmetros:

```4d
var $params:=cs.AIKit.OpenAIAudioSpeechParameters.new({response_format: "wav"; speed: 1.2})
var $result:=$client.audio.speech.create("Fast speech in WAV format"; "speech"; "nova"; $params)
```

Usando instruções (com OpenAI: não disponível com `tts-1` e `tts-1-hd`):

```4d
var $params:=cs.AIKit.OpenAIAudioSpeechParameters.new({instructions: "Speak in a cheerful and enthusiastic tone"})
var $result:=$client.audio.speech.create("Welcome to our podcast!"; "speech"; "coral"; $params)
```

Usando uma [voz personalizada](https://developers.openai.com/api/docs/guides/custom-voices) que você já criou, pelo seu ID:

```4d
var $result:=$client.audio.speech.create("Hello"; "speech"; {id: "voice_1234"})
```

## Veja também

- [OpenAIAudioAPI](OpenAIAudioAPI.md)
- [OpenAIAudioSpeechParameters](OpenAIAudioSpeechParameters.md)
- [OpenAIAudioSpeechResult](OpenAIAudioSpeechResult.md)
