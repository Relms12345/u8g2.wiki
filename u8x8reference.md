## begin
  * **C++ Prototype:**
```
void U8X8::begin(void)    
```
  * **Description:** Simplified setup procedure for the Arduino enviornment.
This function will reset, configure, clear and disable power save mode of
the display. `begin` will call  
1. [initDisplay](u8x8reference#initDisplay)
2. [clearScreen](u8x8reference#clearScreen)
3. [setPowerSave](u8x8reference#setPowerSave)
  * **Arguments:** -
  * **Returns:** -
  * **See also:** [initDisplay](u8x8reference#initDisplay) [setPowerSave](u8x8reference#setPowerSave) [clearScreen](u8x8reference#clearScreen)
  * **Example:**
```
void setup(void) {
  u8x8.begin();
}

void loop(void) {
  u8x8.setFont(u8x8_font_chroma48medium8_r);
  u8x8.drawString(0,0,"Hello World!");
  delay(1000);
}
```
![ref/u8x8_hello_world.png](ref/u8x8_hello_world.png)

## clearScreen
  * **C++ Prototype:**
```
void U8X8::clearScreen(void)    
```
  * **C Prototype:**
```
uint8_t u8x8_ClearScreen(u8x8_t *u8x8);
```
  * **Description:** Clears all pixel on the screen. This procedure is
also called from [begin](u8x8reference#begin).
  * **Arguments:**
    * `u8x8`: A pointer to the u8x8 structure.
  * **Returns:** -
  * **See also:** [begin](u8x8reference#begin) 

## drawString
  * **C++ Prototype:**
```
void U8X8::drawString(uint8_t x, uint8_t y, const char *s)    
```
  * **C Prototype:**
```
uint8_t u8x8_DrawString(u8x8_t *u8x8, uint8_t x, uint8_t y, const char *s);
```
  * **Description:** Draw a string. The first character is placed in column `x` and row `y`.
  * **Arguments:**
    * `u8x8`: A pointer to the u8x8 structure.
    * `x`, `y`: Position of the first character.
    * `s`:  Text.
  * **Returns:** -
  * **See also:** [setFont](u8x8reference#setFont) 
  * **Example:**
```
u8x8.drawString(0, 0, "Hello World");  
```
![ref/u8x8_hello_world.png](ref/u8x8_hello_world.png)



## initDisplay
  * **C++ Prototype:**
```
void U8X8::initDisplay(void)    
```
  * **C Prototype:**
```
uint8_t u8x8_InitDisplay(u8x8_t *u8x8);
```
  * **Description:** Reset and configure the display. This procedure must be called
before any other procedures draw something on the display. This procedure leaves 
the display in a power save mode. In order to see something on the screen, 
disable power save mode first ([setPowerSave](u8x8reference#setPowerSave)).
This procedure is called by the [begin](u8x8reference#begin) procedure. Either
[begin](u8x8reference#begin) or `initDisplay` must be called initially.
  * **Arguments:**
    * `u8x8`: A pointer to the u8x8 structure.
  * **Returns:** -
  * **See also:** [setPowerSave](u8x8reference#setPowerSave) [begin](u8x8reference#begin) 
  * **Example:**

## setPowerSave
  * **C++ Prototype:**
```
void U8X8::setPowerSave(uint8_t is_enable)
```
  * **C Prototype:**
```
uint8_t u8x8_SetPowerSafe(u8x8_t *u8x8, uint8_t is_enable);
```
  * **Description:** Activates (`is_enable = 1`) or disables (`is_enable = 0`) the power save mode
of the display. With activated power save mode, nothing will be seen on the display.
The content of the RAM of the display is not changed. 
This procedure is also called from [begin](u8x8reference#begin).
  * **Arguments:**
    * `u8x8`: A pointer to the u8x8 structure.
    * `is_enable`: Enable (1) or disable (0) power save mode for the display.
  * **Returns:** -
  * **See also:** [begin](u8x8reference#begin) 
