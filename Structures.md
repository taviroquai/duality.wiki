# Structures

# Table structure
*TODO: create alias function to reduce verbosity for adding data to table*  
Example:
```php
    use Duality\Structure\Property;
    use Duality\Structure\TableRow as Row;
    use Duality\Structure\Table;
    
    $property = new Property('column1');
    $table = new Table();
    $table->addColumn($property);
    $row = new Row($table);
    $row->addData($property, 'value');
    $table->addRow($row);
    $table->removeColumn('password');
    $items = $table->toArray();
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
    $http = $app->call('server')->getResponse();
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
    $app->call('server')->send($http);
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