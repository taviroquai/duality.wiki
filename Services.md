# Services

1. Auth ([database](#auth-database-service) and [ldap](#auth-ldap-service)) service - Uses Session service
2. [Cache](#cache-service) service - based on APCu
3. [HTTP Client](#http-client) - based on cURL to make HTTP requests
4. [Command line for non-web tasks](#command-line-for-non-web-tasks) - ie. database tasks
5. [Database](#database-service) service - MySql and SQLite. TODO: PostgreSQL
6. [Localization](#localization-service) service - based on Intl php extension
7. [Logger](#logger-service) service - based on file stream
8. [Mail](#mailer-service) service - PHPMailer
9. [Paginator](#paginator-service) service - easy to deal with page numbers and page urls
10. [SSH](#ssh-service) service - easy to run commands on remote machines
11. [HTTP Server](#http-server-service) service - easy to deal with URI routes and HTTP request/responses
12. [Session](#session-service) service - Native and Array
13. [Validation](#validation-service) service - easy to deal with custom input validation
14. [Security](#security-service) service - allows to create hash and filter user input
15. [Performance](#performance-service) service - easy to check application performance

## Default services aliases
*Note: The same as $app->call('service_name') but with type-hinting*  
```php
$app->getDb();           // Get database service
$app->getLogger();       // [self-explained]
$app->getSecurity();
$app->getValidator();
$app->getSession();
$app->getAuth();
$app->getCache();
$app->getMailer();
$app->getPaginator();
$app->getSSH();
$app->getServer();
$app->getLocale();
$app->getCmd();
$app->getClient();
$app->getPerformance();
```
## Auth Database Service
 
Example:
```php
    $config = array(
        'auth' => array(
            'table' => 'dummy', // the database table
            'user' => 'email',  // the username field
            'pass' => 'pass'    // the password field
        )
    );
    // ...
    $auth = $app->call('auth');
    $auth->login($user, $pass); // if logged, adds a session key
    $auth->isLogged(); // Returns true or false
    $username = $auth->whoAmI(); // Returns logged username or false
```

## Auth LDAP Service
*Note: requires ldap extension*  
Example:
```php
    $config = array(
        'services' => array(
            'auth'  => '\Duality\Service\Auth\LDAP'
        ),
        'auth' => array(
            'host' => 'localhost'
        )
    );
```

## Cache Service

Example:
```php
    $cache = $app->call('cache');
    $cache->put('key', 'value', 'timestamp'); // Puts a value into cache
    $cache->has('key'); // Returns true or false
    $value = $cache->pull('key'); // Gets and removes value from cache
```

## HTTP Client

Example:
```php
    $client = $app->call('client');
    $request = $client->createRequest('http://google.com');
    $response = $client->execute($request); // Returns \Duality\Structure\Http\Response
    $httpCode = $response->getStatus(); // Returns integer
    $headers = $response->getHeaders(); // Returns array
    $body = $response->getContent(); // Returns string
```

## Command-line for non-web tasks
*Note: not in the framework. Only in the demo*  
Example:
```
    php cmd.php db:seed
```

## Database Service
*Note: MySql and SQLite*  
*Todo: PostgreSQL*  
Example:
```php
    use Duality\Structure\Database\Filter;

    $table = $app->call('db')->getTable('user');
    $filter = new Filter($table);
    $items = $table->filter($filter->limit(10, 0))->toArray();
    
    $record = array('id' => 1, 'email' => 'dummy3');
    $table->add($record); // Insert
    $table->set($record['id'], $record); // Update
    $table->remove($id); // Delete
```

## Localization Service
*Note: depends on intl extension*  
Example:
```php
    $l = $app->call('locale'); // get localization service
    $l->setLocale('pt_PT'); // Sets current locale
    $term = $l->t('key', array(), 'en_US'); // Translate 'key'
```

## Logger Service
*Note: file logger*  
Example:
```php
    $app->call('logger')->log('my message'); // Adds a message to logger
```

## Mailer Service
*Note: based on PHPMailer*  
Example:
```php
   $config = array(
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
        )
    );

    // Get mailer
    $mailer = $app->call('mailer');
    
    // Send
    $callback = function($result, $mailer) {};
    $mailer->to('admin@domain.com')
        ->subject('My subject')
        ->body('Mail content...') // Here you can pass some object that has __toString()
        ->send($callback);
```

## Paginator Service
*Note: it uses the server service to retrieve the page request param*  
Example:
```php
    $pager = $app->call('paginator');

    // Configure
    $pager->config($url, $totalItems, $itemsPerPage);

    // Use it!
    $pager->getCurrentOffset(); // Calculates current item offset
    $pager->getTotalPages();  // Calculates total pages
    $pager->getPageLink($pageNumber); // Creates a page url
```

## SSH Service
*Note: dependes on ssh2 extension*  
Example:
```php
    $remote = $app->call('ssh');
    try {
        $remote->connect($host, $user, $pass);
        $remote->execute('ls');
    } catch (\DualityException $e) {
        // Catch error
    }
```

## HTTP Server Service

Example:
```php
    $server = $app->call('server');

    // Set callback
    $server->setHome(function(&$req, &$res) {
        $res->setContent('Hello Duality!');
    });

    // Or point to a controller
    $server->addRoute('/^\/my/route$/', '\MyNamespace\MyController@myAction');
```

## Session Service
*Note: to use native PHP session, set the service to 'Duality\Service\Session\Native' in your config/app.php file*  
Example:
```php
    $config = array(
        'services' => array(
            'session'  => '\Duality\Service\Session\Native'
        )
    );
    // ...
    $session = $app->call('session')
    $session->put('__lastError', 'Invalid input'); // Remember value
    $error = $session->get('__lastError'); // Retrieve value
    $error = $session->pull('__lastError'); // Retrieve value and forget
```

## Validation Service
*Note: validation rules are: required|number|alpha|email|equals:value|password|length:min:max|between:min:max*  
Example:
```php
    $rules = array(
        'email' => array(
            'value' => $request->getParam('email'),
            'rules' => 'required|email',
            'fail'  => 'Invalid email address', // Give the fail message
            'info'  => 'Email is valid' // Give the success message
        ),
        'pass'  => array(
            'value' => $request->getParam('pass'),
            'rules' => 'required|password',
            'fail'  => 'Invalid password: minimum 6 characters, with numbers, small and capital letters.',
            'info'  => 'Password is valid'  
        )
    );
    $app->call('validator')->validateAll($rules); // Calculate validation
    $result = $app->call('validator')->ok(); // Returns true or false
    $messages = $app->call('validator')->getMessages(); // Returns validation messages
```

## Security Service
*Note: please especify the hash algorithm in configuration*  
Example:
```php
    $config = array(
        'security' => array(
             'salt' => 'secret!',
             'hash' => 'sha256'
        )
    );
    // ...
    $security = $app->call('security');
    // On initializing, http request (if any) params becomes filtered
    $result = $security->encrypt('dummy'); // Creates an hash using the algo specified by configuration
```

## Performance Service
Example:
```php
    $performance = $app->call('performance'); // resets checkpoints storage
    // Do something...
    $performance->checkpoint('after something'); // Adds a result entry
    $total = $performance->getCurrentTime(); // Returns total time
    $performance->asArray(); // Returns all checkpoints entries
    $performance->reset(); // resets checkpoints storage
```