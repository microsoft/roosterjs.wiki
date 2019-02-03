Editor API are public methods of [Editor](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html) class. They are grouped into 6 categories:

## Node API

### [insertNode](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#insertnode)

Insert node into editor with the given options.

### [deleteNode](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#deletenode)

Delete a node from editor

### [replaceNode](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#replacenode)

Replace a node in editor content with another node

### [getInlineElementAtNode](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#getinlineelementatnode)

Get InlineElement at given node

### [getBlockElementAtNode](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#getblockelementatnode)

Get BlockElement at given node

### [contains](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#contains)

Check if the node/range falls in the editor content

### [queryElements](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#queryelements)

Query HTML elements in editor by a selector string

### [collapseNodes](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#collapsenodes)

Collapse nodes within the given start and end nodes to their common ascenstor node,

## Content API

### [isEmpty](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#isempty)

Check whether the editor contains any visible content

### [getContent](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#getcontent)

Get current editor content as HTML string

### [getTextContent](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#gettextcontent)

Get plain text content inside editor

### [setContent](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#setcontent)

Set HTML content to this editor. All existing content will be replaced. A ContentChanged event will be triggered

### [insertContent](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#insertcontent)

Insert HTML content into editor

## Selection API

### [getSelectionRange](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#getselectionrange)

Get current selection range from Editor.

### [hasFocus](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#hasfocus)

Check if focus is in editor now

### [focus](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#focus)

Focus to this editor, the selection was restored to where it was before, no unexpected scroll.

### [select](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#select)

Set selection of editor, using the provided information, such as a Position, a Range, or node and offset.

### [getSelection](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#getselection)

Get current selection object from the window which contains the editor

### [saveSelectionRange](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#saveselectionrange)

Save the current selection in editor so that when focus again, the selection can be restored

### [restoreSavedRange](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#restoresavedrange)

Restore the saved selection range and clear it

### [getFocusedPosition](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#getfocusedposition)

Get current focused position. Return null if editor doesn't have focus at this time.

### [getCursorRect](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#getcursorrect)

Get a rect representing the location of the cursor.

### [getElementAtCursor](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#getelementatcursor)

Get an HTML element from current cursor position.
When expectedTags is not specified, return value is the current node (if it is HTML element)
or its parent node (if current node is a Text node).
When expectedTags is specified, return value is the first anscestor of current node which has
one of the expected tags.
If no element found within editor by the given tag, return null.

## Event API

### [addDomEventHandler](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#adddomeventhandler)

Add a custom DOM event handler to handle events not handled by roosterjs.
Caller need to take the responsibility to dispose the handler properly

### [triggerEvent](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#triggerevent)

Trigger an event to be dispatched to all plugins

### [triggerContentChangedEvent](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#triggercontentchangedevent)

Trigger a ContentChangedEvent

## Undo API

### [undo](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#undo)

Undo last edit operation

### [redo](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#redo)

Redo next edit operation

### [addUndoSnapshot](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#addundosnapshot)

Add undo snapshot, and execute a format callback function, then add another undo snapshot, then trigger
ContentChangedEvent with given change source.
If this function is called nested, undo snapshot will only be added in the outside one

### [performAutoComplete](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#performautocomplete)

Perform an auto complete action in the callback, save a snapsnot of content before the action,
and trigger ContentChangedEvent with the change source if specified

### [canUndo](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#canundo)

Whether there is an available undo snapshot

### [canRedo](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#canredo)

Whether there is an available redo snapshot

## Misc

### [getDocument](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#getdocument)

Get document which contains this editor

### [getCustomData](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#getcustomdata)

Get custom data related to this editor

### [isInIME](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#isinime)

Check if editor is in IME input sequence

### [getDefaultFormat](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#getdefaultformat)

Get default format of this editor

### [getBodyTraverser](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#getbodytraverser)

Get a content traverser for the whole editor

### [getSelectionTraverser](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#getselectiontraverser)

Get a content traverser for current selection

### [getBlockTraverser](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#getblocktraverser)

Get a content traverser for current block element start from specified position

### [https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#getcontentsearcherofcursor]

Get a text traverser of current selection

### [runAsync](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#runasync)

Run a callback function asynchronously

### [setEditorDomAttribute](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#seteditordomattribute)

Set DOM attribute of editor content DIV

### [addContentEditFeature](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_core.editor.html#addcontenteditfeature)

Add a Content Edit feature. This is mostly called from ContentEdit plugin
