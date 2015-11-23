# Captainrc, the manuscript
The manuscript wraps everything up, combining the daemon abilities with the
provided scripts to create the visual aspect.

## Bar
The manuscript comes with a set of *required* keys under the **bar** section.
These affect the actual bar, and don't specifically have much todo with the
seperate scripts.

| key        | fallback      | type | description
|------------|---------------|------|------------
| background | `#FF000000`   | str  | The background color of the bar.
| foreground | `#FFFFFFFF`   | str  | The foreground color of the bar.
| position   | `||`          | str  | The format of the output send to the bar. You can specify between 0 and 2 pipes, they act as logical delimiters for alignment. You can specify multiple scripts in the alignment by splitting them with a colon (:). There is no limit of scripts one can specify. You are also free to specify the same script multiple times.
| height     | `20`          | int  | The height of the bar
| offset     | `0`           | int  | The top offset in the bar.
| fonts      | `monospace-9` | arr  | The fonts used by the bar, they're passed to the bar in logical order. Therefor the first font specified in the array, will also be the first one to be passed to the bar.
| dock       | `top`         | str  | The location of the bar, either `top` or `bottom`.

An example section could look like this.

```
[bar]
background = "#FF000123"
foreground = "#FF123BBB"
position = "|title|volume:clock"
height = 25
fonts = "monospace-11"
dock = "bottom"
offset = 0
```

## Script
Every script created in the treasure chest is entitled to his own section in the
manuscript. You can add one by simply putting `[<name>]` and enter a newline
after that. Make sure that the <name> matches the name used in the treasure
chest. Just like the `[bar]`, it uses a series of keys. The `foreground` and
`background` are exactly the same and the documentation for this can be found in
the `[bar]` section.


| key          | fallback    | type | description
|--------------|-------------|------|------------
| underline    | `false`     | bool | Wheter to draw a line under the current section.
| overline     | `false`     | bool | Wheter to draw a line above the current section.
| line         | `#FFFFFFFF` | str  | The overline and underline color.
| display      | `false`     | bool | Wheter to display the section or not. This can be used to temporarily disable displaying a certain section.
| reload       | `5`         | int  | The time for the script to reload the output. It would make sense that the current window section updates more frequently then the clock section.
| mouse-left   | `none`      | str  | The command to trigger when pressing the left mouse button.
| mouse-right  | `none`      | str  | The command to trigger when pressing the right mouse button.
| mouse-middle | `none`      | str  | The command to trigger when pressing the middle mouse button.
| scroll-down  | `none`      | str  | The command to trigger when scrolling down.
| scroll-up    | `none`      | str  | The command to trigger when scrolling up.

An example section could look like this.

```
[clock]
background = "#FF000000"
foreground = "#FFFFFFFF"
display = true
overline = true
underline = true
scroll-up = "notify-send 'Being scrolled!'"
mouse-left = "urxvt"
reload = 5
```
