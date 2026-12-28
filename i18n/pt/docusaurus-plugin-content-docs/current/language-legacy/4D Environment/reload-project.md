---
id: reload-project
title: RELOAD PROJECT
slug: /commands/reload-project
displayed_sidebar: docs
---

<!--REF #_command_.RELOAD PROJECT.Syntax-->**RELOAD PROJECT** ( {*sync* : Boolean} )<!-- END REF-->
<!--REF #_command_.RELOAD PROJECT.Params-->
<div class="no-index">

| Parâmetro | Tipo |  | Descrição |
| --- | --- | --- | --- |
| sync | Boolean | &#8594; | True para aguardar até que o projeto seja recarregado (padrão é False: execução assíncrona) |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Histórico</summary>

|Versão|Alterações|
|---|---|
|21 R6|Suporte ao parâmetro *sync* e recarga de componentes editáveis|
|18 R4|Criado por|

</details>
</div>

## Descrição 

<!--REF #_command_.RELOAD PROJECT.Summary-->O comando **RELOAD PROJECT** recarrega as definições do arquivo fonte (métodos, formulários, etc.) do disco para o projeto em execução e todos os seus componentes editáveis carregados (se houver) no ambiente atual 4D<!-- END REF-->. 

Este comando só pode ser usado com projetos 4D executados em **modo interpretado**. Os [componentes editáveis](../../Extensions/develop-components.md#editing-components) recarregados são componentes carregados em modo interpretado cujo código fonte está disponível e armazenado localmente. Outros componentes (compilados, .4dz ou baixados pelo gerenciador de dependências) não são recarregados.

Geralmente, um projeto é [recarregado automaticamente](../../GettingStarted/creating.md#saving-changes) quando o IDE do 4D detecta modificações nos arquivos fonte. Chamar o comando **RELOAD PROJECT** é necessário quando os mecanismos de recarga automática do projeto não podem ser aplicados, como por exemplo nos contextos abaixo:

* o projeto é executado pelo 4D Server ou 4D e os arquivos fonte são modificados por uma maneira externa, por exemplo por uma ação *pull* de um repositório de controle de versão; e não pode ou não quer manualmente mover a janela de aplicação, por exemplo porque quer ter uma execução automática.
* o projeto é rodado pelo 4D Server em [modo headless](../../Admin/cli.md) e arquivos fonte foram modificados.

:::note

**RELOAD PROJECT** não recarrega definições da estrutura do banco de dados. Se um novo campo foi adicionado, por exemplo, é necessário reiniciar o projeto para considerar a modificação.

:::

Por padrão, a execução do comando é assíncrona. Se você passar **True** no parâmetro *sync*, o comando aguardará até que o projeto e todos os seus componentes sejam recarregados antes de retornar. Em particular, esse modo de execução permite garantir que o código executado posteriormente utilize versões atualizadas dos componentes.

Se o ambiente Design não estiver disponível (por exemplo, se o projeto foi iniciado em modo Aplicação), o comando apenas limpa o cache de todos os métodos carregados; eles serão recarregados na próxima vez que forem chamados. Novos arquivos ou arquivos/formulários excluídos não são considerados. Neste contexto, o comando é sempre síncrono (o parâmetro *sync* é ignorado).

Quando o comando for chamado de:

* um 4D conectado a um 4D Server na mesma máquina, é executado primeiro no 4D Server, depois no lado 4D. Se *sync* for True, o comando aguarda até que o 4D Server tenha recarregado o projeto e, em seguida, até que o recarregamento local seja concluído.
* um 4D conectado remotamente a um 4D Server, é executado apenas em 4D Server. Se *sync* for True, o comando aguarda até que o 4D Server tenha recarregado o projeto.
* um 4D monousuário ou um 4D Server, é executado localmente. Se *sync* for True, o comando aguarda até que o projeto e seus componentes editáveis sejam recarregados.

## Ver também 

[RELOAD PROJECT agora recarrega seus componentes editáveis](https://blog.4d.com/reload-project-now-reloads-your-editable-components) (post no blog)   
[Criando ou abrindo um projeto](../../GettingStarted/creating.md)  
[Visão geral do desenvolvimento](../../Project/overview.md#development)  

## Propriedades

|  |  |
| --- | --- |
| Número do comando | 1739 |
| Thread-seguro | yes |


