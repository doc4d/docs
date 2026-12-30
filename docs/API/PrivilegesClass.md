---
id: PrivilegesClass
title: Privileges
---


The `4D.Privileges` class allows you to define the [privileges, roles and permissions](../ORDA/privileges.md) of your application by code, in addition to those declared in the [`roles.json`](../ORDA/privileges.md#rolesjson-file) file. It is useful, for example, when access rights are stored in the data and are different at each customer site.

The `4D.Privileges` object of the application is returned by the [`Privileges`](../commands/privileges) command.

For information on how the definition set by code is combined with `roles.json` and applied to sessions, see [Defining permissions by code](../ORDA/privileges.md#defining-permissions-by-code).


<details><summary>History</summary>

|Release|Changes|
|---|---|
|21 R6|Class added|

</details>


### Summary

||
|---|
|[<!-- INCLUDE #PrivilegesClass.getDefinition().Syntax -->](#getdefinition)<br/><!-- INCLUDE #PrivilegesClass.getDefinition().Summary -->|
|[<!-- INCLUDE #PrivilegesClass.setDefinition().Syntax -->](#setdefinition)<br/><!-- INCLUDE #PrivilegesClass.setDefinition().Summary -->|


<!-- REF privileges.getDefinition().Desc -->
## .getDefinition()

<details><summary>History</summary>

|Release|Changes|
|---|---|
|21 R6|Added|

</details>

<!-- REF #PrivilegesClass.getDefinition().Syntax -->**.getDefinition**() : Object<!-- END REF -->


<!-- REF #PrivilegesClass.getDefinition().Params -->
<div class="no-index">

|Parameter|Type||Description|
|---------|--- |:---:|------|
|Result|Object|&#8592;|Privileges, roles and permissions in force|
</div>
<!-- END REF -->

#### Description

The `.getDefinition()` function <!-- REF #PrivilegesClass.getDefinition().Summary -->returns the privileges, roles and permissions in force, from the `roles.json` file and from code<!-- END REF -->.

The returned object has the same structure as the [`roles.json`](../ORDA/privileges.md#rolesjson-file) file:

|Property|Type|Description|
|---|---|---|
|privileges|Collection|Declared privileges|
|roles|Collection|Declared roles|
|permissions.allowed|Collection|Permissions assigned to resources|
|restrictedByDefault|Boolean|Value set in `roles.json`|
|forceLogin|Boolean|Value set in `roles.json`|

The declarations of `roles.json` and of the last successful call to [`.setDefinition()`](#setdefinition) are merged: each privilege, role and resource appears only once. If no definition was set by code, the object only contains the contents of `roles.json`.

The returned object is a copy: modifying it does not change the definition in force.

:::note

The returned object cannot be passed as is to [`.setDefinition()`](#setdefinition), because it contains the `restrictedByDefault` and `forceLogin` properties.

:::

An error is returned if the function is called on a remote 4D client, in a binary database, or if the `roles.json` file is missing or could not be parsed at startup.

#### Example

You want to know which privileges are allowed to read the *Invoice* dataclass:

```4d
var $definition : Object:=Privileges.getDefinition()
var $permission : Object
$permission:=$definition.permissions.allowed.query("applyTo = :1 and type = :2"; "Invoice"; "dataclass").first()

If ($permission#Null)
	var $readers : Collection:=$permission.read
	// for example ["Sales"; "Accounting"] if "Sales" is allowed in roles.json and "Accounting" by code
End if
```

#### See also

[`.setDefinition()`](#setdefinition)

<!-- END REF -->


<!-- REF privileges.setDefinition().Desc -->
## .setDefinition()

<details><summary>History</summary>

|Release|Changes|
|---|---|
|21 R6|Added|

</details>

<!-- REF #PrivilegesClass.setDefinition().Syntax -->**.setDefinition**( *definition* : Object )<!-- END REF -->


<!-- REF #PrivilegesClass.setDefinition().Params -->
<div class="no-index">

|Parameter|Type||Description|
|---------|--- |:---:|------|
|definition|Object|&#8594;|Privileges, roles and permissions to add to those of the `roles.json` file|
</div>
<!-- END REF -->

#### Description

The `.setDefinition()` function <!-- REF #PrivilegesClass.setDefinition().Summary -->defines the privileges, roles and permissions to add to those of the `roles.json` file, and replaces those set by a previous call<!-- END REF -->.

In the *definition* parameter, pass an object containing the following properties. They have the same structure as in the [`roles.json`](../ORDA/privileges.md#rolesjson-file) file and are all optional:

|Property|Type|Description|
|---|---|---|
|privileges|Collection|Privilege objects|
|privileges[].privilege|Text|Privilege name|
|privileges[].includes|Collection|Names of the [included privileges](../ORDA/privileges.md#including-privileges)|
|roles|Collection|Role objects|
|roles[].role|Text|Role name|
|roles[].privileges|Collection|Names of the privileges of the role|
|permissions|Object|Object with an `allowed` property|
|permissions.allowed|Collection|Permission objects|
|permissions.allowed[].applyTo|Text|Name of the [resource](../ORDA/privileges.md#resources)|
|permissions.allowed[].type|Text|Type of the [resource](../ORDA/privileges.md#resources): "datastore", "dataclass", "attribute", "method", "singleton" or "singletonMethod"|
|permissions.allowed[].read, .create, .update, .drop, .execute, .promote|Collection|Names of the privileges allowed for the [action](../ORDA/privileges.md#permission-actions)|

The following rules apply:

- Each call replaces the whole definition set by the previous call. An omitted property counts as empty: pass an empty object (`{}`) to remove all the declarations made by code.
- Within *definition*, several permissions with the same `applyTo` and `type`, or several declarations of the same privilege or role, are added up.
- You can use privileges declared in `roles.json` without declaring them again.
- *definition* is copied: modifying the object after the call has no effect on the definition in force.
- The definition is kept in memory until the application quits. It is not saved: call the function each time the application starts, for example in the [`On Server Startup`](../commands/on-server-startup-database-method) database method.

The function can be called at any time, from any process. Open sessions get the new permissions [from their next request](../ORDA/privileges.md#effect-on-open-sessions).

#### Errors

If *definition* is not valid, the function returns an error and the previous definition stays in force. No part of the invalid definition is applied. The error message gives the name of the faulty element.

|Error message|Cause|
|---|---|
|The definition must be an object.|*definition* is omitted, *Null*, or not an object|
|Unknown property "*property*" in the definition.|The property does not exist in the format described above, for example "privilegs"|
|The property "*property*" must be a *type*.|The property value has a wrong type, for example a text instead of a collection|
|"*property*" can only be set in roles.json.|*definition* contains `restrictedByDefault` or `forceLogin`|
|Unknown permission type "*type*" for "*applyTo*".|The permission `type` is not one of the supported types|
|The resource "*applyTo*" of type "*type*" does not exist.|`applyTo` does not designate an existing resource|
|Unknown action "*action*" in the permission on "*applyTo*".|The permission contains an unknown action, for example "reed"|
|The action "*action*" does not apply to the *type* "*applyTo*".|The [action is not available](../ORDA/privileges.md#permission-actions) for this resource, for example "promote" on a dataclass|
|The privilege "*name*" used in "*entry*" is not declared.|The privilege is not declared in `roles.json` or in *definition*|
|"*name*" is declared both as a privilege and as a role.|The same name is used for a privilege and for a role, in `roles.json` and/or in *definition*|
|"WebAdmin" is a reserved name and cannot be declared.|*definition* declares "WebAdmin" as a privilege or a role. You can use "WebAdmin" in permissions, roles and included privileges without declaring it|

An error is also returned if the function is called on a remote 4D client, in a binary database, or if the `roles.json` file is missing or could not be parsed at startup.


#### Example 1

You want to declare two privileges and a role, and to give them permissions on the *Invoice* dataclass:

```4d
var $definition : Object:={}

$definition.privileges:=[\
	{privilege: "Sales"; includes: []}; \
	{privilege: "Accounting"; includes: ["Sales"]}]

$definition.roles:=[{role: "Accountant"; privileges: ["Accounting"]}]

$definition.permissions:={allowed: [\
	{applyTo: "Invoice"; type: "dataclass"; read: ["Sales"]; update: ["Accounting"]}]}

Privileges.setDefinition($definition)
```

#### Example 2

User groups are created at the customer site and stored in the *UserGroup* dataclass. Their rights are stored in an object field, for example `{list: [{dataclass: "Invoice"; action: "read"}]}`. You want to build the definition from this data at startup, and each time a group is modified:

```4d
var $definition : Object:={privileges: []; permissions: {allowed: []}}
var $group : cs.UserGroupEntity
var $right; $permission : Object

For each ($group; ds.UserGroup.all())
	$definition.privileges.push({privilege: $group.name; includes: []})
	For each ($right; $group.rights.list)
		$permission:={applyTo: $right.dataclass; type: "dataclass"}
		$permission[$right.action]:=[$group.name]
		$definition.permissions.allowed.push($permission) // permissions on the same dataclass are added up
	End for each
End for each

Privileges.setDefinition($definition)
```

#### Example 3

You want to handle the error returned when the definition is not valid:

```4d
var $definition : Object:={privileges: [{privilege: "Sales"; includes: []}]}
$definition.permissions:={allowed: [{applyTo: "Invoice"; type: "dataclass"; reed: ["Sales"]}]}

Try
	Privileges.setDefinition($definition)
Catch
	var $errors : Collection:=Last errors
	// $errors[0].message is: Unknown action "reed" in the permission on "Invoice".
	// the previous definition is still in force
End try
```

#### Example 4

You want to remove all the declarations made by code, so that only `roles.json` applies:

```4d
Privileges.setDefinition({})
```

#### See also

[`.getDefinition()`](#getdefinition)<br/>
[`Session.setPrivileges()`](SessionClass.md#setprivileges)

<!-- END REF -->
