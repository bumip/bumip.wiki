### The purpose of the application is to display a view or a REST response.

* index.php is called.
* boostrap_functions.php is required: contains is_localrun Utility function.it detects if the app is running locally.
* custom constants is included.
* framework constants are defined.
* bumip.php is called: it defines the library autoloader and defines the locale.
* Bumip\MVC\Controller\MainController is instantiated or the one under the extend directory.