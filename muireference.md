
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

  1. Check if the user interface is active or inactive
  2. If user interface is active: Draw UI, handle events, execute actions (see above)
  3. If user interface is inactive: Draw costum code, check whether user wants to return to the menu system

### Definitions

Definitions for some terms, used in this documentation.

 * **Form**
    * A form describes the content of one full display screen. 
    * The user interface must include at least one form. 
    * Each form includes one or more fields (see below). 
    * MUI supports up to 256 forms. 
    * Each form in MUI has a unique number (0..255).
  
 * **Field**
    * A field is an element of a form.
    * A field can be an interactive element, like a button or a selection box
    * A field can be a static element, like a text label or an icon
    * In other user interface libraries, fields are also called widgets
    
  