---
id: openaiaudiotranscriptionstreamresult
title: OpenAIAudioTranscriptionStreamResult
---

# OpenAIAudioTranscriptionStreamResult

La classe `OpenAIAudioTranscriptionStreamResult` est un événement lié à une transcription en continu, reçu par la fonction de callback `onData` de [transcriptions.create()](OpenAIAudioTranscriptionsAPI.md#create) avec `stream: True`.

Le serveur envoie un événement `transcript.text.delta` pour chaque fragment de texte, puis un événement `transcript.text.done` contenant le texte complet. `onTerminate`, `onResponse` et `onError` reçoivent un objet [OpenAIAudioTranscriptionResult](OpenAIAudioTranscriptionResult.md), tout comme l'appel synchrone.

## Hérite de

- [OpenAIStreamResult](OpenAIStreamResult.md)

## Propriétés calculées

| Propriété   | Type       | Description                                                                                                                                |
| ----------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `type`      | Text       | Le type de l'événement : `transcript.text.delta`, `transcript.text.done` ou `transcript.text.segment` (au format `diarized_json`).         |
| `delta`     | Text       | Le fragment de texte ajouté par un événement `transcript.text.delta`. Vide pour les autres événements.                                     |
| `text`      | Text       | Le texte complet de l'événement `transcript.text.done`, ou le texte d'un événement `transcript.text.segment`. Vide pour un delta.          |
| `done`      | Boolean    | `True` pour le dernier événement, `transcript.text.done`.                                                                                  |
| `logprobs`  | Collection | Les probabilités logarithmiques des tokens de l'événement, avec `include: ["logprobs"]`. `Null` sinon.                                     |
| `languages` | Collection | Les langues détectées dans le fichier audio, sous forme d'objets dotés d'un `code`, dans l'événement `transcript.text.done`. `Null` sinon. |
| `segmentId` | Text       | L'identifiant du segment journalisé d'un delta, ou d'un événement `transcript.text.segment`. Sinon, vide.                                  |
| `usage`     | Object     | Usage dans l'événement `transcript.text.done` : voir [usage](OpenAIAudioTranscriptionResult.md#usage). Hérité.                             |

L'événement lui-même se trouve dans la propriété `data`.

## Exemple

```4d
// MyDelta : afficher le texte au fur et à mesure de sa transcription
#DECLARE($event : cs.AIKit.OpenAIAudioTranscriptionStreamResult)
If ($event.type="transcript.text.delta")
    Form.text+=$event.delta
End if
```

## Voir également

- [OpenAIAudioTranscriptionsAPI](OpenAIAudioTranscriptionsAPI.md)
- [OpenAIAudioTranscriptionResult](OpenAIAudioTranscriptionResult.md)
