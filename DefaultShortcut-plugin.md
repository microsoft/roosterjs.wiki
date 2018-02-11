Go back to [Built-in plugins](Built-in-plugins)

DefaultShortcut provides some basic keyboard shortcuts for editor. Once this plugin is loaded by editor, user can use keyboard shortcuts such as Ctrl+Z, Ctrl+Y, Ctrl+/, ... to accelerate the operations. 

### Create editor instance

DefaultShortcut is a built-in plugin of RoosterJs. When you create an editor with [createEditor() API](Create-an-editor-using-createEditor()-API), this plugin is already included.

To manually create an instance of this plugin, you can use its constructor without any parameter:

```typescript
let defaultShortPlugin = new DefaultShort();
```

This plugin will provide the following keyboard shortcuts:

| Functionality      	| Windows shortcut 	| Mac shortcut    	|
|--------------------	|------------------	|-----------------	|
| Toggle Bold        	| Ctrl+B           	| Command+B       	|
| Toggle Italic      	| Ctrl+I           	| Command+I       	|
| Toggle Underline   	| Ctrl+U           	| Command+U       	|
| Undo               	| Ctrl+Z           	| Command+Z       	|
| Redo               	| Ctrl+Y           	| Command+Shift+Z 	|
| Toggle bullet list 	| Ctrl+.           	| Command+.       	|
| Toggle number list 	| Ctrl+/           	| Command+/       	|


### More info

**Package:** roosterjs-editor-plugins

**Support from:** 6.0.0

**Source code:** [DefaultShortcut.ts](https://github.com/Microsoft/roosterjs/blob/master/packages/roosterjs-editor-plugins/lib/DefaultShortcut/DefaultShortcut.ts)