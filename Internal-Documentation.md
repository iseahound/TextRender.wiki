This page documents the internal structure.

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