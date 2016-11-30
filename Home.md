Welcome to the Live Diamond Grid Documentation!

## Installation

Live Diamond Grid is part of the Café coding series, as such it uses [CaféLoungeJS](https://github.com/TurqDevDesign/CafeLoungeJS) as a backend. 

> **Note:** *At the time of this writing, CaféLoungeJS is usable but incomplete. It is open source, and you're 
> welcome to contribute if you'd like. This plugin only uses a handful of its polished features.* 

With that said, CaféLoungeJS must be loaded before Live Diamond Grid runs. If you're using jQuery's `$( document ).ready()` function, or the equivalent from any other library, you should link CaféLoungeJS before the library. Live Diamond Grid, and your file that constructs the diamond grid, should come after, in that order.

For instance, if using jQuery, your HTML head may look like this.

    <head>
        <script src="path/to/js/cafe-lounge-js/cafe-lounge.js"></script>
        <script src="https://code.jquery.com/jquery-3.1.1.min.js" integrity="sha256-hVVnYaiADRTO2PzUGmuLJr8BLUSjGIZsDYGmIJLv2b8=" crossorigin="anonymous"></script>
        <script src="path/to/js/live-diamond-grid.min.js"></script> 
        <script src="path/to/js/my-main-js.js"></script>
    </head>

Each file should be in the appropriate directory so your HTML can communicate with them. 

> **Note:** *jQuery is by no means necessary, but when you instantiate `LiveDiamondGrid()` it must be after 
> the DOM has finished loading (excluding images and stylesheets) in order to make sure it has access to 
> the elements that will be manipulated.*

## License