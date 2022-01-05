
### One of Many Selection (Cycle Options)
 * **Animation:**
 
    ![ref/mui_u8g2_u8_opt_line_wa.gif](ref/mui_u8g2_u8_opt_line_wa.gif)

 * **Description:**
  Select one option out of a list of options.  The number of the selected option 
  will be stored in `variable` (`uint8_t`, first option in the list has the number 0).
    * `mse` mode: Select event selects the next option.
    * `mud` mode: Select enters update mode. Within update mode use prev and next event to cycle between options.
 * **Field Functions (MUIF Table):**
    * `MUIF_VARIABLE("ID",&variable,mui_u8g2_u8_opt_line_wa_mse_pi)`
    * `MUIF_VARIABLE("ID",&variable,mui_u8g2_u8_opt_line_wa_mse_pf)`
    * `MUIF_VARIABLE("ID",&variable,mui_u8g2_u8_opt_line_wa_mud_pi)`
    * `MUIF_VARIABLE("ID",&variable,mui_u8g2_u8_opt_line_wa_mud_pf)`
 * **Form Definition String (FDS):** 
    *  `MUI_XYAT("ID", x, y, arg, "Banana|Apple|Melon|Cranberry")`:
      Defines a list of elements, separated with `|`. The user can select one element. The
      first element has the number 0. `arg` defines the pixel width of the element.
 * **Example**:
    ```
    MUI_FORM(41)
    MUI_STYLE(0)
    MUI_LABEL(5,40, "Fruit:")
    MUI_XYAT("ID",60, 40, 60, "Banana|Apple|Melon|Cranberry")
    MUI_STYLE(0)
    MUI_GOTO(64, 59, 40, " Ok ")
    ```

### List Selection (Constant list of Options,  Child Form)
 * **Animation:**
 
    ![ref/mui_u8g2_u8_opt_parent.gif](ref/mui_u8g2_u8_opt_parent.gif)

 * **Description:**
  Select one option out of a list of options. 
  
    `mui_u8g2_u8_opt_parent_wm_mse_pi` 
    will show the selected option in the parent form. The option number is stored
    in `variable` (`uint8_t`). The select event 
    for `mui_u8g2_u8_opt_parent_wm_mse_pi` will open a child form. A different
    option can be selected in the child form.
    
    The child form must include on or more child fields (`MUI_XYA()`). Only one type of
    child field is allowed (all active child fields must have the same ID). 
    Other active elements than the child field should 
    not be used in the child form.
 * **Field Functions (MUIF Table):**
    * `MUIF_VARIABLE("PP",&variable,mui_u8g2_u8_opt_parent_wm_mse_pi)`:
      The parent field which should appear on the parent form.
    * `MUIF_VARIABLE("CC",&variable,mui_u8g2_u8_opt_radio_child_w1_mse_pi)`:
      The field for the child form. The current selected option is prefixed with a solid box.
    * `MUIF_VARIABLE("CC",&variable,mui_u8g2_u8_opt_child_wm_mse_pi)`:
      The field for the child form. Options are just displayed.
 * **Form Definition String (FDS):** 
    *  `MUI_XYAT("PP", x, y, arg, "red|orange|yellow|green|cyan|azure|blue|violet|magenta|rose")`:
      Defines a list of options, separated with `|`. The user can select one option. The
      first option has the number 0. `arg` defines the form number of the child form.
    * `MUI_XYA("CC", x, y, n)`:
      Defines one or more elements on the child form. Each child form must have the same
      id (here: "CC") but must have a unique number `n` starting with 0.
 * **Example**:
    ```
    MUI_FORM(51)        /* Parent Form */
    MUI_STYLE(0)
    MUI_LABEL(5,40, "Color:")
    MUI_XYAT("PP",60, 40, 52, "red|orange|yellow|green|cyan|azure|blue|violet|magenta|rose")
    MUI_STYLE(0)
    MUI_GOTO(64, 59, 50, " Ok ")

    MUI_FORM(52) /* Child Form, called by "PP" element */
    MUI_STYLE(0)
    MUI_XYA("CC", 5, 38, 0) /* Three child elements of the same type "CC" */
    MUI_XYA("CC", 5, 49, 1) 
    MUI_XYA("CC", 5, 60, 2) 
    ```

