# TextRender Documentation

## Units

px - pixel. Generally the default unit if omitted. 

vh - 1% of viewport height. 0.01 * A_ScreenHeight

vw - 1% of viewport width. 0.01 * A_ScreenWidth

vmin - viewport width or the viewport height, whichever is smaller.

% - percent. Defined as relative to a specific measurement, unique to each style. 

pt - point. Used for font sizes only.

When units are omitted they default to pixels unless otherwise specified. 

## Background Style

t, time - The amount of time to display text on the screen. The units can be in ``days``, ```hours```, ```minutes```, ```seconds```, or ```milliseconds```. Examples: ```t:6hours```, ```t:12min```, or ```t:30ms```. Default value: None. Default unit: milliseconds.

a, anchor - Specifies the bias of the origin point. Useful for relocating the baseline from the top-left coordinate of the drawing, as an example, to the bottom left. Examples: ```a:bottom-right```, and ```a:center-center```. Default value: ```a:top-left```.

x, left - x coordinate. Usually an value given in pixels. The words ```left```, ```center```, and ```right``` can be used to place the box in those positions respectively. A percentage unit will refer to a percentage of the maximum screen width. Examples: ```x:500px```, ```x:right```, ```x:12%```, or ```x:33vw```. Default value: ```x:center```. Default unit: pixels. 

y, top - y coordinate. Usually an value given in pixels. The words ```top```, ```center```, and ```bottom``` can be used to place the box in those positions respectively. A percentage unit will refer to a percentage of the maximum screen height. Examples: ```y:200px```, ```y:bottom```, ```y:83%```, or ```y:75vh```. Default value: ```y:center```. Default unit: pixels.

w, width - Set width. Examples: 12px, 67%, 10vmin
h, height - Set height. Examples: 10vh, 10%, 10vw, 10vmin
r, radius - Set radius of rounded corners. (percentage is defined as a percentage of the smaller background width/height.) Examples: 8, 8px, 8%, 8vmin
c, color - Set color. Examples: 0xFFFFFF, #ABCABC, FF545454
m, margin - Set margins. This will extend the box. (% of A_ScreenWidth/A_ScreenHeight) 5vmin, 20px