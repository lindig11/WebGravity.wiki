Tilt-And-Tap JavaScript Plugin
=

Table of Contents
-
+ [Installation] (https://eday.inf.ethz.ch/canandre/TiltAndTap/wikis/home#installation)
+ [The Three Use Cases] (https://eday.inf.ethz.ch/canandre/TiltAndTap/wikis/home#the-three-use-cases)
+ [Example Usage - SliderGallery] (https://eday.inf.ethz.ch/canandre/TiltAndTap/wikis/home#example-usage-slidergallery) 
+ [Example Usage - TwoDimensionalTilt] (https://eday.inf.ethz.ch/canandre/TiltAndTap/wikis/home#example-usage-twodimensionaltilt) 
+ [Options] (https://eday.inf.ethz.ch/canandre/TiltAndTap/wikis/options) 

## Installation
Include the script somewhere in your webpage. Within the **<head>** is recommended.

```javascript
<script src="/path/to/tiltandtap.js"></script>
```

You can find the plugin [here] (https://eday.inf.ethz.ch/canandre/TiltAndTap/blob/master/BA_TaT_Canandre/TiltAndTap_Plugin/Tat_OneFile.js).
## The Three Use Cases

The plugin can set up three very generic use cases. One is used for an application that wants to move an object in two dimensions. We call that object **indicator** (red ball in the first image below). The other two are one-dimensional and assume that there are several elements to scroll through. The difference between them is that one does have an additional slider (middle and right image below). The slider usually contains a movable object, too (also called **indicator**, black line in the third image). We call the three use cases as follows:

+ TwoDimensionalTilt
+ Gallery
+ SliderGallery

<img src="https://eday.inf.ethz.ch/canandre/TiltAndTap/uploads/944bb262d7e4dd158fb3de4402038b00/Initially.png" width="200" />
<img src="https://eday.inf.ethz.ch/canandre/TiltAndTap/uploads/b5372c32f11a5beed215388b47693c79/YellowBorder_-_Copy.png" width="200" />
<img src="https://eday.inf.ethz.ch/canandre/TiltAndTap/uploads/8ddaebcb57a89809de5b09f5c8e6ccb4/YellowBorder.png" width="200" />

</br>  
The three methods that have to be used look as follows:

```javascript
var plugin = new TiltAndTap();

//For TwoDimensionalTilt
plugin.TwoDimensionalTilt(indicatorClassName, container, moveType, tap, elements, onEnter_callback, onExit_callback);

//For Gallery
plugin.Gallery(gallery, moveType, callback, tap);

//For SliderGallery
plugin.SliderGallery(indicatorClassName, container, gallery, moveType, callback, tap);
```

#### Table explaining parameters

| **Parameter Name**     | **Description**                                                                                                              | **Type**                 |
|--------------------|--------------------------------------------------------------------------------------------------------------------------|----------------------|
| indicatorClassName | A string that defines the style of the indicator. Can also be of type dictionary.                                        | "string" or { ... }  |
| container/gallery  | Container says where the indicator resides in. Gallery is the parent of the scrollable elements.                         | DOM-Object           |
| elements           | Array of elements that the indicator can interact with (Ball2D exclusive)                                                | Array of DOM-Objects |
| MoveType           | Specifies movement type and several options. Look at examples or Option page for details.                                | Object               |
| Tap                | Specifies if tilting is enabled at all times (null), on tap (true), or only active when not touching the screen (false). | Boolean or null.     |
| Callback           | Developer defined callback function. Executed upon interaction or image selection.                                       | Function                     |
## Example Usage - SliderGallery

Used when scrolling through several elements is desired and a Slider should serve for visual support as well as allow for interaction, i.e. image selection. In this example, an interaction - or selection - colors the selected image in green.

#### HTML
```html
<div id="viewport">
    <div id="gallery">
        <div class="image">
        ....
        <div class="image">
    </div>
</div>
<div id="slider">
</div>
```

#### JavaScript
```javascript
var plugin = new TiltAndTap();

var slider = document.getElementById("slider");
var gallery = document.getElementById("gallery");

var callback = function(selectedImage) {
    selectedImage.style["background-color"] = "green";
};

var moveType =
    {
        name: "staticAccelerationMove" //movement type
        direction: "horizontal" //scrolling direction
        imageSelector: "viewportMap" //image selection type
        moveParallel: false //specify if tilt = scrolling direction or contrary
        settings: {
            moveData: {
                speed: 5, //initial speed (in px per interval)
                acceleration: 0.5
            },
            zone: {
                type: "angles" //movement initiated by surpassing a certain tilt-angle
                horizontal: [-20,20] //specify minimum angles at which movement is triggered
            }
        }
    };

var tap = true; //continuous tap required to enable movement
var cssClassName = "my_indicator" //defines the styling of the indicator in the slider

plugin.SliderGallery(cssClassName, slider, gallery, moveType, callback, tap);
```

### DEMO **TODO**

## Example Usage - TwoDimensionalTilt

Used when an object should move within a specified (two dimensional) area. In the example, the movable object can interact with fix positioned elements. In the example, upon overlap that element turns green, on exit it turns yellow.

#### HTML
```html
<div id="container">
    <div id="elem1" class="elem"></div>
    ...
    <div id="elem_n" class="elem"></div>
</div>
```

#### JavaScript
```javascript
var plugin = new TiltAndTap();

var container = document.getElementById("container");
var elements = document.getElementsByClassName("elem");

var cssClassName = "movableObject";

var tap = false //continuous tap disables tilting gestures

var onEnter_callback = function(element) {
    element.style["background-color"] = "green";
};

var onExit_callback = function(element) {
    element.style["background-color"] = "yellow";
};

var moveType = 
    {
        name : 'constantMove', //a movement that doesn't accelerate
        settings : {
            moveData: {
                speed: 5 //in px per interval
            },
            zone: {
                type: 'angles',
                vertical: [-15,15],
                horizontal: [-20,20]
            }
        }
    };

plugin.TwoDimensionalTilt(cssClassName, container, moveType, tap, elements, onEnter_callback, onExit_callback);
```

### DEMO **TODO**