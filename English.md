![Calcarea2](https://raw.githubusercontent.com/lmotta/calcarea2/main/resources/avatar.jpg "Me")  

# Calcarea2 Plugin  
![Plugin](https://raw.githubusercontent.com/lmotta/calcarea2/main/resources/calcarea.svg "Plugin") ***Calcarea2*** show layer area and length when editing.  

The user active the tool for show area and length of polygon.  

## Steps:

* **Select a polygon layer editable for actived the tool:**  
![Polygon layer](https://raw.githubusercontent.com/lmotta/calcarea2/main/resources_wiki/polygon_editable.png "Polygon editable") ----------> ![Plugin active](https://raw.githubusercontent.com/lmotta/calcarea2/main/resources_wiki/plugin_active.png "Plugin activate")
* **Setup:**  
![Setup](https://raw.githubusercontent.com/lmotta/calcarea2/main/resources_wiki/setup.png "Setup")  ----------> ![Dialog setup](https://raw.githubusercontent.com/lmotta/calcarea2/main/resources_wiki/setup_dlg.png "Dialog setup")  
  * Fields:
    * Metadata:
      * List the exists text fields.
      * The selected field must have a length that is able to receive metadata from plugin.
      * The plugin populate this field with JSON format with keys:
        * rasters: List of visible raster layers.
        * user: The user of QGIS.
        * datetime: The datetime when poligonize the regions.
        * scale: Scale of map when poligonize the regions.
      * Populate the field if the group is selected.
    * Virtual area:
      * The virtual field with expression that calculate area.
      * Select the projected CRS (linear unit).
      * Create virtual field if the group is selected.
  * Growth region using diagonal pixels (8 pixels):
      * If selected, it will use the 8 neighbor pixels for calculus of growth.
  * Adjusts border:
      * If selected, it will adjust the borders between the polygons after poligonize of regions.
  ![Ajusts border](https://raw.githubusercontent.com/lmotta/calcarea2/main/resources_wiki/ajustborder.gif "Adjusts border")
      * The most recent polygon will have the overlap areas cut off, and, the gap area added to its.

* **Using the tool:**    
  * Must have a visible raster layer on the map.
  * When the tool is active, the QGIS status bar has the box for the threshold used to calculate the growth region. ![Threshold](https://raw.githubusercontent.com/lmotta/calcarea2/main/resources_wiki/threshold_box.png "Threshold box")
  * When click in image of map, the tool will be create a growth region from this point until the neighbors pixels of image that have values greater than threshold.  
  ![Tool one click](https://raw.githubusercontent.com/lmotta/calcarea2/main/resources_wiki/tool_one_click.gif "Tool one click")
  * New regions can be do clicking in the others places of the image.
  * Can change the threshold while creating the region, clicking and dragging with mouse. Right or up, the threshold increases, otherwise, the threshold decreases.  
  ![Tool drag](https://raw.githubusercontent.com/lmotta/calcarea2/main/resources_wiki/tool_drag.gif "Tool drag")
  * With the right mouse button, can hide or show the regions.  
  ![Tool right](https://raw.githubusercontent.com/lmotta/calcarea2/main/resources_wiki/tool_right.gif "Tool right")  

  * Keyboard keys:
    * D: Delete the last region.
    * U: Undoing the last deletion.
    * F: Fill holes inside the region.  
![Key F](https://raw.githubusercontent.com/lmotta/calcarea2/main/resources_wiki/key_f.gif "Key F")
    * R: Remove all regions.
    * P: Poligonize regions. * Create the polygons.  
![Key P](https://raw.githubusercontent.com/lmotta/calcarea2/main/resources_wiki/key_p.gif "Key P")
    * H: Help.
    
## Donation is well come.  
International (only PayPal)
[<img src="https://raw.githubusercontent.com/lmotta/calcarea2/main/resources/paypal.png">](https://www.paypal.com/donate?hosted_button_id=C28ATQWT4VTTQ) From Brazil ![Pix](https://raw.githubusercontent.com/lmotta/calcarea2/main/resources/pix.png "Pix") Key: motta.luiz@gmail.com

## *I thank the donors. You are the best!*