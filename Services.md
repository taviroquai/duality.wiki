# Services

1. Auth (database and ldap) service - Uses Session service
2. Cache service - based on APCu
3. HTTP Client - based on cURL to make HTTP requests
4. Command line for non-web tasks - ie. database tasks
5. Database service - MySql and SQLite. TODO: PostgreSQL
6. Localization service - based on Intl php extension
7. Logger service - based on file stream
8. Mail service - PHPMailer
9. Paginator service - easy to deal with page numbers and page urls
10. SSH service - easy to run commands on remote machines
11. HTTP Server service - easy to deal with URI routes and HTTP request/responses
12. Session service - Native and Array
13. Validation service - easy to deal with custom input validation
14. Security service - allows to create hash and filter user input
15. Performance service - easy to check application performance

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
    $auth->login($user, $pass);
    $auth->isLogged();
    $username = $auth->whoAmI();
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
    $cache->put('key', 'value', 'timestamp');
    $value = $cache->pull('key');
```

## HTTP Client

Example:
```php
    $client = $app->call('client');
    $request = $client->createRequest('http://google.com');
    $response = $client->execute($request);
    $httpCode = $response->getStatus();
    $headers = $response->getHeaders();
    $body = $response->getContent();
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
    $term = $app->call('locale')
        ->setLocale('pt_PT')
        ->translate('key', array(), 'en_US');
```

## Logger Service
*Note: file logger*  
Example:
```php
    $app->call('logger')->log('my message');
```

## Mailer Service
*Note: based on PHPMailer*  
Example:
```php
    $callback = function($result, $mailer) {};
    $app->call('mailer')
        ->setSMTP('smtp.google.com', 'user', 'pass')
        ->to('admin@domain.com')
        ->subject('My subject')
        ->body('Mail content...')
        ->send($callback);
```

## Paginator Service
*Note: it uses the server service to retrieve the page request param*  
Example:
```php
    $pager = $app->call('paginator')
        ->config($url, $totalItems, $itemsPerPage);
    $pager->getCurrentOffset();
    $pager->getTotalPages();
    $pager->getPageLink($pageNumber);
```

## SSH Service
*Note: dependes on ssh2 extension*  
Example:
```php
    $remote = $app->call('ssh');
    $remote->connect($host, $user, $pass);
    $remote->execute('ls');
```

## HTTP Server Service

Example:
```php
    $server = $app->call('server');
    $server->setHome(function(&$req, &$res) {
        $res->setContent('Hello Duality!');
    });
```

## Session Service
*Note: to use native PHP session, set the service to 'Duality\Service\Session\Native' in your config/app.php file*  
Example:
```php
    $session = $app->call('session')
    $session->put('__lastError', 'Invalid input');
    $error = $session->pull('__lastError');
```

## Validation Service
*Note: validation rules are: required|number|alpha|email|equals:value|password|length:min:max|between:min:max*  
Example:
```php
    $rules = array(
        'email' => array(
            'value' => $request->getParam('email'),
            'rules' => 'required|email',
            'fail'  => 'Invalid email address',
            'info'  => 'Email is valid'
        ),
        'pass'  => array(
            'value' => $request->getParam('pass'),
            'rules' => 'required|password',
            'fail'  => 'Invalid password: minimum 6 characters, with numbers, small and capital letters.',
            'info'  => 'Password is valid'  
        )
    );
    $app->call('validator')->validateAll($rules);
    $messages = $app->call('validator')->getMessages();
```

## Security Service
*Note: please especify the hash algorithm in configuration*  
Example:
```php
    $security = $app->call('security');
    // On initializing, http request (if any) params becomes filtered
    $result = $security->encrypt('dummy'); // Creates an hash using the algo specified by configuration
```

## Performance Service
Example:
```php
    $performance = $app->call('performance'); // resets checkpoints storage
    // Do something...
    $performance->checkpoint('after something');
    $total = $performance->getCurrentTime();
    $performance->asArray(); // Returns all checkpoints time
    $performance->reset(); // resets checkpoints
```