# Resources
* [Where to Learn WordPress Theme Development](https://css-tricks.com/where-to-learn-wordpress-theme-development/)
* [WordPress Developer Resources ](https://developer.wordpress.org/)
* [Improving WordPress Code With Modern PHP](https://www.smashingmagazine.com/2019/02/wordpress-modern-php/)
* [How not to be depressed when working with WordPress](https://devops-life.com/blog/2019/04/10/state-of-wordpress-in-2019/)
* [Tools for modern WordPress development](https://roots.io/)
* [Timber - Twig for WordPress](https://wordpress.org/plugins/timber-library/#description)
* [WPShout - WordPress Development](https://wpshout.com/)
* [WPShout - Become a Freelance WordPress Developer](https://wpshout.com/freelance-wordpress-developer/)
* [WPShout - Learning WordPress Development](https://wpshout.com/why-learning-wordpress-development-is-hard/)
* [How to Use Git for WordPress Development](https://premium.wpmudev.org/blog/git-for-wordpress-development/)
* [Keeping WordPress Under Version Control with Git](https://stevegrunwell.com/blog/keeping-wordpress-under-version-control-with-git/)
* [No More Cowboy Coding: Improving Your WordPress Workflow](https://premium.wpmudev.org/blog/improve-wordpress-development-workflow-local-server/#)
* [WP MVC - An MVC Framework for WordPress](http://wpmvc.org/)
* [CodeKit - Dozens of modern web development tools in one easy-to-use app.](https://codekitapp.com/)
* [WordPress Stack Exchange](https://wordpress.stackexchange.com/)
* [WordPress Codex](https://codex.wordpress.org/)
# WordPress Development Course List
* [OSTraining WordPress Theme Courses](https://www.ostraining.com/wordpress-classes/themes/)
* [OSTraining WordPress Development Classes](https://www.ostraining.com/wordpress-classes/plugin-development/)
* [Become a WordPress Advanced Developer](https://www.lynda.com/learning-paths/Web/become-an-advanced-wordpress-developer)
* [WordPress Development Quick Start Guide](https://www.packtpub.com/application-development/wordpress-development-quick-start-guide)
* [WordPress Web Application Development](https://www.packtpub.com/application-development/wordpress-web-application-development-third-edition)
* [Lynda.com - WordPress Building Themes from Scratch Using Underscores](https://www.lynda.com/WordPress-tutorials/Welcome/491704/582699-4.html)  
* [JavaScript for WordPress](https://frontendmasters.com/courses/javascript-wordpress/)


# Development Environment
## Local By Flywheel
###  Database
* Connect to database
```
mysql -h <remote host> -P <remote port> -u root -p
mysql -h 192.168.95.100 -P 4006 -u root -p
```
### Debugging
* [How to Debug with PhpStorm and Local by Flywheel](https://www.hardworkingnerd.com/how-to-debug-with-phpstorm-and-local-by-flywheel/)

# WordPress Development
## Resources
* [Codex - Developer Documentation](https://codex.wordpress.org/Developer_Documentation)
* [Codex - WordPress APIs](https://codex.wordpress.org/WordPress_API%27s)
* [Developer Resources](https://developer.wordpress.org/)
* [https://wordpress.stackexchange.com/questions/71406/is-there-a-flowchart-for-wordpress-loading-sequence](https://wordpress.stackexchange.com/questions/71406/is-there-a-flowchart-for-wordpress-loading-sequence)
* [WordPress Internals: Loading Sequence](https://www.mikeinmonospace.com/wordpress-internals-loading-sequence/)

# WordPress Theme Development
## Resources
* [Theme Handbook](https://developer.wordpress.org/themes/)
* [Template Tags](https://developer.wordpress.org/themes/references/list-of-template-tags/)
* [Designing Themes for Public Release](https://codex.wordpress.org/Designing_Themes_for_Public_Release)
* [What Template Am I Using - Plugin](https://wordpress.org/plugins/what-template-am-i-using/)
* [underscores - Starter Theme](https://underscores.me/)
* [VISUALIZE THE WORDPRESS TEMPLATE HIERARCHY](https://wphierarchy.com/)

# WordPress Plugin Development
## Resources
* [Plugin Handbook](https://developer.wordpress.org/plugins/)
* [Codex - Plugin API/Action Reference](https://codex.wordpress.org/Plugin_API/Action_Reference)
* [Codex - Plugin API/Filter Reference](https://codex.wordpress.org/Plugin_API/Filter_Reference)
* [Developer Resources - Code Reference](https://developer.wordpress.org/reference/)
### Action and Filter Hooks
_TBD_

### Plugin Activation and Deactivation
#### Registration Hooks
* ```register_activation_hook()``` - runs when plugin is activated
* ```register_deactivation_hook()``` - runs when plugin is deactivated
* ```register_uninstall_hook()``` - runs when plugin is uninstalled
* Never echo/print anything for any of these above three hooks
* ```register_activation_hook()``` 
  * must be called from within the main plugin file
  * must not be registered from within another hook (e.g., "plugins_loaded" or "init")
  because such hooks are called before the plugin is activated
* If the activation callback function is located in any file other than the main plugin file, 
include the file before registering with the activation hook
```
include_once dirname( __FILE__ ) . '/includes/activation.php';
register_activation_hook( __FILE__, 'myplugin_activation_function' );
```
* If building a plugin for WP Multisite, it's better to use the ```admin_init``` hook
  * See https://core.trac.wordpress.org/ticket/14170#comment:68)

### Pluggable Functions
[Codex - Pluggable Functions](https://codex.wordpress.org/Pluggable_Functions)
* _**Pluggable Functions**_ let you override certain core functions via plugins
* These functions are located in ```wp-includes/pluggable.php```
* WordPress loads the built-in functions only if they are undefined after all plugins have been loaded
* Pluggable Functions are no longer being added to WordPress core
* All new functions instead should use filters on their output to allow for similar overriding of their functionality


# Bluehost DevOps
## Resources
* [cPanel Documentation](https://documentation.cpanel.net/)
* [cPanel Git Version Control](https://documentation.cpanel.net/display/72Docs/Git+Version+Control)
* [cPanel Directory Privacy](https://documentation.cpanel.net/display/84Docs/Directory+Privacy#)
* [cPanel Guide to Git](https://documentation.cpanel.net/display/CKB/Guide+to+Git)

## SSH access
* From local machine
  * Attempt to ssh into server
```
ssh -p 2222 user_namer@server_ip_address
[enter my.bluehost.com account password]
```
* If not authorized, contact Bluehost tech support to enable access - via chat
* Check that ssh works

### Enable password-less SSH access
* From local machine
  * Generate SSH keys
    * See [SSH Essentials: Working with SSH Servers, Clients, and Keys](https://www.digitalocean.com/community/tutorials/ssh-essentials-working-with-ssh-servers-clients-and-keys)
* Login to my.bluehost.com
* Navigate to Advanced -> SSH
  * Click "Manage SSH Keys"
  * Click "Import Key"
  * Paste in public key
  * Click "Import"
* Password-less SSH access should now be enabled

## Site Sync / Backup Solutions
### References
* [Syncing WordPress Database Changes Between Environments](https://deliciousbrains.com/syncing-wordpress-database-changes-merging/)
* [WPMerge](https://wpmerge.io/)

### Tools -> Export / Import
* Exports / Imports site content only using XML file
* Doesn't handle
  * Source files (core, theme, plugin)
  * Media files
  * Full database

### WP Migrate DB
* Exports site's database only
* Use PhpMyAdmin or mysql to import database _(yuck!)_
* Doesn't handle
  * Source files (core, theme, plugin)
  * Media files

### WP Migrate DB Pro $200 _**yikes!**_
* Exports / Imports 
  * Full database
  * Media files
  * Theme and plugin files (optional)
* Doesn't handle core files

### All-in-One WP Migration
* Exports
  * Source files (core, theme, plugin)
  * Full database
  * Media files
* Exports backup on local machine
  * Generated proprietary ```.wpress``` file

### All-in-One WP Migration Pro

### BackWPup
* Exports
  * Source files (core, theme, plugin)
  * Full database
  * Media files
  * Content
* Exports backup on site directory on server ```../wp-content/uploads/```
  * Generate ```.zip``` file
  * Was able to import ```.zip``` file into Local by Flywheel and launch local site

### BackWPup Pro - $84
* Handles import

## WP-CLI
* _**TBD**_

## Workflow (Staging Site version)
* Create site and Enable Coming soon
* Configure site (add plugins, theme, content etc.)
* Launch site
* Site changes
  * Create staging site
  * Make changes
  * Copy staging to live

* Later on figure out workflow for dev - prod site

## Workflow (Local by Flywheel version)
### Site Creation
* Create bitbucket remote repo on _**RNJ Web Design**_ account
* Use https and not ssh

#### Bluehost Server
* Create vanilla site - _**Enable Coming Soon feature**_
* Disable core , plugin, theme auto update
* From production site Dashboard, download and install BackWPup
* Generate a site backup using BackWPup
  * Select Database backup, File backup, WordPress XML export, Installed plugins list
    for backup
* SSH into server
* ```zip``` file will generated as seen below
```
// example backup file location
mrpatchr@rnjwebdesign.com [~/public_html/wp-content/uploads/backwpup-8c6ce3-backups]# ls
./  ../  .donotbackup  .htaccess  2020-04-17_22-11-28_ROGGZYZV01.zip  index.php

```

#### Local machine
* Use scp to copy zip file to local machine
* On local machine
```
~/Desktop/RNJ Web Design/rnjwebdesign/db $ scp mrpatchr@162.241.224.233:/home4/mrpatchr/public_html/wp-content/uploads/backwpup-02738a-backups/2020-04-18_17-19-17_JABHHCVJ01.zip .

```
* Use Local by Flywheel (LBF) to Import site
  * See [How to Import a WordPress Site into Local](https://localwp.com/help-docs/how-to-import-a-wordpress-site-into-local/)
  * File -> Import Site
  * Select ```zip``` file from above
  * Be sure to match PHP and MySQL versions from Bluehost server
  * Assign local site ```.local``` domain

* At this point local site should be a virtual copy of vanilla production site
* _**Configure site**_ (add theme, plugins, content etc.) on dev / local site

### Initial Deploy
* Use BackWPup PRO to copy configuration  to prod site
 * _**Need free tool to import / export**_  
* Test prod site
* Remove Coming Soon from prod site
* Site is live!

### Site Updates
#### Content
* Add content (pages, post media) directly on prod site

#### Plugin Changes  (add / remove / update)
* Install and test plugin on dev site
*

#### Theme Changes
* Only do update to current theme

### Backups

* Options use git or use staging site ?
* Only use Git for custom themes and plugins ?
* Let bluehost auto update core and released themes/plugins


## Site Re-design
* _**TBD**_


## Workflow
### Site Creation
* Create bitbucket remote repo on _**RNJ Web Design**_ account
* Use https and not ssh

#### Bluehost Server
* Create vanilla site (Enable Coming Soon feature)
* Disable core , plugin, theme auto update
* Use SSH, create and push local git repo to Bitbucket remote repo
```
mrpatchr@rnjwebdesign.com [~/public_html]# pwd
/home4/mrpatchr/public_html

// .gitignore contents 
// don't commit wp-config.php file
# cat .gitignore 
.idea/
jaesinteriors/
wp-config.php
.htaccess
cgi-bin/
.well-known/
error_log

# git init

// avoid error: fatal: unable to create thread: Resource temporarily unavailable
// when pushing code to bitbucket remote repo
// See: https://stackoverflow.com/questions/9905257/git-push-fatal-unable-to-create-thread-resource-
# git config --global pack.threads "10"

# add git remote - use https and not ssh
# git remote add origin https://<user_name>@bitbucket.org/<user_name>/<repo_name>.git

# cache Bitbucket git repo credentials for one week
# git config --global credential.helper "cache --timeout=604800"

# git add .
# git ci -m "Initial commit"
# git push -u origin master

```

* From production site Dashboard, export content
  * (WP Migrate DB Pro instead ?)
  * Tools -> Export
  * Save to RNJ Web Design site directory (db) on local machine
  

#### Local machine
* Clone bitbucket repo
* Pull code from remote repo
* Create site using Local by Flywheel
  * Import site
  * Import database
  * Configure site, add themes, plugins, custom code etc.







## Site Migration
### Local server to Local server
#### Method 1
* This method does not use Git
* Uses Local by Flywheel site export/import functionality
* **On local server 1**
  * Export site using Local by Flywheel GUI
    * This will create {site_name}.zip export file
      * Export file contains, source files, media files and database 
  * Upload file to Google Drive
* **On local server 2**
  * Download export file from Google Drive
  * Import file using Local by Flywheel GUI

#### Method 2
* This method uses Git

### Local server to Production server
#### Initial Deploy
##### Method 1
* Use All-in-One WP Migration plugin to export db, files, content, media
* Don't like this method as it overwrites default site built by _**Bluehost**_

##### Method #2
* Generate database dump
* Create tarball for media files
* Use SSH and git to transfer source files