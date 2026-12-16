---
id: data-collect
title: Data Collection
---

To help us make our products always better, we automatically collect data regarding usage statistics on running 4D Server applications. Collected data is transferred with no impact on the user experience. No personal data is collected. For more information on 4D policy regarding personal data protection, please visit [this page](https://us.4d.com/privacy-policy).

The section below explains:

- what information is collected,
- where information is stored and when it is sent to 4D,
- how to disable automatic data collection in client/server built applications.


## Collected information

Data is collected during the following events: 

- database startup,
- database closure,
- web server startup,
- use of specific features such as php, open datastore, remote debugger,
- client connection,
- data collection sending.

Some data is also collected at regular intervals.


|Data|Type|Notes|
|---|----|---|
|cacheMissBytes|Object|Number of bytes missed from cache |
|cacheMissCount|Object|Number of reads missed in the cache |
|cacheReadBytes|Object|Number of bytes read from cache|
|cacheReadCount|Object|Number of reads in the cache |
|classUsage|Object|Number of instances of certain language classes|
|connectionSystems|Collection|Client OS without the build number (in parenthesis) and number of clients using it|
|databases[].appServer | Object | Object containing application server information |
|databases[].appServer.hits | Number | Number of requests from internal processes  |
|databases[].appServer.bytesIn | Number | Bytes received by internal processes  |
|databases[].appServer.bytesOut | Number | Bytes sent by internal processes   |
|databases[].appServer.executionTime | Number | Execution time of the requests from internal processes, in milliseconds (elapsed time) |
|databases[].backupSettings|Object|Current backup settings values|
|databases[].cacheSize|Number|Cache size in bytes|
|databases[].compatibilitySettings|Object|Enabled Compatibility settings|
|databases[].dbServer | Object | Object containing DB4D server information |
|databases[].dbServer.hits | Number | Number of requests from internal processes |
|databases[].dbServer.bytesIn | Number | Bytes received by internal processes  |
|databases[].dbServer.bytesOut | Number | Bytes sent by internal processes  |
|databases[].dbServer.executionTime | Number | Execution time of the requests from internal processes, in milliseconds (elapsed time) |
|databases[].externalDatastoreOpened|Number|Number of calls to `Open datastore`|
|databases[].fluentUI|Boolean|True if Use Fluent UI on Windows setting is checked|
|databases[].flushCacheInterval|Number|Defined time period between each automatic saving of the data cache|
|databases[].id|Number|Database ID|
|databases[].internalDatastoreOpened|Number|Number of times the datastore is opened by an external server|
|databases[].maxConcurrent4DClients|Number|Maximum number of simultaneous 4D Client sessions (using a 4D Client license) over the collection interval |
|databases[].maxConcurrentMcpSessions|Number|Maximum number of simultaneous MCP sessions over the collection interval (0 if no MCP session was opened). MCP sessions are not counted in `maxConcurrentRestSessions` and `maxConcurrentWebSessions`|
|databases[].maxConcurrentRestSessions|Number|Maximum number of simultaneous REST sessions over the collection interval|
|databases[].maxConcurrentWebSessions|Number|Maximum number of simultaneous Web sessions (4DACTION and SOAP) over the collection interval|
|databases[].maximum4DClientConnections|Number|Maximum number of connections to the server: 4D Client connections, and web, REST, and MCP sessions |
|databases[].mcpServer | Object | Object containing MCP server information. Only written once the MCP server URLs have received a request during the collection interval, like `restServer`. Its counters include the requests received on these URLs while the MCP server is not running |
|databases[].mcpServer.hits | Number | Number of hits (HTTP requests) on the MCP server URLs (`/mcp`, URLs under `/mcp/`, and the OAuth endpoints of the MCP server), refused requests included |
|databases[].mcpServer.bytesIn | Number | Bytes received by the MCP server |
|databases[].mcpServer.bytesOut | Number | Bytes sent by the MCP server |
|databases[].mcpServer.executionTime | Number | Execution time of the requests to the MCP server, in milliseconds (elapsed time, including the execution of the tools they call) |
|databases[].mcpServerStarted|Boolean|True if the MCP server was running at any time during the collection interval, i.e. the web server was started with `mcp.enabled` True and scalable sessions on. Stays True until the file is sent, even if 4D Server restarts without the MCP server. Requests received on the MCP server URLs while it is not running do not set it|
|databases[].numberOfDistinctClients|Number|Distinct count of client persistent UUID seen over collection interval|
|databases[].numberOfFields|Number|Number of fields|
|databases[].numberOfKeepRecordSyncInfo|Number|Number of tables with the "Enable Replication" option checked|
|databases[].numberOfRecordsMax|Number|Total number of records|
|databases[].numberOfTables|Number|Number of tables|
|databases[].numberOfUncaughtExecutionErrors|Number|Number of times an execution error is displayed as an alert|
|databases[].qodly.webforms|Number|Number of Qodly webforms|
|databases[].remoteDebugger4DRemoteAttachments|Number|Number of attachments to the remote debugger from a remote 4D|
|databases[].remoteDebuggerQodlyAttachments|Number|Number of attachments to the remote debugger from Qodly|
|databases[].remoteDebuggerVSCodeAttachments|Number|Number of attachments to the remote debugger from VS Code|
|databases[].restServer | Object | Object containing REST server information |
|databases[].restServer.hits | Number | Number of hits on the REST server  |
|databases[].restServer.bytesIn | Number | Bytes received by the REST server   |
|databases[].restServer.bytesOut | Number | Bytes sent by the REST server  |
|databases[].restServer.executionTime | Number | Execution time of the requests to the REST server, in milliseconds (elapsed time) |
|databases[].sdi|Boolean|True if Use SDI mode on Windows setting is checked|
|databases[].soapServer | Object | Object containing SOAP server information |
|databases[].soapServer.hits | Number | Number of hits on the SOAP server  |
|databases[].soapServer.bytesIn | Number | Bytes received by the SOAP server  |
|databases[].soapServer.bytesOut | Number | Bytes sent by the SOAP server  |
|databases[].soapServer.executionTime | Number | Execution time of the requests to the SOAP server, in milliseconds (elapsed time) |
|databases[].sqlServer | Object | Object containing SQL server information |
|databases[].sqlServer.hits | Number | Number of SQL queries executed  |
|databases[].sqlServer.bytesIn | Number | Bytes received by the SQL engine  |
|databases[].sqlServer.bytesOut | Number | Bytes sent by the SQL engine  |
|databases[].sqlServer.executionTime | Number | Execution time of the SQL queries, in milliseconds (elapsed time) |
|databases[].structureHash|Text||
|databases[].uniqueID|Text (hashed string)|Unique id associated to the database (*Polynomial Rolling hash of the database name*)|
|databases[].uptime|Number|Time elapsed (in seconds) between two collection events|
|databases[].uuid|Text|Database UUID|
|databases[].webIPAddressesNumber|Number|Number of different IP addresses that made a request to 4D Server |
|databases[].webMaxScalableSessions|Number|Maximum number of scalable sessions on the server, all kinds included (web, REST, and MCP sessions) |
|databases[].webScalableSessions|Boolean|True if scalable sessions are activated |
|databases[].webServer | Object | Object containing Web server information|
|databases[].webServer.hits | Number | Number of hits on the Web server  |
|databases[].webServer.bytesIn | Number | Bytes received by the Web server  |
|databases[].webServer.bytesOut | Number | Bytes sent by the Web server   |
|databases[].webServer.executionTime | Number | Execution time of the requests to the Web server, in milliseconds (elapsed time) |
|databases[].webStaticServer | Object | Object containing the static Web server information |
|databases[].webStaticServer.hits | Number | Number of hits on the static Web server   |
|databases[].webStaticServer.bytesIn | Number | Bytes received by the static Web server   |
|databases[].webStaticServer.bytesOut | Number | Bytes sent by the static Web server  |
|databases[].webStaticServer.executionTime | Number | Execution time of the requests to the static Web server, in milliseconds (elapsed time) |
|dataSegment1.diskReadBytes|Object|Number of bytes read in the data file |
|dataSegment1.diskReadCount|Object|Number of reads in the data file |
|dataSegment1.diskWriteBytes|Object|Number of bytes written in the data file |
|dataSegment1.diskWriteCount|Object|Number of writes in the data file |
|dataSize|Number|Data file size in bytes|
|encryptedConnections|Boolean|True if client/server connections are encrypted|
|externalPHP|Boolean|True if the client performs a call to `PHP execute` and uses its own version of php |
|general.buildNumber|Number|Build number of the 4D application|
|general.headless|Boolean|True if the application is running in headless mode|
|general.isRosetta|Boolean|True if 4D is emulated through Rosetta on macOS, False otherwise (not emulated or on Windows).|
|general.license|Object|Commercial name and description of product licenses|
|general.uniqueID|Text|Unique ID of the 4D Server|
|general.version|Text|Version number of the 4D application|
|hasDataChangeTracking|Boolean|True if a "__DeletedRecords" table exists|
|indexSegment.diskReadBytes|Number|Number of bytes read in the index file|
|indexSegment.diskReadCount|Number|Number of reads in the index file |
|indexSegment.diskWriteBytes|Number|Number of bytes written in the index file |
|indexSegment.diskWriteCount|Number|Number of writes in the index file |
|indexSize|Number|Index size in bytes|
|isCompiled|Boolean|True if the application is compiled|
|isEncrypted|Boolean|True if the data file is encrypted|
|isEngined|Boolean|True if the application is merged with 4D Volume Desktop|
|isProjectMode|Boolean|True if the application is a project|
|isShadowCopyActivated|Boolean|True if the Volume Shadow Copy feature is enabled (Windows only)|
|LDAPLogin|Number|Number of calls to `LDAP LOGIN`|
|license.sffPrimaryKey|Number|Server master product number|
|machine.CPU|Text|Name, type, and speed of the processor|
|machine.memory|Number|Volume of memory storage (in bytes) available on the machine|
|machine.numberOfCores|Number|Total number of cores|
|machine.system|Text|Operating system version and build number|
|maximumNumberOfWebProcesses|Number|Maximum number of simultaneous web processes|
|maximumUsedPhysicalMemory|Number|Maximum use of physical memory|
|maximumUsedVirtualMemory|Number|Maximum use of virtual memory|
|mobile|Collection|Information on mobile sessions|
|numberOfCrashes|Number|Number of times 4D has crashed|
|numberOfWebServices|Number|Number of methods published as Web Services|
|ODBCLogin|Number|Number of calls to `SQL LOGIN` using ODBC|
|phpCall|Number|Number of calls to `PHP execute` |
|plugins|Collection|List of loaded plugins|
|QueryBySQL|Number|Number of calls to `QUERY BY SQL`|
|SQLBeginEndStatement|Number|Number of uses of `Begin SQL` / `End SQL`|
|SQLLoginInternal|Number|Number of calls to `SQL LOGIN` using SQL_INTERNAL|
|usingQUICNetworkLayer|Boolean|True if the database uses the QUIC network layer|

:::note MCP server items

The MCP server items let 4D tell apart applications where the MCP server is off (`mcpServerStarted` is False), on but unused (`mcpServerStarted` is True, `maxConcurrentMcpSessions` is 0: no client was authenticated), and used (`maxConcurrentMcpSessions` is 1 or more). The `mcpServer` hits alone do not show use: requests refused by the MCP server (for example without a valid token) and requests received while it is not running are also counted. Requests on the MCP server URLs are counted only in the `mcpServer` counters, not in the counters of the other servers. MCP sessions are counted in `maximum4DClientConnections` and `webMaxScalableSessions`, but not in `maxConcurrentRestSessions` or `maxConcurrentWebSessions`. No information about the MCP tools, their calls, or the MCP clients is collected.

:::



## Where is it stored and sent?

Collected data is written in a text file (JSON format) per database when certain events occur, such as when 4D Server starts up or shuts down. The file is stored inside the [active 4D folder](../commands/get-4d-folder), i.e.:

- on Windows: `Users\[userName]\AppData\Roaming\4D Server`
- on macOS: `/Users/[userName]/Library/ApplicationSupport/4D Server`

Once a week, the file is automatically sent over the network to 4D. The file is then deleted from the active 4D folder. 

![](../assets/en/Admin/data-collect.png)

> If the file could not be sent for some reason, it is nevertheless deleted and no error message is displayed on the 4D Server side. 

The file is sent to the following server address: `https://dcollector.4d.com` (ip: 195.68.52.83).


## Disabling data collection in client/server built applications

You can disable the automatic data collection in [client/server built applications](../Desktop/building.md#clientserver-page).

To disable the collection, pass the value **False** to the [`ServerDataCollection`](../BuildApplication/client-server.md#serverdatacollection) key in the `buildApp.4DSettings` file, used to build the client/server application.
