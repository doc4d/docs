---
id: privileges
title: Privileges
slug: /commands/privileges
displayed_sidebar: docs
---

<!-- REF #_command_.Privileges.Syntax -->**Privileges** : 4D.Privileges<!-- END REF -->
<!-- REF #_command_.Privileges.Params -->
<div class="no-index">

| Parameter | Type |  | Description |
| --- | --- | --- | --- |
| Function result | [4D.Privileges](../../API/PrivilegesClass.md) | &#8592; | Privileges object of the application |
</div>
<!-- END REF -->

<div class="no-index">
<details><summary>History</summary>

|Release|Changes|
|---|---|
|21 R6|Created|

</details>
</div>

## Description

<!-- REF #_command_.Privileges.Summary -->The **Privileges** command returns the `4D.Privileges` object of the application.<!-- END REF -->

Use this object to define [privileges, roles and permissions](../../ORDA/privileges.md) by code, in addition to those of the [`roles.json`](../../ORDA/privileges.md#rolesjson-file) file, and to read the definition in force:

- [`Privileges.setDefinition()`](../../API/PrivilegesClass.md#setdefinition)
- [`Privileges.getDefinition()`](../../API/PrivilegesClass.md#getdefinition)

There is a single `4D.Privileges` object per application: the command always returns the same object, whatever the calling process or session. When it is called from the code of a component, the object handles the definition of the host application.

:::note

The functions of the `4D.Privileges` object cannot be called on a remote 4D client (an error is returned). Call them from code running on 4D Server or on 4D single-user.

:::

## Example

You want to allow only the sessions that have the "Accounting" privilege to read the *Invoice* dataclass:

```4d
var $definition : Object:={}
$definition.privileges:=[{privilege: "Accounting"; includes: []}]
$definition.permissions:={allowed: [{applyTo: "Invoice"; type: "dataclass"; read: ["Accounting"]}]}

Privileges.setDefinition($definition)
```

## See also

[Defining permissions by code](../../ORDA/privileges.md#defining-permissions-by-code)  
[Privileges API](../../API/PrivilegesClass.md)  
[Session](../commands/session)  

## Properties

|  |  |
| --- | --- |
| Command number | 1873 |
| Thread safe | yes |
