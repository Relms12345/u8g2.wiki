
[tocstart]: # (toc start)

  * [Introduction](#introduction)
    * [The "uC specific" GPIO and Delay callback](#the-uc-specific-gpio-and-delay-callback)
    * [The Hardware interface (e.g. u8x8_byte_hw_i2c)](#the-hardware-interface-eg-u8x8_byte_hw_i2c)

[tocend]: # (toc end)

# Introduction
In order to port the U8G2 library to another MCU platform you need to provide the functions to interface directly with the MCU hardware so that the U8G2 Hardware Abstraction Layer (HAL) can issue commands etc. to the display controller.  There are two interface points for the HAL.

1. The "uC specific" GPIO and Delay callback (the last argument of the setup function)

2. The u8x8 byte communication callback (the second to last argument of the setup function)

These functions are both used as callbacks by the U8G2/U8X8 library. They are setup when you call the first initialization function e.g.
`u8x8_Setup(&u8x8, u8x8_d_ssd1306_128x64_noname, u8x8_cad_ssd13xx_i2c, u8x8_byte_hw_i2c, psoc_gpio_and_delay_cb);`

Writing a u8x8 byte communication callback is only required, if you want to use exisitung uC communication interfaces (I2C, SPI, etc). Several "bitbanging" communication callback procedures are already available:

| Byte Procedure | Description  |
|---|---|
| u8x8_byte_4wire_sw_spi | Standard 8-bit SPI communication with "four pins" (SCK, MOSI, DC, CS) | 
| u8x8_byte_3wire_sw_spi | 9-bit communication with "three pins" (SCK, MOSI, CS) | 
| u8x8_byte_8bit_6800mode | Parallel interface, 6800 format |  
| u8x8_byte_8bit_8080mode | Parallel interface, 8080 format  | 
| u8x8_byte_sw_i2c | Two wire, I2C communication | 
| u8x8_byte_ks0108 | Special interface for KS0108 controller | 


## The "uC specific" GPIO and Delay callback
The "uC specific" GPIO and Delay callback function (in fact all of the HAL function) function must conform with the function prototype:

`typedef uint8_t (*u8x8_msg_cb)(u8x8_t *u8x8, uint8_t msg, uint8_t arg_int, void *arg_ptr);`

This function is used to set and reset GPIOs (in the case if software implemented interfaces) e.g. a software I2C, SPI, 8080 or 6800 interface. In addition this function is used to implement busy-wait delays for pin timing.  This function takes a "msg" which is one of many #defines found in u8x8.h that are of the form "U8X8_MSG_GPIO" or "U8X8_DELAY" and then acts on that message using a c-style argc/argv interface.  In this specific case those are called "arg_int" and "arg_ptr".

There are two classes of messages sent by the HAL.

1. **Delay messages** of the form "U8X8_MSG_DELAY_". These messages are used to provide delay for the software implementation of I2C, SPI etc.  In order for the software (aka. bit-banged) interfaces to work you need to implement the MCU specific busy-wait loop to provide a correct amount of delay.  For the example implementation I used the Cypress PSoC specific delay functions of the form CyDelay*

2. **GPIO messages** of the form "U8X*_MSG_GPIO".  These messages are used to write 1s and 0s to the GPIOs which are being used to interface to the device. i.e. the SCL/SDA or Reset or CS etc.  For the example implementation I used the Cypress pin write functions which all take the form of "pinname_Write()".
 
## The Hardware interface (e.g. u8x8_byte_hw_i2c)
In order to interface to the communication port of the display controller you need to have a byte orientated interface i.e. SPI, I2C, etc.  This interface may either be implemented as a bit-banged software interface or using the MCU specific hardware.  A software bit-banged interface is provided as part of the U8X8 library in u8x8_byte.c for

1. I2C (u8x8_byte_sw_i2c)

2. 4-Wire SPI (u8x8_byte_4wire_sw_spi)

3. 3-Wire SPI (u8x8_byte_3wire_sw_spi)

4. 6800 (u8x8_byte_8bit_6800mode)

5. 8080 (u8x8_byte_8bit_8080mode)

The above functions use the uC specific gpio and delay functions defined by you.

If you want to use the MCU specific hardware for these communication interfaces you can create your own function.  This function must conform to the prototype:

`typedef uint8_t (*u8x8_msg_cb)(u8x8_t *u8x8, uint8_t msg, uint8_t arg_int, void *arg_ptr);`

The HW interface function needs to handle message from the rest of the system. The messages that you need to implement are:

1. U8X8_MSG_BYTE_SEND

2. U8X8_MSG_BYTE_INIT

3. U8X8_MSG_BYTE_END_TRANSFER

4. U8X8_MSG_BYTE_START_TRANSFER
