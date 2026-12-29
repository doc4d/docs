---
id: openaiaudiotranscriptionparameters
title: OpenAIAudioTranscriptionParameters
---

# OpenAIAudioTranscriptionParameters

A classe `OpenAIAudioTranscriptionParameters` foi projetada para configurar e gerenciar os parâmetros usados para transcrição de áudio (fala para texto) através da API OpenAI.

## Herda de

- [OpenAIParameters](OpenAIParameters.md)

## Propriedades

| Nome da Propriedade        | Tipo        | Descrição                                                                                      |
|----------------------------|-------------|------------------------------------------------------------------------------------------------|
| `chunking_strategy`        | Variant     | Estratégia para dividir o áudio em partes. Pode ser `"auto"` ou uma configuração de atividade de voz: `{type: "server_vad"; threshold: 0.5; silence_duration_ms: 300; prefix_padding_ms: 300}`. |
| `include`                  | Collection  | Informações adicionais para incluir na resposta. Pode conter `"logprobs"`.                     |
| `keywords`                 | Collection  | Palavras ou frases para orientar a transcrição (`gpt-transcribe`).                             |
| `language`                 | Text        | O idioma do áudio de entrada no formato ISO-639-1 (ex.: `"en"`, `"fr"`, `"es"`). **Não para `gpt-transcribe`**: use `languages`. Veja [language and languages](#language-and-languages). |
| `languages`                | Collection  | Os possíveis idiomas do áudio de entrada no formato ISO-639-1 (ex.: `["en"; "fr"]`). **Use com `gpt-transcribe`**, no lugar de `language`. |
| `prompt`                   | Text        | Texto opcional para orientar o estilo do modelo ou continuar um segmento de áudio anterior.    |
| `response_format`          | Text        | O formato da saída da transcrição (veja formatos abaixo). Padrão: `json`.                     |
| `stream`                   | Boolean     | Habilita o streaming da resposta da transcrição. Assíncrono: é necessário fornecer um callback `onData`, veja [transcriptions.create()](OpenAIAudioTranscriptionsAPI.md#create). |
| `onData`                   | 4D.Function | Com `stream`, função chamada para cada evento do stream, com um [OpenAIAudioTranscriptionStreamResult](OpenAIAudioTranscriptionStreamResult.md). Obrigatório com `stream`. |
| `temperature`              | Real        | Temperatura de amostragem entre 0 e 1. Não é enviado quando não definido: o padrão do provedor é usado. |
| `format`                   | Text        | O formato do áudio, ex.: `"wav"`. Substitui a extensão do arquivo, ou o formato deduzido da assinatura de um blob. |

### response_format

Os seguintes formatos de saída de transcrição são suportados pela OpenAI, dependendo do modelo:

| Formato         | Descrição                                               | Propriedade do resultado a ser usada |
|-----------------|--------------------------------------------------------|--------------------------------------|
| `json`          | JSON simples com o texto transcrito.                   | `text`, `transcription`              |
| `text`          | Saída em texto simples.                                | `text`, `textContent`                |

### language and languages

Fornecer o idioma de entrada no formato ISO-639-1 pode melhorar a precisão e reduzir a latência. Qual parâmetro usar depende do modelo:

- `gpt-transcribe` utiliza `languages`, uma collection com um ou mais idiomas possíveis. Não utiliza `language`.
- Os modelos antigos da OpenAI (descontinuados em 26 de fevereiro de 2027) e outros servidores como whisper.cpp utilizam `language`, um único idioma.

Não envie ambos.

```4d
// gpt-transcribe
var $params:=cs.AIKit.OpenAIAudioTranscriptionParameters.new({languages: ["fr"]})
// outros modelos e servidores
var $params:=cs.AIKit.OpenAIAudioTranscriptionParameters.new({language: "fr"})
```

Códigos de idioma comuns:
- `en` - Inglês
- `fr` - Francês
- `es` - Espanhol
- `de` - Alemão
- `it` - Italiano
- `pt` - Português
- `zh` - Chinês
- `ja` - Japonês

## Exemplo

Transcrição básica:

```4d
var $params:=cs.AIKit.OpenAIAudioTranscriptionParameters.new({languages: ["en"]})
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe"; $params)
```

Com palavras esperadas:

```4d
var $params:=cs.AIKit.OpenAIAudioTranscriptionParameters.new({keywords: ["4D"; "AIKit"]; languages: ["en"; "fr"]})
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe"; $params)
```

Texto simples:

```4d
var $params:=cs.AIKit.OpenAIAudioTranscriptionParameters.new({response_format: "text"})
var $result:=$client.audio.transcriptions.create($audioFile; "gpt-transcribe"; $params)

var $text:=$result.textContent
```

## Veja também

- [OpenAIAudioTranscriptionsAPI](OpenAIAudioTranscriptionsAPI.md)
- [OpenAIAudioTranscriptionResult](OpenAIAudioTranscriptionResult.md)
- [OpenAIAudioTranscription](OpenAIAudioTranscription.md)
