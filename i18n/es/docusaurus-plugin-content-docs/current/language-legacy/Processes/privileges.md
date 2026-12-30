---
id: privileges
title: Privileges
slug: /commands/privileges
displayed_sidebar: docs
---

<!-- REF #_command_.Privileges.Syntax -->**Privileges** : 4D.Privileges<!-- END REF -->
<!-- REF #_command_.Privileges.Params -->
<div class="no-index">

| Parámetro | Tipo |  | Descripción |
| --- | --- | --- | --- |
| Resultado | [4D.Privileges](../../API/PrivilegesClass.md) | &#8592; | Objeto Privileges de la aplicación |
</div>
<!-- END REF -->

<div class="no-index">
<details><summary>Historial</summary>

|Versión|Cambios|
|---|---|
|21 R6|Creado|

</details>
</div>

## Descripción

<!-- REF #_command_.Privileges.Summary -->El comando **Privileges** devuelve el objeto `4D.Privileges` de la aplicación.<!-- END REF -->

Utilice este objeto para definir [privilegios, roles y permisos](../../ORDA/privileges.md) por código, además de los del archivo [`roles.json`](../../ORDA/privileges.md#rolesjson-file), y para leer la definición vigente:

- [`Privileges.setDefinition()`](../../API/PrivilegesClass.md#setdefinition)
- [`Privileges.getDefinition()`](../../API/PrivilegesClass.md#getdefinition)

Existe un único objeto `4D.Privileges` por aplicación: el comando devuelve siempre el mismo objeto, sea cual sea el proceso o la sesión que lo llame. Cuando se llama desde el código de un componente, el objeto gestiona la definición de la aplicación host.

:::note

Las funciones del objeto `4D.Privileges` no pueden llamarse en un cliente 4D remoto (se devuelve un error). Llámelas desde código que se ejecute en 4D Server o en 4D monousuario.

:::

## Ejemplo

Quiere permitir que solo las sesiones que tienen el privilegio "Accounting" lean la dataclass *Invoice*:

```4d
var $definition : Object:={}
$definition.privileges:=[{privilege: "Accounting"; includes: []}]
$definition.permissions:={allowed: [{applyTo: "Invoice"; type: "dataclass"; read: ["Accounting"]}]}

Privileges.setDefinition($definition)
```

## Ver también

[Definir los permisos por código](../../ORDA/privileges.md#defining-permissions-by-code)  
[API Privileges](../../API/PrivilegesClass.md)  
[Session](../commands/session)  

## Propiedades

|  |  |
| --- | --- |
| Número de comando | 1873 |
| Hilo seguro | sí |
