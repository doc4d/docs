---
id: privileges
title: Privileges
slug: /commands/privileges
displayed_sidebar: docs
---

<!-- REF #_command_.Privileges.Syntax -->**Privileges** : 4D.Privileges<!-- END REF -->
<!-- REF #_command_.Privileges.Params -->
<div class="no-index">

| Parâmetro | Tipo |  | Descrição |
| --- | --- | --- | --- |
| Resultado | [4D.Privileges](../../API/PrivilegesClass.md) | &#8592; | Objeto Privileges da aplicação |
</div>
<!-- END REF -->

<div class="no-index">
<details><summary>Histórico</summary>

|Versão|Alterações|
|---|---|
|21 R6|Criado|

</details>
</div>

## Descrição

<!-- REF #_command_.Privileges.Summary -->O comando **Privileges** devolve o objeto `4D.Privileges` da aplicação.<!-- END REF -->

Use este objeto para definir [privilégios, papéis e permissões](../../ORDA/privileges.md) por código, além daqueles do arquivo [`roles.json`](../../ORDA/privileges.md#rolesjson-file), e para ler a definição em vigor:

- [`Privileges.setDefinition()`](../../API/PrivilegesClass.md#setdefinition)
- [`Privileges.getDefinition()`](../../API/PrivilegesClass.md#getdefinition)

Existe um único objeto `4D.Privileges` por aplicação: o comando devolve sempre o mesmo objeto, qualquer que seja o processo ou a sessão que o chame. Quando é chamado a partir do código de um componente, o objeto gerencia a definição da aplicação host.

:::note

As funções do objeto `4D.Privileges` não podem ser chamadas em um cliente 4D remoto (um erro é devolvido). Chame-as a partir de código executado no 4D Server ou no 4D monousuário.

:::

## Exemplo

Você deseja permitir que apenas as sessões que têm o privilégio "Accounting" leiam a dataclass *Invoice*:

```4d
var $definition : Object:={}
$definition.privileges:=[{privilege: "Accounting"; includes: []}]
$definition.permissions:={allowed: [{applyTo: "Invoice"; type: "dataclass"; read: ["Accounting"]}]}

Privileges.setDefinition($definition)
```

## Ver também

[Definir permissões por código](../../ORDA/privileges.md#defining-permissions-by-code)  
[API Privileges](../../API/PrivilegesClass.md)  
[Session](../commands/session)  

## Propriedades

|  |  |
| --- | --- |
| Número do comando | 1873 |
| Thread-seguro | sim |
