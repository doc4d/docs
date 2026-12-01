---
id: webUsage
title: Web server usage
---

4D can measure the traffic and activity of a web server over the last 30 days: inbound and outbound data volumes, request counts, and peaks of active sessions, Guest sessions and REST entity sets. This information helps you analyze the web server activity and define appropriate [web server quotas](./quotas.md) to avoid overloading the server.

## Recording web usage

Web usage recording is optional. To enable it, pass `recordUsage: True` in the *settings* parameter of the [`WebServer.start()`](../API/WebServerClass.md#start) function. When this option is set, usage is computed while the web server is running and is regularly saved on disk in JSON format, so that it is not lost when the web server is stopped or restarted.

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

## Reading web usage

Call the [`WebServer.getUsage()`](../API/WebServerClass.md#getusage) function to get a `WebUsage` object. Usage can be read at any time, including when the web server is stopped.

```4d
var $usage:=WEB Server.getUsage()
```

### WebUsage object

The `WebUsage` object covers the **last 30 days**. It contains a `serverUsage` collection of 30 *day* objects, each of them containing an `hours` collection of 24 *hour* objects.

- Days and hours are ordered from the **oldest to the most recent**: the last day is at index 29 and the last hour is at index 23.
- Periods with no activity are kept, with zero values.

#### Day object

A day object provides the global activity of the day. These values are the sum of the 24 hour objects.

| Property | Type | Description |
|---|---|---|
| in.bytes | Number | Total bytes received during the day |
| in.requests | Number | Total requests received during the day |
| out.bytes | Number | Total bytes sent during the day |
| hours | Collection | Collection of 24 hour objects |

#### Hour object

An hour object provides the detailed activity of the hour.

| Property | Type | Description |
|---|---|---|
| in.bytes | Number | Total bytes received by the server |
| in.requests | Number | Total requests received by the server |
| in.sessionBytes | Number | Highest total of bytes received by a single session |
| in.sessionRequests | Number | Highest total of requests received by a single session |
| in.peakMinuteBytes | Number | Peak of bytes received during any one-minute interval |
| in.peakMinuteRequests | Number | Peak of requests received during any one-minute interval |
| out.bytes | Number | Total bytes sent by the server |
| out.sessionBytes | Number | Highest total of bytes sent by a single session |
| out.peakMinuteBytes | Number | Peak of bytes sent during any one-minute interval |
| peakSessionEntitySetCount | Number | Highest number of active entity sets observed in a single REST session |
| activeSessionsPeak | Number | Peak of active sessions |
| activeGuestSessionsPeak | Number | Peak of Guest sessions |

#### Example

```json
{
  "serverUsage": [
    {
      "in": { "bytes": 200000, "requests": 450 },
      "out": { "bytes": 250000 },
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
          "out": { "bytes": 2000, "sessionBytes": 10, "peakMinuteBytes": 500 },
          "peakSessionEntitySetCount": 2000,
          "activeSessionsPeak": 100,
          "activeGuestSessionsPeak": 10
        }
      ]
    }
  ]
}
```

## Defining quotas from web usage

Each usage value helps you set a quota:

| Web usage | Related quota |
|---|---|
| `in.bytes` | [`inBytesPerHour`](../API/QuotaManagerClass.md#inbytesperhour), [`inBytesPerMin`](../API/QuotaManagerClass.md#inbytespermin) |
| `out.bytes` | [`outBytesPerHour`](../API/QuotaManagerClass.md#outbytesperhour), [`outBytesPerMin`](../API/QuotaManagerClass.md#outbytespermin) |
| `in.requests` | [`nbRequestsPerHour`](../API/QuotaManagerClass.md#nbrequestsperhour), [`nbRequestsPerMin`](../API/QuotaManagerClass.md#nbrequestspermin) |
| `activeSessionsPeak` | [`nbSessions`](../API/QuotaManagerClass.md#nbsessions) |
| `activeGuestSessionsPeak` | [`nbGuestSessions`](../API/QuotaManagerClass.md#nbguestsessions) |
| `in.sessionBytes` | `inBytesPerHourPerSession`, `inBytesPerMinPerSession` |
| `out.sessionBytes` | `outBytesPerHourPerSession`, `outBytesPerMinPerSession` |
| `in.sessionRequests` | `nbRequestsPerHourPerSession`, `nbRequestsPerMinPerSession` |
| `peakSessionEntitySetCount` | [`nbEntitySetsPerSession`](../API/QuotaManagerClass.md#nbentitysetspersession) |

The `in.peakMinuteBytes`, `out.peakMinuteBytes` and `in.peakMinuteRequests` values help refine the per-minute quotas.

The [`WEB Quotas from usage`](../commands/web-quotas-from-usage) command analyzes a `WebUsage` object and returns recommended quotas, that you can then apply to the web server:

```4d
var $webServer:=WEB Server
var $usage:=$webServer.getUsage()

// Recommended quotas with a 20% safety margin
var $recommended:=WEB Quotas from usage($usage; 1.2)

$webServer.quotas.inBytesPerHour:=$recommended.inBytesPerHour
$webServer.quotas.nbSessions:=$recommended.nbSessions
```
