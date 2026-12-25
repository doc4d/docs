---
id: cs-get-started
title: Comencemos
slug: /Desktop/clent-server-getting-started
---

Este tutorial explica de forma rápida cómo crear y utilizar una aplicación de escritorio de tipo cliente/servidor con 4D Server, utilizando:

- la [**arquitectura proyecto**](../Project/architecture.md) (`.4DProject`);
- la [tecnología **ORDA**](../ORDA/overview.md) (`ds`, clases de datos, entidades, selecciones de entidades, clases del modelo de datos) para acceder a los datos;
- formularios con un [**list box**](../FormObjects/listbox_overview.md) vinculado a la selección de una entidad.

Usted creará un proyecto de servidor directamente desde el servidor 4D, conectarse a él, definir una tabla, introducir y consultar datos con ORDA, crear un menú y un formulario, luego trabajar con varios usuarios y ver cómo el servidor 4D maneja el acceso simultáneo.

## Verificación de la instalación

Necesita al menos:

- una máquina con **4D Server**, **4D** y un navegador web instalados;
- una segunda máquina con **4D** instalado y TCP/IP configurado (opcional para la mayor parte del tutorial, pero imprescindible para la sección "Trabajar simultáneamente con varios clientes 4D").
- una licencia desarrollador 4D para poder abrir una estructura 4D.

## Crear un proyecto en blanco en el servidor

> Su licencia 4D Server debe estar activada. Para utilizar 4D en modo remoto no es necesaria una licencia en el equipo cliente: las licencias se gestionan en el equipo 4D Server.

