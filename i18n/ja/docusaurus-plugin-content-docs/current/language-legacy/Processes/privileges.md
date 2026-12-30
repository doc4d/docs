---
id: privileges
title: Privileges
slug: /commands/privileges
displayed_sidebar: docs
---

<!-- REF #_command_.Privileges.Syntax -->**Privileges** : 4D.Privileges<!-- END REF -->
<!-- REF #_command_.Privileges.Params -->
<div class="no-index">

| 引数 | 型 |  | 説明 |
| --- | --- | --- | --- |
| 戻り値 | [4D.Privileges](../../API/PrivilegesClass.md) | &#8592; | アプリケーションの Privileges オブジェクト |
</div>
<!-- END REF -->

<div class="no-index">
<details><summary>履歴</summary>

|リリース|内容|
|---|---|
|21 R6|初出|

</details>
</div>

## 説明

<!-- REF #_command_.Privileges.Summary -->**Privileges** コマンドは、アプリケーションの `4D.Privileges` オブジェクトを返します。<!-- END REF -->

このオブジェクトを使用すると、[`roles.json`](../../ORDA/privileges.md#rolesjson-file) ファイルで定義されているものに加えて、[権限、ロール、パーミッション](../../ORDA/privileges.md) をコードで定義したり、現在有効な定義を読み取ったりすることができます:

- [`Privileges.setDefinition()`](../../API/PrivilegesClass.md#setdefinition)
- [`Privileges.getDefinition()`](../../API/PrivilegesClass.md#getdefinition)

`4D.Privileges` オブジェクトは、アプリケーションごとに 1つだけ存在します。呼び出し元のプロセスやセッションに関わらず、このコマンドは常に同じオブジェクトを返します。コンポーネントのコードから呼び出された場合、このオブジェクトはホストアプリケーションの定義を扱います。

:::note

`4D.Privileges` オブジェクトの関数は、リモート4D クライアントでは呼び出せません (エラーが返されます)。これらの関数は、4D Server またはシングルユーザー版 4D 上で実行されるコードから呼び出してください。

:::

## 例題

"Accounting" 権限を持つセッションにのみ、*Invoice* データクラスの読み取りを許可したい場合:

```4d
var $definition : Object:={}
$definition.privileges:=[{privilege: "Accounting"; includes: []}]
$definition.permissions:={allowed: [{applyTo: "Invoice"; type: "dataclass"; read: ["Accounting"]}]}

Privileges.setDefinition($definition)
```

## 参照

[コードによるパーミッションの定義](../../ORDA/privileges.md#defining-permissions-by-code)  
[Privileges API](../../API/PrivilegesClass.md)  
[Session](../commands/session)  

## プロパティ

|  |  |
| --- | --- |
| コマンド番号 | 1873 |
| スレッドセーフ | ◯ |
