## Creating
To control output screen, you need to create `CLGame.Screen` object with arguments:

- `width`
  - defines the width of the screen

- `height`
  - defines the height of the screen

- `title`
  - defines the text in left up corner of the border
  - default: `"CLGame"`

- `border`
  - boolean, if `False`, the screen shows with no border
  - default `True`

- `border_symbols`
  - defines the symbols that make up the border
  - default `┌─┐││└─┘`

- `space_symbol`
  - defines the symbol that will be ignored when drawing a sprite
  - default ``"`"``

## Using
Screen object has functions:

- `print()`
  - clears the console and displays the screen with all srites and symbols that has been drawn

- `draw_symbol(x, y, symbol)`
  - adds one `symbol` to the screen at `x` and `y` from left up corner

- `draw_sprite(x, y, sprite)`
  - adds a `sprite` to the screen at `x` and `y` from left up corner

- `draw_file(x, y, path)`
  - adds a sprite from `path` to the screen at `x` and `y` from left up corner

- `fill(symbol)`
  - fills screen with defined `symbol`

- `clear()`
  - fills screen with " "

## Example
This code:
```py
import CLGame

# define screen
screen = CLGame.Screen(100, 20, title="[ Example ]", border_symbols="╭─╮││╰─╯")

screen.fill(".")

# draw lines from symbols
for i in range(20):
    screen.draw_symbol(i, i, "#")
    
for i in range(20):
    screen.draw_symbol(i+50, i, "@")

# define sprite
sprite = ""
sprite += "This is big empty sapce\n"
sprite += "+--------------------+\n"
sprite += "|                    |\n"
sprite += "|                    |\n"
sprite += "|                    |\n"
sprite += "|                    |\n"
sprite += "|                    |\n"
sprite += "|                    |\n"
sprite += "|                    |\n"
sprite += "|                    |\n"
sprite += "+--------------------+\n"

# draw sprite
screen.draw_sprite(0, 0, sprite)

# change " " to space_symbol
sprite = sprite.replace(" ", "`")

# draw sprite again
screen.draw_sprite(50, 0, sprite)

# print screen
screen.print()
```

Outputs:
```
╭[ Example ]─────────────────────────────────────────────────────────────────────────────────────────╮
│This is big empty sapce...........................This.is.big.empty.sapce...........................│
│+--------------------+............................+--------------------+............................│
│|                    |............................|.@..................|............................│
│|                    |............................|..@.................|............................│
│|                    |............................|...@................|............................│
│|                    |............................|....@...............|............................│
│|                    |............................|.....@..............|............................│
│|                    |............................|......@.............|............................│
│|                    |............................|.......@............|............................│
│|                    |............................|........@...........|............................│
│+--------------------+............................+--------------------+............................│
│...........#.................................................@......................................│
│............#.................................................@.....................................│
│.............#.................................................@....................................│
│..............#.................................................@...................................│
│...............#.................................................@..................................│
│................#.................................................@.................................│
│.................#.................................................@................................│
│..................#.................................................@...............................│
│...................#.................................................@..............................│
╰────────────────────────────────────────────────────────────────────────────────────────────────────╯
```