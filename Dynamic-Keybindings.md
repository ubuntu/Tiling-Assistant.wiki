The keyboard shortcuts

- `Toggle Maximization`, `Tile to top`
- `Tile to bottom`
- `Tile to left`
- `Tile to right`

will change their behavior depending on the focused window's tiling state. If you enable this setting, you can choose between the 4 behaviors:

- [Window Focus](#window-focus)
- [Tiling State](#tiling-state)
- [Tiling State (Windows)](#tiling-state-windows)
- [Favorite Layout](#favorite-layout)

## Window Focus

If a window is tiled and there is a window in its tile group in the direction of the pressed shortcut, switch focus to that window. Otherwise just tile the window according to the shortcut like usual.

For example, window L is tiled to the left and window R is tiled to the right. If window L has focus and `Tile to right` is pressed, window R will be focused. If window R didn't exist, window L would just tile to the right screen half.

https://user-images.githubusercontent.com/53054301/224428401-5e0ade78-416d-4e5c-b123-d45dc7b23a3c.mp4

### Required Extension Version

- 23

## Tiling State

A tiled window will switch to a different tiling state based on the pressed shortcut. If there is no appropriate new tiling state, the window will use the default action for the shortcut.

For instance, if a window is tiled to the left screen half and `Tile to bottom` is pressed, the window will tile to the bottom-left quarter.

https://user-images.githubusercontent.com/53054301/224428454-73390a55-a383-473f-94ee-40bda3290494.mp4

### Required Extension Version

- 23

## Tiling State (Windows)

This behaves exactly the same as [Tiling State](#tiling-state) with one exception. When you use the `Tile to bottom` shortcut on a window, minimize it, if either it isn't tiled yet or it's already tiled to the bottom screen half.

https://user-images.githubusercontent.com/53054301/224428492-f414c3bd-5649-434b-8b5c-64fdc92b4c9c.mp4

### Required Extension Version

- 24

## Favorite Layout

If this setting is enabled, pressing one of the listed shortcuts, will move the window along the favorite layout. See [Layouts](https://github.com/Leleat/Tiling-Assistant/wiki/Layouts) for information on how to set one up and mark it as a favorite.

https://user-images.githubusercontent.com/53054301/224428515-0e578747-7d3f-49a7-b570-7d91f6f690b0.mp4

<p align="center">
    <small>(The artifacts during the animation are only visible in the video)</small>
</p>

### Required Extension Version

- 39
