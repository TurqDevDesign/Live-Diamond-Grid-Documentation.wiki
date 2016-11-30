## Instantiation

### The HTML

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

## Options