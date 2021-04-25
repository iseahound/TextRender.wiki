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

t, time - The amount of time to display text on the screen. The units can be in ``days``, ```hours```, ```minutes```, ```seconds```, or ```milliseconds```. Examples: ```t:6hours```, ```t:12min```, or ```t:30ms```. Default value: infinite. Default unit: milliseconds.

a, anchor - Set the x, y origin point. The default is topleft. Examples: bottomright, and centercenter.
x, left - Set x coordinate. Examples: 500px, Right, 12%, 33vw
y, top - Set y coordinate. Examples: 200, 200px, bottom, 75vh
w, width - Set width. Examples: 12px, 67%, 10vmin
h, height - Set height. Examples: 10vh, 10%, 10vw, 10vmin
r, radius - Set radius of rounded corners. (percentage is defined as a percentage of the smaller background width/height.) Examples: 8, 8px, 8%, 8vmin
c, color - Set color. Examples: 0xFFFFFF, #ABCABC, FF545454
m, margin - Set margins. This will extend the box. (% of A_ScreenWidth/A_ScreenHeight) 5vmin, 20px