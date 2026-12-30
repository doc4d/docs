---
id: usage-history
title: Usage history
slug: /commands/usage-history
displayed_sidebar: docs
---

<!--REF #_command_.Usage history.Syntax-->**Usage history** : Collection<!-- END REF-->
<!--REF #_command_.Usage history.Params-->
<div class="no-index">

| 引数 | 型 |  | 説明 |
| --- | --- | --- | --- |
| 戻り値 | Collection | &#8592; | 4D Server のライセンス使用状況と Web トラフィックの数値を格納した、1時間ごとに1つのオブジェクト。4D Server 以外では Null |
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

<!--REF #_command_.Usage history.Summary-->**Usage history** コマンドは、現在の時間帯とその前の 24 時間帯について、使用された 4D Client ライセンスと、4D Server が送信した Web トラフィックの 1時間ごとの数値を返します。<!-- END REF-->

これらは、4D Server 管理ウィンドウの [使用状況ページ](../../ServerWindow/usage.md) に表示される数値です。このコマンドを使用すると、ヘッドレスで実行されているサーバーを含め、あらゆる 4D Server でこれらの数値を取得することができます。たとえば、数値を保存したり、独自の監視ツールに送信したりできます。

:::note

このコマンドは、インタープリターモードまたはコンパイルモードの 4D Server 上でのみ実行できます: ストアドプロシージャー、サーバープロセス、または [サーバー上で実行](../../Project/project-method-properties.md#execute-on-server) 属性付きのプロジェクトメソッド内で実行します。その他のコンテキスト (リモートの 4D、4D シングルユーザー、tool4d、または 4D Volume Desktop と組み込まれたアプリケーション) から呼び出された場合には、エラーなしで `Null` を返します。

:::

### 時間帯

コマンドは、時刻の時間帯順 (古いものから順) に並べられた、1時間ごとに1つのオブジェクトを返します:

- 時間帯は、サーバーのローカル時刻における時計上の 1時間 (たとえば 10:00 から 11:00) です。
- 現在の時間帯は途中までのものです: その数値は、時間帯の開始からコマンドが呼び出された時点までをカバーします。通常、これはコレクションの最後の要素です。
- コレクションには最大 25 個の要素が格納されます: 現在の時間帯と、その前の 24 時間帯です。サーバーの起動から 25 時間未満の場合、最初の要素はサーバーが起動した時間帯であり、その数値はサーバーの起動時点から始まります。
- 数値はメモリ内にのみ保持されます。サーバーの再起動後は、再起動前に計測された数値は返されなくなります。ただし、同じマシン上で別の 4D Server が実行し続けていた場合は除きます ([同じマシン上のサーバー](#servers-on-the-same-machine) 参照)。

ローカル時計の変更は、次のように扱われます:

- 夏時間の終了時には、繰り返される時間帯は 1つの要素となり、120分間をカバーします。
- 夏時間の開始時には、スキップされた時間帯の要素はありません。
- サーバーの実行中に時計またはタイムゾーンがその他の理由で変更された場合、数値は現在のローカル時計の時間帯に割り当てられます。スキップされた時間帯の要素はなく、時計がすでにコレクション内にある時間帯に戻った場合、数値はその時間帯に加算されます。

### 返されるオブジェクト

コレクションの各オブジェクトは、以下のプロパティを持ちます:

| プロパティ | 型 | 説明 |
| --- | --- | --- |
| time | テキスト | サーバーのローカル時刻での時間帯の開始。ISO 8601 フォーマットで、その開始時点の UTC オフセットが続きます。例: "2026-12-15T10:00:00+01:00"。UTC オフセットがゼロの場合は "+00:00" と表記されます。 |
| clients | オブジェクト | 時間帯の中で同時に使用されたライセンスの最大数 (以下参照) |
| clients.desktop | 数値 | リモートの 4D セッションによって使用された 4D Client ライセンス |
| clients.restAndSQL | 数値 | その他すべてのセッションによって使用された 4D Client ライセンスおよび 4D REST Only ライセンス: REST セッション ([リモートデータストア](../../commands/open-datastore) のセッションを含む)、SQL セッション、MCP セッション |
| clients.writePro | 数値 | リモートの 4D ユーザーによって使用された 4D Write Pro ライセンス |
| clients.viewPro | 数値 | リモートの 4D ユーザーによって使用された 4D View Pro ライセンス |
| webBytesSent | オブジェクト | 時間帯の中で Web サーバーが送信したバイト数 (リクエストの種類別、以下参照) |
| webBytesSent.webDynamic | 数値 | 動的な Web リクエストに対して送信されたバイト数: `/4DACTION/` および `/4DSCRIPT/` URL、`.shtm` および `.shtml` ページ、`On Web Connection` データベースメソッドが応答したリクエスト |
| webBytesSent.webStatic | 数値 | 静的な Web リクエストに対して送信されたバイト数: Web フォルダーのファイル、および Qodly ページが読み込むファイル (`/$lib/` および `/$shared/` URL) |
| webBytesSent.rest | 数値 | [REST リクエスト](../../REST/gettingStarted.md) に対して送信されたバイト数。リモートデータストアのリクエスト、Qodly ページの REST 呼び出し、および [HTTP リクエストハンドラー](../../WebServer/http-request-handler.md) を含みます |
| webBytesSent.soap | 数値 | SOAP リクエスト (4D が公開する Web サービス) に対して送信されたバイト数 |
| webBytesSent.mcp | 数値 | 4D の MCP サーバーへのリクエストに対して送信されたバイト数 |
| webBytesSent.total | 数値 | 上記 5種類の合計 |

`clients` および `webBytesSent` のすべてのプロパティは常に存在し、数値です (何も使用・送信されなかった場合は 0)。

#### clients

`clients` の値は累積数ではなくピーク値です: 各時間帯について、値はその時間帯のいずれかの時点で同時に使用された、その種類のライセンスの最大数です。時間帯の中で使用されたライセンスは、時間帯の開始前に取得された場合や、終了前に解放された場合でもカウントされます。

- 4D Write Pro (または 4D View Pro) ライセンスは、リモートの 4D ユーザーが 4D Write Pro (または 4D View Pro) エリアを含むフォームを開いたときに使用されます。
- 4D Client ライセンスではなく、ライセンスの SQL サーバー製品を使用する SQL セッションはカウントされません。
- [使用状況ページ](../../ServerWindow/usage.md) の "4D Client (total)" の数値は返されません: これはその時間帯の `desktop` + `restAndSQL` です ([例題 5](#example-5) 参照)。

#### webBytesSent

`webBytesSent` の値は、その時間帯の *間に* 送信されたバイト数のみです。複数の時間帯にわたって送信されたバイト数を取得するには、それらの時間帯の値を合計します ([例題 2](#example-2) 参照)。

- レスポンスについてカウントされるバイト数は、4D がそのレスポンスのために書き込むすべてのバイトです: ステータスライン、ヘッダー、ボディ (チャンク形式のボディを含む)。圧縮されたレスポンスの場合は圧縮後のサイズがカウントされ、HTTPS の場合は暗号化前のバイト数がカウントされます。
- 受信したバイト数はカウントされません。
- 拒否されたリクエスト (たとえばステータス 401、403、404、429、503 のリクエストや、[HTTP ルール](../../WebServer/http-rules.md) によって拒否されたリクエスト) は、受け付けられたリクエストと同様に、その URL の種類でカウントされます。静的 Web サーバーが応答できないファイルへのリクエスト (`/$lib/` または `/$shared/` URL を除く。後述参照) は、`On Web Authentication` または `On Web Connection` データベースメソッドが存在する場合は `webDynamic` に、それ以外の場合は `webStatic` にカウントされます。
- 4D が認識しない HTTP メソッド (たとえば `FOO`) を使用したリクエストは、4D によってステータス 501 で拒否され、その URL のみによって決まる種類でカウントされます: たとえば `/rest/$catalog` は `rest`、`/4DACTION/...` は `webDynamic`、MCP URL は `mcp`、その他の URL は `On Web Connection` データベースメソッドが存在する場合でも `webStatic` にカウントされます。
- `/$lib/` または `/$shared/` URL (レンダラーおよび Qodly ページがサーバーから読み込むその他のファイル) へのすべてのレスポンスは、存在しないファイル (404) の場合も含め、`On Web Authentication` または `On Web Connection` データベースメソッドの有無や Web ライセンスにかかわらず、`webStatic` にカウントされます ([例題 7](#example-7) 参照)。Qodly ページの REST 呼び出しは `rest` にカウントされます。
- コンポーネントの Web サーバーは、ホストプロジェクトの Web サーバーと合わせてカウントされます。
- リモートの 4D アプリケーションのクライアント/サーバー接続、SQL 接続、Web 管理サーバー、リモートデバッガー、WebSocket 接続 (接続を開くリクエストを含む) によって送信されたバイト数はカウントされません。

:::note

Web データベースメソッドが存在し、Web ライセンスがクライアントを受け付ける場合、[データ収集](../../Admin/data-collect.md) は `/$lib/` または `/$shared/` URL への 404 レスポンスを `webServer` カウンターにカウントしますが、`Usage history` コマンドはこれを `webStatic` にカウントします。

:::

### 同じマシン上のサーバー {#servers-on-the-same-machine}

同じメジャーバージョンかつ同じリリースタイプ (R または LTS) の複数の 4D Server アプリケーションが同じマシン上で実行されている場合、それらは数値を共有します。これらの各サーバー上で、コマンドはすべてのサーバーの数値を合算したものを 1つのコレクションで返します (サーバーごとの数値は返しません):

- `webBytesSent` の値は、すべてのサーバーが送信したバイト数の合計です。
- `clients` の値は、すべてのサーバー全体で同時に使用されたライセンスの最大数です。
- 終了したサーバーの時間帯は、25 時間のウィンドウ内にある限り数値に残ります。再起動されたサーバーの以前の実行についても、その間に別のサーバーが実行し続けていた限り同様です。他のサーバーより後に起動したサーバーも、自身の起動前の時間帯を返します。
- 完了した時間帯の数値は、時間帯の終了から最大 5秒後には、これらすべてのサーバー上で同じになります。現在の時間帯については、他のサーバーの数値は最大 5秒前のものです。
- 最後に実行中のサーバーが終了すると、共有された数値は失われます: 次に起動したサーバーは自身の数値のみを返します。

サーバーは、マシン上で単独の場合、[評価版アプリケーション](../../Desktop/building.md#evaluation-application) としてビルドされている場合、または共有された数値にアクセスできない場合には、自身の数値のみを返します。それより前のリリースのサーバーは決してカウントされません。

## 例題 1

現在の時間帯の数値を読み取ります:

```4d
var $history:=Usage history
If ($history#Null)  // Null when not called on 4D Server
	var $current : Object:=$history[$history.length-1]
	// $current.time is, for example, "2026-12-15T10:00:00+01:00"
	// $current.clients.desktop: highest number of remote 4D licenses used at the same time since 10:00
	// $current.webBytesSent.rest: bytes sent for REST requests since 10:00
End if
```

## 例題 2 {#example-2}

返された時間帯全体での REST トラフィックと、REST および SQL ライセンスのピークを取得します:

```4d
var $history:=Usage history
var $restBytes:=$history.sum("webBytesSent.rest")  // bytes sent for REST requests over the window
var $restPeak:=$history.max("clients.restAndSQL")  // highest hourly peak of REST, SQL and MCP licenses
```

## 例題 3

リモートの 4D から数値を取得します。[サーバー上で実行](../../Project/project-method-properties.md#execute-on-server) 属性付きの `GetUsageHistory` プロジェクトメソッドを作成します:

```4d
// GetUsageHistory project method (Execute on Server)
#DECLARE() : Collection
return Usage history
```

リモートの 4D 上で、このメソッドを呼び出します。リモートの 4D 上で `Usage history` を直接呼び出すと `Null` が返されます:

```4d
var $history:=GetUsageHistory  // the figures of the server
```

## 例題 4

24 時間を超えて数値を保持します。サーバー上で実行されるストアドプロシージャー内で、終了したばかりの時間帯をファイルに保存します:

```4d
var $history:=Usage history
If ($history.length>1)
	var $lastHour : Object:=$history[$history.length-2]  // the last complete hour
	var $file:=File("/LOGS/usageHistory.jsonl")
	var $content:=$file.exists ? $file.getText() : ""
	$file.setText($content+JSON Stringify($lastHour)+"\n")
End if
```

## 例題 5 {#example-5}

使用状況ページに表示されるとおりに、各時間帯の "4D Client (total)" の値を取得します:

```4d
var $history:=Usage history
var $hour : Object
For each ($hour; $history)
	$hour.clientsTotal:=$hour.clients.desktop+$hour.clients.restAndSQL  // for example 14 + 6 = 20
End for each
```

## 例題 6

使用状況ページの **Web トラフィック** カテゴリーに描画されるとおりに、各時間帯の累積 REST トラフィックを取得します:

```4d
var $history:=Usage history
var $cumulated:=0
var $hour : Object
For each ($hour; $history)
	$cumulated+=$hour.webBytesSent.rest
	$hour.restCumulated:=$cumulated  // bytes sent for REST from the first hour to this one
End for each
```

## 例題 7 {#example-7}

サーバー上のストアドプロシージャー内で、`On Web Connection` データベースメソッドが存在する場合でも、存在しない Qodly ファイルへのリクエストが静的 Web トラフィックにカウントされることを確認します:

```4d
var $before:=Usage history
var $response : Text
var $status:=HTTP Get("http://localhost/$lib/missing.js"; $response)  // $status is 404
var $after:=Usage history
var $added:=$after[$after.length-1].webBytesSent.webStatic-$before[$before.length-1].webBytesSent.webStatic
// $added is the size of the 404 response; webBytesSent.webDynamic is unchanged
```

## 参照

[使用状況ページ](../../ServerWindow/usage.md)<br/>
[License info](../../commands/license-info)<br/>
[License usage](../../commands/license-usage)<br/>
[WEB Get server info](../../commands/web-get-server-info)

## プロパティ

|  |  |
| --- | --- |
| コマンド番号 | 1873 |
| スレッドセーフ | yes |
