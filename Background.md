# Why another PHP framework?
**It is possible to have a small framework with the most common variety of services?**  
Yes it is. Duality has 58 classes (aprox. 3373 LOC) implementing 15 common services used in Web development.

**But what makes Duality better than other PHP frameworks?**  
Duality may not be better than other framework for some projects and/or for some teams/individuals.  
Duality it's small, which means less memory and processing consumption. It offers a variety of services which means less dependencies from other libraries.  
Plus, it does not forces you to use a defined directory structure, neither to force MVC. MVC is a layer that you MAY create above Duality (look at the [demo](https://github.com/taviroquai/duality-demo)). Although, it is a good pratice to organize your app into a directory structure and to use separation of concerns, rather than MVC.

# Features
1. Developed using high quality standards as OOP, PSR-2, Composer, phpunit, codesniffer and phpDocumentor
2. Structures and Services (duality universe philosophy)
3. App DI Container. Flexibility to integrate other services
4. No imposition on templating library

## OOP, PSR-2, Composer, phpunit, codesniffer and phpDocumentor
Duality micro framework is developed using the most recent technologies
as PHP Object Oriented Programming approach. Composer as dependency manager.
Codesniffer and phpunit to maintain code quality. PhpDocumentor to validate doc blocks.
All code should consider PSR-2 conventions.

## Structures and Services
All code is organized into to categories: structures and services  
Structures define data limits and validation  
Services are Core/User code that responds to requests  

## App DI Container
App is an high level DI container that gives flexibility to the user to register their services.
It also can provide a variety of common services used in web development, as:
auth, cache, http client, db, locale, mailer, paginator, http server, session, validator, security and performance

Usage example:
```php
    $app->register('service', function() {
        return new MyService();
    }, $cacheable = true);
    $app->call('service');
```

## No template engine imposition
It's up to you to choose the best template engine for the project and development team.
