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

## Example of a full configuration config/app.php

```php

    error_reporting(E_ALL);
    ini_set('display_errors', true);

    // Configure autoloaders
    require_once './vendor/autoload.php';
    require_once './src/autoload.php';

    // Define local configuration
    return array(

    // Localization configuration
    'locale' => array(
        'default' => 'en_US',
        'dir' => './data/lang',
        'timezone' => 'Europe/Lisbon'
    ),

    // Server Example: $app->call('server')->getRequestFromGlobals();
    'server' => array(
        'url' => '/duality-demo',
        'hostname' => 'localhost'
    ),

    // Logger Example: $app->call('logger')->log('My message!');
    'logger' => array(
        'buffer' => './data/logs.txt'
    ),

    // Database Example: $app->call('db')->reloadFromConfig();
        'db' => array(
            'dsn' => 'sqlite:./data/db.sqlite',
            'user' => 'root',
            'pass' => 'toor',
            'schema' => 'data/schema.php'
    ),

    // Security Example: $password = $app->encrypt('password');
    'security' => array(
        'salt' => 'secret!',
        'hash' => 'sha256'
    ),

    /* Mailer SMTP Example: 
     * $app->call('mailer')
     *	->to('address@mail.com')
     * 	->subject('Test')
     *	->body('<p>OK!</p>')
     *	->send(function($result) { echo $result; });
     */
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

    // Remote Example: php cmd.php ssh:localhost:ls
    'remote' => array(
        'localhost' => array(
            'username' => '',
            'password' => ''
        )
    )
    );
```
