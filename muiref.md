
### List Selection (Constant Elements List on Child Form)
 * **Display Animation:**
 
    ![ref/mui_u8g2_u8_opt_parent.gif](ref/mui_u8g2_u8_opt_parent.gif)

    ![ref/mui_u8g2_u8_opt_parent.mp4](ref/mui_u8g2_u8_opt_parent.mp4)

    https://raw.githubusercontent.com/wiki/olikraus/u8g2/ref/mui_u8g2_u8_opt_parent.mp4
    
    https://github.com/olikraus/u8g2/wiki/ref/mui_u8g2_u8_opt_parent.mp4

    <video width="272 height="144"><source src="ref/mui_u8g2_u8_opt_parent.mp4" type="video/mp4"></video>
    
 * **Description:**
  Select one element out of a list of elements. 
  
    `mui_u8g2_u8_opt_parent_wm_mse_pi` 
    will show the selected element in the parent form. The element number is stored
    in `variable` (`uint8_t`). The select event 
    for `mui_u8g2_u8_opt_parent_wm_mse_pi` will open a child form. A different
    list element can be selected in the child form.
    
    The child form must include on or more child elements. Only one type of
    child element is allowed. Other active elements than the child element should 
    not be used in the child form.
 * **Field Functions (MUIF Table):**
    * `MUIF_VARIABLE("PP",&variable,mui_u8g2_u8_opt_parent_wm_mse_pi)`:
      The parent element which should appear on the parent form.
    * `MUIF_VARIABLE("CC",&variable,mui_u8g2_u8_opt_radio_child_w1_mse_pi)`:
      The element for the child form. The current selected element is prefixed with a solid box.
    * `MUIF_VARIABLE("CC",&variable,mui_u8g2_u8_opt_child_wm_mse_pi)`:
      The element for the child form. Elements are just displayed.
 * **Form Definition String (FDS):** 
    *  `MUI_XYAT("PP", x, y, arg, "red|orange|yellow|green|cyan|azure|blue|violet|magenta|rose")`:
      Defines a list of elements, separated with `|`. The user can select one element. The
      first element has the number 0. `arg` is the form number of the child form.
    * `MUI_XYA("CC", x, y, n)`:
      Defines one or more elements on the child form. Each child form must have the same
      id (here: "CC") but must have a unique number `n` starting with 0.
 * **Example**:
    ```
    MUI_FORM(51)
    MUI_STYLE(0)
    MUI_LABEL(5,40, "Color:")
    MUI_XYAT("PP",60, 40, 52, "red|orange|yellow|green|cyan|azure|blue|violet|magenta|rose")
    MUI_STYLE(0)
    MUI_GOTO(64, 59, 50, " Ok ")

    MUI_FORM(52)
    MUI_STYLE(0)
    MUI_XYA("CC", 5, 38, 0) 
    MUI_XYA("CC", 5, 49, 1) 
    MUI_XYA("CC", 5, 60, 2) 
    ```

