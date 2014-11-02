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
Document Length:        2317 bytes    

Concurrency Level:      20    
Time taken for tests:   1.210 seconds    
Complete requests:      500    
Failed requests:        0    
Total transferred:      1264500 bytes    
HTML transferred:       1158500 bytes    
Requests per second:    413.21 #/sec (mean)    
Time per request:       48.402 ms (mean)    
Time per request:       2.420 ms (mean, across all concurrent requests)    
Transfer rate:          1020.50 Kbytes/sec received    
 
```

**Loaded Classes (16)**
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
    Duality\Structure\Url
    Duality\Structure\Http\Response
    Duality\Structure\Http
    Duality\Structure\Http\Request
    Duality\Service\Controller\Base
    Duality\Structure\HtmlDoc
    Duality\Structure\File\TextFile
```