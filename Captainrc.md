# Captainrc, the manuscript
The manuscript wraps everything up, combining the daemon abilities with the
provided scripts to create the visual aspect.

## Bar
The manuscript comes with a set of *required* keys under the **bar** section.
These affect the actual bar, and don't specifically have much todo with the
seperate scripts.

### background
#### default
`#FF000000`
#### example
`#FF000000`, `#BB11AB99`, `#0F0F0F0F`
#### type
String
#### description
The foreground color of the bar.

### foreground
#### default
`#FFFFFFFF`
#### example
`#FF000000`, `#BB11AB99`, `#0F0F0F0F`
#### type
String
#### description
The foreground color of the bar.

### position
#### default
`||`
#### example
`volume|title|clock`, `volume`, `||clock:clock`
#### type
String
#### description
The format of the output send to the bar. You can specify between 0 and 2 pipes
(|), they act as logical delimiters for alignment. You can specify multiple scripts
in the alignment by splitting them with a colon (:). There is no limit of scripts
one can specify. You are also free to specify the same script multiple times.

### height
#### default
`20`
#### example
`5`, `40`, `20`
#### type
Integer
#### description
The height of the bar.

### fonts
#### default
`monospace-9`
#### example
```
monospace-9
serif-9
```
#### type
Array
#### description
The fonts used by the bar, they're passed to the bar in logical order. Therefor
the first font specified in the array, will also be the first one to be passed
to the bar..

### offset
#### default
`0`
#### example
`0`, `3`, `5`
#### type
Integer
#### description
The top offset in the bar.

### dock
#### default
`top`
#### example
`top`, `bottom`
#### type
String
#### description
The location of the bar, either `top` or `bottom`.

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

### display
#### default
`false`
#### example
`true`, `false`
#### type
Boolean
#### description
Wheter to display the section or not. This can be used to temporarily disable
displaying a certain section.

### overline
#### default
`false`
#### example
`true`, `false`
#### type
Boolean
#### description
Wheter to draw a line above the current section.

### underline
#### default
`false`
#### example
`true`, `false`
#### type
Boolean
#### description
Wheter to draw a line under the current section.

### reload
#### default
`5`
#### example
`0.1`, `1`, `5`
#### type
Integer
#### description
The time for the script to reload the output. It would make sense that the
current window section updates more frequently then the clock section.

---

Every section also has mouse events available to them, by default all of these
are disabled.

### mouse-middle
### mouse-right
### mouse-left
### scroll-down
### scroll-up
#### default
`5`
#### example
`0.1`, `1`, `5`
#### type
Integer
#### description
The time for the script to reload the output. It would make sense that the
current window section updates more frequently then the clock section.
