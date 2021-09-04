

[tocstart]: # (toc start)

  * [Introduction](#introduction)
    * [MUI](#mui)
    * [Graphical User Interface](#graphical-user-interface)
  * [Minimal Example](#minimal-example)
    * [Includes and Constructors](#includes-and-constructors)
    * [MUIF](#muif)
    * [ Form Definition String (FDS)](#-form-definition-string-fds)
    * [Arduino Setup](#arduino-setup)
    * [Arduino Loop: Draw User Interface](#arduino-loop-draw-user-interface)
    * [Arduino Loop: Map and Execute Events](#arduino-loop-map-and-execute-events)
    * [Arduino Loop: Inactive User Interface](#arduino-loop-inactive-user-interface)
    * [Minimal Example Summary](#minimal-example-summary)
  * [MUICountDown Example](#muicountdown-example)
    * [Event Mapping and Action Execution](#event-mapping-and-action-execution)
    * [Field Processing Functions (MUIF)](#field-processing-functions-muif)
    * [Form Definition String (FDS)](#form-definition-string-fds)
    * [Leave and Enter the Menu System](#leave-and-enter-the-menu-system)
  * [MUI Reference](#mui-reference)
    * [Predefined MUI Functions](#predefine-mui-functions)

[tocend]: # (toc end)

# Introduction

## MUI

The monochrome minimal graphical user interface (MUI) is a small addon for u8g2 library.
The purpose is to create interactive user interfaces with u8g2. 
MUI itself is device independent and can be used without u8g2.

![ref/mui_animation.png](ref/mui_animation.gif)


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
    * A field is placed at a specific XY position
    * A field might have an extra argument, which could be used by the MUIF
    * Each field has a two char identifier, which connects the field to a field processing function (MUIF)
    * In other user interface libraries, fields are also called widgets
        
  * **fds** (Form Definition String)
    * A normal C-String, which is usually composed with special macros.
    * Defines all the forms along with all the fields.
    
  * **muif** (MUI Function)
    * Each MUIF has a unique two char identifier
    * Each MUIF is connected to a field processing function 
    * A MUIF can be connected to an outside variable (data pointer). Data input from the user can be stored in those variables.
    * A MUIF can be referenced by one or more fields
    * A MUIF can be a simple text output function, which is used by a label field.
    * A MUIF can be a complex interactive numeric value input, which is rendered as a number field and writes the number to a corresponding data variable

# Minimal Example

This is a minimal example for MUI together with U8g2. 
The code will assume the dogs102 shield (http://shieldlist.org/controlconnection/dogs102).

[Full Arduino code of for this example](https://github.com/olikraus/u8g2/blob/master/sys/arduino/u8g2_page_buffer/MUIMinimal/MUIMinimal.ino)

![ref/mui_select_me.png](ref/mui_select_me.png)



``` C++
#include <Arduino.h>
#include <U8g2lib.h>
#include <MUIU8g2.h>

U8G2_UC1701_EA_DOGS102_1_4W_HW_SPI u8g2(U8G2_R0, /* cs=*/ 10, /* dc=*/ 9, /* reset=*/ 8);
MUIU8G2 mui;

muif_t muif_list[] MUI_PROGMEM = {  
  MUIF("BN", MUIF_CFLAG_IS_CURSOR_SELECTABLE, 0, mui_leave_menu_frame_button_invers_select_u8g2),
};

fds_t fds_data[] MUI_PROGMEM = 
MUI_FORM(1)
MUI_XYT("BN", 64, 30, " Select Me ")
;

void setup(void) {
  u8g2.begin(/* menu_select_pin= */ 5, /* menu_next_pin= */ 4, /* menu_prev_pin= */ 2, /* menu_up_pin= */ U8X8_PIN_NONE, /* menu_down_pin= */ U8X8_PIN_NONE, /* menu_home_pin= */ 3);  
  mui.begin(u8g2, fds_data, muif_list, sizeof(muif_list)/sizeof(muif_t));
  mui.gotoForm(/* form_id= */ 1, /* initial_cursor_position= */ 0);
}

uint8_t is_redraw = 1;
void loop(void) {
  u8g2.setFont(u8g2_font_helvR08_tr);
  if ( mui.isFormActive() )
  {
    /* menu is active: draw the menu */
    if ( is_redraw ) {
      u8g2.firstPage();
      do {
          mui.draw();
      } while( u8g2.nextPage() );
      is_redraw = 0;
    }
    /* handle events */
    switch(u8g2.getMenuEvent()) {
      case U8X8_MSG_GPIO_MENU_SELECT:
        mui.sendSelect();
        is_redraw = 1;
        break;
    }
  } else {  
    /* menu not active: show something else */
    u8g2.firstPage();
    do {
        u8g2.setCursor(0,20);
        u8g2.print(millis());
    } while( u8g2.nextPage() );
  } /* mui.isFormActive() */
} /* loop */

```

The following sections will discuss the code step by step.

## Includes and Constructors

``` C++
#include <Arduino.h>
#include <U8g2lib.h>
#include <MUIU8g2.h>

U8G2_UC1701_EA_DOGS102_1_4W_HW_SPI u8g2(U8G2_R0, /* cs=*/ 10, /* dc=*/ 9, /* reset=*/ 8);
MUIU8G2 mui;
```

After the usual includes create the u8g2 object and the new `mui` object.
The `mui` will not receive any arguments. This is done later with the `.begin` function.

## MUIF


``` C++
muif_t muif_list[] MUI_PROGMEM = {  
  MUIF("BN", MUIF_CFLAG_IS_CURSOR_SELECTABLE, 0, mui_leave_menu_frame_button_invers_select_u8g2),
};
```

This is a list of all the MUIFs (field processing functions). In this case there is only one MUIF,
because there will be only one element in our menu system. From left to right,
the arguments for the MUIF are:

 * `"BN"`: A unique identifier. This MUST be a string with exactly two chars. This identifier 
   is later used in the field definitions.
 * `MUIF_CFLAG_IS_CURSOR_SELECTABLE`: Defines the static properties of a field.
  This is a selectable (interactive) field. Use the value `0` for a none-interactive 
  read only field.
 * `0`: This is a pointer to a data value. `0` means, that there is no variable assigned 
  to this field.
 * `mui_leave_menu_frame_button_invers_select_u8g2`: This is the callback function 
  for the field. It will render the button on the display and handle the select event 
  for the corresponding field. The name usually reflects the behaviour ("leave menu") 
  and the visual representation ("frame button invers select"). 
  The reference section below will include all predefined callback functions, but 
  advanced menues might require a custom callback function.
  
On AVR systems the MUIF list definition *must* include the `MUI_PROGMEM` keyword
to place the array in PROGMEM (flash) area.

##  Form Definition String (FDS)

``` C++
fds_t fds_data[] MUI_PROGMEM = 
MUI_FORM(1)
MUI_XYT("BN", 64, 30, " Select Me ")
;
```

The form definition string (fds) defines all forms along with their fields. In this
case there is only one form with the number `1`. A form always starts with the 
macro `MUI_FORM`.

The field is defined with the macro `MUI_XYT`, which requires the following 
arguments:
 * `"BN"`: The MUIF identifier for the MUIF callback which should render and handle this field.
 * `64`: The X reference position
 * `30`: The Y reference position
 * `" Select Me "`: A UTF8 string, which is rendered as button text on the display.
 
The reference section below will list all the available FDS macros.

Each identifier (like `"BN"`) must also appear in the MUIF list. If the identifier is
not found  in the MUIF list, then the field will not appear on the form.

On AVR systems the FDS definition *must* include the `MUI_PROGMEM` keyword
to place the FDS in PROGMEM (flash) area.

## Arduino Setup

``` C++
void setup(void) {
  u8g2.begin(/* menu_select_pin= */ 5, /* menu_next_pin= */ 4, /* menu_prev_pin= */ 2, /* menu_up_pin= */ U8X8_PIN_NONE, /* menu_down_pin= */ U8X8_PIN_NONE, /* menu_home_pin= */ 3);  
  mui.begin(u8g2, fds_data, muif_list, sizeof(muif_list)/sizeof(muif_t));
  mui.gotoForm(/* form_id= */ 1, /* initial_cursor_position= */ 0);
}
```

In this case U8g2 is configured to check button events from the DOGS102 shield. 
However any other button library can also be used.

In the second line, the mui object is connected to FDS and MUIF list. The last 
argument of the mui begin statement is the number of entries in the MUIF list.
This is calculated by the compiler with help of the `sizeof` operator.

The last statement (`mui.gotoForm`) will activate the menu system and
with form `1`.  Obviously the form with the number `1` should exist in FDS (`MUI_FORM(1)`)
otherwise `mui.gotoForm` will fail and the menu is not activated.

The focus cursor will be placed on the first interactive field (`initial_cursor_position`).

## Arduino Loop: Draw User Interface

``` C++
uint8_t is_redraw = 1;
void loop(void) {
  u8g2.setFont(u8g2_font_helvR08_tr);
  if ( mui.isFormActive() )
  {
    /* menu is active: draw the menu */
    if ( is_redraw ) {
      u8g2.firstPage();
      do {
          mui.draw();
      } while( u8g2.nextPage() );
      is_redraw = 0;
    }
```

The `is_redraw` field will be used to avoid unrequired redraws. Drawing the menu
will happen only if `is_redraw` is not 0 (which is the initally the case, because `1` is 
assigned as default value)

The menu system is also active because of the previous `mui.gotoForm` statement: 
`mui.isFormActive()` will return true.

`mui.draw()` is called to draw the complete current state of the user interface and finally
the `is_redraw` is cleared to ensure that the menu is not rendered again without change 
in the user interface.

## Arduino Loop: Map and Execute Events

``` C++
    /* handle events */
    switch(u8g2.getMenuEvent()) {
      case U8X8_MSG_GPIO_MENU_SELECT:
        mui.sendSelect();
        is_redraw = 1;
        break;
    }
```

After drawing the user interface the code will check for any user button press events.
If the select button is pressed, then the select action (`mui.sendSelect()`) will be executed.

If course any usefull user interface has to check and act on multiple events, but for this 
minimal example only event is sufficient.

Once the event has been detected, the `is_redraw` flag is set to enforce a redraw of the 
user interface.

## Arduino Loop: Inactive User Interface

``` C++
  } else {  
    /* menu not active: show something else */
    u8g2.firstPage();
    do {
        u8g2.setCursor(0,20);
        u8g2.print(millis());
    } while( u8g2.nextPage() );
  } /* mui.isFormActive() */
```

The `Select Me` button will call the `mui_leave_menu_frame_button_invers_select_u8g2`
function. If `mui_leave_menu_frame_button_invers_select_u8g2` receives a select
action, then the user interface menu will be deactivated. `isFormActive` will return
false and the program will execute the above code.

This code will just display the current `millis()` forever (until next reset).

## Minimal Example Summary

This completes the minimal MUI example. The following topics had been covered:
 * How to define a MUIF (field function) list
 * How to define a form with a single field
 * How to connect MUI to U8g2
 * How to display an initial form
 * How to draw the form (user interface) and how to handle user input events
 
The following topics are not covered or may require more details:
 * How to handle sufficient user input events for a usefull user interface
 * How to build a more complex menu system
 * How to connect and exchange data between the user interface and the rest of your code
 * How to define a custom callback function for a MUIF entry
 
 
# MUICountDown Example

The code examples in the following sections are taken from the "MUICountDown" example.

[Full Arduino code for this example](https://github.com/olikraus/u8g2/blob/master/sys/arduino/u8g2_page_buffer/MUICountDown/MUICountDown.ino)

![ref/mui_count_down.png](ref/mui_count_down.png)


## Event Mapping and Action Execution

``` C++
    /* handle events */
    switch(u8g2.getMenuEvent()) {
      case U8X8_MSG_GPIO_MENU_SELECT:
        mui.sendSelect();
        is_redraw = 1;
        break;
      case U8X8_MSG_GPIO_MENU_NEXT:
        mui.nextField();
        is_redraw = 1;
        break;
      case U8X8_MSG_GPIO_MENU_PREV:
        mui.prevField();
        is_redraw = 1;
        break;
    }
```

The user can jump from one interactive field to the next/previous interactive field with 
the `mui.nextField()`/`mui.prevField()` function. An interactive field is activated by
sending the select action (`mui.sendSelect()`).

Additional buttons could be used to jump to a specific form 
by using `mui.gotoForm()`.

## Field Processing Functions (MUIF)

``` C++
muif_t muif_list[]  MUI_PROGMEM = {
  /* normal text style */
  MUIF("S0",0,0,mui_style_helv_r_08),
  
  /* Leave the menu system */
  MUIF("LV",MUIF_CFLAG_IS_CURSOR_SELECTABLE,&exit_code,mui_leave_menu_frame_button_invers_select_u8g2),
  
  /* input for a number between 0 to 9 */
  MUIF("IN",MUIF_CFLAG_IS_CURSOR_SELECTABLE,&number_input,mui_input_uint8_invers_select_u8g2),
  
  /* MUI_LABEL uses the fixed ".L" id and is used to place read only text on a form */
  MUIF(".L",0,0,mui_label_u8g2)
};
```

The MUICountDown example contains several MUIF entries.
The MUIF identifier is the first argument of the MUIF entry. Usually any two chars can
be used for the identifier. However some identifier have a special meaning:

 * "S0".."S9" are reserved for style modifications.
 * Identifer, starting with "." are reserved for special predefined fields.  

The ".L" defines a read only text on the display. Usually the predefined field processing
function `mui_label_u8g2` should be assigned to the ".L" identifier.

The "S0" style identifier requires a custom field processing
function which defines the desired font in this case:

``` C++
extern "C" uint8_t mui_style_helv_r_08(mui_t *ui, uint8_t msg)
{  
  u8g2_t *u8g2 = mui_get_U8g2(ui);
  switch(msg)
  {
    case MUIF_MSG_DRAW:
      u8g2_SetFont(u8g2, U8G2_FONT);
      break;
  }
  return 0;
}
```

The field processing function will receive serveral messages, but the style must be
changed only if the `MUIF_MSG_DRAW` message is passed to the function.

## Form Definition String (FDS)

``` C++
fds_t fds_data[] MUI_PROGMEM = 
MUI_FORM(1)
MUI_STYLE(0)
MUI_LABEL(5,12, "Countdown Time")
MUI_LABEL(5,30, "Seconds:")
MUI_XY("IN",60, 30)
MUI_XYT("LV",64, 59, " OK ")
;
```
The form definition string defines all the forms. One form describes the position of each field on the display:

![ref/mui_count_down.png](ref/mui_count_down.png)

 * A form always starts with the `MUI_FORM()` command. Each form must have a unique number (here: 1).
 * Each form should be followed by `MUI_STYLE()` command, which should define a suitable font for the following commands.
 * The `MUI_LABEL` will place a read only text at the specified postion. `MUI_LABEL(x,y,s)` could be replaced by `MUI_XYT(".L", x, y, s)`,
 however `MUI_LABEL` will occupy lesser flash ROM area.
 * The declaration must include MUI_PROGMEM to place the content in flash ROM area.
 
## Leave and Enter the Menu System

The function `mui.isFormActive()` checks whether there is an active form (menu). The arduino loop should look like this:

``` C++
void loop(void) {
  if ( mui.isFormActive() ) {
    // draw the menu and handle user events
  } else {
    // display your own content, do something else
  }
```

The function `mui.LeaveForm` will close the current form. As a result, `mui.isFormActive()` will return false.
However: The content on the display is not modified and probably still displays the last form. It is the responsibility of your code to clear the display.
This could be done by checking whether the form is still active after handling of the user events:

``` C++
void loop(void) {
  if ( mui.isFormActive() ) {
    // draw the menu and handle user events
    if ( mui.isFormActive() == false ) {
      // clear display
    }
  } else {
    // display your own content, do something else
  }
```

Please note, that the button `mui_leave_menu_frame_button_invers_select_u8g2` will also call `mui.LeaveForm`:  `mui_leave_menu_frame_button_invers_select_u8g2`
terminates the menu and handles over controll to your own code.

Jumping back to the menu system is simple: Just call `mui.gotoForm()`. `mui.isFormActive()` will return true after successful call to `mui.gotoForm()`.

``` C++
void loop(void) {
  if ( mui.isFormActive() ) {
    // draw the menu and handle user events
    if ( mui.isFormActive() == false ) {
      // clear display
    }
  } else {
    // display your own content, do something else
    if ( all_is_done )
      mui.gotoForm(/* form_id= */ 1, /* initial_cursor_position= */ 0);      
  }
```
 
# MUI Reference

## Predefined MUI Functions

### mui_label_u8g2

 * **Prototype:**  `uint8_t mui_label_u8g2(mui_t *ui, uint8_t msg)`
 * **Description:**
    A read only field element which just displayes the provided UTF8 string.
 * **Style:** Text only
 * **User interface field list (MUIF):**
    * flags: 0
    * data: 0 (not used)
 * **Field definition string (fds):**
    * xy: Left position of the text (required)
    * text: The UTF8 string which should be shown
 * **Suggested FDS Macro**: `MUI_LABEL` for id=`.L`, otherwise `MUI_XYAT(id, x, y, arg, text)`

### mui_goto_frame_button_invers_select_u8g2 

 * **Prototype:**  `uint8_t mui_goto_frame_button_invers_select_u8g2(mui_t *ui, uint8_t msg)`
 * **Description:**
    A button with size equal to button text plus one pixel padding.
    The button has a one pixel frame around the text.
    If selected, then the form will change to the specified form number.
 * **Style:**
    * No Selection: Text + Frame
    * Cursor Selection: Inverse Text + Frame
 * **User interface field list (MUIF):**
    * flags: MUIF_CFLAG_IS_CURSOR_SELECTABLE
    * data: 0 (not used)
 * **Field definition string (fds):**
    * xy: Left position of the text (required)
    * arg: Form number (required)
    * text: Button label
 * **Suggested FDS Macro**: `MUI_XYAT(id, x, y, arg, text)`

### mui_goto_half_width_frame_button_invers_select_u8g2

 * **Prototype:**  `uint8_t mui_goto_half_width_frame_button_invers_select_u8g2(mui_t *ui, uint8_t msg)`
 * **Description:**
    A button with size equal to half of the display width.
    If selected, then the form will change to the specified form number.
 * **Style:**
    * No Selection: Text + Frame
    * Cursor Selection: Inverse Text + Frame
 * **User interface field list (MUIF):**
    * flags: MUIF_CFLAG_IS_CURSOR_SELECTABLE
    * data: 0 (not used)
 * **Field definition string (fds):**
    * xy: Left position of the text (required)
    * arg: Form number (required)
    * text: Button label
 * **Suggested FDS Macro**: `MUI_XYAT(id, x, y, arg, text)`

### mui_goto_line_button_invers_select_u8g2

 * **Prototype:**  `uint8_t mui_goto_line_button_invers_select_u8g2(mui_t *ui, uint8_t msg)`
 * **Description:**
    A button with size equal to the display width. There is no frame around the button.
    If selected, then the form will change to the specified form number.
 * **Style:**
    * No Selection: Text
    * Cursor Selection: Inverse Text
 * **User interface field list (MUIF):**
    * flags: MUIF_CFLAG_IS_CURSOR_SELECTABLE
    * data: 0 (not used)
 * **Field definition string (fds):**
    * xy: Left position of the text (required)
    * arg: Form number (required)
    * text: Button label
 * **Suggested FDS Macro**: `MUI_XYAT(id, x, y, arg, text)`


### mui_leave_menu_frame_button_invers_select_u8g2

 * **Prototype:**  `uint8_t mui_leave_menu_frame_button_invers_select_u8g2(mui_t *ui, uint8_t msg)`
 * **Description:**
    A button with size equal to button text plus one pixel padding (see  also [mui_goto_frame_button_invers_select_u8g2](muireference#mui_goto_frame_button_invers_select_u8g2))
    The button has a one pixel frame around the text.
    If selected, then the menu system will be set to inactive state, `mui.isFormActive()` will return false.
    The optional argument value is stored at the specified data location. `0` is assumed if there is no argument provided.
 * **Style:**
    * No Selection: Text + Frame
    * Cursor Selection: Inverse Text + Frame
 * **User interface field list (MUIF):**
    * flags: MUIF_CFLAG_IS_CURSOR_SELECTABLE
    * data: Pointer to `uint8_t` (optional)
 * **Field definition string (fds):**
    * xy: Left position of the text (required)
    * arg: Exit value (optional)
    * text: Button label
 * **Suggested FDS Macro**: `MUI_XYT(id, x, y, text)` or `MUI_XYAT(id, x, y, arg, text)`

### mui_input_uint8_invers_select_u8g2

 * **Prototype:**  `uint8_t mui_input_uint8_invers_select_u8g2(mui_t *ui, uint8_t msg)`
 * **Description:**
    Enter a number between 0 and 9. The range can not be modified, however you could copy and place a modified version of this function into your own code.
    The value is read from and written to the location provided as data pointer (address of `uint8_t` valiable).
 * **Style:**
    * No Selection: Text
    * Cursor Selection: Inverse Text
 * **User interface field list (MUIF):**
    * flags: MUIF_CFLAG_IS_CURSOR_SELECTABLE
    * data: Pointer to `uint8_t` for the user defined value.
 * **Field definition string (fds):**
    * xy: Left position of the text (required)
    * arg: -
    * text: -
 * **Suggested FDS Macro**: `MUI_XY(id, x, y)`

### mui_single_line_option_invers_select_u8g2

 * **Prototype:**  `uint8_t mui_single_line_option_invers_select_u8g2(mui_t *ui, uint8_t msg)`
 * **Description:**
    Select one of multiple options. 
    The current option is read from and written to the location provided by the data pointer (address of `uint8_t` variable).
    Value `0` is the first option.
    The options are provided as a string, separated by `|`. For example the string `"red|green|blue"` contains three options. `red` has the number `0`, 
    `green` the number `1`, `blue` the number `2`.
    Pressing select will cycle through the options.
 * **Style:**
    * No Selection: Text
    * Cursor Selection: Inverse Text
 * **User interface field list (MUIF):**
    * flags: MUIF_CFLAG_IS_CURSOR_SELECTABLE
    * data: Pointer to `uint8_t` for the user selected option.
 * **Field definition string (fds):**
    * xy: Left position of the text (required)
    * arg: -
    * text: A `|` separated string thing with selectable options (required)
 * **Suggested FDS Macro**: `MUI_XYT(id, x, y, optionvalues)`

### mui_select_options_parent_invers_select_u8g2

 * **Prototype:**  `uint8_t mui_select_options_parent_invers_select_u8g2(mui_t *ui, uint8_t msg)`
 * **Description:**
    Select one of multiple options. This is similar to [mui_single_line_option_invers_select_u8g2](muireference#mui_single_line_option_invers_select_u8g2), but the
    selection itself will happen on a different form.
    The current option is read from and written to the location provided by the data pointer (address of `uint8_t` variable).
    Value `0` is the first option.
    The options are provided as a string, separated by `|`. For example the string `"red|green|blue"` contains three options. `red` has the number `0`, 
    `green` the number `1`, `blue` the number `2`.
    Pressing select will open a new form where the user can select one of the options.
    The new form requires a field ([mui_select_options_child_invers_select_u8g2](muireference#mui_select_options_child_invers_select_u8g2)) for each of the options provided in the option string.
 * **Style:**
    * No Selection: Text
    * Cursor Selection: Inverse Text
 * **User interface field list (MUIF):**
    * flags: MUIF_CFLAG_IS_CURSOR_SELECTABLE
    * data: Pointer to `uint8_t` for the user selected option.
 * **Field definition string (fds):**
    * xy: Left position of the text (required)
    * arg: Form number (required)
    * text: A `|` separated string thing with selectable options (required)
 * **Suggested FDS Macro**: `MUI_XYAT(id, x, y, formnumber, optionvalues)`
 * **Example**: 
 ```
  uint8_t color_input;
  ...
  MUIF("IC",MUIF_CFLAG_IS_CURSOR_SELECTABLE,&color_input,mui_select_options_parent_invers_select_u8g2),
  MUIF("OC",MUIF_CFLAG_IS_CURSOR_SELECTABLE,&color_input,mui_select_options_child_invers_select_u8g2),
  ...
  MUI_LABEL(5,43, "Color:")
  MUI_XYAT("IC",50, 43, 12, "red|green|blue")     /* jump to sub form 12 */
 ```

### mui_select_options_child_invers_select_u8g2

 * **Prototype:**  `uint8_t mui_select_options_child_invers_select_u8g2(mui_t *ui, uint8_t msg)`
 * **Description:**
    Select one of multiple options. 
    This MUIF will display one of the options provided by its parent ([mui_select_options_parent_invers_select_u8g2](muireference#mui_select_options_parent_invers_select_u8g2)).
    It will also takeover and display the option from the parent's option string (unless this option is overwritten by the text argument for this field).
    The current option is read from and written to the location provided by the data pointer (address of `uint8_t` variable).
    There must be exactly one child field for each option provided by the parent. The `arg` parameter of the field denotes the number of the option 
      to which the child belongs (Value `0` is the first option).
 * **Style:**
    * No Selection: Checkbox + Text
    * Cursor Selection: Inverse Checkbox + Text
 * **User interface field list (MUIF):**
    * flags: MUIF_CFLAG_IS_CURSOR_SELECTABLE
    * data: Pointer to `uint8_t` for the user selected option.
 * **Field definition string (fds):**
    * xy: Left position of the text (required)
    * arg: Option number (required)
    * text: Option name, which will override the name of the parent provided option (optional)
 * **Suggested FDS Macro**: `MUI_XYA(id, x, y, optionnumber)` or `MUI_XYAT(id, x, y, optionnumber, alttext)`
 * **Example**: 
 ```
  uint8_t color_input;
  ...
  MUIF("IC",MUIF_CFLAG_IS_CURSOR_SELECTABLE,&color_input,mui_select_options_parent_invers_select_u8g2),
  MUIF("OC",MUIF_CFLAG_IS_CURSOR_SELECTABLE,&color_input,mui_select_options_child_invers_select_u8g2),
  ...
  MUI_LABEL(5,43, "Color:")
  MUI_XYAT("IC",50, 43, 12, "red|green|blue")     /* jump to sub form 12 */
  ...
  MUI_FORM(12)
  MUI_STYLE(0)
  MUI_XYA("OC", 5, 30, 0) /* takeover the selection text from calling field ("red") */
  MUI_XYA("OC", 5, 42, 1) /* takeover the selection text from calling field ("green") */
  MUI_XYAT("OC", 5, 54, 2, "blue")  /* provide a different text for this option */
 ```

