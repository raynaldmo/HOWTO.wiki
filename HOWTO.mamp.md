### Virtual host set up
http://foundationphp.com/tutorials/vhosts_mamp.php

### MYSQL administration
http://www.tecmint.com/mysqladmin-commands-for-database-administration-in-linux/

### MAMP/MAMP PRO Welcome page & phpinfo
http://localhost/MAMP  
http://localhost:8888/MAMP/?language=English

### phpMyAdmin
http://localhost/phpMyAdmin  
http://localhost:8888/phpMyAdmin

### php.ini
* php.ini file is in two places:
  * /Applications/MAMP/conf/php7.0.0/php.ini
  * /Applications/MAMP/bin/php/php7.0.0/conf/php.ini
    * It appears xdebug extension should be enabled in above file for it to be loaded
```bash
[xdebug]
zend_extension="/Applications/MAMP/bin/php/php7.0.0/lib/php/extensions/no-debug-non-zts-20151012/xdebug.so"
```

```bash
# sample .bash_profile
export PATH=".:~/bin:~/.composer/vendor/bin:/Applications/MAMP/bin/php/php7.0.0/bin:/Applications/MAMP/Library/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
EDITOR=/usr/bin/vim
alias vi='/usr/bin/vim'
alias ll='ls -l'
alias drush6='~/drush6/vendor/bin/drush'
alias drush7='~/drush7/vendor/bin/drush'
alias drush8='~/drush8/vendor/bin/drush'

# Drupal console
source "$HOME/.console/console.rc" 2>/dev/null

# Symfony console
alias console='/Applications/MAMP/bin/php/php5.6.10/bin/php /Users/raynald/PhpStormProjects/symfony2/app/console'

```