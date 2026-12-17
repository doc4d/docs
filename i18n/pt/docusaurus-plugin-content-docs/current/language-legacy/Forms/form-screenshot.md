---
id: form-screenshot
title: FORM SCREENSHOT
slug: /commands/form-screenshot
displayed_sidebar: docs
---

<!--REF #_command_.FORM SCREENSHOT.Syntax-->**FORM SCREENSHOT** ( {{*tabela* : Table ;} *nomeForm* : Text ;} *imagForm* : Picture {; *pagNum* : Integer} )<!-- END REF-->
<!--REF #_command_.FORM SCREENSHOT.Params-->
<div class="no-index">

| Parâmetro | Tipo |  | Descrição |
| --- | --- | --- | --- |
| tabela | Table | &#8594; | Tabela do formulário |
| nomeForm | Text | &#8594; | Nome do formulário |
| imagForm | Picture | &#8592; | Imagem do formulário em execução se o primeiro parâmetro se omite, ou<br/>Imagem do formulário no editor de formulários se passar um nome de formulário |
| pagNum | Integer | &#8594; | Número de página do formulário |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Histórico</summary>

|Versão|Alterações|
|---|---|
|21 R6|Suporte à [renderização Fluent UI](../../FormEditor/forms.md#fluent-ui-rendering)|
|12.2|Criado por|

</details>
</div>

## Descrição 

<!--REF #_command_.FORM SCREENSHOT.Summary-->O comando **FORM SCREENSHOT** retorna um formulário em forma de imagem.<!-- END REF--> Este comando aceita duas sintaxes diferentes: em função da sintaxe utilizada, você obtém ou uma imagem do formulário em execução (*captura em tempo de execução*), ou uma imagem do formulário no editor de formulários (*captura do editor de formulários*). 

* FORM SCREENSHOT ( *imagForm* )  
Esta sintaxe permite obter uma captura de tela do formulário em execução (**captura em tempo de execução**): a imagem retornada no parâmetro *imagForm* contém os objetos visíveis da janela ativa, como são exibidos, com os valores atuais dos campos e das variáveis do formulário, subformulário, etc. A imagem tem o tamanho da janela conforme exibida: um formulário maior que sua janela é truncado. A janela ativa não precisa estar necessariamente em primeiro plano na tela.  
Se não houver janela ativa, nenhum erro é retornado, *imagForm* não é atribuído e mantém seu valor anterior (fica vazio para uma nova variável).

* FORM SCREENSHOT ( {*tabela* ;} nomeForm; *imagForm*{; *pagNum*} )  
Esta sintaxe permite obter uma captura de tela de um formulário "modelo" (**captura do editor de formulários**). O formulário é retornado em sua totalidade, sem considerar o tamanho de qualquer janela. O contexto do formulário não é carregado: os objetos são desenhados sem dados e sem os efeitos do código (por exemplo, o código do evento de formulário `On Load` não é executado). Todos os objetos da página, da página 0 e do formulário herdado são desenhados, incluindo os objetos cuja propriedade [Visibilidade](../../FormObjects/properties_Display.md#visibility) está definida como *Oculto*.  
Se deseja uma captura de tela de um formulário tabela, passe a tabela do formulário no parâmetro *tabela* e depois seu nome como uma string em *nomeForm*. Para um formulário projeto, passe diretamente o nome do formulário em *nomeForm*.  
Automaticamente, o comando retorna uma captura de tela da página 1 do formulário. Se apenas deseja uma imagem da página 0, ou de qualquer outra página do formulário, passe o número de página no parâmetro *pagNum*.


### Notas de renderização

- **Fluent UI**: no Windows (ambas as sintaxes), a imagem reflete a [renderização](../../FormEditor/forms.md#fluent-ui-rendering) que o 4D realmente utiliza para exibir o formulário (*Fluent UI* ou *Classic UI*). Com a captura em tempo de execução quando a renderização Fluent UI é usada, a imagem contém os objetos como são exibidos, em seu estado atual; o foco é desenhado, mas o estado de hover, animações (indicadores de progresso, spinners) e listas suspensas abertas não são desenhados.
- **Esquema de cores**: no macOS e Windows com Fluent UI, a imagem utiliza o esquema de cores que o 4D aplica ao formulário, ou seja, o esquema de cores da aplicação (definido na [página Interface das Configurações](../../settings/interface.md#color-scheme) ou pelo comando [`SET APPLICATION COLOR SCHEME`](../commands/set-application-color-scheme)) ou a propriedade [Color Scheme](../../FormEditor/properties_FormProperties.md#color-scheme) do formulário. 
- **Áreas baseadas na Web**: no macOS e Windows com a captura em tempo de execução, [Áreas Web](../../FormObjects/webArea_overview.md) e áreas [4D View Pro](../../ViewPro/getting-started) (que são baseadas em uma Área Web) não são renderizadas na screenshot retornada: seu retângulo tem fundo transparente.



:::tip Post relacionado no blog

[Your Form Screenshots Now Look Exactly Like Your Fluent UI Forms](https://blog.4d.com/your-form-screenshots-now-look-exactly-like-your-fluent-ui-forms)

:::


## Exemplo

Você deseja salvar em disco uma imagem do formulário atual:

```4d
var $pict : Picture
FORM SCREENSHOT($pict)  // a janela ativa, conforme exibida
WRITE PICTURE FILE(Folder(fk desktop folder).file("Invoice.png").platformPath; $pict)
```

## Propriedades

|  |  |
| --- | --- |
| Número do comando | 940 |
| Thread-seguro | no |



