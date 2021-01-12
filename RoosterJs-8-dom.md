# Changes in roosterjs-editor-dom package in RoosterJs 8.0.0

## Removed interfaces/types

### NodeBlockElement class

(Removed from 8.0.0)

This class still exists, but it was made as private. Using [BlockElement](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.blockelement.html) interface instead.

### StartEndBlockElement class

(Removed from 8.0.0)

This class still exists, but it was made as private. Using [BlockElement](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.blockelement.html) interface instead.

### isRtl function

(Removed from 8.0.0)

### adjustNodeInsertPosition function

(Removed from 8.0.0)

It is only used by core API insertNode, so integrate it with the core API.

### getRangeFromSelectionPath function

(Removed from 8.0.0)

Use [setHtmlWithSelectionPath](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#sethtmlwithselectionpath) instead.

## Interfaces/Types moved from other packages

### safeInstanceOf function

(Moved from roosterjs-cross-window package)

Check if the given object is instance of the target type [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#safeinstanceof)

### HtmlSanitizer class

(Moved from roosterjs-html-santizier package)

Provide the ability to sanitize given HTML with specified options [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#canundoautocomplete)

### getEntityFromElement function

(Moved from roosterjs-editor-plugins package)

Get Entity object from an entity root element [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#getentityfromelement)

### cacheGetEventData function

(Moved from roosterjs-editor-core package)

Gets the cached event data by cache key from event object if there is already one. Otherwise, call getter function to create one, and cache it. [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#cachegeteventdata)

### clearEventDataCache function

(Moved from roosterjs-editor-core package)

Clear a cached object by its key from an event object [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#cleareventdatacache)

### isModifierKey function

(Moved from roosterjs-editor-core package)

Returns true when the event was fired from a modifier key, otherwise false [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#ismodifierkey)

### isCharacterValue function

(Moved from roosterjs-editor-core package)

eturns true when the event was fired from a key that produces a character value [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#ischaractervalue)

## Interfaces/Types moved to other packages

### VCell interface

(Moved to roosterjs-editor-types package)

## New types/interfaces/enums

### arrayPush function

(New in 8.0.0)

A type-safe wrapper for Array.prototype.push.apply() [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#arraypush)

### readFile function

(New in 8.0.0)

Read a file object and invoke a callback function with the data url of this file [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#readfile)

### VListChain class

(New in 8.0.0)

Represent a chain of list nodes.  [Reference](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_dom.vlistchain.html)

#### New members:

|Name|Description|
|-|-|
|[canAppendAtCursor](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_dom.vlistchain.html#canAppendAtCursor)|Check if a list with the given start number can be appended next to the last list before cursor|
|[commit](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_dom.vlistchain.html#commit)|After change the lists, commit the change to all lists in this chain to update the list number, and clear the temporary dataset values added to list node|
|[createVListAtBlock](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_dom.vlistchain.html#createVListAtBlock)|Create a VList to wrap the block of the given node, and append to current chain|
|[createListChains](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_dom.vlistchain.html#createListChains)|Create an array of VListChain from current region in editor|

### getSelectionRangeInRegion function

(New in 8.0.0)

Get the selection range in the given region [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#getselectionrangeinregion)

### mergeBlocksInRegion function

(New in 8.0.0)

Merge a BlockElement of given node after another node [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#mergeblocksinregion)

### addRangeToSelection function

(New in 8.0.0)

Add the given range into selection of the given document [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#addrangetoselection)

### deleteSelectedContent function

(New in 8.0.0)

Delete selected content, and return the new positon to select [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#deleteselectedcontent)

### addSnapshot function

(New in 8.0.0)

Add a new snapshot to the given snapshots data structure [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#addsnapshot)

#### New parameters:
|Name|Description|
|-|-|
|isAutoCompleteSnapshot|Whether this is a snapshot before auto complete action|

### canUndoAutoComplete function

(New in 8.0.0)

Whether there is a snapshot added before auto complete and it can be undone now [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#canundoautocomplete)

### commitEntity function

(New in 8.0.0)

Commit information of an entity (type, isReadonly, id) into the wrapper node as CSS Classes [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#commitentity)

### getStyles function

(New in 8.0.0)

Get CSS styles of a given element in name-value pair format [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#getstyles)

### setStyles function

(New in 8.0.0)

Set styles to an HTML element. If styles are empty, remove 'style' attribute [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#setstyles)

## Modified existing types/interfaces/enums

### ContentTraverser class

Traversing of content inside editor [Reference](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_dom.contenttraverser.html)

#### New base interfaces:

|Name|Description|
|-|-|
|[IContentTraverser](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.IContentTraverser.html)|Interface of ContentTraverser, provides traversing of content inside editor.|

### PositionContentSearcher class

The class that helps search content around a position [Reference](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_dom.positioncontentsearcher.html)

#### New base interfaces:

|Name|Description|
|-|-|
|[IPositionContentSearcher](https://microsoft.github.io/roosterjs/docs/interfaces/roosterjs_editor_types.IPositionContentSearcher.html)|The interface that helps search content around a position|

### extractClipboardEvent function

Extract a Clipboard event [Reference](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_dom.html#extractclipboardevent)

#### New parameters:

|Name|Description|
|-|-|
|options|An optional option to customize the behavior|

### VList class

Represent a bullet or a numbering list [Reference](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_dom.vlist.html)

#### New members:

|Name|Description|
|-|-|
|[getLastItemNumber](https://microsoft.github.io/roosterjs/docs/classes/roosterjs_editor_dom.vlist.html#getLastItemNumber)|Get list number of the last item in this VList. If there is no order list item, result will be undefined|

#### Removed members:

|Name|Description|
|-|-|
|getFirstOrLastNode|No need to have it|
