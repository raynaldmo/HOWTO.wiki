# Drupal 8 Theming
* [Theming Drupal 8](https://www.drupal.org/docs/8/theming)  
* [CSS File Organization](https://www.drupal.org/docs/develop/standards/css/css-file-organization-for-drupal-8)  
* [Work with Drupal Themes and Front-End](https://drupalize.me/drupal-themer)  
* [Styling the WYSIWYG Editor in Drupal 8](https://www.lullabot.com/articles/styling-the-wysiwyg-editor-in-drupal-8?utm_source=drupal-newsletter&utm_medium=email&utm_campaign=drupal-newsletter-20171116)  
* [Getting Started with Bootstrap in Drupal 8](https://www.webwash.net/getting-started-bootstrap-drupal-8/)  
* [How to Use Google Webfonts in Your Drupal 8 Site](https://www.ostraining.com/blog/drupal/google-webfonts/)

## Courses
* [OSTraining - How to Design Drupal 8  Themes](https://www.ostraining.com/class/d8-themes/)
* [Practical Drupal Theming](https://drupalizeme.thinkific.com/courses/practical-drupal-theming?utm_source=The+Weekly+Drop&utm_medium=email&utm_campaign=The_Weekly_Drop_Issue_477_03_11_2021)

## What is a Theme ?
* Presentational layer to content
* Consists of HTML markup, CSS JavaScript and assets (images, video, audio)

## Theme Types
### Core Themes
* Drupal core comes with a few themes. These are suitable for very basic sites
* Bartik
  * Integrates with color module to provide COLOR SCHEME page/selection
  * Good example of how to create a custom theme
  * Implements responsive features
* Classy
  * _TBD_
* Stark

### Contributed Standard Themes
* [Top 10 Free Drupal Themes](https://www.vardot.com/blog/top-10-free-drupal-themes)  
* [HTML5 UP - HTML5 site templates](https://html5up.net/)
* These are free themes that have been contributed by the Drupal community

### Contributed Starter and Base Themes
* [Bootstrap 3](https://www.drupal.org/project/bootstrap)
  * Requires these downloads also
    * [bootstrap-sass](https://github.com/twbs/bootstrap-sass)
    * [drupal-bootstrap-styles](https://github.com/unicorn-fail/drupal-bootstrap-styles)
* [Adaptive Theme 2.0](https://www.drupal.org/project/at_theme)
* [Omega 5](https://www.drupal.org/project/omega)
* [FortyTwo](https://www.drupal.org/project/fortytwo)
* [LightShip - A Smaller-stack Drupal 8 Starter Theme](https://devcollaborative.com/blog/lightship-smaller-stack-drupal-8-starter-theme)
* These are contributed themes designed to be used as a starting point for a custom subtheme

### Custom Themes
* Custom themes are created as a subtheme of a _Starter_ or _Base_ theme
* Most sites use a custom theme to create a custom look and feel

### Contributed Administration Themes
* [Adminimal - Responsive Administration Theme](https://www.drupal.org/project/adminimal_theme)
* Themes that are displayed only in administration sections of a site

### Premium Themes
* Pre-made themes available for purchase

# Theme Administration
* _TBD_
* Installing new themes
* Appearance Settings etc.
* Logo, favicon etc.

# Theme Components
* ```THEME.info.yml``` file
* ```THEME.libraries.yml``` file
*  CSS, JS and media (image, video, audio) files
* ```THEME.theme``` file
* TWIG Template files (```page.html.twig``` etc)
* _Regions_

## Theme Files
* ```THEME.info.yml```
* Located in theme _root_ directory
* Provides metadata (name, type, base theme etc.) for theme  
* ```libraries``` key is used to specify CSS and JS files to load 

```yaml
# THEME.info.yml file
name: Example
description: 'An Example theme.'
type: theme
package: Custom
base theme: classy
core: 8.x

libraries:
  - example/global-styling

regions:
  header: Header
  primary_menu: 'Primary menu'
  secondary_menu: 'Secondary menu'
  page_top: 'Page top'
  page_bottom: 'Page bottom'
  highlighted: Highlighted
  breadcrumb: Breadcrumb
  content: Content
  sidebar_first: 'Sidebar first'
  sidebar_second: 'Sidebar second'
  footer: 'Footer'
```
* ```THEME.libraries.yml```
  * Used to specify location of CSS and JS files
* CSS, JS and media files (non-Drupal specific)
  * CSS files  (in css directory)
  * JavaScript files (in js directory)
  * Image files (in images directory)
  * Drupal provides assets like ```jQuery``` in ```core/assets/vendor/``` directory
* ```THEME.theme``` file
  * Each theme can have one ```THEME.theme``` file
  * Contains theme specific PHP functions, preprocess functions and hooks
    * All can be used to over-ride core functionality
  * Replaces ```template.php``` in previous Drupal versions
  * Can be used to manipulate dynamic content of template files
* TWIG template files (```*.html.twig```)
  * Located in theme _templates_ directory
  * Provides the layout and HTML markup of your theme
  * Consists of HTML and TWIG template syntax for dynamic elements
* ```THEME.breakpoints.yml``` file
  * Used to add media queries for different viewports (mobile, tablet, desktop) etc.
* When using breakpoints optionally setup Responsive Images support
  * Enable Core / Responsive Image module 
  * Go to ```admin/config/media/responsive-image-style``` to configure Image styles
  * Labels will be those defined in ```THEME.breakpoints.yml``` file

## Regions
* Regions (Header, Main Menu, Status, Content, Left Sidebar, Right Sidebar, Footer etc.) 
are areas of a page into which content can be placed
* Content is assigned to regions via content _Blocks_ 
* Blocks contain individual pieces of a site’s content
* Block examples:
  * Page title
  * Main navigation
  * Search form
  * User account form / status
  * Main page content
  * Footer menu
  * Custom view
  * Custom content
  * Custom block
  * etc.
* Content can then be displayed via various Display / View Modes and _Content Layout modules_
  * Example Content Layout modules are _**Layout Builder**_, _**Display Suite**_, _**Panels**_
* Themes define regions in the ```THEME.info.yml``` file
* Sample set of regions
  * _Note:_ ```page_top``` and ```page_bottom``` don't appear in Block layout page (```admin/structure/block```)
but are required
```
regions:
  header: Header
  content: Content
  sidebar_first: Sidebar First
  footer: Footer
  page_top: Page top
  page_bottom: Page bottom
```
* Regions give your site layout, and your markup its structure
* Drupal assigns default regions for a theme if none are defined in ```THEME.info.yml```
* If any region is defined in ```THEME.info.yml``` all desired regions must be defined

## TWIG Templates
* [Twig in Drupal](https://www.drupal.org/docs/theming-drupal/twig-in-drupal)
* Template files ```(*.html.twig)``` are responsible for the HTML markup of every page generated 
* Composed of standard HTML markup and tokens used by the Twig template engine 
to represent dynamic content that will be substituted into the HTML markup when the template is used

## Regions and Templates
* TWIG template files are located at: 
  * ```core/modules/system/templates```
  * ```core/modules/node/templates```
  * ```core/modules/comment/templates```
  * ```core/modules/block/templates```

![](https://www.safaribooksonline.com/library/view/drupal-8-theming/9781782168737/graphics/B00672_03_01.jpg)  

* HTML wrapper ```(html.html.twig)```
  * Contains the top-level HTML markup, including title, metadata, style sheets, and scripts
* Page wrapper ```(page.html.twig)```
  * Contains the content generally found between the body tags of an HTML document
* Header ```(region.html.twig)```
  * Maps to _Header_ region
  * Contains header content of web page
  * Can be part of the ```page.html.twig``` template or in a region specified within ```THEME.info.yml```
* Content
  * Maps to _Content_ region
  * Generally contains main page content
  * Can consist of multiple sub-content regions, such as nodes and comments
  * Nodes and comments each have their own respective templates ```node.html.twig``` and ```comment.html.twig```
* Sidebar
  * Maps to _Sidebar_ regions
  * Contains blocks of content
  * Blocks are either created by the end user or by Drupal itself
  * Content within blocks generally reside within ```block.html.twig```
* Footer
  * Maps to _Footer_ region 
  * Contains HTML content as well as blocks of content

### TWIG Template Overrides
* Any existing template can be over-ridden
* Inspect content and see which template is being used
* Copy (and optionally rename) template to ```THEME/templates``` folder
* Modify template per design requirements

### Pre-process Functions
* [Preprocessing and modifying attributes in a .theme file](https://www.drupal.org/docs/8/theming-drupal-8/modifying-attributes-in-a-theme-file)
* [How to use Hooks for building Drupal 8 themes](https://www.hook42.com/blog/how-use-hooks-building-drupal-8-themes)
* [Drupal 8 - Understanding theme preprocess hook and suggestions](https://scriptun.com/drupal-8/understanding-theme-preprocess-hook-and-suggestions)
* TWIG template files use variables to output data from the database
* Additional and custom data can be added (or modified) to a template using pre-process functions (Hooks)
* Pre-process functions are located in ```THEME.theme``` file
* Example: Add container class to page.html.twig template
```
// file: THEME.theme
<?php

/**
 * Implements hook_preprocess_page()
 */
function THEME_preprocess_page(&$variables) {
    // add to classes
    $variables['attributes']['class'][] = 'container';
}
```

# Theme Development Setup
* [Debugging compiled Twig templates](https://www.drupal.org/docs/theming-drupal/twig-in-drupal/debugging-compiled-twig-templates)

## Set up local develop environment
* Local environment should be setup to:
  * Disable CSS/JS aggregation
  * Disable render and page cache
  * Enable Twig debugging
* Copy ```sites/example.settings.local.php``` to ```sites/default/settings.local.php```
* In ```sites/default/settings.php```, enable the following lines:

```
if (file_exists($app_root . '/' . $site_path . '/settings.local.php')) {
   include $app_root . '/' . $site_path . '/settings.local.php';
}
```
* In ```sites/default/settings.local.php```, configure the following:

```
/**
 * Disable CSS and JS aggregation.
 */
$config['system.performance']['css']['preprocess'] = TRUE;
$config['system.performance']['js']['preprocess'] = TRUE;
...

/**
 * Disable the render cache (this includes the page cache).
 */
$settings['cache']['bins']['render'] = 'cache.backend.null';
...

/**
 * Disable Dynamic Page Cache.
 */
$settings['cache']['bins']['dynamic_page_cache'] = 'cache.backend.null';

/**
 * Allow test modules and themes to be installed.
 */
$settings['extension_discovery_scan_tests'] = FALSE;
```
* At this point all site accesses will grab new copy of all files 
  * No need to clear Drupal cache to see changes
  * In some instances may need to navigate to ```core/rebuild.php``` to fix some issues

* In ```sites/development.services.yml``` add ```twig.config``` parameters to enable TWIG debugging
```
parameters:
  http.response.debug_cacheability_headers: true
  twig.config:
    debug: true
    auto_reload: true
    cache: false
services:
  cache.backend.null:
    class: Drupal\Core\Cache\NullBackendFactory
```
* Clear/rebuild cache
```
drush cr all
```
## Use Twig ```dump()``` to show variables
```
{{ dump() }}
{{ dump(var) }}
{{ dump(base_path) }}
```

# Creating Themes
* There a two approaches to creating themes
  * Starter Theme
  * Sub-Theme

## Starter Theme
* Useful for Leveraging a CSS framework like Bootstrap
* No base theme is used
* In ```THEME.info.yml``` set base theme to ```false```
```
...
base theme: false
...
```
* This allows full control over theme assets (CSS, JS) and Twig templates
* Removes need to override any existing markup (TWIG template files) from a base theme

## Sub-Theme
* Theme inherits from a base theme (```classy```, ```bootstrap``` etc.)
* Choose / Install base theme (BASETHEME)
* In ```SUBTHEME.info.yml``` set base theme to inherit from
```
...
base theme: classy
...
```
* Leverages markup and default classes of a good base theme like classy
* Disadvantage is that a lot of markup (TWIG template files) may need to be overridden

## Page Mockup Review
* Mockup should provide
  * HTML/CSS/JavaScript files
  * Images
  * YouTube video links
  * Logo
  * favicon
* For each page (Home, Products, Services, Contact, Search etc.)
  * Identify page layout (note differences page to page)
  * Identify regions needed
  * Note user experience features and characteristics
    * Fonts
    * Menu type, Fixed header, sticky header etc
    * Search box behavior
    * Slideshow ,carousel,
    * Icons
    * Animations
    * Footer design
* Identify content types
* Identify taxonomy categories / terms
* Identify views
* Select Layout tool (_**Layout Builder**_, _**Display Suite**_, _**Paragraphs**_, _**Panels**_)

## Sub-Theme Setup
* Choose / Install base theme
* Create theme folder (i.e themes/custom/SUBTHEME)
* Create ```SUBTHEME.info.yml``` file
* If required, incorporate Bootstrap (or other CSS framework) files   
* Create ```SUBTHEME.libraries.yml``` file  
  * Add Google fonts, FontAwesome, Javascript Libraries
* Add libraries file references to ```SUBTHEME.info.yml``` file 
* Copy (or create) site logo, favicon, screenshot image to folder
* Copy mockup CSS and JS to ```css/``` and ```js/``` folders
  * May want to organize CSS and JS files into subdirectories
    * ```css/base```, ```css/layout```, ```css/components``` etc.
    * ```js/components```, etc.
* Add desired regions to ```SUBTHEME.info.yml```
* Install theme and set as default theme

## Site Building
* Configure content paths with Pathauto
* Create content types
* Create taxonomy categories / terms (if required)
* Generate sample content
* Create views

## Sub-Theme Template Overrides

## Use SMACSS standard to organize CSS files
* [CSS File Organization](https://www.drupal.org/docs/develop/standards/css/css-file-organization-for-drupal-8)
* Use Mockup CSS files and organize according to SMACSS standard
* Minimum set of files
  * ```base.css```
  * ```layout.css```
  * ```component.css```


##### Example: Implement home page with Jumbotron
1. Implement templates for home page, regions
* (Copy base templates from core/modules/system/templates)
* page--front.html.twig (take into account regions that should show on front page)
* region--jumbotron.html.twig
* region--featured.html.twig

2. Implement _template_preprocess_block_ hook to style blocks
```php
function tweet_preprocess_block(&$variables) {
  // kint($variables);
  // Add layout class to Featured Blocks
  $featured = array('block-customblockone','block-customblocktwo','block-customblockthree');
  $id = $variables['attributes']['id'];

  // If block id matches list - add class
  if(in_array($id, $featured)) {
    $variables['attributes']['class'][] = 'col-md-4';
  }

}
```
## Sub Theme
### Workflow


* Use ```libraries-override``` key in ```SUBTHEME.info.yml``` file to override CSS and JavaScript
* Example below overrides classy message.css with sassy version (not shown)
```
# sassy.info.yml
name: Sassy
type: theme
description: 'A Classy sub theme but a little more Sassy'
core: 8.x
base theme: classy
libraries-override:
  classy/messages: sassy/messages
```
```
# sassy.libraries.yml
messages:
  version: VERSION
  css:
    theme:
      css/messages.css: {}
``` 



3. Follow Steps 1 - 6 for _**Starter Theme**_
4. Add images and other needed assets

5. Make sure TWIG debugging is on so you can see what templates are being used
and get template file name suggestions

6. Create HTML wrapper (html.html.twig)
  * copy ```core/modules/system/templates/html.html.twig``` to theme ```templates/``` directory
  * Add entry for _**Google Fonts**_ in *.libraries.yml  
    * (Mockup uses Google Fonts)
  * Code html.html.twig to match home page mockup

7. Theme Home page
* By default, Drupal uses ```core/modules/system/templates/page.html.twig``` template to render regions 
  * Regions are defined in *.info.yml
```yaml
...
regions:
  header_top: 'Header Top'
  header: 'Header'
  primary_menu: 'Primary menu'
  secondary_menu: 'Secondary menu'
  page_top: 'Page top'
  page_bottom: 'Page bottom'
  highlighted: Highlighted
  headline: 'Headline'
  breadcrumb: Breadcrumb
  before_content: 'Before Content'
  content: Content
  sidebar_first: 'Sidebar first'
  sidebar_second: 'Sidebar second'
  after_content: 'After Content'
  footer_first: 'Footer first'
  footer_second: 'Footer second'
  footer_third: 'Footer third'
  footer_bottom_left: 'Footer Bottom Left'
  footer_bottom_right: 'Footer Bottom Right'
```
* Create static version of home page
  * Copy ```core/modules/system/templates/page.html.twig``` to ```themes/custom/octo/templates```
  * Rename ```page.html.twig``` to ```page--front.html.twig```
  * Copy Mockup home page ```index.html``` to ```page--front.html.twig```

**In the steps below we will (in general):**
1. Replace each static chunk of HTML in index.html page with a block
2. Place the block in the appropriate region
3. Write the Twig template code for the block

* Implement Header Top region
  * This region holds social media icons
  * Create custom block (Social Icons) to hold social media icons
  * Social icons use Font Awesome library
  * Download and install Font Awesome library to ```themes/custom/octo/vendor/font-awesome```
  * Place Social Icons block in _Header Top region_
  * Update ```page--front.html.twig``` to render ```page.header_top```
```twig
<div class="header-top">
    <div class="container">
      {{ page.header_top }}
    </div>
</div>
```
* Implement Header Region
  * This region holds logo, menu bar and search box (form)
  * Upload logo to ```site/default/files/logo.png```
  * Place (system defined) _Site branding_ block in _Header region_
  * Update ```page--front.html.twig``` to render ```page.header```
```twig
 <div class="header-nav container">
    {{ page.header }}
```  
  * Use ```block--system-branding-block.html.twig``` to render Site Branding block
    * Copy ```core/modules/system/templates/block--system-branding-block.html.twig``` 
      to ```themes/custom/octo/templates/```
    * Write Twig template for ```block--system-branding-block.html.twig```

* Implement Search Form in Header Region
  * copy ```core/modules/block/templates/block.html.twig``` to 
    ```themes/custom/octo/templates/block--search-form-block.html.twig```
  * Write Twig template for ```block--search-form-block.html.twig```
  * Add JavaScript in ```octo.js``` for click effect on _Search icon_
  * Copy ```core/modules/system/templates/input.html.twig``` to
    ```themes/custom/octo/input-search.html.twig```
  * Write Twig template for ```themes/custom/octo/input-search.html.twig```

* Implement Navigation Menu in Header Region
  * Use Main _navigation menu block_ and place it in _Primary menu region_
  * In page--front.html.twig add ```twig{{ page.primary_menu }}``` variable 
   directly below ```{{ page.header }}``` variable
  * copy ```core/modules/system/template/menu.html.twig``` to 
    ```themes/octo/templates/menu--main.html.twig```
  * Add Bootstrap classes to ```<ul>``` element
```twig
<ul{{ attributes.addClass('nav nav-pills nav-main') }}>
```
* Implement Primary Menu Block template in Header Region
  * copy ```core/modules/system/template/block--system-menu-block.html.twig``` to 
    ```themes/octo/templates/```
  * Write Twig template for ```block--system-menu-block.html.twig```

* Implement sticky header
  * Add _Sticky Header_ JavaScript to ```octo.js```

* Implement Headline Region
  * Create Headlines content and _Headlines_ view (Block)
  * Place Headlines block in Headline region
  * Add ```{{ page.headline }}``` variable to ```page--front.html.twig```
  * Add flexslider, and scroll-to JS libraries

* Implement Before Content Region
  * Create Our services custom block
    * Copy and paste OurServices.txt into custom block
  * Create Our features custom block
    * Copy and paste OurFeatures.txt into custom block
  * Add Add ```{{ page.before_content }}``` variable to ```page--front.html.twig```

* Implement Footer Regions
  * Create custom blocks Newsletter, About Us, Contact Us and CopyRight
  * Re-use Social Icons block
  * Place blocks in appropriate Regions
  * Add variables ```page.footer_first```, ```page.footer_second```, ```page.footer_third```
    ```page.footer_bottom_left```, ```page.footer_bottom_right``` to
    ```page--front.html.twig```

8. Theme About Us page
* Use _Landing page_ and _Team_ content types
* Identify page structure/layout and sections
  * Page header
  * Page title
  * Main content
  * Team member listing -> Implies a view (using Block display)
  * Page footer

_**In the steps below we will (in general):**_
1. Replace each static chunk of HTML in about-us.html page with a block
2. Place the block in the appropriate region
3. Write the Twig template code for the block

* Navigate to About Us and note that ```core/modules/system/templates/page.html.twig```
is the Twig Template used
* Copy ```core/modules/system/templates/page.html.twig``` to ```themes/custom/octo/templates/```
* Copy  ```page--front.html.twig <header> markup to page.html.twig``` 
  * Also add ```{{ page.content }}```
```twig
<header class="header" role="banner">
  <div class="header-top">
    <div class="container">
      {{ page.header_top }}
    </div>
  </div>

  <div class="header-nav container">
    {{ page.header}}
    {{ page.primary_menu }}
  </div>
</header>

    {{ page.content }}
```
* Implement page title
  * Every content type has a _Title field_, which identifies the node being displayed
    * In Drupal 8, the title field has its own block called _Page title_
  * Copy ```<h1>About Us</h1>``` title (and containers) from ```about-us.html``` to ```page.html.twig```
  * Add ```title_bar: 'Title Bar'``` region to ```octo.info.yml```
  * Place Page title block into Title Bar region
  * Copy ```core/modules/block/templates/block.html.twig``` to 
    ```themes/custom/octo/templates/block--page-title-block.html.twig```
  * Add Twig template code to block--page-title-block.html.twig 

* Implement main page structure
  * Main page structure is anything below the global header and page title 
    and anything above the global footer
  * Copy the following template code to ```page.html.twig```
```twig
<main role="main" class="main">
  <div class="layout-content">
    {{ page.title_bar }}
    {{ page.before_content }}
    <div id="content" class="content full">
      <div class="container">
        <div class="row">
          <div class="col-md-12">
            {{ page.content }}
          </div>
        </div>
      </div>
    </div>
    {{ page.after_content }}
  </div>
</main>
```
  * To match the mockup add ```landing``` class to node content
    * Copy ```core/modules/node/templates node.html.twig``` to 
      ```themes/custom/octo/templates/node--landing-page.html.twig```
    * Add the following template code
```twig
{% set classes = ['landing'] %}

<article{{ attributes.addClass(classes) }}>
  <div{{ content_attributes }}>
    {{ content }}
  </div>
</article>
```
* Implement Team members Section  
_**Steps**_
1. Review structural markup of team members section in preparation for creating a new Drupal View
2. Look at various methods to theme View content
3. Assign custom View block to a new region and limit the page visibility to About Us page

  * Create Team content and _Team Members_ view
  * Place _Team Members_ view in _After Content_ region
  * Theme _Team Members_ view
    * See [Formatting Views with CSS](https://www.safaribooksonline.com/library/view/drupal-8-theming/9781782168737/ch07s06.html) in [ Drupal 8 Theming with Twig](https://www.safaribooksonline.com/library/view/drupal-8-theming/9781782168737/)  

* Refactor After Content region
  * Copy ```core/modules/system/templates/region.html.twig``` to 
    ```themes/custom/octo/templates/region--after-content.html.twig```
  * Add the following Twig template code

```twig
{% set classes = ['region','region-' ~ region|clean_class,] %}

{% if content %}
  <div{{ attributes.addClass(classes) }}>
    <div class="container">
      {{ content }}
    </div>
  </div>
{% endif %}
```
* Add global footer
  * Copy ```<footer>``` section from ```page--front.html.twig``` to ```page.html.twig```
* Add Login/Logout link to Main navigation menu
  *  See [How to add a Login / Logout link in Main navigation menu](https://drupal.stackexchange.com/questions/206601/how-to-add-a-login-logout-link-in-main-navigation-menu)  

8. Theme Blog Listing Page
* Identify page structure/layout and sections
  * Blog teaser
    * Consists of one or more images, post metadata, title, text, taxonomy terms
    * This is repeated content - use views and custom view modes to recreate this section
  * Categories listing - use views
  * Popular/Recent blog posts - looks complex but can use views to implement
  * About Us - use custom block

* Create _Post_ content type
  * Create _Listing_ display (view) mode
* Create _Post Listing view_
  * For view, use Listing view mode instead of fields (FORMAT -> Show -> Content -> Listing)
    * Using a content type view mode is more flexible than using fields
    as we can manage the fields we want to display from the content type itself
* Place _Post Listing view_ in Content block

* Implement Node template (use static page ```blog.html``` as reference)
  * To match Blog listing mockup we need to add post date, author, and comment count
  * Inspect markup for _blog page_ **(it's a node!)** and note/use file name suggestion
  ```node--post--listing.html.twig```
  * copy core/modules/node/templates/node.html.twig to 
    ```themes/custom/octo/templates/node--post--listing.html.twig```
  * Add this initial code to ```node--post--listing.html.twig```
```twig
{% set classes = ['post', 'post--listing'] %}

<article{{ attributes.addClass(classes) }}>
  {{ content }}
</article>
```
* Implement post image slider
  * _Note: I changed image field name from field_image to field_post_image_
  * Copy ```core/modules/system/templates/field.html.twig``` to
  ```themes/custom/octo/templates/field--node--field--post-image--post.html.twig```
  * Using ```blog.html``` as reference implement twig code for 
  ```field--node--field-post-image--post.html.twig```  
  * Add Owl Carousel css and js to octo.libraries
  * Add Owl Carousel code to octo.js
  * Add ```{{ attach_library('octo/owl-carousel') }}``` to 
  ```node--post--listing.html.twig``` - this ensures that Owl Carousel javascript
  is loaded only on the node post listing page (and no other pages)

* Finish adding to ```node--post--listing.html.twig``` template to match mockup.
  * Add and style date
  * Add and style post title and teaser
  * Add post metadata (author, categories, comment count)



