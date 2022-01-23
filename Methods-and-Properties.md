### TextRender(Text, BackgroundStyle, TextStyle)

Text - The string to be displayed.

BackgroundStyle - Accepts a formatted style string or style object. See [Background Styles](https://github.com/iseahound/TextRender/wiki/Styles#background-style) for details.

TextStyle - Accepts a formatted style string or style object. See [Text Styles](https://github.com/iseahound/TextRender/wiki/Styles#text-style) for details.

Returns an instance of the TextRender class. If any parameters are set, they will be rendered to the screen.

    ; Create an instance of the TextRender class 
    tr := TextRender()

    ; Create an instance of the TextRender class and render to the screen.
    tr := TextRender("hello world!", "color:Random")

    ; Simple Hello World! program that clears itself after 3 seconds.
    ; If the time is specified in the style, it is not necessary to create a new variable.
    TextRender("hello world!", "time:3000 color:MintCream")

### TextRenderDesktop(Text, BackgroundStyle, TextStyle)

Displays on the desktop behind all other windows.

### TextRenderWallpaper(Text, BackgroundStyle, TextStyle)

Displays behind desktop icons. Only supported on Windows 10. The completed render is not clickable. 

## Methods

Render(Text, BackgroundStyle, TextStyle) - Shows the completed render on screen.

    ; Create a TextRender instance and shows text on the screen.
    tr := TextRender()
    tr.Render("oof")

Draw(Text, BackgroundStyle, TextStyle) - Draws on a separate layer. Call Render() with no parameters to display on screen.

Flush() - Mimic the effects of Render() without drawing to the screen. 

Clear() - Display a blank screen. 

Sleep(milliseconds) - Shows a blank screen for the specified number of milliseconds.

Queue(Text, BackgroundStyles, TextStyles) - Queue multiple commands by including the time parameter in each one. (not yet implemented)

FreeMemory() - Frees the drawing canvas while unaffecting the current display on screen. Reduces memory usage by ~60%. For performance reasons, this is not done at the end of every operation. 

## Export

Save() - Saves render to PNG. Returns the file path.

Screenshot() - Saves image on screen to PNG. Returns the file path.

CopyToBuffer() - Raw pointer to pixel values. On AutoHotkey v1 call GlobalFree to release. 

CopyToHBitmap() / RenderToHBitmap() - Gets a handle to a bitmap in 32-bit pre-multiplied alpha RGB.

CopyToBitmap() / RenderToBitmap() - Gets a GDI+ bitmap in 32-bit ARGB.

Hash() - Generates a CRC32 hash of the internal canvas. Use ```.GUID``` to check if the canvas state changed. 

DrawOnGraphics(g) / DrawOnBitmap(bm) / DrawOnHDC(hdc) - Useful for drawing on another surface. Same params as Draw(). 

## Callbacks

Use like ```OnEvent("LeftMouseDown", callbackfunction)```. Event names are inspired by [Rainmeter](https://docs.rainmeter.net/manual/mouse-actions/).

* LeftMouseDown
* LeftMouseUp
* LeftMouseDoubleClick
* RightMouseDown
* RightMouseUp
* RightMouseDoubleClick
* MiddleMouseDown
* MiddleMouseUp
* MiddleMouseDoubleClick
* MouseOver
* MouseLeave

Special

* CanvasChange - After Draw() or Clear() completes.

Default events can be retrieved via:

* ```this.EventCopyText```
* ```this.EventMoveWindow```
* ```this.EventShowCoordinates```

Example: ```this.OnEvent("LeftMouseDown", this.EventShowCoordinates)``` will overwrite the default event for left click with the default event for middle click. 

To create a custom event using a function:

    #include TextRender.ahk
    tr := TextRender("hello world!", "w:500px h:500px c:Aquamarine")
    tr.OnEvent("MiddleMouseDown", Func("fn")) ; On v2 omit Func()
    
    fn(this) { ; "this" must be the first parameter.
        WinGetPos x, y, w, h, % "ahk_id " this.hwnd
        TextRender(this.x ", " this.y ", " this.w ", " this.h, "t:3000 c:Pink y" y-200 " x" x)
    }

When using a method, omit "this" as a parameter.

    #include TextRender.ahk
    tr := TextRender("hello world!", "w:500px h:500px c:Aquamarine")
    tr.OnEvent("MiddleMouseDown", cls.fn)
    
    class cls {
        fn() { ; Do not include "this" as a parameter. It is implicit.
            WinGetPos x, y, w, h, % "ahk_id " this.hwnd
            TextRender(this.x ", " this.y ", " this.w ", " this.h, "t:3000 c:Pink y" y-200 " x" x)
        }
    }

## Coordinates

x, y, w, h, x2, y2 as in ```obj.x```

Rect() - [x,y,w,h] array. 

Bounds() - [x, y, x2, y2] array.

## Properties

chars, words, lines - Gets the number of characters, words, or lines displayed on screen. Supports all languages.

status - This property is changed whenever the internal canvas is changed. Every draw action sets a random signed 32-bit integer as the status. Clearing the canvas also sets a new status. To compare whether two states of the internal canvas are pixel identical, use Hash() or RtlCompareMemory. Note that the status property is faster than computing a CRC32 with Hash().