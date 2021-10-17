# Widgets we need for the pirate radio

## Notes
* some components that extend AbstractComponent (e.g. Slider) contain other components that themselves that extend AbstractComponent (e.g. Pointer)

## Non-visual
* **Container**
* **Controller** (keeps track of state)
* **Interface** (encoders and keys)
* **Group**
* **Layout** (positioner)
* **Skin** (ui configurator)


## Visual
### Abstract
* **AbstractComponent**
  * **Constructor**
    * AbstractComponent:new(args)
  * **Parameters**
    * width: **number** (default: __)
    * height: **number** (default: __)
    * selected_level: **number** (default: __) 
    * unselected_level: **number** (default: __) 
    * x: **number** (default: __)
    * y: **number** (default: __)
  * **Functions**
    * AbstractComponent:redraw()
    * AbstractComponent:get_selected()
      * Return:
        * (**boolean**) _selected_ 
    * AbstractComponent:set_selected(__boolean__ sel)
    * AbstractComponent:get_x()
      * Return:
        * (**number**) _x_ location
    * AbstractComponent:set_x()
    * AbstractComponent:get_y()
      * Return:
        * (**number**) _y_ location
    * AbstractComponent:set_y()    
  * **Propertiess**
    * selected: **boolean** (default: __false__)
  * **Implementation Status/Notes**
    * (**Status**) documentation in progress

* **BackgroundImage**
* **Button**
* **ButtonToggle**
* **ButtonWindowing**
* **Dial**
* **Page** (views)
* **Pointer** (views)
  * child of **AbstractComponent**
  * **Constructor**
    * Slider:new(args)
  * used by Slider to indicate the current value ()
  * **Parameters**: 
    * orientation: **string** sets the pointer's orientation to vertical (_v_) or horizontal (_h_) (default: _v_)
    * size: **number** the width or height of the pointer, depending on the _orientation_
  * **Functions**
    * Pointer.redraw()
 * **Implementation Status/Notes**
    * (**Status**) documentation in progress
* **Slider**
  * child of **AbstractComponent**
  * **Constructor**
    * Slider:new(args)
  * **Parameters**
    * orientation: **string** sets the slider orientation to vertical (_v_) or horizontal (_h_) (default: _v_)
    * min: **number** (default: _0_)
    * max: **number** (default: _100_)
    * tick_labels: **table** (default: _{}_)
    * warp: **string** (_exp_, _db_, _lin_) a shaping option for incoming data (default: _lin_)
  * **Functions**
    * Slider.redraw()
  * **Properties**
    * Slider:get_slider_location()
      * Return:
        * (**number**) location_of_pointer
  * **Functions**
  * **Child Classes**
    * **Pointer**
  * **Implementation Status/Notes**
    * (**Status**) documentation in progress
    * the width and height of the visual elements need to be set differently in the init function depending on the orientation
* **Text**
* **TextPopup**
* **TextEntry**
* **Window**

### Specific
* **ButtonMute**
* **TextSongTicker**
* **TextTimer**
* **SliderStation**
* ...

## Reference
* [Winamp skinning tutorial](http://frisbeemonkey.com/winamp3/tutorial/beginner/index.php)
* [Winamp skinning museum](https://skins.webamp.org)
* [Material UI](https://mui.com)
* [Usability.gov](https://www.usability.gov/how-to-and-tools/methods/user-interface-elements.html)