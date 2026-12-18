---
id: form-screenshot
title: FORM SCREENSHOT
slug: /commands/form-screenshot
displayed_sidebar: docs
---

<!--REF #_command_.FORM SCREENSHOT.Syntax-->**FORM SCREENSHOT** ( {{*aTable* : Table ;} *formName* : Text ;} *formPict* : Picture {; *pageNum* : Integer} )<!-- END REF-->
<!--REF #_command_.FORM SCREENSHOT.Params-->
<div class="no-index">

| 引数 | 型 |  | 説明 |
| --- | --- | --- | --- |
| aTable | Table | &#8594; | フォームテーブル |
| formName | Text | &#8594; | フォーム名 |
| formPict | Picture | &#8592; | 第一引数が省略された場合実行中のフォームのピクチャー。フォーム名がが渡された場合フォームエディター中のフォームのピクチャー |
| pageNum | Integer | &#8594; | フォームページ番号 |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>履歴</summary>

|リリース|内容|
|---|---|
|21 R6|[Fluent UI レンダリング](../../FormEditor/forms.md#fluent-ui-rendering)をサポート|
|12.2|初出|

</details>
</div>

## 説明 

<!--REF #_command_.FORM SCREENSHOT.Summary-->FORM SCREENSHOT コマンドはフォームをピクチャーにして返します。<!-- END REF-->このコマンドは2つのシンタックスを受け入れます。使用されるシンタックスに応じて、実行中のフォームのピクチャー (*実行時キャプチャ*)、またはフォームエディター内のフォームのピクチャー (*フォームエディターキャプチャ*) が返されます。

* FORM SCREENSHOT ( *formPict* )  
このシンタックスでは、実行中のフォームのスクリーンショットが返されます (**実行時キャプチャ**)。*formPict* 引数に返されるピクチャーには、アクティブなウィンドウの表示可能なオブジェクトが表示されている通りに含まれ、そこにフォームやサブフォームなどのカレントのフィールドや変数の値が表示されます。ピクチャーのサイズは表示されているウィンドウのサイズになります: ウィンドウよりも大きなフォームは切り詰められます。アクティブなウィンドウは必ずしも画面の最前面にあるとは限りません。  
アクティブなウィンドウが存在しない場合、エラーは返されず、*formPict* には何も代入されず以前の値のままとなります (新規の変数の場合は空です)。

* FORM SCREENSHOT ( {*aTable* ;} *formName*; *formPict*{; *pageNum*} )  
このシンタックスは、フォームテンプレートのスクリーンショットを返します (**フォームエディターキャプチャ**)。フォームのすべてが返され、ウィンドウのサイズは考慮されません。フォームのコンテキストはロードされません: オブジェクトはデータなしで、またコードの効果なしで描画されます (例えば、`On Load` フォームイベントのコードは実行されません)。ページ、0ページ、および継承フォームのすべてのオブジェクトが描画され、[表示状態](../../FormObjects/properties_Display.md#visibility) プロパティが *非表示* に設定されたオブジェクトも含まれます。  
テーブルフォームのスクリーンショットを得たい場合、*aTable* 引数にフォームテーブルを渡し、*formName* にフォーム名を渡します。プロジェクトフォームの場合、*formName* にフォーム名を渡します。  
デフォルトでこのコマンドはフォームの1ページ目のスクリーンショットを返します。0ページやその他のページのピクチャーを得たい場合、*pageNum* 引数を使用してページ番号を指定します。


### レンダリングに関する注記

- **Fluent UI**: Windows では (どちらのシンタックスでも)、ピクチャーには4D がフォームの表示に実際に使用しているレンダリング (*Fluent UI* または *Classic UI*) が反映されます。実行時キャプチャで Fluent UI レンダリングが使用されている場合、ピクチャーにはオブジェクトが表示されている通りに、その現在の状態で含まれます。フォーカスは描画されますが、ホバー状態、アニメーション (進捗インジケーター、スピナー)、および開いているドロップダウンリストは描画されません。
- **カラースキーム**: macOS、および Fluent UI を使用した Windows では、ピクチャーには4D がフォームに適用するカラースキームが使用されます。すなわち、アプリケーションのカラースキーム ([設定の"インターフェース"ページ](../../settings/interface.md#color-scheme) または [`SET APPLICATION COLOR SCHEME`](../commands/set-application-color-scheme) コマンドで設定されたもの)、またはフォームの [カラースキーム](../../FormEditor/properties_FormProperties.md#color-scheme) プロパティです。 
- **Webエリア**: macOS、および実行時キャプチャを使用した Windows では、[Webエリア](../../FormObjects/webArea_overview.md) と [4D View Pro](../../ViewPro/getting-started) エリア (Webエリアに基づいています) は、返されるスクリーンショットにはレンダリングされず、その矩形は透明な背景となります。



:::tip 関連したblog 記事

[Your Form Screenshots Now Look Exactly Like Your Fluent UI Forms](https://blog.4d.com/your-form-screenshots-now-look-exactly-like-your-fluent-ui-forms)

:::


## 例題

カレントフォームのピクチャーをディスクに保存したい場合を考えます:

```4d
var $pict : Picture
FORM SCREENSHOT($pict)  // 表示されている通りのアクティブなウィンドウ
WRITE PICTURE FILE(Folder(fk desktop folder).file("Invoice.png").platformPath; $pict)
```

## プロパティ

|  |  |
| --- | --- |
| コマンド番号 | 940 |
| スレッドセーフである | no |



