Go back to [Built-in plugins](Built-in-plugins)

Paste plugin handles browser onpaste event, do necessary content filtering and formatting, broadcast event to allow other plugins have chance to modify the pasting content, and finally paste content into editor.

## Create plugin instance

`Paste` is a built-in plugin of RoosterJs. When you create an editor with [createEditor() API](Create-an-editor-using-createEditor()-API), this plugin is already included.

To manually create an instance of this plugin, you can use its constructor:

```typescript
constructor(private useDirectPaste?: boolean);
```

## Parameters

`Paste` plugin has one optional parameter: useDirectPaste. This is an experiment parameter and might be removed in newer versions. By default Paste plugin will get the pasted content by leveraging browser built-in pasting behavior. However this behavior has some issue when process some special content such as content from Microsoft Office products, or the content is including some global CSS styles. To override this behavior, you can set useDirectPaste parameter to true then Paste plugin will get pasted content directly from clipboard.

After get pasted content, Paste plugin do the following preprocess steps:

1. Filter out unsafe HTML
2. Convert global CSS to inline CSS
3. Do some content replacement for better further processing
4. Trigger BeforePasteEvent to allow plugins modify the content to be pasted (See below)

## Event

### BeforePasteEvent
After preprocessing of HTML content, Paste plugin will trigger BeforePasteEvent. Other plugins can handle this event to make any modification to the content before it is pasted. Paste plugin itself also handle this event to process the content copied from Microsoft Office products.

```typescript
interface ClipboardData {
    snapshotBeforePaste: string;
    originalFormat: DefaultFormat;
    image: File;
    text: string;
    html: string;
}

const enum PasteOption {
    PasteHtml = 0,
    PasteText = 1,
    PasteImage = 2,
}

interface BeforePasteEvent extends PluginEvent {
    clipboardData: ClipboardData;
    fragment: DocumentFragment;
    pasteOption: PasteOption;
}
```

`clipboardData`: It is an object contains all related data for pasting, including:

* `snapshotBeforePaste`: An editor content snapshot before pasting happens. This is used for changing paste format (see below)
* `originalFormat`: The format state at cursor before pasting. This is used for changing paste format (see below)
* `image`: If the copied data contains image format, this will be the image blob. Otherwise it is null.
* `text`: If the copied data contains plain text format, this will be the plain text string. Otherwise it is null.
* `html`: If the copied data contains HTML format, this will be the html string. Otherwise it is null.

`fragment`: While `clipboardData` contains all raw data from clipboard, here `fragment` is an HTML Document Fragment which will be inserted into content if pasteOption is set to PasteHtml, otherwise it will be an empty fragment. Plugins can modify this fragment and write back its HTML string to clipboardData. Then the fianl result will be the modified content of fragment.

`pasteOption`: There are 3 options for pasteing: html, text and image. Paste plugin will determine one of these options before triggering BeforePasteEvent according to the content in clipboard. Plugins can also change the option. For example, sometimes when pasting an inline image, we may want to upload the image first and then paste the image with url to retrieve final image from server. Then we can handle BeforePasteEvent, get the image blob, change its pasteOption to HTML, and add a placeholder HTML element to fragment, and upload the blob. After image is uploaded and url is generated, we can replace the placeholder with the image url:

```typescript
onPluginEvnet(event: PluginEvent) {
    // Check if the event is BeforePasteEvent
    if (event.eventType == PluginEventType.BeforePaste) {
        let beforePasteEvent = <BeforePasteEvent>event;
        
        // Check if pasting image
        if (beforePasteEvent.pasteOption == PasteOption.PasteImage) {
            
            // Get image blob
            let image = beforePasteEvent.clipboardData.image;

            // Get placeholder DOM node
            let placeholder = this.createPlaceholder(image);

            // Modify the pasting content and option
            beforePasteEvent.fragment.appendChild(placeholder);
            beforePasteEvent.clipboardData.html = placeholder.outerHTML;
            beforePasteEvent.pasteOption = PasteOption.PasteHtml;

            // Start upload image and handle async result
            this.uploadImage(image).then((url: string) => {
                
                // Check editor availability in async callback
                if (this.editor) {
                    
                    // Create final IMG node
                    let img = this.editor.getDocument().createElement('img') as HTMLImageElement;
                    img.src = url;
                    this.editor.replaceNode(placeholder, img);
                }
            });
        }
    }
}

private createPlaceholder(img: File): Node { ... }

private async uploadImage(img: File): Promise<string> { ... }
```

### ContentChangedEvent

BeforePasteEvent is fired before paste happens, while ContentChangedEvent is fired after paste finishes. The change source of ContentChangedEvent for pasting is 'Paste' (ChangeSource.Paste). The data for this event will be the clipboardData. Plugin can handle this event to change paste format. (See below)

## Change pasting format

Paste plugin supports 3 different pasting format:

1. PasteOriginal (Default behavior)
2. PasteText
3. PasteAndMergeFormat

```typescript
    // Paste with original format
    public pasteOriginal(clipboardData: ClipboardData);

    // Paste plain text in current format
    public pasteText(clipboardData: ClipboardData);

    // Paste and keep the original content structure, but apply current format
    public pasteAndMergeFormat(clipboardData: ClipboardData);
```

Once pasting finishes, we can handle the ContentChangedEvent with source equal to Paste to get clipboardData, then we can call these 3 methods to change the paste format:

```typescript
onPluginEvent(event: PluginEvent) {
    if (event.eventType == PluginEventType.ContentChanged) {
        let contentChangedEvent = <ContentChangedEvent>event;

        if (contentChangedEvent.source == ChangeSource.Paste) {
            let clipboardData = <ClipboardData>contentChangedEvent.data;

            // Handle the event to allow user choose a paste format
        }
    }
}
```

Note that these 3 methods are always available to be invoked as long as a valid clipboardData is provided. However, once the content is changed by user after pasting, we should not invoke these methods with the old clipboardData any more since the snapshot there is out of date. Calling these method in that case will lose the new content user just entered.

## More info

**Package:** roosterjs-editor-plugins

**Support from:** 6.6.0

**Source code:** [Hyperlink.ts](https://github.com/Microsoft/roosterjs/blob/master/packages/roosterjs-editor-plugins/lib/Paste/Paste.ts)
