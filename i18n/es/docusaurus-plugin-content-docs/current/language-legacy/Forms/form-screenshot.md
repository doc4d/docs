---
id: form-screenshot
title: FORM SCREENSHOT
slug: /commands/form-screenshot
displayed_sidebar: docs
---

<!--REF #_command_.FORM SCREENSHOT.Syntax-->**FORM SCREENSHOT** ( {{*tabla* : Table ;} *nomForm* : Text ;} *imagForm* : Picture {; *pagNum* : Integer} )<!-- END REF-->
<!--REF #_command_.FORM SCREENSHOT.Params-->
<div class="no-index">

| Parámetro | Tipo |  | Descripción |
| --- | --- | --- | --- |
| tabla | Table | &#8594; | Tabla del formulario |
| nomForm | Text | &#8594; | Nombre del formulario |
| imagForm | Picture | &#8592; | Imagen del formulario en ejecución si el primer parámetro se omite, o <br/>Imagen del formulario en el editor de formularios si se pasa un nombre de formulario |
| pagNum | Integer | &#8594; | Número de página del formulario |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Historial</summary>

|Versión|Cambios|
|---|---|
|21 R6|Soporte del [renderizado Fluent UI](../../FormEditor/forms.md#fluent-ui-rendering)|
|12.2|Creado por|

</details>
</div>

## Descripción 

<!--REF #_command_.FORM SCREENSHOT.Summary-->El comando **FORM SCREENSHOT** devuelve un formulario en forma de imagen.<!-- END REF--> Este comando admite dos sintaxis diferentes: en función de la sintaxis utilizada, puede obtener la imagen de un formulario ejecutado (*captura en ejecución*), o la imagen del formulario en el editor de formularios (*captura del editor de formularios*). 

* FORM SCREENSHOT ( *imagForm* )  
Esta sintaxis permite obtener una captura de pantalla del formulario en ejecución (**captura en ejecución**): la imagen devuelta en el parámetro *imagForm* contiene los objetos visibles de la ventana activa, tal como se muestran, con los valores actuales de los campos y de las variables del formulario, subformulario, etc. La imagen tiene el tamaño de la ventana tal como se muestra: un formulario más grande que su ventana se trunca. La ventana activa no está necesariamente en primer plano en la pantalla.  
Si no hay ninguna ventana activa, no se devuelve ningún error, *imagForm* no se asigna y conserva su valor anterior (está vacío para una nueva variable).

* FORM SCREENSHOT ( {*tabla* ;} *nomForm*; *imagForm*{; *pagNum*} )  
Esta sintaxis permite obtener una captura de pantalla de una "plantilla" de formulario (**captura del editor de formularios**). El formulario es devuelto en su totalidad, sin tener en cuenta el tamaño de ninguna ventana. El contexto del formulario no se carga: los objetos se dibujan sin datos y sin los efectos del código (por ejemplo, el código del evento formulario `On Load` no se ejecuta). Se dibujan todos los objetos de la página, de la página 0 y del formulario heredado, incluidos los objetos cuya propiedad [Visibilidad](../../FormObjects/properties_Display.md#visibility) está definida como *Oculto*.  
Si desea una captura de pantalla de un formulario tabla, pase la tabla del formulario en el parámetro *tabla* y luego su nombre como una cadena en *nomForm*. Para un formulario proyecto, pase directamente el nombre del formulario en *nomForm*.  
Por defecto, el comando devuelve una captura de pantalla de la página 1 del formulario. Si sólo desea una imagen de la página 0, o de cualquier otra página del formulario, pase el número de página en el parámetro *pagNum*.


### Notas sobre el renderizado

- **Fluent UI**: en Windows (con ambas sintaxis), la imagen refleja el [renderizado](../../FormEditor/forms.md#fluent-ui-rendering) que 4D utiliza realmente para mostrar el formulario (*Fluent UI* o *Classic UI*). Con la captura en ejecución, cuando se utiliza el renderizado Fluent UI, la imagen contiene los objetos tal como se muestran, en su estado actual; se dibuja el foco, pero no se dibujan el estado de desplazamiento del ratón (hover), las animaciones (indicadores de progreso, spinners) ni las listas desplegables abiertas.
- **Esquema de colores**: en macOS y en Windows con Fluent UI, la imagen utiliza el esquema de colores que 4D aplica al formulario, es decir, el esquema de colores de la aplicación (definido en la [página Interfaz de las Propiedades](../../settings/interface.md#color-scheme) o mediante el comando [`SET APPLICATION COLOR SCHEME`](../commands/set-application-color-scheme)) o la propiedad [Esquema de colores](../../FormEditor/properties_FormProperties.md#color-scheme) del formulario. 
- **Áreas web**: en macOS y en Windows con la captura en ejecución, las [áreas web](../../FormObjects/webArea_overview.md) y las áreas [4D View Pro](../../ViewPro/getting-started) (que se basan en un área web) no se dibujan en la captura de pantalla devuelta: su rectángulo tiene un fondo transparente.



:::tip Entrada de blog relacionada

[Your Form Screenshots Now Look Exactly Like Your Fluent UI Forms](https://blog.4d.com/your-form-screenshots-now-look-exactly-like-your-fluent-ui-forms)

:::


## Ejemplo

Desea guardar en disco una imagen del formulario actual:

```4d
var $pict : Picture
FORM SCREENSHOT($pict)  // la ventana activa, tal como se muestra
WRITE PICTURE FILE(Folder(fk desktop folder).file("Invoice.png").platformPath; $pict)
```

## Propiedades

|  |  |
| --- | --- |
| Número de comando | 940 |
| Hilo seguro | no |



