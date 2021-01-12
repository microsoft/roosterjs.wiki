# Changes in RoosterJs 8.0.0

In RoosterJs 8.0.0, we have some interface/API changes, as a full changed list, checkout links at the bottom of this doc.

## Major changes

### Move/extract types into roosterjs-editor-types package

Now, all public types/interfaces/enums are moved into roosterjs-editor-types package. If your program need to reference any of them, you just need to reference to this package without importing code from other packages and typescript can do strong-type check since you already have all type information. You only need to reference to other packages when you need to call functions or create instance of classes from them.

### DarkMode
   new enum
   new event
   new dataset names
   deleted DarkModeOptions
### Entity API
### Experimental features
### Editor API changes
   getContent()
### Cut/Copy/Paste
   Merge ClipboardData and ClipboardItem, support EdgeLinkPreview, remove PasteOption
   BeforeCutCopyEvent
### Context menu
### Auto complete

## Interface and API changes

[roosterjs-editor-types](RoosterJs-8-types) package

[roosterjs-editor-dom](RoosterJs-8-dom) package

[roosterjs-editor-core](RoosterJs-8-core) package

[roosterjs-editor-api](RoosterJs-8-api) package

[roosterjs-editor-plugins](RoosterJs-8-plugins) package


