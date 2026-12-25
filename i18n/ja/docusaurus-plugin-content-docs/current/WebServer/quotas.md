---
id: quotas
title: Quotas & Usage
---

Web アプリケーションはたくさんの異なるクライアントからリクエストを受信することで、様々なレベルのトラフィックやリソース消費が発生することが有り得ます。適切な制限なしでは、単一または複数のクライアントからの過剰のアクティビティによってWeb サーバーのパフォーマンスや利用可能性に影響を及ぼす可能性があります。
Web サーバークォータを使用して、トラフィック、リクエスト、アクティブなセッション数、ゲストセッション、そしてREST エンティティセットを制約することで、リソースの使用状況を管理することができます。 Web サーバークォータは、グローバルレベル(全てのセッションに対して)、セッションデフォルトレベル(それぞれの新しいセッションに対して)、あるいはカレントのREST セッションレベルにおいて設定することができます。

Setting relevant quotas requires knowing how your web server is actually used. To help you with this, 4D can measure the web server activity over the last 30 days: inbound and outbound data volumes, request counts, and peaks of active sessions, Guest sessions and REST entity sets. By analyzing these [usage measures](#recording-web-usage) over time, you can identify traffic peaks and typical volumes, and [define finer, better-calibrated quotas](#defining-quotas-from-web-usage) that protect the server without blocking legitimate traffic.

:::tip 関連したBlog 記事

[A 4D web server that knows when to say No](https://blog.4d.com/a-4d-web-server-that-knows-when-to-say-no/)  
[From real web traffic to the right web server quotas](https://blog.4d.com/from-real-web-traffic-to-the-right-web-server-quotas)

:::

## 要件

Quota configuration and usage measurements require [scalable sessions](./sessions.md#enabling-web-sessions) to be enabled.

## クォータの設定方法

### 開始時

開始時に、ホストWeb サーバーまたはコンポーネントのWeb サーバーの[`WebServer.start()`](../API/WebServerClass.md#start) に渡したオブジェクトの`quotas` プロパティ内にてクォータを設定することができます。ホストWeb サーバーの場合に限り、[`Project/Sources`](../Project/architecture.md#sources) フォルダ内に保存された**HTTPQuotas.json** ファイルからクォータをロードすることもできます。

#### `quotas` プロパティの使用

クォータは、[`start()`](../API/WebServerClass.md#start) 関数に渡した*settings* 引数内の`quotas` プロパティを使用して定義することが可能です。

```4d

var $quotas:={}
$quotas.inBytesPerMin:=20000000

WEB Server().start({quotas: $quotas})
```

#### HTTPQuotas.json ファイルを使用して設定する

ホストWeb サーバーの場合、**HTTPQuotas.json** ファイルを作成し、[`Project/Sources`](../Project/architecture.md#sources) フォルダ内に保管しておくことができます。ファイルはホストWeb サーバーによって起動時にロードされます。このファイルは、プロパティが[クォータプロパティ名](../API/QuotaManagerClass.md) であるJSON オブジェクトを格納していなければなりません:

```json title="/Project/Sources/HTTPQuotas.json"
{
    "inBytesPerHour": 100000000,
    "inBytesPerHourPerSession": 10000000,
    "nbRequestsPerMin": 1000,
    "nbRequestsPerMinPerSession": 100
}
```

**HTTPQuotas.json** ファイルの中身が不正な形式のJSON であった場合、Web サーバーは開始されず、エラー*551 - JSON malformed* を返します。

Web サーバー起動時に`settings.quotas` が渡されていた場合、**HTTPQuotas.json** は無視されます。

### ランタイム

実行中のWeb サーバーに対しては、[`WebServer.quotas`](../API/WebServerClass.md#quotas) プロパティを通してクォータを更新することができます。行った変更はその後のWeb サーバーの動作に適用されます。セッションのデフォルトのクォータは、クォータの値が更新された後に作成された新規のセッションに対して適用されます。

### カレントのRESTセッションクォータ

[`Session.quotas`](../API/SessionClass.md#quotas) プロパティは、カレントのREST セッションに対するクォータを設定します。これはカレントの使用状況の値を提供し、セッションのREST エンティティセットの制限とタイムアウトを設定することができます。これらのクォータは[`WebServer.quotas`](../API/WebServerClass.md#quotas) を通して設定されるセッションのデフォルトクォータとは異なります。これらは新しいWeb セッションが作成されたときに適用されます。

### 例題

以下の例では、約20人が時折使用するような内部アプリケーションに対して、その起動時にWeb サーバークォータを設定する場合を考えます:

```4d

var $quotas:={}
var $webServer : Object:=WEB Server

// Web サーバー上で1分間のタイムウィンドウ内で受け入れる入力バイトの最大数
$quotas.inBytesPerMin:=20000000

// セッションに対して1分間のタイムウィンドウ内で送信される出力バイトの最大数
$quotas.outBytesPerMinPerSession:=10000000

// Web サーバー上でアクティブなセッションの最大数
$quotas.nbSessions:=50

// Web サーバー上の認証されていないセッションの最大数
$quotas.nbGuestSessions:=10

// Web サーバー上で1分間のタイムウィンドウ内で受け入れるリクエストの最大数
$quotas.nbRequestsPerMin:=500

// Web サーバー上で1時間のタイムウィンドウ内で受け入れるリクエストの最大数
$quotas.nbRequestsPerHour:=20000

// この設定でWeb サーバーを起動する
$webServer.start({quotas: $quotas})
```

To choose appropriate values, you can [record the web server usage](#recording-web-usage) and analyze the traffic peaks and volumes observed over the last 30 days. You can then [derive recommended quotas from these measures](#defining-quotas-from-web-usage).

## クォータの適用

Web サーバーは、受信するリクエストごとに事前処理中にクォータをチェックします。これは[`On Web Connection`](./httpRequests.md#on-web-connection) データベースメソッドが(定義されていたとしても)呼び出される前にチェックします:

1. セッションクォータが設定されていれば、それが最初にチェックされます。
2. リクエストが受け入れられると、サーバーグローバルクォータがチェックされます。
3. 両方のチェックに合格すると、リクエストが処理されます。

いずれかのクォータを超過していた場合、そのリクエストは**HTTP 429 Too Many Requests** レスポンスで拒否されます。 Web プロセスは作成されず、[`On Web Connection`](./httpRequests.md#on-web-connection) は(定義されていたとしても)呼び出されません。

レスポンスが送信中に出力バイトのクォータを超えた場合、カレントのリクエストは中断されます。上記の事前処理ルールは、同じ時間ウィンドウ内の次のリクエストに適用されます。

### レート制限レスポンス

レート制限クォータは固定の時間ウィンドウを使用します。クォータに達した場合、それ以降のリクエストはカレントの1分または1時間のウィンドウが終了されまで拒否されます。 **HTTP 429 Too Many Requests** レスポンスには`Retry-After` ヘッダーが含まれ、さらなるリクエストを送信するまでに待機すべき時間を格納しています。

同時接続クォータ(`nbSessions`、 `nbGuestSessions`、および `nbEntitySetsPerSession`)のいずれかが上限に達した場合、クォータの上限を下回るまで、空の`Retry-After` ヘッダーがレスポンスに含まれます。

入力バイトクォータは、ヘッダーと本文を含めて、リクエストに対して受信された全てのデータに対して適用されます。出力バイトクォータはWeb サーバーの圧縮設定に関わらず、圧縮されていないレスポンスのサイズに基づいて評価されます。

### クォータ値

クォータ制限は正の整数でなければなりません。 *Undefined* 値の場合は、クォータが設定されておらず、適用もされていないことを意味します。クォータの値をゼロまたは負の値に設定した場合にはエラーが生成され、既存のクォータの値は変更されないままとなります。

To reset a quota value, pass *Null* in the property, for example:

```4d
WEB Server.quotas.inBytesPerHour:=Null //resets the quota
```

クォータのカウンターは各4D Server インスタンスごとにメモリに保存され、複数のサーバーインスタンス間で共有されることはありません。

### コンポーネントWebサーバー

コンポーネントのWeb サーバーに対して設定されたクォータはそのサーバーに対してのみ適用され、ホストWeb サーバーや他のコンポーネントのWeb サーバーに対して設定されたクォータとは独立しています。

[**HTTPQuotas.json**](#httpquotasjson-ファイルを使用して設定する) 設定ファイルはホストのWeb サーバーに対してのみ適用されます。コンポーネントWeb サーバーに対しては、Web サーバーの[`.quotas`](../API/WebServerClass.md#quotas) プロパティマッタはセッションの[`.quotas`](../API/SessionClass.md#quotas) プロパティを使用して設定する必要があります。

## Web usage

Usage measures are the basis for [defining your quotas](#defining-quotas-from-web-usage): they show the volumes and peaks actually reached by your web server, so that quotas can be set above normal activity and below the level that would overload the server.

### Web使用状況の記録

Web usage recording is optional, and is disabled by default. To enable it, pass `recordUsage: True` in the *settings* parameter of the [`WebServer.start()`](../API/WebServerClass.md#start) function. When this option is set, usage is computed while the web server is running and is regularly saved on disk in JSON format, so that it is not lost when the web server is stopped or restarted.

```4d
var $settings:={recordUsage: True}
WEB Server.start($settings)
```

Web usage can be recorded for the host web server and for [component web servers](./webServerObject.md).

:::note

- Sent data volumes are computed **before** compression.
- If the usage file cannot be saved (read-only folder, no more disk space...), the same rules as for log files apply.
- If the persisted usage file is invalid or partially written when loaded at startup, it is rejected and an empty usage model is created.

:::

### Web使用状況の読み取り

Call the [`WebServer.getUsage()`](../API/WebServerClass.md#getusage) function to get a `WebUsage` object. Usage can be read at any time, including when the web server is not launched.

```4d
var $usage:=WEB Server.getUsage()
```

### WebUsage object

The `WebUsage` object covers the **last 30 days**. It contains a `serverUsage` collection of 30 *day* objects, each of them containing an `hours` collection of 24 *hour* objects.

- Days and hours are ordered from the **oldest to the most recent**: the last day is at index 29 and the last hour is at index 23.
- Periods with no activity are kept, with zero values.

#### Day object

A day object provides the global activity of the day. These values are the sum of the 24 hour objects.

| プロパティ                       | 型          | 説明                                     |
| --------------------------- | ---------- | -------------------------------------- |
| in.bytes    | Number     | Total bytes received during the day    |
| in.requests | Number     | Total requests received during the day |
| out.bytes   | Number     | Total bytes sent during the day        |
| hours                       | Collection | Collection of 24 hour objects          |

#### Hour object

An hour object provides the detailed activity of the hour.

| プロパティ                                 | 型      | 説明                                                                     |
| ------------------------------------- | ------ | ---------------------------------------------------------------------- |
| in.bytes              | Number | Total bytes received by the server                                     |
| in.requests           | Number | Total requests received by the server                                  |
| in.sessionBytes       | Number | Highest total of bytes received by a single session                    |
| in.sessionRequests    | Number | Highest total of requests received by a single session                 |
| in.peakMinuteBytes    | Number | Peak of bytes received during any one-minute interval                  |
| in.peakMinuteRequests | Number | Peak of requests received during any one-minute interval               |
| out.bytes             | Number | Total bytes sent by the server                                         |
| out.sessionBytes      | Number | Highest total of bytes sent by a single session                        |
| out.peakMinuteBytes   | Number | Peak of bytes sent during any one-minute interval                      |
| peakSessionEntitySetCount             | Number | Highest number of active entity sets observed in a single REST session |
| activeSessionsPeak                    | Number | Peak of active sessions                                                |
| activeGuestSessionsPeak               | Number | Peak of Guest sessions                                                 |

#### 例題

Only 2 days out of 30 are represented.

```json
{
  "serverUsage": [
    {
      "in": {
        "bytes": 200000,
        "requests": 450
      },
      "out": {
        "bytes": 250000
      },
      "hours": [
        {
          "in": {
            "bytes": 1000,
            "sessionBytes": 10,
            "requests": 50,
            "sessionRequests": 10,
            "peakMinuteBytes": 50,
            "peakMinuteRequests": 5
          },
          "out": {
            "bytes": 2000,
            "sessionBytes": 10,
            "peakMinuteBytes": 500
          },
          "peakSessionEntitySetCount": 2000,
          "activeSessionsPeak": 100,
          "activeGuestSessionsPeak": 10
        },
        {
          "in": {
            "bytes": 1052,
            "sessionBytes": 10,
            "requests": 50,
            "sessionRequests": 10,
            "peakMinuteBytes": 52,
            "peakMinuteRequests": 5
          },
          "out": {
            "bytes": 2100,
            "sessionBytes": 10,
            "peakMinuteBytes": 525
          },
          "peakSessionEntitySetCount": 500,
          "activeSessionsPeak": 5,
          "activeGuestSessionsPeak": 2
        }
        // ... Until hour 24
      ]
    },
    {
      "in": {
        "bytes": 50000,
        "requests": 4000
      },
      "out": {
        "bytes": 300000
      },
      "hours": [
        {
          "in": {
            "bytes": 3000,
            "sessionBytes": 10,
            "requests": 100,
            "sessionRequests": 10,
            "peakMinuteBytes": 100,
            "peakMinuteRequests": 5
          },
          "out": {
            "bytes": 1000,
            "sessionBytes": 10,
            "peakMinuteBytes": 30
          },
          "peakSessionEntitySetCount": 200,
          "activeSessionsPeak": 200,
          "activeGuestSessionsPeak": 10
        },
        {
          "in": {
            "bytes": 2150,
            "sessionBytes": 10,
            "requests": 100,
            "sessionRequests": 10,
            "peakMinuteBytes": 105,
            "peakMinuteRequests": 5
          },
          "out": {
            "bytes": 1050,
            "sessionBytes": 10,
            "peakMinuteBytes": 31
          },
          "peakSessionEntitySetCount": 1000,
          "activeSessionsPeak": 5,
          "activeGuestSessionsPeak": 3
        }
                // ... Until hour 24
      ]
    }
    // ... Until day 30
  ]
}
```

## Defining quotas from web usage

Usage measures over the last 30 days let you analyze traffic volumes and peaks (per hour, per minute, per session) and therefore set quotas more precisely. Each usage value helps you set a quota:

| Web usage                   | Related quota                                                                                                                                                                    |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `in.bytes`                  | [`inBytesPerHour`](../API/QuotaManagerClass.md#inbytesperhour)                                                                                                                   |
| `in.peakMinuteBytes`        | [`inBytesPerMin`](../API/QuotaManagerClass.md#inbytespermin)                                                                                                                     |
| `out.bytes`                 | [`outBytesPerHour`](../API/QuotaManagerClass.md#outbytesperhour)                                                                                                                 |
| `out.peakMinuteBytes`       | [`outBytesPerMin`](../API/QuotaManagerClass.md#outbytespermin)                                                                                                                   |
| `in.requests`               | [`nbRequestsPerHour`](../API/QuotaManagerClass.md#nbrequestsperhour)                                                                                                             |
| `in.peakMinuteRequests`     | [`nbRequestsPerMin`](../API/QuotaManagerClass.md#nbrequestspermin)                                                                                                               |
| `activeSessionsPeak`        | [`nbSessions`](../API/QuotaManagerClass.md#nbsessions)                                                                                                                           |
| `activeGuestSessionsPeak`   | [`nbGuestSessions`](../API/QuotaManagerClass.md#nbguestsessions)                                                                                                                 |
| `in.sessionBytes`           | [`inBytesPerHourPerSession`](../API/QuotaManagerClass.md#inbytesperhourpersession), [`inBytesPerMinPerSession`](../API/QuotaManagerClass.md#inbytesperminpersession)             |
| `out.sessionBytes`          | [`outBytesPerHourPerSession`](../API/QuotaManagerClass.md#outbytesperhourpersession), [`outBytesPerMinPerSession`](../API/QuotaManagerClass.md#outbytesperminpersession)         |
| `in.sessionRequests`        | [`nbRequestsPerHourPerSession`](../API/QuotaManagerClass.md#nbrequestsperhourpersession), [`nbRequestsPerMinPerSession`](../API/QuotaManagerClass.md#nbrequestsperminpersession) |
| `peakSessionEntitySetCount` | [`nbEntitySetsPerSession`](../API/QuotaManagerClass.md#nbentitysetspersession)                                                                                                   |

The [`WEB Quotas from usage`](../commands/web-quotas-from-usage) command analyzes a `WebUsage` object and returns recommended quotas, that you can then apply to the web server:

### 例題

- You want to apply some selected quotas:

```4d
var $webServer:=WEB Server
var $usage:=$webServer.getUsage()

// Recommended quotas with a 20% safety margin
var $recommended:=WEB Quotas from usage($usage; 1.2)

$webServer.quotas.inBytesPerHour:=$recommended.inBytesPerHour
$webServer.quotas.nbSessions:=$recommended.nbSessions
```

- You want to automatically apply all recommended quotas:

```4d
var $usage; $recommendedQuotas: Object
var $prop: Text

$usage:=WEB Server.getUsage()
$recommendedQuotas:=WEB Quotas from usage($usage; 1.1)

For each($prop; $recommendedQuotas)
    WEB Server.quotas[$prop]:=$recommendedQuotas[$prop]
End for each
```

:::note

It is recommended that you set the quotas at web server startup (e.g. through the *settings* parameter of the [`start()`](../API/WebServerClass.md#start) function) once you have determined their optimal values by monitoring web usage.

:::

## 参照

- [`WebServer.getUsage()`](../API/WebServerClass.md#getusage)
- [`WEB Quotas from usage`](../commands/web-quotas-from-usage)
- [`WebServer.quotas`](../API/WebServerClass.md#quotas)
- [`WebServer.start()`](../API/WebServerClass.md#start)
- [`Session.quotas`](../API/SessionClass.md#quotas)
- [`4D.QuotaManager`](../API/QuotaManagerClass.md)