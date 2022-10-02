## Method #1 - Latest Version

Rename [TextRender (for v1).ahk](https://github.com/iseahound/TextRender/blob/main/TextRender%20(for%20v1).ahk) to TextRender.ahk. In the same directory, create a new script copied from below.

    #include TextRender.ahk
    tr := TextRender("hello world!", "color: Aquamarine")

![image](https://user-images.githubusercontent.com/9779668/193459067-7a8ca2f0-ecb3-4e81-ad57-53b3a0fb0f14.png)

![2022-06-05 22꞉22꞉24](https://user-images.githubusercontent.com/9779668/172084098-48f160cd-5767-4200-ac86-85b1b1a79022.png)

![2022-10-02 10꞉25꞉45](https://user-images.githubusercontent.com/9779668/193459256-26a329ac-3009-4cf6-8905-cc248cfe4976.png)

You should see 'hello world!' displayed in the center of your primary screen.

## Method #2 - Stable Release

1. Download the latest stable release from [here](https://github.com/iseahound/TextRender/releases).

![image](https://user-images.githubusercontent.com/9779668/172084302-f485b48e-5472-464e-8bf4-5622bd9b5c0f.png)

2. Extract and click on one of the included examples.
3. Enjoy!

## For AutoHotkey v2 users

Same steps as above, except download the v2 compatible version, and ensure you have the latest version of AutoHotkey v2.

* Latest Version - https://github.com/iseahound/TextRender/blob/main/TextRender.ahk
* Stable Release - https://github.com/iseahound/TextRender/releases (Look for the v2 version)

# TextRender Tutorial

Create an instance of the TextRender class. 

    tr := TextRender()

To render to the screen call Render()

    tr := TextRender()
    tr.Render("Hi! It's nice to meet you", "color: random")

Use Draw() for multiple layers of text.

    tr := TextRender()
    tr.Draw("Hey, I just met you", "x: left c: random", "s: 10vmin")
    tr.Render("And this is crazy", "x: right c: random", "s: 10vmin")

1. The first parameter is a string of text.
2. The second parameter can be a string or an object and is the [background style](https://github.com/iseahound/TextRender/wiki/Styles#background-style).
3. The third parameter can be a string or an object and is the [text styles](https://github.com/iseahound/TextRender/wiki/Styles#text-style).

Now, to keep everything simple, these styles can be passed to the constructor.

    ; Create instance + render to the screen
    tr := TextRender("But here's my number", "y: 83% c: random", "s: 10vmin")

And if the `time` is in the styles, a **temporary instance** is created and automatically destroyed.

    ; After 3 seconds, this will disappear.
    TextRender("So call me, maybe", "time: 3000 color: MintCream", "s: 10vmin")


* Text - String.
* BackgroundStyle - Object or String. See [Background Styles](https://github.com/iseahound/TextRender/wiki/Styles#background-style) for details.
* TextStyle - Object or String. See [Text Styles](https://github.com/iseahound/TextRender/wiki/Styles#text-style) for details.

#### TextRender(Text, BackgroundStyle, TextStyle)

#### TextRenderDesktop(Text, BackgroundStyle, TextStyle) - Draw in front of desktop icons.

#### TextRenderWallpaper(Text, BackgroundStyle, TextStyle) - Draw behind desktop icons. Cannot be clicked. Windows 10 and above. 
