---
id: openaiaudiospeechparameters
title: OpenAIAudioSpeechParameters
---

# OpenAIAudioSpeechParameters

A classe `OpenAIAudioSpeechParameters` foi projetada para configurar e gerenciar os parâmetros usados para a geração de texto em fala através da API OpenAI.

## Herda de

- [OpenAIParameters](OpenAIParameters.md)

## Propriedades

| Nome da Propriedade | Tipo   | Valor Padrão | Descrição                                                                                      |
|---------------------|--------|--------------|------------------------------------------------------------------------------------------------|
| `instructions`      | Texto  |              | Instruções adicionais para a voz. Não funciona com `tts-1` e `tts-1-hd`. A OpenAI aceita até 4096 caracteres. |
| `response_format`   | Texto  | `mp3`        | O formato de áudio a ser gerado: `mp3`, `opus`, `aac`, `flac`, `wav`, `pcm`.                   |
| `speed`             | Real   | 1.0          | A velocidade do áudio gerado. A OpenAI aceita de 0.25 até 4.0.                                 |
| `stream_format`     | Texto  | `audio`      | O formato do stream: `audio` ou `sse`. Com `sse`, a resposta é um texto de eventos, não um áudio: `asBlob()` retorna `Null`. |

### response_format

Os seguintes formatos de áudio são suportados pela OpenAI. Os valores não são verificados antes do envio: um servidor compatível pode suportar outros formatos, ou apenas alguns deles (por exemplo, Ollama suporta apenas `wav` e `pcm`, e tem `wav` como padrão).

| Formato | Descrição                                                        |
|---------|------------------------------------------------------------------|
| `mp3`   | MPEG Audio Layer III - amplamente suportado, boa compactação.    |
| `opus`  | Codec Opus - excelente para streaming e baixa latência.          |
| `aac`   | Advanced Audio Coding - boa qualidade, amplamente suportado.     |
| `flac`  | Free Lossless Audio Codec - compactação sem perdas.              |
| `wav`   | Waveform Audio - não compactado, tamanho de arquivo grande.      |
| `pcm`   | Pulse-Code Modulation - dados de áudio brutos, sem cabeçalhos.   |

### instructions

A propriedade `instructions` permite fornecer orientações adicionais ao modelo TTS sobre como entregar a fala. Este recurso **não está disponível com os modelos `tts-1` e `tts-1-hd`**.

Exemplos de instruções:
- "Fale em um tom alegre e entusiasmado"
- "Use uma voz calma e profissional"
- "Fale devagar e claramente, como se estivesse ensinando"

## Exemplo

```4d
var $params:=cs.AIKit.OpenAIAudioSpeechParameters.new()
$params.response_format:="wav"
$params.speed:=0.9

var $result:=$client.audio.speech.create("Hello world"; "speech"; "alloy"; $params)
```

Com instruções:

```4d
var $params:=cs.AIKit.OpenAIAudioSpeechParameters.new({
    instructions: "Speak with excitement and energy";
    response_format: "mp3"
})

var $result:=$client.audio.speech.create("Great news everyone!"; "speech"; "coral"; $params)
```

## Veja também

- [OpenAIAudioAPI](OpenAIAudioAPI.md)
- [OpenAIAudioSpeechResult](OpenAIAudioSpeechResult.md)
