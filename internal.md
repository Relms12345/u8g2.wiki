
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

