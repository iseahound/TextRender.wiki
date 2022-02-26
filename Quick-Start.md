## QuickStart

Rename TextRender (for v1).ahk to TextRender.ahk. In the same directory, create a new script copied from below.

    #include TextRender.ahk
    tr := TextRender("hello world!", "color: Aquamarine")

### TextRender(Text, BackgroundStyle, TextStyle)

* Text - String
* BackgroundStyle - Object or String. See [Background Styles](https://github.com/iseahound/TextRender/wiki/Styles#background-style) for details.
* TextStyle - Object or String. See [Text Styles](https://github.com/iseahound/TextRender/wiki/Styles#text-style) for details.

Returns an instance of the TextRender class. If any parameters are set, they will be rendered to the screen.

    ; Create an instance of the TextRender class 
    tr := TextRender()

    ; Create an instance of the TextRender class and render to the screen.
    tr := TextRender("hello world!", "color:Random")

    ; Anonymous instance of TextRender. Requires the time. Useful for temporary instances.
    TextRender("hello world!", "time:3000 color:MintCream")

#### TextRenderDesktop(Text, BackgroundStyle, TextStyle) - Draw in front of desktop icons.

#### TextRenderWallpaper(Text, BackgroundStyle, TextStyle) - Draw behind desktop icons. Cannot be clicked. Windows 10 only. 
