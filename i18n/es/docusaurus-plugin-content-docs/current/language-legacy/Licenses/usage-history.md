---
id: usage-history
title: Usage history
slug: /commands/usage-history
displayed_sidebar: docs
---

<!--REF #_command_.Usage history.Syntax-->**Usage history** : Collection<!-- END REF-->
<!--REF #_command_.Usage history.Params-->
<div class="no-index">

| Parámetro | Tipo |  | Descripción |
| --- | --- | --- | --- |
| Resultado | Collection | &#8592; | Un objeto por hora con las cifras de uso de licencias y de tráfico web de 4D Server, o Null fuera de 4D Server |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Historia</summary>

|Versión|Cambios|
|---|---|
|21 R6|Creado|

</details>
</div>

## Descripción

<!--REF #_command_.Usage history.Summary-->El comando **Usage history** devuelve las cifras por hora de las licencias 4D Client utilizadas y del tráfico web enviado por 4D Server durante la hora actual y las 24 horas de reloj anteriores.<!-- END REF-->

Estas son las cifras que se muestran en la [página Uso](../../ServerWindow/usage.md) de la ventana de administración de 4D Server. Con este comando, puede obtenerlas en cualquier 4D Server, incluido un servidor que se ejecuta en modo headless, por ejemplo para almacenarlas o enviarlas a sus propias herramientas de monitoreo.

:::note

