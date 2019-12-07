# Resources
* [How to Use Git with WordPress](https://www.dreamhost.com/blog/using-git-wordpress/) 
* [Improving WordPress Code With Modern PHP](https://www.smashingmagazine.com/2019/02/wordpress-modern-php/)
* [Timber - Twig for WordPress](https://wordpress.org/plugins/timber-library/#description)
* [WPShout - WordPress Development](https://wpshout.com/)
* [How to Use Git for WordPress Development](https://premium.wpmudev.org/blog/git-for-wordpress-development/)
* [Keeping WordPress Under Version Control with Git](https://stevegrunwell.com/blog/keeping-wordpress-under-version-control-with-git/)
* [No More Cowboy Coding: Improving Your WordPress Workflow](https://premium.wpmudev.org/blog/improve-wordpress-development-workflow-local-server/#)
* [WP MVC - An MVC Framework for WordPress](http://wpmvc.org/)

# WordPress Development Course List
* [OSTraining WordPress Theme Courses](https://www.ostraining.com/wordpress-classes/themes/)
* [OSTraining WordPress Development Classes](https://www.ostraining.com/wordpress-classes/plugin-development/)
* [Become a WordPress Advanced Developer](https://www.lynda.com/learning-paths/Web/become-an-advanced-wordpress-developer)
* [WordPress Development Quick Start Guide](https://www.packtpub.com/application-development/wordpress-development-quick-start-guide)
* [WordPress Web Application Development](https://www.packtpub.com/application-development/wordpress-web-application-development-third-edition)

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
* [Code Reference](https://developer.wordpress.org/reference/)

# WordPress Theme Development
## Resources
* [Theme Handbook](https://developer.wordpress.org/themes/)
* [Template Tags](https://developer.wordpress.org/themes/references/list-of-template-tags/)
* [Designing Themes for Public Release](https://codex.wordpress.org/Designing_Themes_for_Public_Release)
* [What Template Am I Using - Plugin](https://wordpress.org/plugins/what-template-am-i-using/)

# Site Migration
## Local server to Local server
### Method 1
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

### Method 2
* This method uses Git

## Local server to Production server
### Initial Deploy
* Use All-in-One WP Migration plugin to export db, files, content, media
* Dont like this method as it overwrites default site built by Bluehost

* Second option
* Generate database dump
* Create tarball for media files
* Use SSH and git to transfer source files
*