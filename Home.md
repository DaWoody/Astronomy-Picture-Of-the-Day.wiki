The Wordpress plugin **Astronomy Picture Of the Day**

The [**Astronomy Picture Of the Day**](https://wordpress.org/plugins/astronomy-picture-of-the-day/) plugin fetches data from the [NASA open API](http://api.nasa.gov/) and specifically data from [Astronomy Picture Of the Day (APOD)](https://apod.nasa.gov). The data can then be presented within posts/pages through the use of short-codes added to the editor in text-mode. The data is fetched through javascript AJAX calls, and stored within the browser as a cookie for caching purposes. Currently the plugin uses the public DEMO_KEY for requests towards the open API, and as mentioned then stores the data as cookies for the next 24 hours, this to lessen the request load on the API and also possibly help the wordpress user to a smoother experience.

How to use: After activating the plugin, go to your post/page, go to editor mode, and then either add ```[astronomy-picture-of-the-day]``` or ```[astronomy-picture-of-the-day-hd]``` to generate a html block consisting of a container ```div```, with a title, the apod image and its explanation. All elements receive css classes so they can be styled independently by the WordPress developer. Within the admin interface the specific css classes that gets added are mentioned.


