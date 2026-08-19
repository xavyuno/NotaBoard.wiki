# Todo: add details about the note item

## Metadata:
### Item data:
	"Type": "Notes",
	"Pos": Vector2.ZERO, 
	"Size": Vector2.ZERO, 
	"Note": "", 
	"ID": "Home", 
	"Title": "", 
	"TitleOn": true, 
	"NoteOn": true,
	"FontSize" : Settings.DefaultFontSize,
	"TitleSize": Settings.DefaultTtileSize,
	"ItemID" : "",
	"Tags" : []
### Item options:
	"Title",
	"FontSize",
	"TitleSize"
## Functions
### Title
```
Add a title to your note
```
### Note
```
Click on the empty text space once and start typing to store any text
```
### Bb code
```
The note supports bb code format allowing for bold, italic, underline, list, etc
Structure: [CODE] YOUR TEXT [/CODE]                                              (the space is only meant to make the structure clear)
Example of make text bold:
[b]This text is in bold[/b] will look like:
List of common codes:
b - bold
i - italic
u - underline
url=LINK - hyperlink LINK can be any link
ul - unordered list
ol - ordered list
center - centers the text relative to the size of the item
url=goto:ItemID - go to any item using it's item ID. 
This uses the url system to interact with items the keyword "goto" is the command and the argument is separated by : 
making the note item more versatile for directly interacting with items, more commands to come
```