1. Lance **4D Server**. La primera vez que se inicia el programa, aparece el cuadro de diálogo de activación. A continuación, cada vez que se inicia la aplicación, aparece una ventana en blanco ([configurable en las Preferencias de la aplicación](../Preferences/general.md#at-startup)).
2. En 4D Server seleccione **Archivo > Nuevo > Proyecto...** Aparece un cuadro de diálogo estándar para guardar.
3. Elija una ubicación, tipo **Employees** como nombre y haga clic en **Save**.

El servidor 4D crea la carpeta del proyecto en la ubicación seleccionada, que contiene en particular:

```
Employees/
├── Project/
│   ├── Employees.4DProject
│   └── Sources/            (catalog.4DCatalog, settings, Methods, Classes, Forms...)
├── Data/
└── Logs/
```

La [ventana de administración de 4D Server](../ServerWindow/monitor.md) luego aparece en la página **Monitor** que muestra información dinámica sobre el servidor. Las páginas **Sessions** y **Sessions** indican, respectivamente, el número de usuarios conectados (cero por el momento) y los procesos que se están ejecutando actualmente; son creados por el motor y los servidores integrados (aplicación, HTTP, SOAP, SQL).

El proyecto ya está disponible para conexiones 4D remotas. Las conexiones HTTP/REST no están activadas de forma predeterminada.

## Conectando al proyecto servidor con un cliente 4D

Un cliente 4D puede acceder a un proyecto abierto por 4D Server de tres maneras:

| Modo                                        | Utilización                                                      | Acceso a los archivos del proyecto                                                                            |
| ------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **4D en el mismo equipo que 4D Server**     | Este tutorial, desarrollo en solitario en contexto de despliegue | Lectura/escritura (el modo de desarrollo se activa automáticamente)                                           |
| **4D remoto, estándar**                     | Pruebas de aplicaciones                                          | Solo lectura (recibe la versión `.4dz` del proyecto)                                                          |
| **4D remoto con "Activar modo desarrollo"** | Desarrollo del equipo                                            | Lectura/escritura; la carpeta del proyecto debe estar compartida en la red y ser accesible desde los clientes |

Para este tutorial, **conecte 4D en la misma máquina que el servidor**:

1. Inicie la aplicación **4D** instalada en la misma máquina que 4D Server.
2. En el cuadro de diálogo del Asistente de Bienvenida, haga clic en **Conectar a 4D Server**, o elija **Archivo > Abrir > Proyecto remoto...**.
3. Abra la pestaña **Disponible**: el proyecto **Employees** debe aparecer. Selecciónelo y haga clic en **OK**.

El proyecto se abre en modo Diseño. Dado que [4D y 4D Server se ejecutan en el mismo equipo](./cs-connect.md#using-4d-and-4d-server-on-the-same-machine), puede modificar los archivos del proyecto.

### Actividad del servidor

En la ventana de administración de 4D Server, el número de usuarios conectados es ahora uno (1) y aparecen nuevos procesos (el proceso principal y el proceso de diseño). Puede filtrar la lista con los botones **Procesos usuarios**, **Procesos 4D** y **Procesos de reserva**, así como con el área de filtrado.

### Guardar y volver a cargar

Cada vez que se ejecuta la opción **Guardar todo** en el entorno de diseño (desde el menú **Archivo** o de forma implícita al pasar al modo Aplicación), 4D Server **vuelve a cargar** de forma sincrónica los archivos del proyecto. Las demás máquinas 4D remotas conectadas deben desconectarse y volver a conectarse para obtener la versión actualizada.

## Definición de la estructura

1. En el cliente 4D, seleccione **Diseño > Estructura**. La ventana Estructura está vacía.
2. Crear una tabla: haga clic en el botón **+** de la ventana Estructura y seleccione **Tabla**, o bien haga clic derecho y seleccione **Añadir tabla**.
3. Cámbiele el nombre por **Employee**.
4. Añada los siguientes campos:

    | Campo        | Tipo |
    | ------------ | ---- |
    | `LastName`   | Text |
    | `FirstName`  | Text |
    | `Salary`     | Real |
    | `Department` | Text |

> **Nombrado**: con ORDA, los nombres de tablas y de los campos se convierten nombres de dataclasses y de atributos (`ds.Employee`, `$emp.FirstName`) utilizados en el código, los formularios y las peticiones REST. Utilice nombres sencillos, sin espacios ni caracteres acentuados.

5. Tenga en cuenta que la tabla obtiene automáticamente una **llave primaria** (por defecto un campo `ID`, Longint, auto-incrementado). ORDA lo utiliza para identificar entidades (`ds.Employee.get(1)`).

    ![](../assets/en/Desktop/getstart-server-table.png)

6. Elija **Archivo > Guardar todo**: 4D Server recarga el proyecto.

### Clases del modelo de datos

Las [clases del modelo de datos](../ORDA/ordaClasses.md) pueden ampliarse con clases definidas por el usuario. 4D crea automáticamente una clase vacía en memoria para cada objeto del modelo de datos (el almacén de datos, cada dataclass y su entidad y su entity selection). Desde el Explorador se crea el archivo de clase `.4dm`.

Para este tutorial, crearemos algunas funciones básicas de base de datos que usaremos más tarde:

1. Abra el **Explorador** y acceda a la página **Métodos**.
2. Click the options menu at the bottom of the Explorer window and select **Show all data classes**. By default, empty ORDA classes are not displayed.
3. Expand the **Classes** category. The ORDA classes of the `Employee` table appear dimmed (empty classes), with a specific icon:
   - `Employee`: the dataclass class;
   - `EmployeeSelection`: the entity selection class;
   - `EmployeeEntity`: the entity class.
4. Double-click **`Employee`**. 4D creates the `Employee.4dm` file in `Project\Sources\Classes\`, adds the line `Class extends DataClass` and opens it in the Code Editor. The class name is no longer dimmed in the Explorer.
5. Add the dataclass function `importSamples()` below the `Class extends DataClass` line (see the code below).

```4d title="Project\Sources\Classes\Employee.4dm"
Class extends DataClass

Function importSamples() : Integer
	var $rows : Collection
	var $sel : cs.EmployeeSelection

	$rows:=New collection
	$rows.push(New object("LastName"; "Parker"; "FirstName"; "Arthur"; "Salary"; 40000; "Department"; "Engineering"))
	$rows.push(New object("LastName"; "Howard"; "FirstName"; "Mike"; "Salary"; 39500; "Department"; "Engineering"))
	$rows.push(New object("LastName"; "Smith"; "FirstName"; "John"; "Salary"; 32500; "Department"; "Production"))
	$rows.push(New object("LastName"; "Doe"; "FirstName"; "Jane"; "Salary"; 43000; "Department"; "Engineering"))
	$rows.push(New object("LastName"; "Harrison"; "FirstName"; "Bill"; "Salary"; 34250; "Department"; "Production"))
	$rows.push(New object("LastName"; "Jones"; "FirstName"; "Louise"; "Salary"; 35000; "Department"; "Production"))

	$sel:=This.fromCollection($rows)
	return $sel.length
```
6. Haga doble clic en **`EmployeeSelection`** y añada el siguiente código debajo de la línea `Class extends EntitySelection`:

```4d title="Project\Sources\Classes\EmployeeSelection.4dm"
Class extends EntitySelection

Function byDepartment($department : Text) : cs.EmployeeSelection
	return This.query("Department = :1"; $department).orderBy("LastName")
```

7. Haga doble clic en **`EmployeeEntity`** y añada la siguiente función debajo de la línea `Class extends Entity`. Crea un `fullName` [atributo calculado](../ORDA/ordaClasses.md#computed-attributes):

```4d title="Project\Sources\Classes\EmployeeEntity.4dm"
Class extends Entity

Function get fullName() : Text
	return This.FirstName+" "+This.LastName
```

Una vez guardado, `cs.EmployeeSelection` y `cs.EmployeeeEntity` son objetos disponibles. El atributo calculado `fullName` se puede utilizar como cualquier otro atributo: `$emp.fullName`.

## Manipulación de datos con ORDA

Con ORDA, se gestionan los datos a través de objetos. You can create as many entities and entity selections as you need, at the same time. An entity is modified in memory and explicitly saved with `save()`.

### Entrada de entidades

1. Create a project method named **`Tutorial_Data`** (**File > New > Method...** or use the Explorer):

```4d title="Project\Sources\Methods\Tutorial_Data.4dm"
var $count : Integer

$count:= ds.Employee.importSamples() // nuestra función
ALERT(String($count)+" employees created.")
```

2. Click the **Execute the method** button at the top left of the method editor. The six entities are created on the server.

### Viewing entities on the server

The **Data Explorer** is a web page that lets you browse, search and sort the entities of your datastore.

1. In 4D Server, choose **Data Explorer In Browser** in the **Window** menu. The Web Administration Server is started automatically if necessary, and your default browser opens the Data Explorer directly.
2. Select the **Employee** dataclass in the left pane: the six entities are listed. Use the attribute list to choose the columns to display, and click a column header to sort.

    ![](../assets/en/Desktop/getstart-server-data-explorer.png)

3. To search, enter a query in the query area, for example `Department = "Engineering"` or `Salary > 33000`, then press **Enter**.

After a change on the 4D side (new or modified entities), refresh the page in the browser (**F5**).

:::note

Opening the Data Explorer from 4D Server is only used here to keep this tutorial simple. In practice, the Data Explorer is used from a remote 4D (**Data Explorer** or **Data Explorer In Browser** in the **Records** menu). Since the connection uses HTTPS, this requires installing a custom TLS certificate beforehand (set its folder in the **Certificate folder path** of the Web Administration settings).

:::

## Añadir una barra de menús personalizada y un formulario

En esta sección se crearán dos formularios, una clase de formulario, dos métodos y una barra de menú personalizada. En resumen, creará una aplicación 4D completa.

### La clase de formulario lista

Back to 4D, create the **`EmployeeList`** user class:

```4d title="Project\Sources\Classes\EmployeeList.4dm"
property department : Text
property employees : cs.EmployeeSelection
property currentEmployee : cs.EmployeeEntity

Class constructor
	This.department:=""
	This.employees:=ds.Employee.all().orderBy("LastName")
	This.currentEmployee:=Null

Function search()
	If (This.department#"")
		This.employees:=ds.Employee.all().byDepartment(This.department)
	Else
		This.employees:=ds.Employee.all().orderBy("LastName")
	End if

Function showAll()
	This.department:=""
	This.employees:=ds.Employee.all().orderBy("LastName")

Function add()
	M_ADD_EMPLOYEE
	This.search()
```

### El formulario "List"

1. Create a project form named **List** (**File > New > Form...**), with no table.
2. In the form properties, set **Form Class** to `EmployeeList`: 4D automatically instantiates the class when the form is opened and exposes its properties and functions through `Form`.
3. In the Form Editor toolbar, click the **Builder for entity selection list box** tool and configure the list box:
   - **Table**: `Employee`
   - **Fields**: `LastName`, `FirstName`, `Salary`, `Department` -- order them by drag and drop and uncheck others
   - **Expression**: `Form.employees`

   Click **Build widget** to insert the list box, then set its **Current item** property to `Form.currentEmployee`.
4. Add an input field **Department** bound to `Form.department` along with a label.
5. Add three buttons. For each button, click on the **[...]** button in the "Method" area of the Property List to create an object method, and write calls to the corresponding function of the form class:

| Botón        | Código del método del objeto |
| ------------ | ---------------------------- |
| Buscar       | `Form.search()`              |
| Mostrar todo | `Form.showAll()`             |
| Add...       | `Form.add()`                 |

El formulario se ve así:

![](../assets/en/Desktop/getstart-server-listform.png)

Dado `Form.employees` es una entity selection, el list box se actualiza en cuanto una función asigna una nueva selección a esta propiedad.

### El formulario "Entry"

1. Cree un formulario proyecto llamado **Entry**.
2. Añada cuatro campos de entrada vinculados a `Form.employee.LastName`, `Form.employee.FirstName`, `Form.employee.Salary` y `Form.employee.Department`, junto con sus etiquetas.
3. Añada un botón **Save** con el siguiente código del método objeto:

```4d title="\Project\Sources\Forms\Entry\ObjectMethods\Button.4dm"
var $status : Object

$status:=Form.employee.save()
If ($status.success)
	ACCEPT
Else
	ALERT($status.statusText)
End if
```

4. Añada un botón **Cancel** con la acción estándar **Cancelar**.

El formulario se ve así:

![](../assets/en/Desktop/getstart-server-entryform.png)

### Los dos métodos menú

En el Explorador, cree los siguientes métodos proyecto:

**`M_ADD_EMPLOYEE`**

```4d title="\Project\Sources\Methods\M_ADD_EMPLOYEE.4dm"
var $window : Integer
var $formData : Object

$formData:=New object("employee"; ds.Employee.new())
$window:=Open form window("Entry"; Plain form window)
DIALOG("Entry"; $formData)
CLOSE WINDOW($window)
```

**`M_LIST_EMPLOYEES`**

```4d title="\Project\Sources\Methods\M_LIST_EMPLOYEES.4dm"
var $window : Integer

$window:=Open form window("List"; Plain form window)
DIALOG("List")
CLOSE WINDOW($window)
```

### La barra de menús

1. Seleccione **Diseño > Caja de herramientas > Menús**. El [editor de la barra de menús](../Menus/overview.md#menu-editor) contiene una barra de menús predeterminada.
2. Seleccione "Barra #1" y haga clic en el botón de adición.
3. Nombra el menú **Tutorial**.
4. Haga clic derecho en "Tutorial" y añada dos líneas: **Añadir empleado...** y **Lista de empleados...**.
5. Asocie **M_ADD_EMPLOYEE** y **M_LIST_EMPLOYEES** a estas líneas (utilice el combo box **Nombre del método**).
6. Cierre la ventana de la Caja de herramientas y elija **Ejecutar > Probar la aplicación**.

El menú **Tutorial** está operacional. Los formularios, los métodos, la clase de formulario y los menús son archivos de proyecto: son compartidos por todos los clientes, tanto en Windows como en macOS.

## Trabajar simultáneamente con varios clientes 4D

Para esta sección, conecte un **segundo 4D** (preferiblemente en otra máquina, con otro sistema operativo) en **modo remoto**, utilizando **Archivo > Abrir > Proyecto remoto...**. El segundo usuario aparece en la página **Session** de 4D Server (la primera columna muestra el sistema operativo del equipo remoto).

> **Solución de problemas**: si el proyecto no aparece, compruebe que 4D Server siga en ejecución, que ambos equipos estén conectados a la red y que el protocolo TCP/IP esté configurado correctamente. También puede utilizar la pestaña **Personalizado** con la dirección IP del servidor (puerto de publicación predeterminado: 19813).

Cada cliente recibe el proyecto desde el servidor: la tabla, las clases, los formularios, los métodos y los menús están todos ahí. Los datos (sus empleados) se almacenan en el servidor y todos tienen acceso a ellos.

> In standard remote mode the project is received as read-only. To let **several developers** modify the project at the same time, connect with the **Activate development mode** option (the project folder must be accessible from the remote 4D).

### Working concurrently with data: optimistic locking (default)

ORDA applies **no automatic lock**: each entity carries an internal *stamp*. A `save()` fails if the entity was modified by someone else in the meantime.

1. On both machines, in **Test Application** mode, choose **Tutorial > Employee list...** and search for the **Engineering** department (three employees).
2. On both machines, select the employee "Parker, Arthur" (it fills `Form.currentEmployee`).
3. On machine 1, change the first name to **Arthur Jr** and save; then on machine 2, change the salary and save the entity loaded before the change: the `save()` fails with the status `dk status stamp has changed` ("Stamp has changed").

Para manejar este caso en código:

```4d
var $emp : cs.EmployeeEntity
var $status : Object

$emp:=ds.Employee.query("LastName = :1"; "Parker").first()
$emp.Salary:=41000

$status:=$emp.save(dk auto merge)   // fusiona automáticamente cuando los atributos modificados difieren

If (Not($status.success))
	Case of
		: ($status.status=dk status stamp has changed)
			ALERT("Conflict: the employee was modified by another user.")
		: ($status.status=dk status entity does not exist anymore)
			ALERT("The employee was deleted.")
		Else
			ALERT($status.statusText)
	End case
End if
```

To refresh an outdated entity, use `$emp.reload()`.

### Bloqueo pesimista

To explicitly reserve an entity, use `lock()` and `unlock()`:

```4d
var $emp : cs.EmployeeEntity
var $lock; $status : Object

$emp:=ds.Employee.query("LastName = :1"; "Parker").first()
$lock:=$emp.lock()

If ($lock.success)
	$emp.FirstName:="Arthur Jr"
	$status:=$emp.save()
	$emp.unlock()
Else
	ALERT("Employee in use by "+String($lock.lockInfo.user_name)+" ("+String($lock.lockInfo.host_name)+")")
End if
```

If machine 1 has locked the entity, machine 2 gets `success = False`, the status `dk status locked`, and information about the lock owner in `lockInfo`. The entity can still be read.

Lists are not automatically refreshed on other machines: click **Search** (`Form.search()`) to reload up-to-date values from the server.

:::info

Para obtener más información, consulte la sección [Bloqueo de entidades](../ORDA/entities#entity-locking).

:::

### Quitting the server

While both clients are still connected, choose **Quit** on the server machine (**File** menu on Windows, **4D Server** menu on macOS). In the shutdown dialog box, click **OK**. Both clients are almost instantly informed that the server is about to quit, and have enough time to finish and validate any data entry in progress. You can also choose **Wait for all users to quit** (optionally with a message) or **Disconnect clients and quit**.

## Conclusión

En este tutorial encontrará:

- created a server **project** directly from 4D Server and connected to it with 4D;
- defined an `Employee` **dataclass** and its data model classes (`DataClass`, `EntitySelection`, `Entity`);
- created, queried and modified data with **ORDA** (`ds`, `new()`, `save()`, `query()`, `orderBy()`...);
- built **forms** based on an entity selection or entity and a **form class**, available through a custom menu bar;
- observed **optimistic locking** (stamp, `dk auto merge`), **pessimistic locking** (`lock()`, `unlock()`);
- salir del servidor correctamente.


