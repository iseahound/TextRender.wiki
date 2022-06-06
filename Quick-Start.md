## For AutoHotkey v1 users

Rename [TextRender (for v1).ahk](https://github.com/iseahound/TextRender/blob/main/TextRender%20(for%20v1).ahk) to TextRender.ahk. In the same directory, create a new script copied from below.

    #include TextRender.ahk
    tr := TextRender("hello world!", "color: Aquamarine")

![2022-06-05 22꞉22꞉24](https://user-images.githubusercontent.com/9779668/172084098-48f160cd-5767-4200-ac86-85b1b1a79022.png)

You should see 'hello world!' displayed in the center of your primary screen.

## Alternate

1. Download the latest release from [here](https://github.com/iseahound/TextRender/releases).

![image](https://user-images.githubusercontent.com/9779668/172084302-f485b48e-5472-464e-8bf4-5622bd9b5c0f.png)

2. Click on one of the included examples.
3. Enjoy!

## AutoHotkey v2

Same steps as above, except download the v2 compatible version, and ensure you have the latest version of AutoHotkey v2.

## Basic Functions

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
