---
id: usage-history
title: Usage history
slug: /commands/usage-history
displayed_sidebar: docs
---

<!--REF #_command_.Usage history.Syntax-->**Usage history** : Collection<!-- END REF-->
<!--REF #_command_.Usage history.Params-->
<div class="no-index">

| Parameter | Type |  | Description |
| --- | --- | --- | --- |
| Function result | Collection | &#8592; | One object per hour with the license usage and web traffic figures of 4D Server, or Null outside 4D Server |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>History</summary>

|Release|Changes|
|---|---|
|21 R6|Created|

</details>
</div>

## Description

<!--REF #_command_.Usage history.Summary-->The **Usage history** command returns the hourly figures of the 4D client licenses used and of the web traffic sent by 4D Server over the current hour and the 24 clock hours before it.<!-- END REF-->

These are the figures shown on the [Usage page](../../ServerWindow/usage.md) of the 4D Server administration window. With this command, you can get them on any 4D Server, including a server running headless, for example to store them or to send them to your own monitoring tools.

:::note

This command can only be executed on 4D Server, in interpreted or compiled mode: in a stored procedure, a server process, or a project method with the [Execute on Server](../../Project/project-method-properties.md#execute-on-server) attribute. It returns `Null`, without error, when called from another context (remote 4D, 4D single-user, tool4d, or an application merged with 4D Volume Desktop).

:::

### Hours

The command returns one object per hour, ordered by clock hour (oldest first):

- Hours are clock hours (for example 10:00 to 11:00) in the server's local time.
- The current hour is partial: its figures cover the time from the start of the hour to the moment the command is called. It is usually the last element of the collection.
- The collection holds at most 25 elements: the current hour and the 24 clock hours before it. When the server started less than 25 hours ago, the first element is the hour during which it started, and its figures start at the server start.
- The figures are kept in memory only. After the server restarts, the figures measured before the restart are no longer returned, unless another 4D Server kept running on the same machine (see [Servers on the same machine](#servers-on-the-same-machine)).

Changes of the local clock are handled as follows:

- At the end of daylight-saving time, the repeated clock hour is one element, which covers 120 minutes.
- At the start of daylight-saving time, the skipped clock hour has no element.
- After any other change of the clock or of the time zone while the server runs, the figures go to the hour of the current local clock. Skipped clock hours have no element, and when the clock goes back to an hour that is already in the collection, the figures are added to that hour.

### Returned objects

Each object of the collection has the following properties:

| Property | Type | Description |
| --- | --- | --- |
| time | Text | Start of the hour in the server's local time, in ISO 8601 format followed by the UTC offset at that start, for example "2026-12-15T10:00:00+01:00". A UTC offset of zero is written "+00:00". |
| clients | Object | Highest number of licenses used at the same time during the hour (see below) |
| clients.desktop | Number | 4D Client licenses used by remote 4D sessions |
| clients.restAndSQL | Number | 4D Client and 4D REST Only licenses used by all other sessions: REST sessions (including [remote datastore](../../commands/open-datastore) sessions), SQL sessions, and MCP sessions |
| clients.writePro | Number | 4D Write Pro licenses used by remote 4D users |
| clients.viewPro | Number | 4D View Pro licenses used by remote 4D users |
| webBytesSent | Object | Number of bytes sent by the web server during the hour, by kind of request (see below) |
| webBytesSent.webDynamic | Number | Bytes sent for dynamic web requests: `/4DACTION/` and `/4DSCRIPT/` URLs, `.shtm` and `.shtml` pages, and the requests answered by the `On Web Connection` database method |
| webBytesSent.webStatic | Number | Bytes sent for static web requests: files of the web folder, and the files loaded by Qodly pages (`/$lib/` and `/$shared/` URLs) |
| webBytesSent.rest | Number | Bytes sent for [REST requests](../../REST/gettingStarted.md), including remote datastore requests, the REST calls of Qodly pages, and [HTTP request handlers](../../WebServer/http-request-handler.md) |
| webBytesSent.soap | Number | Bytes sent for SOAP requests (web services published by 4D) |
| webBytesSent.mcp | Number | Bytes sent for the requests to the MCP server of 4D |
| webBytesSent.total | Number | Sum of the five kinds above |

Every property of `clients` and `webBytesSent` is always present and is a number (0 when nothing was used or sent).

#### clients

The `clients` values are peaks, not cumulative counts: for each hour, a value is the highest number of licenses of its kind used at the same time at any moment of that hour. A license used during the hour counts, even when it was taken before the hour started or released before it ended.

- A 4D Write Pro (or 4D View Pro) license is used when a remote 4D user opens a form with a 4D Write Pro (or 4D View Pro) area.
- An SQL session that uses an SQL server product of the license instead of a 4D Client license is not counted.
- The "4D Client (total)" figure of the [Usage page](../../ServerWindow/usage.md) is not returned: it is `desktop` + `restAndSQL` of the hour (see [example 5](#example-5)).

#### webBytesSent

The `webBytesSent` values are the bytes sent *during* the hour only. To get the bytes sent over several hours, add up the values of these hours (see [example 2](#example-2)).

- The bytes counted for a response are all the bytes 4D writes for it: status line, headers and body (a chunked body included). For a compressed response, the compressed size is counted; over HTTPS, the bytes are counted before encryption.
- Bytes received are not counted.
- A rejected request (for example with the status 401, 403, 404, 429 or 503, or a request rejected by an [HTTP rule](../../WebServer/http-rules.md)) is counted in the kind of its URL, like an accepted request. A request for a file that the static web server cannot answer (except a `/$lib/` or `/$shared/` URL, see below) is counted in `webDynamic` when the `On Web Authentication` or `On Web Connection` database method exists, and in `webStatic` otherwise.
- A request with an HTTP method that 4D does not know (for example `FOO`), which 4D rejects with the status 501, is counted in the kind given by its URL alone: for example `rest` for `/rest/$catalog`, `webDynamic` for `/4DACTION/...`, `mcp` for an MCP URL, and `webStatic` for any other URL, even when the `On Web Connection` database method exists.
- Every response to a `/$lib/` or `/$shared/` URL (the renderer and the other files that Qodly pages load from the server) is counted in `webStatic`, including a missing file (404), whether or not the `On Web Authentication` or `On Web Connection` database method exists and whatever the web license (see [example 7](#example-7)). The REST calls of Qodly pages are counted in `rest`.
- The web servers of components are counted with the web server of the host project.
- The bytes sent by client/server connections of remote 4D applications, by SQL connections, by the Web Administration Server, by the remote debugger, and by WebSocket connections (including the request that opens them) are not counted.

:::note

When a web database method exists and the web license accepts the client, the [data collection](../../Admin/data-collect.md) counts a 404 response to a `/$lib/` or `/$shared/` URL in its `webServer` counter, while the `Usage history` command counts it in `webStatic`.

:::

### Servers on the same machine

Several 4D Server applications of the same major version and release type (R or LTS) running on the same machine share their figures. On each of these servers, the command returns the figures of all of them added together, in a single collection (it does not return figures per server):

- `webBytesSent` values are the sum of the bytes sent by all the servers.
- `clients` values are the highest number of licenses used at the same time by all the servers together.
- The hours of a server that has quit stay in the figures while they are in the 25-hour window. The same applies to the earlier run of a restarted server, as long as another server kept running in the meantime. A server started after the others also returns the hours before its own start.
- The figures of complete hours are the same on all these servers at most 5 seconds after the hour ends. For the current hour, the figures of the other servers are at most 5 seconds old.
- When the last running server quits, the shared figures are lost: the next server that starts returns only its own figures.

A server returns only its own figures when it is alone on the machine, when it is built as an [evaluation application](../../Desktop/building.md#evaluation-application), or when it cannot access the shared figures. Servers of earlier releases are never counted.

## Example 1

You want to read the figures of the current hour:

```4d
var $history:=Usage history
If ($history#Null)  // Null when not called on 4D Server
	var $current : Object:=$history[$history.length-1]
	// $current.time is, for example, "2026-12-15T10:00:00+01:00"
	// $current.clients.desktop: highest number of remote 4D licenses used at the same time since 10:00
	// $current.webBytesSent.rest: bytes sent for REST requests since 10:00
End if
```

## Example 2

You want the REST traffic and the peak of REST and SQL licenses over the returned hours:

```4d
var $history:=Usage history
var $restBytes:=$history.sum("webBytesSent.rest")  // bytes sent for REST requests over the window
var $restPeak:=$history.max("clients.restAndSQL")  // highest hourly peak of REST, SQL and MCP licenses
```

## Example 3

You want to get the figures from a remote 4D. You create a `GetUsageHistory` project method with the [Execute on Server](../../Project/project-method-properties.md#execute-on-server) attribute:

```4d
// GetUsageHistory project method (Execute on Server)
#DECLARE() : Collection
return Usage history
```

On the remote 4D, you call the method. Calling `Usage history` directly on the remote 4D would return `Null`:

```4d
var $history:=GetUsageHistory  // the figures of the server
```

## Example 4

You want to keep the figures beyond 24 hours. In a stored procedure that runs on the server, you save the hour that has just ended to a file:

```4d
var $history:=Usage history
If ($history.length>1)
	var $lastHour : Object:=$history[$history.length-2]  // the last complete hour
	var $file:=File("/LOGS/usageHistory.jsonl")
	var $content:=$file.exists ? $file.getText() : ""
	$file.setText($content+JSON Stringify($lastHour)+"\n")
End if
```

## Example 5

You want the "4D Client (total)" value of each hour, as shown on the Usage page:

```4d
var $history:=Usage history
var $hour : Object
For each ($hour; $history)
	$hour.clientsTotal:=$hour.clients.desktop+$hour.clients.restAndSQL  // for example 14 + 6 = 20
End for each
```

## Example 6

You want the cumulative REST traffic of each hour, as drawn in the **Web traffic** category of the Usage page:

```4d
var $history:=Usage history
var $cumulated:=0
var $hour : Object
For each ($hour; $history)
	$cumulated+=$hour.webBytesSent.rest
	$hour.restCumulated:=$cumulated  // bytes sent for REST from the first hour to this one
End for each
```

## Example 7

In a stored procedure on the server, you check that a request for a missing Qodly file is counted in the web static traffic, even when the `On Web Connection` database method exists:

```4d
var $before:=Usage history
var $response : Text
var $status:=HTTP Get("http://localhost/$lib/missing.js"; $response)  // $status is 404
var $after:=Usage history
var $added:=$after[$after.length-1].webBytesSent.webStatic-$before[$before.length-1].webBytesSent.webStatic
// $added is the size of the 404 response; webBytesSent.webDynamic is unchanged
```

## See also

[Usage page](../../ServerWindow/usage.md)<br/>
[License info](../../commands/license-info)<br/>
[License usage](../../commands/license-usage)<br/>
[WEB Get server info](../../commands/web-get-server-info)

## Properties

|  |  |
| --- | --- |
| Command number | 1873 |
| Thread safe | yes |
