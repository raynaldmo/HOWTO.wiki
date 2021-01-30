# Drupal DevOps

## DDEV-Local
[DDEV-Local](https://ddev.readthedocs.io/en/latest/)

## Drupal Composer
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
## Drupal Console
* [Drupal Console Documentation](https://hechoendrupal.gitbooks.io/drupal-console/content/en/index.html)  
* [Learning Drupal 8 using Drupal Console](https://drupalize.me/blog/201507/learning-drupal-8-boilerplate-code)  
* [Introduction to Drush and Drupal Console](https://pantheon.io/introduction-drush-and-drupal-console)  
* [Drupal Console Cheat Sheet](http://drupalconsole.com/cheatsheet/)  
* [The DrupalConsole Launcher is a stand-alone full CLI application](https://drupalconsole.com/articles/drupalconsole-launcher-a-stand-alone-full-cli-application)

- Use composer to install
- Go to https://packagist.org/packages/drupal/console to see drupal console information and versions
- Click on the version you want to see version specific information
``` bash
# command line tools/packages like drupal console should be installed with global keyword
# composer global show
# composer global require | install | update <package:version>
Raynalds-iMac:~ raynald$ pwd
/Users/raynald

# globally installed packages are stored in ~/.composer
Raynalds-iMac:~ raynald$ ls .composer/
cacert.pem	cache		composer.json	composer.lock	keys.dev.pub	keys.tags.pub	vendor

Raynalds-iMac:~ raynald$ type composer
composer is aliased to `php /usr/local/bin/composer.phar'
```
* THESE INSTRUCTIONS ARE OBSOLETE - Use [Getting the project](https://hechoendrupal.gitbooks.io/drupal-console/content/en/getting/project.html) for installation instructions

```bash
# show drupal console version
# output below shows it's not installed
Raynalds-iMac:~ raynald$ composer global show
Changed current directory to /Users/raynald/.composer

Raynalds-iMac:~ raynald$ composer global show drupal/console
Changed current directory to /Users/raynald/.composer

  [InvalidArgumentException]
  Package drupal/console not found


show [--all] [-i|--installed] [-p|--platform] [-a|--available] [-s|--self] [-N|--name-only] [-P|--path] [-t|--tree] [--] [<package>] [<version>]
```
```bash
# install drupal console
Raynalds-iMac:~ raynald$ composer global require drupal/console:0.11.3
Changed current directory to /Users/raynald/.composer
./composer.json has been updated
Loading composer repositories with package information
Updating dependencies (including require-dev)
  - Installing composer/installers (v1.0.25)
    Loading from cache
...
  - Installing alchemy/zippy (0.3.5)
    Loading from cache

  - Installing drupal/console (0.11.3)
    Loading from cache
...
```
```bash
# show drupal console version
Raynalds-iMac:~ raynald$ composer global show drupal/console
Changed current directory to /Users/raynald/.composer
name     : drupal/console
descrip. : The Drupal Console is a CLI tool to generate boilerplate code, interact and debug Drupal 8.
keywords : console, development, drupal, symfony
versions : * 0.11.3
type     : project
license  : GPL-2.0+
source   : [git] https://github.com/hechoendrupal/DrupalConsole.git e0912b0f52455542d18d39f12387f297ec0f6cac
dist     : [zip] https://api.github.com/repos/hechoendrupal/DrupalConsole/zipball/e0912b0f52455542d18d39f12387f297ec0f6cac e0912b0f52455542d18d39f12387f297ec0f6cac
names    : drupal/console
...
```
```bash
# drupal console usage
# switch to top level directory where drupal is installed
Raynalds-iMac:~ raynald$ cd /Users/raynald/PhpStormProjects/drupal8-example/
Raynalds-iMac:drupal8-example raynald$ pwd
/Users/raynald/PhpStormProjects/drupal8-example

# show drupal console usage
Raynalds-iMac:drupal8-example raynald$ drupal

Drupal Console (0.11.3) | Supports Drupal (8.0.x) | Current Drupal (8.0.6)
==========================================================================

Copy configuration files to user home directory.

   drupal init --override

Download, install and serve Drupal 8

   drupal chain --file=~/.console/chain/quick-start.yml

Create a new Drupal project

   drupal site:new drupal8.dev 8.0.x

Install a Drupal project

   drupal site:install

Lists all available commands

   drupal list

Update project to the latest version.
-------------------------------------

   drupal self-update
```
### Bug (5/25/17)
See [https://github.com/hechoendrupal/drupal-console/issues/3308](https://github.com/hechoendrupal/drupal-console/issues/3308)  

```bash
# temporary workaround
cd ~
mkdir Git-Repos
cd Git-Repos
git clone https://github.com/hechoendrupal/drupal-console-launcher.git
cd drupal-console-launcher
composer install
sudo rm -f /usr/local/bin/drupal
sudo ln -s /var/aegir/Git-Repos/drupal-console-launcher/bin/drupal /usr/local/bin/drupal
cd to <drupal_root>
drupal list
```
## Drush
* [Drush - GitHub](https://github.com/drush-ops/drush)  
* [Drush  - GitHub/releases](https://github.com/drush-ops/drush/releases)  
* [Drush aliases](https://github.com/drush-ops/drush/blob/master/examples/example.aliases.drushrc.php)  
* [Switching Drush Versions](https://www.lullabot.com/articles/switching-drush-versions)
* [Debugging Drush commands with Xdebug and PHPStorm](https://www.lullabot.com/articles/debugging-drush-commands-with-xdebug-and-phpstorm)  

### Switching Drush Versions
Drush is great! I can’t manage Drupal without it. But now that Drupal 8 is nearing release I’ve run into a big problem. Drupal 8 requires the bleeding edge version of Drush, but that version of Drush won’t work with older Drupal sites. In particular, I was running into problems trying to switch between a Drupal 6 site and the Drupal 8 site I’m trying to migrate it into. Drupal 6 works with nothing later than Drush version 5, but Drupal 8 requires a minimum of Drush version 8! And in the meantime I’m still working on several Drupal 7 sites which have Drush scripts that only work with Drush version 6 or 7. What I needed was an easy way to switch versions of Drush for the task at hand.

I combed the web for instructions on how to switch Drush versions on a Mac and didn’t find what I needed. But I did find several articles that had parts of the answer. So I stitched things together and came up with the following system based on Composer.

1) Install Composer  
Composer is the recommended method of installing Drush these days, certainly for the bleeding edge version. I’ll need composer to work with Drupal 8, so this makes sense anyway. It’s pretty easy to install following the instructions at https://getcomposer.org/doc/00-intro.md#globally.

I previously had Drush installed with homebrew and wanted to get rid of that installation, so I had to do this:

brew remove --force drush

Then I installed a default version of Drush, Drush version 7, globally:

composer global require drush/drush:7.*

2) Pick a Location  
I decided to go whole hog and create a way to switch between every version I might need, Drush 5, 6, 7, or 8, by creating directories for each of these. I could do this anywhere, but the most logical place seemed to be in my user directory.

3) Install Drush 8  
mkdir ~/drush8  
cd ~/drush8  
composer require drush/drush:dev-master

4) Install Drush 7  
mkdir ~/drush7  
cd ~/drush7  
composer require "drush/drush:7.*"  

5) Install Drush 6  
mkdir ~/drush6  
cd ~/drush6  
composer require "drush/drush:6.*"  

6) Install Drush 5
cd ~  
wget "https:// github. com/drush-ops/drush/archive/5.10.0.zip"  
unzip 5.10.0.zip  
sudo mv drush-5.10.0 drush5  

7) Alias The Directories  
To make them switchable I created an alias for each. In bash_profile I added the following:

`alias drush5='~/drush5/drush'  `  
`alias drush6='~/drush6/vendor/bin/drush'  `  
`alias drush7='~/drush7/vendor/bin/drush'  `  
`alias drush8='~/drush8/vendor/bin/drush'  `  

Since I installed Drush version 7 globally, anytime I type “drush” without a version modifier, it will default to using Drush 7. Because of that I could have skipped the installation of the Drush7 version above, but I decided I liked the idea of having both a global default (that I might change later) and a definite way to invoke version 7 that will work without knowing or caring what the global default is.

8) Test The Aliases  
To test the finished system, I made sure the aliases work as designed. I opened a new terminal window (so it picks up the changes in the bash profile) and typed:

```bash
drush5 --version  
drush6 --version  
drush7 --version  
drush8 --version  
```

From this point on any time I need to run a drush script that uses a particular version of drush I just need to use my new aliases to do so:

```bash
drush5 status  
drush6 cc all  
drush7 sql-sync 
``` 

The following articles provided fodder for this solution:
* http://www.triquanta.nl/blog/automatically-switch-drush-versions-project  
* http://www.jpstacey.info/blog/2014-04-07/switching-between-drush-major-versions  
* http://docs.drush.org/en/master/install/  

### Import and Export Drupal site database
``` bash
Raynalds-iMac:drupal6-devel raynald$ pwd
/Users/raynald/PhpStormProjects/drupal6-devel

Raynalds-iMac:drupal6-devel raynald$ drush sql-dump --gzip --result-file=Development/backups/drupal6-devel.sql
    Database dump saved to Development/backups/drupal6-devel.sql.gz                                                                                   [success]

Raynalds-iMac:drupal6-devel raynald$ ll -h Development/backups/drupal6-devel.sql*
-rw-r--r--  1 raynald  staff   348K Jun 26 20:20 Development/backups/drupal6-devel.sql.gz

```
#### Import

``` bash
# run all commands from site's Drupal root directory
Raynald-Mompoints-MacBook-Pro:drupal6-devel Raynald$ pwd
/Users/Raynald/PhpstormProjects/drupal6-devel

# drop existing database
Raynald-Mompoints-MacBook-Pro:drupal6-devel Raynald$ drush sql-drop
Do you really want to drop all tables in the database drupal6-devel? (y/n): y

# create new database
Raynald-Mompoints-MacBook-Pro:drupal6-devel Raynald$ drush sql-create
Creating database drupal6-devel. Any possible existing database will be dropped!
Do you really want to continue? (y/n): y

# unzip database file
Raynald-Mompoints-MacBook-Pro:drupal6-devel Raynald$ gzip -d -k Development/backups/drupal6-devel.sql.gz

# import database
Raynald-Mompoints-MacBook-Pro:drupal6-devel Raynald$ drush sqlc < Development/backups/drupal6-devel.sql

```

####  Export / Archive
``` bash
drush ard --destination=Development/backups/drupal6-example-backup.tar --tar-options="--exclude=.git"
Archive saved to /Users/raynald/PhpStormProjects/drupal6-example/Development/backups/drupal6-example-backup.tar

#### Restore archive
drush archive-restore Development/backups/drupal6-example-backup.tar --destination="/var/www/d6-robots.example.com/public_html" --overwrite --db-url=mysql://root:root@127.0.0.1/d6-robots.example.com
```

## Drupal Git
* [Drupal.org - Getting Involved Guide](https://www.drupal.org/getting-involved-guide)  
* [Getting started with Git on Drupal.ort](https://www.drupal.org/node/1013552)  
* [Patches](https://www.drupal.org/patch)  
* [Making a Drupal patch with Git](https://www.drupal.org/node/707484)  
* [Git Best Practices: Upgrading the Patch Process](https://www.lullabot.com/articles/git-best-practices-upgrading-the-patch-process)  
* [Advanced patch contributor guide](https://www.drupal.org/node/1054616)  
* [Applying and Creating Patches with Git](https://drupalize.me/videos/applying-and-creating-patches-git?p=1173)  
* [Dorgflow: a tool to automate your drupal.org patch workflow](http://www.noreiko.com/blog/dorgflow-tool-automate-your-drupalorg-patch-workflow)  
* [Maintaining contrib modules using drush qd and PHPStorm](https://www.achieveinternet.com/enterprise-drupal-blogs/maintaining-contrib-modules-using-drush-qd-and-phpstorm)

## Drupal Security 
* https://www.drupal.org/security/secure-configuration  
* http://resources.infosecinstitute.com/15-security-modules-for-drupal-to-make-website-secure  
* https://www.drupal.org/node/244924
