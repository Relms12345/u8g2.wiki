


# How to connect a display to U8g2 Library?

## Identifiy the display

You need to know the controller and the size of your display (Note: "Controllerless"
displays are not supported by U8g2).
In this example, we will use a ST7920 128x64 display. It has a ST7920 controller 
with a 128x64 LCD .

For U8g2 you have to select a matching constructor for the correct initialization of
the display. Select a constructor from this page: 
[C++ Setup/Arduino Constructor List](u8g2setupcpp)

Often the constructor is also mentioned in the examples. But you may need to 
uncomment the matching constructor.

For this example, locate the ST7920 128x64 [section](u8g2setupcpp#st7920-128x64).



