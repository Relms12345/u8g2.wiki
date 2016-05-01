
[tocstart]: # (toc start)

  * [Rebuild](#rebuild)
  * [Release](#release)
  * [Arduino IDE](#arduino-ide)
    * [Library ](#library-)
  * [Test Devices](#test-devices)
    * [Digispark ATTiny Model A (LED at Pin 1)](#digispark-attiny-model-a-led-at-pin-1)
  * [Images](#images)

[tocend]: # (toc end)

# Rebuild

Rebuilding a all font c code, font pictures and all font related md (Github markdown) files:
```
tools/font/build$ make clean
tools/font/build$ make build1
tools/font/build$ ./build1
tools/font/build$ make clean
tools/font/build$ make build2
tools/font/build$ ./build2
```

The font pictures must be copied manually to the wiki:
```
tools/font/build$ cp *.png ~/git/u8g2.wiki/fntpic/.
```

Some pictures are too large for the build processor. These pictures have to be generated with bdfconv. 
After this, overwrite the incomplete pictures.
```
tools/font/bdfconv$ make chinese
tools/font/bdfconv$ cp u8g2_font_*.png ~/git/u8g2.wiki/fntpic/.
```


The updated font md files will clear the TOC. This has to be rebuild also:
```
tools/mdtoc$ make wiki
```
The makefile target "wiki" will update all markdown files in the wiki. All modified markdown files will get a generated table of content. Labels are inserted before and after the TOC. Do not delete these labels.

# New Displays

Every display has its own display procedure. All display specific communication happens through this procedure. The procedure should be located in a c file with the prefix `u8x8_d_` and the function name *must* have the following form: `u8x8_d_<controller>_<display>()`






# Release

# Arduino IDE

## Library 

A library, which has been installed via local zip file, is located in the
"Arduino/libraries" folder. 


# Test Devices

## Digispark ATTiny Model A (LED at Pin 1)
 * Github: https://github.com/digistump/DigistumpArduino
 * Boards Manager URL: http://digistump.com/package_digistump_index.json
 * Board: Digispark Default 16.5 MHz
 * Product Specification: https://digistump.com/wiki/digispark/tutorials/digispark
 * Defines: `__AVR_ATtiny85__`
 * Test Environment: Arduino 1.6.5 on Linux Desktop
 * Display: SSD1306 I2C OLED, Pin 0: Data, Pin 2: Clock

# Images
 * LED light, white background
 * ISO 200, Cloud, 1/60 (A)

# Defines

## GCC
  * Show gcc buildin macros: `gcc -dM -E - < /dev/null`

## `F_CPU`

  * F\_CPU must be defined and must expand to the CPU frequency in hertz (e.g. -DF\_CPU=16000000L)

## Identify Environment

  * `ARDUINO`: Version number of the Arduino Environment. 100 for 1.00.
  * `__AVR__`: Atmel AVR
  * `__18CXX`: MPLAB C18 (PIC)
  * `__PIC32MX`: PIC32
  * `__XC8` MPLAB XC8 Compiler (Microchip)
  * `__PIC18` MPLAB XC8 Compiler with selected PIC18 device
  * `__arm__`: GCC ARM (Arduino Due)
  * `__SAM3X8E__`: Arduino Due 
  * `__AVR_ARCH__`: Values 2 and 25 are ATTiny
  * `__XTENSA__`, `__xtensa__`: gcc predefined for xtensa architecture (ESP8266)
  * `ARDUINO_ARCH_ESP8266`, `ESP8266`: Defined by the esp8266 Arduino board file
