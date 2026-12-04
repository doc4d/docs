---
id: opentelemetry
title: OpenTelemetry
slug: /commands/opentelemetry
displayed_sidebar: docs
---

<!-- REF #_command_.OpenTelemetry.Syntax -->**OpenTelemetry** : 4D.OpenTelemetry<!-- END REF -->
<!--REF #_command_.OpenTelemetry.Params-->
<div class="no-index">

| 引数 | 型 |  | 説明 |
| --- | --- | --- | --- |
| 戻り値 | [4D.OpenTelemetry](../../API/OpenTelemetryClass.md) | &#8592; | OpenTelemetry コネクター |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>履歴</summary>

|リリース|内容|
|---|---|
|21 R6|初出|

</details>
</div>

## 説明

`OpenTelemetry` コマンドは、<!-- REF #_command_.OpenTelemetry.Summary -->アプリケーションの OpenTelemetry コネクターを制御する `4D.OpenTelemetry` オブジェクトを返します<!-- END REF -->。

OpenTelemetry コネクターは、アプリケーションのトレース (データベース呼び出し、メソッドおよびコマンドの呼び出し、外部への HTTP 呼び出し、クライアント/サーバーリクエスト、REST および Web リクエスト) を OpenTelemetry コレクターまたはファイルに送信します。 概要については、[OpenTelemetry コネクター](../../Debugging/opentelemetry.md) を参照してください。

[`4D.OpenTelemetry`](../../API/OpenTelemetryClass.md) オブジェクトを使用すると、次のことができます:

- 設定を指定してコネクターを開始する、または実行中のコネクターの設定を置き換える ([`.start()`](../../API/OpenTelemetryClass.md#start))
- コネクターを停止する ([`.stop()`](../../API/OpenTelemetryClass.md#stop))、およびコネクターが実行中かどうかを確認する ([`.isRunning`](../../API/OpenTelemetryClass.md#isrunning))
- 独自のスパンを作成する ([`.startSpan()`](../../API/OpenTelemetryClass.md#startspan))、およびカレントスパンに属性を追加する ([`.setAttributes()`](../../API/OpenTelemetryClass.md#setattributes))

コネクターは 4D および 4D Server で利用可能です。 リモートの 4D では、`.start()` はエラーを返します。

## 例題 1

アプリケーションの REST リクエストとデータベース呼び出しをトレースし、スパンをファイルに書き込みます:

```4d
var $result : Object
$result:=OpenTelemetry.start({exporter: "file"; categories: {rest: True; database: True}})
If ($result.success)
	// the spans are written in the 4DOpenTelemetry.jsonl file of the Logs folder
End if
```

## 例題 2

請求書の作成処理を、専用のスパンで計測します:

```4d
var $span : 4D.Span:=OpenTelemetry.startSpan("invoice"; {customerID: $customerID})
// ... code that creates the invoice
$span.end()
```

## 参照

- [OpenTelemetry クラス](../../API/OpenTelemetryClass.md)
- [Span クラス](../../API/SpanClass.md)
- [OpenTelemetry コネクター](../../Debugging/opentelemetry.md)
- [ログファイル](../../Debugging/debugLogFiles.md)

## プロパティ

|  |  |
| --- | --- |
| コマンド番号 | 1873 |
| スレッドセーフ | ◯ |
