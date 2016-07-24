
[tocstart]: # (toc start)

  * [16 Jul 2016: T6963 240x128 LCD](#16-jul-2015-t6963-240x128-lcd)
  * [25 Jun 2016: ST7920 128x64 LCD](#25-jun-2015-st7920-128x64-lcd)
  * [23 Jun 2016: LD7032 60x32 OLED](#23-jun-2015-ld7032-60x32-oled)
  * [23 Jun 2016: Arduboy (SSD1306 controller)](#23-jun-2015-arduboy-ssd1306-controller)
  * [3 Dec 2015: DOGS102 (UC1701 controller)](#3-dec-2015-dogs102-uc1701-controller)
  * [3 Dec 2015: SSD1306 Test board](#3-dec-2015-ssd1306-test-board)

[tocend]: # (toc end)

# 16 Jul 2016: T6963 240x128 LCD

![img/t6963.jpg](img/t6963.jpg)

I reactivated my old T6963 for testing with u8g2. The black box at the 
upper right is the negative voltage generater. The 9V battery is used for
the backlight LED.

```
U8G2_T6963_240X128_1_8080 u8g2(U8G2_R0, 8, 9, 10, 11, 4, 5, 6, 7, /*enable=*/ 17, /*cs=*/ 14, /*dc=*/ 15, /*reset=*/ 16); // Connect RD with +5V, FS0 and FS1 with GND
```


# 25 Jun 2016: ST7920 128x64 LCD

![img/st7920.jpg](img/st7920.jpg)

This is one of the common ST7920 based LCDs. 

```
U8G2_ST7920_128X64_1_SW_SPI u8g2(U8G2_R0, /* clock=*/ 13, /* data=*/ 11, /* CS=*/ 10, /* reset=*/ 8);
```

# 23 Jun 2016: LD7032 60x32 OLED

![img/ld7032.jpg](img/ld7032.jpg)

A very small OLED with the LD7032 controller. Unfortunately, u8x8 API is not
supported, but the normal u8g2 procedures work fine.

```
U8G2_LD7032_60X32_1_4W_SW_SPI u8g2(U8G2_R0, /* clock=*/ 11, /* data=*/ 12, /* cs=*/ 9, /* dc=*/ 10, /* reset=*/ 8);	// SW SPI Nano Board
```


# 23 Jun 2016: Arduboy (SSD1306 controller)

![img/arduboy.jpg](img/arduboy.jpg)

I finally received my own Arduboy. Of course I ported U8g2 to the Ardoboy environment.
There is also a special edition of "Little Rook Chess" included in the examples:
Buttons and display of the Arduboy are supported.

This is the Arduboy 1.0 (Kickstarter Edition) constructor for U8g2:
```
U8G2_SSD1306_128X64_NONAME_1_4W_HW_SPI u8g2(U8G2_R0, /* cs=*/ 12, /* dc=*/ 4, /* reset=*/ 6);	// Arduboy (Production, Kickstarter Edition)
```

![img/arduboy_little_rook_chess.jpg](img/arduboy_little_rook_chess.jpg)


# 3 Dec 2015: DOGS102 (UC1701 controller)

![img/uc1701_dogs102_uno_board.jpg](img/uc1701_dogs102_uno_board.jpg)

A picture of the EA DOGS102 display with UC1701 controller. Probably one of my
oldest displays in my lab. 


# 3 Dec 2015: SSD1306 Test board

![img/ssd1306_uno_test_board.jpg](img/ssd1306_uno_test_board.jpg)

First picture of U8g2 library on a real display. The board is my test board
for the different communication protocols. The display module is modified (blue wires), 
so that I can use the switches to activate the different protocols.

