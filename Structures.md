# Structures

1. [Table](#table-structure)
2. [File](#file-structure) (Image and Stream)
3. [HTTP](#http-structure) (Request and Response)
4. [Entity](#entity-structure) - to be extended as your model
5. [HtmlDoc](#htmldoc-structure) - uses PHP DOM to manage HTML
6. [URL](#url-structure) - parses and validates URLs

# Table structure
*Note: database table inherits methods from this class*  
Example:
```php
    use Duality\Structure\Table;
    
    $table = new Table();
    $table->addColumn(new Property('dummy')); // Tell which columns the table has
    
    $data = array(
        1 => array('dummy' => 'value')
    );
    $table->importArray($data); // Loads data into table
    
    $csv = $table->toCSV(); // Exports as CSV
    $data = $table->toArray(); // Returns as array
```

## File structure

Example:
```php
    use Duality\Structure\File\ImageFile;
    use Duality\Structure\File\StreamFile;

    $file = new ImageFile('path/to/image.jpg'); // Creates instance
    $file->saveThumb('path/to/thumb.jpg', $size = 60); // Save thumb image

    $file = new StreamFile('path/to/stream'); // Creates instance
    $file->open('r+b'); // Opens file
    $file->load(function($chunk) { // Give callback on load
        // Whatever... chunk is a 4096 bits
    });
    $file->close(); // Close file
```

## HTTP structure

Example:
```php
    use Duality\Structure\Http\Response;

    // Creates instance
    $http = new Response(); 

    // Set headers
    $http->setHeaders(
        array('Content-Type', 'text/html')
    );

    // Set cookies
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

    // Set content
    $http->setContent('My new response!');

    // Finally send response
    $app->call('server')->send($http);
    
    // Populates request with global values
    $request = $app->call('server')->getRequestFromGlobals($_SERVER, $_REQUEST);
    $request->isAjax(); // Returns true or false
    $request->hasParam('param');  // Returns true or false
    $value = $request->getParam('param'); // Returns the param of false
    $input = $request->getParams(); // Returns an array of all input params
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

    // Create document
    $doc = HtmlDoc::createFromFilePath('./data/template.html');

    // Add HTML
    $doc->appendTo(
        '//div[@class="page-header"]',
        '<h1 id="title">Welcome to Duality!</h1>'
    );
    $html = $doc->save()); // Returns the full document
```

## URL structure

Example:
```php
    use Duality\Structure\Url;
    
    $url = new Url('https://user@domain.com:8080/uri?query#fragment');
    // url is now validated and splitten in parts; otherwise false
    echo $url; // Reconstructs full URL as string
```