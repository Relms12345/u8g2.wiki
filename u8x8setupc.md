
[tocstart]: # (toc start)

  * [Introduction](#introduction)
  * [Setup Function Reference](#setup-function-reference)
    * [SSD1306 128X64_NONAME](#ssd1306-128x64_noname)
    * [SSD1306 128X64_NONAME](#ssd1306-128x64_noname)
    * [SH1106 128X64_NONAME](#sh1106-128x64_noname)
    * [SH1106 128X64_NONAME](#sh1106-128x64_noname)
    * [SSD1306 128X32_UNIVISION](#ssd1306-128x32_univision)
    * [SSD1306 128X32_UNIVISION](#ssd1306-128x32_univision)
    * [LD7032 60X32](#ld7032-60x32)
    * [LD7032 60X32](#ld7032-60x32)
    * [ST7920 192X32](#st7920-192x32)
    * [ST7920 192X32](#st7920-192x32)
    * [ST7920 128X64](#st7920-128x64)
    * [ST7920 128X64](#st7920-128x64)
    * [LS013B7DH03 128X128](#ls013b7dh03-128x128)
    * [UC1701 EA_DOGS102](#uc1701-ea_dogs102)
    * [ST7565 EA_DOGM128](#st7565-ea_dogm128)
    * [ST7565 NHD_C12832](#st7565-nhd_c12832)
  * [Links](#links)

[tocend]: # (toc end)

# Introduction

# Setup Function Reference

## SSD1306 128X64_NONAME
| Controller "ssd1306", Display "128x64_noname" |
|---|
| u8x8_Setup(u8x8_d_ssd1306_128x64_noname, u8x8_cad_001, u8x8_byte_4wire_sw_spi, uC specific) |
| u8x8_Setup(u8x8_d_ssd1306_128x64_noname, u8x8_cad_001, u8x8_byte_3wire_sw_spi, uC specific) |
| u8x8_Setup(u8x8_d_ssd1306_128x64_noname, u8x8_cad_001, u8x8_byte_8bit_6800mode, uC specific) |
| u8x8_Setup(u8x8_d_ssd1306_128x64_noname, u8x8_cad_001, u8x8_byte_8bit_8080mode, uC specific) |

## SSD1306 128X64_NONAME
| Controller "ssd1306", Display "128x64_noname" |
|---|
| u8x8_Setup(u8x8_d_ssd1306_128x64_noname, u8x8_cad_ssd13xx_i2c, u8x8_byte_sw_i2c, uC specific) |
| u8x8_Setup(u8x8_d_ssd1306_128x64_noname, u8x8_cad_ssd13xx_i2c, uc specific, uC specific) |

## SH1106 128X64_NONAME
| Controller "sh1106", Display "128x64_noname" |
|---|
| u8x8_Setup(u8x8_d_sh1106_128x64_noname, u8x8_cad_001, u8x8_byte_4wire_sw_spi, uC specific) |
| u8x8_Setup(u8x8_d_sh1106_128x64_noname, u8x8_cad_001, u8x8_byte_3wire_sw_spi, uC specific) |
| u8x8_Setup(u8x8_d_sh1106_128x64_noname, u8x8_cad_001, u8x8_byte_8bit_6800mode, uC specific) |
| u8x8_Setup(u8x8_d_sh1106_128x64_noname, u8x8_cad_001, u8x8_byte_8bit_8080mode, uC specific) |

## SH1106 128X64_NONAME
| Controller "sh1106", Display "128x64_noname" |
|---|
| u8x8_Setup(u8x8_d_sh1106_128x64_noname, u8x8_cad_ssd13xx_i2c, u8x8_byte_sw_i2c, uC specific) |
| u8x8_Setup(u8x8_d_sh1106_128x64_noname, u8x8_cad_ssd13xx_i2c, uc specific, uC specific) |

## SSD1306 128X32_UNIVISION
| Controller "ssd1306", Display "128x32_univision" |
|---|
| u8x8_Setup(u8x8_d_ssd1306_128x32_univision, u8x8_cad_001, u8x8_byte_4wire_sw_spi, uC specific) |
| u8x8_Setup(u8x8_d_ssd1306_128x32_univision, u8x8_cad_001, u8x8_byte_3wire_sw_spi, uC specific) |
| u8x8_Setup(u8x8_d_ssd1306_128x32_univision, u8x8_cad_001, u8x8_byte_8bit_6800mode, uC specific) |
| u8x8_Setup(u8x8_d_ssd1306_128x32_univision, u8x8_cad_001, u8x8_byte_8bit_8080mode, uC specific) |

## SSD1306 128X32_UNIVISION
| Controller "ssd1306", Display "128x32_univision" |
|---|
| u8x8_Setup(u8x8_d_ssd1306_128x32_univision, u8x8_cad_ssd13xx_i2c, u8x8_byte_sw_i2c, uC specific) |
| u8x8_Setup(u8x8_d_ssd1306_128x32_univision, u8x8_cad_ssd13xx_i2c, uc specific, uC specific) |

## LD7032 60X32
| Controller "ld7032", Display "60x32" |
|---|
| u8x8_Setup(u8x8_d_ld7032_60x32, u8x8_cad_011, u8x8_byte_4wire_sw_spi, uC specific) |

## LD7032 60X32
| Controller "ld7032", Display "60x32" |
|---|
| u8x8_Setup(u8x8_d_ld7032_60x32, u8x8_cad_ld7032_i2c, u8x8_byte_sw_i2c, uC specific) |
| u8x8_Setup(u8x8_d_ld7032_60x32, u8x8_cad_ld7032_i2c, uc specific, uC specific) |

## ST7920 192X32
| Controller "st7920", Display "192x32" |
|---|
| u8x8_Setup(u8x8_d_st7920_192x32, u8x8_cad_001, u8x8_byte_8bit_8080mode, uC specific) |

## ST7920 192X32
| Controller "st7920", Display "192x32" |
|---|
| u8x8_Setup(u8x8_d_st7920_192x32, u8x8_cad_st7920_spi, u8x8_byte_4wire_sw_spi, uC specific) |
| u8x8_Setup(u8x8_d_st7920_192x32, u8x8_cad_st7920_spi, uc specific, uC specific) |

## ST7920 128X64
| Controller "st7920", Display "128x64" |
|---|
| u8x8_Setup(u8x8_d_st7920_128x64, u8x8_cad_001, u8x8_byte_8bit_8080mode, uC specific) |

## ST7920 128X64
| Controller "st7920", Display "128x64" |
|---|
| u8x8_Setup(u8x8_d_st7920_128x64, u8x8_cad_st7920_spi, u8x8_byte_4wire_sw_spi, uC specific) |
| u8x8_Setup(u8x8_d_st7920_128x64, u8x8_cad_st7920_spi, uc specific, uC specific) |

## LS013B7DH03 128X128
| Controller "ls013b7dh03", Display "128x128" |
|---|
| u8x8_Setup(u8x8_d_ls013b7dh03_128x128, u8x8_cad_001, u8x8_byte_4wire_sw_spi, uC specific) |

## UC1701 EA_DOGS102
| Controller "uc1701", Display "ea_dogs102" |
|---|
| u8x8_Setup(u8x8_d_uc1701_ea_dogs102, u8x8_cad_001, u8x8_byte_4wire_sw_spi, uC specific) |
| u8x8_Setup(u8x8_d_uc1701_ea_dogs102, u8x8_cad_001, u8x8_byte_3wire_sw_spi, uC specific) |
| u8x8_Setup(u8x8_d_uc1701_ea_dogs102, u8x8_cad_001, u8x8_byte_8bit_6800mode, uC specific) |
| u8x8_Setup(u8x8_d_uc1701_ea_dogs102, u8x8_cad_001, u8x8_byte_8bit_8080mode, uC specific) |

## ST7565 EA_DOGM128
| Controller "st7565", Display "ea_dogm128" |
|---|
| u8x8_Setup(u8x8_d_st7565_ea_dogm128, u8x8_cad_001, u8x8_byte_4wire_sw_spi, uC specific) |
| u8x8_Setup(u8x8_d_st7565_ea_dogm128, u8x8_cad_001, u8x8_byte_3wire_sw_spi, uC specific) |
| u8x8_Setup(u8x8_d_st7565_ea_dogm128, u8x8_cad_001, u8x8_byte_8bit_6800mode, uC specific) |
| u8x8_Setup(u8x8_d_st7565_ea_dogm128, u8x8_cad_001, u8x8_byte_8bit_8080mode, uC specific) |

## ST7565 NHD_C12832
| Controller "st7565", Display "nhd_c12832" |
|---|
| u8x8_Setup(u8x8_d_st7565_nhd_c12832, u8x8_cad_001, u8x8_byte_4wire_sw_spi, uC specific) |
| u8x8_Setup(u8x8_d_st7565_nhd_c12832, u8x8_cad_001, u8x8_byte_3wire_sw_spi, uC specific) |
| u8x8_Setup(u8x8_d_st7565_nhd_c12832, u8x8_cad_001, u8x8_byte_8bit_6800mode, uC specific) |
| u8x8_Setup(u8x8_d_st7565_nhd_c12832, u8x8_cad_001, u8x8_byte_8bit_8080mode, uC specific) |

# Links
 * [U8g2 C Setup](u8g2setupc)
 * [U8g2 C++ Setup](u8g2setupcpp)
 * [U8x8 Function Reference](u8x8reference)
 * [U8x8 C Setup](u8x8setupc)
 * [U8x8 C++ Setup](u8x8setupcpp)
