Welcome to the Live Diamond Grid Documentation!

## Installation

[Skip to TL;DR](https://github.com/TurqDevDesign/Live-Diamond-Grid-Documentation/wiki#tldr)

Live Diamond Grid is part of the Café coding series, as such it uses [CaféLoungeJS](https://github.com/TurqDevDesign/CafeLoungeJS) as a backend. A minified copy of the backend will be located in the js folder of your copy of Live Diamond Grid. If the file is ever lost, or you find that you have an out-of-date version, you can [download the latest version](https://github.com/TurqDevDesign/CafeLoungeJS/archive/master.zip) and un-zip the file to the appropriate folder.

> **Note:** *At the time of this writing, CaféLoungeJS is usable but incomplete. It is open source, and you're 
> welcome to contribute if you'd like. This plugin only uses a handful of its polished features.* 

With that said, CaféLoungeJS must be loaded before Live Diamond Grid runs. If you're using jQuery's `$( document ).ready()` function, or the equivalent from any other library, you should link CaféLoungeJS before the library. live-diamond-grid.min.js and your LiveDiamondGrid() instantiation file should come after, in that order.

For instance, if using jQuery, your HTML head may look like this.

    <head>
        <script src="path/to/js/cafe-lounge-js/cafe-lounge.min.js"></script>
        <script src="https://code.jquery.com/jquery-3.1.1.min.js" integrity="sha256-hVVnYaiADRTO2PzUGmuLJr8BLUSjGIZsDYGmIJLv2b8=" crossorigin="anonymous"></script>
        <script src="path/to/js/live-diamond-grid.min.js"></script> 
        <script src="path/to/js/my-main-js.js"></script>
    </head>

Each file should be in the appropriate directory so your HTML can communicate with them. 

> **Note:** *jQuery is by no means necessary, but when you instantiate `LiveDiamondGrid()` it must be after 
> the DOM has finished loading (excluding images and stylesheets) in order to make sure it has access to 
> the elements that will be manipulated. You may achieve this by loading your instantiation file in your 
> site's footer, or by using the `cafe.serve()` function (recommended) built-in to CaféLoungeJS. Instructions 
> on how to use the `cafe.serve()` function are detailed on the [documentation](https://github.com/TurqDevDesign/Live-Diamond-Grid-Documentation/wiki/Documentation) page.*

###TL;DR
If already using a document ready function, and you plan to instantiate `LiveDiamondGrid()` within that function, load `cafe-lounge.min.js` then `your file/library housing the document ready function`, then `live-diamond-grid.min.js`, and lastly `your LDG instantiation file`.

If using the recommended, built-in `cafe.serve()` function, load your files as follows:

    <head>
        <script src="path/to/js/cafe-lounge-js/cafe-lounge.min.js"></script>
        <script src="path/to/js/live-diamond-grid.min.js"></script> 
        <script src="path/to/js/my-main-js.js"></script>
    </head>

## License

Your usage license is determined via CodeCanyon, based on the license you paid for. **[CodeCanyon Licenses](https://codecanyon.net/licenses)**

> Note: The following information is a brief overview of the information presented in the CodeCanyon License. 
> The following is **NOT** all-inclusive, and should NOT be viewed as the legally binding terms of your license
> agreement. Your full license can be found viewed CodeCanyon. 

### General Terms of License Agreement
**You May:**
- 
- 
-
**You May Not**
-
-
-