

# C++ Example

```
#include <Arduino.h>
#include <SPI.h>
#include <U8g2lib.h>

U8G2_SSD1306_128X64_NONAME_1_4W_SW_SPI u8g2(U8G2_R0, /* clock=*/ 13, /* data=*/ 11, /* cs=*/ 10, /* dc=*/ 9, /* reset=*/ 8);

void setup(void) {
  u8g2.begin();
}

void loop(void) {
  u8g2.firstPage();
  do {
    u8g2.setFont(u8g2_font_ncenB14_tr);
    u8g2.drawStr(0,15,"Hello World!");
  } while ( u8g2.nextPage() );
  delay(1000);
}

```

All available constructors are listed in the [setup guide](u8g2setupcpp).


# Reference

## begin
  * **C++ Prototype:**
```
void U8G2::begin(void)    
```
  * **Description:** Simplified setup procedure of the display for the Arduino enviornment.
See the [setup guide](u8g2setupcpp) for the selection of a suitable U8g2 constructor.
This function will reset, configure, clear and disable power save mode of
the display. `begin` will call  
1. [initDisplay](u8g2reference#initdisplay)
2. [clearDisplay](u8g2reference#cleardisplay)
3. [setPowerSave](u8g2reference#setpowersave)
  * **Arguments:** -
  * **Returns:** -
  * **See also:** [initDisplay](u8g2reference#initdisplay) [setPowerSave](u8g2reference#setpowersave) [clearDisplay](u8g2reference#cleardisplay) [U8X8::begin](u8x8reference#begin)
  * **Example:**
```
void setup(void) {
  u8g2.begin();
}

void loop(void) {
  u8g2.firstPage();
  do {
    u8g2.setFont(u8g2_font_ncenB14_tr);
    u8g2.drawStr(0,20,"Hello World!");
  } while ( u8g2.nextPage() );
  delay(1000);
```
![ref/u8g2_hello_world.png](ref/u8g2_hello_world.png)



