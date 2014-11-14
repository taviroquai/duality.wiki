# Create a web application

1. Create a file **index.php** in your web server folder with the following code
3. Create a **composer.json** file and paste the composer.json configuration
4. In the console, install dependencies with **composer**: php composer.phar install
5. Enable mod rewrite on Apache webserver for your application directory
6. Create an **.htaccess** file and paste the .htaccess configuration provided
7. Optional: move configuration to a file ie. **config/app.php**
8. Open in browser http://localhost/duality-demo

## index.php
```php
    // Include local configuration
    // Optional: $config = include('config/app.php');
    $config = array(
    'server' => array(
            'url' => '/duality-demo',
            'hostname' => 'localhost'
        )
    );
        
    // Load dependencies
    require_once './vendor/autoload.php';
        
    // Tell we need the application DIC
    use Duality\App;
    use Duality\Structure\Http\Request;
      
    // Create a new application by giving the application directory
    // All relative paths are based on this application directory
    $app = new App(dirname(__FILE__), $config);

    // Get HTTP server service
    $server = $app->call('server');

    // Validate HTTP request
    $request = $server->getRequestFromGlobals($_SERVER, $_REQUEST);
    if (!$request) die('HTTP request not found!');

    // Set request
    $server->setRequest($request);

    // Define default route
    $server->setHome(function(&$req, &$res) {
       
        // Remember that $app is accessible here with $this->app

        // Tell response what is the output
        $res->setContent('Hello World!');
    });
        
    // Finally, tell server to execute HTTP request
    $server->listen();
```

## composer.json
```json
{
    "name": "mafonso/duality-demo",
    "authors": [
        {
            "name": "Marco Afonso",
            "email": "mafonso333@gmail.com"
        }
    ],
    "require-dev": {
    	"taviroquai/duality": "@dev"
    }
}
```

## .htaccess
```
<IfModule mod_rewrite.c>

    RewriteEngine On

    # Handle Front Controller...
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^ index.php [L]
 
</IfModule>
```

## config/app.php

```php

    error_reporting(E_ALL);
    ini_set('display_errors', true);

    // Configure autoloaders here or in index.php
    require_once './vendor/autoload.php';
    require_once './src/autoload.php';

    // Define local configuration
    return array(

    // HTTP Server
    'server' => array(
        'url' => '/duality-demo',
        'hostname' => 'localhost'
    ),

    // Localization configuration
    'locale' => array(
        'default' => 'en_US',
        'dir' => './data/lang',
        'timezone' => 'Europe/Lisbon'
    ),

    // Logger
    'logger' => array(
        'buffer' => './data/logs.txt'
    ),

    // Database
    'db' => array(
        'dsn' => 'sqlite:./data/db.sqlite',
        'user' => 'root',
        'pass' => 'toor',
        'schema' => 'data/schema.php'
    ),

    // Security
    'security' => array(
        'salt' => 'secret!',
        'hash' => 'sha256'
    ),

    // Uses PHPMailer 
    'mailer' => array(
        'from' => array('email' => 'no-reply@domain.com', 'name' => 'Duality Mailer'),
        'smtp' => array(
            'host' => 'smtp.gmail.com',
            'user' => 'username',
            'pass' => 'password',
            'encr' => 'tls',
            'port' => 587,
            'dbgl' => 0
        )
    ),

    // Remote
    'remote' => array(
        'localhost' => array(
            'username' => '',
            'password' => ''
        )
    ),

    // Services
    'services' => array(
        'session' => '\Duality\Service\Session\Native',
        'auth'    => '\Duality\Service\Auth\LDAP'
    )
    );
```
