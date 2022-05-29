This page documents the internal structure.

## Control Flow

1. Calling tr ,= TextRender() calls __New() and sets the `pending_flush` flag to true. 

2. When Draw() is first called, it will Flush() the graphics buffer. 

3. Flush() calls UpdateMemory()

4. Since the graphics buffer does not exist, FreeMemory() returns and LoadMemory() creates the graphics buffer. 

5. At anytime the user can call FreeMemory() to destroy the graphics buffer and free up RAM. The very next call that requires a graphics buffer will simply recreate one. 

## Pixel Access

this.ptr - A pointer to the bitmap pixels from CreateDIBSection.

this.size - The size of the pointer to the bitmap pixels. 

## Graphics

this.hwnd - A window handle that uniquely identifies the window. 

this.hdc - A handle to a GDI device context.

this.hbm - A handle to a device independent bitmap. Use CopyToHBitmap() for a separate copy.

this.obm - The mysterious stock bitmap. 

this.gfx - A GDI+ graphics handle.

## Canvas vs. Bitmap vs. Window

![image](https,//user-images.githubusercontent.com/9779668/170852283-1b929ef1-454f-47a1-9ca4-204a6ca40eb6.png)

Bitmap = Virtual Screen = Pixel Array = hdc = ptr

Canvas = Infinite = Graphics (GDI+ pointer)

Window = Visible = Can be seen with Window Spy = hwnd

The bitmap is exactly the size of the user's screen. It is fully backed by memory and corresponds to pixels. The canvas is an infinite abstraction. It extends the bitmap and contains coordinates that lie outside of the bitmap. The window is what the user can interact with on screen.

If a graphics element is rendered partially on screen, the part that lies within the bitmap will be drawn and rendered by the graphics engine, and the part that lies outside will be ignored. Therefore, the pixels of the bitmap are a subset of the canvas. The window is a subset of the bitmap that has been edited. 

Window ⊆ Bitmap ⊆ Canvas

To determine if the bitmap has been changed, use ```this.Hash()``` which returns a CRC32 hash of the underlying pixels. As this is very slow, it is recommended to use the ```this.status``` property instead, which is a 32-bit random number that is generated after every edit of the canvas. Objects that are drawn off screen will change this.status despite making no visible changes. 

Finally ```this.drawing``` contains the publishing state of the window. After every render, if the canvas needs to be cleaned this.drawing is set to false. The next call to Draw() will clean the internal canvas. As such, even though the image on screen has not changed, calls which rely on the internal canvas such as Save() will have undesired behavior. 

## State

this.Hash() - A 32-bit CRC32 hash of the bitmap pixels. Slow.

this.status - A 32-bit integer generated after every change in the canvas state. As an alternative to checking this value, try ```OnEvent("CanvasChange", callback)```.

this.drawing - True if Draw() or Clear() has been called at least once. False after a rendering action takes place. 

## Bitmap Structure

this.BitmapLeft

this.BitmapTop

this.BitmapRight

this.BitmapBottom

this.BitmapWidth

this.BitmapHeight

Stride should be manually calculated as 4 color channels × this.BitmapWidth.

## Window Coordinates

this.WindowLeft

this.WindowTop

this.WindowRight

this.WindowBottom

this.WindowWidth

this.WindowHeight

## Canvas Coordinates

this.t - Time to show text on screen. If zero, then it will show indefinitely. 

this.x

this.y

this.x2

this.y2

this.w

this.h

this.chars

this.words

this.lines

## Other

this.events - Used by OnEvent().

this.layers - A history of all Draw() calls. Refreshed after Render(). 

this.data - The first parameter of Draw().

this.styles - The second and third parameters of Draw().

this.friend1 - An instance of TextRender() used by EventShowCoordinates.

this.friend2 - An instance of TextRender() used by EventCopyText.

## TextRender class

gdiplus - Number of gdiplus instances.

pToken - GDI+ Token

windows - An array of all instances’ window handles. 