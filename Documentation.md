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

##### cafe.serve()


### The CSS

## Options