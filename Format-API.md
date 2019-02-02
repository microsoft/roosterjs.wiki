RoosterJs provides more than 20 format APIs to help proceed the format actions. They are living in roosterjs-editor-api package. Here's a list of what we have currently:

### [clearBlockFormat](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#clearblockformat)

Clear all formats of selected blocks. When selection is collapsed, only clear format of current block.

### [clearFormat](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#clearformat)

Clear the format in current selection, after cleaning, the format will be changed to default format. The format that get cleaned include B/I/U/font name/ font size/text color/background color/align left/align right/align center/superscript/subscript.

### [createLink](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#createlink)

Insert a hyperlink at cursor. When there is a selection, hyperlink will be applied to the selection, otherwise a hyperlink will be inserted to the cursor position.

### [insertImage](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#insertimage)

Insert an image to editor at current selection

### [insertTable](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#inserttable)

Insert table into editor at current selection

### [removeLink](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#removelink)

Remove link at selection. If no links at selection, do nothing. If selection contains multiple links, all of the link styles will be removed. If only part of a link is selected, the whole link style will be removed.

### [setAlignment](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#setalignment)

Set content alignment to left, center or right.

### [setBackgroundColor](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#setbackgroundcolor)

Set background color at current selection

### [setDirection](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#setdirection)

Change direction for the blocks/paragraph at selection to either from lef to right, or from right to left.

### [setFontName](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#setfontname)

Set font name at selection.

### [setFontSize](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#setfontsize)

Set font size at selection.

### [setImageAltText](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#setimagealttext)

Set image alt text for all selected images at selection. If no images is contained in selection, do nothing. The alt attribute provides alternative information for an image if a user for some reason cannot view it (because of slow connection, an error in the src attribute, or if the user uses a screen reader).

### [setIndentation](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#setindentation)

Set indentation at selection. If selection contains bullet/numbering list, increase/decrease indentation will increase/decrease the list level by one.

### [setTextColor](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#settextcolor)

Set text color at selection.

### [toggleBlockQuote](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#toggleblockquote)

Toggle blockquote at selection, if selection already contains any blockquoted elements, the blockquoted elements will be unblockquoted and other elements will take no affect.

### [toggleBold](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#togglebold)

Toggle bold at selection. If selection is collapsed, it will only affect the following input after caret. If selection contains only bold text, the bold style will be removed. If selection contains only normal text, bold style will be added to the whole selected text. If selection contains both bold and normal text, bold stle will be added to the whole selected text.

### [toggleBullet](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#togglebullet)

Toggle bullet at selection. If selection contains bullet in deep level, toggle bullet will decrease the bullet level by one. If selection contains number list, toggle bullet will convert the number list into bullet list. If selection contains both bullet/numbering and normal text, the behavior is decided by corresponding browser execCommand API.

### [toggleCodeBlock](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#togglecodeblock)

Toggle code block at selection, if selection already contains any code blocked elements, the code block elements will be no longer be code blocked and other elements will take no affect

### [toggleHeader](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#toggleheader)

Toggle header at selection to be h1, h2, ... , h6 or not a header.

### [toggleItalic](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#toggleitalic)

Toggle italic at selection. If selection is collapsed, it will only affect the input after caret. If selection contains only italic text, the italic style will be removed. If selection contains only normal text, italic style will be added to the whole selected text. If selection contains both italic and normal text, italic stlye will be added to the whole selected text.

### [toggleNumbering](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#togglenumbering)

Toggle numbering at selection. If selection contains numbering in deep level, toggle numbering will decrease the numbering level by one. If selection contains bullet list, toggle numbering will convert the bullet list into number list. If selection contains both bullet/numbering and normal text, the behavior is decided by corresponding realization of browser execCommand API.

### [toggleStrikethrough](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#togglestrikethrough)

Toggle strikethrough at selection. If selection is collapsed, it will only affect the input after caret. If selection contains only strikethrough text, the strikethrough style will be removed. If selection contains only normal text, strikethrough style will be added to the whole selected text. If selection contains both strikethrough and normal text, strikethrough stlye will be added to the whole selected text.

### [toggleSubscript](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#togglesubscript)

Toggle subscript at selection. If selection is collapsed, it will only affect the input after caret. If selection contains only subscript text, the subscript style will be removed. If selection contains only normal text, subscript style will be added to the whole selected text. If selection contains both subscript and normal text, the subscript style will be removed from whole selected text. If selection contains any superscript text, the behavior is determined by corresponding realization of browser.

### [toggleSuperscript](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#togglesuperscript)

 Toggle superscript at selection. If selection is collapsed, it will only affect the input after caret. If selection contains only superscript text, the superscript style will be removed. If selection contains only normal text, superscript style will be added to the whole selected text. If selection contains both superscript and normal text, the superscript style will be removed from whole selected text. If selection contains any subscript text, the behavior is determined by corresponding realization of browser execCommand API.

### [toggleUnderline](https://microsoft.github.io/roosterjs/docs/modules/roosterjs_editor_api.html#toggleunderline)

Toggle underline at selection. If selection is collapsed, it will only affect the input after caret. If selection contains only underlined text, the underline style will be removed. If selection contains only normal text, underline style will be added to the whole selected text. If selection contains both underlined and normal text, the underline style will be added to the whole selected text.
