## FAQ

**Q: How do I use Live Diamond Grid with Wordpress?**

* _A: Live Diamond Grid is **not** currently available as a Wordpress plugin, but it can be used on Wordpress with a little extra work and the right permissions._

* _In order to use Live Diamond Grid in Wordpress you must **A)** be able to enqueue your instantiation script and the two included scripts in your `functions.php` file, and **B)** be able to add the `data-diamond-group=""` attribute to the elements that you'd like to turn into diamonds._

* _To enqueue the scripts you may add the following, or something similar, to your theme's `functions.php` file_

        function enqueue_ldg_scripts(){

          wp_enqueue_script('cafe-lounge', get_stylesheet_directory_uri() . '/js/cafe-lounge-js-for-ldg/cafe-lounge.min.js');
          wp_enqueue_script('live-diamond-grid', get_stylesheet_directory_uri() . '/js/live-diamond-grid.min.js', array('cafe-lounge'));
          wp_enqueue_script('ldg-instantiation', get_stylesheet_directory_uri() . '/js/my-init-file.js', array('cafe-lounge', 'live-diamond-grid'));

        }
        add_action( 'wp_enqueue_scripts', 'enqueue_ldg_scripts' );

> NOTE: The above assumes that you've placed the supplied `js` folder in your theme's main directory
> and that it contains a file named `my-init-file.js`, which calls Live Diamond Grid.


***
