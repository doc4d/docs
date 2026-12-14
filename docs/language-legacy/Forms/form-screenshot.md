---
id: form-screenshot
title: FORM SCREENSHOT
slug: /commands/form-screenshot
displayed_sidebar: docs
---

<!--REF #_command_.FORM SCREENSHOT.Syntax-->**FORM SCREENSHOT** ( {{*aTable* : Table ;} *formName* : Text ;} *formPict* : Picture {; *pageNum* : Integer} )<!-- END REF-->
<!--REF #_command_.FORM SCREENSHOT.Params-->
<div class="no-index">

| Parameter | Type |  | Description |
| --- | --- | --- | --- |
| aTable | Table | &#8594;  | Form table |
| formName | Text | &#8594;  | Name of form |
| formPict | Picture | &#8592; | Picture of form being executed if first parameter(s) omitted, or <br/>Picture of form in Form editor if a form name is passed |
| pageNum | Integer | &#8594;  | Form page number |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>History</summary>

|Release|Changes|
|---|---|
|21 R6|Support of [Fluent UI rendering](../FormEditor/forms.md#fluent-ui-rendering)|
|12.2|Created|

</details>
</div>

## Description 

<!--REF #_command_.FORM SCREENSHOT.Summary-->The FORM SCREENSHOT command returns a form as a picture.<!-- END REF--> This command accepts two different syntaxes: depending on the syntax used, you get either a picture of an executed form (*runtime capture*), or a picture of the form in the Form editor (*Form editor capture*). 

* FORM SCREENSHOT ( *formPict* )  
This syntax gets a screenshot of the form being executed (**runtime capture**): the picture returned in the *formPict* parameter contains the visible objects of the active window, as they are displayed, with the current field and variable values of the form, subform, and so on. The picture has the size of the window as displayed: a form larger than its window is truncated. The active window is not necessarily in the foreground of the screen.  
If there is no active window, no error is returned, *formPict* is not assigned and keeps its previous value (it is empty for a new variable).

* FORM SCREENSHOT ( {*aTable* ;} *formName*; *formPict*{; *pageNum*} )  
This syntax gets a screenshot of a form "template" (**Form editor capture**). The form is returned in full, without taking the size of any window into account. The form context is not loaded: the objects are drawn without data, without style sheet properties and without the effects of the code (for example, `On Load` form event code is not executed). All the objects of the page, of page 0 and of the inherited form are drawn, including the objects whose [Visibility](../FormObjects/properties_Display.md#visibility) property is set to *Hidden*.  
If you want a screenshot for a table form, pass the form table in the *aTable* parameter and then pass its name as a string in *formName*. For a project form, pass the form name directly in *formName*.  
By default, the command returns a screenshot of page 1 of the form. If you only want a picture of page 0, or any other page of the form, pass the desired page number in the *pageNum* parameter.

### Rendering Notes

- On Windows, the picture reflects the rendering that 4D uses to display the form. With both syntaxes, if the form is rendered with [Fluent UI](../FormEditor/forms.md#fluent-ui-rendering), the picture is returned with the Fluent UI look. With the runtime capture, the picture contains the objects as they are displayed, in their current state. The focus is drawn, but the hover state, animations (progress indicators, spinners) and open drop-down lists are not drawn.
- On macOS and Windows with [Fluent UI](../FormEditor/forms.md#fluent-ui-rendering), the picture uses the color scheme that 4D uses for the form: the application color scheme (set in the [Interface page of the Settings](../settings/interface.md#color-scheme) or with the [`SET APPLICATION COLOR SCHEME`](../commands/set-application-color-scheme) command) or the [Color Scheme](../FormEditor/propertiesForm.md#color-scheme) property of the form when it is set. For a displayed form, it is the value returned by [`FORM Get color scheme`](../commands/form-get-color-scheme).
- With the runtime capture, [Web areas](../FormObjects/webArea_overview.md) and [4D View Pro](../../ViewPro/getting-started) areas (which are based on a Web area) are not rendered in the returned screenshot: their rectangle has a transparent background. 



:::tip Related blog post

[Your Form Screenshots Now Look Exactly Like Your Fluent UI Forms](https://blog.4d.com/your-form-screenshots-now-look-exactly-like-your-fluent-ui-forms)

:::


## Example

You want to save to disk a picture of the current form:

```4d
var $pict : Picture
FORM SCREENSHOT($pict)  // the active window, as displayed
WRITE PICTURE FILE(Folder(fk desktop folder).file("Invoice.png").platformPath; $pict)
```

## Properties

|  |  |
| --- | --- |
| Command number | 940 |
| Thread safe | no |



