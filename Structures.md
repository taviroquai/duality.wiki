# Structures

# Table structure
*Note: database table inherits methods from this class*  
Example:
```php
    use Duality\Structure\Table;
    
    $table = new Table();
    $table->addColumn(new Property('dummy'));
    
    $data = array(
        1 => array('dummy' => 'value')
    );
    $table->importArray($data);
    
    $csv = $table->toCSV();
    $data = $table->toArray();
```

## File structure

Example:
```php
    use Duality\Structure\File\ImageFile;
    use Duality\Structure\File\StreamFile;

    $file = new ImageFile('path/to/image.jpg');
    $file->saveThumb('path/to/thumb.jpg', $size = 60);

    $file = new StreamFile('path/to/stream');
    $file->open('r+b');
    $file->load(function($chunk) {
        // Whatever... chunk is a 4096 bits
    });
    $file->close();
```

## HTTP structure

Example:
```php
    use Duality\Structure\Http\Response;
    $http = new Response();
    $http->setHeaders(
        array('Content-Type', 'text/html')
    );
    $http->setCookies(array(
        array(
            'name'      => 'duality',
            'value'     => 'dummy',
            'expire'    => time(),
            'path'      => '/',
            'domain'    => 'duality.com',
            'secure'    => true
        )
    ));
    $http->setContent('My new response!');
    $app->call('server')->send($http);
    
    $request = $app->call('server')->getRequestFromGlobals($_SERVER, $_REQUEST);
    $request->isAjax();
    $request->hasParam('param');
    $value = $request->getParam('param');
    $input = $request->getParams();
```

## Entity structure
*Note: use Entity to populate your Model with properties Storage*  
Example:
```php
    use \Duality\Structure\Entity;

    class MyModel extends Entity
    {
        protected $config = array(
            'properties' => array('id', 'name')
        );
    }
```

## HtmlDoc structure
*Note: simple template engine based on DOM*  
Example:
```php
    use Duality\Structure\HtmlDoc;

    $doc = HtmlDoc::createFromFilePath('./data/template.html');
    $doc->appendTo(
        '//div[@class="page-header"]',
        '<h1 id="title">Welcome to Duality!</h1>'
    );
    $app->call('server')
        ->getResponse()
        ->setContent($doc->save());
```

## URL structure

Example:
```php
    use Duality\Structure\Url;
    
    $url = new Url('https://user@domain.com:8080/uri?query#fragment');
    // url is now validated and splitten in parts
    echo $url; // Reconstructs full URL as string
```