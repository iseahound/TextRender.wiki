This page documents the internal structure.

## Graphics

this.hwnd - A window handle that uniquely identifies the window. 

this.hdc - A handle to a GDI device context.

this.hbm - A handle to a device independent bitmap. Because this bitmap is in use, it is recommended to use CopyToHBitmap() instead.

this.obm

this.gfx - A GDI+ graphics handle.

## Bitmap Structure

this.BitmapLeft

this.BitmapTop

this.BitmapRight

this.BitmapBottom

this.BitmapWidth

this.BitmapHeight

this.BitmapStride - 4 color channels × this.BitmapWidth

this.BitmapBits - A pointer to the bitmap pixels. 

this.BitmapSize - The size of the pointer to the bitmap pixels. 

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

this.chars - Number of characters that can be shown.

this.words - Number of words that can be shown.

this.lines - Number of lines that can be shown.

## Other

this.events

this.layers

this.drawing

this.data

this.styles

this.status

this.friend1 - An instance of TextRender() used by EventShowCoordinates

this.friend2 - An instance of TextRender() used by EventCopyText