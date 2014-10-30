# Create a web application

1. Create a file **index.php** in your web server folder with the following code
3. Create a **composer.json** file and paste the composer.json configuration
4. In the console, install dependencies with **composer**: php composer.phar install
5. Enable mod rewrite on Apache webserver for your application directory
6. Create an **.htaccess** file and paste the .htacces configuration provided
7. Open in browser http://localhost/application-folder

## index.php
```php
    // Include local configuration
    $config = array(
    'server' => array(
            'url' => '/duality-demo',
            'hostname' => 'localhost'
        )
    );
        
    // Load dependencies
    require_once './vendor/autoload.php';
        
    // Tell what our application uses
    use Duality\App;
      
    // Create a new application container
    $app = new App(dirname(__FILE__), $config);
     
    // Define default route
    $app->call('server')->setHome(function(&$req, &$res) {
       
        // Tell response what is the output
        $res->setContent('Hello World!');
    });
        
    // Finaly, tell server to start listening
    $app->call('server')->listen();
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