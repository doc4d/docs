---
id: desktop-web-usage
title: Desktop and web usage Page
---

The **Desktop and web usage** page shows, hour by hour, how many 4D client licenses 4D Server uses and how many bytes its web server sends, over the current hour and the 24 clock hours before it.

These figures help you check the real use of your licenses and the real web, REST, SOAP and MCP traffic of your server. The page has no export: to collect the figures by code, for example on a server running headless, use the [`Usage history`](../commands/usage-history) command, which returns the same figures.

> This page is available in the administration window of the server machine and also from a remote 4D machine. In the case of a remote machine, this page displays the same figures as on the server machine.

## Chart

The page displays a chart whose horizontal axis has 25 slots, one per clock hour of the server's local time, the oldest on the left. The last slot is usually the current hour.

- Each slot is labelled with the start of its hour (for example "10:00"). The date (for example "15 Dec") is shown under the first slot and under the slot that starts at midnight.
- The current hour is partial, since its figures cover the time from the start of the hour to now: its point is hollow, the segment that leads to it is dashed, and the word "partial" is displayed under its label.
- When the server started less than 25 hours ago, the slots before the hour of its start are empty.
- At the end of daylight-saving time, the repeated clock hour is one slot, which covers 120 minutes. At the start of daylight-saving time, the skipped clock hour has no slot.

The chart is updated automatically every few seconds while the page is displayed, and the slots move by one hour when a new clock hour starts. The figures are kept in memory only: when the server restarts, it starts again from zero, unless another 4D Server keeps running on the same machine (see [Server selection](#server-selection)).

Use the menu at the top of the page to select the category to display: **4D clients** (default) or **Web traffic**.

### 4D clients

This category displays, for each hour, the highest number of licenses used at the same time at any moment of the hour. Values are not cumulative: an hour has a lower value than the previous one when fewer licenses were used at the same time.

| Line | Licenses counted |
| --- | --- |
| 4D Client (desktop) | 4D Client licenses used by remote 4D sessions |
| 4D Client (REST & SQL) | 4D Client and 4D REST Only licenses used by all other sessions: REST sessions (including remote datastore sessions), SQL sessions, and MCP sessions |
| 4D Write Pro | 4D Write Pro licenses, used when a remote 4D user opens a form with a 4D Write Pro area |
| 4D View Pro | 4D View Pro licenses, used when a remote 4D user opens a form with a 4D View Pro area |

An SQL session that uses an SQL server product of the license instead of a 4D Client license is not counted.

### Web traffic

This category displays the bytes sent by the web server, cumulated from the first hour of the chart: each line grows over the hours, and the value of an hour is the number of bytes sent during that hour and all the hours before it on the chart.

| Line | Bytes sent for |
| --- | --- |
| Web dynamic | `/4DACTION/` and `/4DSCRIPT/` URLs, `.shtm` and `.shtml` pages, and the requests answered by the `On Web Connection` database method |
| Web static | files of the web folder |
| REST | [REST requests](../REST/gettingStarted.md), including remote datastore requests and [HTTP request handlers](../WebServer/http-request-handler.md) |
| SOAP | SOAP requests (web services published by 4D) |
| MCP | requests to the MCP server of 4D |
| Total | the sum of the five kinds above, whether their lines are displayed or not |

When you open this category, only the **Total** line is displayed. Use the check boxes of the legend to show or hide each line.

Byte values are displayed with an automatic unit: bytes, KB, MB or GB, with 1 KB = 1,024 bytes. The vertical axis uses one unit for all its values, chosen from its largest value.

The bytes counted for a response are all the bytes 4D writes for it: status line, headers and body (a chunked body included). Rejected requests (for example with the status 401, 404, 429 or 503) are counted in the kind of their URL. Bytes received are not counted, and neither is the traffic of client/server connections, SQL connections, the Web Administration Server, or the remote debugger. See the [`Usage history`](../commands/usage-history#webbytessent) command for details.

### Hour details

When you move the mouse over an hour slot, a box displays:

- the range of the hour and its date, for example "10:00 – 11:00, 15 Dec". For the hour repeated at the end of daylight-saving time, its length is added: ", 120 min".
- the value of each line displayed at that moment. In the **Web traffic** category, each value has its own automatic unit.

No box is displayed over an empty slot.

## Server selection

When several 4D Server applications of the same major version and release type (R or LTS) run on the same machine, they share their figures. On each of them, the chart displays by default the figures of all the servers together:

- in the **Web traffic** category, the sum of the bytes sent by all the servers,
- in the **4D clients** category, the highest number of licenses used at the same time by all the servers together.

A **Server:** menu is then displayed above the chart. It lists **All servers** (default) and one entry per server run, named with its project name and its process ID, for example "Invoices (PID 4120)". Select an entry to display the figures of this run only. The selection is kept when you switch between categories.

The list includes the servers that have quit and the earlier run of a restarted server, as long as they have hours in the chart. When the last running server of the machine quits, the shared figures are lost. A server that runs in License Holder mode, or that cannot access the shared figures, displays only its own figures, with no **Server:** menu.
