
# Introduction to U8log

U8log is an extension to U8g2 and U8x8. It implements a text window with 
automatic vertical scrolling. Text is written to the current cursor position
within the text window. The cursor position is modified by special character 
commands:

| Char | Decimal | Description |
|---|---|---|
| `\n` | 10 | Goto first position of the next line.  |
| `\r` | 13 | Goto first position of the same line.  |
| `\t` | 9 | Jump to the next tab position.  |
| `\f` | 12 | Clear the screen and goto upper left corner.  |


U8log can be used for:
 * Output of boot/startup information
 * Error logging
 * Debugging
 * Output of sensor values
 

Features:
 * Vertical scolling
 * All features of Arduino `Serial.print` are supported
 * Automatic or manual display update
 

 