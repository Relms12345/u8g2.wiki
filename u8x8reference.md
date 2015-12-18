## drawString
  * **C++ Prototype:**
```
void U8x8::drawString(uint8_t x, uint8_t y, const char *s)    
```
  * **C Prototype:**
```
uint8_t u8x8_DrawString(u8x8_t *u8x8, uint8_t x, uint8_t y, const char *s);
```

  * **Description:** Draw string. The first character is placed in column `x` and row `y`. current color from index 0.
  * **Arguments:**
    * `x`, `y`: Position of the first character.
    * `s`:  Text.
  * **Returns:** -
  * **See also:** [setFont](u8x8reference#setFont) 
  * **Example:**
```
u8x8.drawString(0, 0, "Hello World");  
```
![ref/u8x8_hello_world.png](ref/u8x8_hello_world.png)



