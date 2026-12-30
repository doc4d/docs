---
id: usage-history
title: Usage history
slug: /commands/usage-history
displayed_sidebar: docs
---

<!--REF #_command_.Usage history.Syntax-->**Usage history** : Collection<!-- END REF-->
<!--REF #_command_.Usage history.Params-->
<div class="no-index">

| Parâmetro | Tipo |  | Descrição |
| --- | --- | --- | --- |
| Resultado | Collection | &#8592; | Um objeto por hora com os números de uso de licenças e de tráfego web do 4D Server, ou Null fora do 4D Server |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Histórico</summary>

|Versão|Alterações|
|---|---|
|21 R6|Criado|

</details>
</div>

## Descrição

<!--REF #_command_.Usage history.Summary-->O comando **Usage history** retorna os números por hora das licenças 4D Client utilizadas e do tráfego web enviado pelo 4D Server durante a hora atual e as 24 horas de relógio anteriores.<!-- END REF-->

Esses são os números exibidos na [página Uso](../../ServerWindow/usage.md) da janela de administração do 4D Server. Com este comando, você pode obtê-los em qualquer 4D Server, inclusive em um servidor executado em modo headless, por exemplo para armazená-los ou enviá-los para suas próprias ferramentas de monitoramento.

:::note

Este comando só pode ser executado no 4D Server, em modo interpretado ou compilado: em um procedimento armazenado, um processo servidor ou um método projeto com o atributo [Executar no servidor](../../Project/project-method-properties.md#execute-on-server). Ele retorna `Null`, sem erro, quando chamado de outro contexto (4D remoto, 4D monousuário, tool4d ou uma aplicação mesclada com 4D Volume Desktop).

:::

### Horas

O comando retorna um objeto por hora, ordenados por hora de relógio (do mais antigo ao mais recente):

- As horas são horas de relógio (por exemplo, das 10:00 às 11:00) no horário local do servidor.
- A hora atual é parcial: seus números cobrem o tempo desde o início da hora até o momento em que o comando é chamado. Geralmente é o último elemento da coleção.
- A coleção contém no máximo 25 elementos: a hora atual e as 24 horas de relógio anteriores. Quando o servidor foi iniciado há menos de 25 horas, o primeiro elemento é a hora durante a qual ele foi iniciado, e seus números começam no início do servidor.
- Os números são mantidos apenas na memória. Após a reinicialização do servidor, os números medidos antes da reinicialização não são mais retornados, a menos que outro 4D Server tenha continuado em execução na mesma máquina (veja [Servidores na mesma máquina](#servers-on-the-same-machine)).

As mudanças do relógio local são tratadas da seguinte forma:

- No fim do horário de verão, a hora de relógio repetida é um único elemento, que cobre 120 minutos.
- No início do horário de verão, a hora de relógio pulada não tem elemento.
- Após qualquer outra mudança do relógio ou do fuso horário enquanto o servidor está em execução, os números vão para a hora do relógio local atual. As horas de relógio puladas não têm elemento, e quando o relógio volta para uma hora que já está na coleção, os números são somados a essa hora.

### Objetos retornados

Cada objeto da coleção tem as seguintes propriedades:

| Propriedade | Tipo | Descrição |
| --- | --- | --- |
| time | Text | Início da hora no horário local do servidor, em formato ISO 8601 seguido do deslocamento UTC nesse início, por exemplo "2026-12-15T10:00:00+01:00". Um deslocamento UTC de zero é escrito "+00:00". |
| clients | Object | Número máximo de licenças utilizadas ao mesmo tempo durante a hora (veja abaixo) |
| clients.desktop | Number | Licenças 4D Client utilizadas pelas sessões 4D remotas |
| clients.restAndSQL | Number | Licenças 4D Client e 4D REST Only utilizadas por todas as outras sessões: sessões REST (incluindo as sessões de [datastore remoto](../../commands/open-datastore)), sessões SQL e sessões MCP |
| clients.writePro | Number | Licenças 4D Write Pro utilizadas pelos usuários 4D remotos |
| clients.viewPro | Number | Licenças 4D View Pro utilizadas pelos usuários 4D remotos |
| webBytesSent | Object | Número de bytes enviados pelo servidor web durante a hora, por tipo de requisição (veja abaixo) |
| webBytesSent.webDynamic | Number | Bytes enviados para requisições web dinâmicas: URLs `/4DACTION/` e `/4DSCRIPT/`, páginas `.shtm` e `.shtml`, e as requisições respondidas pelo método base `On Web Connection` |
| webBytesSent.webStatic | Number | Bytes enviados para requisições web estáticas: arquivos da pasta web, e os arquivos carregados pelas páginas Qodly (URLs `/$lib/` e `/$shared/`) |
| webBytesSent.rest | Number | Bytes enviados para [requisições REST](../../REST/gettingStarted.md), incluindo as requisições de datastore remoto, as chamadas REST das páginas Qodly e os [gerenciadores de requisições HTTP](../../WebServer/http-request-handler.md) |
| webBytesSent.soap | Number | Bytes enviados para requisições SOAP (serviços web publicados pelo 4D) |
| webBytesSent.mcp | Number | Bytes enviados para as requisições ao servidor MCP do 4D |
| webBytesSent.total | Number | Soma dos cinco tipos acima |

Todas as propriedades de `clients` e `webBytesSent` estão sempre presentes e são números (0 quando nada foi utilizado ou enviado).

#### clients

Os valores de `clients` são picos, não contagens cumulativas: para cada hora, um valor é o número máximo de licenças do seu tipo utilizadas ao mesmo tempo em qualquer momento dessa hora. Uma licença utilizada durante a hora é contada, mesmo quando foi obtida antes do início da hora ou liberada antes do seu fim.

- Uma licença 4D Write Pro (ou 4D View Pro) é utilizada quando um usuário 4D remoto abre um formulário com uma área 4D Write Pro (ou 4D View Pro).
- Uma sessão SQL que utiliza um produto servidor SQL da licença em vez de uma licença 4D Client não é contada.
- O número "4D Client (total)" da [página Uso](../../ServerWindow/usage.md) não é retornado: ele é `desktop` + `restAndSQL` da hora (veja o [exemplo 5](#example-5)).

#### webBytesSent

Os valores de `webBytesSent` são apenas os bytes enviados *durante* a hora. Para obter os bytes enviados ao longo de várias horas, some os valores dessas horas (veja o [exemplo 2](#example-2)).

- Os bytes contados para uma resposta são todos os bytes que o 4D escreve para ela: linha de status, cabeçalhos e corpo (incluindo um corpo chunked). Para uma resposta comprimida, é contado o tamanho comprimido; em HTTPS, os bytes são contados antes da criptografia.
- Os bytes recebidos não são contados.
- Uma requisição rejeitada (por exemplo com o status 401, 403, 404, 429 ou 503, ou uma requisição rejeitada por uma [regra HTTP](../../WebServer/http-rules.md)) é contada no tipo da sua URL, como uma requisição aceita. Uma requisição de um arquivo que o servidor web estático não consegue responder (exceto uma URL `/$lib/` ou `/$shared/`, veja abaixo) é contada em `webDynamic` quando o método base `On Web Authentication` ou `On Web Connection` existe, e em `webStatic` caso contrário.
- Uma requisição com um método HTTP que o 4D não conhece (por exemplo `FOO`), que o 4D rejeita com o status 501, é contada no tipo dado apenas pela sua URL: por exemplo `rest` para `/rest/$catalog`, `webDynamic` para `/4DACTION/...`, `mcp` para uma URL MCP, e `webStatic` para qualquer outra URL, mesmo quando o método base `On Web Connection` existe.
- Toda resposta a uma URL `/$lib/` ou `/$shared/` (o renderizador e os outros arquivos que as páginas Qodly carregam do servidor) é contada em `webStatic`, incluindo um arquivo inexistente (404), quer o método base `On Web Authentication` ou `On Web Connection` exista ou não e qualquer que seja a licença web (veja o [exemplo 7](#example-7)). As chamadas REST das páginas Qodly são contadas em `rest`.
- Os servidores web dos componentes são contados com o servidor web do projeto host.
- Os bytes enviados pelas conexões cliente/servidor das aplicações 4D remotas, pelas conexões SQL, pelo Web Administration Server, pelo depurador remoto e pelas conexões WebSocket (incluindo a requisição que as abre) não são contados.

:::note

Quando um método base web existe e a licença web aceita o cliente, a [recolha de dados](../../Admin/data-collect.md) conta uma resposta 404 a uma URL `/$lib/` ou `/$shared/` no seu contador `webServer`, enquanto o comando `Usage history` a conta em `webStatic`.

:::

### Servidores na mesma máquina {#servers-on-the-same-machine}

Várias aplicações 4D Server da mesma versão principal e do mesmo tipo de release (R ou LTS) em execução na mesma máquina compartilham seus números. Em cada um desses servidores, o comando retorna os números de todos eles somados, em uma única coleção (não retorna números por servidor):

- Os valores de `webBytesSent` são a soma dos bytes enviados por todos os servidores.
- Os valores de `clients` são o número máximo de licenças utilizadas ao mesmo tempo por todos os servidores juntos.
- As horas de um servidor que foi encerrado permanecem nos números enquanto estiverem na janela de 25 horas. O mesmo se aplica à execução anterior de um servidor reiniciado, desde que outro servidor tenha continuado em execução nesse meio tempo. Um servidor iniciado depois dos outros também retorna as horas anteriores ao seu próprio início.
- Os números das horas completas são os mesmos em todos esses servidores no máximo 5 segundos após o fim da hora. Para a hora atual, os números dos outros servidores têm no máximo 5 segundos.
- Quando o último servidor em execução é encerrado, os números compartilhados são perdidos: o próximo servidor que for iniciado retorna apenas seus próprios números.

Um servidor retorna apenas seus próprios números quando está sozinho na máquina, quando é gerado como [aplicação de avaliação](../../Desktop/building.md#evaluation-application) ou quando não consegue acessar os números compartilhados. Os servidores de releases anteriores nunca são contados.

## Exemplo 1

Você deseja ler os números da hora atual:

```4d
var $history:=Usage history
If ($history#Null)  // Null when not called on 4D Server
	var $current : Object:=$history[$history.length-1]
	// $current.time is, for example, "2026-12-15T10:00:00+01:00"
	// $current.clients.desktop: highest number of remote 4D licenses used at the same time since 10:00
	// $current.webBytesSent.rest: bytes sent for REST requests since 10:00
End if
```

## Exemplo 2 {#example-2}

Você deseja obter o tráfego REST e o pico de licenças REST e SQL nas horas retornadas:

```4d
var $history:=Usage history
var $restBytes:=$history.sum("webBytesSent.rest")  // bytes sent for REST requests over the window
var $restPeak:=$history.max("clients.restAndSQL")  // highest hourly peak of REST, SQL and MCP licenses
```

## Exemplo 3

Você deseja obter os números a partir de um 4D remoto. Você cria um método projeto `GetUsageHistory` com o atributo [Executar no servidor](../../Project/project-method-properties.md#execute-on-server):

```4d
// GetUsageHistory project method (Execute on Server)
#DECLARE() : Collection
return Usage history
```

No 4D remoto, você chama o método. Chamar `Usage history` diretamente no 4D remoto retornaria `Null`:

```4d
var $history:=GetUsageHistory  // the figures of the server
```

## Exemplo 4

Você deseja manter os números além de 24 horas. Em um procedimento armazenado executado no servidor, você salva em um arquivo a hora que acabou de terminar:

```4d
var $history:=Usage history
If ($history.length>1)
	var $lastHour : Object:=$history[$history.length-2]  // the last complete hour
	var $file:=File("/LOGS/usageHistory.jsonl")
	var $content:=$file.exists ? $file.getText() : ""
	$file.setText($content+JSON Stringify($lastHour)+"\n")
End if
```

## Exemplo 5 {#example-5}

Você deseja obter o valor "4D Client (total)" de cada hora, como exibido na página Uso:

```4d
var $history:=Usage history
var $hour : Object
For each ($hour; $history)
	$hour.clientsTotal:=$hour.clients.desktop+$hour.clients.restAndSQL  // for example 14 + 6 = 20
End for each
```

## Exemplo 6

Você deseja obter o tráfego REST acumulado de cada hora, como desenhado na categoria **Tráfego web** da página Uso:

```4d
var $history:=Usage history
var $cumulated:=0
var $hour : Object
For each ($hour; $history)
	$cumulated+=$hour.webBytesSent.rest
	$hour.restCumulated:=$cumulated  // bytes sent for REST from the first hour to this one
End for each
```

## Exemplo 7 {#example-7}

Em um procedimento armazenado no servidor, você verifica que uma requisição de um arquivo Qodly inexistente é contada no tráfego web estático, mesmo quando o método base `On Web Connection` existe:

```4d
var $before:=Usage history
var $response : Text
var $status:=HTTP Get("http://localhost/$lib/missing.js"; $response)  // $status is 404
var $after:=Usage history
var $added:=$after[$after.length-1].webBytesSent.webStatic-$before[$before.length-1].webBytesSent.webStatic
// $added is the size of the 404 response; webBytesSent.webDynamic is unchanged
```

## Veja também

[Página Uso](../../ServerWindow/usage.md)<br/>
[License info](../../commands/license-info)<br/>
[License usage](../../commands/license-usage)<br/>
[WEB Get server info](../../commands/web-get-server-info)

## Propriedades

|  |  |
| --- | --- |
| Número do comando | 1873 |
| Thread-seguro | yes |
