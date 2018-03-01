Go back to [Home](Home)

This page is under construction. Please come back later, thanks!

### Default plugins:

In RoosterJs 6.7.0, there are 7 built-in plugins. 4 of them are by default loaded by createEditor() API. They are:

[DefaultShortcut](DefaultShortcut-plugin)

This plugin provides handlers to most common used shortcuts, such as Ctrl-B, Ctrl-I, Ctrl-U, Ctrl-., Ctrl-/, ...

[HyperLink](HyperLink-plugin)

Hyperlink plugin provides 3 functionalities:

1. When type or paste a string looks like a hyperlink, it will automatically change this text in to hyperlink (`auto link`).
2. Since click on a hyperlink in editor will not bring user to that linked page, this plugin can help show a tooltip on hyperlink with specified text format.
3. When Ctrl+Click on a hyperlink, open the link in target window

[Paste](Paste-plugin)

This plugin handles paste event, retrieve pasted content and insert it into content. It supports pasting both HTML content and inline image.

[ContentEdit](ContentEdit-plugin)

This plugin will handle common edit operation which is not provided by web-browser. For example, when press Tab key in a list, with this plugin editor will indent current list item, while the default browser behavior is to focus to next element outside editor.

### Additional plugins:

And the plugins below are not loaded by createEditor() by default. If you want to include them in your project, you can load them menually by either [createEditor() API](Create-an-editor-using-createEditor()-API) or the [constructor of Editor class](Create-an-editor-using-Editor-class):

[Watermark](Watermark-plugin)

A plugin to support watermark text (a placeholder) when editor is empty.

[ImageResize](ImageResize-plugin)

A plugin to support the functionality of resizing an inline image inside editor.

[TableResize](TableResize-plugin)

A plugin to support the functionality of resizing a table inside editor.

### More plugins:

To explore more plugins such as format bar (aka Ribbon), emoji, ..., please check out [roosterjs-react](https://github.com/Microsoft/roosterjs-react) project and it provides some UI plugins based on react.