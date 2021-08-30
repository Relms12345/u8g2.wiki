
[tocstart]: # (toc start)

[tocend]: # (toc end)

# Introduction

## MUI

The monochrome minimal graphical user interface (MUI) is a small addon for u8g2 library.
The purpose is to create interactive user interfaces with u8g2. 
MUI itself is device independent and can be used without u8g2.

Key features:

 * Event Processing
 * User interface drawing
 * Predefined user element
 * User interface definition in PROGMEM for AVR systems
 * Small code size
 
## Graphical User Interface

### Generic Approach

Software for a graphical user interface usually processes the following steps:

 1. Draw the user interface on a display. 
 2. Detect user input events (like a button press)
 3. Map the user input event to a user interface action (like moving the focus or changing a value)
 4. Execute the user interface action (and continue with 1.)
 
### Embedded Systems (Arduino)

For a small microcontroller, the user interface and your own code and display procedures
need to coexist. In fact it might be required that both parts share the same display.
It may look like this:

  a. Check if the user interface is active or not
  b. User interface is active
    1. Draw user interface
    2. Detect user input events
    3. Map user input to interface actions
    4. Execute user interface action
    5. Optional: Check whether the user interface is inactive
  c. Other uC code is active
    1. Draw something on the display
    2. Check if the user wants to go back to the menu
  d. Continue with a)
