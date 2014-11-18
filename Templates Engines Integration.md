# Templates Engines Integration

Duality does not impose a template engine.

An experience have been made with some popular templates engines and here are the performance results.  
This test does not have the purpose to measure template engine performance.
Of course, requests per second are relative to machine conditions.

## Operations and Parameters
1. Load template engine using composer autoload
2. Configure cache path (when possible) and templates path
3. Render the template with 1 data variable
4. ab -n 500 -c 20 http://localhost/test (3 runs, considered the median value)

## Objects of study
1. PLAIN TEXT: ~423 req/sec  
2. DOM Document: ~380 req/sec
3. PHPTAL: ~349 req/sec
4. DWOO: ~328 req/sec
5. PLATES: ~324 req/sec
6. MUSTACHE: ~315 req/sec
7. TWIG: ~288 req/sec

## Integration

```php
<?php

error_reporting(E_ALL);
ini_set('display_errors', true);

$config = array(
    'server' => array(
        'hostname' => 'localhost',
        'url' => '/test'
    )
);

require_once 'vendor/autoload.php';

use \Duality\App;
use \Duality\Structure\Http\Request;

$app = new App(dirname(__FILE__), $config);

/**
 * Register PHPTAL
 */
$app->register('tal', function() {
    $tal = new PHPTAL();
    $tal->setPhpCodeDestination('cache/tal');
    return $tal;
});

/**
 * Register twig
 */
$app->register('twig', function() {
    $loader = new Twig_Loader_Filesystem('theme');
    $twig = new Twig_Environment($loader, array(
        'cache' => 'cache/twig',
    ));
    return $twig;
});

/**
 * Register mustache
 */
$app->register('mustache', function() {
    $loaderOptions = array('extension' => '.html');
    $mustache = new Mustache_Engine(array(
        'cache' => 'cache/mustache',
        'loader' => new Mustache_Loader_FilesystemLoader('theme', $loaderOptions),
    ));
    return $mustache;
});

/**
 * Register dwoo
 */
$app->register('dwoo', function() {
    $dwoo = new Dwoo\Core();
    $dwoo->setCompileDir('cache/dwoo/');
    $dwoo->setTemplateDir('theme/');
    return $dwoo;
});

/**
 * Register plates
 */
$app->register('plates', function() {
    $plates = new League\Plates\Engine('theme', 'html');
    return $plates;
});


$server = $app->getServer();
$request = $server->getRequestFromGlobals($_SERVER, $_REQUEST);
$server->setRequest($request ? $request : new Request);

class MyController extends \Duality\Service\Controller\Base
{
    /**
     * My homepage
     * 
     * @param \Duality\Structure\Http\Request $req
     * @param \Duality\Structure\Http\Response $res
     */
    public function index($req, $res)
    {
        // TEST RAW TEXT ~423 req/sec
        /*
        $res->setContent('<!DOCTYPE html>
<html xmlns:phptal="http://phptal.org/ns/phptal">
    <head>
        <title>TODO supply a title</title>
        <meta charset="UTF-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    </head>
    <body>
        <div tal:content="content"></div>
    </body>
</html>');
         */
        
        // TEST LOAD FILE ~435 req/sec
        // $res->setContent(file_get_contents('theme/index.html'));
        
        // TEST DOMDocument ~380 req/sec
        /*
        $doc = \Duality\Structure\HtmlDoc::createFromFilePath('theme/index.html');
        $doc->appendTo(
            '//body/div',
            '<p>Hello DOMDocument</p>'
        );
        $res->setContent($doc->save());
        */
        
        // TEST PHPTAL ~349 req/sec
        /*
        $tal = $this->app->call('tal');
        $tal->setTemplate('theme/index.html');
        $tal->content = 'Hello PHPTAL';
        $res->setContent($tal->execute());
        */

        // TEST DWOO ~328 req/sec
        /*
        $dwoo = $this->app->call('dwoo');
        $data = array('content' => 'Hello Dwoo');
        $res->setContent($dwoo->get('index.html', $data));
        */

        // TEST PLATES ~324 req/sec
        /*
        $plates = $this->app->call('plates');
        $data = array('content' => 'Hello Plates');
        $res->setContent($plates->render('index', $data));
        */

        // TEST MUSTACHE ~315 req/sec
        /*
        $m = $this->app->call('mustache');
        $data = array('content' => 'Hello Mustache');
        $res->setContent($m->render('index', $data));
        */

        // TEST TWIG ~288 req/sec
        /*
        $twig = $this->app->call('twig');
        $template = $twig->loadTemplate('index.html');
        $data = array('content' => 'Hello Twig!');
        $res->setContent($template->render($data));
        */
    }
}

$server->setHome('\MyController@index');

$server->listen();
```

## Template
```html
<!DOCTYPE html>
<html xmlns:phptal="http://phptal.org/ns/phptal">
    <head>
        <title>TODO supply a title</title>
        <meta charset="UTF-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    </head>
    <body>
        <div tal:content="content"></div>
    </body>
</html>
```