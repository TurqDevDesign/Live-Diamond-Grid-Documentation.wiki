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

* _Next, you must add the `data-diamond-group=""` attribute to each element that you'd like to be part of the grid. The easiest way to do this would be to go into your post, and click the `text` tab to enter the code editing mode. Let's say I had the following in my `text` tab:_

        <p> Lorem ipsum dolor sit amet, consectetur adipiscing elit. </p>

        Morbi ultrices odio quis gravida elementum.

* _If I wanted to make each block of text into it's own diamond, in the same grid, I must first make sure each is wrapped in a tag. Next I'll add the `data-diamond-group=""` attribute to each element and make sure they're assigned to the same group._

        <p data-diamond-group="test-group-one"> 
            Lorem ipsum dolor sit amet, consectetur adipiscing elit. 
        </p>

        <div data-diamond-group="test-group-one"> 
            Morbi ultrices odio quis gravida elementum.
        </div>

* _Lastly, you must call Live Diamond Grid with your desired options and the group name you created. In your `my-init-file.js`, or whatever you decided to name your instantiation file, your code may resemble the following:_

        var diaGridOne;
        cafe.serve(
            function(){

                diaGridOne = new LiveDiamondGrid({
                        'width'              : 150,
                        'height'             : 100,
                        'data-diamond-group' : 'test-group-one',
                        'first-row-odd'      : true
                    });

            }
        );

* _Notice that `'data-diamond-group' : 'test-group-one'` matches the group we set in our post/HTML. As well, `diaGridOne` does not have to be defined outside of the `cafe.serve()` document ready function, doing so just allows us access to the returned object's scope if we ever decide to review it later.

Other than that, all of the options are the same as described on the documentation page._

> **Note:** If you have trouble with Wordpress stripping out the `data-diamond-group=""` attribute (it shouldn't be an issue anymore, but who knows), you may reference this article for a work-around: [Allowing Data Attributes in Wordpress Posts](http://mawaha.com/allowing-data-attributes-in-wordpress-posts/). On the same note, if you're a more advanced Wordpress user, I'd recommend seeing if you could find a way to dynamically add your group names in a manner that suits you. We all know that sometimes, especially if you switch back and forth between the text and visual post editor, Wordpress has a bad habit of removing stuff that shouldn't be removed, so it's just best to play it safe if you can.

> **NOTICE:** If you put text inside your diamonds and nothing is showing up, it is because you must set the font size on your diamonds. LDG sets the font size to 0 on the grid parent, in order to counteract some spacing issues. You may set inline styling within your post, add a class to each diamond element, or you may target the `.ldg-{group-name}-corrective` selector (the direct parent of each diamond with {group-name}) in order to modify the font size. It may be useful to set the font size to 1rem (not em), or a specific pixel size.

***

No more questions for now...