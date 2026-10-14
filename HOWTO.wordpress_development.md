- [Resources](#resources)
- [WordPress vs Drupal](#wordpress-vs-drupal)
- [Development Environment & Tools](#development-environment---tools)
  * [Local By Flywheel](#local-by-flywheel)
    + [Database](#database)
    + [SSH](#ssh)
  * [WP-CLI](#wp-cli)
- [Debugging](#debugging)
  * [Debugging Plugins](#debugging-plugins)
- [WordPress Development](#wordpress-development)
  * [Resources](#resources-1)
  * [GIT](#git)
- [WordPress Theme Development](#wordpress-theme-development)
  * [Resources](#resources-2)
  * [Theme Basics](#theme-basics)
    + [Template Files](#template-files)
    + [Template Hierarchy](#template-hierarchy)
    + [Template Tags](#template-tags)
    + [Theme Functions](#theme-functions)
    + [Including CSS and JavaScript](#including-css-and-javascript)
      - [Custom Headers](#custom-headers)
      - [Customizer Integration](#customizer-integration)
  * [WordPress CSS and Menus](#wordpress-css-and-menus)
    + [How to Add CSS Styles](#how-to-add-css-styles)
    + [How to Create Menu Locations](#how-to-create-menu-locations)
    + [How to Place Menus](#how-to-place-menus)
      - [Add navigation menu into footer area](#add-navigation-menu-into-footer-area)
  * [WordPress Theme Widgets](#wordpress-theme-widgets)
    + [How to Register Widget Areas](#how-to-register-widget-areas)
    + [How to Render Widget Areas](#how-to-render-widget-areas)
      - [Add Widget Area in Header](#add-widget-area-in-header)
      - [Add Widget Area in Footer](#add-widget-area-in-footer)
  * [WordPress Theme Code Standards](#wordpress-theme-code-standards)
    + [How to Enqueue Scripts](#how-to-enqueue-scripts)
  * [WordPress Loop](#wordpress-loop)
  * [Adding JavaScript and CSS](#adding-javascript-and-css)
  * [WordPress Post Types](#wordpress-post-types)
  * [WP_Query()](#wp-query--)
    + [Custom Post Type Plugins](#custom-post-type-plugins)
  * [WordPress Taxonomies](#wordpress-taxonomies)
  * [WordPress Custom Fields (Metadata) & Meta Boxes](#wordpress-custom-fields--metadata----meta-boxes)
    + [Adding / Retrieving Metadata](#adding---retrieving-metadata)
    + [Meta Boxes](#meta-boxes)
    + [Custom Field Plugins](#custom-field-plugins)
  * [Form Handling](#form-handling)
- [WordPress JavaScript](#wordpress-javascript)
- [WordPress Plugin Development](#wordpress-plugin-development)
  * [Resources](#resources-3)
  * [Plugin Overview](#plugin-overview)
  * [Plugin Activation and Deactivation](#plugin-activation-and-deactivation)
    + [Registration Hooks](#registration-hooks)
  * [Plugin Uninstall](#plugin-uninstall)
      - [```register_uninstall_hook()```](#---register-uninstall-hook-----)
      - [```uninstall.php``` file](#---uninstallphp----file)
    + [Notes](#notes)
  * [Action and Filter Hooks](#action-and-filter-hooks)
    + [Action Hook Functions](#action-hook-functions)
    + [Common Action Hooks used by Plugins](#common-action-hooks-used-by-plugins)
    + [Filter Hook Functions](#filter-hook-functions)
    + [Common Filter Hooks used by Plugins](#common-filter-hooks-used-by-plugins)
    + [Custom Hooks](#custom-hooks)
    + [Variable Hooks](#variable-hooks)
  * [Pluggable Functions](#pluggable-functions)
  * [Security Techniques](#security-techniques)
    + [Checking Users](#checking-users)
    + [Data Validation](#data-validation)
    + [Sanitizing Input](#sanitizing-input)
    + [Sanitizing Output](#sanitizing-output)
    + [Nonces](#nonces)
  * [Querying and Displaying Posts / Content](#querying-and-displaying-posts---content)
    + [Shortcodes](#shortcodes)
    + [Widgets](#widgets)
    + [Blocks](#blocks)
  * [Getting Data](#getting-data)
  * [Custom Post Types](#custom-post-types)
  * [Managing Users and Roles](#managing-users-and-roles)
  * [Options API](#options-api)
  * [Transients API](#transients-api)
  * [HTTP API](#http-api)
  * [REST API](#rest-api)
    + [Types of HTTP Requests](#types-of-http-requests)
  * [WP-Cron](#wp-cron)
  * [Plugin Internationalization](#plugin-internationalization)
  * [Plugin Development Outline](#plugin-development-outline)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>
   
# Resources
* [The Tao of WordPress](https://wp-tao.com/)
* [How not to be depressed when working with WordPress](https://devops-life.com/blog/2019/04/10/state-of-wordpress-in-2019/)
* [Tools for modern WordPress development](https://roots.io/)
* [No More Cowboy Coding: Improving Your WordPress Workflow](https://premium.wpmudev.org/blog/improve-wordpress-development-workflow-local-server/#)
* [CodeKit - Dozens of modern web development tools in one easy-to-use app.](https://codekitapp.com/)
* [WordPress Local Development Without the Uploads Directory](https://markjaquith.com/2020/05/wordpress-local-dev-without-uploads/)

# WordPress vs Drupal
* [Cross-Pollination between Drupal and WordPress](https://www.lullabot.com/articles/cross-pollination-between-drupal-and-wordpress)
* [5 things a WordPress developer should know about Drupal](https://www.fuseinteractive.ca/blog/5-things-wordpress-developer-should-know-about-drupal)
* [The Ultimate Guide to Migrating from Drupal to WordPress](https://toolset.com/documentation/programmer-reference/guide-drupal-developers-switching-wordpress/)

# WordPress Site Building
## Roles & Capabilities
[Roles and Capabilities](https://wordpress.org/documentation/article/roles-and-capabilities/)

# Development Environment & Tools
## Local By Flywheel
###  Database
* Connect to database
```
mysql -h <remote host> -P <remote port> -u root -p
mysql -h 192.168.95.100 -P 4006 -u root -p
```
## Child Theme Development
* [Astra Child Theme Installation](https://wpastra.com/docs/install-astra-child-theme/)
* [WP Child Theme Generator – WordPress plugin](https://wordpress.org/plugins/wp-child-theme-generator/)
* NOTE: Customizer -> Additional CSS is theme specific. Any CSS in the parent theme will not be present in the child theme !

### SFTP
* Use [SFTP - Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=Natizyskunk.sftp) 
to remotely connect to website files
* Initial Setup
  * Create stfp.json file
  * Run SFTP Config
  * Run SFTP List
  * Run SFTP Download Project
    * NOTE: If SFTP connection fails, Run SFTP Cancel
    * Rename sftp.json to sftp.json.saved
    * Close VsCode
    * Re-open VsCode
   * Rename sftp.json.saved to sftp.json
  * Run SFTP Config
  * DO NOT Run SFTP List of SFTP Download Project as this will overwrite any local changes !

### FileZilla
* To allow Local file access (on Mac):
  * Open FileZilla
  * Click Edit in the top menu bar
  * Select Directory access permissions
  * Add the local folders or drives you want to access
  * Click OK
* Also check that FileZilla has Full Disk Access
  * Go to System Settings - > Privacy & Security.
  * Click on Full Disk Access.
  * Make sure FileZilla is turned on in the list.
* Use https://whatismyipaddress.com/ to find your public IP address
  * Whitelist this address for Server level SFTP

## WPIDE
### Security Analysis: WPIDE WordPress Plugin

* The primary security risk of using the **WPIDE – File Manager & Code Editor** plugin is its architectural nature: 
it grants direct, high-level filesystem access and arbitrary code execution capabilities 
directly through the WordPress admin dashboard. 
* To mitigate the footprint of this plugin, implement the following best practices immediately:
  * Enforce Dashboard Restrictions:
  * Add these directives to your `wp-config.php` file to disable native file editing capabilities 
    and block remote script uploads via the dashboard:
```php
// Disable the built-in theme and plugin file editor
define( 'DISALLOW_FILE_EDIT', true );

// Disable all plugin and theme installations/updates through the UI
define( 'DISALLOW_FILE_MODS', true );
```
  * Follow the "Delete on Completion" Rule:
    **Do not leave WPIDE active:** Keep the plugin entirely uninstalled and deleted on live production environments

## WP-CLI
* [WP-CLI.org](https://wp-cli.org/)
* [WP-CLI Handbook](https://make.wordpress.org/cli/handbook/)
* [WP-CLI Commands](https://developer.wordpress.org/cli/commands/)
* [ INTRODUCING `LOCAL-WPCLI` FOR LOCAL BY FLYWHEEL](https://asharirfan.com/local-wpcli-for-local-by-flywheel/#:~:text=Local%20by%20Flywheel%20uses%20Docker%20to%20create%20WordPress%20sites%20in%20separate%20containers.&text=WP%2DCLI%20is%20an%20essential,through%20a%20two%2Dstep%20process.)
* [WP CLI Local by Flywheel without SSH](https://salferrarello.com/wp-cli-local-by-flywheel-without-ssh/)

# Debugging
* [Debugging in WordPress](https://wordpress.org/support/article/debugging-in-wordpress/)
* [How to Debug with PhpStorm and Local by Flywheel](https://www.hardworkingnerd.com/how-to-debug-with-phpstorm-and-local-by-flywheel/)
* [WordPress Plugins for Developers](https://themeisle.com/blog/free-wordpress-plugins-for-developers/)
* [OSTraining - How to Use the Developer Plugin in WordPress](https://ostraining.com/courses/how-to-use-the-developer-plugin-in-wordpress/)
## Debugging Plugins
* [Query Monitor](https://querymonitor.com/)
* [Query Monitor Documentation](https://querymonitor.com/docs/)
* [Developer](https://wordpress.org/plugins/developer/)

# WordPress Development
## Resources
* [Make WordPress](https://make.wordpress.org/)
* [WPShout - WordPress Development](https://wpshout.com/)
* [Codex - Developer Documentation](https://codex.wordpress.org/Developer_Documentation)
* [Developer Resources](https://developer.wordpress.org/)
* [https://wordpress.stackexchange.com/questions/71406/is-there-a-flowchart-for-wordpress-loading-sequence](https://wordpress.stackexchange.com/questions/71406/is-there-a-flowchart-for-wordpress-loading-sequence)
* [WordPress Internals: Loading Sequence](https://www.mikeinmonospace.com/wordpress-internals-loading-sequence/)
* [GenerateWP - Code Generation](https://generatewp.com/)
* [WordPress Query Cheatsheet](https://gist.github.com/arafatjamil01/647fd9d7fa77c1f34259c4c19c109c25)
* [ACF | Advanced Custom Fields](https://www.advancedcustomfields.com/resources/)
* [wp-scripts](https://developer.wordpress.org/block-editor/getting-started/devenv/get-started-with-wp-scripts/)

## GIT
* [How to Use Git for WordPress Development](https://premium.wpmudev.org/blog/git-for-wordpress-development/)
* [Keeping WordPress Under Version Control with Git](https://stevegrunwell.com/blog/keeping-wordpress-under-version-control-with-git/)

# WordPress Theme Development
## Resources
* [Theme Handbook](https://developer.wordpress.org/themes/)
* [VISUALIZE THE WORDPRESS TEMPLATE HIERARCHY](https://wphierarchy.com/)
* [underscores - Starter Theme](https://underscores.me/)
* [Timber - Twig for WordPress](https://wordpress.org/plugins/timber-library/#description)
* [What Template Am I Using - Plugin](https://wordpress.org/plugins/what-template-am-i-using/)
* [Designing Themes for Public Release](https://codex.wordpress.org/Designing_Themes_for_Public_Release)

## Theme Basics
* Experiment with custom theme design using Underscores (underscores.me) Starter Theme
* Create ```vanilla``` theme using https://underscores.me site
  * Fill out theme name etc.
  * Afterwards zip file is created
  * Download the file and install in ```wp-content/themes``` directory
* **_There are two parts to every theme_**
  * Frontend - HTML, CSS, JavaScript
  * Backend - PHP template files
* The following sections focus on the _**back-end**_ of theme design
  * Template files
  * Template tags (functions)
  * Theme functions - ```functions.php```
  * Template file directory structure

### Template Files
* WordPress themes are made up of **_template files_** - located at ```wp-content/themes/{theme_name}```
* Template files are PHP files that contain a mixture of HTML, Template tags, and PHP code
* These files determine how a particular piece of content is displayed
* ```style.css``` is the main ```css``` file
* ```style.css``` also contains (required) theme information in a header (Theme name, version, author)
* Example Template files: ```index.php, single.php, page.php, seach.php, comments.php, 404.php```
* ```index.php``` and ```style.css``` must always be present in a theme

### Template Hierarchy
* **Template Hierarchy** is the logic WordPress uses to decide which theme template file(s) to use  
depending on the content being requested 
* It's how WordPress decides which file to use for displaying
  * the front page
  * a single post
  * a taxonomy page
  * or any other page
* WordPress **_uses the query string in the page URL_** to decide which template or set of 
templates should be used to display the page 
* Use [What the File](https://wordpress.org/plugins/what-the-file/) Plugin to show what template file is being used
for a particular page  

### Template Tags
* [Template Tags](https://developer.wordpress.org/themes/basics/template-tags/)
* [List of Template Tags](https://developer.wordpress.org/themes/references/list-of-template-tags/)
* Template tags are _**PHP functions**_ and used within themes to retrieve content from the site  
database
* Template tags files are in the ```wp-includes``` directory and have suffix ```-template.php```
* Themes can also create an unlimited number of custom template tags/functions
  * e.g see ```wp-content/themes/vanilla/inc/template-tags.php```
* Example Template tags 
  * ```get_header()```
  * ```the_content()```
  * ```the_ID()```
  * ```the_meta()```
  * ```get_sidebar()```
  * ```get_footer()```  
  
### Theme Functions
* Every theme comes with a ```functions.php``` file
* ```functions.php``` is where you add unique features to your theme - basically behaves like  
a Plugin
* It can be used to hook into the core functions of WordPress to make a theme more  
modular, extensible, and functional
* Use ```{theme_name}_widgets_init()``` to add Sidebars for adding widgets

### Including CSS and JavaScript
* In ```functions.php``` use ```wp_enqueue_script()``` and ```wp_enqueue_style()```

#### Custom Headers
* Reference https://developer.wordpress.org/themes/functionality/custom-headers/
* Custom headers is an optional feature and allow site owners to upload their own  
“title” image to their site
* This image can be placed at the top of certain pages
* Go to Customizer -> Header Image (or from Dashboard, Appearance -> Header Image)
  * Note: some themes may not have this option or put this option in another place
  
#### Customizer Integration
* Reference https://developer.wordpress.org/themes/customize-api/
* The Customizer provides a unified interface for users to customize various aspects of  
their theme and their site
  * Colors 
  * Layouts
  * Widgets
  * Menus, and more
* Themes and plugins alike can add options to the Customizer
* See ```wp-content/themes/motorcycles/inc/customizer.php```  

## WordPress CSS and Menus
### How to Add CSS Styles
* Use Chrome developer tools Sources Tab and add styles to style.css

### How to Create Menu Locations
* HTML for Primary navigation menu is in ```header.php``` template file
* Relevant functions
  * register_nav_menus() - Registers navigation menu locations (e.g. Primary etc.)
  * wp_nav_menu() - Displays a navigation menu
* Create menus
  * Go to Dashboard -> Appearance -> Menus
  
### How to Place Menus 
#### Add navigation menu into footer area
* Register menu
  * In ```functions.php:register_nav_menus()``` add ```footer``` entry
* Create new menu and add menu links
  * From Dashboard: Appearance -> Menus -> Create new menu (Footer Menu)
  * Add menu links via Appearance -> Menu UI
* Add ``` <nav id="footer-navigation" class="footer-navigation">``` to footer.php
  * Menu is added via ```wp_nav_menu()``` call
  
## WordPress Theme Widgets
### How to Register Widget Areas
* A Widget is a small block that performs a specific function
  * Calendar widget
  * Search form widget
  * Custom HTML widget
  * Recent Posts widget
* Underscores has a single, default **_Sidebar_** for adding widgets
* **_Sidebar_** is a misnomer - a better name is **_Widget Area_**
* Widget Areas can be placed anywhere on page - header, footer, embedded in posts etc.
* In ```functions.php```
  * Use ```register_sidebar()``` to add Header and Footer Widget Areas
  
### How to Render Widget Areas 
* Use ```get_sidebar()``` function to add widget area

#### Add Widget Area in Header
* In header.php add  ```<?php get_sidebar('vanilla-header-widgets'); ?>```
* Add file ```sidebar-vanilla-header-widgets```

#### Add Widget Area in Footer
* In footer.php add  ```<?php get_sidebar('vanilla-footer-widgets'); ?>```
* Add file ```sidebar-vanilla-footer-widgets```

## WordPress Theme Code Standards
### How to Enqueue Scripts
* In functions.php:vanilla_scripts() use
  * ```wp_enqueue_style()``` to load css files
  * ```wp_enqueue_script()``` to load JavaScript files
* Add PT Sans Google font
  * Add  ```wp_enqueue_style( 'motorcycles-font-pt-sans', '//fonts.googleapis.com/css?family=PT+Sans&display=swap' );```

## WordPress Loop
* [WordPress Loop](https://codex.wordpress.org/The_Loop)
* _**The Loop**_ refers to the code (mostly PHP) used by WordPress to retrieve and display web page _**content**_  
* This includes pages containing:
  * _post_ post type
  * _page_ post type
  * _custom_ post type / custom content
* Basic ```index.php``` template file using the _Loop_
```
<?php
get_header();
?>
  <div id="main">
    <?php
    if ( have_posts() ) :
      while ( have_posts() ) :
        the_post();
    ?>
        <a href="<?php the_permalink();?>"><?php the_title('<h1>', '</h1>');?></a><br/>
        <?php the_excerpt();?>

    <?php
      endwhile;
    endif;
    ?>
  </div><!-- #main -->

<?php
get_footer();

```
## Adding JavaScript and CSS
* Use the following functions to add JavaScript and CSS
  * ```wp_enqueue_script()``` - Add JavaScript file(s)
  * ```wp_add_inline_script()``` - Add inline JavaScript
  * ```wp_enqueue_style()``` - Add CSS file(s)
  * ```wp_add_inline_style()``` - Add inline CSS

* Action Hooks
  * ```wp_enqueue_scripts``` - Enqueue JavaScript and CSS on public facing pages
  * ```admin_enqueue_scripts``` - Enqueue JavaScript and CSS on admin pages
  * ```login_enqueue_scripts``` - - Enqueue JavaScript and CSS on login page
* Also can use
  * ```wp_register_script()```
  * ```wp_register_style()```

## WordPress Post Types
* [Post Types](https://developer.wordpress.org/themes/basics/post-types/)
* [Custom Post Types](https://developer.wordpress.org/plugins/post-types/)
* [GenerateWP - Code Generation](https://generatewp.com/)
* _**Post types**_ refer to different Content types
* Out of the box, WordPress supports the following Post types:
  * Post ```(Post Type: ‘post’)```
  * Page ```(Post Type: ‘page’)```
  * Attachment ```(Post Type: ‘attachment’)```
  * Revision ```(Post Type: ‘revision’)```
  * Navigation menu ```(Post Type: ‘nav_menu_item’)```
* Use ```register_post_type()``` to create custom post types

## WP_Query()
* ```WP_Query()``` is the primary class WordPress uses to retrieve posts from the database
```
// Example: Retrieve event post content
$query = new WP_Query([
    'post_type' => 'event',
]);

if ($query->have_posts()) {
    while ($query->have_posts()) {
        $query->the_post();
        the_title(); // automatically refers to the current post type - no post id needed
        the_content(); // ditto
    }
}
wp_reset_postdata(); // reset global $post variable to main query
```

### Custom Post Type Plugins
* [Custom Post Type UI](https://wordpress.org/plugins/custom-post-type-ui/)
* [Toolset](https://toolset.com/)

## WordPress Taxonomies
* [Taxonomies](https://developer.wordpress.org/plugins/taxonomies/)
* A Taxonomy is a fancy word for classifying/grouping of things
* Taxonomies can be hierarchical (with parents/children) or flat

## WordPress Custom Fields (Metadata) & Meta Boxes
* [Custom Fields](https://wordpress.org/support/article/custom-fields/)
* [Plugin Handbook - Metadata](https://developer.wordpress.org/plugins/metadata/)
* [WordPress Custom Fields 101: Tips, Tricks, and Hacks](https://www.wpbeginner.com/wp-tutorials/wordpress-custom-fields-101-tips-tricks-and-hacks/)
* WordPress allows you to add custom fields to any post type (content type)
* These fields are called _**metadata**_
* By default the following metadata / fields are added to post types (post, page, custom post type)
  * Title
  * Author
  * Publish date / time
* Metadata can also be added to users, comments, and terms

### Adding / Retrieving Metadata
* Post metadata
  * ```add_post_meta(), get_post_meta()```
* User metadata
  * ```add_user_meta(), get_user_meta()```
* Comment metadata
  * ```add_comment_meta(), get_comment_meta()```
* Term metadata
  * ```add_term_meta(), get_term_meta()```

### Meta Boxes
* [Meta Boxes](https://developer.wordpress.org/plugins/metadata/custom-meta-boxes/)
* Meta boxes are _boxes_ (form fields) within a post editing screen that allow users to edit metadata
* Use ```add_meta_box()``` to add a meta box to a post editing screen

### Custom Field Plugins
* [Advanced Custom Fields](https://wordpress.org/plugins/advanced-custom-fields/)
* [Advanced Custom Fields for WordPress Developers](https://www.advancedcustomfields.com/)
* [CMB2 Plugin](https://wordpress.org/plugins/cmb2/)
* [CMB2 Basic Usage](https://github.com/CMB2/CMB2/wiki/Basic-Usage)
* [Custom Meta Boxes 2 (CMB2) Developer toolkit for building Meta Boxes, Custom Fields, and Forms](https://cmb2.io/)

## Form Handling
* [Handling Form Submissions in WordPress](https://wpmudev.com/blog/handling-form-submissions/)
* [WPForms Developer Documentation ](https://wpforms.com/developers)

# WordPress JavaScript
* [Streamlining WordPress Development with wp-scripts](https://dev.to/muhammadmedhat/streamlining-wordpress-development-with-wp-scripts-d1d)
* ```@wordpress/scripts``` is the official WordPress development toolkit for building JavaScript-based 
WordPress projects. It provides a preconfigured build system so you don't have to manually set up  
tools like Webpack, Babel, ESLint, Jest, or PostCSS  
It is most commonly used when developing:
* Gutenberg blocks
* Block plugins
* Block themes
* JavaScript-heavy WordPress plugins

# WordPress Plugin Development
## Resources
* [Plugin Handbook](https://developer.wordpress.org/plugins/)
* [WordPress Core Code Reference](https://developer.wordpress.org/reference/)

## Plugin Overview
* Plugins extend the core functionality of WordPress
* Plugins consist of PHP code and can include other assets such as images, CSS, and JavaScript

## Plugin Activation and Deactivation
### Registration Hooks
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

## Plugin Uninstall
* When a plugin is uninstalled _**any database data added by the plugin should be removed**_
* Two ways to accomplish this
  * Use ```register_uninstall_hook()``` or
  * Use ```uninstall.php``` file - _Preferred technique_
#### ```register_uninstall_hook()```
* Example code
```
// Remove options on uninstall
function sample_plugin_on_uninstall() {
  if ( ! current_user_can( 'activate_plugins' ) ) return;
  delete_option( 'sample_plugin_options' );
}
register_uninstall_hook( __FILE__, 'sampl_plugin_on_uninstall' );
```
#### ```uninstall.php``` file
* Example file
```
<?php // uninstall.php - fires when plugin is uninstalled via the Plugins screen

// exit if uninstall constant is not defined
if ( ! defined( 'WP_UNINSTALL_PLUGIN' ) ) {
  exit;
}

// delete plugin options
delete_option( 'sample_plugin_options' );
```

### Notes
```
Delete options:               delete_option()
Delete options (Multisite):   delete_site_option()
Delete transient:             delete_transient()
Delete metadata:              delete_metadata()

Delete database table:
global $wpdb;
$table_name = $wpdb->prefix . 'myplugin_table';
$wpdb->query( "DROP TABLE IF EXISTS {$table_name}" );

Delete cron event:

$timestamp = wp_next_scheduled( 'sfs_cron_cache' );
wp_unschedule_event( $timestamp, 'sfs_cron_cache' );
```

## Action and Filter Hooks
* [Hooks](https://developer.wordpress.org/plugins/hooks/)
* [Action Reference](https://developer.wordpress.org/apis/hooks/action-reference/)
* [Filter Reference](https://developer.wordpress.org/apis/hooks/filter-reference/)
* [Code Reference - Hooks](https://developer.wordpress.org/reference/hooks/)
* [A Quick (and in-Depth) Guide to WordPress Hooks](https://wpmudev.com/blog/wordpress-hooks/)
* [Where Should You Put WordPress Hooks?](https://torquemag.io/2017/06/put-wordpress-hooks-question-finally-answered/)
* [Actions Run During a Typical Request](https://codex.wordpress.org/Plugin_API/Action_Reference)
* _**Hooks**_ are the primary feature of the WordPress Plugin API 
* They enable plugin developers to “hook” into the WordPress flow and alter how it works 
without modifying the core code
* There are two types of types of hooks _**Action Hooks**_ and _**Filter Hooks**_
  * _**Action Hooks**_ allow you to execute a function (action) at a certain point in the WordPress flow
  * _**Filter Hooks**_ provide a way to modify data during the execution of WordPress Core, plugins, and themes
* Most WordPress core _Actions_ and _Filters_ can be found in ```wp-includes/default-filters.php```

### Action Hook Functions
* ```do_action()```  - Dispatch actions for given _event_ (separate parameters)
* ```do_action_ref_array()``` - Dispatch actions for given _event_ (array parameter)
* ```add_action()``` - Add action handler
* ```remove_action()``` - Remove action handler
* ```remove_all_actions()``` - Remove all action handlers
* ```has_action()``` - Check if hook has an action handler
* ```did_action()``` - Check if an action has been dispatched
* ```current_action()``` - Determine action that is being dispatched

### Common Action Hooks used by Plugins
* ```plugins_loaded``` - fired after WordPress had loaded all plugins (only available to Plugins)
* ```init``` - fired after most of WordPress is setup
* ```admin_menu``` - fired early in page load process - used to register custom admin pages
* ```save_post``` - fired after a post is saved - can be used to store meta-data when a post is saved
* ```wp_head``` - fires when a theme calls ```wp_head()``` - allows a plugin to insert data in page ```<head>```

### Filter Hook Functions
* ```apply_filter()``` - Dispatch filters (separate parameters)
* ```apply_filters_ref_array()``` - Dispatch filters (array parameter)
* ```add_filter()``` - Add filter handler
* ```remove_filter()``` - Remove filter handler
* ```remove_all_filters()``` - Remove all filter handlers
* ```has_filter()```
* ```current_filter()```

### Common Filter Hooks used by Plugins
* the_content - filters the output of post content
* template_include - filters the path of the current template before including it

### Custom Hooks
* Custom hooks make your plugin more flexible by allowing it to be extended by other plugin  
and theme developers
* Plugins can create hooks (similar to WordPress core) by using the following calls
* ```do_action()```
* ```do_action_ref_array()```
* ```apply_filters()```
* ```apply_filters_ref_array()```

### Variable Hooks
* Variable hooks are hooks that use PHP variables in their name - the hook's name changes  
based on the variable's current value
```
// Variable hook example
do_action("save_post_{$post->post_type}", $post-ID, $post, true);
// Hook name depends on post type and could be:
save_post_post
save_post_page
save_post_movie (for custom movie post type)
etc.
```

## Pluggable Functions
* [Codex - Pluggable Functions](https://codex.wordpress.org/Pluggable_Functions)
* _**Pluggable Functions**_ let you override certain core functions via plugins
* These functions are located in ```wp-includes/pluggable.php```
* WordPress loads the built-in functions only if they are undefined after all plugins have been loaded
* Pluggable Functions are no longer being added to WordPress core
* All new functions instead should use filters on their output to allow for similar overriding of their functionality

## Security Techniques
* [Plugin Security](https://developer.wordpress.org/plugins/security/)
### Checking Users
* [User Roles and Capabilities](https://developer.wordpress.org/plugins/users/roles-and-capabilities/)
* When performing any action (form submission, UI change, etc.) always check User Capabilities

### Data Validation
* Data validation is the process of analyzing the data against a predefined pattern (or patterns)  
with a definitive result - _valid or invalid_
* Applies to data coming from external sources such as user input and Web API calls

### Sanitizing Input
* Sanitizing input is the process of cleaning/filtering input data
* Data Sanitization Examples
  * Display data as HTML - Sanitize the data as HTML
  * Display data as an attribute - Sanitize the data as an attribute
  * Display data as a URL - Sanitize the data as a URL
  * Display data as "x" - Sanitize the data as "x"
* Use ```sanitize_*()``` functions to sanitize input
  * ```sanitize_text_field()```
  * ```sanitize_title()```
  * ```sanitize_textarea_field()```

### Sanitizing Output
* [Securing Output](https://developer.wordpress.org/plugins/security/securing-output/)
* Sanitizing output is the process of _Escaping_ output data
* Escaping means stripping out unwanted data, like malformed HTML or script tags
* Escaping output prevents XSS (Cross-site scripting) attacks
* Whenever rendering data, make sure to properly escape it
  * ```esc_attr()```
  * ```esc_html()```
  * ```esc_js()```
  * ```esc_textarea()```
  * ```esc_url()```
  * ```wp_kses_post()``` 
  * _and more_

### Nonces
* [Nonces](https://developer.wordpress.org/plugins/security/nonces/)
* [Using Nonces](https://developer.wordpress.org/themes/theme-security/using-nonces/)
* Nonces are one-time use security tokens generated by WordPress to help protect URLs and forms from misuse

## Querying and Displaying Posts / Content
* Generally speaking, WordPress automatically queries content from the database on a given page view_
  * _then_ the selected template file (based on template hierarchy) is selected to render the content
* Plugins can also pull in content from the database using three main ways:
  * ```WP_Query``` class
  * ```get_posts()``` function
  * ```pre_get_posts()``` function

* Content can then be displayed/rendered via
  * Shortcode
  * Widgets
  * Blocks

### Shortcodes
* [Shortcodes](https://developer.wordpress.org/plugins/shortcodes/)
* [Shortcode API](https://codex.wordpress.org/Shortcode_API)
* _**Shortcodes**_ are basically _**macros**_ and are one way plugins can add dynamic content to posts and pages
* _**Note:**_ Shortcodes are becoming obsolete   
While they always will be in WordPress (for backward compatibility), blocks or widgets should be used instead
* Built-in WordPress Shortcodes
  * ```[caption]``` – shortcode that allows you to wrap captions around content
  * ```[gallery]``` – shortcode that allows you to show image galleries
  * ```[audio]``` – shortcode that allows you to embed and play audio files
  * ```[video]``` – shortcode that allows you to embed and play video files
  * ```[playlist]``` – shortcode that allows you to display collection of audio or video files
  * ```[embed]``` – shortcode that allows you to wrap embedded items

### Widgets
* [Widgets](https://wordpress.org/support/article/wordpress-widgets/)
* [Widgets API](https://codex.wordpress.org/Widgets_API)

### Blocks
* [Say Hello to the New Editor](https://wordpress.org/gutenberg/)
* [Block Editor Handbook](https://developer.wordpress.org/block-editor/)
* [How to Create Custom WordPress Editor Blocks in 2020](https://deliciousbrains.com/custom-gutenberg-block/)

## Getting Data
* WordPress core provides many functions to get any needed data 
  * ```get_post()```
  * ```get_userdata()```
  * ```get_category()```
  * ```get_comment()```
  * ```get_attached_media()```
  * ```get_metadata()```
  * _etc_
* There may be times though when you can't find a core function to get the data that you need
* For these cases, WordPress provides the global ```$wpdb``` object (and its methods) to directly interact with the database
* See [Talking to the Database: The wpdb Class](https://codex.wordpress.org/Class_Reference/wpdb)

## Custom Post Types
* [Advanced Custom Fields for WordPress Developers](https://www.advancedcustomfields.com/)

## Managing Users and Roles
* [Users](https://developer.wordpress.org/plugins/users/)

## Settings API
* [Settings API](https://developer.wordpress.org/apis/settings/)

## Options API
* [Options API](https://codex.wordpress.org/Options_API)
* Options API offers a simple and standardized way of storing data in the database
  * Makes it easy to create, access, update, and delete options
  * Data can be integers, arrays or objects
* Options API can be used independently from the Settings API
* All options are stored by default in the ```wp_options``` table 
* WordPress core, Plugins, and Themes store configuration, settings and data in the ```wp_options``` table

## Transients API
* [Transients API](https://developer.wordpress.org/apis/handbook/transients/)
* Transients offers a simple and standardized way of storing cached / temporary data in the WP database
  * Idea is to improve performance
* Similar to the Options API but with the added feature of an expiration time
* Data is normally stored in ```wp_options``` database table but can be stored in memory with plugins

## HTTP API

## WordPress REST API
* [REST API Handbook](https://developer.wordpress.org/rest-api/)
* The way to access posts from a JavaScript application (internal or external to WP site) is through the 
 WordPress REST API. It supports standard posts, pages, and custom post types
* Top level endpoint / route  - ```wp-json/wp/v2/```
* Posts - ```wp-json/wp/v2/posts```
* Pages - ```wp-json/wp/v2/pages```
* Custom event post type - ```wp-json/wp/v2/event```
```
// Example 1
fetch('/wp-json/wp/v2/posts')
  .then(response => response.json())
  .then(posts => {
    console.log(posts);
  });
```

### Types of HTTP Requests
* GET (read / retrieve)
* POST (send / update)
* DELETE


## WP-Cron

## Plugin Internationalization
* [Internationalization](https://developer.wordpress.org/plugins/internationalization/)
* [Translating WordPress](https://translate.wordpress.org/)
* Internationalization is the process of developing a plugin so it can easily be translated into other languages
* Internationalization (i18n)
  * Process of developing plugin so that it can be translated to other languages
* Localization (l10n)
  * Process of translating an internationalization plugin

## Plugin Development Outline
* [Plugin Boilerplate](https://github.com/DevinVinson/WordPress-Plugin-Boilerplate)
* [Code Generation](https://generatewp.com/)
* Plan Plugin Directory Structure
* Create Administration Menu
* Create Settings Page
  * Decide on fields to use - ```text field```, ```radio input```, ```text-area```, ```select list```
* Implement plugin's core functionality



