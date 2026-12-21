---
id: quotas
title: Quotas & Usage
---

Las aplicaciones web pueden recibir solicitudes de muchos clientes diferentes, lo que genera distintos niveles de tráfico y consumo de recursos. Sin los límites adecuados, una actividad excesiva por parte de uno o varios clientes puede afectar al rendimiento y a la disponibilidad del servidor web.
Las cuotas del servidor web le permiten controlar el uso de recursos limitando el tráfico, las solicitudes, las sesiones activas, las sesiones de invitados y los conjuntos de entidades REST. Las cuotas se pueden configurar a nivel global del servidor web (para el conjunto de sesiones), en el nivel predeterminado de las sesiones (para cada nueva sesión) o a nivel de la sesión REST actual.

Setting relevant quotas requires knowing how your web server is actually used. To help you with this, 4D can measure the web server activity over the last 30 days: inbound and outbound data volumes, request counts, and peaks of active sessions, Guest sessions and REST entity sets. By analyzing these [usage measures](#recording-web-usage) over time, you can identify traffic peaks and typical volumes, and [define finer, better-calibrated quotas](#defining-quotas-from-web-usage) that protect the server without blocking legitimate traffic.

:::tip Entradas de blog relacionadas

[A 4D web server that knows when to say No](https://blog.4d.com/a-4d-web-server-that-knows-when-to-say-no/)  
[From real web traffic to the right web server quotas](https://blog.4d.com/from-real-web-traffic-to-the-right-web-server-quotas)

:::

## Requisitos

Quota configuration and usage measurements require [scalable sessions](./sessions.md#enabling-web-sessions) to be enabled.

## Cómo configurar las cuotas

### Al inicio

Al inicio, puede configurar las cuotas en la propiedad `quotas` pasada a [`WebServer.start()`](../API/WebServerClass.md#start) para el servidor Web anfitrión o un servidor Web de componentes. Para el servidor web anfitrión únicamente, también puede cargar cuotas desde un archivo **HTTPQuotas.json** almacenado en la carpeta [`Project/Sources`](../Project/architecture.md#sources).

#### Uso de la propiedad `quotas`

Las cuotas se pueden definir mediante la propiedad `quotas` del parámetro *settings* que se pasa a la función [`start()`](../API/WebServerClass.md#start).

```4d

var $quotas:={}
$quotas.inBytesPerMin:=20000000

WEB Server().start({quotas: $quotas})
```

#### Usando un archivo HTTPQuotas.json

Para el servidor web anfitrión, se puede crear un archivo **HTTPQuotas.json** y guardarlo en la carpeta [`Project/Sources`](../Project/architecture.md#sources). El servidor web del host carga este archivo al iniciarse. El archivo debe contener un objeto JSON cuyas propiedades sean los [nombres de las propiedades de cuotas](../API/QuotaManagerClass.md):

```json title="/Project/Sources/HTTPQuotas.json"
{
    "inBytesPerHour": 100000000,
    "inBytesPerHourPerSession": 10000000,
    "nbRequestsPerMin": 1000,
    "nbRequestsPerMinPerSession": 100
}
```

Si el archivo **HTTPQuotas.json** contiene código JSON con formato incorrecto, el servidor web no se inicia y devuelve el error *551 - JSON con formato incorrecto*.

Si se especifica `settings.quotas` al iniciar el servidor web, se ignora el archivo **HTTPQuotas.json**.

### En ejecución

En un servidor web en ejecución, puede actualizar las cuotas mediante la propiedad [`WebServer.quotas`](../API/WebServerClass.md#quotas). Los cambios se aplican a la actividad posterior del servidor web; las cuotas predeterminadas de sesión se aplican a las nuevas sesiones creadas tras la actualización del valor de la cuota.

### Cuotas de sesión REST actuales

La propiedad [`Session.quotas`](../API/SessionClass.md#quotas) configura las cuotas para la sesión REST actual. Proporciona los valores de uso actuales y permite configurar los límites de conjuntos de entidades REST y los tiempos de espera de la sesión. Estas cuotas son distintas de las cuotas predeterminadas de sesión configuradas a través de [`WebServer.quotas`](../API/WebServerClass.md#quotas), que se aplican cuando se crean nuevas sesiones web.

### Ejemplo

El siguiente ejemplo configura las cuotas del servidor web al iniciar una aplicación interna utilizada por aproximadamente 20 personas con uso ocasional:

```4d

var $quotas:={}
var $webServer : Object:=WEB Server

// Número máximo de bytes de entrada aceptados en un intervalo de tiempo de un minuto en el servidor web
$quotas.inBytesPerMin:=20000000

// Número máximo de bytes de salida enviados en un intervalo de tiempo de un minuto por sesión
$quotas.outBytesPerMinPerSession:=10000000

// Número máximo de sesiones activas en el servidor web
$quotas.nbSessions:=50

// Número máximo de sesiones no autenticadas en el servidor web
$quotas.nbGuestSessions:=10

// Número máximo de solicitudes aceptadas en un intervalo de tiempo de un minuto en el servidor web
$quotas.nbRequestsPerMin:=500

// Número máximo de solicitudes aceptadas en un intervalo de una hora en el servidor web
$quotas.nbRequestsPerHour:=20000

// Iniciamos el servidor web
$webServer.start({quotas: $quotas})
```

To choose appropriate values, you can [record the web server usage](#recording-web-usage) and analyze the traffic peaks and volumes observed over the last 30 days. You can then [derive recommended quotas from these measures](#defining-quotas-from-web-usage).

## Aplicación de las cuotas

Para cada petición entrante, el servidor Web verifica las cuotas durante el preprocesamiento, antes de que se llame al método base [`On Web Connection`](./httpRequests.md#on-web-connection) (si está definido):

1. Si se configura una cuota de sesión, se verifica primero.
2. Si se acepta la solicitud, se comprueba el límite global del servidor.
3. Si ambas verificaciones pasan, la solicitud se procesa.

Si se supera cualquiera de las dos cuotas, la solicitud se rechaza con una respuesta **HTTP 429 Too Many Requests**. No se crea ningún proceso web y no se llama a [`On Web Connection`](./httpRequests.md#on-web-connection) (si está definido).

Si se supera una cuota de bytes de salida mientras se envía una respuesta, se interrumpe la solicitud actual. Las reglas de preprocesamiento anteriores se aplican a la siguiente solicitud dentro de la misma ventana de tiempo.

### Respuestas de limitación de velocidad

Las cuotas de limitación de velocidad utilizan intervalos de tiempo fijos. Cuando se alcanza una cuota, las solicitudes posteriores se rechazan hasta el fin de la ventana actual de un minuto o de una hora. La respuesta **HTTP 429 Too Many Requests** incluye un encabezado `Retry-After` que indica el tiempo que hay que esperar antes de enviar otra solicitud.

Cuando se alcanza las quotas simultáneas (`nbSessions`, `nbGuestSessions` y `nbEntitySetsPerSession`), la respuesta incluye un encabezado `Retry-After` vacío hasta que no se supere dicho límite.

Las cuotas de bytes de entrada se aplican a todos los datos recibidos en una solicitud, incluidos sus encabezados y su cuerpo. Los límites de bytes de salida se calculan en función del tamaño de la respuesta sin comprimir, independientemente de la configuración de compresión del servidor web.

### Valores de las cuotas

Los límites de cuota deben ser números enteros positivos. Un valor *Undefined* significa que la cuota no está configurada y no se aplica. Establecer un valor de cuota en cero o en un número negativo genera un error, y el valor de cuota existente permanece sin cambios.

Para restablecer el valor de una cuota, pase *Null* en la propiedad; por ejemplo:

```4d
WEB Server.quotas.inBytesPerHour:=Null //restablece la cuota
```

Los contadores de cuota se almacenan en la memoria de cada instancia de 4D Server y no se comparten entre las distintas instancias del servidor.

### Servidores web de componentes

Las cuotas configuradas para el servidor web de un componente solo se aplican a ese servidor y son independientes de las cuotas configuradas para el servidor web anfitrión u otros servidores web de componentes.

El archivo de configuración [**HTTPQuotas.json**](#using-an-httpquotasjson-file) solo se aplica al servidor web anfitrión. Los servidores web de los componentes deben configurarse con la propiedad [`.quotas`](../API/WebServerClass.md#quotas) del servidor web y/o la propiedad [`.quotas`](../API/SessionClass.md#quotas) de la sesión.

## Web usage

Usage measures are the basis for [defining your quotas](#defining-quotas-from-web-usage): they show the volumes and peaks actually reached by your web server, so that quotas can be set above normal activity and below the level that would overload the server.

### Recording web usage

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

### Reading web usage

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

| Propiedad                   | Tipo       | Descripción                            |
| --------------------------- | ---------- | -------------------------------------- |
| in.bytes    | Number     | Total bytes received during the day    |
| in.requests | Number     | Total requests received during the day |
| out.bytes   | Number     | Total bytes sent during the day        |
| hours                       | Collection | Collection of 24 hour objects          |

#### Hour object

An hour object provides the detailed activity of the hour.

| Propiedad                             | Tipo   | Descripción                                                            |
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

#### Ejemplo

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

| Web usage                   | Cuota relacionada                                                                                                                                                                |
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

### Ejemplos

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

## Ver también

- [`WebServer.getUsage()`](../API/WebServerClass.md#getusage)
- [`WEB Quotas from usage`](../commands/web-quotas-from-usage)
- [`WebServer.quotas`](../API/WebServerClass.md#quotas)
- [`WebServer.start()`](../API/WebServerClass.md#start)
- [`Session.quotas`](../API/SessionClass.md#quotas)
- [`4D.QuotaManager`](../API/QuotaManagerClass.md)