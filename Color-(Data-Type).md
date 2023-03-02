Either an [[Array\|Array (Data Type)]] of 3 [[Floats\|Float (Data Type)]] between 0 and 1 or a [[String\|String (Data Type)]] representing a hexadecimal #RRGGBB color value, this always starts with a `#`.

I would suggest googling a color picker and going with the hexadecimal value if you're unsure as to how colors work.

### Examples

```json
"color": "#ff0000"
```
This example is a color value of red 255 (ff = 255), green 0, and blue 0. This outputs [red](https://g.co/kgs/vX2t6N).

```json
"color": [
  "red": 1.0,
  "green": 1.0,
  "blue": 0.0
]
```
This example is a color value of red 255 (1.0 * 255), green 255 (1.0 * 255), and blue 0 (0.0 * 255). This outputs [yellow](https://g.co/kgs/69EXv3).