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

