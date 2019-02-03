RoosterJs provides a lot of APIs to help develop with the editor and build plugins. The APIs can be grouped into the following categories:

## Public API

### [Format API](format-api)

Format API live in [roosterjs-editor-api](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html) package. They are mostly used by format buttons such as Bold, Italic, Underline, ...

### [Editor API](editor-api)

Editor API live in [roosterjs-editor-core](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_core.html) package. They are methods of [Editor](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html) class, and provide the basic opeartions of the editor.

### [Event Cache API](Event-Cache-API)

Event Cache API live in [roosterjs-editor-core](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_core.html) package. They provide the ability to set and get cached values inside a [Plugin Event](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#pluginevent).

### [Selection API](selection-api)

Selection API live in [roosterjs-editor-dom](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html) package. They provide the ability to operate on cursor position and selection range.

## Lower Level API

### [DOM Walker API](dom-walker-api)

DOM Walker API live in [roosterjs-editor-dom](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html) package. They provide a wrapped layer of DOM elements and help walk forward/backward of elements, including Block Elements, Inline Elements, Content Traverser, Position Content Searcher.

### [DOM Utilities](dom-util)

DOM Utilities live in [roosterjs-editor-dom](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html) package. They provide some basic DOM operations and are invoked by higher level API.

### [Table API](table-api)

Table API include 3 high level API ([insertTable](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#inserttable), [formatTable](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#formattable), [editTable](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#edittable)) which live in [roosterjs-editor-api](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html) package, and 1 low level class ([VTable](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_dom.vtable.html)) which lives in [roosterjs-editor-dom](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html) package. They provide the ability to create/format/edit a table.

## Internal API

### [Editor Core API](editor-core-api)

Editor Core API live in [roosterjs-editor-core](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_core.html) package. These API cannot be invoked outside editor, but they can be overridden via [Editor Options](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_core.editoroptions.html). You can override one or more of these API to change editor default behavior.

### [Editor Core Plugin](editor-core-plugin)

Editor Core Plugins live in [roosterjs-editor-core](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_core.html) package. These plugins are always added into editor and cannot be replaced. They provide basic editor functionalities such as content edit features, auto complete, ...

### [Content Edit Features](content-edit-features)

Content Edit Features are live in [roosterjs-editor-plugins](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_plugins.html) package. They provide switchable edit features such as auto bullet, auto link, ...