
## Docker
* [Docker | Main Site](https://www.docker.com/)
* [Docker Overview](https://docs.docker.com/get-started/overview/)
* [Docker Docs](https://docs.docker.com/)
* [Docker Reference](https://docs.docker.com/reference/)
* [Docker Compose](https://docs.docker.com/compose/)
* [Get started with Docker for Mac](https://docker-docs.netlify.app/docker-for-mac/)
* [Getting Started with Docker Desktop](https://www.docker.com/blog/getting-started-with-docker-desktop/)
* [Docker Desktop for Mac](https://hub.docker.com/editions/community/docker-ce-desktop-mac)
* [Docker Hub](https://hub.docker.com/)
* [The Ultimate Docker Cheat Sheet](https://dockerlabs.collabnix.com/docker/cheatsheet/)
* [Restart Docker from command line](https://forums.docker.com/t/restart-docker-from-command-line/9420/6)
  * ```$ killall Docker && open /Applications/Docker.app```

## Docker Courses
* [Video | Getting Started with Docker](https://www.youtube.com/watch?v=gAGEar5HQoU)
* [Docker and PHP Complete Tutorial](https://github.com/GaryClarke/docker-php)
* [Docker for PHP Developers](https://leanpub.com/docker-for-php-developers)

## DDEV
* [DDEV](https://ddev.com)
* [DDEV Docs](https://ddev.readthedocs.io/en/latest/)
* [DDEV Drupal Multisite](https://github.com/drud/ddev-contrib/tree/master/recipes/drupal8-multisite)
* [Sharing your DDEV-Local site via a public URL using "ddev share" and ngrok](https://www.drupaleasy.com/blogs/ultimike/2019/06/sharing-your-ddev-local-site-public-url-using-ddev-share-and-ngrok)

### Docker Installation
* [Docker Installation](https://ddev.readthedocs.io/en/stable/users/install/docker-installation/)
* Use Colima - _**NOTE:**_ When your computer restarts, run ```colima start```

### DDEV Installation
* Homebrew - macOS/Linux
* For macOS (both amd64 and arm64) and Linux users, we recommend installing and upgrading via Homebrew (macOS)  
 or Homebrew on Linux (Linux)
```
brew install drud/ddev/ddev
```
* If you would like more frequent "edge" releases then use brew install drud/ddev-edge/ddev instead.
* As a one-time initialization, ```run mkcert -install```
* Later, to upgrade to a newer version of DDEV-Local, run:
```
ddev poweroff && brew upgrade drud/ddev/ddev
```
* Update to a specific version
```
# If previous version was installed by Homebrew
brew unlink ddev

# Install specific version
curl -fsSL https://ddev.com/install.sh | bash -s v1.24.1
```
## Tips
* Update / Change database
```
ddev debug migrate-database mariadb:10.4
````
## PhpStorm
* [Getting Started](https://www.jetbrains.com/phpstorm/documentation/)
* [Documentation | Getting Started](https://www.jetbrains.com/help/phpstorm/getting-started.html)
* [Learn PhpStorm with PhpStorm Workshop project](https://blog.jetbrains.com/phpstorm/2017/06/learn-phpstorm-with-phpstorm-workshop-project/)
  * [PhpStorm Workshop](https://www.youtube.com/watch?v=pnfABa6uemM)
  * [PhpStorm Workshop GitHub Repo](https://github.com/JetBrains/phpstorm-workshop)
* [Drupalize.me | PhpStorm](https://drupalize.me/topic/phpstorm)
* [PhpStorm Plugins](https://plugins.jetbrains.com/phpstorm)

### PhpStorm Drupal & DDEV Setup
* [Drupal | Configuring PHPStorm](https://www.drupal.org/docs/develop/development-tools/editors-and-ides/configuring-phpstorm)
* [DDEV | PhpStorm Setup](https://ddev.readthedocs.io/en/latest/users/install/phpstorm/)
* [DDEV | Step Debugging with Xdebug](https://ddev.readthedocs.io/en/latest/users/debugging-profiling/step-debugging/)
* [Video | Debugging Code in No Time with DDEV-Local, PhpStorm, and Xdebug](https://youtu.be/tvqwkymg6fE)
* [Running and debugging PHPUnit tests in PHPStorm with DDEV and xdebug](https://www.previousnext.com.au/blog/running-and-debugging-phpunit-tests-phpstorm-ddev-and-xdebug)
* [ Debug any of Drupal's PHPUnit tests in PhpStorm with a DDEV-Local Environment](https://drupalize.me/blog/debug-any-drupals-phpunit-tests-phpstorm-ddev-local-environment)

#### Debugging Notes
* In ```settings.local.php```, check that Internal Page Cache and Dynamic Page Cache is disabled, otherwise  
breakpoints won't be hit
```
...
$settings['cache']['bins']['page'] = 'cache.backend.null';
$settings['cache']['bins']['dynamic_page_cache'] = 'cache.backend.null';
...
```
* Enable Xdebug for the project
```
<top-level-project-directory>$ ddev xdebug on
```
* Turn off Xdebug when not debugging
```
<top-level-project-directory>$ ddev xdebug status; ddev xdebug off
```
## VSCode Drupal Setup
* For Overview, see [Configuring Visual Studio Code](https://www.drupal.org/docs/develop/development-tools/configuring-visual-studio-code)

### Coding Standards
* [Drupalize.me | Drupal Coding Standards](https://drupalize.me/blog/201708/new-free-series-coding-standards)
* [Code Sniffer and Coding Standards](https://www.drupal.org/node/1419980)
* See [Drupal Coder](https://github.com/drupalprojects/coder)  and
[Referenced sniff "Slevomat Coding Standard" does not exist](https://gorannikolovski.com/blog/referenced-sniff-slevomat-coding-standard-does-not-exist)
* Install phpcs extension [phpcs](https://marketplace.visualstudio.com/items?itemName=shevaua.phpcs&ssr=false#review-details)
  * Follow instructions on configuring the extension
* Install coder locally into project
```
ddev composer require --dev dealerdirect/phpcodesniffer-composer-installer
ddev composer require --dev drupal/coder
```
* Install phpcs locally into project
```
ddev composer require --dev squizlabs/php_codesniffer
```
* Also see [Configure Visual Studio Code for Drupal Development](https://medium.com/@saptashwa04/configure-visual-studio-code-for-drupal-development-8183b5bbe794), but instructions appear to be outdated

* Run phpcs and phpcb from project web container
```
# ssh into project web container
<top-level-project-directory>$ ddev ssh

# Check installed coding standards
/var/www/html$ phpcs -i
The installed coding standards are MySource, PEAR, PSR1, PSR2, PSR12, Squiz, Zend, Drupal, DrupalPractice, VariableAnalysis and SlevomatCodingStandard

# Check files in web/modules/custom for Drupal coding standards
/var/www/html$ phpcs -p --colors --standard=Drupal,DrupalPractice --extensions=php,module,install web/modules/custom/

# Fix files in web/modules/custom to comply with Drupal coding standards
/var/www/html$ phpcbf -p --colors --standard=Drupal,DrupalPractice --extensions=php,module,install web/modules/custom/

```

### Debugging
* Enable Xdebug for the project
```
<top-level-project-directory>$ ddev xdebug on
```
* Turn off Xdebug when not debugging
```
<top-level-project-directory>$ ddev xdebug status; ddev xdebug off
```

* From VSCode Click on the **Run and Debug Icon** (on left panel)
* Click the **"Listen for XDebug"** dropdown menu and then click on “Add configuration”
* This will open up the ```launch.json``` file which we are going to edit
* Remove the existing content in the file and paste in the following code.
```
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Listen for XDebug",
      "type": "php",
      "request": "launch",
      "port": 9003,
      "pathMappings": {
        "/var/www/html": "${workspaceRoot}"
      },
      "xdebugSettings": {
        "show_hidden": 1
      }
    }
  ]
}
```
* Configure ```.ddev/docker-compose.xdebug.yaml``` as below - _**Not sure this is needed ?**_
```
version: "3.6"
services:
    web:
        extra_hosts:
            - "host.docker.internal:192.168.65.2"
```

* Set breakpoint at codepoint
* Click **"Listen for XDebug"** green arrow at top VSCode bar - bottom VSCode bar should turn from blue to orange
* Also See [PHP Step Debugging](https://ddev.readthedocs.io/en/stable/users/step-debugging/)

## VSCode WordPress Setup
_**TBD**_