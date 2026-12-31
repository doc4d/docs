---
id: general
title: Página General
---

La página General contiene las opciones para configurar los parámetros genéricos del proyecto 4D.

## Diseño

Esta área contiene la opción **Mostrar la barra de herramientas**. Cuando está marcada, la barra de herramientas 4D se muestra en el entorno de Diseño.

## General

En esta área se pueden configurar las opciones relativas a la puesta en marcha y el funcionamiento del proyecto.

### Modo de inicio

Este menú le permite seleccionar el modo en el que desea que la base se abra por defecto: **Diseño** ou **Aplicación**. A menos que se especifique, 4D se abre por defecto en el entorno Diseño si no se activa un sistema de acceso con contraseña.

## Componente

Esta área permite a los [desarrolladores de componentes](../Extensions/develop-components.md) configurar cómo se expondrán las clases y funciones de sus componentes en el Editor de código 4D una vez instalado el componente.

### Namespace del componente en la class store

Utilice esta área para declarar un espacio de nombres para las clases y las funciones del componente en el código de los proyectos locales. Ver [Declaración del namespace del componente](../Extensions/develop-components.md#declaring-the-component-namespace).

### Generar el archivo de sintaxis para completar el código cuando se compila

Al marcar esta opción, se crea automáticamente un archivo de sintaxis (formato JSON) durante la fase de compilación. Ver [Completar código para los componentes compilados](../Extensions/develop-components.md#code-completion-for-compiled-components).

## Escritura del código

This area allows you to define the format used to write the [source files](../Project/architecture.md#sources) of your project (classes, project methods, form methods, object methods, database methods, triggers and formulas stored in the [form files](../FormEditor/form.md)); optionally, you can rewrite all the existing source files in this format.

:::note

This area is only displayed in **4D single-user** and **4D Server**, with a project running in **interpreted mode**. It is hidden in 4D remote, binary databases, or compiled projects.

:::

### Formato

Use this menu to select the writing format of the source files:

- **With tokens** (default): [tokens](../Concepts/methods.md#language-tokens) are stored with commands, constants, tables and fields (e.g. `ALERT:C41("Hello")`).
- **Without tokens**: the code is written in plain text, which is more readable with VCS or external code editors (e.g. `ALERT("Hello")`).

The selected value is stored in the `tokenizedText` key of the [`.4DProject` file](../Project/architecture.md#applicationname4dproject-file) (`true` for "With tokens", `false` for "Without tokens"; if the key is missing, the format is "With tokens"). The value is saved when you validate the Structure Settings dialog box by clicking **OK**.

Changing the format using this option only affects files that are saved afterwards: existing source files are left untouched until they are saved again, unless you ask for a rewrite by checking the **Rewrite all source files** option (see below).

### Rewrite all source files at settings dialog validation

:::note

This option is only displayed in **single-user 4D**. With 4D Server, you can rewrite the source files using the [`--rewrite-code`](../Admin/cli.md#rewriting-project-source-files) command line argument.

:::

When this option is checked, all the source files of your project are rewritten in the selected format after the Structure Settings dialog box is validated. An alert informs you that 4D will save and close opened code editor and form editor windows before starting the rewrite operation, and that the operation itself can take a while. The check box is never stored: it is unchecked each time the dialog box is opened.

During the operation, you can click the **Stop** button to end the operation. Files that have already been rewritten are not rolled back, other files are left untouched. The operation is also stopped automatically if you quit 4D or close the project. If a file cannot be processed (missing, locked, read-only, code that cannot be converted...), it is left unchanged and the operation continues with the next file. If the [diagnostic log](../Debugging/debugLogFiles.md#4ddiagnosticlogtxt) is enabled, the error (path of the file and reason) is recorded in it.

:::tip Entrada de blog relacionada

[Make Your 4D Code Readable in External Code Editors](https://blog.4d.com/make-your-4d-code-readable-in-external-code-editors)

:::