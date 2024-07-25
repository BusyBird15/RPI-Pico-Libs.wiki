This module works with all Pico models and a 16x2 LCD display. If you are familiar with Arduino's LCD library, this one will be very easy to learn.<br><br>


**Import the module**<br>
Simply add the [LCD API file](https://github.com/BusyBird15/RPI-Pico-Libs/blob/main/lcd_api.py) and [LCD Module](https://github.com/BusyBird15/RPI-Pico-Libs/blob/main/lcd.py) to the root directory of your Pico board. Once finished, import it into your `main.py` file with:
```python
import lcd
```
<br><br>

**Setup the module**<br>
Replace the following with the correct pin number:
```python
lcd.setup(rs, e, d4, d5, d6, d7)
```
<br><br>

**Move the cursor**<br>
The cursor is an invisible marker where the next character will be printed on the display. To move it, simply use:
```python
lcd.setCursor(1, 10)
# lcd.setCursor(row, column)
# Row is 0-1 and column is 0-15
```
You can also go back to the upper left corner by just using:
```python
lcd.returnHome()
```
Last, you can move over one from the current position easily:
```python
lcd.moveCursorRight()
```
<br><br>

**Print text**<br>
The `prnt` function accepts strings, lists, integers, floats, etc.:
```python
lcd.prnt("Hello, World!")
lcd.prnt([1, 2, 3])
lcd.prnt(13)
```
You can also print at a specific location:
```python
lcd.prntSpecial(row, column, string)
```
<br><br>

**Clear the display**<br>
```python
lcd.clear()
```
Or just clear the top or bottom rows:
```python
lcd.clearTop()
lcd.clearBottom()
```
<br><br>