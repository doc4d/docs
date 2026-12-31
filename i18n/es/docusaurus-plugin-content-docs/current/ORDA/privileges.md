---
id: privileges
title: Roles y privilegios
---

La arquitectura de seguridad ORDA controla el acceso a los recursos del proyecto para las sesiones web y REST. Le permite conceder permisos específicos sobre recursos tales como el datastore, las bases de datos, los atributos y las funciones.

## Generalidades

El modelo de seguridad combina **privileges**, **actions** (como `read` y `create`), y **resources**.

Asigne privilegios a una **session** utilizando [`Session.setPrivileges()`](../API/SessionClass.md#setprivileges).

Cada solicitud se verifica con los permisos definidos en el archivo `roles.json` del proyecto. Una acción no autorizada genera un error de privilegios. Los atributos sin permiso de lectura se omiten en la respuesta.

![schema](../assets/en/ORDA/privileges-schema.png)

:::tip Entradas de blog relacionadas

[Filtre el acceso a sus datos con un sistema completo de permisos\*\*](https://blog.4d.com/filter-access-to-your-data-with-a-complete-system-of-permissions/)

:::

:::info

Los permisos controlan el acceso a los objetos o funciones del almacén de datos. Si desea filtrar los datos leídos según algún criterio, puede considerar [restringir las selecciones de entidades](entities.md#restricting-entity-selections) que puede ser más apropiado en este caso.

:::

## Alcance

Los permisos se aplican a **las sesiones web y REST**: [solicitudes REST](../REST/gettingStarted.md), incluidas las [páginas Qodly](https://developer.4d.com/qodly/4DQodlyPro/pageLoaders/pageLoaderOverview), las sesiones [`Open datastore`](../commands/open-datastore) y **el código 4D ejecutado en un proceso web**. Esto incluye [las funciones expuestas](./ordaClasses.md), [los gestores de solicitudes HTTP](../WebServer/http-request-handler.md), el [método base On Web Connection](../commands/on-web-connection-database-method) y cualquier código al que estos hagan referencia. Por ejemplo, una llamada a una función permitida seguirá fallando si la función lee una clase de datos para la que la sesión no tiene permiso de lectura.

:::info Excepción

El permiso **execute** de un [singleton compartido](../Concepts/classes.md#shared-singleton) o una [función singleton](../Concepts/classes.md#singleton-classes) solo se verifica cuando la función se [invoca a través de REST](../REST/$singleton.md). Cuando el código 4D se ejecuta en una sesión web lo llama directamente (`cs.MySingleton.me.myFunction()`), no se comprueba ningún permiso, a diferencia de las funciones de dataclass, entidades, selección de entidades y de datastores que se verifican en ambos casos.

:::

Los permisos nunca se aplican al [código de sesión de escritorio](../Desktop/sessions.md) (autónomo, cliente/servidor, procedimientos almacenados) ni a [tool4d](../Admin/cli.md#tool4d).

:::warning

Cuando una entrada de permiso hace referencia a un [privilegio](#privileges-and-roles) no declarado, 4D registra un error e ignora la entrada. En este caso, el permiso se ignora. Si el [modo restringido por defecto](#restriction-modes) no está habilitado, el recurso es accesible a las sesiones `guest`.

:::

## Recursos

4D verifica los permisos de la sesión cada vez que se accede a un recurso. Los siguientes recursos pueden tener permisos específicos:

| Recurso                                                                                                                                                                           | `applyTo`                 | `tipo`            |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- | ----------------- |
| [Datastore](./dsMapping.md#datastore)                                                                                                                                             | `ds`                      | `datastore`       |
| [Función datastore class](./ordaClasses.md#datastore-class)                                                                                                                       | `ds.<function>`           | `method`          |
| [Dataclass](./dsMapping.md#dataclass)                                                                                                                                             | `<Dataclass>`             | `dataclass`       |
| [Atributo](./dsMapping.md#attribute) (incluidos [atributos calculados](./ordaClasses.md#computed-attributes-1) y [alias](./ordaClasses.md#alias-attributes-1)) | `<Dataclass>.<attribute>` | `atributo`        |
| [Función de dataclass, entity selection o entidad](./ordaClasses.md)                                                                                                              | `<Dataclass>.<function>`  | `method`          |
| [Singleton compartido](../Concepts/classes.md#shared-singleton) (todas sus funciones expuestas)                                                                | `<Singleton>`             | `singleton`       |
| [Función singleton](../Concepts/classes.md#singleton-classes)                                                                                                                     | `<Singleton>.<function>`  | `singletonMethod` |

Utilice los valores `applyTo` y `type` que se muestran en la tabla a la hora de definir los permisos en [`roles.json`](#rolesjson-file).

:::note Asignación de permisos a las funciones de la clase ORDA

En `roles.json`, identifique una función de clase ORDA en `applyTo` con esta sintaxis:

```json
<DataclassName>.<functionName>
```

Por ejemplo, si desea aplicar un permiso a la siguiente función:

```4d
// cs.CityEntity class
Class extends Entity
  Function getPopulation() : Integer
   ...
```

Utilice este valor:

```json
"applyTo":"City.getPopulation"
```

Dado que los permisos identifican las funciones por dataclass y nombre de función, no es posible asignar privilegios diferentes a funciones con el mismo nombre que pertenezcan a clases ORDA distintas (entidad, entity selection, dataclass). En su lugar, déles nombres distintos. Por ejemplo, asigne a las funciones los nombres `dropEntity()` y `dropSelection()` en `cs.CityEntity` y `cs.CitySelection`, respectivamente:

```json
	"permissions": {
		"allowed": [
			{
				"applyTo": "City.dropEntity",
				"type": "method",
				"execute": [
					"cityAdmin"
				],
				"promote": [
					"name"
				]
			},
			{
				"applyTo": "City.dropSelection",
				"type": "method",
				"promote": [
					"name"
				]
			}
		]
	}
}
```

:::

## Permisos

Un **permiso** permite realizar una acción sobre un recurso; por ejemplo, ejecutar `ds.myTable.myFunction()`. Los permisos se definen en [`roles.json`](#rolesjson-file) y se conceden a uno o varios [privilegios](#privileges-and-roles).

Si no se ha definido ningún permiso para un recurso, el acceso depende del [modo de restricción](#restriction-modes) del proyecto.

### Acciones de autorización

Las acciones disponibles dependen del recurso:

| Acción                                                 | Datastore                                                                                                            | Dataclass                                                                                                                                       | Atributo                                                                                                                                      | Function                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **create**                                             | Crear entidades en cualquier dataclass                                                                               | Crear entidades en este dataclass                                                                                                               | Crea una entidad con un valor distinto del predeterminado para este atributo (se ignora en el caso de los atributos alias) | n/a                                                                                                                                                                                                                                                                                                                                                                        |
| **read**                                               | Leer atributos en cualquier dataclass                                                                                | Leer atributos en esta clase de datos                                                                                                           | Lee el contenido de este atributo                                                                                                             | n/a                                                                                                                                                                                                                                                                                                                                                                        |
| **update**                                             | Actualizar atributos en cualquier clase de datos                                                                     | Actualiza los atributos de esta clase de datos                                                                                                  | Actualiza el contenido de este atributo (se ignora en el caso de los atributos alias)                                      | n/a                                                                                                                                                                                                                                                                                                                                                                        |
| **drop** ("Delete" en Qodly Studio) | Borrar datos en cualquier clase de datos                                                                             | Borrar los datos de esta clase de datos                                                                                                         | Eliminar un valor distinto de nulo para este atributo (excepto alias y atributos calculados)                               | n/a                                                                                                                                                                                                                                                                                                                                                                        |
| **execute**                                            | Ejecutar toda función en el proyecto (datastore, dataclass, entity selection, entidad, singleton) | Ejecuta cualquier función en la dataclass; las funciones de dataclass, de entidades y de entity selection se tratan como funciones de dataclass | n/a                                                                                                                                           | Ejecutar esta función                                                                                                                                                                                                                                                                                                                                                      |
| **promote**                                            | n/a                                                                                                                  | n/a                                                                                                                                             | n/a                                                                                                                                           | Añadir temporalmente un privilegio mientras dure la llamada a la función. Solo el proceso que ejecuta la función la recibe, no toda la sesión. Utilice [`promote()`](../API/SessionClass.md#promote) y [`demote()`](../API/SessionClass.md#demote) para definir o eliminar esta acción de dinámicamente en un proceso web. |

### Reglas de permisos

- **update** y **drop** requieren **read** sobre el recurso; **create** no lo requiere.
- Una función puede ser **promoted** con múltiples privilegios. Durante la ejecución, recibe los permisos combinados de todos esos privilegios; no existe un orden de prioridad.
- Un [atributo alias](./ordaClasses.md#alias-attributes-1) se puede leer si la sesión tiene permiso para leer el alias, aunque no pueda leer los atributos a los que resuelve el alias.
- Se puede acceder a un [atributo calculado](./ordaClasses.md#computed-attributes-1) incluso si sus atributos subyacentes no tienen permisos.
- En [modo de inicio de sesión forzado](../REST/authUsers.md#force-login-mode) de REST, los usuarios invitados siempre pueden ejecutar [`authentify()`](../REST/authUsers.md#function-authentify), independientemente de la configuración de permisos.

### Permisos heredados

Las acciones de permisos se heredan según las siguientes reglas:

1. Permisos descienden **datastore → dataclass → atributo / función** y **datastore → singleton → función singleton**.
2. La resolución es **por acción**. Definir `read` en un dataclass no cambia cómo `create`, `update`, `drop` o `execute` son resueltos para ella.
3. **La dataclass sustituye al datastore**. Un permiso definido en un dataclass para una acción reemplaza la autorización del datastore para esa acción. Los privilegios concedidos a la acción únicamente en el datastore se pierden en esa dataclass.
4. **La función reemplaza la dataclass**. Un permiso `execute` definido en una función reemplaza el permiso `execute` para esta función en la dataclass (y el datastore). Las funciones de entidad y de selección de entidades siguen la misma regla que las funciones de dataclass.
5. **El singleton reeemplaza al datastore**, **la función singleton reeemplaza al singleton**.
6. **La función Datastore reemplaza al datastore**.
7. **Una función hereda lo que no define**. En todos los niveles, una acción que el permiso de una función no muestra es heredada de su dataclass o singleton, luego del datastore. Por ejemplo, un permiso de función singleton que solo define a `promote` mantiene el permiso `execute` de su singleton. Un permiso `promote` nunca otorga `execute`: para permitir que un privilegio llame a una función promocionada, listela en el permiso `execute` de la función.
8. **El atributo se suma a su padre**. Para actuar sobre un atributo que tiene su propio permiso, una sesión necesita un privilegio otorgado por el permiso de atributo **y** un privilegio concedido a la acción en el dataclass (directamente o a través del datastore).
9. Una acción otorgada a **sin privilegios** (por ejemplo, `"read": []`) es "no definida", así que el permiso en el nivel anterior se aplica. No significa "ninguno". Para negar la acción, utilice [modo restringido](#restriction-modes) sin definir ese permiso, o concederlo a un privilegio que no recibe ninguna sesión.

Los permisos solo conceden acceso; no hay denegación explícita. Por lo tanto, un permiso de clase de datos o de función puede restringir un permiso más amplio del datastore al sustituirlo. Un permiso de atributo es aditivo: solo concede acceso a ese atributo cuando la sesión también tiene la acción en su dataclass.

:::tip Práctica recomendada

- Asigna el acceso a las sesiones mediante **roles** con `Session.setPrivileges({roles: [...]})`. Define los roles en función de los perfiles de negocio; los privilegios son los componentes básicos reutilizables. [Qodly Studio](https://developer.4d.com/qodly/4DQodlyPro/roles/overview) muestra los permisos efectivos por rol.
- Si un rol de administración necesita acceso completo, incluye en él todos los privilegios excepto el privilegio de bloqueo, en caso de que se utilice. Añada cada nuevo privilegio a ese rol: un permiso a nivel de clase de datos puede sustituir a un permiso más amplio a nivel de almacén de datos.
- Revise el efecto que tienen los cambios en los privilegios en cada rol. En Qodly Studio, la **Revisión detallada de permisos** muestra el acceso efectivo de un rol; un rol sin privilegios puede ayudarle a revisar el acceso exclusivo para invitados.

:::

## Privilegios y roles

Un **privilegio** permite realizar acciones sobre los recursos. Un **rol** agrupa los privilegios en un perfil empresarial que un administrador puede asignar a una sesión.

Por ejemplo, `manageInvoices` podría ser un privilegio y `secretary` un rol que lo incluya y otros privilegios. Asigne roles a sesiones con [`Session.setPrivileges({roles: [...]})`](../API/SessionClass.md#setprivileges); el rol otorga todos sus privilegios.

Los privilegios pueden concederse para múltiples combinaciones de acciones y recursos, y una acción puede asignarse a varios privilegios.

Define los privilegios y los roles en [`roles.json`](#rolesjson-file) y, a continuación, asigna los roles a las sesiones mediante `Session.setPrivileges()`.

### Privilegios incluidos

Un privilegio puede incluir otros privilegios mediante la propiedad `includes` del archivo `roles.json`. La inclusión es transitiva y unidireccional: si A incluye a B y B incluye a C, A recibe los permisos de B y C.

[`Session.getPrivileges()`](../API/SessionClass.md#getprivileges) devuelve la colección ampliada (por ejemplo, A, B y C) sin garantizar ningún orden concreto. Declare un privilegio incluido antes que el privilegio que lo incluye; de lo contrario, 4D descartará la inclusión y registrará un error.

### Ejemplo

Esta función de autenticación asigna el rol del usuario a la sesión:

```4d

exposed Function authenticate($identifier : Text; $password : Text)->$result : Text

    var $user : cs.UsersEntity

    Session.clearPrivileges()

    $result:="You are authenticated as Guest"

    $user:=ds.Users.query("identifier = :1"; $identifier).first()

    If ($user#Null)
        If (Verify password hash($password; $user.password))
            Session.setPrivileges(New object("roles"; $user.role))
            $result:="Your are authenticated as "+$user.role
        End if
    End if


```

## Privilegio `guest`

`guest` está integrado automáticamente; declarar un privilegio llamado `Guest` es un error ("privilegio ya definido"). Las sesiones sin privilegios (`Session.isGuest() = True`) reciben los permisos otorgados a `guest`.

Los permisos otorgados a `guest` están disponibles para cada sesión, independientemente de sus otros privilegios. No otorgue acceso a `guest` que debería ser retenido de otras sesiones, ni tenga en cuenta sus permisos al restringir el acceso a nivel de base de datos.

## Archivo `roles.json`

Los parámetros de seguridad web del proyecto se define en `roles.json`:

| Propiedad                       | Tipo                               | Requerido | Descripción                                                                                                                                                          |
| ------------------------------- | ---------------------------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `privileges`                    | Colección de objetos privilegiados | Sí        | Privilegios definidos. Cada objeto tiene un nombre de `privilegio` y puede tener una colección `includes` de nombres de privilegios. |
| `roles`                         | Colección de objetos roles         | No        | Roles definidos. Cada objeto tiene un nombre de rol y una colección de nombres de privilegios.                                       |
| `permissions.allowed`           | Colección de objetos permission    | Sí        | Permisos asignados a los recursos.                                                                                                                   |
| `permissions.allowed[].applyTo` | Text                               | Sí        | Nombre del [recurso](#resources) objetivo.                                                                                                           |
| `permissions.allowed[].type`    | Text                               | Sí        | Tipo de [recurso](#resources):  `datastore`, `dataclass`, `attribute`, `method`, `singletonMethod`, o `singleton`.                   |
| `permissions.allowed[].read`    | Colección de cadenas               | No        | Los privilegios permiten el acceso de lectura.                                                                                                       |
| `permissions.allowed[].create`  | Colección de cadenas               | No        | Privilegios otorgados permiten el acceso en creación.                                                                                                |
| `permissions.allowed[].update`  | Colección de cadenas               | No        | Privilegios otorgados permiten el acceso en modificación.                                                                                            |
| `permissions.allowed[].drop`    | Colección de cadenas               | No        | Privilegios otorgados permiten el acceso en eliminación.                                                                                             |
| `permissions.allowed[].execute` | Colección de cadenas               | No        | Privilegios otorgados permiten la ejecución.                                                                                                         |
| `permissions.allowed[].promote` | Colección de cadenas               | No        | Privilegios concedidos temporalmente durante la ejecución de una función.                                                                            |
| `restrictedByDefault`           | Boolean                            | No        | Si `true`, se niega el acceso a recursos sin permisos explícitos.                                                                                    |
| `forceLogin`                    | Boolean                            | No        | Si es `true`, activa el modo [forzar inicio de sesión](../REST/authUsers.md#force-login-mode).                                                       |

:::note Notas

- El nombre del privilegio `WebAdmin` está reservado para la aplicación; no lo utilice para privilegios personalizados.
- Los nombres de los privilegios y de los roles no distinguen entre mayúsculas y minúsculas. Los nombres desconocidos que se pasan a [`.setPrivileges()`](../API/SessionClass.md#setprivileges) se ignoran.
- Qodly Studio puede añadir una propiedad opcional `id` a los privilegios y roles para conservar las referencias cuando se les cambia el nombre.
- Las entradas múltiples con el mismo `applyTo` no se fusionan: prevalece la última entrada sin que se produzca ningún error. Define solo una entrada por recurso.
- Una entrada de recurso que no otorga ninguna acción no tiene ningún efecto.

:::

:::warning

Cuando una entrada de permiso hace referencia a un [privilegio](#privileges-and-roles) no declarado, 4D registra un error e ignora la entrada. En este caso, el permiso se ignora. Si el [modo restringido por defecto](#restriction-modes) no está habilitado, el recurso es accesible a las sesiones `guest`.

:::

### Ubicación y contenido por defecto

Los nuevos proyectos generan el archivo `roles.json` en:

```
<project folder>/Project/Sources/ 
```

Vea la sección [Architecture](../Project/architecture.md#sources) para más detalles.

Contenido predeterminado:

```json title="/Project/Sources/roles.json"

{
  "privileges": [
  ],
  "roles": [
  ],
  "permissions": {
    "allowed": [
      {
        "applyTo": "ds",
        "type": "datastore",
        "read": [],
        "create": [],
        "update": [],
        "drop": [],
        "execute": [],
        "promote": []
      }
    ]
  },
  "restrictedByDefault": false,
  "forceLogin": false
}
```

:::note Compatibilidad

En las versiones anteriores a la 4D 20 R6, el archivo `roles.json` no se creaba de forma predeterminada. En 4D 20 R6 y posteriores, abriendo un proyecto existente sin un archivo `roles.json` o `"forceLogin": true` activa el botón **Activar la autenticación REST a través de la función ds.authentify()** disponible en la [página Funcionalidades web del cuadro de diálogo de las Propiedades](../settings/web.md#access). Este botón actualiza la configuración de seguridad; es posible que tenga que modificar su código. Ver [esta entrada del blog](https://blog.4d.com/force-login-becomes-default-for-all-rest-auth/).

:::

:::note Qodly Studio

En Qodly Studio for 4D, el modo de conexión se puede definir utilizando la opción [**Forzar inicio de sesión**](https://developer.4d.com/qodly/4DQodlyPro/force-login) en el panel Roles y privilegios.

:::

## Modos de restricción

`restrictedByDefault` determina el acceso a un [recurso](#resources) cuando no se ha definido ningún [permiso específico](#permissions):

- **Modo sin restricciones** (`restrictedByDefault: false`): todos los recursos que no tengan permisos definidos son accesibles para todas las solicitudes.
- **Modo restringido** (`restrictedByDefault: true`): se bloquean los recursos que no tengan permisos definidos. El acceso se concede de forma explícita, y siguen aplicándose las [normas de herencia de permisos](#inherited-permissions).

:::note Compatibilidad

- Los nuevos proyectos definen `restrictedByDefault` en `false` de forma predeterminada; consulte [las configuraciones recomendadas](#recommended-configuration).
- Para los proyectos convertidos desde versiones anteriores, permitiendo el acceso a Qodly Studio a través del [diálogo de configuración en un clic](https://developer.4d.com/qodly/4DQodlyPro/gettingStarted#one-click-configuration) añade `restrictedByDefault: true` a `roles.json`.

:::

### Estrategias de restricción

#### Lock everything and open gradually

Choose either restricted mode or a lock privilege to close access by default:

|                              | Modo restringido                                                                                                                                                                                                                                                          | Privilegio de bloqueo                                                                                                                              |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configuración                | `"restrictedByDefault": true` (Qodly Studio: **Restrict Access By Default**)                                                                                                                                                           | `"restrictedByDefault": false`, with every action on `ds` granted to a privilege that no session receives (for example, `none`) |
| Lo que está cerrado          | Every resource without a permission                                                                                                                                                                                                                                       | Every resource that inherits datastore permissions                                                                                                 |
| Cómo abrir                   | Grant permissions on the datastore, dataclasses, attributes, and functions                                                                                                                                                                                                | Grant permissions on dataclasses and functions to replace the lock                                                                                 |
| If 4D drops an invalid entry | El recurso permanece cerrado                                                                                                                                                                                                                                              | The resource falls back to the lock and stays closed                                                                                               |
| Importante                   | Explicitly grant access to public resources, usually to `guest`, including the login function unless [force login](../REST/authUsers.md#force-login-mode) is used, and [HTTP request handlers](../WebServer/http-request-handler.md) called before login. | Never assign the lock privilege to a role, including the administration role.                                                      |

Both approaches close access by default and follow the same inheritance and replacement rules. A lock privilege makes the lock visible in the editor; restricted mode requires no extra privilege.

#### Open everything, restrict gradually

Set unrestricted mode (`"restrictedByDefault": false`), grant `guest` read access to `ds`, then restrict sensitive dataclasses with dataclass-level permissions.

Remember that [guest](#guest-privilege) permissions apply to every session. Without a lock privilege, an invalid entry dropped by 4D leaves the resource open in unrestricted mode.

#### Configuración recomendada {#recommended-configuration}

Use these settings as a starting point:

- **Development**: Set both properties to `false` for easier access while developing and debugging. Apply restrictions gradually as needed.
- **Production**: Set `restrictedByDefault` and [`forceLogin`](../REST/authUsers.md#force-login-mode) to `true` so that users must authenticate and resource access must be explicitly granted.

## Errores de permisos

### Archivo `Roles_Errors.json`

4D parses `roles.json` at startup. Restart the application for changes to take effect.

If parsing fails, 4D writes the errors to `Roles_Errors.json` in the project's [`Logs` folder](../Project/architecture.md#logs). It deletes this file after `roles.json` is corrected.

Check at startup, especially in production, whether `Roles_Errors.json` exists. Its presence indicates a parsing error, and permissions may not be enforced as intended. Puede escribir, por ejemplo:

```4d title="/Sources/DatabaseMethods/onStartup.4dm"
If (Not(File("/LOGS/"+"Roles_Errors.json").exists))
...
Else // you can prevent the project to open
 ALERT("The roles.json file is malformed or contains inconsistencies, the application will quit.")
 QUIT 4D
End if
```

Los errores de permisos se muestran de la siguiente manera:

| Ruta                                   | read / create / update / drop refused                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | ejecución denegada                                                                                                                            |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| REST                                   | HTTP 401 con mensaje                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | **HTTP 500** with message (singleton: "Bad permission...") |
| Código (sesión web) | Read: error 1557 (dataclass) or 1607 (attribute). Create: error 1608 when assigning an attribute to a new entity if create is restricted by a permission; in restricted mode without permission, `save()` returns `success: false` and `statusText: "Permission Error"`. Update/drop: error 1557 when loading the entity (both require read). | Error 1561                                                                                                                                    |

## Ejemplo

This example grants a broad set of permissions through a `manager` privilege, while the `payroll` privilege grants read access to the sensitive `Salaries` dataclass.

```json title="roles.json"
{
  "forceLogin": true,
  "restrictedByDefault": true,
  "privileges": [
    {"privilege": "payroll", "includes": []},
    {"privilege": "manager", "includes": []}
  ],
  "roles": [
    {"role": "administrator", "privileges": ["manager", "payroll"]}
  ],
  "permissions": {
    "allowed": [
      {
        "applyTo": "ds",
        "type": "datastore",
        "read": ["manager"],
        "create": ["manager"],
        "update": ["manager"],
        "drop": ["manager"],
        "execute": ["manager"]
      },
      {
        "applyTo": "Salaries",
        "type": "dataclass",
        "read": ["payroll"]
      }
    ]
  }
}

```

Estas son las reglas resultantes:

| Session                | Leer los salarios                                                                             | Crear salarios                                                                     | Actualizar/eliminar salarios                       | Leer otras clases de datos |
| ---------------------- | --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | -------------------------------------------------- | -------------------------- |
| `manager`              | Refused (the `Salaries` read permission replaces the datastore permission) | Allowed (inherited from the datastore)                          | Rechazado (se requiere lectura) | Permitido                  |
| `payroll`              | Permitido                                                                                     | Refused (the datastore permission is granted only to `manager`) | Rechazado                                          | Rechazado                  |
| rol de `administrador` | Permitido                                                                                     | Permitido                                                                          | Permitido                                          | Permitido                  |

The `Salaries` read permission replaces the datastore read permission, so `manager` alone cannot read that dataclass. The `administrator` role receives the combined permissions of `manager` and `payroll`.
