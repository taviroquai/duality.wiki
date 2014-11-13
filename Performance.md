# Performance

Some Performance Stats using demo application  

VM HOST: CPU Intel Core i3 3.2Ghz    
VM RAM: 1.5 Gb    
VM OS: Ubuntu 14.04 64 Bit    

```
Server Software:        Apache/2.4.7    
Server Hostname:        localhost    
Server Port:            80    

Document Path:          /duality-demo/    
Document Length:        853 bytes    

Concurrency Level:      20    
Time taken for tests:   1.266 seconds    
Complete requests:      500    
Failed requests:        0    
Total transferred:      534000 bytes    
HTML transferred:       426500 bytes    
Requests per second:    394.92 #/sec (mean)    
Time per request:       50.643 ms (mean)    
Time per request:       2.532 ms (mean, across all concurrent requests)    
Transfer rate:          411.89 Kbytes/sec received    
 
```

**Loaded Classes (17)**
```
Duality\App
Duality\Core\Container
Duality\Structure\Storage
Duality\Core\InterfaceStorage
Duality\Structure\File\StreamFile
Duality\Structure\File
Duality\Core\Structure
Duality\Service\Server
Duality\Core\AbstractService
Duality\Core\InterfaceServer
Duality\Structure\Url
Duality\Structure\Http\Response
Duality\Structure\Http
Duality\Structure\Http\Request
Duality\Service\Controller\Base
Duality\Structure\HtmlDoc
Duality\Structure\File\TextFile
```