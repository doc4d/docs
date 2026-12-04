---
id: opentelemetry
title: OpenTelemetry
slug: /commands/opentelemetry
displayed_sidebar: docs
---

<!-- REF #_command_.OpenTelemetry.Syntax -->**OpenTelemetry** : 4D.OpenTelemetry<!-- END REF -->
<!--REF #_command_.OpenTelemetry.Params-->
<div class="no-index">

| Parámetros | Tipo |  | Descripción |
| --- | --- | --- | --- |
| Resultado | [4D.OpenTelemetry](../../API/OpenTelemetryClass.md) | &#8592; | Conector OpenTelemetry |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Historia</summary>

|Lanzamiento|Modificaciones|
|---|---|
|21 R6|Creado|

</details>
</div>

## Descripción

El comando `OpenTelemetry` <!-- REF #_command_.OpenTelemetry.Summary -->devuelve el objeto `4D.OpenTelemetry` que controla el conector OpenTelemetry de la aplicación<!-- END REF -->.

El conector OpenTelemetry envía trazas de la aplicación (llamadas a la base de datos, llamadas a métodos y comandos, llamadas HTTP salientes, peticiones cliente/servidor y peticiones REST y web) a un colector OpenTelemetry o a un archivo. Para una presentación general, ver [Conector OpenTelemetry](../../Debugging/opentelemetry.md).

Con el objeto [`4D.OpenTelemetry`](../../API/OpenTelemetryClass.md), puede:

- iniciar el conector con una configuración, o reemplazar la configuración del conector en ejecución ([`.start()`](../../API/OpenTelemetryClass.md#start)),
- detener el conector ([`.stop()`](../../API/OpenTelemetryClass.md#stop)) y saber si está en ejecución ([`.isRunning`](../../API/OpenTelemetryClass.md#isrunning)),
- crear sus propios spans ([`.startSpan()`](../../API/OpenTelemetryClass.md#startspan)) y añadir atributos al span actual ([`.setAttributes()`](../../API/OpenTelemetryClass.md#setattributes)).

El conector está disponible con 4D y 4D Server. En un 4D remoto, `.start()` devuelve un error.

## Ejemplo 1

Desea trazar las peticiones REST y las llamadas a la base de datos de la aplicación, y escribir los spans en un archivo:

```4d
var $result : Object
$result:=OpenTelemetry.start({exporter: "file"; categories: {rest: True; database: True}})
If ($result.success)
	// the spans are written in the 4DOpenTelemetry.jsonl file of the Logs folder
End if
```

## Ejemplo 2

Desea medir la creación de una factura en un span propio:

```4d
var $span : 4D.Span:=OpenTelemetry.startSpan("invoice"; {customerID: $customerID})
// ... code that creates the invoice
$span.end()
```

## Ver también

- [Clase OpenTelemetry](../../API/OpenTelemetryClass.md)
- [Clase Span](../../API/SpanClass.md)
- [Conector OpenTelemetry](../../Debugging/opentelemetry.md)
- [Archivos de historial](../../Debugging/debugLogFiles.md)

## Propiedades

|  |  |
| --- | --- |
| Número de comando | 1873 |
| Hilo seguro | sí |
