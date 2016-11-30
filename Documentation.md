Jump To:
- [The HTML](https://github.com/TurqDevDesign/Live-Diamond-Grid-Documentation/wiki/Documentation#the-html)
- [The Javascript](https://github.com/TurqDevDesign/Live-Diamond-Grid-Documentation/wiki/Documentation#the-javascript)
- [The CSS](https://github.com/TurqDevDesign/Live-Diamond-Grid-Documentation/wiki/Documentation#the-css)
- [Using cafe.serve()](https://github.com/TurqDevDesign/Live-Diamond-Grid-Documentation/wiki/Documentation#cafeserve)
- [Javascript Options](https://github.com/TurqDevDesign/Live-Diamond-Grid-Documentation/wiki/Documentation#options)

## Instantiation

### The HTML

To tell Live Diamond Grid which elements on your page to turn into diamonds, you simply need to add the `data-diamond-group=""` attribute to the elements. Populate the value with whatever name you want. The name you give the group will be used to pull all elements of the same group and create a diamond grid out of them. You can have multiple elements with multiple different groups to create multiple different grids.

**Example:**

    <div class="diamond" data-diamond-group="diamond-group-name">
        <!-- Your content -->
    </div>
    <div class="diamond" data-diamond-group="diamond-group-name">
        <!-- Your content -->
    </div>
    <div class="diamond" data-diamond-group="diamond-group-name">
        <!-- Your content -->
    </div>

    <div class="diamond" data-diamond-group="group-two">
        <!-- Your content for the second grid -->
    </div>
    <div class="diamond" data-diamond-group="group-two">
        <!-- Your content for the second grid -->
    </div>
    <div class="diamond" data-diamond-group="group-two">
        <!-- Your content for the second grid -->
    </div>

You may wrap the elements in a parent if you desire, but it is not necessary. Live Diamond grid will automatically add all elements of a similar group to a common parent. 

> **Note:** If you have elements from the same group dispersed throughout your document,
> Live Diamond Grid will place the resulting grid at the index of the first element from
> that group. The non-adjacent elements will be moved from their location, into the the grid.

### The Javascript

Instantiation of `LiveDiamondGrid()` must be done once the DOM is loaded and ready (Excluding Images and Style Sheets). 

If you're using a library with a document ready function, this means that you'll want to call:

    var diaGrid = new LiveDiamondGrid({
        'data-diamond-group' : 'my-group'
    });

from within that function.

Otherwise, if you're not already using a library with a document ready function, and you don't think it's worth the unnecessary bytes to install one (and it's probably not), then you have two options. **Option 1:** You may simply call `<script src="path/to/js/my-main-js.js"></script>` (your instantiation file) in the footer of your website. **Option 2 (Recommended):** You may use the `cafe.serve()` function built-in to CaféLoungeJS.

#### cafe.serve()
The `cafe.serve()` function is just as easy as the document ready function in any of your favorite libraries. In your file of choice (That is any file linked after `<script src="path/to/js/cafe-lounge-js/cafe-lounge.js"></script>`), simply use the code below:

    cafe.serve(
        function(){
            
            /** Your code to run when the document is ready **/

        }
    );

It's that simple.

### The CSS

Live Diamond Grid grids can be styled using any normal cascading stylesheet. All classes assigned by Live Diamond Grid are relative to your group name, so they're easy for you to target.

The outer-most container, housing all group diamonds, will have the class: \
`ldg-{group-name}-item-container`

The rectangular container for each individual diamond will have the class: \
`ldg-{group-name}-outer-item`

The actual diamond item will have the class: \
`ldg-{group-name}-item`

And your original element will maintain its original properties. 

> **Note:** If your original content is not visible within your diamonds you may want to
> try setting your original elements' width and height to 100%, to fill the diamond.

> **Note:** In each of the above, {group-name} will be dynamically replaced with your group name.

## Options

Live Diamond Grid offers a range of options to customize each and every grid you make. Each option, and its defaults are shown below.

    myDiamondGrid = new LiveDiamondGrid({
            'abscissa'           : 45,
            'data-diamond-group' : '',
            'width'              : 200,
            'height'             : 0,
            'condensed'          : true,
            'first-row-odd'      : false,
            'gap'                : 5,
            'log'                : false
        });

**'abscissa'**

Type: `Integer` Unit: `Degrees` Default: `45`

> Angle of skew, 1-89 (Only applicable if width or height is 0). Note that this angle
> is applied before rotation.

**'data-diamond-group'**

Type: `String` Default: `''`

> HTML data identifier of group items. This will correspond to the `data-diamond-group` attribute
> set on your HTML elements. Must be set to run.

**'width'**

Type: `Integer` Unit: `Pixels` Default: `200`

> Width of single diamond. If set to 0, then width will be determined by the abscissa and height,
> if the height is greater than 0.

**'height'**

Type: `Integer` Unit: `Pixels` Default: `0`


> Height of single diamond. If set to 0, then height will be determined by the abscissa and width,
> if the width is greater than 0.

**'condensed'**

Type: `Boolean` Default: `true`

> Whether to apply styles to pack tiles tightly or leave them in a normal 'box' flow.

**'first-row-odd'**

Type: `Boolean` Default: `false`

> If tiles wrap across multiple lines, leave an odd number of tiles in the first row, 
> even otherwise. Only applicable if condensed = true

**'gap'**

Type: `Integer` Unit: `Pixels` Default: `5`

> Spacing between tiles

**'log'**

Type: `Boolean` Default: `false`

> Set to true to console.log the LiveDiamondGrid object at the end of execution. It's 
> not necessary, but who am I to judge you.