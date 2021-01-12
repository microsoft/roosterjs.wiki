# Changes in roosterjs-editor-types package in RoosterJs 8.0.0

## Removed interfaces/types

### PasteOption enum

(Removed from 8.0.0)

To specify paste type when handle BeforePasteEvent, modify the DOM tree under BeforePasteEvent.fragment directly.

### ExtractContentEvent interface

(Removed from 8.0.0)

Use [ExtractContentWithDomEvent](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.extractcontentwithdomevent.html) instead.

### DarkModeChangedEvent interface

(Removed from 8.0.0)

Use [ContentChangedEvent](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.contentchangedevent.html) instead, check source = [ChangeSource.SwitchToDarkMode](https://microsoft.github.io/roosterjs/docs/enums/roosterjs_editor_types.changesource.html#SwitchToDarkMode) or [ChangeSource.SwitchToLightMode]([Shttps://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.changesource.html#SwitchToLightMode)

### ClipboardItem interface

(Removed from 8.0.0)

Use [ClipboardData](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.clipboarddata.html) instead

### DarkModeOptions interface

(Removed from 8.0.0)

Use [onExternalContentTransform](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.editoroptions.html#onExternalContentTransform) directly

## Interfaces/Types moved from other packages

### CorePlugins interface

(moved from roosterjs-editor-core package)

An interface for editor core plugins [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.coreplugins.html)

#### New members:

|Name|Description|
|-|-|
|[pendingFormatState](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.coreplugins.html#pendingFormatState)|PendingFormatStatePlugin handles pending format state management|
|[entity](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.coreplugins.html#entity)|Entity Plugin handles all operations related to an entity and generate entity specified events|
|[lifecycle](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.coreplugins.html#lifecycle)|Copy and paste plugin for handling onCopy and onPaste event|
|[copyPaste](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.coreplugins.html#copyPaste)||

#### Removed members:

|Name|Description|
|-|-|
|copyPlugin|Merged into copyPaste plugin|
|pastePlugin|Merged into copyPaste plugin|

#### Renamed members:

|Old Name|New Name|Description|
|-|-|-|
|firefoxTypeAfterLink|[TypeAfterLinkPlugin plugin helps workaround a Firefox bug to allow type outside a hyperlink](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.coreplugins.html#firefoxTypeAfterLink)|Callbacks for CSS styles|

### EditorCore interface

(Moved from roosterjs-editor-core package)

Represents the core data structure of an editor [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.editorcore.html)

#### Removed members:

|Name|Description|
|-|-|
|document|This can be calcuated from contentDiv|
|scrollContainer|Moved to DOMEventPluginState|
|eventHandlerPlugins|No need to have it|
|defaultFormat|Moved to LifecyclePluginState|
|corePlugins|Merged into plugins|
|customData|Moved to LifecyclePluginState|
|defaultApi|No need to have it|
|currentUndoSnapshot|Moved to UndoPluginState|
|cachedSelectionRange|No need to have it|
|inDarkMode|Moved to LifecyclePluginState|
|darkModeOptions|No need to have it|

### CoreApiMap interface

(Moved from roosterjs-editor-core package)

A map of all core API functions [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.coreapimap.html)

#### New members:

|Name|Description|
|-|-|
|[ensureTypeInContainer](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.coreapimap.html#ensureTypeInContainer)|Ensure user will type into a container element rather than into the editor content DIV directly|
|[getContent](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.coreapimap.html#getContent)|Get current editor content as HTML string|
|[restoreUndoSnapshot](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.coreapimap.html#restoreUndoSnapshot)|Set HTML content to this editor|
|[setContent](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.coreapimap.html#setContent)|Edit and transform color of elements between light mode and dark mode|
|[transformColor](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.coreapimap.html#transformColor)||

#### Removed members:

|Name|Description|
|-|-|
|getCustomData|Noe need to have it|
|select|Use selectRange instead|

#### Renamed members:

|Old Name|New Name|Description|
|-|-|-|
|editWithUndo|[addUndoSnapshot](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.coreapimap.html#editWithUndo)|Call an editing callback with adding undo snapshots around|

### EditorOptions interface

(Moved from roosterjs-editor-core package)

The options to specify parameters customizing an editor, used by ctor of Editor class [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.editoroptions.html)

#### New members:

|Name|Description|
|-|-|
|[undoSnapshotService](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.editoroptions.html#undoSnapshotService)|Undo snapshot service. Use this parameter to customize the undo snapshot service.|
|[corePluginOverride](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.editoroptions.html#corePluginOverride)|A plugin map to override default core Plugin implementation Default value is null|
|[onExternalContentTransform](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.editoroptions.html#onExternalContentTransform)|Allow propagation of keyboard event|
|[allowKeyboardEventPropagation](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.editoroptions.html#allowKeyboardEventPropagation)|Specify the enabled experimental features|
|[experimentalFeatures](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.editoroptions.html#experimentalFeatures)||

#### Removed members:

|Name|Description|
|-|-|
|undo|Use undoSnapshotService instead|
|disableRestoreSelectionOnFocus|No need to have it|
|omitContentEditableAttributeChanges|Set contenteditable attribute on editor DIV directly instead|
|additionalEditFeatures|Call IEditor.addContentEditFeature instead|
|darkModeOptions|Use onExternalContentTransform instead|
|customData|No need to have it|
|enableExperimentFeatures|Use experimentalFeatures instead|

### ContentEditFeature type

(Moved from roosterjs-editor-core package)

ContentEditFeature interface that handles keyboard event [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#contenteditfeature)

### GenericContentEditFeature interface

(Moved from roosterjs-editor-core package)

Generic ContentEditFeature interface [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.genericcontenteditfeature.html)

### EditorPlugin interface

(Moved from roosterjs-editor-core package)

Interface of an editor plugin [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.editorplugin.html)

### CreatePasteFragment type

(Moved from roosterjs-editor-core package)

Create a DocumentFragment for paste from a ClipboardData [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#createpastefragment)

### Focus type

(Moved from roosterjs-editor-core package)

Focus to editor. If there is a cached selection range, use it as current selection [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#focus)

### GetSelectionRange type

(Moved from roosterjs-editor-core package)

Get current or cached selection range [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#getselectionrange)

### GetStyleBasedFormatState type

(Moved from roosterjs-editor-core package)

Get style based format state from current selection, including font name/size and colors [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#getstylebasedformatstate)

### HasFocus type

(Moved from roosterjs-editor-core package)

Check if the editor has focus now [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#hasfocus)

### InsertNode type

(Moved from roosterjs-editor-core package)

Insert a DOM node into editor content [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#insertnode)

### SelectRange type

(Moved from roosterjs-editor-core package)

Change the editor selection to the given range [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#selectrange)

### TriggerEvent type

(Moved from roosterjs-editor-core package)

Trigger a plugin event [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#triggerevent)

### CustomReplacment interface

(Moved from roosterjs-editor-plugins package)

An interface to define a replacement rule for CustomReplace plugin [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.customreplacement.html)

### UndoSnapshotsService interface

(Moved from roosterjs-editor-core package)

Represent an interface to provide functionalities for Undo Snapshots [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.undosnapshotsservice.html)

#### New members:

|Name|Description|
|-|-|
|[canUndoAutoComplete](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.undosnapshotsservice.html#canUndoAutoComplete)|Whether there is a snapshot added before auto complete and it can be undone now|

### PickerDataProvider interface

(Moved from roosterjs-editor-plugins package)

Data provider for PickerPlugin [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.pickerdataprovider.html)

### PickerPluginOptons interface

(Moved from roosterjs-editor-plugins package)

Options for PickerPlugin [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.pickerpluginoptions.html)

### VCell interface

(Moved from roosterjs-editor-dom package)

Represent a virtual cell of a virtual table [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.vcell.html)

### CssStyleCallbackMap type

(Moved from roosterjs-editor-dom package)

A map of style callbacks. Style name should be in lower case [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#cssstylecallbackmap)

## New types/interfaces/enums

### IEditor interface 

(New in 8.0.0)

A new IEditor interface is introduced and all places that Editor was used as parameter are now replaced by IEditor. [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html)

#### New members:

|Name|Description|
|-|-|
|[addContentEditFeature](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#addContentEditFeature)|Add a Content Edit feature.|
|[addDomEventHandler](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#addDomEventHandler)|Add a custom DOM event handler to handle events not handled by roosterjs. Caller need to take the responsibility to dispose the handler properly|
|[addUndoSnapshot](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#addUndoSnapshot)|Add undo snapshot, and execute a format callback function|
|[collapseNodes](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#collapseNodes)|Collapse nodes within the given start and end nodes to their common ascenstor node|
|[contains](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#contains)|Check if the node falls in the editor content|
|[deleteNode](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#deleteNode)|Delete a node from editor content|
|[deleteSelectedContent](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#deleteSelectedContent)|Delete selected content|
|[dispose](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#dispose)|Dispose this editor, dispose all plugins and custom data|
|[ensureTypeInContainer](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#ensureTypeInContainer)|Ensure user will type into a container element rather than into the editor content DIV directly|
|[focus](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#focus)|Focus to this editor, the selection was restored to where it was before, no unexpected scroll.|
|[getBlockElementAtNode](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#getBlockElementAtNode)|Get BlockElement at given node|
|[getBlockTraverser](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#getBlockTraverser)|Get a content traverser for current block element start from specified position|
|[getBodyTraverser](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#getBodyTraverser)|Get a content traverser for the whole editor|
|[getContent](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#getContent)|Get current editor content as HTML string|
|[getContentSearcherOfCursor](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#getContentSearcherOfCursor)|Get a text traverser of current selection|
|[getCustomData](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#getCustomData)|Get custom data related to this editor|
|[getDefaultFormat](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#getDefaultFormat)|Get default format of this editor|
|[getDocument](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#getDocument)|Get document which contains this editor|
|[getEditorDomAttribute](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#getEditorDomAttribute)|Get DOM attribute of editor content DIV|
|[getElementAtCursor](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#getElementAtCursor)|Get an HTML element from current cursor position|
|[getFocusedPosition](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#getFocusedPosition)|Get current focused position|
|[getScrollContainer](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#getScrollContainer)|Get the scroll container of the editor|
|[getSelectedRegions](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#getSelectedRegions)|Get impacted regions from selection|
|[getSelectionPath](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#getSelectionPath)|Get current selection in a serializable format It does a live pull on the selection|
|[getSelectionRange](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#getSelectionRange)|Get current selection range from Editor.|
|[getSelectionTraverser](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#getSelectionTraverser)|Get a content traverser for current selection|
|[getStyleBasedFormatState](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#getStyleBasedFormatState)|Get style based format state from current selection|
|[getUndoState](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#getUndoState)|Whether there is an available undo/redo snapshot|
|[hasFocus](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#hasFocus)|Check if focus is in editor now|
|[insertContent](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#insertContent)|Insert HTML content into editor|
|[insertNode](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#insertNode)|Insert node into editor|
|[isDarkMode](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#isDarkMode)|Check if the editor is in dark mode|
|[isDisposed](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#isDisposed)|Get whether this editor is disposed|
|[isEmpty](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#isEmpty)|Check whether the editor contains any visible content|
|[isFeatureEnabled](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#isFeatureEnabled)|Check if the given experimental feature is enabled|
|[isInIME](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#isInIME)|Check if editor is in IME input sequence|
|[isPositionAtBeginning](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#isPositionAtBeginning)|Check if this position is at beginning of the editor.|
|[paste](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#paste)|Paste into editor using a clipboardData object|
|[queryElements](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#queryElements)|Query HTML elements in editor by tag name|
|[redo](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#redo)|Redo next edit operation|
|[replaceNode](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#replaceNode)|Replace a node in editor content with another node|
|[runAsync](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#runAsync)|Run a callback function asynchronously|
|[select](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#select)|Select content by range|
|[setContent](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#setContent)|Set HTML content to this editor|
|[setDarkModeState](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#setDarkModeState)|Set the dark mode state and transforms the content to match the new state|
|[setEditorDomAttribute](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#setEditorDomAttribute)|Set DOM attribute of editor content DIV|
|[triggerContentChangedEvent](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#triggerContentChangedEvent)|Trigger a ContentChangedEvent|
|[triggerPluginEvent](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#triggerPluginEvent)|Trigger an event to be dispatched to all plugins|
|[undo](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ieditor.html#undo)|Undo last edit operation|

### ColorTransformDirection enum

(New in 8.0.0)

Represents the mode of color transformation. [Reference](https://microsoft.github.io/roosterjs/docs/enums/roosterjs_editor_types.colortransformdirection.html)

#### New members:

|Name|Description|
|-|-|
|[DarkToLight](https://microsoft.github.io/roosterjs/docs/enums/roosterjs_editor_types.colortransformdirection.html#DarkToLight)|Transform from dark to light|
|[LightToDark](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.colortransformdirection.html#LightToDark)|Transform from light to dark|

### DarkModeDatasetNames enum

(New in 8.0.0)

Constants string for dataset names used by dark mode. [Reference](https://microsoft.github.io/roosterjs/docs/enums/roosterjs_editor_types.darkmodedatasetnames.html)

#### New members:

|Name|Description|
|-|-|
|[OriginalStyleColor](https://microsoft.github.io/roosterjs/docs/enums/roosterjs_editor_types.darkmodedatasetnames.html#OriginalStyleColor)|Original style text color|
|[OriginalStyleBackgroundColor](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.darkmodedatasetnames.html#OriginalStyleBackgroundColor)|Original style background color|
|[OriginalAttributeColor](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.darkmodedatasetnames.html#OriginalAttributeColor)|Original attribute text color|
|[OriginalAttributeBackgroundColor](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.darkmodedatasetnames.html#OriginalAttributeBackgroundColor)|Original attribute background color|


### EntityClasses enum

(New in 8.0.0)

CSS Class names for Entity. [Reference](https://microsoft.github.io/roosterjs/docs/enums/roosterjs_editor_types.entityclasses.html)

#### New members:

|Name|Description|
|-|-|
|[ENTITY_INFO_NAME](https://microsoft.github.io/roosterjs/docs/enums/roosterjs_editor_types.entityclasses.html#ENTITY_INFO_NAME)|Class name to specify this is an entity|
|[ENTITY_TYPE_PREFIX](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.entityclasses.html#ENTITY_TYPE_PREFIX)|Class name to specify the type of an entity|
|[ENTITY_ID_PREFIX](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.entityclasses.html#ENTITY_ID_PREFIX)|Class name to specify the ID of an entity|
|[ENTITY_READONLY_PREFIX](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.entityclasses.html#ENTITY_READONLY_PREFIX)|Class name to specify if the entity is readonly|

### ExperimentalFeatures enum

(New in 8.0.0)

Experimental feature flags. [Reference](https://microsoft.github.io/roosterjs/docs/enums/roosterjs_editor_types.experimentalfeatures.html)

#### New members:

|Name|Description|
|-|-|
|[ListChain](https://microsoft.github.io/roosterjs/docs/enums/roosterjs_editor_types.experimentalfeatures.html#ListChain)|Enable List Chain for numbering list|
|[MergePastedLine](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.experimentalfeatures.html#MergePastedLine)|When paste, try merge pasted content to the same line with existing content|
|[NewBullet](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.experimentalfeatures.html#NewBullet)|Toggle bullet using VList|
|[NewIndentation](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.experimentalfeatures.html#NewIndentation)|Toggle indentation using VList|
|[NewNumbering](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.experimentalfeatures.html#NewNumbering)|Toggle numbering using VList|
|[PasteWithLinkPreview](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.experimentalfeatures.html#PasteWithLinkPreview)|Try retrieve link preview information when paste|
|[SingleDirectionResize](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.experimentalfeatures.html#SingleDirectionResize)|Resize an image horizontally or vertically|

### GetContentMode enum

(New in 8.0.0)

Represents a mode number to indicate what kind of content to retrieve when call Editor.getContent(). [Reference](https://microsoft.github.io/roosterjs/docs/enums/roosterjs_editor_types.getcontentmode.html)

#### New members:

|Name|Description|
|-|-|
|[CleanHTML](https://microsoft.github.io/roosterjs/docs/enums/roosterjs_editor_types.getcontentmode.html#CleanHTML)|The clean content without any temporary content only for editor.|
|[PlainText](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.getcontentmode.html#PlainText)|Get plain text content only, all format will be ignored|
|[RawHTMLOnly](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.getcontentmode.html#RawHTMLOnly)|Retrieve the raw HTML string in current editor. Temporary content will be included.|
|[RawHTMLWithSelection](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.getcontentmode.html#RawHTMLWithSelection)|Retrieve the raw HTML string in current editor with a selection marker. |


### BeforeCutCopyEvent interface

Provides a chance for plugin to change the content before it is copied from editor. [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.beforecutcopyevent.html)

(New in 8.0.0)

#### New members:

|Name|Description|
|-|-|
|[rawEvent](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.beforecutcopyevent.html#rawEvent)|Raw DOM event|
|[clonedRoot](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.beforecutcopyevent.html#clonedRoot)|An object contains all related data for pasting|
|[range](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.beforecutcopyevent.html#range)|The selection range under cloned root|
|[isCut](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.beforecutcopyevent.html#isCut)|Whether this is a cut event|

### ExtractContentWithDomEvent interface

(New in 8.0.0)

Extract Content with a DOM tree event [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.extractcontentwithdomevent.html)

#### New members:

|Name|Description|
|-|-|
|[clonedRoot](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.extractcontentwithdomevent.html#clonedRoot)|Cloned root element of editor Plugin can change this DOM tree to clean up the markups it added before|
|[eventDataCache](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.extractcontentwithdomevent.html#eventDataCache)|An optional event cache. This will be consumed by event cache API to store some expensive calculation result. So that for the same event across plugins, the result doesn't need to be calculated again|
|[eventType](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.extractcontentwithdomevent.html#eventType)|Type of this event|

### PluginContextMenuEvent interface

(New in 8.0.0)

Represents a PluginEvent wrapping native ContextMenu event [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.plugincontextmenuevent.html)

#### New members:

|Name|Description|
|-|-|
|[items](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.plugincontextmenuevent.html#items)|A callback array to let edtior retrieve context menu itesm related to this event. |

### EditorUndoState interface

(New in 8.0.0)

Specify if editor can undo/redo an editing operation. [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.editorundostate.html)

#### New members: 

|Name|Description|
|-|-|
|[canUndo](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.editorundostate.html#canUndo)|Whether the content can be undone|
|[canRedo](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.editorundostate.html#canRedo)|Whether the content can be redone|

### ExtractClipboardEventOption interface

(New in 8.0.0)

Options for extractClipboardEvent API. [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.extractclipboardeventoption.html)

#### New members: 

|Name|Description|
|-|-|
|[allowLinkPreview](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.extractclipboardeventoption.html#allowLinkPreview)|Whether retrieving value of text/link-preview is allowed|

### IContentTraverser interface

(New in 8.0.0)

Interface of ContentTraverser, provides traversing of content inside editor. [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.icontenttraverser.html)

#### New members: 

|Name|Description|
|-|-|
|[currentBlockElement](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.icontenttraverser.html#currentBlockElement)|Get current block element|
|[currentInlineElement](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.icontenttraverser.html#currentInlineElement)|Get current inline element|
|[getNextBlockElement](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.icontenttraverser.html#getNextBlockElement)|Get next block element|
|[getNextInlineElement](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.icontenttraverser.html#getNextInlineElement)|Get next inline element|
|[getPreviousBlockElement](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.icontenttraverser.html#getPreviousBlockElement)|Get previous block element|
|[getPreviousInlineElement](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.icontenttraverser.html#getPreviousInlineElement)|Get previous inline element|


### IPositionContentSearcher interface

(New in 8.0.0)

Interface of PositionContentSearcher, help search content around a position. [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ipositioncontentsearcher.html)

#### New members: 

|Name|Description|
|-|-|
|[forEachTextInlineElement](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ipositioncontentsearcher.html#forEachTextInlineElement)|Get text section before position till stop condition is met|
|[getInlineElementAfter](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ipositioncontentsearcher.html#getInlineElementAfter)|Get the inline element after position|
|[getInlineElementBefore](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ipositioncontentsearcher.html#getInlineElementBefore)|Get the inline element before position|
|[getNearestNonTextInlineElement](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ipositioncontentsearcher.html#getNearestNonTextInlineElement)|Get first non textual inline element before position|
|[getRangeFromText](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ipositioncontentsearcher.html#getRangeFromText)|Try to get a range matches the given text before the position|
|[getSubStringBefore](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ipositioncontentsearcher.html#getSubStringBefore)|Get X number of chars before position|
|[getWordBefore](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ipositioncontentsearcher.html#getWordBefore)|Get the word before position|

### RegionBase interface

(New in 8.0.0)

Represents a DOM region. [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.regionbase.html)

#### New members: 

|Name|Description|
|-|-|
|[nodeAfter](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.regionbase.html#nodeAfter)|A node to define the ending boundary of this region|
|[nodeBefore](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.regionbase.html#nodeBefore)|A node to define the beginning boundary of this region|
|[rootNode](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.regionbase.html#rootNode)|Root node of this region|
|[skipTags](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.regionbase.html#skipTags)|Tags that child elements will be skipped|

### BuildInEditFeature interface

(New in 8.0.0)

RoosterJs build in content edit feature [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.buildineditfeature.html)

#### New base interfaces:

|Name|Description|
|-|-|
|[GenericContentEditFeature](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.GenericContentEditFeature.html)|Generic ContentEditFeature interface|

#### New members:

|Name|Description|
|-|-|
|[defaultDisabled](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.buildineditfeature.html#defaultDisabled)|Whether this edit feature is disabled by default|

### PluginWithState interface

(New in 8.0.0)

An editor plugin which have a state object stored on editor core so that editor and core api can access it [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.pluginwithstate.html)

#### New members:

|Name|Description|
|-|-|
|[getState](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.pluginwithstate.html#getState)|Get plugin state object|

### ContentEditFeatureSettings inteface

(New in 8.0.0)

A list to specify whether each of the listed content edit features is enabled [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.contenteditfeaturesettings.html)

#### New base interfaces:

|Name|Description|
|-|-|
|[ListFeatureSettings](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ListFeatureSettings.html)|Settings for list features|
|[QuoteFeatureSettings](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.QuoteFeatureSettings.html)|Settings for quote features|
|[TableFeatureSettings](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.TableFeatureSettings.html)|Settings for table features|
|[StructuredNodeFeatureSettings](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.StructuredNodeFeatureSettings.html)|Settings for structured node features|
|[AutoLinkFeatureSettings](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.AutoLinkFeatureSettings.html)|Settings for auto link features|
|[ShortcutFeatureSettings](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.ShortcutFeatureSettings.html)|Settings for shortcut features|
|[CursorFeatureSettings](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.CursorFeatureSettings.html)|Settings for cursor features|
|[MarkdownFeatureSettings](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.MarkdownFeatureSettings.html)|Settings for mark down features|
|[EntityFeatureSettings](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.EntityFeatureSettings.html)|Settings for entity features|

### AutoLinkFeatureSettings interface

(New in 8.0.0)

Settings for auto link features [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.autolinkfeaturesettings.html)

#### New members:

|Name|Description|
|-|-|
|[autoLink](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.autolinkfeaturesettings.html#autoLink)|When press Space or Enter after a hyperlink-like string, convert the string to a hyperlink|
|[unlinkWhenBackspaceAfterLink](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.autolinkfeaturesettings.html#unlinkWhenBackspaceAfterLink)|Unlink when backspace right after a hyperlink|

### CursorFeatureSettings interface

(New in 8.0.0)

Settings for cursor features [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.cursorfeaturesettings.html)

#### New members:

|Name|Description|
|-|-|
|[noCycleCursorMove](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.cursorfeaturesettings.html#noCycleCursorMove)|Chrome may make the cursor move the then end of document if press Ctrl+Left at the beginning of document Let's disable this behaivor|

### EntityFeatureSettings interface

(New in 8.0.0)

Settings for entity features [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.entityfeaturesettings.html)

#### New members:

|Name|Description|
|-|-|
|[backspaceAfterEntity](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.entityfeaturesettings.html#backspaceAfterEntity)|A content edit feature to trigger EntityOperation event with operation "RemoveFromEnd" when user press BACKSPACE right after an entity|
|[clickOnEntity](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.entityfeaturesettings.html#clickOnEntity)|A content edit feature to trigger EntityOperation event with operation "Click" when user clicks on a readonly entity.|
|[deleteBeforeEntity](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.entityfeaturesettings.html#deleteBeforeEntity)|A content edit feature to trigger EntityOperation event with operation "RemoveFromStart" when user press DELETE right after an entity|
|[enterBeforeReadonlyEntity](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.entityfeaturesettings.html#enterBeforeReadonlyEntity)|A content edit feature to split current line into two lines at the cursor when user presses ENTER right before a readonly entity.|
|[escapeFromEntity](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.entityfeaturesettings.html#escapeFromEntity)|A content edit feature to trigger EntityOperation event with operation "Escape" when user presses ESC on a readonly entity.|

### ListFeatureSettings interface

(New in 8.0.0)

Settings for list features [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.listfeaturesettings.html)

#### New members:

|Name|Description|
|-|-|
|[autoBullet](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.listfeaturesettings.html#autoBullet)|When press space after an asterik or number in an empty line, toggle bullet/numbering|
|[indentWhenTab](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.listfeaturesettings.html#indentWhenTab)|When press Tab in a list, indent current list item|
|[maintainListChain](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.listfeaturesettings.html#maintainListChain)|When edit with lists, maintain the list numbers of list chain|
|[mergeInNewLineWhenBackspaceOnFirstChar](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.listfeaturesettings.html#mergeInNewLineWhenBackspaceOnFirstChar)|When press Backspace on first char in a list, make current item a new line of previous list item|
|[outdentWhenBackspaceOnEmptyFirstLine](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.listfeaturesettings.html#outdentWhenBackspaceOnEmptyFirstLine)|When press BaskSpace on empty line which is the first item of a list, outdent current list item|
|[outdentWhenEnterOnEmptyLine](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.listfeaturesettings.html#outdentWhenEnterOnEmptyLine)|When press Enter on empty line in a list, outdent current list item|
|[outdentWhenShiftTab](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.listfeaturesettings.html#outdentWhenShiftTab)|When press Shift+Tab in a list, outdent current list item|

### MarkdownFeatureSettings interface

(New in 8.0.0)

Settings for mark down features [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.markdownfeaturesettings.html)

#### New members:

|Name|Description|
|-|-|
|[markdownBold](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.markdownfeaturesettings.html#markdownBold)|When typing text surrounded by '*', the symbols will be removed and the text will be bolded.|
|[markdownInlineCode](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.markdownfeaturesettings.html#markdownInlineCode)|When typing text surrounded by '`', the symbols will be removed and the text will be wrapped in a code tag.|
|[markdownItalic](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.markdownfeaturesettings.html#markdownItalic)|When typing text surrounded by '_', the symbols will be removed and the text will be italicized.|
|[markdownStrikethru](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.markdownfeaturesettings.html#markdownStrikethru)|When typing text surrounded by '~', the symbols will be removed and the text will be striked through.|

### QuoteFeatureSettings interface

(New in 8.0.0)

Settings for quote features [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.quotefeaturesettings.html)

#### New members:

|Name|Description|
|-|-|
|[unquoteWhenBackspaceOnEmptyFirstLine](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.quotefeaturesettings.html#unquoteWhenBackspaceOnEmptyFirstLine)|When press BAckspace on empty line which is the first line of a blockquote, unquote current line|
|[unquoteWhenEnterOnEmpty](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.quotefeaturesettings.html#unquoteWhenEnterOnEmpty)|When press Enter on empty line in a blockquote, unquote current line|

### ShortcutFeatureSettings interface

(New in 8.0.0)

Settings for shortcut features [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.shortcutfeaturesettings.html)

#### New members:

|Name|Description|
|-|-|
|[defaultShortcut](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.shortcutfeaturesettings.html#defaultShortcut)|Respond to default common keyboard short, i.e. Ctrl+B, Ctrl+I, Ctrl+U, Ctrl+Z, Ctrl+Y|

### StructuredNodeFeatureSettings interface

(New in 8.0.0)

Settings for structured node features [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.structurednodefeaturesettings.html)

#### New members:

|Name|Description|
|-|-|
|[insertLineBeforeStructuredNodeFeature](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.structurednodefeaturesettings.html#insertLineBeforeStructuredNodeFeature)|When press Enter at the beginning of first structured element (table, list) and there isn't line before the position we create a new line before so that user got a chance to enter content before the table or list|

### TableFeatureSettings interface

(New in 8.0.0)

Settings for table features [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.tablefeaturesettings.html)

#### New members:

|Name|Description|
|-|-|
|[tabInTable](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.tablefeaturesettings.html#tabInTable)|When press TAB or SHIFT+TAB key in table cell, jump to next/previous table cell|
|[upDownInTable](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.tablefeaturesettings.html#upDownInTable)|When press Up or Down in table cell, jump to the table cell above/below|

### DOMEventPluginState interface

(New in 8.0.0)

The state object for DOMEventPlugin [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.domeventpluginstate.html)

#### New members:

|Name|Description|
|-|-|
|[contextMenuProviders](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.domeventpluginstate.html#contextMenuProviders)|Context menu providers, that can provide context menu items|
|[isInIME](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.domeventpluginstate.html#isInIME)|Whether editor is in IME input sequence|
|[scrollContainer](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.domeventpluginstate.html#scrollContainer)|Scroll container of editor|
|[selectionRange](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.domeventpluginstate.html#selectionRange)|Cached selection range|
|[stopPrintableKeyboardEventPropagation](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.domeventpluginstate.html#stopPrintableKeyboardEventPropagation)|stop propagation of a printable keyboard event|

### EditPluginState interface

(New in 8.0.0)

The state object for EditPlugin [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.editpluginstate.html)

#### New members:

|Name|Description|
|-|-|
|[features](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.editpluginstate.html#features)|All content edit features sorted by their keys|

### EntityPluginState interface

(New in 8.0.0)

The state object for EntityPlugin [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.entitypluginstate.html)

#### New members:

|Name|Description|
|-|-|
|[clickingPoint](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.entitypluginstate.html#clickingPoint)|Last clicking point when mouse down event happens|
|[knownEntityElements](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.entitypluginstate.html#knownEntityElements)|All known entity elements|

### LifecyclePluginState interface

(New in 8.0.0)

The state object for LifecyclePlugin [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.lifecyclepluginstate.html)

#### New members:

|Name|Description|
|-|-|
|[customData](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.lifecyclepluginstate.html#customData)|Custom data of this editor|
|[defaultFormat](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.lifecyclepluginstate.html#defaultFormat)|Default format of this editor|
|[experimentalFeatures](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.lifecyclepluginstate.html#experimentalFeatures)|Enabled experimental features|
|[isDarkMode](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.lifecyclepluginstate.html#isDarkMode)|Whether editor is in dark mode|
|[onExternalContentTransform](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.lifecyclepluginstate.html#onExternalContentTransform)|External content transform function to help do color transform for existing content|

### PendingFormatStatePluginState interface

(New in 8.0.0)

The state object for PendingFormatStatePlugin [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.pendingformatstatepluginstate.html)

#### New members:

|Name|Description|
|-|-|
|[pendableFormatPosition](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.pendingformatstatepluginstate.html#pendableFormatPosition)|The position of last pendable format state changing|
|[pendableFormatState](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.pendingformatstatepluginstate.html#pendableFormatState)|Current pending format state|

### UndoPluginState interface

(New in 8.0.0)

The state object for UndoPlugin [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.undopluginstate.html)

#### New members:

|Name|Description|
|-|-|
|[autoCompletePosition](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.undopluginstate.html#autoCompletePosition)|Position after last auto complate. Undo autoComplete only works if the current position matches this one|
|[hasNewContent](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.undopluginstate.html#hasNewContent)|Whether there is new content change after last undo snapshot is taken|
|[isNested](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.undopluginstate.html#isNested)|If addUndoSnapshot() is called nested in another one, this will be true|
|[isRestoring](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.undopluginstate.html#isRestoring)|Whether restoring of undo snapshot is in proguress.|
|[snapshotsService](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.undopluginstate.html#snapshotsService)|Snapshot service for undo, it helps handle snapshot add, remove and retrive|

### PredefinedCssMap type

(New in 8.0.0)

A map of predefined CSS styles for elements [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#predefinedcssmap)

### DOMEventHandlerFunction type

(New in 8.0.0)

Handler function type of DOM event [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#domeventhandlerfunction)

### DOMEventHandlerObject interface

(New in 8.0.0)

DOM event handler object with mapped plugin event type and handler function [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.domeventhandlerobject.html)

#### New members:

|Name|Description|
|-|-|
|[beforeDispatch](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.domeventhandlerobject.html#beforeDispatch)|Handler function. Besides the mapped plugin event type, this function will also be triggered when correlated DOM event is fired|
|[pluginEventType](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.domeventhandlerobject.html#pluginEventType)|Type of pluign event. The DOM event will be mapped with this plugin event type|

### DOMEventHandler type

(New in 8.0.0)

Combined event handler type with all 3 posibilities [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#domeventhandler)

### PluginState type

(New in 8.0.0)

Auto-calculated State object type for plugin with states [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#pluginstate)


### AddUndoSnapshot type

(New in 8.0.0)

Call an editing callback with adding undo snapshots around [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#addundosnapshot)

### AttachDomEvent type

(New in 8.0.0)

Attach a DOM event to the editor content DIV [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#attachdomevent)

### GetContent type

(New in 8.0.0)

Get current editor content as HTML string [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#getcontent)

### RestoreUndoSnapshot type

(New in 8.0.0)

Restore an undo snapshot into editor [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#restoreundosnapshot)

### SetContent type

(New in 8.0.0)

Set HTML content to this editor. All existing content will be replaced. A ContentChanged event will be triggered if triggerContentChangedEvent is set to true [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#setcontent)

### TransformColor type

(New in 8.0.0)

Edit and transform color of elements between light mode and dark mode [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_types.html#transformcolor)

## Modified existing types/interfaces/enums

### Keys enum

Key numbers common used keys. [Reference](https://microsoft.github.io/roosterjs/docs/enums/roosterjs_editor_types.keys.html)

#### New members:

|Name|Description|
|-|-|
|[PAGEUP](https://microsoft.github.io/roosterjs/docs/enums/roosterjs_editor_types.keys.html#PAGEUP)|PageUp key|
|[CONTENTCHANGED](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.keys.html#CONTENTCHANGED)|A virtual key mapped to ContentChanged event|
|[RANGE](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.keys.html#RANGE)|A virtual key mapped to a key operation when a range is selected|
|[Ctrl](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.keys.html#Ctrl)|Ctrl key|
|[Meta](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.keys.html#Meta)|Meta key|
|[Shift](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.keys.html#Shift)|Shift key|


### ChangeSource enum

Predefined change sources. [Reference](https://microsoft.github.io/roosterjs/docs/enums/roosterjs_editor_types.changesource.html)

#### New members:

|Name|Description|
|-|-|
|[SwitchToDarkMode](https://microsoft.github.io/roosterjs/docs/enums/roosterjs_editor_types.changesource.html#SwitchToDarkMode)|Editor is switched to dark mode, content color is changed|
|[SwitchToLightMode](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.changesource.html#SwitchToLightMode)|Editor is switched to light mode, content color is changed|
|[ListChain](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.changesource.html#ListChain)|List chain reorganized numbers of lists|

### BeforePasteEvent

Provides a chance for plugin to change the content before it is pasted into editor. [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.beforepasteevent.html)

#### Removed members:

|Name|Description|
|-|-|
|pasteOption|To change paste option, handle BeforePasteEvent and replace the DOM tree in BeforePasteEvent.fragment to be whatever we want|

### PluginEventType enum

Editor plugin event type enum. [Reference](https://microsoft.github.io/roosterjs/docs/enums/roosterjs_editor_types.plugineventtype.html)

#### New members:

|Name|Description|
|-|-|
|[BeforeCutCopy](https://microsoft.github.io/roosterjs/docs/enums/roosterjs_editor_types.plugineventtype.html#BeforeCutCopy)|Before Paste event, provide a chance to change copied content|
|[ContextMenu](https://microsoft.github.io/roosterjs/docs/enums/roosterjs_editor_types.plugineventtype.html#ContextMenu)|HTML ContextMenu event|

### ClipboardData interface

An object contains all related data for pasting. [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.clipboarddata.html)

#### New members:

|Name|Description|
|-|-|
|[linkPreview](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.clipboarddata.html#linkPreview)|Link Preview information provided by Edge|

### Entity interface

Represents an entity in editor. [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.entity.html)

#### Renamed members:

|Old Name|New Name|Description|
|-|-|-|
|contentNode|[wrapper](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.entity.html#wrapper)|The wrapper DOM node of this entity which holds the info CSS classes of this entity|

### FormatState interface

The format state of a given node. [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.formatstate.html)

#### Removed members:

|Name|Description|
|-|-|
|canUndo|Moved to [EditorUndoState](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.editorundostate.html) interface|
|canRedo|Moved to [EditorUndoState](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.editorundostate.html) interface|

#### New base interfaces:

|Name|Description|
|-|-|
|[EditorUndoState](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.editorundostate.html)|Specify if editor can undo/redo an editing operation|

### Region interface

Represents a DOM region with selection information. [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.region.html)

#### New base interfaces:

|Name|Description|
|-|-|
|[RegionBase](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.regionbase.html)|Represents a DOM region|

#### Removed members:

|Name|Description|
|-|-|
|nodeAfter|Moved to [RegionBase](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.regionbase.html) interface|
|nodeBefore|Moved to [RegionBase](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.regionbase.html) interface|
|rootNode|Moved to [RegionBase](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.regionbase.html) interface|
|skipTags|Moved to [RegionBase](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.regionbase.html) interface|

### Snapshots interface

Represents a data structure of snapshots, this is usually used for undo snapshots. [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.snapshots.html)

#### New members: 

|Name|Description|
|-|-|
|[autoCompleteIndex](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.snapshots.html#autoCompleteIndex)|Index of snapshot added before an auto complete action|

### HtmlSanitizerOptions interface

Options for HtmlSanitizer [Reference](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.htmlsanitizeroptions.html)

#### New members:

|Name|Description|
|-|-|
|[additionalPredefinedCssForElement](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.htmlsanitizeroptions.html#additionalPredefinedCssForElement)|Additional predefined CSS for element|
|[additionalTagReplacements](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.htmlsanitizeroptions.html#additionalTagReplacements)|Additional tag replacement, to allow replace a tag to another name, or remove it.|
|[unknownTagReplacement](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.htmlsanitizeroptions.html#unknownTagReplacement)|Define a replacement tag name of unknown tags. |

#### Removed members:

|Name|Description|
|-|-|
|allowPreserveWhiteSpace|Use additionalPredefinedCssForElement instead|
|additionalAllowedTags|Use additionalTagReplacements instead|

#### Renamed members:

|Old Name|New Name|Description|
|-|-|-|
|styleCallbacks|[cssStyleCallbacks](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.htmlsanitizeroptions.html#styleCallbacks)|Callbacks for CSS styles|
|additionalAllowAttributes|[additionalAllowedAttributes](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.htmlsanitizeroptions.html#additionalAllowAttributes)|Allowed HTML attributes in addition to default attributes|
