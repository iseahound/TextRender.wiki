### TextRender(Text, BackgroundStyle, TextStyle)

Text - The string to be displayed.

BackgroundStyle - Accepts a formatted style string or style object. See [Background Styles](https://github.com/iseahound/TextRender/wiki/Styles#background-style) for details.

TextStyle - Accepts a formatted style string or style object. See [Text Styles](https://github.com/iseahound/TextRender/wiki/Styles#text-style) for details.

Returns an instance of the TextRender class. If any parameters are set, they will be rendered to the screen.

    ; Create an instance of the TextRender class 
    tr := TextRender()

    ; Create an instance of the TextRender class and render to the screen.
    tr := TextRender("hello world!", "color:Random")

    ; Anonymous instance of TextRender. Requires the time. Useful for temporary instances.
    TextRender("hello world!", "time:3000 color:MintCream")

### TextRenderDesktop(Text, BackgroundStyle, TextStyle)

Displays on the desktop behind all other windows.

### TextRenderWallpaper(Text, BackgroundStyle, TextStyle)

Displays behind desktop icons. Only supported on Windows 10. The completed render is not clickable. 

## Methods

Render(Text, BackgroundStyle, TextStyle) - Shows the completed render on screen. Updates the screen with the contents of the graphics buffer.

    ; Create a TextRender instance and shows text on the screen.
    tr := TextRender()
    tr.Render("oof")

Draw(Text, BackgroundStyle, TextStyle) - Draws a separate layer in the graphics buffer. Call Render() to display on screen.

    ; Draw is useful for combining multiple layers of text.
    tr := TextRender()
    tr.Draw("happy birthday!", "x:400px w:1000 c:Skyblue m:0", "s:72pt j:3")
    tr.Draw("cute!", "x:400 y:400 c:Gold m:0", "x:552 s:72pt q:4")
    tr.Render() ; Updates the screen with the contents of the graphics buffer.

Clear() - Removes all graphics from the screen and clears the graphics buffer. 

    ; Clears the text from screen.
    tr := TextRender("hi!","m:0 c:Random", "s:15%")
    Sleep 2000
    tr.Clear()

Flush() - Clears the graphics buffer. 

    ; Sometimes it is not necessary to render text to screen, 
    ; so the calls to Render() can be replaced by Flush().
    tr := TextRender()

    tr.Draw("Prepare for trouble!", "c:Random", "s:20%")
    tr.Save("1.png")
    
    ; If you don't clear the graphics buffer...
    tr.Draw("And make it double!")
    tr.Save("2.png")
    
    ; Clear the graphics buffer between calls to Draw().
    tr.Flush()
    tr.Draw("And make it double!")
    tr.Save("3.png")

Wait(milliseconds) - Waits the time specified in the previous render. If a time parameter was not previously set, then it is zero. Shows a blank screen for the specified number of milliseconds. 

    tr := TextRender()

    ; Waits until the time specified in the previous render has elapsed.
    tr
        .Render("Apple", "t: 1000 c:Random")
        .Wait()
        .Render("Banana", "t: 1000 c:Random")
        .Wait()
        .Render("Cherry", "t: 1000 c:Random")
        .Wait()
        .Render("Dragonfruit", "t: 1000 c:Random")
        .Wait()

    ; In addition to waiting for the previous render,
    ; show a blank screen for 1000 milliseconds.
    tr
        .Render("a", "t: 1000 c:Random")
        .Wait(1000)
        .Render("b", "t: 1000 c:Random")
        .Wait(1000)
        .Render("c", "t: 1000 c:Random")
        .Wait(1000)
        .Render("d", "t: 1000 c:Random")
        .Wait()

    ExitApp

Queue(Text, BackgroundStyles, TextStyles) - Queue multiple commands by including the time parameter in each one. (not yet implemented)

FreeMemory() - Deletes all memory allocated for the graphics buffer. This operation does not affect the current display on screen. Reduces memory usage by ~60%. For performance reasons, this is not done at the end of every operation. Subsequent calls to Draw() will recreate the graphics buffer, reallocating the required amount of memory.

    ; Decreases memory usage. Useful if Render() is unlikely to be called again.
    tr := TextRender("Pangrams have subjects like “dewy fox quiz.”")
    tr.FreeMemory()

## Export

Save() - Saves render to PNG. Returns the file path.

Screenshot() - Saves image on screen to PNG. Returns the file path.

CopyToBuffer() - Raw pointer to pixel values. On AutoHotkey v1 call GlobalFree to release. 

CopyToHBitmap() / RenderToHBitmap() - Gets a handle to a bitmap in 32-bit pre-multiplied alpha RGB.

CopyToBitmap() / RenderToBitmap() - Gets a GDI+ bitmap in 32-bit ARGB.

Hash() - Generates a CRC32 hash of the internal canvas. Use ```.status``` to check if the canvas state changed. 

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
* ~~MouseOver~~
* ~~MouseLeave~~

Special

* CanvasChange - After Draw() or Clear() completes.

Default events can be retrieved via:

* ```this.EventCopyText```
* ```this.EventMoveWindow```
* ```this.EventShowCoordinates```

Example: ```this.OnEvent("LeftMouseDown", this.EventShowCoordinates)``` will overwrite the default event for left click with the default event for middle click. 

To delete the default events:

    #include TextRender.ahk
    tr := TextRender("This text box cannot be dragged.")
       .OnEvent("LeftMouseDown")
       .OnEvent("MiddleMouseDown")
       .OnEvent("RightMouseDown")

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