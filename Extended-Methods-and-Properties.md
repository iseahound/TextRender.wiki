##### This page provides an in-depth view of all methods and properties. For a general overview and examples see [Methods and Properties](https://github.com/iseahound/TextRender/wiki/Methods-and-Properties).

There are 3 states: 📜 recipe, 🎨 bitmap, and 🪟 window.

* 📜 recipe (0, 1) - There are saved instructions (1) or there are not (0).
* 🎨 bitmap (0, 1, 2, 3) - Unallocated (0). Allocated but not drawn (1). Filled with drawings (2). Pending overwrite (3).
* 🪟 window (0, 1, 2, 3) - No window (0). Created but invalid (1). Visibly rendered (2). Active timers are set (3).

The combination of (📜 × 🎨 × 🪟) induces a (4 × 4 × 2) tensor or a half-cube with 32 states.

* Well-defined - There is no overlap between states. (weaker notion of consistency and independence?)
* Compositionality - Applying methods in sequence will always result in a valid state.
* Formal Verification - Each composite method is built upon simpler methods. The output state is then proved from the combination of simple methods.

To show that each state is well-defined:
* 📜0 - `this.layers` is empty.
* 📜1 - `this.layers` is not empty.
* 🎨0 - The bitmap memory is not yet allocated.
* 🎨1 - [Bitmap Coordinates](https://github.com/iseahound/TextRender/wiki/Internal-Documentation#bitmap-coordinates) are set.
* 🎨2 - [Canvas Coordinates](https://github.com/iseahound/TextRender/wiki/Internal-Documentation#canvas-coordinates) are set.
* 🎨3 - The bitmap is marked for overwriting.
* 🪟0 - `tr.hwnd` is 0.
* 🪟1 - Use `WinExist(tr)` to check if the window is created.
* 🪟2 - [Window Coordinates](https://github.com/iseahound/TextRender/wiki/Internal-Documentation#window-coordinates) are set.
* 🪟3 - There may be active timers. `this.t0` is set.

## Notation

`1` Requires state 1.\
`1 → 2` Requires state 1 and outputs state 2.\
`1 → 2|3` Requires state 1 and outputs state 2 or 3.\
`x` Any state is accepted.\
`x → 2` Consider states up state 2. Given states (0, 1, 2, 3) map 0 → 2, 1 → 2, and 2 → 2. State 3 remains unchanged as 3 → 3.\
`1 ← x` Consider states down to 1. For example, given states (0, 1, 2) the mappings would be 0 ← 0, 1 ← 1, 1 ← 2.\
`x → 1 ← x` Both the upper bound and the lower bound map to 1. Therefore, for all values of x, return 1.

## Recipe Methods

`? ← 📜` __Delete

`📜 → 0` __New

`0 ← 📜` Forget(n) - If `n` is omitted forgets all layers. Otherwise forget the last `n` layers.

    tr := TextRender()
    .Remember("eggs", "y:10% color:Bisque")
    .Remember("milk", "y:20% color:HotPink")
    .Erase().Fill().UpdateLayered().Pause(2000)
    .Forget(1) ; Forget the milk!
    .Erase().Fill().UpdateLayered()

`📜 → 1` Remember(data, style1, style2) - Stores the data and styles. Also gets the default styles from the last time both styles were set.

    tr := TextRender().DefaultEvent()
    .Remember("brat", "w:100vmin h:100vmin color:#BADD1E", "s:8vmin j:center v:center f:(Arial Narrow)")
    .Paint()

## Bitmap Methods

`? ← 🎨` __Delete

`🎨 → 0` __New

`0 ← 🎨` Free() - Deallocates the bitmap memory saving RAM. The window remains unaffected.

`🎨 → 1` Allocate(left?, top?, width?, height?) - Allocates bitmap memory for the bitmap using pre-multiplied ARGB. Starts off full of zeros.

`1 ← 🎨` Erase() - Selectively erases previous drawings by blitting a small rectangle of the bitmap with zeros.

`🎨 → 2 if 📜1 else 🎨 → 1` Fill() - Reads any pending recipes and fills the bitmap with drawings.

`2 ← 🎨` Recycle() - Prevents overwriting of the bitmap when Draw() is called.

`🎨 → 3 if 📜1 else 🎨 → 1` Resolve() - Marks the bitmap as pending overwrite at the next call to Draw().

## Window Methods

`? ← 🪟`__Delete

`🪟 → 0` __New

`0 ← 🪟` Destroy()

`🪟 → 1` Create(title?, style?, styleEx?, parent?)

`1 ← 🪟` Invalidate()

`🪟 → 2` Validate()

`2 ← 🪟` Stop()

`🪟 → 3` Start()