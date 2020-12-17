## Resources
* [The Best of 2020 Drupal News](http://www.theweeklydrop.com/archive/issue-467)
* [Drupal 8 Explained](https://bitbucket.org/raynaldmo/d8dev/downloads/Drupal-8-Explained-8.5x11-OSTraining-23-Aug-2017.pdf)  
* [Top 5 List of Top Ten Lists about Drupal Talent & Careers in the U.S.](https://www.drupaleasy.com/blogs/gwendolyn/2018/01/top-5-list-top-ten-lists-about-drupal-talent-careers-us?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_325_02_08_2018)  

## What's New in Drupal 8
***
### Theming
***  
#### Major improvements:
**Learnability**  
* Use THEMENAME.theme instead of template.php
* No more hook_process
* New Twig theme engine doesn't require PHP knowledge
  * Twig syntax is similar to other templating languages syntax 
* Secure by default
  * D6/D7 theme layer has been major source of security vulnerabilities - easy to output un-sanitized strings
  * Twig escapes variables by default  

**Responsive & Mobile**  
* Core themes are all responsive
* Mobile support is built-in
* Support for responsive images, tables and touch friendly buttons
* Fast by default
  * JavaScript and CSS aggregation is turned on by default   

**HTML5**
* Markup in D8 core is all HTML5
  * HTML5 tags are used: header, nav, article etc.
  * HTML5 input types are used: phone, date, email etc.

**CSS Architecture**
* Based on [SMACSS](https://smacss.com/) (Scalable and Modular Architecture for CSS) and [BEM](http://getbem.com/)  
* Theme development options (sub-theme or not)
  * Core -> Classy -> Bartik
  * Core -> Classy -> Your-custom-theme
  * Core -> Your-custom-theme

**Twig**
* Basically a way to output variables inside HTML
* Replaces phptemplate
* By default sanitizes all dynamic content

**Modern best practices for CSS & JS**
* JavaScript defined and included as libraries
  * Defined in system.libraries.yml file
* Inclusion of 3rd party libraries: Modernizer, underscore.js, backbone.js
* ESLint and coding standards

#### Development

#### Resources
[Drupal 8 Theming Guide](https://drupalize.me/tutorial/what-theme?p=2512)  

### Configuration Management Initiative(CMI)
***
* Configuration management allows configuration to be synchronized between environments (dev, stage, prod)
* Use case:
  * Modify/change a view in dev and/or staging site
  * We want to make same change in production site - doing so manually is error prone
  * In D6 and D7 there's no consistent way to sync the change
* CM UI is provided for importing, exporting, comparing and synchronizing configuration
  * Drush commands are also available for import/export/compare
* For development, CM provides
  * A consistent API to save/retrieve configuration
  * A central place for modules to store configuration data
  * Default configuration is stored in YAML files in ({module}/config/install directory)
  * Configuration belongs to the site and not module(s)
* D6/D7 functions that _can_ be replaced by CM APIs
  * variable_set(), variable_get(), variable_del()
  * hook_update_N()
  * drush features-update
  * CTools Exportables (ctools_export_object(), ctools_export_load_object())
  * $conf[...]
* D6/D7 modules replaced
  * Strongarm

```bash
# drupal console configuration related commands
# show current configuration
drupal config:debug

# show specific configuration settings
drupal config:debug config_form_example.settings
```

```bash
# drush configuration related command
# list configuration names
drush config-list
drush cli 

# list system related configuration
drush cli system

# list views related configuration
drush cli views

# display configuration value(s)
drush cget views.settings
drush cget system.site
drush cget system.site name

# configuration management
# on local/dev/staging site
# make/test change(s)
...
# export changes
drush cex

# commit config files and push to repo
git commit
git push

# on prod site
# pull in config files from repo
git pull

# preview and apply changes
drush cim --preview=diff
```
#### Resources
[Configuration Management in Drupal 8: The Key Concepts](https://www.lullabot.com/articles/configuration-management-in-drupal-8-the-key-concepts)  
[Manage Your Drupal 8 Site Configurations](https://www.adcisolutions.com/knowledge/manage-your-drupal-8-site-configurations?utm_source=PANTHEON_STRIPPED&utm_medium=PANTHEON_STRIPPED&utm_campaign=PANTHEON_STRIPPED&utm_term=PANTHEON_STRIPPED&utm_content=PANTHEON_STRIPPED)  
[Configuration Management Gotcha's](https://www.freelock.com/blog/john-locke/2016-12/drupal-8-configuration-management-real-world-workflow-and-gotchas)  
[A Practical Guide to Configuration Management in Drupal 8](https://www.isovera.com/blog/practical-guide-configuration-management-drupal-8?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20170817)  
[Configuration Management: Tips, Tricks & Perspective [NEDCamp 2017]](https://www.isovera.com/blog/configuration-management-tips-tricks-perspective-nedcamp-2017)  
[MANAGING COMPLEX CONFIGURATION WITH DRUPAL 8](https://chromatichq.com/blog/managing-complex-configuration-drupal-8)  

### Blocks
#### Overview
* There are now Block types
  * Similar to Content types but completely separate
* Block are fieldable
  * Fields can be added to Blocks
  * Different fields can be added to each Block type
  * Fields can be managed
  * Display can be managed (remove label, choose image style etc.)
* Block configuration is exportable
* Advantages of new Block functionality
  * Reduces need for contrib modules
  * Don't need MultiBlock, Context, Bean modules
  * Gives more layout options
  * Configuration can be shared and/or deployed  
#### Configuration
- admin/structure/block/block-content
- admin/structure/block/block-content/types
 
#### Site Building
* Two approaches in creating a custom block
* Custom block type (This is equivalent to adding a content type)
  * Navigate to admin/structure/block/block-content/types and click "Add custom block type"
  * Add label
  * Since blocks are entities we can add fields to them
    * Add Image field
    * Add Full Name field
    * Add description field
  * Place block in region

* Create a custom content type and use view to generate block (Preferred method ?)
  * Create "Featured Adventurer" content type
  * Create "Featured" Adventurer view with block "Display"
  * Place block in region

#### Development
* Blocks are plugins
 * Easier to program - no hooks
 * Extendable due to OOP
* Exportable in code

#### Resources
* [Transitioning from Drupal 7 to Drupal 8: programatically creating blocks](http://befused.com/drupal/block-programmatically)  

### Content Authoring

#### Resources
[How to Embed Just About Anything in Drupal 8 WYSIWYG with Entity Embed and URL Embed](https://www.lullabot.com/articles/how-to-embed-just-about-anything-in-drupal-8-entity-embed-url-embed)  
[How to Manage Media Assets in Drupal 8](https://www.webwash.net/manage-media-assets-drupal-8/)  
[Adding CKEditor plugins to Drupal 8](http://activelamp.com/blog/drupal/drupal8-ckeditor-plugin/)

### Mobile and Responsive Features

### Extending and Enhancing Drupal

### Multilingual
[Drupal 8 Multilingual APIs](https://lingotek.com/ebook-drupal-8-multilingual-apis) 

### Site Building Best Practices
[Building Websites in Drupal 7 Using Panels](https://drupalize.me/series/building-websites-drupal-7-using-panels)  
