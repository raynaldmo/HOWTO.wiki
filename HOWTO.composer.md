# Composer
## References
* [Composer - A Dependency Manager for PHP](https://getcomposer.org/)
* [Composer - Git repo](https://github.com/composer/getcomposer.org)  
* [Composer cheatsheet](https://devhints.io/composer)
* [24 Tips for Using Composer Efficiently](https://blog.martinhujer.cz/17-tips-for-using-composer-efficiently/)

## Install Composer

```bash
# This command downloads the Composer installer script with curl, executes the
# installer script with php, and creates a composer.phar file in the current
# working directory. The composer.phar file is the Composer binary.
curl -sS https://getcomposer.org/installer | php

# rename composer binary
sudo mv composer.phar /usr/local/bin/composer

# make composer binary executable:
sudo chmod +x /usr/local/bin/composer

# add the /usr/local/bin directory to your environment PATH by
# appending this line to your ~/.bash_profile file:
PATH=/usr/local/bin:$PATH
```


```bash
# Start a new project
composer init
composer require vendor/package

# Update package(s) to newer version
# Modify composer.json with new version(s)
composer update # updates composer.lock file

# Install package globally
composer global require vendor/package

# Show globally installed packages
composer global show

```
## Composer PSR-4 Autoload
* [How Composer Autoloads PHP Files](https://jinoantony.com/blog/how-composer-autoloads-php-files)
* [PSR-4 Autoloading example with Composer](http://joequery.me/code/composer-psr4-example/)  

## Drupal Composer
### Version patterns
* Latest stable version that is greater than or equal to 1.0
  * Use ^1.0
* Always dev version (ignore stable versions)
  * Use 1.x-dev
* Exact version
  * Use 1.14 etc.

### Caret (^) vs Tilde (~)
* Tilde only allows the last specified number to change
* Caret follows semantic versioning, so everything after the
"major" version number can change
* Example 1
  * ~1.0 could go up to 1.99
  * ^1.0 could go up to 1.99
* Example 2
  * ~1.0.0 could go up to 1.0.99
  * ^1.0.0 could go up to 1.99.99 <==== Semantic versioning
* Example 3
  * ~8.3 won't go to 8.4.0
  * ^8.3 will go to 8.4.x, 8.5.x, etc. to 8.9xxx

Both operators tell Composer 'use at least this version or higher', but the ~ says "stay within the same minor release (8.3.x)", while the ^ says "stay within the same major release (all releases up to, but not including, 9.0.0)".

* For Drupal modules use Caret when specifying versions

### Adding a new module
```bash 
# Download and add version 1.0 or whatever is the latest release in 
# the 8.x-1.x release series 
# (including alpha/beta releases, if there hasn't been a stable release yet)
composer require drupal/modulename:^1.0

# Download and add specific version
composer require drupal/modulename:1.0

# Download and add at specific Git commit
composer require "drupal/modulename:dev-1.x#dfa710e"

# Download and install dev version
composer require "drupal/modulename:1.x-dev"

# Download and install latest in 1.0 series but not
# version 1.17
composer require "drupal/modulename:^1.0 != 1.17"

```
### Updating modules

```bash
# See what modules need updating.
composer outdated

# Update those modules specifically
composer update drupal/modulename --with-dependencies.
```

### Removing modules

```bash
# Un-install module first
drush pmu -y modulename

# Remove module and module dependencies from composer.json composer.lock and filesystem
composer remove drupal/modulename
```

### Regenerate lock file

```bash
# Validate composer.json file
composer validate

# After updating a module with composer update drupal/modulename --with-dependencies
composer update nothing OR
composer update --lock

```
### Development dependencies

```bash
# Use --dev flag. Module will be put in require-dev section
composer require --dev drupal/modulename

# When deploying code to production use --no-dev flag
composer install --no-dev

```

### Patching modules

```bash
Use composer-patches project

```

### References
[Drupal Composer](http://drupal-composer.org/)  
[Using Composer](https://www.drupal.org/docs/develop/using-composer)  
[Tips for Managing Drupal 8 projects with Composer](https://www.jeffgeerling.com/blog/2017/tips-managing-drupal-8-projects-composer)  
[Composer and Drupal are still strange bedfellows](https://www.jeffgeerling.com/blog/2017/composer-and-drupal-are-still-strange-bedfellows)  
[Drupal 8 Composer Best Practices](https://www.lullabot.com/articles/drupal-8-composer-best-practices?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_325_02_08_2018)  
[Drupal 8 Composer and Configuration Management](https://www.ostraining.com/class/composer/)  
[Using Composer to debug issues updating Drupal core](https://previousnext.com.au/blog/using-composer-debug-issues-updating-drupal-core?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20170817)  
[THE SPECIAL CASE OF THE “DEV” STABILITY FLAG: FUNTIMES WITH COMPOSER!](https://blog.kalamuna.com/news/special-case-dev-stability-flag-funtimes-composer?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20171104)  
[DRUPAL COMPOSER RECIPES](https://www.amazeelabs.com/en/drupal-composer-recipes)  
[Updating drupal/core with Composer - but Drupal core doesn't update](https://www.jeffgeerling.com/blog/2018/updating-drupalcore-composer-drupal-core-doesnt-update?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_332_03_29_2018)  
[USING `COMPOSER OUTDATED` TO MANAGE DRUPAL DEPENDENCIES](https://chromatichq.com/blog/using-composer-outdated-manage-drupal-dependencies?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_332_03_29_2018)  
[Composer Tutorial](https://github.com/david-hernandez/composer-tutorial)