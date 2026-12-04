---
id: opentelemetry
title: OpenTelemetry
slug: /commands/opentelemetry
displayed_sidebar: docs
---

<!-- REF #_command_.OpenTelemetry.Syntax -->**OpenTelemetry** : 4D.OpenTelemetry<!-- END REF -->
<!--REF #_command_.OpenTelemetry.Params-->
<div class="no-index">

| Parâmetro | Tipo |  | Descrição |
| --- | --- | --- | --- |
| Resultado | [4D.OpenTelemetry](../../API/OpenTelemetryClass.md) | &#8592; | Conector OpenTelemetry |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>História</summary>

|Release|Mudanças|
|---|---|
|21 R6|Criado|

</details>
</div>

## Descrição

O comando `OpenTelemetry` <!-- REF #_command_.OpenTelemetry.Summary -->retorna o objeto `4D.OpenTelemetry` que controla o conector OpenTelemetry da aplicação<!-- END REF -->.

O conector OpenTelemetry envia rastreamentos da aplicação (chamadas ao banco de dados, chamadas de métodos e comandos, chamadas HTTP de saída, solicitações cliente/servidor e solicitações REST e web) para um coletor OpenTelemetry ou para um arquivo. Para uma visão geral, consulte [Conector OpenTelemetry](../../Debugging/opentelemetry.md).

Com o objeto [`4D.OpenTelemetry`](../../API/OpenTelemetryClass.md), você pode:

- iniciar o conector com uma configuração, ou substituir a configuração do conector em execução ([`.start()`](../../API/OpenTelemetryClass.md#start)),
- parar o conector ([`.stop()`](../../API/OpenTelemetryClass.md#stop)) e saber se ele está em execução ([`.isRunning`](../../API/OpenTelemetryClass.md#isrunning)),
- criar seus próprios spans ([`.startSpan()`](../../API/OpenTelemetryClass.md#startspan)) e adicionar atributos ao span atual ([`.setAttributes()`](../../API/OpenTelemetryClass.md#setattributes)).

O conector está disponível com 4D e 4D Server. Em um 4D remoto, `.start()` retorna um erro.

## Exemplo 1

Você deseja rastrear as solicitações REST e as chamadas ao banco de dados da aplicação, e gravar os spans em um arquivo:

```4d
var $result : Object
$result:=OpenTelemetry.start({exporter: "file"; categories: {rest: True; database: True}})
If ($result.success)
	// the spans are written in the 4DOpenTelemetry.jsonl file of the Logs folder
End if
```

## Exemplo 2

Você deseja medir a criação de uma fatura em um span próprio:

```4d
var $span : 4D.Span:=OpenTelemetry.startSpan("invoice"; {customerID: $customerID})
// ... code that creates the invoice
$span.end()
```

## Veja também

- [Classe OpenTelemetry](../../API/OpenTelemetryClass.md)
- [Classe Span](../../API/SpanClass.md)
- [Conector OpenTelemetry](../../Debugging/opentelemetry.md)
- [Arquivos de histórico](../../Debugging/debugLogFiles.md)

## Propriedades

|  |  |
| --- | --- |
| Número de comando | 1873 |
| Thread safe | sim |
