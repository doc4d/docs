---
id: openaiaudioapi
title: OpenAIAudioAPI
---

# OpenAIAudioAPI

O `OpenAIAudioAPI` fornece funcionalidades para processamento de áudio usando a API da OpenAI, incluindo geração de texto para fala e transcrição de fala para texto.

https://developers.openai.com/api/reference/resources/audio

## Propriedades

| Propriedade      | Tipo                                                            | Descrição |
|------------------|-----------------------------------------------------------------|-----------|
| `transcriptions` | [OpenAIAudioTranscriptionsAPI](OpenAIAudioTranscriptionsAPI.md) | Transcreve áudio ou vídeo em texto (fala para texto). |
| `speech`         | [OpenAIAudioSpeechAPI](OpenAIAudioSpeechAPI.md)                 | Gera áudio a partir de texto (texto para fala). |

```4d
var $text:=$client.audio.transcriptions.create(File("/RESOURCES/audio/meeting.mp3"); "gpt-transcribe").text
$client.audio.speech.create("Hello"; "speech"; "alloy").saveToDisk(File("/PACKAGE/hello.mp3"))  // "speech": model alias, see provider-model-aliases.md
```

## Servidores locais

Defina o `baseURL` do client, ou utilize os [aliases de provider e modelo](../provider-model-aliases.md), para usar outro servidor. Testado com:

| Servidor | baseURL | `transcriptions.create()` | `speech.create()` |
|----------|---------|---------------------------|-------------------|
| [Ollama](https://docs.ollama.com/api/openai-compatibility) | http://127.0.0.1:11434/v1 | ✅ | ✅ |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp/tree/master/examples/server) | http://127.0.0.1:8080/v1 | ✅ | ❌ |

Inicie o `whisper-server` com `--inference-path /v1/audio/transcriptions`, caso contrário esta URL retorna 404.

```4d
var $client:=cs.AIKit.OpenAI.new({baseURL: "http://127.0.0.1:11434/v1"})  // ollama
var $result:=$client.audio.speech.create("Hello"; "phonon"; "Zoey"; {response_format: "wav"})
```

## Modelos OpenAI descontinuados

A OpenAI anunciou a descontinuação destes modelos:

| Data de descontinuação | Descontinuado | Substituto OpenAI |
|-----------------------|---------------|-------------------|
| 6 de janeiro de 2027 | `tts-1`, `tts-1-hd`, `gpt-4o-mini-tts` | `gpt-realtime-2.1-mini`, via Realtime API (não disponível com `speech.create()`) |
| 26 de fevereiro de 2027 | `whisper-1`, `gpt-4o-transcribe`, `gpt-4o-mini-transcribe`, `gpt-4o-transcribe-diarize` | `gpt-transcribe`, ou `gpt-live-transcribe` via Realtime API |

A Realtime API não está disponível neste componente. Veja a [página de descontinuações](https://developers.openai.com/api/docs/deprecations).
Essas datas dizem respeito apenas à OpenAI: as mesmas funções continuam funcionando com um [servidor local](#local-servers).

## Veja também

- [OpenAIAudioTranscriptionsAPI](OpenAIAudioTranscriptionsAPI.md)
- [OpenAIAudioSpeechAPI](OpenAIAudioSpeechAPI.md)
- [OpenAIAudioSpeechParameters](OpenAIAudioSpeechParameters.md)
- [OpenAIAudioSpeechResult](OpenAIAudioSpeechResult.md)
- [OpenAIAudioTranscriptionParameters](OpenAIAudioTranscriptionParameters.md)
- [OpenAIAudioTranscriptionResult](OpenAIAudioTranscriptionResult.md)
- [OpenAIAudioTranscription](OpenAIAudioTranscription.md)
