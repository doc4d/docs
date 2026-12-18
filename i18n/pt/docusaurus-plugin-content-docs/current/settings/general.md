---
id: general
title: Página geral
---

A página Geral contém opções para configurar parâmetros genéricos do projeto 4D.

## Desenho

Esta área contiene la opção **Mostrar la barra de ferramentas**. Quando marcada, a barra de ferramentas 4D é exibida no ambiente de Desenho.

## Geral

Essa área permite que você personalize várias opções para iniciar e executar o projeto.

### Modo de arranque

Este menú le permite seleccionar el modo en el que desea que la base se abra por defecto: **Diseño** ou **Aplicación**. A menos que especificado, 4D abre por padrão no ambiente Desenho se um sistema de acesso por senha não estiver ativado.

## Componente

Esta área permite a los [desarrolladores de componentes](../Extensions/develop-components.md) configurar cómo se expondrán las clases y funciones de sus componentes en el Editor de código 4D una vez instalado el componente.

### Namespace do componente na class store

Use essa área para declarar um namespace para classes e funções de componentes no código de projetos locais. Ver [Declaración del namespace del componente](../Extensions/develop-components.md#declaring-the-component-namespace).

### Gerar arquivo de sintaxe para autocompletar código quando compilado

Ao marcar essa opção, um arquivo de sintaxe (formato JSON) é criado automaticamente durante a fase de compilação. Ver [Completar código para los componentes compilados](../Extensions/develop-components.md#code-completion-for-compiled-components).

## Escrita de código

Esta área permite definir o formato utilizado para gravar os [arquivos fonte](../Project/architecture.md#sources) do seu projeto (classes, métodos de projeto, métodos de formulário, métodos de objeto, métodos de banco de dados, triggers e fórmulas armazenadas nos [arquivos de formulário](../FormEditor/form.md)); opcionalmente, você pode reescrever todos os arquivos fonte existentes neste formato.

:::note

Esta área só é exibida no **4D monousuário** e **4D Server**, com um projeto rodando em **modo interpretado**. Ela fica oculta no 4D remoto, bancos de dados binários ou projetos compilados.

:::

### Formato

Use este menu para selecionar o formato de escrita dos arquivos fonte:

- **Com tokens** (padrão): [tokens](../Concepts/methods.md#language-tokens) são armazenados com comandos, constantes, tabelas e campos (ex.: `ALERT:C41("Hello")`).
- **Sem tokens**: o código é escrito em texto simples, o que é mais legível com VCS ou editores de código externos (ex.: `ALERT("Hello")`).

O valor selecionado é armazenado na chave `tokenizedText` do arquivo [`.4DProject`](../Project/architecture.md#applicationname4dproject-file) (`true` para "Com tokens", `false` para "Sem tokens"; se a chave estiver ausente, o formato é "Com tokens"). O valor é salvo quando você valida a caixa de diálogo Configurações da Estrutura clicando em **OK**.

Alterar o formato usando esta opção só afeta arquivos que forem salvos posteriormente: arquivos fonte existentes permanecem inalterados até serem salvos novamente, a menos que você solicite uma reescrita marcando a opção **Reescrever todos os arquivos fonte** (veja abaixo).

### Reescrever todos os arquivos fonte ao validar as configurações

:::note

Esta opção só é exibida no **4D monousuário**. Com o 4D Server, você pode reescrever os arquivos fonte usando o argumento de linha de comando [`--rewrite-code`](../Admin/cli.md#rewriting-project-source-files).

:::

Quando esta opção está marcada, todos os arquivos fonte do seu projeto são reescritos no formato selecionado após a validação da caixa de diálogo Configurações da Estrutura. Um alerta informa que o 4D irá salvar e fechar as janelas abertas do editor de código e do editor de formulários antes de iniciar a operação de reescrita, e que a operação pode levar algum tempo. A caixa de seleção nunca é armazenada: ela é desmarcada toda vez que a caixa de diálogo é aberta.

Durante a operação, você pode clicar no botão **Parar** para encerrar a operação. Arquivos que já foram reescritos não são revertidos, outros arquivos permanecem inalterados. A operação também é interrompida automaticamente se você sair do 4D ou fechar o projeto. Se um arquivo não puder ser processado (ausente, bloqueado, somente leitura, código que não pode ser convertido...), ele permanece inalterado e a operação continua com o próximo arquivo. Se o [log de diagnóstico](../Debugging/debugLogFiles.md#4ddiagnosticlogtxt) estiver ativado, o erro (caminho do arquivo e motivo) é registrado nele.

:::tip Post relacionado no blog

[Make Your 4D Code Readable in External Code Editors](https://blog.4d.com/make-your-4d-code-readable-in-external-code-editors)

:::
