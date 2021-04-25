    tr := TextRender()

### Helpful Tips

* You can call TextRender(text, backgroundstyles, textstyles) by itself. Or you can make it into an object: a := TextRender(text, backgroundstyles, textstyles) Use this one-line format to save time and space!

* You can call tr.Draw("hi", "xCenter") multiple times, then call tr.Render() with blank parameters to render all those draws on screen.
* If you need to display text on screen temporarily, take advantage of the time syntax - TextRender.Render("Au revoir.", "time:3000") - this will display "Au revoir." for 3 seconds, or 3000 milliseconds!

* If you are memory-conscious, be sure to call tr.FreeMemory() immediately after, since you only want to display static text.

### Styling Text

* Avoid using the glow parameter (3rd parameter in outline) it's very slow and will delay your render time. If you must use it, choose an small number less than 5px. Anything more will slow down your script.
* If your text looks too small and you don't want to increase the font size, set the outline width to 1, and the outline color to your text color. Not only will this increase readability, but it will also decrease space between letters, saving your on-screen real estate! Example: o(1px) or outline:(stroke:1px)
* You can speed up text rendering by setting quality (in the text parameter) to 0. This will disable anti-aliasing. You can create a cool stencil effect with q0 cNone o(1 Black) or quality:0 color:None outline:(stroke:1px color:Black)
* If you want to set the background to be transparent, you can use cNone, cOff, cClear, or cTransparent. Don't use w0 or h0. Even though they work - they act weird changing your x and y positions.
* If you want to make the text transparent, you should try color:Delete or color:Erase. This only works in textstyles, making the text "eat" through the background.
* Recycle! Avoid TextRender.instances like TextRender.Render("x") and set them to an object. a := TextRender.Render("x") Now reuse object a as many times as you can in your script.
* A note on Save() and Render(). Once something is rendered, it can still be saved. But the second you draw something new, by calling Draw() or Render() after an initial Render() - Save() will forget your first drawing and only save what was drawn after the last Render() call.
* Take advantage of string notation. It's extremely concise, and just as fast as object notation. It's perfect for one-liners of the form TextRender.Render(text, backgroundstyles, textstyles)
* Once you start reusing your TextRender.Object, it's time to switch to Object Notation for easier accessibility.
* When using Object notation, try to avoid using one letter abbreviations such as text.c. Instead use text.color as it's easier to remember.
* You can forget about a TextRender.Object if it has the time parameter set - it will self delete on expiry.

### Advanced Tricks

* Grab the unique window id by calling tr.hwnd
* Use the toggles .AlwaysOnTop(), .ClickThrough() and .ToggleVisible() to change properties of the window.
* If you want to activate the window send .Show(1). By default .Show() will not activate the window.
* If you want to name the window title, use the new constructor. a := new TextRender."Window Title")
* Chaining properties is very useful. TextRender.Render("hi!", "color:Pink", "color:White").AlwaysOnTop().FreeMemory() will make a window that is not always on top, and cannot be edited since its Bitmap memory has been cleared.