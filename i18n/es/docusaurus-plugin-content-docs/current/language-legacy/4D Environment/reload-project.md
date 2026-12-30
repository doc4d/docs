---
id: reload-project
title: RELOAD PROJECT
slug: /commands/reload-project
displayed_sidebar: docs
---

<!--REF #_command_.RELOAD PROJECT.Syntax-->**RELOAD PROJECT** ( {*sync* : Boolean} )<!-- END REF-->
<!--REF #_command_.RELOAD PROJECT.Params-->
<div class="no-index">

| Parámetro | Tipo |  | Descripción |
| --- | --- | --- | --- |
| sync | Boolean | &#8594; | True para esperar a que se recargue el proyecto (por defecto False: ejecución asíncrona) |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Historial</summary>

|Versión|Cambios|
|---|---|
|21 R6|Soporte del parámetro *sync* y recarga de los componentes editables|
|18 R4|Creado por|

</details>
</div>

## Descripción 

<!--REF #_command_.RELOAD PROJECT.Summary-->El comando **RELOAD PROJECT** recarga las definiciones del archivo fuente (métodos, formularios, etc.) desde el disco para el proyecto en ejecución y todos sus componentes editables cargados (si los hay) en el entorno 4D actual<!-- END REF-->. 


Este comando solo se puede utilizar con proyectos 4D ejecutados en **modo interpretado**. Los [componentes editables](../../Extensions/develop-components.md#editing-components) recargados son los componentes cargados en modo interpretado cuyo código fuente está disponible y almacenado localmente. Los demás componentes (compilados, .4dz o descargados por el gestor de dependencias) no se recargan.


Por lo general, un proyecto se [vuelve a cargar automáticamente](../../GettingStarted/creating.md#saving-changes) cuando el IDE de 4D detecta modificaciones en los archivos fuente. Es necesario llamar al comando **RELOAD PROJECT** cuando los mecanismos automáticos de recarga del proyecto no pueden aplicarse, es decir, en los siguientes contextos:

* 4D Server o 4D Developer ejecutan el proyecto y los archivos fuente se modifican por un medio externo, por ejemplo, mediante una acción *pull* desde un repositorio de control de fuente; y no puede (o no quiere) mover manualmente la ventana de la aplicación, por ejemplo, porque quiere tener una ejecución automática.
* 4D Server ejecuta el proyecto en [modo sin interfaz](../../Admin/cli.md) y se han modificado los archivos fuente.


:::note

**RELOAD PROJECT** no recarga las definiciones de estructura de la base de datos. Si se ha añadido un nuevo campo, por ejemplo, debe reiniciar el proyecto para que se tenga en cuenta la modificación.

:::

Por defecto, la ejecución del comando es asíncrona. Si pasa **True** en el parámetro *sync*, el comando espera a que se hayan recargado el proyecto y todos sus componentes antes de devolver el control. En particular, este modo de ejecución permite asegurarse de que el código ejecutado a continuación utiliza las versiones actualizadas de los componentes.  


Si el entorno Diseño no está disponible (por ejemplo, si el proyecto se inició en modo Aplicación), el comando solo vacía la caché de todos los métodos cargados; se vuelven a cargar la próxima vez que se llaman. Los archivos y formularios nuevos o eliminados no se tienen en cuenta. En este contexto, el comando es siempre síncrono (el parámetro *sync* se ignora). 

Cuando se llama al comando desde:

* un 4D conectado a un 4D Server en la misma máquina, se ejecuta primero en el 4D Server y luego del lado 4D. Si *sync* es True, el comando espera a que 4D Server haya recargado el proyecto y luego a que finalice la recarga local.
* un 4D conectado de forma remota a un 4D Server, se ejecuta solo en el 4D Server. Si *sync* es True, el comando espera a que 4D Server haya recargado el proyecto.
* un 4D mono usuario o un 4D Server, se ejecuta localmente. Si *sync* es True, el comando espera a que se hayan recargado el proyecto y sus componentes editables.

## Ver también 

[RELOAD PROJECT now reloads your editable components](https://blog.4d.com/reload-project-now-reloads-your-editable-components) (artículo de blog)   
[Creación o apertura de un proyecto](../../GettingStarted/creating.md)  
[Visión general del desarrollo](../../Project/overview.md#development)  

## Propiedades

|  |  |
| --- | --- |
| Número de comando | 1739 |
| Hilo seguro | yes |


