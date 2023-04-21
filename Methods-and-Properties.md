All methods return `this` unless otherwise specified.

    tr := TextRender()
    tr.Draw("hello").Hide().Show().OnEvent("LeftMouseDown", tr.EventCopyData).Render("world!", "y:66% c:random")

## Settings and Options

    #include TextRender.ahk
    tr := TextRender("neeko").Default() ; Right click to close.
    tr.NoActivate() ; Prevent window focus when clicked.

Default Events

* Left Click - Hold to drag.
* Middle Click - Display current window coordinates.
* Right Click - Copy data to clipboard.

Change [Events and Callbacks](https://github.com/iseahound/TextRender/wiki/Methods-and-Properties#events-and-callbacks)

* None() - Remove all events.
* Default() - Left Click to drag. Right click to close.

Show / Hide

* Show() - Shows the window if hidden by Hide().
* Hide() - Hides the window from view. Unlike Clear(), this does not wipe the graphics buffer. For rapid hiding of small windows, calling `UpdateLayeredWindow(0)` (Hide) and `UpdateLayeredWindow(255)` (Show) seems to be faster. This advantage diminishes as the window dimensions reach the full size of the screen.
* ToggleVisible() - Toggles between Show() and Hide().

Window Styles

* AlwaysOnTop() - Toggle. Keeps the window above other windows.
* ClickThrough() - Toggle. Makes the window click through when set, so the underlying window receives mouse events.
* NoActivate() - Toggle. Prevents the window from becoming the foreground window. Stops the Windows Taskbar from overlaying a fullscreen application.
* TopMost() - Bring to the front of the z-order. Set to be AlwaysOnTop. Not every AlwaysOnTop window can be TopMost. There can only be one TopMost window.

To toggle all other window styles and extended window styles use `ToggleStyle(long)` and `ToggleExStyle(long)`.

## Drawing and Graphics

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
    tr.Wait(2000)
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

Wait(wait_time) - Waits the time specified in the previous render if called without any parameters. If a parameter is passed, then it will override the previously set time.

    tr := TextRender()

    ; Waits 250 milliseconds as specified in the styles parameter.
        .Render("Apple", "t: 250ms c: Random")
        .Wait()
        .Render("Banana", "t: 250ms c: Random")
        .Wait()

    ; Overrides the 250 ms wait with a 3 second wait.
        .Render("Cherry", "t: 250ms c: Random")
        .Wait(3000)
        .Render("Dragonfruit", "t: 250ms c: Random")
        .Wait(3000)

    ExitApp

Sleep(sleep_time, wait_time) - Clears the canvas and sleeps for the specified amount of time. Because Sleep calls Wait() a wait_time can be passed as well.

Queue(Text, BackgroundStyles, TextStyles) - Queue multiple commands by including the time parameter in each one. (not yet implemented)

FreeMemory() - Deletes all memory allocated for the graphics buffer. This operation does not affect the current display on screen. Reduces memory usage by ~60%. For performance reasons, this is not done at the end of every operation. This operation is reversible, as subsequent calls to Draw() or Render() will reallocate memory for the graphics buffer and redraw all data that was deleted.

    ; Decreases memory usage. Useful if Render() is unlikely to be called again.
    tr := TextRender("Pangrams have subjects like “dewy fox quiz.”")
    tr.FreeMemory()

## Save and Export

Save(filepath?, quality?) - Save to file. Returns the file path.

Screenshot(filepath?, quality?) - Takes a screenshot of the render. Useful when the background is transparent. Returns the file path.

CopyToHBitmap() / RenderToHBitmap() - Returns a GDI hBitmap in 32-bit pre-multiplied alpha RGB.

CopyToBitmap() / RenderToBitmap() - Returns a GDI+ bitmap in 32-bit ARGB.

CopyToBuffer() - Returns a pointer to pixel values. You must call GlobalFree to release. Call GlobalSize to get the size.

Hash() - Returns a CRC32 hash of the graphics buffer. For faster speed, use `.status` to check for changes to the canvas.

DrawOnGraphics(g) / DrawOnBitmap(pBitmap) / DrawOnHDC(hdc) - Can be used to draw on another graphics surface. Returns an object with [the following values](https://github.com/iseahound/TextRender/wiki/Internal-Documentation#canvas-coordinates).

## Object Properties

data - Gets the most recent text or image parameter.

chars, words, lines - Gets the number of characters, words, or lines displayed on screen. Supports all languages.

status - This is a 32-bit signed integer that changes whenever the internal canvas is changed. If you need to perform an action each time the canvas changes, use `OnEvent("CanvasChange", callback)`. For example, if the text `apple` is rendered to screen, `banana` is rendered, then `apple` again, this would produce 3 different status values. To check if the pixels are the same, use Hash(). Using Hash() gives 2 unique CRC32 values, producing an identical value for both renders of `apple`, and another for `banana`, as it hashes the graphics buffer. Consider using the status property as it is much faster than computing a CRC32 hash over all pixel values.

## Events and Callbacks

Use like `OnEvent("LeftMouseDown", callbackfunction)`. Event names are inspired by [Rainmeter](https://docs.rainmeter.net/manual/mouse-actions/).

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

* CanvasChange - Activates before and after Draw(), and after Clear().

Default events can be retrieved via:

* `tr.EventCopyData` - Copies text to the clipboard.
* `tr.EventDestroyWindow` - Alias of `DestroyWindow()`.
* `tr.EventMoveWindow` - Hold to drag.
* `tr.EventShowCoordinates` - Display current window coordinates.

To set an event:

    tr := TextRender("Left Click will show the window coordinates.")
    tr.OnEvent("LeftMouseDown", tr.EventShowCoordinates)

To delete an event:

    tr := TextRender("This box cannot be dragged.")
    tr.OnEvent("LeftMouseDown") ; Leave the second parameter blank.

To create a custom event using a function:
```
#Requires AutoHotkey v1.1.33+
tr := TextRender("Click me", "w:500px h:500px m:0 c:random", "v:center")
tr.None() ; IMPORTANT: Removes all default events. 
tr.OnEvent("LeftMouseDown", Func("fn"))

fn(this) { ; "this" must be the first parameter.
    this.render("Click me", "w:500px h:500px m:0 c:random", "v:center")
}
```

```
#Requires AutoHotkey v2.0-a
tr := TextRender("Click me", "w:500px h:500px m:0 c:random", "v:center")
tr.None() ; IMPORTANT: Removes all default events. 
tr.OnEvent("LeftMouseDown", fn)

fn(this) { ; "this" must be the first parameter.
   this.render("Click me", "w:500px h:500px m:0 c:random", "v:center")
}
```

When creating a custom event using a method, omit "this" as the first parameter.

```
#Requires AutoHotkey v1.1.33+
tr := TextRender("Click me", "x:200 y:200 w:500px h:500px m:0 c:random", "v:center")
tr.None() ; IMPORTANT: Removes all default events. 
tr.OnEvent("LeftMouseDown", some_class.fn)

class some_class {
    fn() { ; Do not include "this" as a parameter. It is implicit.
        MsgBox % "x:`t" this.x
            .  "`ny:`t" this.y
            .  "`nw:`t" this.w
            .  "`nh:`t" this.h
    }
}
```

```
#Requires AutoHotkey v2.0-a
tr := TextRender("Click me", "x:200 y:200 w:500px h:500px m:0 c:random", "v:center")
tr.None() ; IMPORTANT: Removes all default events. 
tr.OnEvent("LeftMouseDown", some_class.fn)

class some_class {
    static fn() { ; Do not include "this" as a parameter. It is implicit.
        MsgBox   "x:`t" this.x
            .  "`ny:`t" this.y
            .  "`nw:`t" this.w
            .  "`nh:`t" this.h
    }
}
```

## Coordinates

* [Bitmap Coordinates](https://github.com/iseahound/TextRender/wiki/Internal-Documentation#bitmap-coordinates)
* [Canvas Coordinates](https://github.com/iseahound/TextRender/wiki/Internal-Documentation#canvas-coordinates)
* [Window Coordinates](https://github.com/iseahound/TextRender/wiki/Internal-Documentation#window-coordinates)

Rect() - Returns canvas coordinates `[x, y, w, h]`.

Bounds() - Returns canvas coordinates `[x, y, x2, y2]`.