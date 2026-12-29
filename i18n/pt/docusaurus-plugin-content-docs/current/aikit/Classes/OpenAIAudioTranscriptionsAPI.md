---
id: openaiaudiotranscriptionsapi
title: OpenAIAudioTranscriptionsAPI
---

# OpenAIAudioTranscriptionsAPI

O `OpenAIAudioTranscriptionsAPI` transcreve áudio ou vídeo em texto (fala para texto).

Está disponível com `$client.audio.transcriptions`.

https://developers.openai.com/api/reference/resources/audio/subresources/transcriptions

## Funções

### create()

**create**(*file* : 4D.File, 4D.Blob ou Blob; *model* : Texto; *parameters* : OpenAIAudioTranscriptionParameters) : OpenAIAudioTranscriptionResult

Transcreve áudio para o idioma de entrada (fala para texto).

| Parâmetro      | Tipo                                                               | Descrição                                           |
|----------------|--------------------------------------------------------------------|-----------------------------------------------------|
| *file*         | 4D.File, 4D.Blob ou Blob                                               | O arquivo de áudio a ser transcrito. O OpenAI aceita arquivos de até 25 MB, nos formatos `flac`, `mp3`, `mp4`, `mpeg`, `mpga`, `m4a`, `ogg`, `wav` ou `webm`. |
| *model*        | Texto                                                              | O ID do modelo, `provider:model`, ou um [alias de modelo](../provider-model-aliases.md) (veja os modelos disponíveis abaixo). |
| *parameters*   | [OpenAIAudioTranscriptionParameters](OpenAIAudioTranscriptionParameters.md) | Parâmetros opcionais para transcrição.       |
| Resultado da função| [OpenAIAudioTranscriptionResult](OpenAIAudioTranscriptionResult.md) | O resultado contendo a transcrição.             |

Um erro é lançado se *file* não for um arquivo ou blob, se *model* estiver vazio, ou se `stream` for `True` sem um callback `onData`. Um *file* que não existe em disco lança o erro de arquivo do 4D ao ser lido: nenhuma requisição é enviada e os callbacks não são chamados.

O servidor identifica o formato do áudio pela extensão do nome do arquivo. O parâmetro `format` (ex.: `"wav"`) informa esse formato. Caso contrário, é a extensão do arquivo ou, para um blob, o formato deduzido da assinatura do conteúdo (`wav`, `ogg`, `flac`, `m4a`, `webm`, senão `mp3`).

#### Modelos Disponíveis

| Modelo                      | Descrição                                                       |
|-----------------------------|-----------------------------------------------------------------|
| `gpt-transcribe`            | Recomendado pelo OpenAI. Suporta `keywords` e `languages`. Formatos `json` e `text`. |

Os outros modelos de transcrição do OpenAI serão descontinuados em 26 de fevereiro de 2027: veja [Modelos OpenAI descontinuados](OpenAIAudioAPI.md#deprecated-openai-models).

https://developers.openai.com/api/reference/resources/audio/subresources/transcriptions/methods/create

#### Exemplo

```4d
var $audioFile:=File("/RESOURCES/audio/meeting.mp3")
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe")

If ($result.success)
    var $text:=$result.text
End if
```

Com sugestão de idioma: `gpt-transcribe` utiliza a coleção `languages`, não `language` (veja [language e languages](OpenAIAudioTranscriptionParameters.md#language-and-languages)):

```4d
var $params:=cs.AIKit.OpenAIAudioTranscriptionParameters.new({languages: ["fr"]})
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe"; $params)
```

Com palavras esperadas:

```4d
var $params:=cs.AIKit.OpenAIAudioTranscriptionParameters.new({keywords: ["4D"; "AIKit"]; languages: ["en"; "fr"]})
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe"; $params)
```

Transcrever um blob:

```4d
var $result:=$client.audio.transcriptions.create($audioBlob; "gpt-transcribe"; {format: "m4a"})
```

Transmitir o texto enquanto é transcrito (veja [chamada assíncrona](../asynchronous-call.md)):

```4d
$client.audio.transcriptions.create($audioFile; "gpt-transcribe"; {stream: True; \
    onData: Formula(MyDelta($1)); \
    onTerminate: Formula(MyEnd($1))})
```

`onData` recebe um [OpenAIAudioTranscriptionStreamResult](OpenAIAudioTranscriptionStreamResult.md) para cada evento: um `transcript.text.delta` para cada trecho de texto, depois `transcript.text.done` com o texto completo.

```4d
// MyDelta
#DECLARE($event : cs.AIKit.OpenAIAudioTranscriptionStreamResult)
If ($event.type="transcript.text.delta")
    Form.text+=$event.delta
End if
```

`onTerminate`, `onResponse` e `onError` recebem um [OpenAIAudioTranscriptionResult](OpenAIAudioTranscriptionResult.md), como na chamada síncrona: `text`, `transcription` e `usage` vêm do evento `transcript.text.done`.

```4d
// MyEnd
#DECLARE($result : cs.AIKit.OpenAIAudioTranscriptionResult)
If ($result.success)
    Form.text:=$result.text  // o texto completo
    Form.usage:=$result.usage  // se o servidor enviar
End if
```

:::note Um servidor que ignora `stream`, como o whisper.cpp, chama apenas `onTerminate`, com o mesmo resultado. Se o stream for interrompido antes do fim, `text` é o texto recebido até o momento.

:::

## Veja também

- [OpenAIAudioAPI](OpenAIAudioAPI.md)
- [OpenAIAudioTranscriptionParameters](OpenAIAudioTranscriptionParameters.md)
- [OpenAIAudioTranscriptionResult](OpenAIAudioTranscriptionResult.md)
- [OpenAIAudioTranscription](OpenAIAudioTranscription.md)
