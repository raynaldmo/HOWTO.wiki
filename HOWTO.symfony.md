Table of Contents  
=================  
  
   * [Table of Contents](#table-of-contents)  
   * [Symfony](#symfony)  
      * [Resources](#resources)  
      * [Symfony Coding Standards](#symfony-coding-standards)  
      * [Symfony 3](#symfony-3)  
         * [Symfony 3 Training](#symfony-3-training)  
         * [Installation](#installation)  
         * [Directory Contents](#directory-contents)  
         * [Use Symfony Server](#use-symfony-server)  
         * [Launch Site](#launch-site)  
      * [Symfony 4](#symfony-4)  
         * [Symfony 4 Training](#symfony-4-training)  
         * [Installation](#installation-1)  
         * [Directory Contents](#directory-contents-1)  
         * [Use PHP built-in Server](#use-php-built-in-server)  
         * [Use Symfony Server](#use-symfony-server-1)  
         * [Use newer Symfony Server](#use-newer-symfony-server)  
         * [Launch Site](#launch-site-1)  
      * [Symfony Console](#symfony-console)  
      * [Symfony Console Autocomplete](#symfony-console-autocomplete)  
      * [PhpStorm](#phpstorm)  
   * [Symfony Upgrades](#symfony-upgrades)  
         * [2.x to 3.0.x](#2x-to-30x)  
         * [Upgrade 2.x to 2.8.x](#upgrade-2x-to-28x)  
         * [Upgrade 2.8.x to 3.0.x](#upgrade-28x-to-30x)  
         * [3.x to 3.x](#3x-to-3x)  
         * [Upgrade from 3.x to Symfony 4 and Flex](#upgrade-from-3x-to-symfony-4-and-flex)  
            * [Update project to support Symfony Flex](#update-project-to-support-symfony-flex)  
         * [Deprecation Fixing Tools](#deprecation-fixing-tools)  
   * [Symfony Fundamentals](#symfony-fundamentals)  
      * [Web Profiler &amp; Debugging](#web-profiler--debugging)  
      * [Caching](#caching)  
      * [Controllers](#controllers)  
      * [Routes](#routes)  
         * [Symfony 3.x (pre Flex)](#symfony-3x-pre-flex)  
         * [Symfony 4.x / Flex](#symfony-4x--flex)  
         * [Routing Wildcards](#routing-wildcards)  
      * [ParamConverter](#paramconverter)  
      * [Twig Templates](#twig-templates)  
         * [Symfony 3.x](#symfony-3x)  
         * [Symfony 4.x  ](#symfony-4x-)  
      * [Loading Assets (css, javascript, images)](#loading-assets-css-javascript-images)  
         * [Symfony 3.x](#symfony-3x-1)  
         * [Symfony 4.x  ](#symfony-4x--1)  
      * [Twig Extensions](#twig-extensions)  
         * [Symfony 4.x  ](#symfony-4x--2)  
      * [Generating URLs](#generating-urls)  
      * [Services](#services)  
         * [Listing Services](#listing-services)  
         * [Creating a Service](#creating-a-service)  
         * [Symfony 3.3 Service Configuration Changes](#symfony-33-service-configuration-changes)  
            * [Autowiring](#autowiring)  
            * [Autoconfigure](#autoconfigure)  
            * [Controllers are registered as Services](#controllers-are-registered-as-services)  
         * [Example - Add a Cache Service](#example---add-a-cache-service)  
            * [Symfony 3.x](#symfony-3x-2)  
            * [Symfony 4.x](#symfony-4x)  
      * [Bundles](#bundles)  
         * [Bundle &amp; Service Configuration](#bundle--service-configuration)  
            * [Symfony 3.x](#symfony-3x-3)  
            * [Symfony 4.x  ](#symfony-4x--3)  
      * [Environments](#environments)  
         * [Symfony 3.x](#symfony-3x-4)  
         * [Symfony 4.x  ](#symfony-4x--4)  
            * [Changing Environments](#changing-environments)  
      * [Environment Variables](#environment-variables)  
         * [Symfony 3.x](#symfony-3x-5)  
         * [Symfony 4.x  ](#symfony-4x--5)  
      * [Parameters - Variables of Configuration](#parameters---variables-of-configuration)  
         * [Show parameters](#show-parameters)  
         * [Symfony 3.x](#symfony-3x-6)  
         * [Symfony 4.x  ](#symfony-4x--6)  
      * [MakerBundle](#makerbundle)  
      * [Doctrine](#doctrine)  
         * [Using Doctrine](#using-doctrine)  
            * [Symfony 3.x](#symfony-3x-7)  
            * [Symfony 4.x ](#symfony-4x-1)  
      * [Database Migrations](#database-migrations)  
         * [Symfony 3.x](#symfony-3x-8)  
            * [Migration Workflow](#migration-workflow)  
         * [Symfony 4.x](#symfony-4x-2)  
            * [Migration Workflow](#migration-workflow-1)  
      * [Data Fixtures](#data-fixtures)  
         * [Symfony 3.x](#symfony-3x-9)  
         * [Fixtures with Alice](#fixtures-with-alice)  
         * [Custom Alice Faker Function](#custom-alice-faker-function)  
         * [Symfony 4.x](#symfony-4x-3)  
            * [Use Faker library for Seeding Data](#use-faker-library-for-seeding-data)  
      * [Doctrine Usage](#doctrine-usage)  
         * [Persisting Data](#persisting-data)  
         * [Data Queries](#data-queries)  
         * [Custom Queries](#custom-queries)  
            * [Doctrine Data Query Language (DQL)](#doctrine-data-query-language-dql)  
            * [Query Builder](#query-builder)  
            * [Raw SQL](#raw-sql)  
         * [Doctrine Filters](#doctrine-filters)  
         * [Pagination](#pagination)  
      * [Doctrine Relationships](#doctrine-relationships)  
         * [Symfony 3.x](#symfony-3x-10)  
         * [ManytoOne Relationships](#manytoone-relationships)  
         * [Join Column Annotation](#join-column-annotation)  
         * [OneToMany: Inverse Side of the Relation](#onetomany-inverse-side-of-the-relation)  
         * [Order By with a OneToMany](#order-by-with-a-onetomany)  
         * [Tricks with ArrayCollection](#tricks-with-arraycollection)  
         * [Querying on a Relationship](#querying-on-a-relationship)  
         * [Query across a JOIN](#query-across-a-join)  
         * [Symfony 4.x](#symfony-4x-4)  
      * [Forms](#forms)  
         * [Form Theming](#form-theming)  
         * [Form Re-direction and Status Message](#form-re-direction-and-status-message)  
         * [Form Date Field/Date Picker](#form-date-fielddate-picker)  
         * [Form Validation](#form-validation)  
            * [Client side/HTML5 Validation](#client-sidehtml5-validation)  
            * [Server Side Validation](#server-side-validation)  
         * [Best Practice/Tips](#best-practicetips)  
      * [Security](#security)  
         * [Authentication](#authentication)  
         * [Authorization](#authorization)  
         * [Security Setup](#security-setup)  
            * [Authentication](#authentication-1)  
         * [Tips](#tips)  
            * [Authorization](#authorization-1)  
         * [FOSUserBundle](#fosuserbundle)  
      * [APIs](#apis)  
      * [Symfony Deep Dive](#symfony-deep-dive)  
         * [Event Listeners](#event-listeners)  
   * [Custom Sidebar](#custom-sidebar)  

# Symfony

## Resources
* [Symfony](https://symfony.com/)
* [Symfony - GitHub](https://github.com/symfony)
* [Symfony Standard Edition](https://github.com/symfony/symfony-standard)
* [Symfony versus Flat PHP](https://symfony.com/doc/3.4/introduction/from_flat_php_to_symfony.html)
* [ Difference between PHP-CGI and PHP-FPM](https://www.basezap.com/difference-php-cgi-php-fpm/)

## Symfony Coding Standards
* [Coding Standards](https://symfony.com/doc/3.4/contributing/code/standards.html)
* [PHP Coding Standards Fixer](https://cs.symfony.com/)

## Symfony 3
### Symfony 3 Training
* https://bitbucket.org/raynaldmo/symfony-3-training
* https://bitbucket.org/raynaldmo/symfony-doctrine-queries/
* [Symfony 3 Best Practices/Demo](https://symfony.com/doc/3.4/best_practices/index.html)

### Installation
* Use Symfony Installer
```
raynald@Raynalds-iMac ~ $ pwd
/Users/raynald

raynald@Raynalds-iMac ~ $ sudo mkdir -p /usr/local/bin
raynald@Raynalds-iMac ~ $ sudo curl -LsS https://symfony.com/installer -o /usr/local/bin/symfony
raynald@Raynalds-iMac ~ $ sudo chmod a+x /usr/local/bin/symfony
 ```
* Install Symfony 3
```
raynald@Raynalds-iMac ~/PhpStormProject $ pwd
/Users/raynald/PhpStormProjects 
raynald@Raynalds-iMac ~/PhpStormProjects $ symfony new aqua_note 3.4.0
```
### Directory Contents
* src/ - Holds all PHP files (classes)  
* app/ - Holds configuration, templates 
* web/ - Holds publicly accessible files (html, css, js, images etc.)

### Use Symfony Server
```
raynald@Raynalds-iMac ~/PhpStormProjects/aqua_note $ php bin/console server:run localhost:8000
PHP 7.0.20 Development Server started at Tue Sep  3 09:35:26 2019
Listening on http://127.0.0.1:8000
Document root is /Users/raynald/PhpStormProjects/aqua_note/web
Press Ctrl-C to quit.
```
### Launch Site
* Go to ```localhost:<port>``` or ```127.0.0.1:<port>```

## Symfony 4
### Symfony 4 Training
[The Symfony Framework Best Practices](https://symfony.com/doc/current/best_practices.html#application-related-configuration)

### Installation
```
raynald@Raynalds-iMac ~/PhpStormProjects $ composer create-project symfony/skeleton symfony4-training/
Creating a "symfony/skeleton" project at "./symfony4-training"
Installing symfony/skeleton (v4.4.99)
  - Installing symfony/skeleton (v4.4.99): Extracting archive
....
```

### Directory Contents
* src/ - Holds PHP files (classes)  
* config/ - Holds configuration
* public/ - Holds publicly accessible files (index.php, html, css, js, images)
* templates/ - Holds Twig templates
* migrations/ - Holds database migration files

### Use PHP built-in Server
```
raynald@Raynalds-iMac ~/PhpStormProjects/symfony4-training $ php -S localhost:8001 -t public
PHP 7.1.6 Development Server started at Sat Dec 19 16:57:45 2020
Listening on http://localhost:8001
Document root is /Users/raynald/PhpStormProjects/symfony4-training/public
Press Ctrl-C to quit.
```
### Use Symfony Server
* Install older server
```
raynald@Raynalds-iMac ~/PhpStormProjects/symfony4-training (master) $ composer require server
```
* Run server
```
raynald@Raynalds-iMac ~/PhpStormProjects/symfony4-training (master) $ bin/console server:run localhost:8001
```
### Use newer Symfony Server
* [Symfony Local Web Server](https://symfony.com/doc/4.4/setup/symfony_server.html)
* Download new ```symfony``` binary first [Download Symfony](https://symfony.com/download)
* Run server
```
raynald@Raynalds-iMac ~/PhpStormProjects/symfony4-training (master) $ symfony server:start --port=8001
```
* Be sure to remove older web server ```(WebserverBundle)```
```
composer remove server
```

### Launch Site
* Go to ```localhost:<port>``` or ```127.0.0.1:<port>```

## Symfony Console 
* Use Symfony Console (CLI) ```bin/console``` to debug and show configuration, routes, services etc

## Symfony Console Autocomplete
* https://github.com/bamarni/symfony-console-autocomplete

## PhpStorm 
* [The Easiest Way To Debug A Symfony Application in PhpStorm](https://medium.com/@ahmetmertsevinc/the-easiest-way-to-debug-a-symfony-application-in-phpstorm-25d609e374a7)
* [Beginner's Guide to PhpStorm - Tips & Tricks](http://www.ifdattic.com/beginners-guide-to-phpstorm-tips-tricks/)


# Symfony Upgrades

### 2.x to 3.0.x
* References
  * [How to Upgrade to Symfony 2.8](https://symfonycasts.com/screencast/symfony3-upgrade/upgrade-2.8)
  * [UPGRADE FROM 2.x to 3.0](https://github.com/symfony/symfony/blob/2.8/UPGRADE-3.0.md)
  * [Symfony Doctrine Queries](https://bitbucket.org/raynaldmo/symfony-doctrine-queries/src/master/)
* Upgrade to 2.8.x first then to 3.0.x
* 2.8.x and 3.0 have the same features

### Upgrade 2.x to 2.8.x
* Update ```symfony/symfony``` package version in ```composer.json``` to 2.8.*
```
diff --git a/composer.json b/composer.json
index 4a51738..224928d 100644
--- a/composer.json
+++ b/composer.json
@@ -8,7 +8,7 @@
     },
     "require": {
         "php": ">=5.3.3",
-        "symfony/symfony": "2.6.*",
+        "symfony/symfony": "2.8.*",
         "doctrine/orm": "~2.2,>=2.2.3",
         "doctrine/doctrine-bundle": "~1.2",
         "twig/extensions": "~1.0",
```
* Run ```composer update symfony/symfony --with-dependencies```
* Makes changes to conform to new Symfony 3.0 directory structure
* Fix Deprecated code warnings from own code
* Update third-party libraries and bundles that are generating deprecated code warnings
* Run Unit and Functional tests to check application works as expected

### Upgrade 2.8.x to 3.0.x
* Update ```symfony/symfony``` package version in ```composer.json``` to 3.0.*
```
diff --git a/composer.json b/composer.json
index 4a51738..224928d 100644
--- a/composer.json
+++ b/composer.json
@@ -8,7 +8,7 @@
     },
     "require": {
         "php": ">=5.3.3",
-        "symfony/symfony": "2.8.*",
+        "symfony/symfony": "3.0.*",
         "doctrine/orm": "~2.2,>=2.2.3",
         "doctrine/doctrine-bundle": "~1.2",
         "twig/extensions": "~1.0",
```
* Run ```composer update``` to update all packages
* If update fails, check ```requires``` section in [Packagist symfony/framework-standard-edition](https://packagist.org/packages/symfony/framework-standard-edition)  
for version you're upgrading to for correct symfony and other library versions
* Also check [Symfony Standard Edition distribution](https://github.com/symfony/symfony-standard)  
```composer.json``` etc. in version you're upgrading to for correct symfony and other  
library versions
* Update third-party libraries and bundles that are generating deprecated code warnings
* Run Unit and Functional tests to check application works as expected
* Run ```composer update symfony/symfony --with-dependencies```

### 3.x to 3.x
* Update ```symfony/symfony``` package version in ```composer.json```
```
diff --git a/composer.json b/composer.json
index 56f7327..bb1995d 100644
--- a/composer.json
+++ b/composer.json
@@ -15,12 +15,12 @@
     },
     "require": {
         "php": ">=5.5.9",
-        "symfony/symfony": "3.1.*",
+        "symfony/symfony": "3.3.*",
```
* Run ```composer update symfony/symfony --with-dependencies```

### Upgrade from 3.x to Symfony 4 and Flex
* Update to ```symfony/symfony ^3.4``` first
  * Symfony 3.4 and 4.0 are basically identical but 4.0 removes deprecated code
* Goto  [https://github.com/symfony/symfony](https://github.com/symfony/symfony)
  * Switch to branch 4.0
  * Read UPGRADE-4.0.md for notes on upgrading to version 4.x
* Ensure that services.yml uses autowiring etc. 
  * See [Symfony 3.3 DI Container Changes](https://symfony.com/doc/3.4/service_container/3.3-di-changes.html)
* Fix deprecated code
* Update to ```symfony/symfony ^4.0```

#### Update project to support Symfony Flex
* Symfony 4 supports _**Flex**_
* Flex is the new way to install and manage Symfony applications
* Flex is basically a tool that replaces and improves the _Symfony Installer_ and _Symfony Standard Edition_
* Flex is implemented as a Composer plugin
  * Modifies/enhances the behavior of the composer ```require```, ```update```, and ```remove``` commands
```bash
composer require symfony/flex
```
* When you install a package, Flex checks to see if there is a _**recipe**_ for that package
* A recipe can: 
  * Add configuration files
  * Auto-enable the Bundle
  * Add paths to your ```.gitignore``` file 
  * and more
* Flex introduces a new directory structure, different from Symfony 3.x
* [Using Symfony Flex to Manage Symfony Applications](https://symfony.com/doc/3.4/setup/flex.html)
* [Upgrading Existing Applications to Symfony Flex](https://symfony.com/doc/4.4/setup/flex.html)
* [Symfony Recipes](https://github.com/symfony/recipes)
* [Symfony Recipes Server](https://flex.symfony.com/)

### Deprecation Fixing Tools
* [Symfony-Upgrade-Fixer](https://github.com/umpirsky/Symfony-Upgrade-Fixer)
* [deprecation-detector](https://github.com/sensiolabs-de/deprecation-detector)

# Symfony Fundamentals
## Web Profiler & Debugging
* Install ```symfony/web-profiler-bundle (profiler)``` for web profiler
* Use ```dump(var1, var2...)``` in controllers and other code
* Use ```dump()``` or ```dump(var1, var2...)``` in Twig templates

## Caching
* Clear caches
```
./bin/console cache:clear --env=dev
./bin/console cache:clear --env=prod
```

## Controllers
* Creating a page in Symfony involves two steps -
  * Define a route - **_configuration that specifies the URL_**
  * Define controller that handles the route - **_function that builds the page_**
* A controller must always return a ```Response()``` object
* Starting with Symfony 4, _**controllers are configured as services**_
  * A side effect of this is that _controllers can have a constructor_
  * Services can be injected via the controller's constructor or via auto-wiring / type-hinting 
    the service class as an argument in the controller method
## Routes
### Symfony 3.x (pre Flex)
* In ```dev``` environment routes are loaded from ```app/config/routing_dev.yml```
* In all environments main routes are loaded from ```app/config/routing.yml```

### Symfony 4.x / Flex
* ```config/routes.yaml```

* Third-party _**Bundles**_ can add routes
* Show routes
```
bin/console debug:router
```
### Routing Wildcards
* Example wildcard route: ```@Route("/genus/{genusName}")```  

## ParamConverter
* [@ParamConverter](https://symfony.com/doc/current/bundles/SensioFrameworkExtraBundle/annotations/converters.html)
* The ```@ParamConverter``` annotation calls converters to convert request parameters to objects
* Use in controller methods to _automatically_ query / retrieve a single (i.e ```findOneBy()```) entity / db entry
* This feature requires ```sensio/framework-extra-bundle``` to be installed

## Twig Templates
* See [Creating and Using Templates](https://symfony.com/doc/current/templating.html)
### Symfony 3.x
* Twig templates reside in ```app/Resources/views```

### Symfony 4.x +
* Twig templates reside in ```templates/```

## Loading Assets (css, javascript, images)
* Use Twig ```{{ asset('..') }}``` function load css, javascript and images
### Symfony 3.x  
* ```web/``` directory is web server document root and **_are publicly accessible_**
* Files outside of ```web/``` are **_not_** publicly accessible
### Symfony 4.x + 
* ```public/``` directory is web server document root and **_are publicly accessible_**
* Files outside of ```public/``` are **_not_** publicly accessible

## Twig Extensions
* [Twig Extensions Library](https://twig-extensions.readthedocs.io/en/latest/)
* [How to Write a custom Twig Extension](https://symfony.com/doc/current/templating/twig_extension.html)
* [Creating Lazy-Loaded Twig Extensions](https://symfony.com/doc/current/templating/twig_extension.html#creating-lazy-loaded-twig-extensions)
### Symfony 4.x +
* Use ```bin/console make:twig-extension``` command to generate ```src/Twig/AppExtension.php``` file

##  Generating URLs
* When creating links to other pages, instead of _hardcoding_ URLs in templates,  
  use the Twig ```path()``` function in templates
* If link URL needs to change, can just change in the controller or route config - no need to  
  change in any templates 
* See [Linking to Pages](https://symfony.com/doc/4.4/templates.html#linking-to-pages)

```
<link rel="stylesheet" href="{{ asset('css/styles.css') }}">
<img class="nav-profile-img rounded-circle" src="{{ asset('images/astronaut-profile.png') }}>
```

## Services
* See [Service Container](https://symfony.com/doc/current/service_container.html)
* Symfony comes with lots of objects that perform some functionality
* A Service is an object that does some work
  * Access a database
  * Send mail
  * Log messages
  * Return JSON response
  * Render a template (Twig)
* These objects are called **_Services_**
* _**In Symfony all functionality is done by a Service**_
* Symfony implements a **_Service Container_** to keep track of services
  * A Service Container (or _Dependency Injection Container_) is simply a PHP object 
    that manages the instantiation of services (i.e. objects)
  * Each service is accessed via a key in the Service Container
* Services are registered with the Service Container in ```services.yml``` 
  * NOTE: Beginning with Symfony 3.3 services are configured differently and ```services.yml```
    features some additional options

### Listing Services
* List Services
  * ```bin/console debug:container```
  * ```bin/console debug:container --types```  # get service id to class mapping
  * ```bin/console debug:container <service_id> --show-arguments```
  * ```bin/console debug:autowiring```  # get type hints for auto-wiring services
* List Services for logging
  * ```php bin/console debug:container log```
  * Use the above command syntax to determine the _**Service**_ class name

### Creating a Service
* Create class in file ```src/AppBundle/Service/ServiceClassName.php```
* If class requires a service from the _**Service Container**_, pass in service
object via class constructor - _Dependency Injection_
* Implement class methods as necessary
* Add service definition in ```services.yml```

### Symfony 3.3 Service Configuration Changes
* References
  *  [Symfony 3.3 DI Container Changes ](https://symfony.com/doc/3.4/service_container/3.3-di-changes.html)
* Symfony 3.3 made enhancements to _**Autowiring**_ and other Service  
configuration changes
* _**Symfony needs to know the class name and arguments of every Service**_
* Before Symfony 3.3 every service had to be added to ```services.yml``` 
  * Service tags and arguments also had to be defined
* With Symfony 3.3  a lot of this is automated
* Instead of explicitly configuring services, only configure what you need

#### Autowiring
* [Defining Services Dependencies Automatically (Autowiring)](https://symfony.com/doc/current/service_container/autowiring.html#using-aliases-to-enable-autowiring)
* _**Autowiring**_ allows you to manage services in the _**Service Container**_ 
with _minimal_ configuration
  * Reads the _type-hints_ in constructors (or other methods) and automatically 
    passes the correct service to each method
  * _**Eliminates the need to explicitly specify Service arguments**_
* Autowiring is configured in ```services.yml```
* Use ```bin/console debug:autowiring``` --all command to get service type-hint when injection a service

#### Autoconfigure
* New feature in Symfony version 3.3+
* When a service is autoconfigured, it means that Symfony will automatically  
tag it when possible
```
# Example - autoconfigure can automatically tag services implementing a Twig extension
tags:
    - { name: twig.extension }
```
* Autoconfigure doesn't work for all tags
  * Doesn't work for ```doctrine.event_subscriber``` or ```form.type_extension``` tags

#### Controllers are registered as Services
* Configuring controllers as ```private``` _**Service**_ is best practice
* Setting the service as private means ```$this->get(ServiceClassName)``` will no longer work
* If a controller needs a service use _**Dependency Injection**_ 
  * Add the type-hinted service class name directly in the controller method
```
// Example
// MarkdownTransformer is service class name
class GenusController extends Controller
{
    public function showAction(Genus $genus, MarkdownTransformer $markdownTransformer)
    {
      // ...
    }
}

```
### Example - Add a Cache Service
* Goal: Add a cache service so we can speed up slow processing on each request
#### Symfony 3.x
* Use ```DoctrineCacheBundle``` for caching
* Check via **_composer_** that ```doctrine/doctrine-cache-bundle``` is installed
* Add ```new DoctrineCacheBundle()``` to ```app/AppKernel.php```
* Configure cache service
* Dump configuration
  * ```./bin/console debug:config doctrine_cache```
* Add ```doctrine_cache``` key in ```app/config/config.yml```
* Update GenusController:showAction() to use ```doctrine_cache.providers.my_markdown_cache```
* Cached output lives in ```var/cache/dev/doctrine/cache/file_system```

#### Symfony 4.x
* Symfony comes with with a built-in cache service (provided by ```framework``` bundle)
```
$ bin/console debug:autowiring --all | grep cache
 Psr\Cache\CacheItemPoolInterface (cache.app)
 ...
 Symfony\Component\Cache\Adapter\AdapterInterface (cache.app)
 Symfony\Contracts\Cache\CacheInterface (cache.app)
```
* Can use any listed interface for type-hint and cache implementation methods
* Cache configuration is in ```config/packages/cache.yaml``` (in ```framework.yaml``` previously)

## Bundles
* A bundle is a Symfony plugin - its main job is to add _**Services**_  
  to the **_Service Container_**
* All functionality in a Symfony application comes from **_Bundles_**
* Sample Bundles
  * ```FrameworkBundle```
  * ```TwigBundle```
  * ```DoctrineBundle```
  * etc
* In Symfony 3.x Bundles are _registered_ in ```app/AppKernel.php```
* In Symfony 4.x + Bundles are _registered_ in ```config/bundles.php```

### Bundle & Service Configuration
* List all bundles
```
./bin/console config:dump
```
* Get _**all**_ Bundle configuration settings (and their default values)
```
./bin/console config:dump <bundle>
```
* Get _**current**_ Bundle configuration setting values
```
./bin/console debug:config <bundle>
```
#### Symfony 3.x
* Bundles / Services are configured in ```app/config/config.yml```

#### Symfony 4.x +
* All configuration is under ```config/``` directory
* Most Bundle configuration is under ```config/packages``` directory

## Environments
* In Symfony, an **_Environment_** is a set of configuration
  * database credentials
  * logging configuration
  * etc
* Symfony has two environments by default: ```dev``` and ```prod```
  * A third environment is ```test``` - used for writing automated tests


### Symfony 3.x
* For dev environment ```web/app_dev.php``` is run
* For prod environment ```web/app.php``` is run
* For dev environment (when ```app_dev.php``` is run), Symfony loads ```config_dev.yml```
* For prod environment (when ```app.php``` is run), Symfony loads ```config_prod.yml```
* Use FirePHP Browser extension to see log messages in Dev Tools -> Console

### Symfony 4.x +
* Configuration files are under ```config/```, ```config/packages/```, ```config/routes/```
* Configuration files for _specific environments_ are in ```config/packages/{dev,prod,test}``` 
  and ```config/routes/{dev,prod,test}```
* Settings in the _specific environment_ files will over-ride those under ```config/```, ```config/packages/```
  and ```config/routes/```

* Configuration file load order
  * ```config/packages```
  * ```config/packages/dev``` or ```config/packages/prod```  or ```config/packages/test```
  * ```services.yaml```
  * ```services_dev.yaml```

* For all  environments ```public/index.php```  (main front controller) is run
* Environment is passed in to Kernel object
```
...
new Kernel($_SERVER['APP_ENV'], (bool) $_SERVER['APP_DEBUG']);
...
````
* ```Kernel``` object methods when called, load config and routing files

#### Changing Environments
* In ```.env``` file change ```APP_ENV``` variable to ```dev, test, prod```
* Run ```bin/console cache:clear```

## Environment Variables
* [ Environment Variables](https://symfony.com/doc/current/configuration.html#configuration-based-on-environment-variables)
* [New in Symfony 3.4: Advanced environment variables](https://symfony.com/blog/new-in-symfony-3-4-advanced-environment-variables)

### Symfony 3.x

### Symfony 4.x +
* Environment variable syntax ```'%env(VARIABLE_NAME)'```
  * e.g. ```'%env(SLACK_WEBHOOK_ENDPOINT)'```
* Environment variables can be placed in any config file and are set in ```.env``` file
```
# config/nexy_slack.yaml
nexy_slack:
# The Slack API Incoming WebHooks URL.
    endpoint: '%env(SLACK_WEBHOOK_ENDPOINT)'
...
```

```
# .env
...
### CUSTOM VARS
SLACK_WEBHOOK_ENDPOINT=....
### END CUSTOM VARS
...
```

* Dump environment variables 
```
$ bin/console about
...
------------------------
  Environment (.env)
 -----------------------
  SLACK_WEBHOOK_ENDPOINT  ....
  APP_ENV                  dev
  APP_SECRET              ....
 ------------------------ 
```


## Parameters - Variables of Configuration
* In addition to holding Services, the Service Container also hold parameters
* **_Parameters have the syntax:_** ```%parameter_name%```

### Show parameters
```
bin/console debug:container --parameters
bin/console debug:container --parameter=kernel.debug
```
### Symfony 3.x
* Global parameters can be set in ```app/config/parameters.yml```
* Parameters can also be set in individual ```app/config/*.yml``` files
* ```parameters.yml``` and ```%kernel.*%```
* ```app/config/parameters.yml``` holds **_machine specific_** parameters
  * Database credentials
  * Mailer config
  * etc
* ```app/config/parameters.yml```  should **_NOT_** be committed to git repo
* Parameters with ```kernel.*``` aren't defined anywhere and are automatically set by  
  Symfony
* ```app/config/parameters.yml.dist```  serves as a template for ```parameters.yml```
  and should be committed to git repo
  
### Symfony 4.x +
* Best practice is to put all parameters in ```services.yaml``` and/or ```services_dev.yaml```
  using ```parameters``` key
```
# services_dev.yaml
parameters:
    cache_adapter: 'cache.adapter.filesystem'
...
```
* Use ```getParameter()``` call in controller to retrieve parameters values
```
// Ex 1
...
 $debug = $this->getParameter('kernel.debug');
...
```
## MakerBundle
* [The Symfony MakerBundle](https://symfony.com/doc/current/bundles/SymfonyMakerBundle/index.html)
* Use MakerBundle to create:
  * custom commands
  * commands for generating code for controllers, form classes, tests etc

## Doctrine
* References
  * [Doctrine Projects](https://www.doctrine-project.org/projects.html)
  * [Getting Started with Doctrine](https://www.doctrine-project.org/projects/doctrine-orm/en/current/tutorials/getting-started.html)
  * [Databases and the Doctrine ORM](https://symfony.com/doc/current/doctrine.html)
* ```Doctrine Database Abstraction Layer (DBAL)```  and  
```Doctrine Object Relational Mapper (ORM)``` is used to access databases
* Doctrine DBAL is basically a wrapper around _**PHP Data Objects**_ (_PDO_)
  * Can be used completely independent of the Doctrine ORM
* Doctrine is an _**Object Relational Mapper (ORM)**_
  * This means:
    * Each **_database table maps to an Entity class_**
    * Each **_column in the table maps to a class property_**
* An **_Entity_** is a class that holds data 

### Using Doctrine
#### Symfony 3.x
* Database credentials are in ```app/config/parameters.yml```
* Class files exist in ```src/AppBundle/Entity```

* Create database
```
bin/console doctrine:database:create
```
* Create class file ```src/AppBundle/Entity/Genus.php```
  * Use PhpStorm code generation to generate annotations
  * ```Genus.php``` will map to database table ```genus```
* Alternately use ```bin/console doctrine:generate:entity``` command to create Entity class
* Create database table
```
# Show SQL command to create table
bin/console doctrine:schema:update --dump-sql
CREATE TABLE genus (id INT AUTO_INCREMENT NOT NULL, name VARCHAR(255) NOT NULL, PRIMARY KEY(id)) DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci ENGINE = InnoDB;

# Create table
bin/console doctrine:schema:update --force
Updating database schema...
Database schema updated successfully! "1" query was executed
```
* Database table update
* Add more fields to ```src/AppBundle/Entity/Genus.php```
* Update genus table to add new fields as columns in ```genus``` table
```
bin/console doctrine:schema:update --dump-sql
ALTER TABLE genus ADD sub_family VARCHAR(255) NOT NULL, ADD species_count INT NOT NULL, ADD fun_fact VARCHAR(255) NOT NULL;
```
* Normally you would run ```bin/console doctrine:schema:update --force```  
to update database tables but in a production environment this could break 
things if for example tables are re-named or data types are modified
* Use ```DoctrineMigrationsBundle``` instead

#### Symfony 4.x+
* Install Doctrine
  * ```composer require doctrine```
* Database credentials are in ```.env.local```
* Class files exist in ```src/Entity```
* Create Database
```
bin/console doctrine:database:create
```
* Create Entity class file
  * Ensure ```MakerBundle``` is installed
  * Execute ```bin/console make:entity```
   
* Create database table
```
bin/console make:migration
```
* Execute migration
```
bin/console doctrine:migrations:migrate
```
* Show migration status
```
bin/console doctrine:migrations:status
```
* Implement Controller methods to save/load data to/from database

## Database Migrations
### Symfony 3.x
* References
  * [DoctrineMigrationsBundle](https://symfony.com/doc/1.3/bundles/DoctrineMigrationsBundle/index.html)
* Install the bundle
```
composer require doctrine/doctrine-migrations-bundle
```
* Add bundle to AppKernel.php
* ```DoctrineMigrationsBundle``` adds a service but also add a bunch of
console commands
```
bin/console | grep migrations
  doctrine:migrations:diff                Generate a migration by comparing your current database to your mapping information.
  doctrine:migrations:execute             Execute a single migration version up or down manually.
...
```
#### Migration Workflow
* Add code that would affect database and/or database table(s)
* **_Don't_** run ```bin/console doctrine:schema:update --force```
* Run ```bin/console doctrine:migrations:diff```
  * This creates a ```Versionxxxx.php file``` in ```app/DoctrineMigrations```
* View file and check if ok
* Run ```bin/console doctrine:migrations:migrate``` to execute migration
  
### Symfony 4.x
#### Migration Workflow
* For any database change (adding or modifying fields etc) follow these steps:
  * Run ```bin/console make:entity``` 
    * Can also manually make change(s) in Entity class file
  * Run ```bin/console make:migration``` - generates ```migrations/Versionxxx.php``` file
  * Run ```bin/console doctrine:migrations:migrate``` to execute migration
  * Can also run: 
    * ```bin/console doctrine:migrations:execute YYYYMMDDHHMMSS --down```
    * ```bin/console doctrine:migrations:execute YYYYMMDDHHMMSS --up```

* The ```make:migration``` command looks at the Entity file and the database.
If it sees differences between the two, it generates the SQL necessary to update the database

## Data Fixtures
### Symfony 3.x
* Use ```DoctrineFixturesBundle``` and ```nelmio/alice``` library
* See 
  * https://symfony.com/doc/master/bundles/DoctrineFixturesBundle/index.html
  * https://github.com/nelmio/alice
  * https://github.com/fzaninotto/Faker
```
composer require --dev doctrine/doctrine-fixtures-bundle
composer require --dev nelmio/alice:2.1.4
```
* Add file AppBundle/DataFixtures/ORM/LoadFixtures.php
* Execute load data fixtures command
```
bin/console doctrine:fixtures:load --append
```
### Fixtures with Alice
* Add ```AppBundle/DataFixtures/ORM/fixtures.yml``` to use Alice

### Custom Alice Faker Function
* In ```fixtures.yml``` and ```LoadFixtures.php``` add support for  
**_custom Faker formatter_** to customize Genus names
* In ```fixtures.yml``` change ```name: name<()>``` to ```name: genus<()>```

### Symfony 4.x
* [DoctrineFixturesBundle]( https://symfony.com/doc/current/bundles/DoctrineFixturesBundle/index.html)
* Install ```doctrine/doctrine-fixtures-bundle (DoctrineFixturesBundle)```
```
composer require orm-fixtures --dev --with-all-dependencies
```
* Generate fixtures class -  This will generate skeleton ```DataFixtures/xxxFixtures.php```
```
 bin/console make:fixtures
```
* Implement fixtures code in ```DataFixtures/xxxFixtures.php```
* Execute load data fixtures command
```
bin/console doctrine:fixtures:load           // drop all db rows
bin/console doctrine:fixtures:load --append  // append to db rows
```
#### Use Faker library for Seeding Data
[Faker is a PHP library that generates fake data for you](https://github.com/fzaninotto/Faker)
* Install Faker
```
composer require --dev fzaninotto/faker
```
* Optionally use [FakerMarkdownGenerator](https://github.com/DavidBadura/FakerMarkdownGenerator) to
create dummy Markdown data
```
composer require --dev davidbadura/faker-markdown-generator
```
* Use ```StofDoctrineExtensionsBundle``` to 
  * Auto create URL ```slug``` from titles (_Sluggable_)
  * Auto create ```create``` and ```updated``` timestamps on Entities (_Timestampable_)
* [StofDoctrineExtensionsBundle](https://github.com/stof/StofDoctrineExtensionsBundle)
```
composer require stof/doctrine-extensions-bundle
```

## Doctrine Usage
* Doctrine ```EntityManager``` is the _**Service**_ that saves to and queries a database
* Implement ```EntityManager``` methods in controllers to save/load data to/from database

### Persisting Data
* Use ```EntityManager->persist()``` and ```EntityManager->flush()``` methods

### Data Queries
* [Querying for Objects](https://symfony.com/doc/current/doctrine.html#doctrine-queries)
* Use Doctrine ```EntityRepository``` class / object
* ```EntityRepository``` class comes with _**built-in**_ methods to fetch objects
  * ```find()``` - find an entity by its primary key / identifier
  * ```findAll()``` -  find all entities in the repository
  * ```findOneBy()``` - find a single entity by a set of criteria
  * ```findBy``` - find entities by a set of criteria
  * ```findOneById()```, ```findOneByName()``` -  Dynamic method names to find a single entity based on a column value
* All of the above methods return an object of the given Entity type
* If these methods aren't sufficient, _**custom queries**_ can be written

### Custom Queries
* [How to Create custom Repository Classes](https://symfony.com/doc/current/doctrine/repository.html)
* Custom queries should be put in their own repository file _(Best Practice)_   
  * e.g. ```../Entity/<Entity_Name>Repository.php```
* _**Three ways to do custom queries**_
  * Use Doctrine Data Query Language (DQL)
  * Use Query Builder
  * Use Raw SQL

#### Doctrine Data Query Language (DQL)
* [Doctrine Query Language](https://www.doctrine-project.org/projects/doctrine-orm/en/2.6/reference/dql-doctrine-query-language.html)
* DQL is similar to SQL syntax but you work with classes instead of tables
* Use  ```EntityRepository->createQuery()``` method
```
class CategoryRepository extends EntityRepository
{
    $dql = 'SELECT cat FROM AppBundle\Entity\Category cat ORDER BY cat.name DESC ';
    $query = $this->getEntityManager()->createQuery($dql);

    // show SQL
    // var_dump($query->getSQL()); die();

    // returns array of category objects
    return $query->execute();  
}

```
#### Query Builder
* Use  ```EntityRepository->createQueryBuilder()``` method
```
class CategoryRepository extends EntityRepository {

  public function findAllOrdered() {
    $qb = $this->createQueryBuilder('cat')
      ->addOrderBy('cat.name', 'DESC');
    $query = $qb->getQuery();

    // show DQL
    // var_dump($query->getDQL()); die();

    // show SQL
    // var_dump($query->getSQL()); die();
    return $query->execute();
  }

}
```
* For _**Filtering**_ use ```andWhere()``` method
* To avoid ambiguity don't use ```orWhere()``` or ```where()``` methods
```
class CategoryRepository extends EntityRepository {

 public function search($term) {
    $qb =  $this->createQueryBuilder('cat')
      ->andWhere('cat.name LIKE :searchTerm OR cat.iconKey LIKE :searchTerm');
    $query = $qb->getQuery();
    $query->setParameter('searchTerm', '%'. $term . '%');

    // show SQL
    $sql = $query->getSQL();
    // var_dump($sql); die();

    // returns an array of category objects
    return $query->execute();
  }
}
```
* ```JOIN``` example
* Note that adding ```addSelect()``` may help in reducing number of queries involving a ```JOIN```
```
class CategoryRepository extends EntityRepository {

 public function searchAll($term) {
    // Search category, icon and fortune itself
    $qb =  $this->createQueryBuilder('cat')
      ->andWhere('cat.name LIKE :searchTerm 
          OR cat.iconKey LIKE :searchTerm
          OR fc.fortune LIKE :searchTerm'
      )
      ->innerJoin('cat.fortuneCookies', 'fc')
      ->addSelect('fc')
      ->setParameter('searchTerm', '%'. $term . '%');

    $query = $qb->getQuery();

    // show SQL
    $sql = $query->getSQL();
    // var_dump($sql); die();

    // returns an array of category objects
    return $query->execute();

  }
}
```
* Use ```select()``` to select specific fields
```
class FortuneCookieRepository extends EntityRepository
{

  public function countNumberPrintedForCategory(Category $category) {
    $qb = $this->createQueryBuilder('fc')
      ->andWhere('fc.category = :category')
      ->setParameter('category', $category)
      ->join('fc.category', 'cat')
      ->select(
        'SUM(fc.numberPrinted) as fortunesPrinted,
            AVG(fc.numberPrinted) fortunesAverage, cat.name'
        );

    $query = $qb->getQuery();

    $sql = $query->getSQL();

    // returns associate array
    return $query->getOneOrNullResult();
  }
}
```

#### Raw SQL
* See [Data Retrieval And Manipulation](https://www.doctrine-project.org/projects/doctrine-dbal/en/2.9/reference/data-retrieval-and-manipulation.html)
* Example
```
class FortuneCookieRepository extends EntityRepository
{
    public function countNumberPrintedForCategory(Category $category) {
        $conn = $this->getEntityManager()
            ->getConnection();

        $sql = '
            SELECT SUM(fc.numberPrinted) as fortunesPrinted, AVG(fc.numberPrinted) as fortunesAverage, cat.name
            FROM fortune_cookie fc
            INNER JOIN category cat ON cat.id = fc.category_id
            WHERE fc.category_id = :category
            ';
        $stmt = $conn->prepare($sql);
        $stmt->execute(array('category' => $category->getId()));

        // returns associative array
        return $stmt->fetch();
    }
}
```


### Doctrine Filters
* [Doctrine Filters](https://www.doctrine-project.org/projects/doctrine-orm/en/2.6/reference/filters.html)

### Pagination
* [KnpPaginatorBundle](https://github.com/KnpLabs/KnpPaginatorBundle)

## Doctrine Relationships
* [How to Work with Doctrine Associations / Relations](https://symfony.com/doc/current/doctrine/associations.html)
* Abstraction layer that deals with defining database table relationships
  * i.e How are the tables _**JOIN-ed**_
### Symfony 3.x
* Create skeleton ```GenusNote Entity``` - will eventually map to genus_note table  
database
```
bin/console doctrine:generate:entity AppBundle:GenusNote
```
* Add genus_note table to database
```
bin/console doctrine:migrations:diff
bin/console doctrine:migrations:migrate
```

* Update fixtures.yml file
* Add dummy data to genus_note table
```
bin/console doctrine:fixtures:load --append
```
### ManytoOne Relationships
* Analyze relationship between tables
  * Is the relationship **_ManytoOne_** or **_ManytoMany_** ?
* For genus and genus_note it's ManyToOne
* One genus can have MANY notes and many notes point to ONE genus
* Add genus property along with **_ManyToOne annotation_** in ```GenusNote``` class  
* In the end (after database is updated) this will have the effect of adding  
```genus_id``` and **_foreign key constraint_** in ```genus_note``` table
```
/**
   * @ORM\ManyToOne(targetEntity="AppBundle\Entity\Genus")
   */
  private $genus;
```
* Update database
```
bin/console doctrine:migrations:diff 
bin/console doctrine:migrations:migrate 
```

### Join Column Annotation
* By default we can save a genus note without a corresponding genus 
  * **_For integrity we should prevent this_**
* Add ```JoinColumn``` annotation to ```genus``` property in ```GenusNote```
```
@ORM\JoinColumn(nullable=false)
```
* Drop genus_note table
* Re-create genus_note table, update ```fixtures.yml``` to add ```genus_id```  
when creating a genus_note
* Load new set of genus notes each with a ```genus_id```
```
bin/console doctrine:fixtures:load --append
```
### OneToMany: Inverse Side of the Relation
* In ```GenusController:getNotesAction``` method we have a genus object but how do  
we get the related notes for the object ?
* Using SQL and given we have the genus object (and id) we would do this
```
select * from genus_note where genus_id = <genus id>;
```
* Let's do it though in a more 'elegant' way
* Implement some Doctrine "sugar"
* We would like to be able to do ```$genusNote->getGenus()``` to access a ```genus``` from  
a ```genus note``` object and ```$genus->getGenusNote()``` to acess notes from a ```genus```
* Add ```$notes``` property and ```OneToMany``` annotation to Genus class
* Add ```Genus``` constructor
```
public function __construct() {
    $this->notes = new ArrayCollection();
  }
```
* When you have a table relationship 
  * Figure out which entity/table should have the **_Foreign Key_** column 
  * Add the ```ManyToOne``` _**annotation**_ to the related property / table
    * This is the only side of the relationship that is _required_ 
    * It's called the **_"Owning"_** side
  * Mapping the other side - the ```OneToMany``` inverse side - is always _optional_
    * Add the ```OneToMany``` _**annotation**_ if ``JOIN`` queries will be needed

### Order By with a OneToMany
* Using ```$genus->getNotes()``` shortcut gives few query options but we can control 
the order of the notes returned
* In ```Genus``` class add ```@ORM\OrderBy({"createdAt" = "DESC"})``` annotation  
to ```$notes``` property

### Tricks with ArrayCollection
* In ```GenusController:showAction``` use ```ArrayCollection``` ```filter``` function  
to get notes < 3 months old
* Loading all objects though will incur a performance hit if hundreds/thousands  
millions of records exist
* Solution is to use a custom query - See below

### Querying on a Relationship
* Use ```EntityRepository``` ```createQueryBuilder``` method
* Implement custom query ```findAllRecentNotesForGenus``` in ```GenusNoteRepository```
```
class GenusNoteRepository extends EntityRepository
{
  /**
   * @param \AppBundle\Entity\Genus $genus
   * @return Genus array
   */
  public function findAllRecentNotesForGenus(Genus $genus) {
    return $this->createQueryBuilder('genus_note')
      ->andWhere('genus_note.genus = :genus')
      ->setParameter('genus', $genus)
      ->andWhere('genus_note.createdAt > :recentDate')
      ->setParameter('recentDate', new \DateTime('-3 months'))
      ->getQuery()
      ->execute();
  }
}

```

### Query across a JOIN
* Use ```EntityRepository``` ```createQueryBuilder``` method
* Implement custom query ```findAllPublishedOrderedByRecentlyActive``` in ```GenusRepository```
```
  /**
   * @return \AppBundle\Entity\Genus array
   */
  public function findAllPublishedOrderedByRecentlyActive() {
    return $this->createQueryBuilder('genus')
      ->andWhere('genus.isPublished = :isPublished')
      ->setParameter('isPublished', TRUE)
      ->leftJoin('genus.notes', 'genus_note')
      ->getQuery()
      ->execute();
  }
```
### Symfony 4.x
* Run ```bin/console make:entity``` to create new Entity / db table
* This new Entity will have a data relationship to a current Entity
* Add field (i.e. ```Foreign Key```) in new Entity to establish relation
* Choose ```relation``` as field type and follow prompts given by ```bin/console make:entity```
```
$ bin/console make:entity

 Class name of the entity to create or update (e.g. DeliciousPopsicle):
 > Comment

 Your entity already exists! So let's add some new fields!

 New property name (press <return> to stop adding fields):
 > article

 Field type (enter ? to see all types) [string]:
 > relation

 What class should this entity be related to?:
 > Article

What type of relationship is this?
 ------------ ---------------------------------------------------------------------- 
  Type         Description                                                           
 ------------ ---------------------------------------------------------------------- 
  ManyToOne    Each Comment relates to (has) one Article.                            
               Each Article can relate to (can have) many Comment objects            
                                                                                     
  OneToMany    Each Comment can relate to (can have) many Article objects.           
               Each Article relates to (has) one Comment                             
                                                                                     
  ManyToMany   Each Comment can relate to (can have) many Article objects.           
               Each Article can also relate to (can also have) many Comment objects  
                                                                                     
  OneToOne     Each Comment relates to (has) exactly one Article.                    
               Each Article also relates to (has) exactly one Comment.               
 ------------ ---------------------------------------------------------------------- 

 Relation type? [ManyToOne, OneToMany, ManyToMany, OneToOne]:
 > ManyToOne

...
```
* Run ```bin/console make:migration``` and ```bin/console doctrine:migrations:migrate```

## Forms
* References
  * [Forms](https://symfony.com/doc/current/forms.html)
  * [Form Types Reference](https://symfony.com/doc/current/reference/forms/types.html)
  * [How to Control the Rendering of a Form](https://symfony.com/doc/current/form/rendering.html#twig-template-function-reference)
  * [How to Customize Form Rendering](https://symfony.com/doc/current/form/form_customization.html)
  * [Twig Template Form Function and Variable Reference](https://symfony.com/doc/current/reference/forms/twig_reference.html)
* Forms are built by ```form.factory``` Service
* Add forms in ```src/AppBundle/Form```

### Form Theming
* If using Bootstrap add ```form_themes``` key to twig configuration in ```config.yml```
```
# Twig Configuration
twig:
...
    form_themes:
      - bootstrap_3_layout.html.twig
...
```
### Form Re-direction and Status Message
* Example
```
 // Controller code
 // Add message
 ...
 $this->addFlash('success', 'Genus ' . $genus->getName . ' created.');
 return $this->redirectToRoute('admin_genus_list');
 ...
 // base.html.twig
 // Display message
 ...
 {% for msg in app.session.flashBag.get('success') %}
    <div class="alert alert-success">
      {{ msg }}
    </div>
 {% endfor %}
 ...
```
### Form Date Field/Date Picker
* Some browsers (e.g. Safari) don't support HTML5 date field ```<input type="date" ...>```
* For best UI experience best to use JavaScript based date picker
* If using Bootstrap use [bootstrap-datepicker](https://bootstrap-datepicker.readthedocs.io/en/latest/)

### Form Validation
* References
  * [Validation](https://symfony.com/doc/current/validation.html)
  * [Validation Groups](https://symfony.com/doc/current/validation/groups.html)

#### Client side/HTML5 Validation
* By default Symfony will add ```required='required'``` to all form fields - this enables  
HTML5 validation at browser/client end
* It's normally desirable to disable client side form validation and perform it server  
side
* One option is to use Symfony bundle ```JsFormValidatorBundle``` - dumps your server-side  
rules into JavaScript
* Excerpt to disable client side validation - _one way to accomplish this_
```
...
->add('save', SubmitType::class, [
        'attr' => [
          'class' => 'btn btn-primary',
          'formnovalidate' => TRUE,
        ]
      ]);
...
```
#### Server Side Validation
* Validation isn't directly done in form code - instead validation is added to the  
class that is bound to the form
* When the form is submitted, it automatically reads the validation rules and uses them
* Validation rules are called _**Constraints**_
* Validation is added with _**Annotations**_

### Best Practice/Tips
* When form is directly bound to an _**Entity**_ class form handling is easy
* If needed form does not directly map to an _**Entity**_ class  
(perhaps it has a few extra fields or is a combination of fields from several _**Entities**_  
* Take these steps -
  * _**Don't**_ bind form to Entity class
  * Create a new class (inside ```src/AppBundle/Form directory```) i.e ```SomeClassModel```
  * Add all needed properties for the form in ```SomeClassModel```
  * Bind the class to your form and add all Validation rules like normal
   * After form submission, ```$form->getData()``` will return ```SomeClassModel``` object
   * Write code to extract Entity related data and write to database etc.

## Security
* References
  * [Security](https://symfony.com/doc/current/security.html)
  * [Security Configuration Reference ](https://symfony.com/doc/current/reference/configuration/security.html)
* Security has two big parts: _**Authentication**_ and _**Authorization**_


### Authentication 
* Authentication asks "Who are you?"
* Ways to authenticate
  * Login forms
  * Social Media Authentication
  * APIs

### Authorization
* Authorization is concerned with user permissions
* Deals with _User Roles_ and _Access Control_
  * Once a user is logged in, what pages and our web site resources can he/she use

### Symfony 3.x
* Security and authentication is configured in ```security.yml```
#### Create Authentication Facility - User Login
* Create User Entity class
```
class User implements UserInterface {
 ...
}
```
  * Add User properties / columns with ```@ORM``` annotation
  * Implement ```UserInterface``` methods
* Run ```bin/console doctrine:migrations:diff``` and ```bin/console doctrine:migrations:migrate```
to create user table in database
* Set up fixture to load dummy users
  * Run ```bin/console doctrine:fixtures:load``` to load users
* Create Login Form
* Configure security related parameters in ```app/config/security.yml```
* Configure how users will authenticate (i.e login)
  * Options
    * HTTP basic authentication ```http_basic```
    * Login form - ```form_login```
      * [How to Build a Traditional Login Form](https://symfony.com/doc/3.4/security/form_login_setup.html)
    * OAuth
    * Custom authentication provider (_**Guard**_ and others)
      * [How to Create a Custom Authentication System with Guard](https://symfony.com/doc/3.4/security/guard_authentication.html#building-a-login-form)
* Configure how users are loaded - _**User Provider**_
  * [Security User Providers](https://symfony.com/doc/current/security/user_provider.html)
  * Use Symfony user provider ```memory```, ```entity```, ```ldap```, ```chain```
  * Use custom _**User Provider**_
* Configure how user password is encoded
  * Symfony comes with built-in ```security.password_encode``` service that encoded passwords

### Symfony 4.x +
#### Create Authentication Facility - User Login
* Run ```composer require security``` to install SecurityBundle (Uses Flex!)
* Security settings are in ```config/packages/security.yaml```
* Create User Entity class using ```bin/console make:user```
* If needed, update User Entity class using ```bin/console make:entity```
* Run ```bin/console make:migration``` and ```bin/console doctrine:migrations:migrate```
to add ```user``` table to database
* Configure how users will authenticate (i.e login)
  * Options
    * HTTP basic authentication ```http_basic```
    * Login form - ```form_login```
      * [How to Build a Traditional Login Form](https://symfony.com/doc/current/security/form_login_setup.html)
      * Use ```bin/console make:auth``` command
    * OAuth
    * Custom authentication provider (_**Guard**_ and others)
      * [How to Create a Custom Authentication System with Guard](https://symfony.com/doc/current/security/guard_authentication.html#building-a-login-form)
* Configure how users are loaded - _**User Provider**_
  * [Security User Providers](https://symfony.com/doc/current/security/user_provider.html)
  * Use Symfony user provider ```memory```, ```entity```, ```ldap```, ```chain```
  * Use custom _**User Provider**_
* Configure how user password is encoded
  * Symfony comes with built-in ```security.password_encode``` service that encoded passwords

#### Authorization
* References
  * [Denying Access, Roles and other Authorization](https://symfony.com/doc/3.4/security.html#denying-access-roles-and-other-authorization)
  * [How Does the Security access_control Work?](https://symfony.com/doc/3.4/security/access_control.html)
  * [Use Voters to Check User Permissions](https://symfony.com/doc/3.4/security/voters.html)
* There's two main ways implement _**Authorization**_
  * Access Control
    * Use ```access_control``` key and Roles in ```security.yml```
  * Allow/deny access directly in _**Controllers**_
    * [How to Secure any Service or Method in your Application](https://symfony.com/doc/3.4/security/securing_services.html)
* Assign user _**Roles**_ to help implement authorization policy
  * [Hierarchical Roles](https://symfony.com/doc/3.4/security.html#hierarchical-roles)




### Tips
* [Show/Hide Password (JQuery)](https://codepen.io/Sohail05/pen/yOpeBm)

### FOSUserBundle
* This Bundle is useful for managing users as it provides
  * A User Entity
  * Login form, registration and reset password functionality
  * Routes and Controllers
* It _**does not**_ however handle security
  
## APIs

## Symfony Deep Dive
* [Create your own PHP Framework](https://symfony.com/doc/current/create_framework/index.html)
* [The HttpKernel Component](https://symfony.com/doc/current/components/http_kernel.html)
* The Symfony framework can be broken up into two main parts
  * _**The Request/Routing/Controller/Response and Event Listener**_
  * _**The Dependency Injection Container**_

### Request - Response
* The heart of what happens during the _Request - Response_ process in Symfony centers 
around the ```HttpKernel``` class
* Drupal, phpBB and other projects use ```HttpKernel``` class
* At a high level, here's what happens during this process
  * Symfony Boots
  * Triggers some events
  * Executes a controller
  * Dispatches other events
* See ```HttpKernel.php::handle()``` and ```handleRaw()``` for main flow
* Use ```$request->attributes->set()``` to add/alter Request info
  * This can be used to modify controller, add / modify parameters etc.

####  Event Listeners
* [Implementing Domain Events](https://culttt.com/2014/09/22/implementing-domain-events/)
* [Creating your own Domain Event Dispatcher](https://culttt.com/2014/11/03/creating-domain-event-dispatcher/)
* [Events and Event Listeners](https://symfony.com/doc/current/event_dispatcher.html)
* [The EventDispatcher Component](https://symfony.com/doc/current/components/event_dispatcher.html#introduction)

#### Sub Requests
* [Sub Requests](https://symfony.com/doc/2.7/components/http_kernel.html#sub-requests)
* [New in Symfony 2.4: The Request Stack](https://symfony.com/blog/new-in-symfony-2-4-the-request-stack)
* [Embedding Controllers](https://symfony.com/doc/current/templates.html#embedding-controllers)

### Dependency Injection Container
* [The DependencyInjection Component](https://symfony.com/doc/current/components/dependency_injection.html)