Este comando solo se puede ejecutar en 4D Server, en modo interpretado o compilado: en un procedimiento almacenado, un proceso servidor o un método proyecto con el atributo [Ejecutar en el servidor](../../Project/project-method-properties.md#execute-on-server). Devuelve `Null`, sin error, cuando se llama desde otro contexto (4D remoto, 4D monopuesto, tool4d o una aplicación fusionada con 4D Volume Desktop).

:::

### Horas

El comando devuelve un objeto por hora, ordenados por hora de reloj (del más antiguo al más reciente):

- Las horas son horas de reloj (por ejemplo, de 10:00 a 11:00) en la hora local del servidor.
- La hora actual es parcial: sus cifras cubren el tiempo transcurrido desde el inicio de la hora hasta el momento en que se llama al comando. Suele ser el último elemento de la colección.
- La colección contiene como máximo 25 elementos: la hora actual y las 24 horas de reloj anteriores. Cuando el servidor se inició hace menos de 25 horas, el primer elemento es la hora durante la cual se inició, y sus cifras comienzan en el inicio del servidor.
- Las cifras se conservan únicamente en memoria. Después de reiniciar el servidor, las cifras medidas antes del reinicio ya no se devuelven, a menos que otro 4D Server haya seguido ejecutándose en la misma máquina (ver [Servidores en la misma máquina](#servers-on-the-same-machine)).

Los cambios del reloj local se gestionan de la siguiente manera:

- Al final del horario de verano, la hora de reloj repetida es un solo elemento, que cubre 120 minutos.
- Al inicio del horario de verano, la hora de reloj omitida no tiene elemento.
- Después de cualquier otro cambio del reloj o de la zona horaria mientras el servidor se ejecuta, las cifras se asignan a la hora del reloj local actual. Las horas de reloj omitidas no tienen elemento, y cuando el reloj vuelve a una hora que ya está en la colección, las cifras se suman a esa hora.

### Objetos devueltos

Cada objeto de la colección tiene las siguientes propiedades:

| Propiedad | Tipo | Descripción |
| --- | --- | --- |
| time | Texto | Inicio de la hora en la hora local del servidor, en formato ISO 8601 seguido del desfase UTC en ese inicio, por ejemplo "2026-12-15T10:00:00+01:00". Un desfase UTC de cero se escribe "+00:00". |
| clients | Objeto | Número máximo de licencias utilizadas al mismo tiempo durante la hora (ver más abajo) |
| clients.desktop | Número | Licencias 4D Client utilizadas por las sesiones 4D remotas |
| clients.restAndSQL | Número | Licencias 4D Client y 4D REST Only utilizadas por todas las demás sesiones: sesiones REST (incluidas las sesiones de [datastore remoto](../../commands/open-datastore)), sesiones SQL y sesiones MCP |
| clients.writePro | Número | Licencias 4D Write Pro utilizadas por los usuarios 4D remotos |
| clients.viewPro | Número | Licencias 4D View Pro utilizadas por los usuarios 4D remotos |
| webBytesSent | Objeto | Número de bytes enviados por el servidor web durante la hora, por tipo de petición (ver más abajo) |
| webBytesSent.webDynamic | Número | Bytes enviados para las peticiones web dinámicas: URLs `/4DACTION/` y `/4DSCRIPT/`, páginas `.shtm` y `.shtml`, y las peticiones respondidas por el método base `On Web Connection` |
| webBytesSent.webStatic | Número | Bytes enviados para las peticiones web estáticas: archivos de la carpeta web, y los archivos cargados por las páginas Qodly (URLs `/$lib/` y `/$shared/`) |
| webBytesSent.rest | Número | Bytes enviados para las [peticiones REST](../../REST/gettingStarted.md), incluidas las peticiones de datastore remoto, las llamadas REST de las páginas Qodly y los [gestores de peticiones HTTP](../../WebServer/http-request-handler.md) |
| webBytesSent.soap | Número | Bytes enviados para las peticiones SOAP (servicios web publicados por 4D) |
| webBytesSent.mcp | Número | Bytes enviados para las peticiones al servidor MCP de 4D |
| webBytesSent.total | Número | Suma de los cinco tipos anteriores |

Todas las propiedades de `clients` y `webBytesSent` están siempre presentes y son números (0 cuando no se ha utilizado ni enviado nada).

#### clients

Los valores de `clients` son picos, no recuentos acumulados: para cada hora, un valor es el número máximo de licencias de su tipo utilizadas al mismo tiempo en cualquier momento de esa hora. Una licencia utilizada durante la hora se cuenta, incluso si se tomó antes del inicio de la hora o se liberó antes de su fin.

- Se utiliza una licencia 4D Write Pro (o 4D View Pro) cuando un usuario 4D remoto abre un formulario con un área 4D Write Pro (o 4D View Pro).
- Una sesión SQL que utiliza un producto servidor SQL de la licencia en lugar de una licencia 4D Client no se cuenta.
- La cifra "4D Client (total)" de la [página Uso](../../ServerWindow/usage.md) no se devuelve: es `desktop` + `restAndSQL` de la hora (ver el [ejemplo 5](#example-5)).

#### webBytesSent

Los valores de `webBytesSent` son únicamente los bytes enviados *durante* la hora. Para obtener los bytes enviados durante varias horas, sume los valores de esas horas (ver el [ejemplo 2](#example-2)).

- Los bytes contados para una respuesta son todos los bytes que 4D escribe para ella: línea de estado, encabezados y cuerpo (incluido un cuerpo chunked). Para una respuesta comprimida, se cuenta el tamaño comprimido; en HTTPS, los bytes se cuentan antes del cifrado.
- Los bytes recibidos no se cuentan.
- Una petición rechazada (por ejemplo, con el estado 401, 403, 404, 429 o 503, o una petición rechazada por una [regla HTTP](../../WebServer/http-rules.md)) se cuenta en el tipo de su URL, como una petición aceptada. Una petición de un archivo que el servidor web estático no puede responder (excepto una URL `/$lib/` o `/$shared/`, ver más abajo) se cuenta en `webDynamic` cuando existe el método base `On Web Authentication` o `On Web Connection`, y en `webStatic` en caso contrario.
- Una petición con un método HTTP que 4D no conoce (por ejemplo, `FOO`), que 4D rechaza con el estado 501, se cuenta en el tipo determinado únicamente por su URL: por ejemplo, `rest` para `/rest/$catalog`, `webDynamic` para `/4DACTION/...`, `mcp` para una URL MCP, y `webStatic` para cualquier otra URL, incluso cuando existe el método base `On Web Connection`.
- Toda respuesta a una URL `/$lib/` o `/$shared/` (el renderizador y los demás archivos que las páginas Qodly cargan desde el servidor) se cuenta en `webStatic`, incluido un archivo inexistente (404), exista o no el método base `On Web Authentication` o `On Web Connection` y cualquiera que sea la licencia web (ver el [ejemplo 7](#example-7)). Las llamadas REST de las páginas Qodly se cuentan en `rest`.
- Los servidores web de los componentes se cuentan con el servidor web del proyecto local.
- Los bytes enviados por las conexiones cliente/servidor de las aplicaciones 4D remotas, por las conexiones SQL, por el Web Administration Server, por el depurador remoto y por las conexiones WebSocket (incluida la petición que las abre) no se cuentan.

:::note

Cuando existe un método base web y la licencia web acepta al cliente, la [recopilación de datos](../../Admin/data-collect.md) cuenta una respuesta 404 a una URL `/$lib/` o `/$shared/` en su contador `webServer`, mientras que el comando `Usage history` la cuenta en `webStatic`.

:::

### Servidores en la misma máquina {#servers-on-the-same-machine}

Varias aplicaciones 4D Server de la misma versión principal y del mismo tipo de release (R o LTS) que se ejecutan en la misma máquina comparten sus cifras. En cada uno de estos servidores, el comando devuelve las cifras de todos ellos sumadas, en una sola colección (no devuelve cifras por servidor):

- Los valores de `webBytesSent` son la suma de los bytes enviados por todos los servidores.
- Los valores de `clients` son el número máximo de licencias utilizadas al mismo tiempo por todos los servidores juntos.
- Las horas de un servidor que se ha cerrado permanecen en las cifras mientras estén en la ventana de 25 horas. Lo mismo se aplica a la ejecución anterior de un servidor reiniciado, siempre que otro servidor haya seguido ejecutándose mientras tanto. Un servidor iniciado después de los demás también devuelve las horas anteriores a su propio inicio.
- Las cifras de las horas completas son las mismas en todos estos servidores como máximo 5 segundos después del final de la hora. Para la hora actual, las cifras de los demás servidores tienen como máximo 5 segundos de antigüedad.
- Cuando se cierra el último servidor en ejecución, las cifras compartidas se pierden: el siguiente servidor que se inicia solo devuelve sus propias cifras.

Un servidor solo devuelve sus propias cifras cuando está solo en la máquina, cuando se genera como [aplicación de evaluación](../../Desktop/building.md#evaluation-application) o cuando no puede acceder a las cifras compartidas. Los servidores de releases anteriores nunca se cuentan.

## Ejemplo 1

Desea leer las cifras de la hora actual:

```4d
var $history:=Usage history
If ($history#Null)  // Null when not called on 4D Server
	var $current : Object:=$history[$history.length-1]
	// $current.time is, for example, "2026-12-15T10:00:00+01:00"
	// $current.clients.desktop: highest number of remote 4D licenses used at the same time since 10:00
	// $current.webBytesSent.rest: bytes sent for REST requests since 10:00
End if
```

## Ejemplo 2 {#example-2}

Desea obtener el tráfico REST y el pico de licencias REST y SQL durante las horas devueltas:

```4d
var $history:=Usage history
var $restBytes:=$history.sum("webBytesSent.rest")  // bytes sent for REST requests over the window
var $restPeak:=$history.max("clients.restAndSQL")  // highest hourly peak of REST, SQL and MCP licenses
```

## Ejemplo 3

Desea obtener las cifras desde un 4D remoto. Crea un método proyecto `GetUsageHistory` con el atributo [Ejecutar en el servidor](../../Project/project-method-properties.md#execute-on-server):

```4d
// GetUsageHistory project method (Execute on Server)
#DECLARE() : Collection
return Usage history
```

En el 4D remoto, llama al método. Llamar a `Usage history` directamente en el 4D remoto devolvería `Null`:

```4d
var $history:=GetUsageHistory  // the figures of the server
```

## Ejemplo 4

Desea conservar las cifras más allá de 24 horas. En un procedimiento almacenado que se ejecuta en el servidor, guarda en un archivo la hora que acaba de terminar:

```4d
var $history:=Usage history
If ($history.length>1)
	var $lastHour : Object:=$history[$history.length-2]  // the last complete hour
	var $file:=File("/LOGS/usageHistory.jsonl")
	var $content:=$file.exists ? $file.getText() : ""
	$file.setText($content+JSON Stringify($lastHour)+"\n")
End if
```

## Ejemplo 5 {#example-5}

Desea obtener el valor "4D Client (total)" de cada hora, tal como se muestra en la página Uso:

```4d
var $history:=Usage history
var $hour : Object
For each ($hour; $history)
	$hour.clientsTotal:=$hour.clients.desktop+$hour.clients.restAndSQL  // for example 14 + 6 = 20
End for each
```

## Ejemplo 6

Desea obtener el tráfico REST acumulado de cada hora, tal como se dibuja en la categoría **Tráfico web** de la página Uso:

```4d
var $history:=Usage history
var $cumulated:=0
var $hour : Object
For each ($hour; $history)
	$cumulated+=$hour.webBytesSent.rest
	$hour.restCumulated:=$cumulated  // bytes sent for REST from the first hour to this one
End for each
```

## Ejemplo 7 {#example-7}

En un procedimiento almacenado en el servidor, verifica que una petición de un archivo Qodly inexistente se cuenta en el tráfico web estático, incluso cuando existe el método base `On Web Connection`:

```4d
var $before:=Usage history
var $response : Text
var $status:=HTTP Get("http://localhost/$lib/missing.js"; $response)  // $status is 404
var $after:=Usage history
var $added:=$after[$after.length-1].webBytesSent.webStatic-$before[$before.length-1].webBytesSent.webStatic
// $added is the size of the 404 response; webBytesSent.webDynamic is unchanged
```

## Ver también

[Página Uso](../../ServerWindow/usage.md)<br/>
[License info](../../commands/license-info)<br/>
[License usage](../../commands/license-usage)<br/>
[WEB Get server info](../../commands/web-get-server-info)

## Propiedades

|  |  |
| --- | --- |
| Número de comando | 1873 |
| Hilo seguro | yes |
