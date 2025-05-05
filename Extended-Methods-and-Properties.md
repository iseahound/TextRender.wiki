##### This page provides an in-depth view of all methods and properties. For a general overview and examples see [Methods and Properties](https://github.com/iseahound/TextRender/wiki/Methods-and-Properties).

There are 3 states: 📜 recipe, 🎨 bitmap, and 🪟 window.

* 📜 recipe (0, 1) - There are saved instructions (1) or there are not (0).
* 🎨 bitmap (0, 1, 2, 3) - Unallocated (0). Allocated but not drawn (1). Filled with drawings (2). Pending overwrite (3).
* 🪟 window (0, 1, 2, 3) - No window (0). Created but invalid (1). Visibly rendered (2). Active timers are set (3).

The combination of (📜 × 🎨 × 🪟) induces a (4 × 4 × 2) tensor or a cube with 32 states. Each function has been formally verified and proved to reside in exactly one of those 32 states. As all of the methods obey **compositionality**, there is no chance of reaching an invalid state and therefore no bugs when calling methods.

## 