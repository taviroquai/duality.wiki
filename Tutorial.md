# Create a web application

1. Create an **index.php** file in your web server folder with the provided code
1. Install **composer** from https://getcomposer.org/download/
1. From command line, install Duality with: **php composer.phar require taviroquai/duality**
1. Open in **browser** http://localhost/duality-demo

## index.php
```php
// Load dependencies
require_once './vendor/autoload.php';
      
// Create a new application by giving the application directory
// All paths are relative to this application directory
$app = new Duality\App(dirname(__FILE__));

// Get HTTP server service
$server = $app->getServer();

// Validate HTTP request
if (!$request = $server->getRequestFromGlobals($_SERVER, $_REQUEST)) {
    die('HTTP request not found!');
}

// Set request
$server->setRequest($request);

// Define default route
$server->setHome(function(&$req, &$res) {
        
    // Tell response what is the output
    $res->setContent('Hello World!');
});
        
// Finally, tell server to execute HTTP request
$server->listen();
```